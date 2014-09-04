## Adventures in C++ design

### C++ Tweening

Recently, I needed a set of functions to perform tweening in C++, and I wanted it to work similar to [TweenLite](http://greensock.com/tweenlite) in *flash/javascript*.

For those who you who haven't heard the term *tweening*; It's just means interpolating values (usually positions, colors and
other things connected to visual objects) with the goal of facilitating smooth movement and transitions.

So, just like TweenLite, I would like to be able to start tweening a set of values with a simple one-line expression. 

Let's begin with showing you how a simple tween looks like in *javascript*. This is from the TweenLite introduction page:

```javascript
var demo = { score:0 }

//create a tween that changes the value of the score property of the demo object from 0 to 100 over the course of 20 seconds.
TweenLite.to(demo, 20, {score:100, onUpdate:showScore})

//each time the tween updates this function will be called.
function showScore() {
  scoreDisplay.innerHTML = demo.score.toFixed(2)
}
```

As you can see, *TweenLite* uses an object to pass parameters which we can't really do in C++
After experimenting a bit with initializer lists and enums, I decided the best way would be by *method chaining*.

In my tween system, the C++ code corresponding to the above javascript code looks like this;

```C++
struct { int score = 0; } demo;

// C++11 lambda as local function if you don't recognize the syntax :)
auto showScore = [&]() {
	scoreDisplay.setText(to_string(demo.score));
};

Tween::create().to(demo.score, 100).seconds(20).onUpdate(showScore);
```

#### Implementation

So how is this implemented? Especially the `to()` function may be interesting, since it needs to handle all kinds of tweenable types.

But let's start with `Tween::create()`. The prototype simply looks like this:

```C++
static Tween& Tween::create();
```

It is a static method that creates and returns a *Tween* reference. This allows us to use method chaining to configure the created Tween, as long as all the methods used returns a reference to `this`.

`Tween::create()` also adds the Tween to a static list. For tweening to actually occur, we must somewhere in our code call the static method `Tween::updateTweens()` which increases the internal time and interpolates all currently active tweens.

OK, so now for the `to()` method. It needs to be a *template* method since we want to be able to tween *shorts*, *ints*, *floats*...
and also more complex types (more on that later);
```C++
template <typename T> Tween& to(T &target, T value);
```
Simple enough. But how is it implemented?

#### Type Erasure

When we add another value for tweening, we need to somehow save this data in our non generic *Tween* object despite dealing with
a generic type. 

This is normally done through *type erasure*. We need to "erase" the type by hiding it in a *derived class*,
and then storing only a reference to the *base class* that does not reference the type. This leads us to
introduce the following two classes:

```C++
struct TweenValueBase {
	virtual void set(double v) = 0;
};


template <typename T> struct TweenValue : public TweenValueBase {
	TweenValue(T &target, T value) : startValue(target), delta(value - target), target(&target) {}

	T startValue;
	T delta;
	T *target;

	virtual void set(double v) override {
		*target = startValue + static_cast<T>(v * delta);
	}

};
```
And our *Tween* class then needs to contain a list of all our *TweenValues*, which our `to()` method
should add to:

```C++
class Tween {
public:
	template <typename T> Tween& to(T &target, T value) {
		// C++11 code again... just read up on it if you don't know what it does :)
		tweenValues.emplace_back(std::make_shared<TweenValue<T>>(target, value);
		return *this;
	}
private:
	std::vector<std::shared_ptr<TweenValueBase>> tweenValues;
}
```

Now, for each value we are interpolating, we keep one `shared_ptr` to a `TweenValueBase` in our list, and we call `set()` with a
value between *0* and *1*. *set* is a virtual method, and so the method of the derived class will be called instead, which handles
the specific type of our value.

```C++
// Update all values in this tween
float t = (currentTime - startTime) / totalTime;
for(auto &a : tweenValues) {
	a->set(t);
}	
```

This is all a bit simplified of course. In reality we don't only do linear interpolation, and we must also deal with *t* values that are above 1.0, but hopefully you get the idea.

#### Compound types

So what about compound types? Say we want to tween an XY position or a vector of Colors?

Easy, we will assume compound types all implement the `operator[]` operator as well as a `size()` method,
and treat them like arrays.

The only tricky part then is to define a method template for this. Luckily, *STL* provides us with some meta templates to simplify this:

```C++
template <typename T, class = typename std::enable_if<std::is_compound<T>::value>::type>
Tween& to(T &target, T value) {
	for(int i=0; i<target.size();  i++) {
		to(target[i], value[i]);
	}
	return *this;
}
```

That bit of prototype magic just uses `enable_if<>` and `is_compound<>` to tell the compiler that this method
should *not* be considered unless the type *T* is not a fundamental type.

The method then uses a simple for-loop that calls our earlier `to()` method for each value in the compound type.

This will be done recursively until we happen upon fundamental types, so we can in theory tween arbitrarily complex types,
as long, as they all consist of fundamental types, or types that implement `[]` indexing and `size()`.

#### Colors

To show this in action let's assume we want to be able to tween colors. We need a *Color* class that will work with our compound `to()` method.

Here is the full implementation:

```C++
class Color {
public:

	Color(float r, float g, float b, float a) : r(r), g(g), b(b), a(a) {}

	Color(uint32_t color) {
		r = ((color>>16)&0xff)/255.0;
		g = ((color>>8)&0xff)/255.0;
		b = (color&0xff)/255.0;
		a = ((color>>24)&0xff)/255.0;
	}

	operator uint32_t() {
		auto r0 = clamp(r);
		auto g0 = clamp(g);
		auto b0 = clamp(b);
		auto a0 = clamp(a);
		uint32_t c = ((int)(a0*255)<<24) | ((int)(r0*255)<<16) | ((int)(g0*255)<<8) | (int)(b0*255);
		return c;
	}

	float& operator[](int i) { return data[i]; }
	constexpr int size() const { return 4; }

private:
	// We use a union so we can refer to color components both by index and by name
	union {
		float data[4];
		struct {
			float r,g,b,a;
		};
	};

};
```

Equipped with this baby, we can do this for instance:

```C++
Color color(0xff00ff); 

Tween::create().to(color, 0x008800).seconds(1.0);
```

How does this work? Well our trusty `to()` method will be called with `T = Color`, and so the second argument must be converted to a *Color*. Our `Color(uint32_t)` constructor takes care of that.

`to()` will then call its non compound version 4 times, once for each color component, and that's all there is to it!
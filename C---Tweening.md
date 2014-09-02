
## Adventures in C++ design

### C++ Tweening

Recently, I needed a set of functions to perform tweening in C++, and I wanted it to work similar to [TweenLite](http://greensock.com/tweenlite) in *flash/javascript*.

For those who you who haven't heard the term *tweening*; It's just means interpolating values (usually positions, colors and
other things connected to visual objects) with the goal of facilitating smooth movement and transitions.

So, just like TweenLite, I would like to be able to start tweening a set of values with a simple one-line expression. In TweenLite/javascript this looks something like;

```javascript
var demo = { score:0 }

TweenLite.to(demo, 20, {score:100, onUpdate:showScore})

//each time the tween updates this function will be called.
function showScore() {
  scoreDisplay.innerHTML = demo.score.toFixed(2)
}
```

After experimenting a bit with initializer lists and enums, I decided the best way would be by method chaining. In my tween system, the C++ code corresponding to the above javascript code looks like this;

```C++
struct { int score = 0; } demo;

//C++11 lambda as local function if you don't recognize the syntax :)
auto showScore = [&]() {
	scoreDisplay.setText(to_string(demo.score));
};

make_tween().to(demo.score, 100).seconds(20).onUpdate(showScore);
```

#### Implementation

So how is this implemented? Especially the `to()` function may be interesting, since it needs to handle all kinds of tweenable types.

But let's start with `make_tween()`. It simply looks like this:

```C++
Tween& make_tween();
```

It returns a *Tween* reference, as does all the other methods we will use, since it's the basic principle of method chaining.
The only difference is that only `make_tween()` actually creates a Tween object, the other methods just return a reference to *this*.

And now for the `to()` method. It needs to be a template method since we want to be able to tween shorts, ints, floats... and also compound types (more on that later);

```C++
template <typename T> Tween& to(T &target, T value);
```

#### Type Erasure

But this method needs to somehow save this data in our *Tween* object despite dealing with a generic type. 

This is normally done through *type erasure*. We need to "erase" the type by hiding it in a *derived class*,
and then storing only a reference to the *base class* that does not reference the type. This leads us to
introduce the following two classes:

```C++
class TweenValueBase {
	virtual void set(double v) = 0;
};


template <typename T> class TweenValue : public TweenValueBase {
public:
	TweenValue(T &target, T value) : startValue(target), delta(value - target), target(&target) {}

	T startValue;
	T delta;
	T *target;

	virtual void set(double v) override {
		*target = startValue + static_cast<T>(v * delta);
	}

};
```
And our Tween class should then contain a list of all our TweenValues, which our `to()` method
should add to:

```C++
class Tween {
public:
	template <typename T> Tween& to(T &target, T value) {
		tweenValues.emplace_back(std::make_shared<TweenValue<T>>(target, value);
		return *this;
	}
private:
	std::vector<std::shared_ptr<TweenValueBase>> tweenValues;
}
```

Now, for each value we are interpolating, we keep one `shared_ptr` to a `TweenValueBase` in our list, and we call `set()` with a
value between *0* and *1*.


```C++
// Update all values in this tween
float t = (currentTime - startTime) / totalTime;
for(auto &a : tweenValues) {
	a->set(t);
}	
```

This is all a bit simplified of course. In reality we don't only do linear interpolation, and we must also deal with *t* values that are above 1.0, but hopefully you get the idea.

#### Compound types

So what about compound types?

Easy, we will assume compound types are implement the `operator[]` operator as well as a `size()` method,
and treat them like an array.

The only tricky part then is to define a method template for this. Luckily, STL provides us with some meta templates to simplify this:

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

It is implemented using a simple for loop that calls our earlier `to()` method for each value in the compound type.

#### Colors

Let's assume we want to be able to tween colors. We need a *Color* class that will work with our compound `to()` method.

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
		auto r0 = utils::clamp(r);
		auto g0 = utils::clamp(g);
		auto b0 = utils::clamp(b);
		auto a0 = utils::clamp(a);
		uint32_t c = ((int)(a0*255)<<24) | ((int)(r0*255)<<16) | ((int)(g0*255)<<8) | (int)(b0*255);
		return c;
	}

	float& operator[](int i) { return data[i]; }
	constexpr int size() const { return 4; }

private:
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

make_tween().to(color, 0x008800).seconds(1.0);
```

How does this work? Well our trusty `to()` method will be called with `T = Color`, and so the second argument must be converted to a Color. Our `Color(uint32_t)` constructor takes care of that.

`to()` will then call it's non compound version 4 times, once for each color component, and that's all there is to it!


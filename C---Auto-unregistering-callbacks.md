This is a pattern I use when registering callbacks. A `shared_ptr` with a custom deleter is used.
When `Holder` is destroyed, the callback is removed from the `callbacks` vector.
I also store the callbacks as copy constructed pointers, so I can remove them by value.

```C++
class SomeClass {
    // ...
    using Callback = function<void(const Data&)>;
    using Holder = shared_ptr<function<void(nullptr_t)>>;
    
    vector<shared_ptr<Callback>> callbacks;
    
    Holder addDataCallback(const Callback &callback) {
        callbacks.push_back(make_shared<Callback>(callback));
        auto cb = callbacks.back();
        return Holder(nullptr, [=](nullptr_t) {
            callbacks.erase(remove(callbacks.begin(), callbacks.end(), cb));
        });
    }
};
```
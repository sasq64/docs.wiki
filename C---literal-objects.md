

```c++
struct User {
    string name;
    int age;
};

void addUser(const User &user);

addUser({ name : "George", age : 40 });
// User _temp_user;
// _temp_user.name = "George";
// _temp_user.age = 40;
// addUser(_temp_user);

```

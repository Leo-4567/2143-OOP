# W05 — Inheritance

1. Base and derived. Public inheritance expresses an “is a” relationship. A derived class inherits from its base.
2. Circle all four entries. The base portion includes the data even when direct access is restricted.
3. See the table. Line X fails because the field defaults to private. Use protected access or a getter.
4. Construction gives A B C. Destruction gives ~C ~B ~A.
5. Initialize the Vehicle base with make, model and speed before setting the sidecar flag.
6. The vehicle prints “A vehicle.” The car prints “A car.” Use Vehicle::describe() for the base implementation.
7. Overload, override (if virtual), neither, overload. A same-signature derived function hides a nonvirtual base function.
8. Example below.

| Access | Same class | Derived class | Outside |
|---|---|---|---|
| Private | Yes | No | No |
| Protected | Yes | Yes | No |
| Public | Yes | Yes | Yes |

```cpp
class Motorcycle : public Vehicle
{
    bool hasSidecar;
public:
    Motorcycle(string make, string model, int speed, bool side)
        : Vehicle(make, model, speed), hasSidecar(side) {}
    void describe()
    {
        Vehicle::describe();
        cout << (hasSidecar ? "Has a sidecar." : "No sidecar.") << '\n';
    }
};
```

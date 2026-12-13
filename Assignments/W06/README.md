# W06 — Polymorphism

### Q1–8 · Dispatch and slicing

| Call | Ordinary method | Virtual method |
|---|---|---|
| Car object | Car | Car |
| Vehicle pointer to car | Vehicle | Car |
| Vehicle reference to car | Vehicle | Car |

- **1–2.** Ordinary calls use the declared type. Virtual calls through a base pointer or reference use the actual object’s implementation.
- **3–4.** In order, compile time, compile time, compile time, runtime, compile time. A random choice of derived object becomes known during execution.
- **5.** Lines 1 and 6 work. Lines 2–5 fail because of missing const, mismatched parameter type, a nonvirtual base method and a capitalization mismatch, respectively.
- **6.** Character’s name method runs. The missing const makes the Wizard method a different function.
- **7.** The magnificent Merlin → The powerful Conan → Merlin → Conan → The powerful Conan.
- **8.** A base copy slices away the derived part. Pass a reference and store pointers to preserve dynamic dispatch.

### Q9–14 · Character behavior and destruction

| Object | Name implementation | Attack implementation |
|---|---|---|
| Conan | Warrior | Warrior, axe |
| Merlin | Wizard | Character, wild swing |
| Vex | Character | Rogue, stealth attack |
| Bob | Character | Character, wild swing |

- **10–11.** Add Bard as a public Character subclass, forward the name to Character, override attack with the exact base signature and register Bard in the factory. Existing battle loops can stay unchanged.
- **12.** Deleting a derived instance through a base pointer with a nonvirtual destructor is undefined behavior. The worksheet illustrates only the base cleanup running and the 100 integers leaking. With virtual ~Base() = default;, cleanup runs Derived then Base.
- **13–14.** A local Derived object is destroyed correctly. Give a polymorphic base a public virtual destructor when clients delete through it.

### Q15–20 · Abstract types and virtual tables

- **15.** No, yes, yes, no, yes, yes. Shape and Blob still have pure virtual operations. A pointer or reference can refer to a concrete subclass.
- **16.** Pure virtual. Interface.
- **17.** Derive Rectangle publicly from Shape, initialize the base and both dimensions, then implement double area() const override { return width * height; }
- **18.** Sum the virtual results without inspecting the derived types.

```cpp
double totalArea(const vector<Shape*>& shapes)
{
    double result = 0.0;
    for (const Shape* shape : shapes)
        result += shape->area();
    return result;
}
```

**Errors A–D** — A prints "..." because Animal lacks virtual dispatch. B leaves Square abstract by omitting const. C leaks the party members. Store owning smart pointers. D calls a Wizard-only operation through Character.

**19–20.** The Q9 table also gives the two virtual slots for each class. True/false sequence → **F, T, F, F, T**. Typical implementations share a class table and store a pointer in each object.

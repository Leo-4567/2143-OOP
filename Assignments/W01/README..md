# W01 — Stacks and access control

### Fill in the blanks

1. `private` for classes, `public` for structs
2. `new`
3. `top`
4. `push`, then `pop`
5. `rear`, then `front`
6. Encapsulation
7. Abstraction
8. `private`
9. `public`

### Find the error

| Case | Result | Correction |
|---|---|---|
| A | Compile error | Put the stack constructor below `public:`. |
| B | Undefined behavior on first push | Initialize `top` to −1 before using pre-increment. |
| C | Compile error | Let a queue method update its private front pointer. |
| D | Compile error | End the Node class with `};`. |

### Short answers

1. Encapsulation protects the stack’s internal state. Abstraction lets you call `push` without knowing how storage works.
2. A stack uses one end. A queue needs quick access to the insertion end and the removal end.
3. Setting the top index beyond capacity makes the next access unsafe.
4. Make construction public while keeping the array private.
5. Push A then B. A stack returns B first (LIFO). A queue returns A first (FIFO).

## Default generic type
```ts
class TestGeneric<A> {
  name: A;
}
const test: TestGeneric = { name: 'linh' };
// TS2314: Generic type 'TestGeneric' requires 1 type argument(s).

// Fix
class TestGeneric<A> {
  name: A;
}
const test: TestGeneric<{}> = { name: 'linh' };
```
- Better solution
```ts
class TestGeneric<A = {}> {
  name: A;
}
const test: TestGeneric = { name: 'linh' };
```
- `{}` is just represent to an empty class
```ts
class Empty {}
const a: {} = new Empty()
```

### 
- https://bobbyhadz.com/blog/advanced-typescript-generics
- https://charlypoly.com/publications/typescript-generics-and-overloads
- https://mariusschulz.com/blog/generic-parameter-defaults-in-typescript

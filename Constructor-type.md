- https://www.simonholywell.com/post/typescript-constructor-type.html
- https://stackoverflow.com/a/39393087/14284081
- https://github.com/angular/angular/blob/master/packages/core/src/interface/type.ts
- Class is also a function 

```ts
// We can name as Class to better meaning. Same as Class in java
type Constructor<T> = {
    new (...args: any): T;
};
// OR
type Constructor<T> = new(...args: any[]) => T
// OR
interface Type<T> extends Function {	
    new(...args: any[]): T;
}
// OR
type Class = { new(...args: any[]): any; };


function creator1<T>(classRef: Constructor<T>){ return new classRef() }
function creator2(myClassParam: Class): any { return new myClassParam() }

class MyClass {}
creator1(MyClass)
creator2(MyClass)
```

- Because class is also function we can create class extend a function.
```ts
function BlockTypeResolver<T>(classRef: Constructor<T>): any { }

class ConnectorRestApiResolver extends BlockTypeResolver(ConnectorRestApi) {
    @Query(() => classRef)
    async findOne(@Args() args: FindOneArgs) {}
}
```
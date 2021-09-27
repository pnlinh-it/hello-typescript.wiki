- https://www.simonholywell.com/post/typescript-constructor-type.html
- https://stackoverflow.com/a/39393087/14284081
- https://github.com/angular/angular/blob/master/packages/core/src/interface/type.ts
- Class is also a function 
```ts
type Constructor<T> = {
    new (...args: any): T;
};

// OR
type Constructor<T> = new(...args: any[]) => T

function test<T>(classRef: Constructor<T>){}

test(UpdateBlockArgs)
```

```ts
interface Type<T> extends Function {	
    new(...args: any[]): T;
}

type Class = { new(...args: any[]): any; };
function myFunction(myClassParam: Class) {
    return new myClassParam()
}

class MyClass {}
myFunction(MyClass)
```

- Because class is also function we can create class extend a function
```ts
function BlockTypeResolver<T>(classRef: Constructor<T>): any { }

class ConnectorRestApiResolver extends BlockTypeResolver(ConnectorRestApi) {
   
    @Query(() => classRef)
    async findOne(@Args() args: FindOneArgs) {}
}
```
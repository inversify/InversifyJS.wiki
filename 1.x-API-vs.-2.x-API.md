Version 2.x introduces some changes in the API.

### Naming changes

The 1.x `TypeBinding` is named `Binding` in 2.x

The 1.x `BindingScopeEnum` is named `BindingScope` in 2.x

### Fluent binding syntax

The 1.x binding syntax looks as follows:
```
kernel.bind(new TypeBinding<FooInterface>("FooInterface", Foo, BindingScopeEnum.Transient));
```
The 2.x binding syntax looks as follows:
```
kernel.bind<X>("X").to().inTransientScope()
```
### Resolution syntax
The 1.x `kernel.resolve<T>(identifier: string)` method is now `kernel.get<T>(identifier: string)` 2.x.

The 1.x resolution syntax looks as follows:
```
var foobar = kernel.resolve<FooBarInterface>("FooBarInterface");
```
The 2.x resolution syntax looks as follows:
```
var foobar = kernel.get<FooBarInterface>("FooBarInterface");
```
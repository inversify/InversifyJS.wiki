I'm going to share with you my plans for `2.0`. I was thinking about finishing the `2.0` branch and doing a massive pull request but I changed my mind...
 
I'm going to use the `2.0` branch just as a reference and I'm going to be working on a fork to do small merges.

So instead of doing a massive pull request to move from `1.x` to `2.0`, I would like to move from the current version to `2.0` slowly.

The roadmap in my head looks as follows:

> **NOTE**: This is just s roadmap, final APIs will probably be different and some of the items in the roadmap may never be implemented.

## 1.3
- **Change folder structure to allow the project to grow with ease**. At the moment al source files are in one folder but it will soon change to some subfolders.
```
src/
├── activation
│   ├── metadata.ts
│   ├── metadata_keys.ts
│   ├── queryable_string.ts
│   └── target.ts
├── bindings
│   ├── binding.ts
│   └── binding_scope.ts
├── decorators
│   ├── decorator_utils.ts
│   ├── inject.ts
│   ├── named.ts
│   ├── paramnames.ts
│   └── tagged.ts
├── interfaces
│   ├── activation
│   │   ├── metadata.d.ts
│   │   ├── queryable_string.d.ts
│   │   └── target.d.ts
│   ├── bindings
│   │   └── binding.d.ts
│   ├── decorators
│   │   └── inject.d.ts
│   ├── interfaces.d.ts
│   └── kernel
│       ├── kernel.d.ts
│       ├── key_value_pair.d.ts
│       └── lookup.d.ts
├── inversify.ts
└── kernel
    ├── kernel.ts
    ├── key_value_pair.ts
    └── lookup.ts
```
- **Initial implementation of the activation process**. Before we can inject we need to add some metadata, this metadata is created during the activation process and includes classes like [`Metadata`](https://github.com/remojansen/InversifyJS/blob/master/src/activation/metadata.ts) and [`Target`](target.ts).
- **Initial implementation of the planning process**. After metadata has been generated InversifyJS creates a resolution plan for the dependencies.
- **Initial implementation of the resolution process**. Once the resolution plan has been created we just need to execute it to obtain a dependency.

## 1.4
- **Fluent binding interface**. `kernel.bind<X>("X").to().inTransientScope()`
- **Meaningful error for cyclic dependencies** `Type X has a cyclic dependency on type Y`
- **Parent kernel support** `new Kernel(parentKernel)`

## 1.5
- **Value injection**. Injects an instance that don't need to be resolved. It will be something like `bind<X>("X").toValue(someInstance)`.
- **Factory injection**. Injects a function that provides an instance in a synchronous way. It will be something like `bind<X>("X").toFactory(someFactory)`.
- **Provider injection**. Injects an asynchronous factory. It will be something like `bind<X>("X").toProvider(someFactoryAsync)`.

## 1.x
- **??**

## 2.0
- **Allow multiple bindings with the same identifier**
```
kernel.bind(new Binding<IWeapon>("IWeapon").to(Katana));
kernel.bind(new Binding<IWeapon>("IWeapon").to(Shuriken));
```
- **Tagged bindings & @tagged**
```
@inject("IWeapon","IWeapon")
class Warrior {
    private _primaryWeapon : IWeapon;
    private _secondaryWeapon : IWeapon;

    constructor(
      @Tagged("canThrow", false) primary : IWeapon,
      @Tagged("canThrow", true) secondary : IWeapon) {
        // ...
    }
}

kernel.bind<IWeapon>("IWeapon").to(Katana).tagged("canThrow", false);
kernel.bind<IWeapon>("IWeapon").to(Shuriken).tagged("canThrow", true);

// We should also be able to do:
var canThrow = Tagged.bind(null, ["canThrow", false]);

@inject("IWeapon","IWeapon")
class Warrior {
    private _primaryWeapon : IWeapon;
    private _secondaryWeapon : IWeapon;

    constructor(
      @canThrow() primary : IWeapon,
      @canThrow() secondary : IWeapon) {
        // ...
    }
}
```
- **Named bindings & @named**
```
@inject("IWeapon","IWeapon")
class Soldier {

  private _mainWeapon : IWeapon;
  private _secondaryWeapon : IWeapon;

  constructor(
    @named("main") weapon: IWeapon, 
    @named("secondary") weapon: IWeapon
  ) {

    this._mainWeapon = main;
    this._secondaryWeapon = secondary;
  }

}

kernel.bind<IWeapon>("IWeapon").to(Katana).named("main");
kernel.bind<IWeapon>("IWeapon").to(Shuriken).named("secondary");
```
- **Multi Injection** 
```
kernel.bind<IWeapon>("IWeapon").to(Katana).named("main");
kernel.bind<IWeapon>("IWeapon").to(Shuriken).named("secondary");

@inject("IWeapon[]")
```

## 2.1
- **Contextual bindings**
```
.when(request => { return request.target.name.equal("katana") })
.whenInjectedInto(SomeClass)
```
- **@ParamNames**
- **@Provides**
- **@Type**

## 2.2
- **Nested context** when using `when(request => {})` the requests object will provide access to the `depth`, `parentContext` & `parentRequest` values.
```
when(request => { return request.parentRequests.target.name.equal("katana") })
```
My plan is to implement 1.3 and then I will start creating tickets and accepting pull requests for all the other releases. 

I think guys is really important that we spend the time necessary to create a good architecture don't be afraid to ask for advice from the community.

I'm going to document the [glossary](https://github.com/inversify/InversifyJS/wiki/Glossary) and an [architecture overview](https://github.com/inversify/InversifyJS/wiki/Architecture-overview).

Thanks for being part the team :family:
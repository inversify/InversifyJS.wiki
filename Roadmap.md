I'm going to share with you my plans for `2.0`. I was thinking about finishing the `2.0` branch and doing a massive pull request but I changed my mind...
 
I'm going to use the `2.0` branch just as a reference and I'm going to be working on a fork to do small merges.

So instead of doing a massive release, I would like split the 2.0 release in a few alpha-releases:

> **NOTE**: This is just s roadmap, final APIs will probably be different and some of the items in the roadmap may never be implemented.

## [2.0.0-alpha.0 - :tada: RELEASED :tada: ](https://github.com/inversify/InversifyJS/milestones/2.0.0-alpha.0)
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
- **[ :white_check_mark: Initial implementation of the activation process #80](https://github.com/inversify/InversifyJS/issues/80)**. Before we can inject we need to add some metadata, this metadata is created during the activation process and includes classes like [`Metadata`](https://github.com/remojansen/InversifyJS/blob/master/src/activation/metadata.ts) and [`Target`](target.ts).
- **[ :white_check_mark: Initial implementation of the planning process #81](https://github.com/inversify/InversifyJS/issues/81)**. After metadata has been generated InversifyJS creates a resolution plan for the dependencies.
- **[ :white_check_mark: Initial implementation of the resolution process #82](https://github.com/inversify/InversifyJS/issues/82)**. Once the resolution plan has been created we just need to execute it to obtain a dependency.

## [2.0.0-alpha.1 - :tada: RELEASED :tada: ](https://github.com/inversify/InversifyJS/milestones/2.0.0-alpha.1)
- **[ :white_check_mark: Fluent binding interface #88](https://github.com/inversify/InversifyJS/issues/88)**. `kernel.bind<X>("X").to().inTransientScope()`
- **[ :white_check_mark: Meaningful error for cyclic dependencies #28](https://github.com/inversify/InversifyJS/issues/28)** 
```
Type X has a cyclic dependency on type Y
```
- **[ :white_check_mark: Meaningful error for unregistered dependencies #76](https://github.com/inversify/InversifyJS/issues/76)** 
```
Cannot resolve 'BarInterface': it is likely that you forgot to register this type.
```
- **[ :white_check_mark: Kernel modules support #79](https://github.com/inversify/InversifyJS/issues/79)** `new Kernel(modules)`
- **[ :white_check_mark: Refactor to use default exports #90](https://github.com/inversify/InversifyJS/issues/90)** `export default Kernel;`

## [2.0.0-alpha.2 - :construction_worker: WORK IN PROGRESS :construction_worker: ](https://github.com/inversify/InversifyJS/milestones/2.0.0-alpha.2)
- **[Constructor injection #95](https://github.com/inversify/InversifyJS/issues/95)** Injects a constructor (don't need to create an instance). It will be something like `bind<X>("X").toConstructor(someConstructor)`.
- **[Value injection #70](https://github.com/inversify/InversifyJS/issues/70)**. Injects an instance that don't need to be resolved. It will be something like `bind<X>("X").toValue(someInstance)`.
- **[Factory injection #78](https://github.com/inversify/InversifyJS/issues/78)**. Injects a function that provides an instance in a synchronous way. It will be something like `bind<X>("X").toFactory(someFactory)`.
- **[Auto factory #87](https://github.com/inversify/InversifyJS/issues/87)** 
- **[Interception #86](https://github.com/inversify/InversifyJS/issues/86)**
- **[Provider injection #96](https://github.com/inversify/InversifyJS/issues/96)**. Injects an asynchronous factory. It will be something like `bind<X>("X").toProvider(someFactoryAsync)`.

## 2.0.0-alpha.3 - :calendar: COMING SOON :calendar: 
- **Allow multiple bindings with the same identifier**
```
kernel.bind(new Binding<IWeapon>("IWeapon").to(Katana));
kernel.bind(new Binding<IWeapon>("IWeapon").to(Shuriken));
```
- **[Tagged bindings & @tagged #93](https://github.com/inversify/InversifyJS/issues/93)**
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
```
We should also be able to do:
```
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
- **[Named bindings & @named #92](https://github.com/inversify/InversifyJS/issues/92)**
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
- **[Multi Injection #91](https://github.com/inversify/InversifyJS/issues/91)** 
```
kernel.bind<IWeapon>("IWeapon").to(Katana).named("main");
kernel.bind<IWeapon>("IWeapon").to(Shuriken).named("secondary");

@inject("IWeapon[]")
```

## 2.0.0-alpha.4 - :calendar: COMING SOON :calendar: 
- **Contextual bindings**
```
.when(request => { return request.target.name.equal("katana") })
.whenInjectedInto(SomeClass)
```
- **@ParamNames**
- **@Provides**
- **@Type**

## 2.0.0-alpha.5 - :calendar: COMING SOON :calendar: 
- **Nested context** when using `when(request => {})` the requests object will provide access to the `depth`, `parentContext` & `parentRequest` values.
```
when(request => { return request.parentRequests.target.name.equal("katana") })
```
## 2.0-beta.1 - :calendar: COMING SOON :calendar: 
We will spend a few weeks to make `2.0-beta.1` production-ready.

## Notes
My plan is to implement 2.0.0-alpha.0 and then I will start creating milestones and issues so anyone can send a PR.

I think is really important that we spend the time necessary to create a good architecture and put in place automated processes that will help us to ensure that people can trust the library.

I'm going to document the [glossary](https://github.com/inversify/InversifyJS/wiki/Glossary) and an [architecture overview](https://github.com/inversify/InversifyJS/wiki/Architecture-overview).

Thanks for being part the team :family:
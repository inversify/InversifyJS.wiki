> **NOTE**: This is just s roadmap, final APIs will probably be different and some of the items in the roadmap may never be implemented.

## Long term plans
We want to collect feedback to identify the need for new features. We are also going to keep an eye on TypeScript releases because it is possible that in the future we could remove the need for some manual steps (e.g. [removing `@ParamNames`](https://github.com/Microsoft/TypeScript/issues/4905)) or we could use the TypeScript compiler to generate all the metadata.

Meanwhile we will work on:
- **Performance**
- **Stability & Reliability**
- **Documentation & Examples**
- **Development tools**

## [3.0.0](https://github.com/inversify/InversifyJS/milestones/2.1.0-beta.1)
- Use TypeScript 2.0
- #248 Use async/await for provider injection
- #193 Consider using non-nullable types

## [2.x](https://github.com/inversify/InversifyJS/milestones/2.x)
- #265 Managing examples discussion
- #74 Knockout.js example
- #73 Ember.js exmaple

## [2.2.0](https://github.com/inversify/InversifyJS/milestones/2.1.0-beta.1)
- #218 More advanced scope support

## [2.1.0](https://github.com/inversify/InversifyJS/milestones/2.1.0-beta.1)
- #279 withNamedDefault 2.x enhancement
- #199 ability to create ChildKernels

## [2.0.0](https://github.com/inversify/InversifyJS/milestones/2.0.0)
- #256 2.0.0 Release
- #234 2.0.0 Website
- #215 inversify-devtools

## [2.0.0-rc.1 :tada: RELEASED :tada: ](https://github.com/inversify/InversifyJS/milestones/2.0.0-rc.1)
## [2.0.0-beta.8 :tada: RELEASED :tada:](https://github.com/inversify/InversifyJS/releases/tag/2.0.0-beta.8)
## [2.0.0-beta.7 :tada: RELEASED :tada:](https://github.com/inversify/InversifyJS/releases/tag/2.0.0-beta.7)
## [2.0.0-beta.6 :tada: RELEASED :tada:](https://github.com/inversify/InversifyJS/releases/tag/2.0.0-beta.6)
## [2.0.0-beta.5 :tada: RELEASED :tada:](https://github.com/inversify/InversifyJS/releases/tag/2.0.0-beta.5)
## [2.0.0-beta.4 :tada: RELEASED :tada:](https://github.com/inversify/InversifyJS/releases/tag/2.0.0-beta.4)
## [2.0.0-beta.3 :tada: RELEASED :tada:](https://github.com/inversify/InversifyJS/releases/tag/2.0.0-beta.3)
## [2.0.0-beta.2 - :tada: RELEASED :tada:](https://github.com/inversify/InversifyJS/releases/tag/2.0.0-beta.2)

## [2.0.0-beta.1 :tada: RELEASED :tada:](https://github.com/inversify/InversifyJS/issues?q=milestone%3A2.0.0-beta.1) 
We will spend a few weeks to make `2.0.0-beta.1` release candidate ready.

## [2.0.0-alpha.8 - :tada: RELEASED :tada:](https://github.com/inversify/InversifyJS/issues?q=milestone%3A2.0.0-beta.1) 
- [:white_check_mark: Add onActivation handler](https://github.com/inversify/InversifyJS/issues/124)
- [:white_check_mark: Middleware support](https://github.com/inversify/InversifyJS/issues/121)
- [:white_check_mark: Enhanced fluent binding syntax](https://github.com/inversify/InversifyJS/issues/116)
- [:white_check_mark: Support for Tokens, Strings and Classes](https://github.com/inversify/InversifyJS/issues/136)
- [:white_check_mark: Create es2015 ready build](https://github.com/inversify/InversifyJS/issues/138)

## 2.0.0-alpha.7 - :tada: RELEASED :tada:
- :white_check_mark: Bug fixes

## [2.0.0-alpha.6 - :tada: RELEASED :tada:](https://github.com/inversify/InversifyJS/issues?q=milestone%3A2.0.0-beta.1)
- :white_check_mark: Bug fixes

## [2.0.0-alpha.5 - :tada: RELEASED :tada:](https://github.com/inversify/InversifyJS/issues?q=milestone%3A2.0.0-beta.1)
- :white_check_mark: Bug fixes

## [2.0.0-alpha.4 - :tada: RELEASED :tada:](https://github.com/inversify/InversifyJS/issues?q=milestone%3A2.0.0-beta.1)
- :white_check_mark: Bug fixes

## [2.0.0-alpha.3 - :tada: RELEASED :tada: ](https://github.com/inversify/InversifyJS/milestones/2.0.0-alpha.3)
- **[ :white_check_mark: Improve APIs #98](https://github.com/inversify/InversifyJS/issues/98)**
- **[ :white_check_mark: Multi Injection #91](https://github.com/inversify/InversifyJS/issues/91)** 
Allow multiple bindings with the same identifier
```
kernel.bind<IWeapon>("IWeapon").to(Katana).named("main");
kernel.bind<IWeapon>("IWeapon").to(Shuriken).named("secondary");

@inject("IWeapon[]")
```
- **[ :white_check_mark: constraint support: whenTagged() #93](https://github.com/inversify/InversifyJS/issues/93)**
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

kernel.bind<IWeapon>("IWeapon").to(Katana).whenTagged("canThrow", false);
kernel.bind<IWeapon>("IWeapon").to(Shuriken).whenTagged("canThrow", true);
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
- **[ :white_check_mark: constraint support: whenNamed() #92](https://github.com/inversify/InversifyJS/issues/92)**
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

kernel.bind<IWeapon>("IWeapon").to(Katana).whenNamed("main");
kernel.bind<IWeapon>("IWeapon").to(Shuriken).whenNamed("secondary");
```
- **[ :white_check_mark: constraint support: when() #100](https://github.com/inversify/InversifyJS/issues/100)** AKA contextual bindings
```
.when(request => { return request.target.name.equal("katana") })
.whenInjectedInto(SomeClass)
.when(request => { return request.parentRequests.target.name.equal("katana") })
```
- **[ :white_check_mark: @ParamNames #99](https://github.com/inversify/InversifyJS/issues/99)**
- **[ :white_check_mark: Auto factory #87](https://github.com/inversify/InversifyJS/issues/87)** 
- **[ :white_check_mark: Interception #86](https://github.com/inversify/InversifyJS/issues/86)**
## [2.0.0-alpha.2 - :tada: RELEASED :tada: ](https://github.com/inversify/InversifyJS/milestones/2.0.0-alpha.2)
- **[ :white_check_mark: Constructor injection #95](https://github.com/inversify/InversifyJS/issues/95)** Injects a constructor (don't need to create an instance). It will be something like `bind<X>("X").toConstructor(someConstructor)`.
- **[ :white_check_mark: Value injection #70](https://github.com/inversify/InversifyJS/issues/70)**. Injects an instance that don't need to be resolved. It will be something like `bind<X>("X").toValue(someInstance)`.
- **[ :white_check_mark: Factory injection #78](https://github.com/inversify/InversifyJS/issues/78)**. Injects a function that provides an instance in a synchronous way. It will be something like `bind<X>("X").toFactory(someFactory)`.
- **[ :white_check_mark: Provider injection #96](https://github.com/inversify/InversifyJS/issues/96)**. Injects an asynchronous factory. It will be something like `bind<X>("X").toProvider(someFactoryAsync)`.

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

## [2.0.0-alpha.0 - :tada: RELEASED :tada: ](https://github.com/inversify/InversifyJS/milestones/2.0.0-alpha.0)
-  :white_check_mark: **Change folder structure to allow the project to grow with ease**. At the moment all source files are in one folder but it will soon change to some subfolders.
- **[ :white_check_mark: Initial implementation of the activation process #80](https://github.com/inversify/InversifyJS/issues/80)**. Before we can inject we need to add some metadata, this metadata is created during the activation process and includes classes like [`Metadata`](https://github.com/remojansen/InversifyJS/blob/master/src/activation/metadata.ts) and [`Target`](target.ts).
- **[ :white_check_mark: Initial implementation of the planning process #81](https://github.com/inversify/InversifyJS/issues/81)**. After metadata has been generated InversifyJS creates a resolution plan for the dependencies.
- **[ :white_check_mark: Initial implementation of the resolution process #82](https://github.com/inversify/InversifyJS/issues/82)**. Once the resolution plan has been created we just need to execute it to obtain a dependency.
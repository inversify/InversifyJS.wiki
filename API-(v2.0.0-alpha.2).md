# Basic injection (TypeScript)

To work with InversifyJS you need to write code that adheres to the [SOLID principles](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)). All the SOLID principles are important but the most important one is the **Dependency inversion principle**:

> Depend upon Abstractions. Do not depend upon concretions.

This means that a class should depend on interfaces (abstractions) not classes (concretions).

#### Step 1: Declare your interfaces
```
interface IKatana {
    power : number;
    hit() : boolean;
}

interface IShuriken {
    power : number;
    throw() : boolean;
}

interface INinja {
  fight : (enemyDistance : number, enemySkillLevel : number) => boolean;
}
```

#### Step 2: Implement the interfaces and declare dependencies using the `@inject` decorator
```
import { inject } from "inversify";

class Katana implements IKatana {
	
    public power : number;
	
	public constructor() {
		this.power = 5;
	}
	
    public hit() : boolean {
       // some logic...
       return true;
    }
}

class Shuriken implements IShuriken  {
	
    public power : number;

    public constructor() {
		this.power = 1;
	}

    public throw() : boolean {
       // some logic...
       return true;
    }
}

@inject("IKatana", "IShuriken")
class Ninja implements INinja {

    private _katana : IKatana;
    private _shuriken : IShuriken;

    public constructor(katana : IKatana, shuriken : IShuriken) {
        this._katana = katana;
        this._shuriken = shuriken;
    }

    public fight () {
       if(this._katana.hit()) console.log("Hit by Katana!");
       if(this._shuriken.throw()) console.log("Hit by Shuriken!");
       return true;
    }
}
```
#### Step 3: Create and configure a Kernel
```
import { Kernel } from "inversify";

var kernel = new Kernel();

kernel.bind<INinja>("INinja").to(Ninja);
kernel.bind<IKatana>("IKatana").to(Katana);
kernel.bind<IShuriken>("IShuriken").to(Shuriken);
```

#### Step 4: Resolve dependencies
```
var ninja = kernel.get<INinja>("INinja");

ninja.fight();
```

If you run the example in console you will the following in console:

```
"Hit by Katana!"
"Hit by Shuriken!"
```

This means that the `IKatana` and `IShuriken` were successfully resolved and injected into `Ninja`.
## Controlling the scope of the dependencies
```
kernel.bind<IShuriken>("IShuriken").to(Shuriken).inTransientScope(); // Default
kernel.bind<IShuriken>("IShuriken").to(Shuriken).inSingletonScope();
```

## Injecting a value
```
kernel.bind<IKatana>("IKatana").toValue<IKatana>(new Katana());
```
## Injecting a class constructor `Newable<IKatana>`
```
kernel.bind<INewable<IKatana>>("INewable<IKatana>").toConstructor<IKatana>(Katana);
```
## Injecting a Factory `IFactory<IKatana>`
```
kernel.bind<IFactory<IKatana>>("IFactory<IKatana>").toFactory<IKatana>((context) => {
    return () => {
        return context.kernel.get<IKatana>("IKatana");
    };
});
```
## Injecting a Provider (async Factory) `IProvider<IKatana>`
```
kernel.bind<IProvider<IKatana>>("IProvider<IKatana>").toProvider<IKatana>((context) => {
    return () => {
        return new Promise<IKatana>((resolve) => {
            let katana = context.kernel.get<IKatana>("IKatana");
            resolve(katana);
        });
    };
});
```

## Basic Injection (ES5)

#### Step 1: Declare classes an dependencies using the Inject decorator
```
var inversify = require("inversify");

var Kernel = inversify.Kernel;
var Binding = inversify.TypeBinding;
var Scope = inversify.TypeBindingScopeEnum;
var Inject = inversify.Inject;

var Katana = (function () {
    function Katana() {
        this.power = 5;
    }
    Katana.prototype.hit = function () {
        // some logic...
        return true;
    };
    return Katana;
})();

var Shuriken = (function () {
    function Shuriken() {
        this.power = 1;
    }
    Shuriken.prototype.throw = function () {
        // some logic...
        return true;
    };
    return Shuriken;
})();

var Ninja = (function () {
    function Ninja(katana, shuriken) {
        this._katana = katana;
        this._shuriken = shuriken;
    }
    Ninja.prototype.fight = function (enemyDistance, enemySkillLevel) {
        if (this._katana.hit())
            console.log("Hit by Katana!");
        if (this._shuriken.throw())
            console.log("Hit by Shuriken!");
        return true;
    };
    return Inject("IKatana", "IShuriken")(Ninja);
})();
```
#### Step 2: Create and configure a Kernel
```
var kernel = new Kernel();

kernel.bind(new Binding("IKatana", Katana, Scope.Transient));
kernel.bind(new Binding("IShuriken", Shuriken, Scope.Singleton));
kernel.bind(new Binding("INinja", Ninja));
```
#### Step 3: Resolve dependencies
```
var ninja = kernel.resolve("INinja");
ninja.fight(); // The ninja has a Katana and a Shuriken! 
```
## Basic injection (TypeScript)

To work with InversifyJS you need to write code that adheres to the [SOLID principles](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)). All the SOLID principles are important but the most important one is the **Dependency inversion principle**:

> Depend upon Abstractions. Do not depend upon concretions.

This means that a class should depend on interfaces (abstractions) not classes (concretions).

#### Step 1: Declare your interfaces
```
interface INinja {
    fight(): string;
    sneak(): string;
}

interface IKatana {
    hit(): string;
}

interface IShuriken {
    throw();
}
```

#### Step 2: Implement the interfaces and declare dependencies using the `@inject` decorator
```
import { inject } from "inversify";

class Katana implements IKatana {
    public hit() {
        return "cut!";
    }
}

class Shuriken implements IShuriken {
    public throw() {
        return "hit!";
    }
}

@inject("IKatana", "IShuriken")
class Ninja implements INinja {

    private _katana: IKatana;
    private _shuriken: IShuriken;

    public constructor(katana: IKatana, shuriken: IShuriken) {
        this._katana = katana;
        this._shuriken = shuriken;
    }

    public fight() { return this._katana.hit(); };
    public sneak() { return this._shuriken.throw(); };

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
expect(ninja.fight()).eql("cut!"); // true
expect(ninja.sneak()).eql("hit!"); // true
```
This means that the `IKatana` and `IShuriken` were successfully resolved and injected into `Ninja`.

## Declaring kernel modules
```
let someModule: IKernelModule = (kernel: IKernel) => {
    kernel.bind<INinja>("INinja").to(Ninja);
    kernel.bind<IKatana>("IKatana").to(Katana);
    kernel.bind<IShuriken>("IShuriken").to(Shuriken);
};

let kernel = new Kernel({ modules: [ someModule ] });
```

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

## Multi-injection
```
Coming soon
```

## Tagged bindings
```
Coming soon
```

## Named bindings
```
Coming soon
```

## Contextual bindings
```
Coming soon
```

## `@paramNames`
```
Coming soon
```
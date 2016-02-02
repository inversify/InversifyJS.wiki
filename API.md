### Basic injection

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

interface IWarrior {
  fight : (enemyDistance : number, enemySkillLevel : number) => boolean;
}
```

#### Step 2: Implement the interfaces and declare dependencies using the Inject decorator
```
import { Inject } from "inversify";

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

@Inject("IKatana", "IShuriken")
class Warrior implements IWarrior {

    private _katana : IKatana;
    private _shuriken : IShuriken;

    public constructor(katana : IKatana, shuriken : IShuriken) {
        this._katana = katana;
        this._shuriken = shuriken;
    }

    public fight (enemyDistance : number, enemySkillLevel : number) {
       // somefighting logic...
       this._katana.hit();
       this._shuriken.throw();
       return true;
    }
}
```
#### Step 3: Create and configure a Kernel
```
import { Kernel, TypeBinding, TypeBindingScopeEnum } from "inversify";

var kernel = new Kernel();

kernel.bind(new TypeBinding<IKatana>("IKatana", Katana, TypeBindingScopeEnum.Transient));
kernel.bind(new TypeBinding<IShuriken>("IShuriken", Shuriken, TypeBindingScopeEnum.Singleton));
kernel.bind(new TypeBinding<IWarrior >("IWarrior ", Warrior));
```

### Step 4: Resolve dependencies
```
var ninja = kernel.resolve<IWarrior>("IWarrior");

ninja.fight(); // The ninja has a Katana and a Shuriken! 
```
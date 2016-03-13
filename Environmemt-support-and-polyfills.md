InversifyJS requires a modern JavaScript engine with support for the [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise), [Reflect](https://github.com/jonathandturner/decorators/blob/master/specs/metadata.md) and [Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy) objects. If your environment don't support one of these you will need to import a shim or polypill.

**Reflect**
Required always. Use [reflect-metadata](https://www.npmjs.com/package/reflect-metadata) as polypill.
```
$ npm install reflect-metadata
```

**Promise**
Required only if you use want to [inject a provider](https://github.com/inversify/InversifyJS#injecting-a-provider-asynchronous-factory). Use the [bluebird](https://www.npmjs.com/package/bluebird) as polyfill.
```
$ npm install bluebird
$ typings install bluebird
```
After installing it add a reference to the `bluebird.d.ts` file and import it.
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

**Proxy**
Required only if you want to [inject a proxy](https://github.com/inversify/InversifyJS#injecting-a-proxy). Use [harmony-proxy]() as polyfill.

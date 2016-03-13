InversifyJS requires a modern JavaScript engine with support for the [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise), [Reflect](https://github.com/jonathandturner/decorators/blob/master/specs/metadata.md) and [Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy) objects. If your environment don't support one of these you will need to import a shim or polypill.

## Metadata Reflection API
Required always. Use [reflect-metadata](https://www.npmjs.com/package/reflect-metadata) as polypill.
```
$ npm install reflect-metadata
```
The type definitions are included with he npm package to you will need to add a reference:
```
<reference path="/node_modules/reflect-metadata/reflect-metadata.d.ts"/>
```

And import it:
```
import "reflect-metadata";
```
## Promise
Required only if you use want to [inject a provider](https://github.com/inversify/InversifyJS#injecting-a-provider-asynchronous-factory). Use the [bluebird](https://www.npmjs.com/package/bluebird) as polyfill.
```
$ npm install bluebird
$ typings install bluebird
```
After installing it add a reference to the `bluebird.d.ts` file and import it.

## Proxy
Required only if you want to [inject a proxy](https://github.com/inversify/InversifyJS#injecting-a-proxy). Use [harmony-proxy](https://www.npmjs.com/package/harmony-proxy) as polyfill. The harmony-proxy requires you to use the `--harmony-proxies` flag in some JavaScript engines. I solved this problem in our unit tests so you can use [this PR](https://github.com/DefinitelyTyped/DefinitelyTyped/pull/8532/files) as reference.

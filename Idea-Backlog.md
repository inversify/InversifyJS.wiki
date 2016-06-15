Here you can find some ideas that might be implemented in the future:

- [TODO] [Development tool to dump-resolve all dependencies in production](https://github.com/inversify/InversifyJS/issues/59#issuecomment-193764313).
- [TODO] Better caching for Node.js apps. 
```ts
let kernel = new Kernel();
kernel.applyCacheProvider();
kernel.bind<T>("T").to(T).withCache({ stdTTL: 100, checkperiod: 120 });
```
- [[IN PROGRESS]](https://github.com/inversify/inversify-devtools) Browser extension to debug resolution plan and injected dependencies. 
- [TODO] Performance audit using [flame charts](https://www.npmjs.com/package/0x).
- [TODO] [Worker](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API) scope.
- [TODO] [Request](https://github.com/inversify/InversifyJS/blob/master/src/planning/request.ts) scope this could be an additional way to support a [hierarchical dependency injection system](https://angular.io/docs/ts/latest/guide/hierarchical-dependency-injection.html).
- [TODO] Compiler generated metadata.
- [[DONE]](https://github.com/inversify/inversify-logger-middleware) Middleware: contextLogger 
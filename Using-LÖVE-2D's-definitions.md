Check out [Getting Started](https://github.com/hazzard993/love-typescript-definitions/wiki/Project-Setup).

Your `tsconfig.json` file should **"include"** the `include/` folder from this repo.

After doing this, all LÖVE modules will be available within the global scope of any TypeScript file you write.

```ts
// main.ts
love.update = function() {}     // tstl and potentially your editor knows exactly what love.update is
```

All classes within LÖVE will also be included making it possible to do this:

```ts
let t: Image;                   // Image is defined in love.d.ts
```

This also includes any other classes you define, none have to be explicitly included unless you're constructing or using a static method.
Welcome to the Wiki!

For clarification, to get everything installed for developing a LÖVE 2D project in TypeScript you'll need to install the following items to a new directory.

```
npm install -D typescript-to-lua lua-types love-typescript-definitions
```

And create the following files...


<dl>
    <dt>package.json</dt>
    <dd>npm init - Creates this file</dd>
    <dd>npm install - Installs this project's dependencies</dd>
    <dd>npm start - Runs this project (will need to be configured in json)</dd>
    <dd>See <a href="./package.json">package.json<a/> for configuration information</dd>
    <dt>tsconfig.json</dt>
    <dd>TypeScript configuration</dd>
    <dd>See <a href="./tsconfig.json">tsconfig.json<a/> for more information including how to make this</dd>
    <dt>src/main.ts</dt>
    <dd>Will be transpiled to main.lua. LÖVE 2D will need that!</dd>
</dl>

After that you're ready to start writing TypeScript!

Use `npm run build` to build your project and `npm start` to run it! (See <a href="./package.json">package.json<a/> and <a href="./tsconfig.json">tsconfig.json<a/> for how to set that up).

If you want to get started right away run the commands below to download a skeleton project to start off ([love-typescript-boilerplate](https://github.com/hazzard993/love-typescript-boilerplate)).
```
git clone https://github.com/hazzard993/love-typescript-boilerplate my-project
cd my-project
npm install
npm run build-and-start
```

**Other wikis**
- [TypescriptToLua's wiki](https://github.com/Perryvw/TypescriptToLua/wiki)
    - [Writing Declarations](https://github.com/TypeScriptToLua/TypeScriptToLua/wiki/Writing-Declarations)
- [Typescript's wiki](https://github.com/Microsoft/TypeScript/wiki)
- [Basic Types](https://www.typescriptlang.org/docs/handbook/basic-types.html)
- [Advanced Types](https://www.typescriptlang.org/docs/handbook/advanced-types.html)
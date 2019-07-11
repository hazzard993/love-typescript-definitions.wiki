Welcome to the Wiki!

For clarification, to get everything installed for developing a LÖVE 2D project in TypeScript you'll need to install the following items to a new directory.

```sh
yarn add -D typescript-to-lua lua-types love-typescript-definitions
# or
npm install -D typescript-to-lua lua-types love-typescript-definitions
```

And create the following files...

**package.json**
- `npm init` - Creates this file
- `npm install` - Installs this project's dependencies
- `npm start` - Runs this project (will need to be configured in json)

See [package.json](package.json) for configuration information.

**tsconfig.json**
- TypeScript configuration

See [tsconfig.json](tsconfig.json) for more information including how to make this

**main.ts**
- Will be transpiled to main.lua. LÖVE 2D will need that!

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
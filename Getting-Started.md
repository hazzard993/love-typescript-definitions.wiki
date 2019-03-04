**Dependencies**
- [NodeJS](https://nodejs.org/en/download/) for the `npm` command

**Setup**

Initialize a `package.json` file (`npm init -y`) and install these definitions

(`npm i love-typescript-definitions`).

Create a `tsconfig.json` file with the following contents:

```json
{
    "compilerOptions": {
        "lib": [
            "es6"
        ],
        "types": [
            "lua-types/jit",
            "love-typescript-definitions"
        ]
    }
}
```

LÖVE 2D's definitions are now available!

Now you can create a `main.ts` file and use them.

Here is some code for a hello world application in TypeScript for LÖVE 2D.

```ts
love.draw = function() {
    love.graphics.print("Hello World", 400, 300);
}
```

**Transpiling and Running**

Using TypescriptToLua, you can use these commands.

```sh
npm i -g typescript-to-lua      # installing tstl
tstl -p tsconfig.json           # transpile main.ts to main.lua
love .                          # start up LÖVE 2D
```

See [NPM Setup](https://github.com/hazzard993/love-typescript-definitions/wiki/NPM-Setup) for a better and more collaborative way to set up your project using `package.json`.
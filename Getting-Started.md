## Dependencies
- [NodeJS](https://nodejs.org/en/download/) for the `npm` command

## Setup

**package.json**

Initialize a `package.json` file and install these definitions.

```sh
npm init
npm i love-typescript-definitions
```

**tsconfig.json**

Create a `tsconfig.json` file with the following contents:

```json
{
    "compilerOptions": {
        "lib": [
            "es6"
        ],
        "types": [
            "lua-types/luajit",
            "love-typescript-definitions"
        ]
    }
}
```

LÖVE 2D's definitions are now available!

**main.ts**

LÖVE 2D projects need a `main.lua`. A `main.ts` file will transpile to a `main.lua` file.

This is how you'd write a hello world application in TypeScript for LÖVE 2D.

```ts
love.draw = function() {
    love.graphics.print("Hello World", 400, 300);
}
```

## Transpiling and Running

### Using TypescriptToLua

```sh
npm i -g typescript-to-lua      # for tstl command
tstl -p tsconfig.json           # transpile ts to lua
love .                          # start up LÖVE 2D
```

See [NPM Setup](https://github.com/hazzard993/love-typescript-definitions/wiki/NPM-Setup) for a better and more collaborative way to set up your project using `package.json`.
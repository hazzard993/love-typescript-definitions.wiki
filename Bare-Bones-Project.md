```bash
# Get typescript-to-lua
npm install -g typescript-to-lua

# Get your definitions (clone or download and extract an archive from releases)
git clone https://github.com/hazzard993/love-typescript-definitions.git
```

# Configuring

## Include
This repo has the following structure:
* `love-typescript-definitions/`
    * `include/`

`include/` is a directory that must be included as definitions for your project.

This is specified either on command line or within a file named `tsconfig.json` (you usually create this in your project's directory).

## Creating tsconfig.json
By creating a `tsconfig.json` file, editors can utilise information within it to give you auto-complete suggestions and highlight issues with your code. The options within it could also be specified via command line.

Consider the following setup for your `tsconfig.json` file.
```js
{
    "compilerOptions": {
        "baseUrl": ".",         // For resolving require(...) paths
        "noLib": true,          // Prevents the use and auto-complete suggestions from non-lua libraries
        "outDir": "lua"         // Output lua files to a directory named outDir
    },
    "files": [
        "main.ts"               // Array of target files ready to be compiled to .lua
    ],
    "include": [
        // Definitions for LÖVE 2D, LuaJIT and Lua
        "../love-typescript-definitions/include/*.d.ts"
    ]
}
```

If you want more details about a `tsconfig.json` file, you can review [the schema](http://json.schemastore.org/tsconfig) and [tstl's compiler option information](https://github.com/Perryvw/TypescriptToLua/wiki/Limitations#config--compileroptions).

Now you can get started with your project!

Let's re-create [LÖVE 2D's Hello World](https://love2d.org/#examples)!

```ts
// main.ts
love.draw = (delta: number) => {
    love.graphics.print("Hello World", 400, 300);
}
```
Compile with `tstl -p tsconfig.json` and then run it with LÖVE. You can use `lovec .`.

Next, see [Editors](https://github.com/hazzard993/love-typescript-definitions/wiki/Editors). The packages surrounding Typescript, when utilised, are very beneficial.
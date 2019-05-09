This file is used to let TypeScript know what you're doing and get TypeScriptToLua to do what you want

```json
{
    "compilerOptions": {
        "lib": ["es2017"],
        "strict": true,
        "outDir": "game",
        "rootDir": "src",
        "types": [
            "love-typescript-definitions",
            "lua-types/jit"
        ]
    },
    "tstl": {
        "luaTarget": "JIT"
    }
}
```

| Option | Effects | Description |
| - | - | - |
| _rootDir_ | _File System_ | The directory where your TypeScript files are |
| _outDir_ | _File System_  | The directory where Lua files will go (same structure as _rootDir_) |
| _luaTarget_ | _Output Lua_  | Can be `jit, 5.3, 5.2 or 5.1` |
| _lib_ | _Typings_ | Describes, to TypeScript, what environmental definitions exist |
| _types_ | _Typings_  | A list of paths to the declarations you wish to use |
| _strict_ | _Typings_  | Enables a collection of strict rules |

Other more confusing options

| Option | Effects | Description |
| - | - | - |
| _baseUrl_ | _Typings + Output Lua_ | The directory where non-relative module paths resolve |

## Relevant Links
- [tsconfig.json](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html) tsconfig.json's general info
- [Compiler Options](https://www.typescriptlang.org/docs/handbook/compiler-options.html) (can be placed in tsconfigs)
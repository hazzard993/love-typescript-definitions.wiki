# tsconfig.json

> Used to let TypeScript know what you're doing and get TypeScriptToLua to do what you want

```json
{
    "compilerOptions": {
        "lib": ["es2017"],
        "strict": true
    },
    "types": [],
    "luaTarget": "JIT",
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
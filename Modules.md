**Import as**
```ts
// source
import * as hello from "module";
```
```lua
-- transpiled
local hello = require("module")
```
`module` can be a `ts` or a `d.ts` file.

**Selective import**
```ts
// source
import { a, b } from "module";
```
```lua
-- transpiled. unpacks what it receives
local module0 = require("module")
local a = module0.a
local b = module0.b
```
Note that if `module` was implemented for Lua, it needs to return a table with the keys `a` and `b`.

[Typescript documentation of Exports](https://www.typescriptlang.org/docs/handbook/modules.html)
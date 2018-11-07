### vararg / spread operator

```lua
-- in Lua
function x(...)
	print(...)
end
```
```ts
// in TypeScript
function x(...spread) {
	print(...spread);
}
```

### arrays
Arrays start at 1 for Lua, 0 for Javascript. Keep this in mind during transpilation.
```lua
-- in Lua
local a = {}
table.insert(a, true)
print(a[1])                 -- true
```
```ts
// in TypeScript
let a = [];
table.insert(a, true);
print(a[0]);                // true, transpiled this turns into a[0+1]
```
Note that for loops iterating over an array, TypeScriptToLua's lualib may kick in and attempt to preserve the behaviour of the loop.

### multi-return

```lua
function tuple()
	return 3, 4, 5
end
local a, b, c = tuple()
```
```ts
/** !TupleReturn */         // This comment tells tstl to not return an array
function tuple() {
	return [3, 4, 5];
}
let [a, b, c] = tuple();    // transpiles to `local a, b, c = tuple()`
```

### OOP

```lua
local o = {}

function o:new()
    return setmetatable({}, { __index=o })
end

function o:shared()
    print(self, "Hello")
end

local instance = o:new()
instance:shared()
```
```ts
class o {
    shared() {
        print(this, "Hello");
    }
}
let instance = new o();
instance.shared();          // transpiles to o:shared()
```
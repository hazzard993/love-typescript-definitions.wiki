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
Arrays start at 1 for Lua, 0 for Javascript.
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
print(a[0]);                // true, in this context this turns into a[0+1]
```
Note that loop behaviour should be preserved when transpiled to Lua.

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
-- how you could do it in Lua
local player = {}

player["constructor"] = function()
	return setmetatable({}, { __index=self })
end

player["update"] = function(delta) end

player["draw"] = function() end

local p = player:constructor()
p:draw()
```
```ts
// one method of doing it in TypeScript
class Player {
    constructor() {}
    update() {}
    draw() {}
}
let p = new Player();
p.draw();           // transpiles to p:draw()
```
```ts
// another way, more similar to Lua

// definition
interface Player {
    create(): Player;
    update(delta: number);
    draw();
}

// implementation
let player = <Player> {};

player["create"] = function() {
    return setmetatable({}, { __index: this });
}

player["update"] = function(delta: number) {

}

player["draw"] = function() {

}

// use
let o = player.create();
o.update(12);
```
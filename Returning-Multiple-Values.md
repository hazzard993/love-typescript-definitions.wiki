In Lua you can return multiple values. In TypeScript you cannot.

However TypeScript allows TupleTypes and destructuring to do what Lua does.

```ts
function tuple(): [number, number] {
    return [0, 1];
}

const [x, y] = tuple();
```

This destructuring can be nested and can extract properties from objects too.

```ts
function tupleTuple(): [[number, number], number] {
    return [[0, 1], 2];
}

const [[x, y], z] = tupleTuple();

function object() {
    return { a: 0, b: 1 };
}

const { a, b } = object();
```

TypeScriptToLua has a relevant type in case you want multi value returning functions, [`LuaMultiReturn`](https://typescripttolua.github.io/docs/advanced/language-extensions/#luamultireturn-type). This specifies that something callable returns multiple values at once.

This **needs** to be used in Lua declarations so TypeScriptToLua understands that a function returns multiple values. But this directive can also be used in implemented code to prevent an actual table from being returned.

```ts
/**
 * Returns a Lua table
 */
function table(): [number, number] {
    return [0, 1];
}

/**
 * Returns multiple values
 */
function multiReturn(): LuaMultiReturn<[number, number]> {
    return $multi(0, 1);
}
```
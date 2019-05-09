Can be created with `npm init`.

```json
{
  "name": "test",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC"
}
```

If running `love` or `lovec` in your terminal launches Love 2D, you can configure `npm start` to start Love 2D with your game.

```diff
  {
    "name": "test",
    "version": "1.0.0",
    "description": "",
    "main": "index.js",
    "scripts": {
+     "start": "lovec ./lua/",
      "test": "echo \"Error: no test specified\" && exit 1"
    },
    "author": "",
    "license": "ISC"
  }
```

This is assuming the output Lua files are in _./lua_.

You can also add a build script using `tstl`. It does not have to be installed globally.

```diff
  {
    "name": "test",
    "version": "1.0.0",
    "description": "",
    "main": "index.js",
    "scripts": {
      "start": "lovec ./lua/",
+     "build": "tstl -p tsconfig.json",
      "test": "echo \"Error: no test specified\" && exit 1"
    },
    "author": "",
    "license": "ISC"
  }
```

Use `npm run build` to run the build script.
# Get typescript-to-lua
```bash
npm install -g typescript-to-lua
```

# Build definitions
Clone this repo and then build it.
```bash
git clone https://github.com/hazzard993/love-typescript-definitions.git
cd love-typescript-definitions
npm run init
npm run build
npm run test
```

# Get your project together
This repo has the following structure:
* `love-typescript-definitions/`
    * `include/`

`include/` is a directory that must be "included" as definitions for your project.
This is specified either on command line or within `tsconfig.json`.

If your file system looks like this:
* `love-typescript-definitions/`
    * `include/`
* `project/`
    * `main.ts`
    * `tsconfig.json`


***


You can write your `tsconfig.json` file like the following:

```js
{
    "compilerOptions": {
        "baseUrl": ".",     // so require(...) knows what to do
        "noLib": true       // prevents the use of non-lua libraries
    },
    "files": [
        "main.ts"           // you can swap this out with *.ts later when more files are made
    ]
    "include": [
        "../love-typescript-definitions/include/*.d.ts"
    ]
}
```

Now you can get started with your project!
Callbacks are a bit roundabout at the moment.

```ts
// main.ts
love.update = function(delta: number) {
    love.graphics.print("Hello World", 0, 0);
}
```
Compile with `tstl -p tsconfig.json`.
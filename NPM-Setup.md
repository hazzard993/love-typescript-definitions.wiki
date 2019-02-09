NPM allows collaborators to more easily build and run your project.

After following the guide below, anyone working on your project with access to the `npm` command will be able to run the following commands:

```sh
npm install     # Install project's dependencies
npm run build   # Transpile ts to lua
npm run run     # Start the game, (love command must be available)
```

Using `npm i typescript-to-lua` will add `typescript-to-lua` as a dependency to your project (for `npm install`).

Check out the `scripts` and `dependencies` sections of your `package.json`.

See the below JSON as well.

```json
{

  "scripts": {
    "build": "tstl -p tsconfig.json",
    "run": "love .",

  },

  "dependencies": {
    "love-typescript-definitions": "^0.4.2",
    "typescript-to-lua": "^0.14.1"
  }

}
```

Adding those `build` and `run` scripts to your `package.json` will allow `npm run build` and `npm run run` to be used to transpile and run your game.

After this setup, you should not have to commit `node_modules`, collaborators instead would use `npm install` to get the dependencies they need.
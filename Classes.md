TypeScriptToLua allows classes to be used!

```ts
class Player {}
const p = new Player();
```

Classes can contain methods and properties.

```ts
class Player {
    private body: Body;
    constructor() {
        this.body = love.physics.newBody(...);
    }
    spawn() {}
}
```

They can extend each other.

```ts
class PlayerExtended extends Player {}
```

They can use interfaces to ensure certain members exist in the class.

```ts
class Player implements Entity { ... }
```

And they are also identifiable with `instanceof`.

```ts
function spawnEntity(entity: Entity): void {
    if (entity instanceof Player) {
        // TS knows entity is a Player!
        entity.spawn();
    }
}
```
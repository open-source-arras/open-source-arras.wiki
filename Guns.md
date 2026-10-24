## `POSITION`

A gun's `POSITION` is usually defined as an object, as shown below:

```js
POSITION: {
    LENGTH: 18,
    WIDTH: 8,
    ASPECT: 1,
    X: 0,
    Y: 0,
    ANGLE: 0,
    DELAY: 0,
    LAYER: 0
}
```

The `POSITION` may also be represented as an array, though this is deprecated and we strongly advise against this:

```js
POSITION: [18, 8, 1, 0, 0, 0, 0, 0]
```

`POSITION` arrays use the following order:

```js
POSITION: [length, width, aspect, x, y, angle, delay, layer]
```

### `LENGTH`

- Changes how long the gun is, and how far its projectiles spawn from the body. 
- Negative values render the gun behind the body, but it will still shoot "forwards".

### `WIDTH`

- Changes how wide the gun is, and the default size of projectiles.

### `ASPECT`

- Changes how wide the top side of the gun is.
- A value of `0` or a negative number will invert it, making it change how wide the _bottom_ side of the gun is instead.
- A value of `1` or `-1` will make the top and bottom of the gun just as wide as each other.
- Modifying the `ASPECT` is purely visual and does not affect the size of projectiles.

### `X`

- Moves the gun away from the body.
- Negative values move the gun closer to the body.

### `Y`

- Moves the gun closer to the right.
- Negative values move the gun closer to the left.

### `ANGLE`

- Rotates the gun clockwise around the body, with 360 degrees of rotation.
- Negative values rotate the gun counterclockwise.

### `DELAY`

- How long (in reload cycles) the appropriate fire key should be held down for the gun to start firing. A value of `1` means one full reload cycle.

### `LAYER`

- The layer the gun renders on, irrespective of the order of the gun in the `Class`'s `GUNS`.
- Not to be confused with the global `LAYER` that turrets use.
- This does _not_ render the gun above the body. Use `DRAW_ABOVE: true` in a gun's `PROPERTIES` for that.
- This is intended for advanced users who are trying to create animated guns, like the Gatling Gun branch in havre.io. For casual users, we recommend simply ordering your `GUNS` properly.

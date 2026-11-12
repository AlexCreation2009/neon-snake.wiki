# NEON SNAKE --- Game API Documentation

**API name:** `window.SnakeGame`\
**Game build:** the single-file HTML5 implementation\
**Language:** JavaScript\
**Rendering:** HTML5 Canvas 2D

This document describes the API exposed by the current `neon_snake.html`
implementation. It also documents important implementation details and
limitations so extensions behave as expected.

## 1. Overview

The game runs inside an immediately invoked JavaScript function. Its
public API is exported to the browser global object:

``` js
window.SnakeGame
```

After the game script has executed, extensions can use this object to
read game state, change the score, add or remove obstacles, change
movement speed, and register collectible bonuses.

A simple check:

``` js
if (window.SnakeGame) {
    console.log("NEON SNAKE API is ready");
    console.log("Current score:", window.SnakeGame.score);
}
```

Because the game script is currently included directly in the HTML
document, place extension code **after the game's main script** or run
it after the page has loaded.

``` html
<script>
  // The game's main script must be loaded before this code.
  console.log(window.SnakeGame.score);
</script>
```

## 2. Public API reference

### 2.1 `score`

**Type:** `number`\
**Access:** read-only getter

Returns the current run's score.

``` js
const currentScore = SnakeGame.score;
console.log(currentScore);
```

Use `addScore()` to change the score. Assigning to `score` is not part
of the supported API.

### 2.2 `snake`

**Type:** `Array<{ x: number, y: number }>`\
**Access:** getter returning the live internal array

Returns the snake's body as grid coordinates. The first element,
`snake[0]`, is the head; later elements are body segments.

``` js
const head = SnakeGame.snake[0];

console.log("Head cell:", head.x, head.y);
console.log("Snake length:", SnakeGame.snake.length);
```

The board is a 20 × 20 grid. Each cell is 30 × 30 logical canvas pixels
in the current implementation.

**Important:** this getter exposes the actual internal array, not a
copy. Reading it is safe; changing it directly can break movement and
collision logic. Prefer treating it as read-only.

### 2.3 `effects`

**Type:** object\
**Access:** getter returning the live internal object

Contains the remaining time, in milliseconds, for the built-in temporary
effects:

``` js
{
  shield: 0,
  ice: 0,
  laser: 0
}
```

Example:

``` js
if (SnakeGame.effects.shield > 0) {
    console.log("Shield is active");
}
```

The values count down during gameplay. They are reset when a new run
starts.

The current implementation does not automatically create timer
properties for arbitrary custom bonus IDs. Custom effects need their own
state and timer logic unless they reuse one of the built-in effects.

### 2.4 `obstacles`

**Type:** `Array<{ x: number, y: number }>`\
**Access:** getter returning the live internal array

Returns the current obstacle cells.

``` js
for (const obstacle of SnakeGame.obstacles) {
    console.log(obstacle.x, obstacle.y);
}
```

Coordinates use the same 0--19 grid as the snake.

As with `snake`, this is the live internal array. Do not mutate it
directly; use the obstacle methods.

### 2.5 `addScore(n)`

**Parameters:**

  Parameter   Type          Description
  ----------- ------------- ------------------------------------
  `n`         number-like   Amount to add to the current score

Adds the numeric value of `n` to the score and refreshes the score
display.

``` js
SnakeGame.addScore(50);
```

The implementation converts the argument using `Number(n) || 0`. Invalid
numeric input therefore adds zero. Negative values are not explicitly
prohibited.

### 2.6 `addObstacle(position)`

**Parameters:**

  ----------------------------------------------------------------------------
  Parameter               Type                         Description
  ----------------------- ---------------------------- -----------------------
  `position`              `{ x: number, y: number }`   Grid cell for the new
                          or omitted                   obstacle

  ----------------------------------------------------------------------------

Adds an obstacle if the target cell is not occupied. If `position` is
omitted or falsy, the game chooses a free cell.

``` js
// Let the game choose an empty cell.
SnakeGame.addObstacle();

// Add an obstacle at a chosen grid coordinate.
SnakeGame.addObstacle({ x: 12, y: 7 });
```

Coordinates should be integer grid positions from 0 through 19.

The method silently does nothing if the selected cell is occupied. It
does not return a success value.

### 2.7 `removeObstacles()`

Removes all obstacles from the current arena.

``` js
SnakeGame.removeObstacles();
```

It does not remove food, the snake, or collectible bonus items.

### 2.8 `setSpeed(multiplier, duration)`

**Parameters:**

  -----------------------------------------------------------------------
  Parameter               Type                    Description
  ----------------------- ----------------------- -----------------------
  `multiplier`            number                  Movement-speed
                                                  multiplier

  `duration`              number, optional        Duration in
                                                  milliseconds; defaults
                                                  to 3000 ms
  -----------------------------------------------------------------------

Changes the movement interval by setting the internal speed multiplier
and activating the built-in `ice` timer.

``` js
// Approximately 1.5 times the normal movement speed for 4 seconds.
SnakeGame.setSpeed(1.5, 4000);
```

A multiplier greater than `1` makes the snake move faster; a multiplier
between `0` and `1` makes it move slower.

**Implementation note:** this method uses `effects.ice` as its timer.
The HUD can therefore show the Ice Orb effect even if the method was
called by a different custom bonus. Use a positive, finite multiplier.
The current method does not validate its input.

The speed multiplier is reset when a new game starts. It is also reset
after the ice timer expires.

### 2.9 `registerBonus(definition)`

Registers a collectible bonus definition. Registered bonuses can spawn
during a run and are listed in the in-game Help screen.

``` js
SnakeGame.registerBonus({
  id: "bonus_id",
  name: "Bonus name",
  icon: "✨",
  description: "What the bonus does",
  chance: 0.04,
  duration: 5000,
  color: "#e5a7ff",

  apply(game) {
    // Called when the snake collects this bonus.
  },

  onTick(context) {
    // Optional per-game-tick callback.
  },

  draw(context) {
    // Reserved extension callback; see the limitations below.
  }
});
```

The method throws an error if the definition is missing or does not have
an `id`, or if that ID is already registered.

#### Bonus definition fields

  -----------------------------------------------------------------------
  Field             Type              Default           Purpose
  ----------------- ----------------- ----------------- -----------------
  `id`              string            Required          Unique internal
                                                        identifier

  `name`            string            `id`              Name displayed in
                                                        the Help list

  `icon`            string            `✨`              Emoji or icon
                                                        shown for the
                                                        collectible

  `description`     string            `"custom"`        Description
                                                        displayed in Help

  `chance`          number            `0.04`            Probability used
                                                        when the game
                                                        attempts to spawn
                                                        this bonus

  `duration`        number            `5000`            Stored on the
                                                        definition; not
                                                        automatically
                                                        enforced

  `color`           string            `#e5a7ff`         Glow and item
                                                        color

  `apply`           function          Empty function    Called when the
                                                        snake collects
                                                        the item

  `onTick`          function or       `null`            Optional callback
                    `null`                              invoked during
                                                        game ticks

  `draw`            function or       `null`            Stored callback;
                    `null`                              not currently
                                                        called by the
                                                        renderer
  -----------------------------------------------------------------------

#### `apply(game)`

Called once when the snake collects the registered item.

The `game` argument is the public `SnakeGame` API object.

``` js
apply(game) {
  game.addScore(25);
  game.addObstacle();
}
```

The built-in bonuses use this callback to activate their effects.

#### `onTick(context)`

When supplied, this callback is invoked on every game tick while the
game is running, for **every registered bonus**---not only while that
bonus's effect is active.

The current context object contains:

  Property    Description
  ----------- -------------------------------
  `snake`     Live snake body array
  `score`     Current score value
  `effects`   Live built-in effects object
  `dt`        Tick duration in milliseconds
  `game`      Public `SnakeGame` API

Example:

``` js
onTick({ game, dt }) {
  // Runs on every game tick.
  // Keep custom timers in your own state.
}
```

Keep this callback lightweight. It runs frequently, and it is not
automatically stopped when the corresponding collectible expires.

#### `draw(context)`

The definition accepts and stores a `draw` callback, but the current
game renderer does not invoke it. Do not rely on this callback for
custom drawing without first extending the renderer.

#### How spawn probability works

When food is collected, the game may attempt to spawn a bonus. During
that attempt, each registered bonus is independently tested against its
`chance` value. If one or more bonuses pass, the game chooses one of the
successful candidates at random.

For example:

``` js
chance: 0.05
```

means a 5% chance to become a candidate **on a bonus-spawn attempt**,
not a guaranteed 5% chance per frame or per second. A bonus-spawn
attempt itself only occurs after certain food pickups.

The current game gives spawned bonus items a 12-second lifetime. The
`duration` field in a bonus definition does **not** control how long the
item remains on the board and does not automatically manage the effect
duration.

## 3. Built-in bonuses

The game registers three built-in definitions before gameplay begins.

  ID         Display name      Chance   Effect duration
  ---------- --------------- -------- -----------------
  `shield`   🛡️ Shield           3.5%           7000 ms
  `ice`      🔮 Ice Orb            3%           6000 ms
  `laser`    ⚡ Laser Beam       2.5%           7000 ms

### Shield

``` js
{
  id: "shield",
  chance: 0.035,
  duration: 7000,
  apply(game) {
    game.effects.shield =
      Math.max(game.effects.shield, 7000);
  }
}
```

Protects the snake from collisions while active. In the current
implementation it also allows the snake to wrap around the board edge
and removes an obstacle when the snake enters that obstacle's cell.

### Ice Orb

``` js
{
  id: "ice",
  chance: 0.03,
  duration: 6000,
  apply(game) {
    game.effects.ice =
      Math.max(game.effects.ice, 6000);
  }
}
```

Temporarily increases movement speed by using a shorter movement
interval.

### Laser Beam

``` js
{
  id: "laser",
  chance: 0.025,
  duration: 7000,
  apply(game) {
    game.effects.laser =
      Math.max(game.effects.laser, 7000);
  }
}
```

Activates a temporary laser effect. During gameplay, the game checks for
an obstacle in the snake's current direction and destroys a matching
obstacle when the laser cooldown permits.

## 4. Adding a custom bonus

The following example adds a bonus that awards 75 points and removes all
obstacles when collected.

``` js
SnakeGame.registerBonus({
  id: "clear_arena",
  name: "Arena Cleaner",
  icon: "🧹",
  description: "Awards points and clears obstacles",
  chance: 0.02,
  duration: 5000,
  color: "#ffd166",

  apply(game) {
    game.addScore(75);
    game.removeObstacles();
  }
});
```

Register custom bonuses after the main game script has initialized.

## 5. Custom temporary effects

The current API does not provide a general-purpose effect manager for
custom IDs. A custom effect can be implemented with its own state and a
tick callback.

Example: a collectible that awards points once and then grants a custom
timed state.

``` js
let doublePointsTime = 0;
let doublePointsActive = false;

SnakeGame.registerBonus({
  id: "double_points",
  name: "Double Points",
  icon: "💠",
  description: "Enables a custom timed effect",
  chance: 0.02,
  duration: 8000,

  apply(game) {
    doublePointsTime = 8000;
    doublePointsActive = true;
  },

  onTick({ dt }) {
    if (doublePointsTime > 0) {
      doublePointsTime = Math.max(0, doublePointsTime - dt);
    }

    doublePointsActive = doublePointsTime > 0;
  }
});
```

This example demonstrates custom timer state. To make the effect change
ordinary food scoring, the game's food-collection logic must also be
extended to consult `doublePointsActive`. The current public API does
not expose a food-scoring callback.

## 6. Localization and Help screen

The game currently has built-in Russian and English translation
dictionaries. The Help screen resolves a bonus's `name` and
`description` by looking up those strings as translation keys. If a key
is not found, the literal value is displayed.

For a custom bonus with the same name in both languages, add the key to
both dictionaries in the game's `translations` object:

``` js
translations.ru.my_bonus_name = "Мой бонус";
translations.en.my_bonus_name = "My Bonus";

translations.ru.my_bonus_description = "Описание бонуса";
translations.en.my_bonus_description = "Bonus description";
```

Then register the bonus using those keys:

``` js
SnakeGame.registerBonus({
  id: "my_bonus",
  name: "my_bonus_name",
  description: "my_bonus_description",
  icon: "🌟",
  chance: 0.03,
  apply(game) {
    game.addScore(20);
  }
});
```

The current Help renderer inserts the `icon` value as HTML. Use trusted,
developer-controlled icon strings (normally emoji); do not put untrusted
user input in this field.


## 7. Language preference API and automatic detection

The game supports Russian (`ru`) and English (`en`). On startup, it chooses the language in this order:

1. A valid saved preference in `localStorage` under `neonSnake.language.v1`.
2. The browser/system language from `navigator.languages[0]`, falling back to `navigator.language`.
3. Russian is selected when the detected language starts with `ru` (for example, `ru-RU`); all other languages fall back to English.

When the player selects **РУС** or **ENG**, the selection is saved in `localStorage` and takes precedence over automatic detection on future visits.

The language preference key is:

```js
const LANGUAGE_KEY = "neonSnake.language.v1";
```

Its stored values are the short language codes `"ru"` and `"en"`.

The current public API does not expose a dedicated `setLanguage()` method. Language switching is handled by the game's interface. To change the language through the UI, use the visible language buttons. Extensions should not modify internal variables directly.

To inspect the stored preference:

```js
const savedLanguage = localStorage.getItem("neonSnake.language.v1");
console.log(savedLanguage); // "ru", "en", or null
```

To clear the player's explicit preference and let the game detect the browser/system language again:

```js
localStorage.removeItem("neonSnake.language.v1");
location.reload();
```

The next startup will detect the browser/system language. This is a browser-side preference and is independent of the encrypted score/statistics save.

## 8. Coordinate system

The arena uses a fixed logical grid:

-   Width: 20 cells
-   Height: 20 cells
-   Valid coordinates: `x = 0..19`, `y = 0..19`
-   Logical canvas size: 600 × 600 pixels
-   Cell size: 30 × 30 pixels

The origin `(0, 0)` is the top-left cell. The x-coordinate increases to
the right; the y-coordinate increases downward.

``` js
SnakeGame.addObstacle({ x: 4, y: 8 });
```

## 9. Lifecycle and execution notes

-   The public API is assigned to `window.SnakeGame` when the game's
    main script executes.
-   `startGame()` creates a new snake, resets the built-in effects and
    obstacles, and starts a new run. It is an internal function, not a
    public API method.
-   A new run resets `speedMultiplier` to `1`.
-   `score`, `snake`, `effects`, and `obstacles` are getters, but the
    returned objects and arrays are live internal references.
-   `registerBonus()` adds a definition to the registry and refreshes
    the Help list.
-   Bonus `onTick` callbacks run during active gameplay ticks.
-   The current API has no public methods for directly setting the
    snake's position, changing its direction, spawning food, ending a
    run, or registering custom collision handlers.

## 10. Security and persistence

The game saves its best score and run count in browser `localStorage`.
It uses Web Crypto API AES-GCM encryption when available.

This should not be treated as secure anti-cheat storage:

-   The encryption key is included in client-side JavaScript.
-   A player can inspect or modify browser storage and game code.
-   Client-side checks cannot guarantee leaderboard integrity.

For a trusted online leaderboard, score validation and storage should be
performed by a server.

## 11. Quick API cheat sheet

``` js
const game = window.SnakeGame;

// Read state
console.log(game.score);
console.log(game.snake);
console.log(game.effects);
console.log(game.obstacles);

// Change the current run
game.addScore(10);
game.addObstacle({ x: 10, y: 5 });
game.addObstacle();
game.removeObstacles();
game.setSpeed(1.25, 4000);

// Register a collectible
game.registerBonus({
  id: "example",
  name: "Example",
  icon: "✨",
  description: "An example custom bonus",
  chance: 0.04,
  duration: 5000,
  color: "#e5a7ff",

  apply(game) {
    game.addScore(30);
  }
});
```

------------------------------------------------------------------------

## 12. Current implementation limitations

This documentation describes the API as it exists in the current HTML
file. The following are useful to know when building extensions:

1.  `duration` is stored in bonus definitions but is not automatically
    applied to custom effects.
2.  `onTick` runs for every registered bonus on every active game tick,
    regardless of whether that bonus has been collected.
3.  `draw` is accepted but is not called by the renderer.
4.  The API does not expose a general custom food-scoring hook,
    collision hook, or game lifecycle event system.
5.  `snake`, `effects`, and `obstacles` expose live internal data.
    Direct mutation is not recommended.
6.  The `setSpeed()` method reuses the built-in Ice Orb timer and HUD
    effect.
7.  Spawn chance is checked only when the game attempts a bonus spawn
    after food collection, not continuously.

These limitations can be addressed in a future API revision by adding a
dedicated effect manager, lifecycle events, renderer hooks, and
validated state mutation methods.
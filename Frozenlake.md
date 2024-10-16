<p align=center>
    <img src="./media/gifs/Frozenlake.gif">
</p>
Frozen lake involves crossing a frozen lake from start to goal without falling into any holes by walking over the frozen lake. The player may not always move in the intended direction due to the slippery nature of the frozen lake.

## Description

The game starts with the player at location [0,0] of the frozen lake grid world with the goal located at far extent of the world e.g. [3,3] for the 4x4 environment.

Holes in the ice are distributed in set locations when using a pre-determined map.

The player makes moves until they reach the goal or fall in a hole.

The lake isn't slippery (unless enabled) so the player may move perpendicular to the intended direction sometimes.

## Action Space

The action space is discrete and represented as a tuple of shape (1,) in the range `{0,3}`. This indicates the direction to move the player.

0. Move left
1. Move down
2. Move right
3. Move up

## Observation Space

The observation is a value representing the player’s current position as current_row \* nrows + current_col (where both the row and col start at 0).

For example, the goal position in the 4x4 map can be calculated as follows: 3 \* 4 + 3 = 15. The number of possible observations is dependent on the size of the map.

## Starting State

Each episode starts with the state [0] (location [0, 0]).

## Rewards

- Reach goal: +1
- Fall in a hole: -1
- Step in ice: 0

## Episode Termination

An episode ends if any of the following occurs:

1. The player falls in a hole.
2. The player reachs the goal.

## Additional Information

This environment provides the following array of info in `get_info()`:

0. The euclidean distance from the player to the goal.

## Arguments

The constructor takes three arguments which are:

0. desc: A custom map (If you dont want a custom map put undefined).
1. map_name: "4x4" or "8x8" or undefined if you defined a custom map.
2. is_slippery: true or false. If true the player will move in intended direction with probability of 1/3 else will move in either perpendicular direction with equal probability of 1/3 in both directions.

```js
const { Frozenlake } = require("gymrl");
const match = new Frozenlake(undefined, "4x4", false);
```

In the above code snippet, we are creating a Frozenlake match with the premade map 4x4 with no slippery

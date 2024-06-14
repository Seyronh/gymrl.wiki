<p align=center>
    <img src="./media/gifs/Snake.gif">
</p>
Snake is a classic game where the player controls a snake that tries to eat apples. Each apple eaten increases the length of the snake. The game ends if the snake crashes into a border wall or itself.

## Description

The game starts with the snake's head and an apple in random locations. The player continues to make moves until the snake collides with a wall or itself.

## Action Space

The action space is discrete and represented as a tuple of shape (1,) in the range `{0,3}`, indicating which direction to move the snake:

* 0: Move up
* 1: Move down
* 2: Move right
* 3: Move left

## Observation Space

The observation space is an array of 8 values:

0. Danger down
1. Danger up
2. Danger right
3. Danger left
4. Food up
5. Food down
6. Food right
7. Food left

The values from 0 to 3 represent the inverse number of spaces the snake has in that direction (0 => all space is free, 1 => no space (obstacle)).

The values from 4 to 7 represent the relative position of the food from the snake's head.

## Starting State

Each episode starts with the snake's head and the apple in random locations.

## Rewards

* Reach apple: +1
* Collides: -1
* Nothing happens: 0

## Episode Termination

An episode ends if any of the following occurs:

1. The snake moves into a border wall.
2. The snake moves into itself.

## Additional Information

This environment does not provide any extra information in the `step()` or `get_info()` methods.

## Arguments

The constructor takes one argument which represents the size of the map.

```js
const {Snake} = require('gymrl')
const match = new Snake(10)
```

In the above code snippet,`10` represents the size of the map,In this case the map is `10x10`
<p align=center>
    <img src="./gifs/Fourinarow.gif">
</p>
Fourinarow is a classic game where the player controls either the yellow pieces or the red pieces. The objective is to form a line of four identical pieces.

## Description

The game begins with a blank 6x7 board. Players take turns dropping pieces in each column until the board is filled or one of the players wins.

## Action Space

The action space is discrete and represented as a tuple of shape (1,) in the range `{0,6}`. This indicates the position on the board where the piece will be dropped.

## Observation Space

The observation space is a 2D array with shape 6x7. Each 1D array contains 7 values that are 0 in blank spaces,1 in yellow pieces and 2 in red pieces

## Starting State

Each episode starts with an empty 6x7 board.

## Rewards

* Win: +1
* Invalid move(placing a piece in a full column): -1
* No change: 0

## Episode Termination

An episode ends if any of the following occurs:

1. The board is filled with pieces and no one wins (Draw).
2. One of the players gets four pieces in a row.

## Additional Information

This environment does not provide any extra information in the `step()` or `get_info()` methods.

## Arguments

The constructor dont have any arguments.

```js
const {Fourinarow} = require('gymrl')
const match = new Fourinarrow()
```
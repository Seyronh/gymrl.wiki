<p align=center>
    <img src="./media/gifs/TicTacToe.gif">
</p>
TicTacToe is a classic game where the player controls either the X or the O. The objective is to form a line of three identical pieces.

## Description

The game begins with a blank 3x3 board. Players take turns placing pieces until the board is filled or one of the players wins.

## Action Space

The action space is discrete and represented as a tuple of shape (1,) in the range `{0,8}`. This indicates the position on the board where the piece will be placed.

## Observation Space

The observation space is a 2D array with shape 3x9. Each 1D array contains nine values of zero or one:

1. This array contains 1s in the positions occupied by Xs and 0s elsewhere.
2. This array contains 1s in the positions occupied by Os and 0s elsewhere.
3. This array contains 1s in the blank spaces and 0s elsewhere.

## Starting State

Each episode starts with an empty 3x3 board.

## Rewards

* Win: +1
* Lose: -1
* No change: 0

## Episode Termination

An episode ends if any of the following occurs:

1. The board is filled with pieces and no one wins (Draw).
2. One of the players gets three pieces in a row.

## Additional Information

This environment provides the following array of info in `get_info()` (1:X 2:O):

0. The status of the match (1|2|In progress|Draw)
1. 0 if the move was valid or 1 if the move was invalid

## Arguments

The constructor takes one argument which represents if the Agent is X or O. `False` represents X and `True` represents O.

```js
const {TicTacToe} = require('gymrl')
const match = new TicTacToe(false)
```

In the above code snippet, `false` makes the Agent be the X.
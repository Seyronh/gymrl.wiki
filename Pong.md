## Description

This enviroment is a classic Pong match.

## Action Space

The action space is discrete and represented as a tuple of shape (1,) within the range `{0,2}`. Each number corresponds to a specific movement:

0. Go up
1. Stay still
2. Go down

## Observation Space

The observation space is an array with 6 values.

0. The player1 Y coord
1. The player2 Y coord
2. The ball X coord
3. The ball Y coord
4. The ball X direction
5. The ball Y direction

## Starting State

Each episode begins with the player 1 at (0,5) and player 2 at (10,5) and the ball at (5,5) with a random direction.

## Rewards

The reward system is as follows:

* Player wins: +1
* Player looses: -1
* Nothing happens: 0

## Episode Termination

An episode ends if any of the following occurs:

1. The ball hits the left or right border.

## Additional Information

This environment does not provide any extra information in the `step()` or `get_info()` methods.

## Arguments

The constructor takes one argument:

0. `player`: Boolean that indicates if the Agent is playing as player 1 (left paddle) or player 2 (right paddle)
1. `difficulty`: Number between 0 and 1 that indicates the difficulty of the AI playing against the Agent

Difficulty is just the inverse of the probability of taking the right action to reflect the ball.

For example: if difficulty is set to 0.2 the AI will take 80% random movements and 20% right movements.

```js
const {Pong} = require('gymrl')
const match = new Pong(false,0.2)
```
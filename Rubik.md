## Description

This enviroment involves solving a 3x3 Rubik's cube from a random starting state. The game begins with a cube that has had `N` steps applied to it, where `N` is a number passed to the constructor.

## Action Space

The action space is discrete and represented as a tuple of shape (1,) within the range `{0,11}`. Each number corresponds to a specific movement:

0. U
1. U'
2. D
3. D'
4. R
5. R'
6. L
7. L'
8. F
9. F'
10. B
11. B'

For more information about what these letters represent, please [click here](https://jperm.net/3x3/moves).

## Observation Space

The observation space is an array representing the six faces of the cube, each with nine values. It is represented as (6,9).

## Starting State

Each episode begins with a randomly scrambled cube, with `N` steps applied to it.

## Rewards

The reward system is as follows:

* Resolving the cube: +1
* Reaching `maxSteps`: -1
* Stepping on ice: 0

Here, `maxSteps` refers to the number of movements applied to the cube to scramble it.

## Episode Termination

An episode ends if any of the following occurs:

1. The cube is solved.
2. The `maxSteps` are reached.

## Additional Information

This environment provides the following array of information in `get_info()`:

0. The remaining steps.

## Arguments

The constructor takes one argument:

0. `steps`: The number of random steps applied to the cube from a solved state to scramble it.

```js
const {Rubik} = require('gymrl')
const match = new Rubik(10) // Applies 10 random movements to scramble the cube.
```

In the above code snippet, `10` determines the `maxSteps` and the random movements applied to the cube.
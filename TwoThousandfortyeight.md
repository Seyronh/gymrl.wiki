## Description

This environment involves merging tiles to achieve greater numbers.

## Action Space

The action space is discrete and represented as a tuple of shape (1,) within the range `{0,3}`. Each number corresponds to a specific movement:

0. Up  
1. Down  
2. Left  
3. Right  

## Observation Space

The observation space is an array (4x4) representing the tile numbers.

## Starting State

Each episode begins with a randomly generated tile set consisting of the numbers 2 or 4.

## Rewards

The reward is calculated based on the merged tiles. Merging two tiles of value 2 results in a tile of value 4 as a reward.

## Episode Termination

An episode ends if there is no possible movement that merges tiles in a full tile set.

## Additional Information

This environment provides no additional information.

## Arguments

The constructor takes no arguments.

```js
const {TwoThousandfortyeight} = require('gymrl')
const match = new TwoThousandfortyeight()
```
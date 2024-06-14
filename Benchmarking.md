# Benchmarking

This page talks about how to benchmark the different enviroments in the library

## Command

The package.json adds a benchmark command that can be executed with the following parameters:

1. **env:** Defines the enviroment to benchmark (defaults to all)
2. **times:** Defines the times to benchmark the enviroment (defaults to 1000)

The order doesn't matter

## Enviroments

1. snake
2. frozenlake
3. rubik
4. tictactoe
5. pong
6. 2048
7. fourinarow

The names are **case-sensitive**

## Examples

Benchmarking all the enviroments 1500 times using bun

```sh
bun benchmark times:1500
```

Benchmarking Snake enviroment 500 times using bun

```sh
bun benchmark times:500 env:snake
```

## Personal Benchmarking

This are the benchmarkings made in my own computer for every Enviroment with times:1000

### 2048
<p>
    <img src="./media/imgs/2048.png">
</p>

### frozenlake
<p>
    <img src="./media/imgs/frozenlake.png">
</p>

### snake
<p>
    <img src="./media/imgs/snake.png">
</p>

### tictactoe
<p>
    <img src="./media/imgs/tictactoe.png">
</p>

### rubik
<p>
    <img src="./media/imgs/rubik.png">
</p>

### pong
<p>
    <img src="./media/imgs/pong.png">
</p>

### fourinarow
<p>
    <img src="./media/imgs/fourinarow.png">
</p>
# `interface Dice`

A set of dice.

## Extends/Implements
- [`DiceExpr`](./API-Docs:-DiceExpr)

## Properties

### `val lhsExpr: DiceExpr`
The expression on the left-hand side of this die.

### `val rhsExpr: DiceExpr`
The expression on the right-hand side of this die.

### `val lhs: EvalResult`
The result of evaluating the expression on the left-hand side of this die. Should be lazy.

### `val rhs: EvalResult`
The result of evaluating the expression on the right-hand side of this die. Should be lazy.

### `val count: Int`
The number of dice in this set. Should be lazy if it involves evaluating `lhs`.

### `val sides: Int`
The number of sides on this die. Should be lazy if it involves evaluating `rhs`.

## Methods

### `fun roll(): List<Int>`
Generate a list of random integers created by rolling this die.

### `fun rollResult(): RollResult`
Generate a `RollResult` by rolling this die.

## Implementing Types
| Name | Description | Extends/Implements
| :--- | :--- | :---
| [`class Dice.Impl`](./API-Docs:-Dice.Impl) | A set of dice | `Dice`
| [`sealed class DiceFn`](./API-Docs:-DiceFn) | A dice modifier function | `Dice`

## See Also
- [`data class EvalResult`](./Api-Docs:-EvalResult)
- [`data class RollResult`](./API-Docs:-RollResult)
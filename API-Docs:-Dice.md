# `interface Dice`

A set of dice.

## Extends/Implements
- [`DiceExpr`](./API-Docs:-DiceExpr)

## Properties
| Name | Type | Description
| :--- | :--- | :---
| `lhsExpr` | `DiceExpr` | The expression on the left-hand side of this die.
| `rhsExpr` | `DiceExpr` | The expression on the right-hand side of this die.
| `lhs` | `EvalResult` | The result of evaluating the expression on the left-hand side of this die.
| `rhs` | `EvalResult` | The result of evaluating the expression on the right-hand side of this die.
| `count` | `Int` | The number of dice in this set.
| `sides` | `Int` | The number of sides on this die.

## Methods

### `fun roll(): List<Int>`
Generate a list of random integers created by rolling this die.

### `fun rollResult(): RollResult`
Generate a `RollResult` by rolling this die.

## Inner Types
| Name | Description | Extends/Implements
| :--- | :--- | :---
| [`class Dice.Impl`](./API-Docs:-Dice.Impl) | A set of dice. For internal use only. | `Dice`

## Implementing Types
| Name | Description | Extends/Implements
| :--- | :--- | :---
| [`class Dice.Impl`](./API-Docs:-Dice.Impl) | A set of dice. For internal use only. | `Dice`
| [`sealed class DiceFn`](./API-Docs:-DiceFn) | A dice modifier function | `Dice`

## See Also
- [`data class EvalResult`](./Api-Docs:-EvalResult)
- [`data class RollResult`](./API-Docs:-RollResult)
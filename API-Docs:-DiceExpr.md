# `interface DiceExpr`

An expression.

## Methods

### `fun eval(): EvalResult`
- **Returns:** `EvalResult` The result of evaluating this expression

## Implementing Types
| Name | Description | Extends/Implements
| :--- | :--- | :---
| [`interface Dice`](./API-Docs:-Dice) | A set of dice | `DiceExpr`
| [`data class Const`](./API-Docs:-Const) | A constant value | `DiceExpr`
| [`sealed class BinaryOp`](./API-Docs:-BinaryOp) | A binary operator like `+` or `*` | `DiceExpr`

## See Also
- [`data class EvalResult`](./Api-Docs:-EvalResult)
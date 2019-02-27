## Top-Level Types

| Name | Description | Extends/Implements
| :--- | :--- | :---
| [`object DiceParser`](./API-Docs:-DiceParser) | The main interface for parsing expressions |
| [`interface Result<T: DiceExpr>`](./API-Docs:-Result) | The result of an expression |
| [`data class EvalResult`](./API-Docs:-EvalResult) | The result of an expression | `Result<DiceExpr>`
| [`data class RollResult`](./API-Docs:-RollResult) | The result of a dice roll | `Result<Dice>`
| [`interface DiceExpr`](./API-Docs:-DiceExpr) | An expression |
| [`interface Dice`](./API-Docs:-Dice) | A set of dice | `DiceExpr`
| [`class Dice.Impl`](./API-Docs:-Dice.Impl) | A set of dice | `Dice`
| [`data class Const`](./API-Docs:-Const) | A constant value | `DiceExpr`
| [`sealed class BinaryOp`](./API-Docs:-BinaryOp) | A binary operator like `+` or `*` | `DiceExpr`
| [`class BinaryOp.Add`](./API-Docs:-BinaryOp.Add) | The `+` operator | `BinaryOp`
| [`class BinaryOp.Sub`](./API-Docs:-BinaryOp.Sub) | The `-` operator | `BinaryOp`
| [`class BinaryOp.Mul`](./API-Docs:-BinaryOp.Mul) | The `*` operator | `BinaryOp`
| [`class BinaryOp.Div`](./API-Docs:-BinaryOp.Div) | The `/` operator | `BinaryOp`
| [`class BinaryOp.Mod`](./API-Docs:-BinaryOp.Mod) | The `%` operator | `BinaryOp`
| [`class BinaryOp.Pow`](./API-Docs:-BinaryOp.Pow) | The `^` operator | `BinaryOp`
| [`class BasicDice`](./API-Docs:-BasicDice) | Simple dice | `Dice.Impl`
| [`class FateDice`](./API-Docs:-FateDice) | Fate dice | `Dice.Impl`
| [`sealed class DiceFn`](./API-Docs:-DiceFn) | A dice modifier function | `Dice`
| [`class DiceFn.Explode`](./API-Docs:-DiceFn.Explode) | Exploding dice | `DiceFn`
| [`class DiceFn.Advantage`](./API-Docs:-DiceFn.Advantage) | Dice with advantage | `DiceFn`
| [`class DiceFn.Disadvantage`](./API-Docs:-DiceFn.Disadvantage) | Dice with disadvantage | `DiceFn`
# `object DiceParser`

The main interface for parsing expressions.

## Methods

### `fun parse(from: String): DiceExpr`
Parse a string into a `DiceExpr`. Throws a `DiceParserException` on syntax errors.

## Inner Types
| Name | Description | Extends/Implements
| :--- | :--- | :---
| [`class DiceParserException`](./Api-Docs:-DiceParser.DiceParserException) | A parsing exception | `Exception`

## See Also
- [`interface DiceExpr`](./Api-Docs:-DiceExpr)
## `object DiceParser`

The main interface for parsing expressions.

### Methods

#### `fun parse(from: String): DiceExpr`
- **Parameters:**
  - `from: String` The dice expression to parse
- **Returns:** [`DiceExpr`](./Api-Docs:-DiceExpr) The parsed expression
- **Throws:** [`DiceParserException`](./Api-Docs:-DiceParser.DiceParserException)

Parses a string into a [`DiceExpr`](./Api-Docs:-DiceExpr).

### Inner Types
| Name | Description | Extends/Implements
| :--- | :--- | :---
| [`class DiceParserException`](./Api-Docs:-DiceParser.DiceParserException) | A parsing exception | `Exception`
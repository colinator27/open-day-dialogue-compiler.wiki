**This document applies to file format version 4.**

Following is the list of opcodes for instructions.

#### Action-less instructions
These instructions do not do anything when run, but have (important) use cases.

- Nop (`0x00`, operands: 0)
   - Does nothing.
- Label (`0x01`, operands: 1)
   - Signifies a label.
   - Operand 1: label id

#### Stack operations
- Push (`0xA0`, operands: 1)
   - Pushes a value onto the stack.
   - Operand 1: value id
- Pop (`0xA1`, operands: 0)
   - Pop the top value off of the stack.
- Convert (`0xA2`, operands: 1)
   - Convert a value on the top of the stack to another value.
   - Mainly unused.
   - Operand 1: New type, of `Value.Type`
- Duplicate (`0xA3`, operands: 0)
   - Pushes a copy of the top value of the stack to the stack (duplicating it).

#### Builtin operator opcodes (operate on stack values):
- BOAdd (`0xC0`, operands: 0)
   - Builtin operator: Add (`+`)
- BOSub (`0xC1`, operands: 0)
   - Builtin operator: Subtract (`-`)
- BOMul (`0xC2`, operands: 0)
   - Builtin operator: Multiply (`*`)
- BODiv (`0xC3`, operands: 0)
   - Builtin operator: Divide (`/`)
- BOMod (`0xC4`, operands: 0)
   - Builtin operator: Modulus (`%`)
- BOEqual (`0xC5`, operands: 0)
   - Builtin operator: Equal (`==`)
- BONotEqual (`0xC6`, operands: 0)
   - Builtin operator: Equal (`!=`)
- BOGreater (`0xC7`, operands: 0)
   - Builtin operator: Greater than (`>`)
- BOGreaterEqual (`0xC8`, operands: 0)
   - Builtin operator: Greater than or equal (`>=`)
- BOLessThan (`0xC9`, operands: 0)
   - Builtin operator: Less than (`<`)
- BOLessThanEqual (`0xCA`, operands: 0)
   - Builtin operator: Less than or equal (`<=`)
- BONegate (`0xCB`, operands: 0)
   - Builtin operator: Unary negate (`-`)
- BOOr (`0xCC`, operands: 0)
   - Builtin operator: Or comparison (`||`)
- BOXor (`0xCD`, operands: 0)
   - Builtin operator: Xor comparison (`^^`)
- BOAnd (`0xCE`, operands: 0)
   - Builtin operator: And comparison (`&&`)
- BOInvert (`0xCF`, operands: 0)
   - Builtin operator: Unary invert (`!`)

#### Scene opcodes:
- Jump (`0xB0`, operands: 1)
   - Unconditionally jumps to a label.
   - Operand 1: label id
- Exit (`0xB1`, operands: 0)
   - Exits the current scene
- TextRun (`0xB2`, operands: 1)
   - Runs a string of dialogue, halting execution until user input.
   - Operand 1: string id
- CommandRun (`0xB3`, operands: 1)
   - Runs a command
   - Operand 1: command id
- SetVariable (`0xB4`, operands: 1)
   - Assign a variable a value.
   - Uses top value on stack.
   - Operand 1: variable name string id
- CallFunction (`0xB5`, operands: 1)
   - Call a function that is not built in.
   - Beforehand, arguments are pushed as well as the argument count (argument count ends up at the top of the stack).
   - Operand 1: function name string id
- JumpTrue (`0xB6`, operands: 1)
   - Jumps to a label if the top value on the stack evaluates to true.
   - Pops the value off of the stack.
   - Operand 1: label id
- JumpFalse (`0xB7`, operands: 1)
   - Jumps to a label if the top value on the stack evaluates to false.
   - Pops the value off of the stack.
   - Operand 1: label id
- BeginChoice (`0xB8`, operands: 0)
   - Tells the interpreter that it should be ready to read in new dialogue choices.
   - Clears old choices from memory if they haven't been cleared already.
- Choice (`0xB9`, operands: 2)
   - Adds a choice to the choice list
   - Operand 1: text string id
   - Operand 2: label id (to jump to if selected)
- ChoiceTrue (`0xBA`, operands: 2)
   - Adds a choice to the choice list if the top value on the stack evaluates to true.
   - Operand 1: text string id
   - Operand 2: label id (to jump to if selected)
- ChoiceSelection (`0xBB`, operands: 1)
   - Presents the choices to the user, and halts execution until user input.
   - In the case that no choices are available, it jumps straight to the end of the block.
   - Operand 1: end label id
- MakeArray (`0xBC`, operands: 1)
   - Initializes and pushes a new, empty array to the stack.
   - All indices default to `undefined`.
   - Operand 1: length of array to allocate
- SetArrayIndex (`0xBD`, operands: 0)
   - Sets an index in an array to a value.
   - On the top of the stack is the index to assign, followed by the value to set to, followed by the array.
   - In the end, it pops off the index and value to set to (that were pushed to the stack beforehand). After it is run, the top of the stack is the modified array.
- PushArrayIndex (`0xBE`, operands: 0)
   - Pushes a value at an index in an array to the stack.
   - On the top of the stack is the index, followed by the array.
- PushVariable (`0xBF`, operands: 1)
   - Pushes a variable's value to the stack.
   - Operand 1: variable name string id
- DebugLine (`0xD0`, operands: 1)
   - Indicates what line the program is running at, from the source code.
   - Not always present, as you need `-d` or `--debug` flag on the compiler.
   - Operand 1: line number

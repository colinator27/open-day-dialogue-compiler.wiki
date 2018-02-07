Here is the list of opcodes:
- Nop (`0x00`, operands: 0)
   - Does nothing.
- Label (`0x01`, operands: 1)
   - Signifies a label.
   - Operand 1: label id
- Push (`0xA0`, operands: 1)
   - Pushes a value onto the stack.
   - Operand 1: value id
- Pop (`0xA1`, operands: 0)
   - Pop the top value off of the stack.
- Convert (`0xA2`, operands: 1)
   - Convert a value on the top of the stack to another value.
   - Mainly unused.
   - Operand 1: New type, of `Value.Type`

*work in progress, incomplete*
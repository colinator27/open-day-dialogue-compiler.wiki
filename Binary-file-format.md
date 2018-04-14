The file format that gets output and read by the game is pretty simple. Look at `BytecodeWriter.cs` for the code that handles writing it. The following sections are in order of how they are written to the file.

The file uses the little-endian byte order.

Something to note is that namespaces is not something the interpreter ever has to worry about. The compiler expands every symbol to its full name/path.

**This document applies to file format version 4.**

## Header
The header is very simple: a 4-byte ASCII (technically written as UTF8 but can be treated as ASCII) text of "OPDA".

In hex, that is 0x4F504441.

### File version
As of version 3 of the file format, there is a unsigned 32-bit integer indicating the format version, directly after the "OPDA" header.

## String table
The string table holds every string used in a program, and is referenced constantly.

It begins with a (signed) 32-bit integer: the count of strings in the table.

Following is each entry, the count being the count of strings in the table, with the following format:
- Unsigned 32-bit integer: string ID
- UTF8 formatted, (1-byte) zero-terminated string: string contents

## Value table
The value table holds every constant value in the program, with usually few strings.

It begins with a (signed) 32-bit integer: the count of values in the table.

Following is each entry, the count being the count of values in the table, with the following format:
- Unsigned 32-bit integer: value ID
- Unsigned 16-bit integer: value type (of `Value.Type`)
- Contents of the value
   - For strings, raw identifiers, and variables: Unsigned 32-bit integer: string ID
   - For Int32 values: Signed 32-bit integer: value
   - For Double values: 64-bit floating-point number (double): value
   - For Boolean values: 1-byte boolean: value
   - **Arrays are never written to a binary file, meaning that the interpreter does not have to read them.**

## Definitions
This contains the definitions from the whole program.

It begins with a (signed) 32-bit integer: the count of definitions.

Following is each entry, the count being the count of definitions, with the following format:
- Unsigned 32-bit integer: key string ID
- Unsigned 32-bit integer: value ID

## Command table
The command table holds every (scene) command that is used in the code, not to be confused with the instructions.

It begins with a (signed) 32-bit integer: the count of commands.

Following is each entry, the count being the count of commands, with the following format:
- Unsigned 32-bit integer: command ID
- Unsigned 32-bit integer: command name string ID
- Signed 32-bit integer: argument count
- Arguments of length "argument count"
   - Unsigned 32-bit integer: value ID

## Scenes
This holds all of the scene's names and their references to bytecode.

It begins with a (signed) 32-bit integer: the count of scenes.

Following is each entry, the count being the count of scenes, with the following format:
- Unsigned 32-bit integer: name string ID
- Unsigned 32-bit integer: bytecode label ID

## Bytecode
This holds the actual instructions of code.

It begins with a (signed) 32-bit integer: the count of instructions.

Following is each instruction, the count being the count of instructions, with the following format:
- Byte: opcode
- The operands. Sometimes there is only one operand, sometimes two, and sometimes none. It depends on the opcode.
   - Unsigned 32-bit integer: operand1
   - Unsigned 32-bit integer: operand2

# Further information
To see what the opcodes are, how many operands they have, what they do, etc., go to the 'Opcodes' page.
##Instructions

### Move and No-operation

Name | ID | Operators | Description
--- | --- | --- | ---
NOP | 0 | 0 | Does nothing
MOV | 1 | 2 | Moves data from left operand to right operand.


### Compare and Jumps

Name | ID | Operators | Description
--- | --- | --- | ---
CMP | 10 | 2 | Compare left and right operator, updates zero and sign flags.
JMP | 11 | 1 | Unconditional jump to address.
JE | 12| 1| Jump if zero flag is set.
JNE |13 |1| Jump if zero flag is not set.
JL |14|1| Jump if less than
JLE |15|1| Jump if less than or equal
JG |16|1| Jump if greater than
JG |17|1| Jump if greater than or equal
JC|18|1| Jump if carry flag is set
JCC|19|1| Jump if carry flag is clear
CAL|20|1| Jump to address and push current program counter to stack
RET|21|1| Jump back to address on stack (For use after a CAL instruction)


### Stack operations
PUB
PUW
POB
POW
PUA
POA

### MATHS
ADD
SUB
MUL
DIV
INC
DEC
SHL
SHR

### Bitwise operations / logic
AND
OR
XOR
NOT
TEST

### Flag operations
CLC
CLZ
CLS
CLB

### MISC
SYS
BRK

Name | Operators | Description
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3
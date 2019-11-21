### LEGENDA:


RD = DESTINATION REGISTER


RS, RT = SOURCE OPERAND REGISTERS


RA = RETURN ADDRESS REGISTER (R31)


PC = PROGRAM COUNTER


ACC = 64-BIT ACCUMULATOR


LO, HI = ACCUMULATOR LOW (ACC31:0) AND HIGH (ACC63:32) PARTS


± = SIGNED OPERAND OR SIGN EXTENSION


∅ = UNSIGNED OPERAND OR ZERO EXTENSION


:: = CONCATENATION OF BIT FIELDS


R2 = MIPS32 RELEASE 2 INSTRUCTION


DOTTED = ASSEMBLER PSEUDO-INSTRUCTION

### MIPS

| ARITHMETIC     | OPERATIONS                   |
|----------------|------------------------------|
| ADD RD, RS, RT | RD = RS + RT (OVERFLOW TRAP) |
| SUB RD, RS, RT | RD = RS – RT (OVERFLOW TRAP) |
| MUL RD, RS, RT | RD = RSxRT                   |
| DIV RS, RT     | LO = RS / RT; ΗΙ = RS MOD RT |

#### Esempio add, move

.global _start 

_start:	

		add $t1, $zero, 4    #Uso l'add per fare il mov

		add $t2, $zero, 4    #Uso l'add per fare il mov

		add $t0, $t2, $t1    #Un add vero e proprio



| LOGICAL        | OPERATIONS   |
|----------------|--------------|
| AND RD, RS, RT | RD = RS & RT |
| OR RD, RS, RT  | RD = RS | RT |
| XOR RD, RS, RT | RD = RS ⊕ RT |
| NOT RD, RS     | RD = ~RS     |


| SHIFT              |                   |
|--------------------|-------------------|
| SLL RD, RS, SHIFT5 | RD = RS << SHIFT5 |
| SRA RD, RS, SHIFT5 | RD = RS>> SHIFT5  |

### X86

| ARITHMETIC |              |
|:----------:|--------------|
|     ADD    | reg, reg     |
|     ADD    | reg, mem     |
|     ADD    | mem, reg     |
|     ADD    | reg, con     |
|     ADD    | mem, con     |
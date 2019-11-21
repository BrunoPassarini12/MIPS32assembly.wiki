### LEGENDA MIPS:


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

### ADD

| ARITHMETIC     | OPERATIONS                   |
|----------------|------------------------------|
| ADD RD, RS, RT | RD = RS + RT (OVERFLOW TRAP) |
| SUB RD, RS, RT | RD = RS – RT (OVERFLOW TRAP) |
| MUL RD, RS, RT | RD = RSxRT                   |
| DIV RS, RT     | LO = RS / RT; ΗΙ = RS MOD RT |

Nell'operazione di somma gli operandi possono essere solo indirizzi di registri di sistema (i quali possono contenere costanti o variabili).

Nell'Assembly MIPS non c'è l'operazione mov, per cui è necessario (ad esempio) muovere t1 in t0 facendo una add:

	add $t0, $zero, $t1

(poiché facendo l'add il risultato viene memorizzato nel primo operando).

### SUB

La stessa cosa che succede con l'operazione add avviene con la sub, ovviamente però facendo la sottrazione e non la sommma.


##### Esempio add, move

.global _start 

_start:	

		add $t1, $zero, 4    #Uso l'add per fare il mov

		add $t2, $zero, 4    #Uso l'add per fare il mov

		add $t0, $t2, $t1    #Un add vero e proprio

#### MUL

La moltiplicazione tra interi ha nome mul. 

Ci possono essere due operandi, nel quale caso il risultato va salvato nel registro.

Nel caso in cui gli operandi sono 3: la moltiplicazione avviene tra il secondo e il terzo, il risultato di essa viene memorizzato nel primo (che deve quindi obbligatoriamente essere un registro).

Il terzo operando deve, invece, essere sempre una costante.

La moltiplicazione 4x4 ha risultato 10, poiché esso è in rappresentazione esadecimale.

#### DIV

La divisione ha solo due operandi, perché il risultato di essa viene memorizzato nel registro LO e il modulo della divisione intera nel registro HI.

| LOGICAL        | OPERATIONS   |
|----------------|--------------|
| AND RD, RS, RT | RD = RS & RT |
| OR RD, RS, RT  | RD = RS | RT |
| XOR RD, RS, RT | RD = RS ⊕ RT|
| NOT RD, RS     | RD = ~RS     |


| SHIFT              |                   |
|--------------------|-------------------|
| SLL RD, RS, SHIFT5 | RD = RS << SHIFT5 |
| SRA RD, RS, SHIFT5 | RD = RS>> SHIFT5  |

### x86

### LEGENDA x86:

<img width="360" alt="Cattura" src="https://user-images.githubusercontent.com/57752010/69348769-030c4a00-0c77-11ea-856a-3bc3647b23fe.PNG">

#### ADD

| ARITHMETIC |              |
|:----------:|--------------|
|     ADD    | reg, reg     |
|     ADD    | reg, mem     |
|     ADD    | mem, reg     |
|     ADD    | reg, con     |
|     ADD    | mem, con     |

Nell'operazione di somma gli operandi possono essere: un registro, un indirizzo di memoria o una costante.

#### SUB

La stessa cosa che succede con l'operazione add avviene con la sub, ovviamente però facendo la sottrazione e non la sommma.

#### IMUL

| ARITHMETIC |                   |
|:----------:|-------------------|
|    IMUL    | reg32, reg32      |
|    IMUL    | reg32, mem        |
|    IMUL    | reg32, reg32, con |
|    IMUL    | reg32, mem, con   |

Ci sono sempre tre operandi, dei quali uno è il registro in cui viene memorizzato il risultato.

#### IDIV

| ARITHMETIC |       |
|:----------:|-------|
|    IDIV    | reg32 |
|    IDIV    |  mem  |

E' uguale per MIPS e x86.

#### AND

| LOGICAL |            |
|:-------:|------------|
|   AND   | reg, reg   |
|   AND   | reg, mem   |
|   AND   | mem, reg   |
|   AND   | reg, con   |
|   AND   | mem, con   |

#### OR

| LOGICAL |            |
|:-------:|------------|
|    OR   | reg, reg   |
|    OR   | reg, mem   |
|    OR   | mem, reg   |
|    OR   | reg, con   |
|    OR   | mem, con   |

#### XOR

| LOGICAL |            |
|:-------:|------------|
|   XOR   | reg, reg   |
|   XOR   | reg, mem   |
|   XOR   | mem, reg   |
|   XOR   | reg, con   |
|   XOR   | mem, con   |

#### NOT

| LOGICAL |     |
|:-------:|-----|
|   NOT   | reg |
|   NOT   | mem |
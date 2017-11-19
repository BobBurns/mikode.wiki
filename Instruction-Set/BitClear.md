**BitClear**

Operation:

SREG(b) <- 0

Syntax:

`BitClear b`

Opcode:

`1001 0100 1bbb 1000`

Status Reg:

`- T - S V N Z C`

`x x x x x x x x`

**Additional Notes:**

Clear Flag in Status Register


Example:

```s
BitClear 2 ; clear Overflow flag
```
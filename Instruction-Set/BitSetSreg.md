**BitSetSreg**

Operation:

SREG(b) <- 1

Syntax:

`BitSetSreg b`

Opcode:

`1001 0100 0bbb 1000`

Status Reg:

`- T - S V N Z C`

`- x - x x x x x`

**Additional Notes:**

Set Bit in Status Register

Example:

```s
BitSetSreg 4
```


**AddImmWord**

Operation:

Rd <- Rd+1:Rd + K

Syntax:

`AddImmWord Rd+1:Rd,K`

Opcode:

`1001 0110 KKdd KKKK`

Status Reg:

`I T H S V H Z C`

`- - - x x x x x`

**Additional Notes:**

Register Pair can only be R15:R14 R13:R12 R11:R10

Value (K) < 64

Example:

```s
LoadImm    xL,0x00
LoadImm    xH,0x10
AddImmWord xH:xL,2
LoadIndX   r10,X
```


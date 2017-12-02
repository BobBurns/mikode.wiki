**SkipBitRegClr**

Operation:

If Rr(b) == 0 then skip next instruction

Syntax:

`SkipBitRegClr Rr,b`

Opcode:

`1111 1100 rrrr 0bbb`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Skip next instruction if bit in register is 0


Example:

```s
SkipBitRegClr	r10,7
Jump		collision
NOP		; no collision
```




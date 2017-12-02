**SkipBitRegSet**

Operation:

If Rr(b) == 1 then skip next instruction

Syntax:

`SkipBitRegSet Rr,b`

Opcode:

`1111 1110 rrrr 0bbb`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Skip next instruction if bit in register is 1


Example:

```s
SkipBitRegSet	r10,7
Jump		collision ; bit 7 is cleared
NOP		; no collision
```





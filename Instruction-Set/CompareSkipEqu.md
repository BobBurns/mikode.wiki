**CompareSkipEqu**

Operation:

If Rd = Rr then skip next instruction 

Syntax:

`CompareSkipEqu Rd,Rr `

Opcode:

`0001 0000 dddd rrrr`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**


Example:

```s
LoadImm		r11,0x0d
CompareSkipEqu 	r11,r12
Jump		collision
Nop		; no collision
```




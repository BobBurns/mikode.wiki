**CompareImm**

Operation:

Rd - K

Syntax:

`CompareImm Rd,K `

Opcode:

`0011 KKKK dddd KKKK`

Status Reg:

`- T - S V N Z C`

`- - - x x x x x`

**Additional Notes:**

Compare immediate value

Example:

```s
CompareImm 	r11,0xff
BranchNotEqu	do_someth	; branch if R11 doesn't equal 0xff
```




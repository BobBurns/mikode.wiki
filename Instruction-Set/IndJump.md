**IndJump**

Operation:

Jump to address referenced in yH:yL

Syntax:

`IndJump `

Opcode:

`1001 0100 0000 1001`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**


Example:

```s
LoadDirect	r14,calltable ; low byte first
LoadDirect	r15,calltable+1
IndJump		; Jump to address in call table
```




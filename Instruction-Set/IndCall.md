**IndCall**

Operation:

Call Subroutine at address referenced in yH:yL

Syntax:

`IndCall `

Opcode:

`1001 0101 0000 1001`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Return address is pushed on the stack

Example:

```s
LoadDirect	r14,calltable ; low byte first
LoadDirect	r15,calltable+1
IndCall		;Call address pointed to in r15:r14
```



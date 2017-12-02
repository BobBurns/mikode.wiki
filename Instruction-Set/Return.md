**Return**

Operation:

PC(15:0) <- Stack

Syntax:

`Return`

Opcode:

`1001 0101 0000 1000`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Return from Call. Return address is popped off the 
stack, and put into program counter

Example:

```s
Return
```






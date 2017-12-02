**Pop**

Operation:

Rd <- Stack

Syntax:

`Pop Rd`

Opcode:

`1001 0000 dddd 1111`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Register is Popped off the stack, and the Stack Pointer is incremented 1.

Example:

```s
Pop	r12
```




**Call**

Operation:

PC <- K

Syntax:

`Call k`

Opcode:

`1001 0100 0000 1110 kkkk kkkk kkkk kkkk`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Push return address on the stack and Jump to label

Example:

```s
Call mysub
```


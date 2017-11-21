**BitStoreT**

Operation:

T <- Rd(b)

Syntax:

`BitStoreT Rd,b`

Opcode:

`1111 1010 dddd 0bbb`

Status Reg:

`- T - S V N Z C`

`- x - - - - - -`

**Additional Notes:**

Store bit b from Register into the T flag

Example:

```s
BitStoreT r0,4
```



**Swap**

R(7:4) <- R(3:0), R(3:0) <- R(7:4)

Syntax:

`Swap Rd`

Opcode:

`1001 0100 dddd 0010`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Swaps high and low nibbles in a register.

Example:

```s
Swap	r11
```





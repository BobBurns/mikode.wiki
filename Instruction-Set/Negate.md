**Negate**

Operation:

Rd <- ~Rd + 1

Syntax:

`Negate Rd`

Opcode:

`1001 0100 dddd 0001`

Status Reg:

`- T - S V N Z C`

`- - - x x x x x`

**Additional Notes:**

Twos compliment of Rd. 0x80 is left unchanged.


Example:

```s
Negate r11 
```


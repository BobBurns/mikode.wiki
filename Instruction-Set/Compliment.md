**Compliment**

Operation:

Rd <- ~Rd

Syntax:

`Compliment Rd`

Opcode:

`1001 0100 dddd 0000`

Status Reg:

`- T - S V N Z C`

`- - - x 0 x x 1`

**Additional Notes:**


Example:

```s
Compliment r11 ;flip bits in r11 
```

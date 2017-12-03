**SetAllReg**

Operation:

Rd <- 0xff

Syntax:

`SetAllReg Rd `

Opcode:

`1110 1111 dddd 1111`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**


Example:

```s
SetAllReg r11 ; set all bits in register r11
```


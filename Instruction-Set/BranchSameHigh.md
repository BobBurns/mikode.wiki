**BranchSameHigh**

Operation:

If C = 0 then PC <- PC + K

Syntax:

`BranchSameHigh`

Opcode:

`1111 01kk kkkk k000`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

Branch if Carry flag is cleared. Tests unsigned values.

Example:

```s
BranchSameHigh loop
```



**BranchLower**

Operation:

If C = 1 then PC <- PC + K

Syntax:

`BranchLower`

Opcode:

`1111 00kk kkkk k000`

Status Reg:

`- T - S V N Z C`

`- - - - - - - -`

**Additional Notes:**

BranchLower is Unsigned

Example:

```s
BranchLower loop
```
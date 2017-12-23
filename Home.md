Welcome to the mikode wiki!
## Abbreviations

SREG 	Status Register

PC	Program Counter

Rd	Destination Register

Rr	Source Register

K	constant Value

k	constant address

b	bit

s	bit in status register

## Assembler Directives and Special Instructions

.org  - set address

.def  - define register

.equ  - equate variable to value

.db   - data byte. 

## Memory

**Stack**

0xf000 - 0xffff

**Screen Rom**

0xc000 - 0xd400  Set to 128 (0x80) by 40 (0x28)

**Key in**

0xe000  Load from this address to get key input

**GPIO**

Requires root. Works with the Raspberry Pi A+,B+,2B,3B

Register bits correspond to gpio 6, 13, 19, 26, 12, 16, 20, 21
 
0xe100 - output

0xe101 - set direction

0xe102 - input

See examples/blink.asm

**Random**

0xe004 - 0xe007  Random int value every cycle

**Registers**

r0 - r15

X = r13:r12

Y = r15:r14


**Flags - Sreg**

| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| - | - | - | - | - | - | - | - |
| - | T | - | S | V | N | Z | C |



[T] Transfer flag

[S] Sign flag

[V] Overflow flag

[N] Negative flag

[Z] Zero flag

[C] Carry flag


------------------------------------------------

## Special Keys during execution

F1 - toggle display registers

F2 - clear display registers

F3 - break (quit)

F4 - stop/start execution


------------------------------------------------
## Mikode Instruction Set

Based on Atmel AVR

[AddWithC](/BobBurns/mikode/wiki/AddWithC)

[Add](/BobBurns/mikode/wiki/Add)

[AddImmWord](/BobBurns/mikode/wiki/AddImmWord)

[And](/BobBurns/mikode/wiki/And)

[AndImm](/BobBurns/mikode/wiki/AndImm)

[ArithShiftRt](/BobBurns/mikode/wiki/ArithShiftRt)

[BitClear](/BobBurns/mikode/wiki/BitClear)

[BitLoad](/BobBurns/mikode/wiki/BitLoad)

[BranchBitClr](/BobBurns/mikode/wiki/BranchBitClr)

[BranchBitSet](/BobBurns/mikode/wiki/BranchBitSet)

[BranchCarryClr](/BobBurns/mikode/wiki/BranchCarryClr)

[BranchCarrySet](/BobBurns/mikode/wiki/BranchCarrySet)

[Break](/BobBurns/mikode/wiki/Break)

[BranchEqu](/BobBurns/mikode/wiki/BranchEqu)

[BranchGrEqu](/BobBurns/mikode/wiki/BranchGrEqu)

[BranchLower](/BobBurns/mikode/wiki/BranchLower)

[BranchLessThan](/BobBurns/mikode/wiki/BranchLessThan)

[BranchMinus](/BobBurns/mikode/wiki/BranchMinus)

[BranchNotEqu](/BobBurns/mikode/wiki/BranchNotEqu)

[BranchPlus](/BobBurns/mikode/wiki/BranchPlus)

[BranchSameHigh](/BobBurns/mikode/wiki/BranchSameHigh)

[BranchTClr](/BobBurns/mikode/wiki/BranchTClr)

[BranchTSet](/BobBurns/mikode/wiki/BranchTSet)

[BranchOverClr](/BobBurns/mikode/wiki/BranchOverClr)

[BranchOverSet](/BobBurns/mikode/wiki/BranchOverSet)

[BranchPlus](/BobBurns/mikode/wiki/BranchPlus)

[BranchSameHigh](/BobBurns/mikode/wiki/BranchSameHigh)

[BranchTClr](/BobBurns/mikode/wiki/BranchTClr)

[BranchTSet](/BobBurns/mikode/wiki/BranchTSet)

[Call](/BobBurns/mikode/wiki/Call)

[ClearBitsReg](/BobBurns/mikode/wiki/ClearBitsReg)

[ClearCarryF](/BobBurns/mikode/wiki/ClearCarryF)

[ClearNegF](/BobBurns/mikode/wiki/ClearNegF)

[ClearReg](/BobBurns/mikode/wiki/ClearReg)

[ClearSignF](/BobBurns/mikode/wiki/ClearSignF)

[ClearTranF](/BobBurns/mikode/wiki/ClearTranF)

[ClearOverflowF](/BobBurns/mikode/wiki/ClearOverflowF)

[ClearZeroF](/BobBurns/mikode/wiki/ClearZeroF)

[Compliment](/BobBurns/mikode/wiki/Compliment)

[CompareCarry](/BobBurns/mikode/wiki/CompareCarry)

[CompareImm](/BobBurns/mikode/wiki/CompareImm)

[CompareSkipEqu](/BobBurns/mikode/wiki/CompareSkipEqu)

[Decrement](/BobBurns/mikode/wiki/Decrement)

[ExclusiveOr](/BobBurns/mikode/wiki/ExclusiveOr)

[IndCall](/BobBurns/mikode/wiki/IndCall)

[IndJump](/BobBurns/mikode/wiki/IndJump)

[Increment](/BobBurns/mikode/wiki/Increment)

[Jump](/BobBurns/mikode/wiki/Jump)

[LoadIndX](/BobBurns/mikode/wiki/LoadIndX)

[LoadIndY](/BobBurns/mikode/wiki/LoadIndY)

[LoadIndImm](/BobBurns/mikode/wiki/LoadIndImm)

[LoadDirect](/BobBurns/mikode/wiki/LoadDirect)

[LogicalShiftRt](/BobBurns/mikode/wiki/LogicalShiftRt)

[LogicalShiftLt](/BobBurns/mikode/wiki/LogicalShiftLt)

[Move](/BobBurns/mikode/wiki/Move)

[MoveWord](/BobBurns/mikode/wiki/MoveWord)

[Multiply](/BobBurns/mikode/wiki/Multiply)

[MultiplyS](/BobBurns/mikode/wiki/MultiplyS)

[Negate](/BobBurns/mikode/wiki/Negate)

[NOP](/BobBurns/mikode/wiki/NOP)

[Or](/BobBurns/mikode/wiki/Or)

[OrImm](/BobBurns/mikode/wiki/OrImm)

[Pop](/BobBurns/mikode/wiki/Pop)

[Push](/BobBurns/mikode/wiki/Push)

[Return](/BobBurns/mikode/wiki/Pop)

[RotateLeft](/BobBurns/mikode/wiki/RotateLeft)

[RotateRight](/BobBurns/mikode/wiki/RotateRight)

[SubtractWithC](/BobBurns/mikode/wiki/SubtractWithC)

[SubtractImmC](/BobBurns/mikode/wiki/SubtractImmC)

[SubtractImmWord](/BobBurns/mikode/wiki/SubtractImmWord)

[SetBitsReg](/BobBurns/mikode/wiki/SetBitsReg)

[SkipBitRegClr](/BobBurns/mikode/wiki/SkipBitRegClr)

[SkipBitRegSet](/BobBurns/mikode/wiki/SkipBitRegSet)

[SetCarryF](/BobBurns/mikode/wiki/SetCarryF)

[SetNegF](/BobBurns/mikode/wiki/SetNegF)

[SetAllReg](/BobBurns/mikode/wiki/SetAllReg)

[SetSignF](/BobBurns/mikode/wiki/SetSignF)

[SetTranF](/BobBurns/mikode/wiki/SetTranF)

[SetOverflowF](/BobBurns/mikode/wiki/SetOverflowF)

[SetZeroF](/BobBurns/mikode/wiki/SetZeroF)

[StoreIndX](/BobBurns/mikode/wiki/StoreIndX)

[StoreIndY](/BobBurns/mikode/wiki/StoreIndY)

[StoreDirect](/BobBurns/mikode/wiki/StoreDirect)

[Subtract](/BobBurns/mikode/wiki/Subtract)

[SubtractImm](/BobBurns/mikode/wiki/SubtractImm)

[Swap](/BobBurns/mikode/wiki/Swap)

[TestZero](/BobBurns/mikode/wiki/TestZero)
     




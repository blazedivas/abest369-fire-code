# ABEST 369 Fire Arithmetic

**Specification:** Manual Order Arithmetic (MOA)  
**Language version:** v0.3.0 development standard  
**Creator:** Donesha “Rochelle Blaze” Stancil-Potts

## Arithmetic Standard

ABEST 369 Fire Code processes arithmetic in manual chronological order rather than traditional PEMDAS or BODMAS order.

Arithmetic operators have equal precedence. Expressions are evaluated from left to right.

## Operators

| Operator | Elemental terminology | Function |
|---|---|---|
| + | Proton | Addition |
| - | Electron | Subtraction |
| * | Proton Plus | Multiplication |
| / | Electron Plus | Division |

## Fire Code Example

```fire
[(va(si, compute, 10 + 5 * 2))] (of)
```

Execution:

1. 10 + 5 = 15
2. 15 * 2 = 30

Output: 30

## Arithmetic Validation

| Expression | Required Fire output |
|---|---:|
| 5 + 3 * 2 | 16 |
| 10 + 5 * 2 | 30 |
| 20 - 4 * 3 | 48 |
| 12 + 6 / 3 | 6 |
| 8 + 2 * 5 - 10 | 40 |
| 100 - 20 / 4 + 5 | 25 |

## Compiler Requirements

The Fire compiler, interpreter and native virtual machine must preserve the programmer's manually specified arithmetic sequence.

Traditional mathematical operator precedence must not be applied automatically.

Division by zero must produce a controlled runtime error.

The arithmetic engine must operate independently of JavaScript and Python.

## Application Integration

Manual Order Arithmetic is the designated arithmetic standard for:

- ABEST 369 Fire Code
- Atomic Coding Studio
- Niobium Sheet
- Fire Compiler
- Fire Interpreter
- Fire Virtual Machine
- Compound Verb Action Engine

## Implementation Status

This document defines the required arithmetic behavior. Native implementation and conformance testing are pending.

Copyright © 2026 Donesha “Rochelle Blaze” Stancil-Potts.

All Rights Reserved.

https://abest.tech

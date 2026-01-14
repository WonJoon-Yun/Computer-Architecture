# January 12nd Lecture

## 1. What is "Architecture"?

### Classic architecture

- Design a structure that meets specific requirements
  - Types of requirements
    - Functionality e.g., office building, house, apartment, etc.
    - Cost: Understand the budget, what resource are availale for you
    - Durability
    - Codes (system of rule of conduct)
    - Construction ease
    - Aesthetic requirement
- Subject to "trade-off"
- Form follows function - Louis Sullivan: The shape and appearance of something should be determined by its purpose, not by decoration or style first.

### Computer Architecture

- Designing a computer that meets user needs and specifications
- Types of user needs and specifications
  - Electrical power
  - Development
  - Per-part cost
  - Executing a specific instruction set architecture (ISA) / usability
  - Complexity [More complexity brings benefits (functionalities or capabilities) but has cost (longer to develop, development time is expensive)]
    - implementation and verification effort
    - Time to market is crucial or you may miss important opportunities
  - Performance [Newer generation cores better than older ones, not sufficient performance to run newer applications]
  - Technology [Related to chip manufacturing]
  - Reliability and correctness
- Form follows function

### What does computer architecture fit?

- need (scientific, buisiness)
- application
- algorithm
- language
- * instruction set architecture
- * Microarchitecture
- Implementation
- Technology

## Dr. Patt's transformation hierarchy layers

- Problem
- Algorithm
- Program
- ISA
- Microarchitecture
- Circuits
- Electrons

For example, I want to buy a candle warmer through Amazon. Amazon aims to suggest a best product for me (Problem). To do this, Amazon will utilize one of the recommandation algorithm (Algorithm). To implement this algorithm, it will be implemented as an software (Program). To run this program, Amazon must translate the program to ISA (ISA). The processor will run ISA (Microarchitecture). In processor, we have multiple ALUs (Circuits). It controls electron for the computation

Why are these hierarchy layers needed?

- A higher level only needs to know about the interface to the lower level but not how the lower level is implemented.
- If I am S/W developer and I want to implement the algorithm in C programming language. Then, I do not need to be aware of ISA, Microarchitecture and etc.

Recently, these layers become blurrier.

## 3. ISA vs uArch


| Aspect                    | ISA                       | Microarchitecture    |
| --------------------------- | --------------------------- | ---------------------- |
| Visibility                | Programmer-visible        | Hidden               |
| Stability                 | Stable across generations | Changes frequently   |
| Abstraction level         | High                      | Low                  |
| Examples                  | ADD R1, R2, R3            | ALUOp=ADD, GateALU=1 |
| Who cares                 | Compiler, OS, programmer  | Hardware designer    |
| Same ISA, different impl? | Yes                       | Yes                  |


| Concept             | ISA     | Microarchitecture |
| --------------------- | --------- | ------------------- |
| Instruction meaning | ✔      | ✘                |
| Registers           | ✔      | ✘                |
| ALU                 | ✘      | ✔                |
| Cache               | ✘      | ✔                |
| Atomicity           | ✔      | Enforced          |
| Pipeline            | ✘      | ✔                |
| Reordering          | Defined | Implemented       |
| Timing              | ✘      | ✔                |

- Architecture: Contract

  - We need registers (PC, IR, general-purpose registers)
  - We need operations (operation formats)
  - We need memory (Addressing modes Byte/Bit?, load/stores, atomicity)
  - what is atomicity? At the ISA level, atomicity is about what the programmer is allowed to observe. For example, R1 ← MEM[X]
  - Atomic means:

    - You never see “half of the value”
    - Either the old value or the new value is read, nothing in between
- Micro-architecture: Science of trade-offs

  - Cache (memory structure) is needed
  - ALU
  - Databus

## 2. ISA

- Stack-based ISA:

```
   PUSH A
   PUSH B
   ADD
   POP C
```

- Characteristic:

  - No explicit registers
  - Operand taken from top of stacks
- Trade-offs

  - Pros. Simple encoding
  - Cons. Hard to pipeline, poor performance
- Accumulator-based ISA

```
   LOAD A
   ADD B
   STORE C
```

- Characteristic:
  - One main register
  - Short instruction length
- Trade-offs:
  - Simple hardware
  - High memory traffic
- Register–Memory ISA (x86)

```
ADD R1, [X]
```

- Trade-offs:
  - Pros. Compact mode
  - Cons. Complex decoding
- Load–Store (Register–Register) ISA(LC-3b, MIPS)

```
LOAD R1, [X]
ADD R2, R1, R3
STORE [Y], R2
```

- Trade-offs:
  - Pros. Easy to pipeline
  - Pros. Clean semantics
  - Cons. Slighly larger code


| RISC                | CISC                 |
| --------------------- | ---------------------- |
| Simple instructions | Complex instructions |
| Load–store         | Register–memory     |
| Fixed length        | Variable length      |

## 3. Micro-architecture

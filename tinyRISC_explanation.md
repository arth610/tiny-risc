# TinyRISC Single-Cycle Processor — Complete Explanation

## Table of Contents
1. [What Is a Single-Cycle Processor?](#1-what-is-a-single-cycle-processor)
2. [Instruction Encoding Format](#2-instruction-encoding-format)
3. [Module-by-Module Walkthrough](#3-module-by-module-walkthrough)
4. [How It All Connects — The Top Module](#4-how-it-all-connects--the-top-module)
5. [Tracing Instructions Through the Datapath](#5-tracing-instructions-through-the-datapath)

---

## 1. What Is a Single-Cycle Processor?

A **single-cycle** processor completes every instruction in **exactly one clock cycle**. When the clock ticks:

1. The instruction is fetched from memory
2. It is decoded and registers are read
3. The ALU computes the result
4. Memory is accessed (if needed)
5. The result is written back to a register

All of this happens **combinationally** (like a chain of logic gates) within the same cycle. The only things that actually "latch" on the clock edge are:
- The **PC** (updates to the next instruction address)
- The **Register File** (writes the result into the destination register)
- The **Data Memory** (writes data for store instructions)
- The **Flag Register** (saves comparison results)

> [!NOTE]
> This is simpler than a pipelined processor — no hazard detection, no forwarding, no stalling. The trade-off is that the clock period must be long enough for the slowest instruction to complete.

---

## 2. Instruction Encoding Format

Every instruction is **32 bits wide**. The encoding depends on the instruction type:

### Register/Immediate Format (ALU operations, MOV, LD, ST)
```
 31  27  26  25  22  21  18  17  14  13           0
┌──────┬───┬──────┬──────┬──────┬──────────────────┐
│opcode│ I │  rd  │ rs1  │ rs2  │   unused / imm   │
│ 5bit │1b │ 4bit │ 4bit │ 4bit │     14 bits      │
└──────┴───┴──────┴──────┴──────┴──────────────────┘
```
- **I = 0** → Register format: ALU uses `rs2` as second operand
- **I = 1** → Immediate format: ALU uses the **18-bit immediate** field `instruction[17:0]`

### Branch Format (BEQ, BGT, B, CALL, RET)
```
 31  27  26                                       0
┌──────┬──────────────────────────────────────────┐
│opcode│           27-bit branch offset            │
│ 5bit │               27 bits                     │
└──────┴──────────────────────────────────────────┘
```
- The 27-bit offset is sign-extended and shifted left by 2 (×4) to compute the branch target

### MOVI Format
```
 31  27  26  25  22  21  18  17                   0
┌──────┬───┬──────┬──────┬────────────────────────┐
│opcode│ I │  rd  │ rs1  │    18-bit immediate     │
│ 5bit │1b │ 4bit │ 4bit │       18 bits           │
└──────┴───┴──────┴──────┴────────────────────────┘
```
- Loads a sign-extended 18-bit immediate directly into `rd`

---

## 3. Module-by-Module Walkthrough

### ① PC Register — [pc_reg.v](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/pc_reg.v)

**Purpose**: Holds the address of the current instruction.

```
Every clock edge:
  if (reset)          → PC = 0          (start from instruction 0)
  else if (branch)    → PC = target     (jump to branch destination)
  else                → PC = PC + 4     (next sequential instruction)
```

- The PC is a 32-bit register, but instructions are 4 bytes apart, so we always add **4** (not 1).
- When a branch is taken, the branch logic provides the target address, and the PC jumps there instead.

---

### ② Instruction Memory — [instruction_memory.v](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/instruction_memory.v)

**Purpose**: A read-only memory (ROM) that stores the program.

```verilog
reg [31:0] mem [0:255];           // 256 words × 32 bits = 1KB
assign instruction = mem[addr[9:2]];  // Word-addressed lookup
```

**How it works:**
- At startup, `$readmemh("instruction_file.mem", mem)` loads hex-encoded instructions from a `.mem` file into the array.
- The PC provides a **byte address** (0, 4, 8, 12...), but the memory array is **word-indexed** (0, 1, 2, 3...).
- `addr[9:2]` divides the address by 4 (drops the lowest 2 bits) → converts byte address to word index.
- This is a **combinational read** — the instruction appears instantly when the address changes. No clock needed.

> [!TIP]
> `addr[9:2]` gives 8 bits → can address 2⁸ = 256 words, which matches the `mem [0:255]` declaration.

---

### ③ Control Unit — [control_unit.v](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/control_unit.v)

**Purpose**: The "brain" that looks at the opcode and tells every other module what to do.

**Inputs**: `opcode` (5 bits) + `I_bit` (1 bit from instruction[26])

**Outputs** (all control signals):

| Signal | Meaning |
|--------|---------|
| `isRet` | This is a RET instruction |
| `isSt` | This is a ST (store) instruction |
| `isLd` | This is a LD (load) instruction |
| `isCall` | This is a CALL instruction |
| `isBEq` | This is a BEQ (branch if equal) instruction |
| `isBGt` | This is a BGT (branch if greater than) instruction |
| `isUBranch` | This is an unconditional branch (B) |
| `isBranchInstr` | This is any branch instruction |
| `isImmediate` | ALU should use the immediate value, not rs2 |
| `updateFlags` | ALU flags should be saved this cycle |
| `aluOp [4:0]` | Which ALU operation to perform |
| `regWrite` | Write the result back to a register |
| `memRead` | Read from data memory |
| `memWrite` | Write to data memory |

**How it works:**
- A big `case` statement on the opcode sets all control signals to the right values.
- For most ALU instructions, `isImmediate` follows the `I_bit` — if the instruction has `I=1`, the ALU uses an immediate; if `I=0`, it uses the `rs2` register.
- Special cases:
  - **LD/ST**: Always set `isImmediate = 1` (they always use an offset)
  - **Branches**: Set `isImmediate = 0` (branch offset goes through a separate path)
  - **CMP**: Sets `updateFlags = 1` but `regWrite = 0` (compare doesn't save a result)
  - **CALL**: Sets `regWrite = 1` (saves PC+4 into r15 as return address)

**Supported opcodes (21 instructions):**
```
ADD, SUB, MUL, DIV, MOD, CMP, AND, OR, NOT, MOV, MOVI,
LSL, LSR, ASR, NOP, LD, ST, BEQ, BGT, B, CALL, RET
```

---

### ④ Register File — [register_file.v](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/register_file.v)

**Purpose**: 16 general-purpose 32-bit registers (`r0` through `r15`).

```
Read ports:  rs1_data, rs2_data (combinational — instant)
             ra_data (always reads r15 — the link register)
Write port:  rd_addr + rd_data (synchronous — writes on clock edge)
```

**Key design rules:**
- **r0 is hardwired to zero**: Reading `r0` always returns `0`, and writing to `r0` is silently ignored. This is a common RISC convention.
- **r15 is the link/return-address register**: Used by `CALL` (saves PC+4) and `RET` (jumps to r15).
- Reads are **combinational** (data available instantly), writes are **synchronous** (happen on clock edge, so the written value is available next cycle).

---

### ⑤ Immediate Extender — [imm_extender.v](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/imm_extender.v)

**Purpose**: Takes the raw bit fields from the instruction and produces two 32-bit values.

**Output 1 — `imm_extended`** (for ALU operations):
```verilog
imm_extended = {{14{instruction[17]}}, instruction[17:0]}
```
- Takes the 18-bit immediate field `instruction[17:0]`
- **Sign-extends** it to 32 bits by replicating bit 17 (the sign bit) 14 times
- Example: `18'h3FFFF` (−1 in 18-bit) → `32'hFFFFFFFF` (−1 in 32-bit)

**Output 2 — `branch_target`** (for branch instructions):
```verilog
offset_sext = {{5{instruction[26]}}, instruction[26:0]}  // sign-extend 27-bit offset
branch_target = pc_plus4 + (offset_sext << 2)             // PC+4 + offset×4
```
- Takes the 27-bit branch offset from `instruction[26:0]`
- Sign-extends it to 32 bits
- Shifts left by 2 (multiply by 4, since instructions are 4 bytes apart)
- Adds to `PC+4` to compute the **absolute branch target address**

> [!IMPORTANT]
> The branch target is relative to `PC+4` (the address of the *next* instruction), not the current PC. This is standard for RISC architectures.

---

### ⑥ ALU Input Mux — [alu_input_mux.v](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/alu_input_mux.v)

**Purpose**: Selects what goes into the ALU's second input (operand B).

```verilog
alu_opB = isImmediate ? imm_extended : rs2_data;
```

- **Operand A** is always `rs1_data` (no mux needed)
- **Operand B** is either the `rs2` register value OR the sign-extended immediate, depending on the `isImmediate` control signal

This is a simple 2-to-1 multiplexer — one of the simplest modules in the design.

---

### ⑦ ALU — [alu.v](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/alu.v)

**Purpose**: The computational heart of the processor. Takes two 32-bit inputs and produces a 32-bit result plus 4 flags.

**Operations:**

| aluOp | Operation | Description |
|-------|-----------|-------------|
| `00000` | ADD | A + B |
| `00001` | SUB | A − B |
| `00010` | MUL | A × B (lower 32 bits) |
| `00011` | DIV | A ÷ B (integer division) |
| `00100` | MOD | A % B (modulo) |
| `00101` | CMP | A − B (result discarded, only flags matter) |
| `00110` | AND | A & B (bitwise AND) |
| `00111` | OR | A \| B (bitwise OR) |
| `01000` | NOT | ~A (bitwise NOT of A only) |
| `01001` | MOV | B (pass-through) |
| `10101` | MOVI | sign-extend B[17:0] to 32 bits |
| `01010` | LSL | A << B[4:0] (logical shift left) |
| `01011` | LSR | A >> B[4:0] (logical shift right) |
| `01100` | ASR | A >>> B[4:0] (arithmetic shift right, preserves sign) |
| `01110` | LD | A + B (computes memory address: base + offset) |
| `01111` | ST | A + B (computes memory address: base + offset) |

**Flags:**

| Flag | Meaning | How it's computed |
|------|---------|-------------------|
| **Z** (Zero) | Result is zero | `result == 0` |
| **N** (Negative) | Result is negative | `result[31]` (MSB = sign bit) |
| **C** (Carry) | Unsigned overflow | `temp[32]` (33rd bit of extended computation) |
| **V** (Overflow) | Signed overflow | Depends on operation — checks sign-bit inconsistencies |

> [!NOTE]
> The ALU uses a **33-bit temporary** (`temp[32:0]`) internally. The extra bit captures the carry for unsigned arithmetic. The lower 32 bits become the result.

---

### ⑧ Branch Logic — [branch_logic.v](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/branch_logic.v)

**Purpose**: Decides whether to branch and where to go.

**Branch conditions:**

| Instruction | Condition to branch | Next PC |
|-------------|---------------------|---------|
| **BEQ** | `Z == 1` (A equals B) | `branch_target` |
| **BGT** | `Z == 0` AND `N == V` (A > B, signed) | `branch_target` |
| **B** | Always | `branch_target` |
| **CALL** | Always | `branch_target` |
| **RET** | Always | `r15` (return address) |

**How it works:**
```
branch_taken = beq_taken | bgt_taken | b_taken | call_taken | ret_taken

next_pc = isRet ? ra_data (r15) : branch_target
```

- If any branch condition is true, `branch_taken = 1` → the PC loads the `next_pc` instead of PC+4.
- RET is special: it jumps to the address stored in `r15` (the return address register), not to a computed branch target.

> [!WARNING]
> The branch logic reads **saved flags** from the flag register (latched during a previous `CMP` instruction), NOT the live ALU flags from the current cycle. This is critical — a `BEQ` works because an earlier `CMP` saved the comparison result into the flag register.

---

### ⑨ Data Memory — [data_memory.v](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/data_memory.v)

**Purpose**: 4KB RAM for storing and loading data (variables, arrays, stack).

```
Size:  1024 words × 32 bits = 4KB
Write: Synchronous  — data is stored on the rising clock edge
Read:  Combinational — data is available instantly when address changes
```

**How it works:**
- **Address**: The ALU computes `rs1 + immediate` → this becomes the memory address. `address[11:2]` extracts the word index (same byte-to-word trick as instruction memory, but with 10 bits for 1024 words).
- **Store (ST)**: When `memWrite = 1`, the data from the register file (`rs2_data`, routed via `eff_rs2`) is written to `mem[address]` on the clock edge.
- **Load (LD)**: When `memRead = 1`, `mem[address]` is read out combinationally and sent to the writeback mux.
- When `memRead = 0`, the read port outputs `0` (safe default to avoid garbage values).

---

### ⑩ Writeback Mux — [writeback_mux.v](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/writeback_mux.v)

**Purpose**: Selects which value gets written back into the register file.

```verilog
wb_data = isLd   ? mem_read_data :    // LD  → data from memory
          isCall ? pc_plus4      :    // CALL → save return address (PC+4)
                   alu_result;        // Everything else → ALU result
```

Three possible data sources:

| Condition | Source | Example |
|-----------|--------|---------|
| `isLd = 1` | Data Memory output | `LD r1, [r2, #8]` → r1 gets memory[r2+8] |
| `isCall = 1` | PC + 4 | `CALL label` → r15 gets the return address |
| Default | ALU result | `ADD r1, r2, r3` → r1 gets r2+r3 |

---

### ⑪ Top Module — [tinyRISC_top.v](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/tinyRISC_top.v)

**Purpose**: Wires everything together and contains two pieces of logic that don't have their own modules.

#### A. Address Muxes (combinational wiring)

The register file addresses need to be **rewired** for three special instructions:

```verilog
eff_rd  = isCall ? 4'd15 : rd;     // CALL writes to r15, not rd
eff_rs1 = isRet  ? 4'd15 : rs1;    // RET reads r15, not rs1
eff_rs2 = isSt   ? rd    : rs2;    // ST reads rd as the data source, not rs2
```

**Why?**
- **CALL**: Needs to save `PC+4` into `r15` (the link register), regardless of what `rd` says in the instruction.
- **RET**: Needs to read the return address from `r15`, regardless of what `rs1` says.
- **ST**: In tinyRISC's encoding, the register containing the data to store is encoded in the `rd` field (not `rs2`), so we remap the read port.

#### B. Flag Register (sequential)

```verilog
always @(posedge clk or posedge rst) begin
    if (rst) begin
        {flag_z_reg, flag_n_reg, flag_c_reg, flag_v_reg} <= 4'b0;
    end else if (updateFlags) begin
        flag_z_reg <= flag_zero;       // from ALU
        flag_n_reg <= flag_negative;
        flag_c_reg <= flag_carry;
        flag_v_reg <= flag_overflow;
    end
end
```

- The ALU always produces flags, but they are only **saved** when `updateFlags = 1` (set by CMP, ADD, SUB, etc.)
- The branch logic reads these **saved** flags, not the raw ALU flags
- This means `CMP r1, r2` followed by `BEQ label` works correctly — the CMP saves the flags, and the BEQ (on the next cycle) reads them

---

## 4. How It All Connects — The Top Module

Here's the complete data flow in a single clock cycle, showing every module and connection:

```mermaid
flowchart TB
    subgraph STEP1["① Fetch"]
        PC["PC Register"] -->|"pc"| IMEM["Instruction<br/>Memory"]
        PC -->|"pc"| P4["PC + 4"]
    end

    subgraph STEP2["② Decode"]
        IMEM -->|"instruction[31:0]"| SPLIT["Bit Slicing<br/>opcode, I, rd, rs1, rs2"]
        IMEM -->|"instruction"| IMM["Immediate<br/>Extender"]
        SPLIT -->|"opcode, I_bit"| CU["Control<br/>Unit"]
        SPLIT -->|"rd, rs1, rs2"| AMUX["Address<br/>Muxes"]
        CU -->|"isCall, isRet, isSt"| AMUX
        AMUX -->|"eff_rs1, eff_rs2, eff_rd"| RF["Register<br/>File"]
        P4 -->|"pc_plus4"| IMM
    end

    subgraph STEP3["③ Execute"]
        RF -->|"rs1_data (= Operand A)"| ALU["ALU"]
        RF -->|"rs2_data"| ALUMUX["ALU Input<br/>Mux"]
        IMM -->|"imm_extended"| ALUMUX
        CU -->|"isImmediate"| ALUMUX
        ALUMUX -->|"alu_opB (= Operand B)"| ALU
        CU -->|"aluOp"| ALU
        ALU -->|"Z, N, C, V"| FREG["Flag<br/>Register"]
        CU -->|"updateFlags"| FREG
    end

    subgraph STEP4["④ Branch"]
        FREG -->|"saved Z, N, V"| BL["Branch<br/>Logic"]
        IMM -->|"branch_target"| BL
        RF -->|"ra_data (r15)"| BL
        P4 -->|"pc_plus4"| BL
        CU -->|"isBEq, isBGt,<br/>isUBranch, isCall, isRet"| BL
        BL -->|"branch_taken,<br/>next_pc"| PC
    end

    subgraph STEP5["⑤ Memory"]
        ALU -->|"alu_result<br/>(address)"| DMEM["Data<br/>Memory"]
        RF -->|"rs2_data<br/>(write data)"| DMEM
        CU -->|"memRead,<br/>memWrite"| DMEM
    end

    subgraph STEP6["⑥ Writeback"]
        ALU -->|"alu_result"| WBMUX["Writeback<br/>Mux"]
        DMEM -->|"mem_read_data"| WBMUX
        P4 -->|"pc_plus4"| WBMUX
        CU -->|"isLd, isCall"| WBMUX
        WBMUX -->|"wb_data"| RF
        CU -->|"regWrite"| RF
    end

    style STEP1 fill:#0d1b2a,stroke:#4a90d9,color:#fff
    style STEP2 fill:#1a0a2e,stroke:#8b5cf6,color:#fff
    style STEP3 fill:#0a2a0a,stroke:#4ade80,color:#fff
    style STEP4 fill:#2a1a0a,stroke:#f97316,color:#fff
    style STEP5 fill:#2a0a0a,stroke:#ef4444,color:#fff
    style STEP6 fill:#0a2a2a,stroke:#2dd4bf,color:#fff
```

---

## 5. Tracing Instructions Through the Datapath

### Example 1: `ADD r3, r1, r2` (Register format, I=0)

| Stage | What happens |
|-------|-------------|
| **Fetch** | PC = 0x08. IMEM reads `mem[2]` → gets the ADD instruction. `pc_plus4 = 0x0C`. |
| **Decode** | opcode=`00000`, I=`0`, rd=`3`, rs1=`1`, rs2=`2`. Control unit sets: `regWrite=1`, `updateFlags=1`, `isImmediate=0`, `aluOp=00000`. Register file reads r1 and r2. |
| **Execute** | ALU Input Mux selects `rs2_data` (since `isImmediate=0`). ALU computes `r1 + r2`. Flags are produced and saved to flag register. |
| **Memory** | `memRead=0`, `memWrite=0` → data memory does nothing. |
| **Writeback** | Writeback mux selects `alu_result` (not LD, not CALL). `wb_data = r1 + r2` is written into `r3` on the clock edge. |
| **Next cycle** | PC advances to `0x0C`. |

---

### Example 2: `LD r5, [r1, #16]` (Load from memory)

| Stage | What happens |
|-------|-------------|
| **Fetch** | PC provides address → IMEM returns the LD instruction. |
| **Decode** | opcode=`01110`, I=`1`. Control unit sets: `isLd=1`, `isImmediate=1`, `regWrite=1`, `memRead=1`. Register file reads r1. Immediate extender sign-extends `16` to 32 bits. |
| **Execute** | ALU Input Mux selects `imm_extended` (= 16). ALU computes `r1 + 16` (the memory address). |
| **Memory** | `memRead=1` → Data memory reads `mem[(r1+16)[11:2]]` and outputs it as `mem_read_data`. |
| **Writeback** | Writeback mux selects `mem_read_data` (since `isLd=1`). The loaded value is written into `r5`. |

---

### Example 3: `CMP r1, r2` followed by `BEQ label`

#### Cycle N — CMP:
| Stage | What happens |
|-------|-------------|
| **Decode** | opcode=`00101` (CMP). Control: `regWrite=0`, `updateFlags=1`. |
| **Execute** | ALU computes `r1 − r2`. If `r1 == r2`, then Z=1. |
| **Flag Reg** | `updateFlags=1` → Z, N, C, V are **saved** into the flag register. |
| **Writeback** | `regWrite=0` → nothing written (CMP only sets flags). |

#### Cycle N+1 — BEQ:
| Stage | What happens |
|-------|-------------|
| **Decode** | opcode=`10000` (BEQ). Control: `isBEq=1`, `isBranchInstr=1`. Immediate extender computes `branch_target = PC+4 + offset×4`. |
| **Branch Logic** | Reads **saved** `flag_z_reg` from the flag register. If Z=1 (they were equal), `branch_taken=1`. |
| **PC Update** | Since `branch_taken=1`, PC loads `branch_target` instead of PC+4. Next instruction comes from the branch destination. |

> [!IMPORTANT]
> The key insight: BEQ does NOT compare anything itself. It reads the flags that were saved by the **previous** CMP instruction. This is why the flag register exists as a separate sequential element — it bridges the gap between the CMP cycle and the BEQ cycle.

---

## Summary

The tinyRISC single-cycle processor is built from **11 Verilog modules** that together implement a complete 21-instruction RISC architecture:

```
PC Register → Instruction Memory → Control Unit → Register File
                                                 → Immediate Extender
                                                 → ALU Input Mux → ALU
                                                 → Branch Logic → (back to PC)
                                                 → Data Memory
                                                 → Writeback Mux → (back to Register File)
```

Everything executes in **one clock cycle** — the combinational path runs from PC through instruction memory, control, registers, ALU, memory, and back to the register file write port, all before the next clock edge arrives.

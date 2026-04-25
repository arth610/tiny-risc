# TinyRISC Single-Cycle Processor — Block Diagram

## Top-Level Architecture

```mermaid
graph TB
    subgraph TOP["tinyrisc_sc_top"]
        direction TB

        CLK["clk"] -.-> PC
        CLK -.-> RF
        CLK -.-> DMEM
        CLK -.-> FLAGS
        RST["rst"] -.-> PC
        RST -.-> RF
        RST -.-> FLAGS

        subgraph FETCH["① Instruction Fetch"]
            PC["PC Register<br/>(pc_reg)"]
            IMEM["Instruction Memory<br/>(instruction_memory)<br/>256 × 32-bit ROM"]
            ADD4["+4<br/>pc_plus4"]
        end

        subgraph DECODE["② Decode & Register Read"]
            FIELDS["Instruction Fields<br/>opcode [31:27]<br/>I_bit [26]<br/>rd [25:22]<br/>rs1 [21:18]<br/>rs2 [17:14]"]
            CTRL["Control Unit<br/>(control_unit)"]
            ADDR_MUX["Address Muxes<br/>eff_rd = isCall ? r15 : rd<br/>eff_rs1 = isRet ? r15 : rs1<br/>eff_rs2 = isSt ? rd : rs2"]
            RF["Register File<br/>(register_file)<br/>16 × 32-bit<br/>r0 = hardwired 0"]
            IMMEXT["Immediate Extender<br/>(imm_extender)<br/>imm: sign-ext 18-bit<br/>branch: PC+4 + offset×4"]
        end

        subgraph EXECUTE["③ Execute"]
            ALU_MUX["ALU Input Mux<br/>(alu_input_mux)<br/>isImmediate ? imm : rs2"]
            ALU["ALU<br/>(alu)<br/>ADD, SUB, MUL, DIV, MOD,<br/>CMP, AND, OR, NOT, MOV,<br/>MOVI, LSL, LSR, ASR"]
            FLAGS["Flag Register<br/>(in top module)<br/>Z, N, C, V<br/>Updated when updateFlags=1"]
        end

        subgraph BRANCH["④ Branch Decision"]
            BLOG["Branch Logic<br/>(branch_logic)<br/>BEQ: Z=1<br/>BGT: !Z ∧ (N==V)<br/>B / CALL: always<br/>RET: jump to r15"]
        end

        subgraph MEMORY["⑤ Memory Access"]
            DMEM["Data Memory<br/>(data_memory)<br/>1024 × 32-bit RAM<br/>Sync write / Comb read"]
        end

        subgraph WB["⑥ Write Back"]
            WB_MUX["Writeback Mux<br/>(writeback_mux)<br/>isLd ? mem_data :<br/>isCall ? PC+4 :<br/>alu_result"]
        end
    end

    %% ──────── DATA FLOW ────────

    PC -- "pc [31:0]" --> IMEM
    PC -- "pc" --> ADD4
    ADD4 -- "pc_plus4" --> IMMEXT
    ADD4 -- "pc_plus4" --> WB_MUX
    ADD4 -- "pc_plus4" --> BLOG
    IMEM -- "instruction [31:0]" --> FIELDS
    IMEM -- "instruction [31:0]" --> IMMEXT

    FIELDS -- "opcode, I_bit" --> CTRL
    FIELDS -- "rd, rs1, rs2" --> ADDR_MUX

    CTRL -- "isImmediate" --> ALU_MUX
    CTRL -- "aluOp [4:0]" --> ALU
    CTRL -- "regWrite" --> RF
    CTRL -- "memRead, memWrite" --> DMEM
    CTRL -- "updateFlags" --> FLAGS
    CTRL -- "isCall, isRet, isSt" --> ADDR_MUX
    CTRL -- "isBEq, isBGt, isUBranch,<br/>isCall, isRet" --> BLOG
    CTRL -- "isLd, isCall" --> WB_MUX

    ADDR_MUX -- "eff_rs1, eff_rs2, eff_rd" --> RF
    RF -- "rs1_data" --> ALU
    RF -- "rs2_data" --> ALU_MUX
    RF -- "rs2_data (via eff_rs2)" --> DMEM
    RF -- "ra_data (r15)" --> BLOG

    IMMEXT -- "imm_extended" --> ALU_MUX
    IMMEXT -- "branch_target" --> BLOG

    ALU_MUX -- "alu_opB" --> ALU
    ALU -- "alu_result" --> DMEM
    ALU -- "alu_result" --> WB_MUX
    ALU -- "flags (Z,N,C,V)" --> FLAGS

    FLAGS -- "saved flags<br/>(Z,N,V)" --> BLOG

    BLOG -- "branch_taken" --> PC
    BLOG -- "next_pc" --> PC

    DMEM -- "mem_read_data" --> WB_MUX

    WB_MUX -- "wb_data" --> RF

    %% Styling
    classDef fetch fill:#1e3a5f,stroke:#4a90d9,color:#fff,stroke-width:2px
    classDef decode fill:#2d1f4e,stroke:#8b5cf6,color:#fff,stroke-width:2px
    classDef execute fill:#1f3d1f,stroke:#4ade80,color:#fff,stroke-width:2px
    classDef branch fill:#4a2f1b,stroke:#f97316,color:#fff,stroke-width:2px
    classDef memory fill:#3b1f1f,stroke:#ef4444,color:#fff,stroke-width:2px
    classDef wb fill:#1f3b3b,stroke:#2dd4bf,color:#fff,stroke-width:2px
    classDef clkrst fill:#333,stroke:#aaa,color:#fff

    class PC,IMEM,ADD4 fetch
    class FIELDS,CTRL,ADDR_MUX,RF,IMMEXT decode
    class ALU_MUX,ALU,FLAGS execute
    class BLOG branch
    class DMEM memory
    class WB_MUX wb
    class CLK,RST clkrst
```

---

## Signal Flow Summary

### Cycle Execution (one instruction per clock)

```mermaid
flowchart LR
    A["① FETCH<br/>PC → IMEM → Instruction"] --> B["② DECODE<br/>Fields → Control Unit<br/>Register File Read<br/>Immediate Extend"]
    B --> C["③ EXECUTE<br/>ALU computes result<br/>Flags updated"]
    C --> D["④ BRANCH<br/>Evaluate condition<br/>Decide next PC"]
    C --> E["⑤ MEMORY<br/>LD: read RAM<br/>ST: write RAM"]
    D --> F["⑥ WRITEBACK<br/>Select result →<br/>Write to Register File"]
    E --> F
    F --> A

    style A fill:#1e3a5f,stroke:#4a90d9,color:#fff
    style B fill:#2d1f4e,stroke:#8b5cf6,color:#fff
    style C fill:#1f3d1f,stroke:#4ade80,color:#fff
    style D fill:#4a2f1b,stroke:#f97316,color:#fff
    style E fill:#3b1f1f,stroke:#ef4444,color:#fff
    style F fill:#1f3b3b,stroke:#2dd4bf,color:#fff
```

---

## Module-to-File Mapping

| Module | File | Role |
|--------|------|------|
| [tinyrisc_sc_top](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/tinyRISC_top.v) | `tinyRISC_top.v` | Top-level: wiring, flag register, address muxes |
| [pc_reg](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/pc_reg.v) | `pc_reg.v` | Program counter (PC+4 or branch target) |
| [instruction_memory](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/instruction_memory.v) | `instruction_memory.v` | 256-word instruction ROM |
| [control_unit](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/control_unit.v) | `control_unit.v` | Decodes opcode → all control signals |
| [register_file](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/register_file.v) | `register_file.v` | 16 × 32-bit registers (r0 hardwired to 0) |
| [imm_extender](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/imm_extender.v) | `imm_extender.v` | Sign-extends immediate & computes branch target |
| [alu_input_mux](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/alu_input_mux.v) | `alu_input_mux.v` | Selects ALU operand B (register vs immediate) |
| [alu](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/alu.v) | `alu.v` | 14-operation ALU with flag outputs |
| [branch_logic](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/branch_logic.v) | `branch_logic.v` | Evaluates branch conditions, selects next PC |
| [data_memory](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/data_memory.v) | `data_memory.v` | 1024-word data RAM (sync write, comb read) |
| [writeback_mux](file:///e:/tinyRISC_Processor/tinyRISC_singlecycle/tinyRISC_singlecycle.srcs/sources_1/new/writeback_mux.v) | `writeback_mux.v` | Selects writeback source (ALU / MEM / PC+4) |

---

## Key Design Decisions

> [!IMPORTANT]
> **Flag Register in Top Module** — ALU flags (Z, N, C, V) are latched into registers on `posedge clk` when `updateFlags=1`. The branch logic reads these *saved* flags, not the live ALU flags — this is critical for correct `CMP` → `BEQ`/`BGT` sequencing.

> [!NOTE]
> **Address Muxes (in top module)** — Three special address rewiring cases:
> - **CALL**: write destination forced to `r15` (link register)
> - **RET**: read source 1 forced to `r15` (return address)
> - **ST**: read source 2 forced to `rd` field (the data to store lives in the rd-encoded register)

> [!TIP]
> **Single-Cycle Timing** — Everything is combinational except PC, register file writes, data memory writes, and flag register updates — all clocked on `posedge clk`. One complete instruction executes per clock cycle.

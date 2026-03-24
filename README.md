# Single-Cycle RISC Processor — Structural VHDL

A custom single-cycle RISC processor designed fully in **structural VHDL**, simulated with **GHDL** and synthesized with **Quartus II**.

---

## Toolchain

| Tool | Purpose |
|------|---------|
| GHDL | VHDL compilation & simulation |
| GTKWave | Waveform viewing |
| Quartus II | Synthesis & FPGA targeting |
| VHDL testbenches | Verification |

---

## Project Structure

```
├── vhdl/                   # All VHDL files
├── tb/                     # All testbenches
├── docs/                   # ISA spec, block diagrams, notes
├── MakeFile                # GHDL build/run scripts, Quartus TCL
├── waveforms/              # Saved GTKWave configs
├── requirements            # All Requirements Needed
└── README.md
```

---

## Roadmap / Checklist

---

### Phase 1 — Planning & Specification

- [ ] **project goals & constraints**
  - Word size: `___-bit`
  - Clock target: `___`
  - Details: _..._

- [ ] Design the Instruction Set Architecture (ISA)**
  - Number of instructions: `___`
  - Instruction encoding width: `___-bit`
  - Instruction formats:
  - Register count: `___` × `___-bit`
  - Details / full table: _..._

- [ ] complete instruction table**
  | Mnemonic | Type | Opcode | Funct | Operation | Description |
  |----------|------|--------|-------|-----------|-------------|
  | | | | | | |

- [ ] **Draw the full datapath block diagram**
  - Tool used (draw.io / paper / LaTeX): `___`
  - Diagram committed to `docs/`: _..._
  - Identified all control signals: _..._

- [ ] **Build the control signal truth table**
  | Opcode/Funct | RegDst | ALUSrc | MemToReg | RegWrite | MemRead | MemWrite | Branch | Jump | ALUOp |
  |---|---|---|---|---|---|---|---|---|---|
  | | | | | | | | | | |

---

### Phase 2 — Foundational Components

> All components are structural 
> Each has its own testbench.

- [ ] **1.1 — N-bit 2-to-1 Multiplexer**
  - Entity: `mux2to1_Nbit`
  - Testbench: ✅ / ❌
  - Simulation passing: ✅ / ❌
  - Notes: _..._

---

### Phase 3 — Major Functional Units

- [ ] Instruction Memory (ROM)**
  - Entity: `instr_mem`
  - Address width: `___-bit`
  - Initialisation method (constants / file read): `___`
  - Testbench: ✅ / ❌
  - Notes: _..._


---

### Phase 4 — Control Unit


---

### Phase 5 — Datapath Integration



---

### Phase 6 — Verification & Testing


---
### Phase 7 — Synthesis (Quartus II)

- [ ] Create Quartus project**
  - Target FPGA device: `___`
  - Notes: _..._


---

### Phase 8 — Stretch Goals / Extras

- [ ] **Simple assembler** (Python / C / etc.)
  - Converts assembly mnemonics → machine code hex
  - Language: `___`
  - Notes: _..._

- [ ] **Use Previously designed UART interface for I/O** _(FPGA)_
  - Notes: _..._

- [ ] **Pipeline the design** _(future project?)_
  - Notes: _..._

- [ ] **Cache memory**
  - Notes: _..._

---


## How to Build & Simulate (GHDL)

```bash
#CD into project then run Make
make

# View waveform
gtkwave wave.vcd
```


## References

- Patterson & Hennessy — *Computer Organization and Design*
- Harris & Harris — *Digital Design and Computer Architecture*
- GHDL Documentation: https://ghdl.github.io/ghdl/
---

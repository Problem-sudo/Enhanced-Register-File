# Enhanced 32×32 Register File Design Using Verilog HDL

An enhanced, parameterized 32-bit register file implemented using Verilog HDL. The design features dual asynchronous read ports, a synchronous write port, byte-level write enable, and read-after-write forwarding.

This project extends a conventional register file with additional functionality and a self-checking verification environment. It demonstrates practical RTL design, functional verification, and FPGA synthesis.

## 1. Project Overview

A register file is a small, high-speed storage structure inside a processor. It provides temporary storage for operands and intermediate results during instruction execution.

This project implements a **32 × 32-bit register file** with:

- 32 registers, each 32 bits wide
- Two independent asynchronous read ports
- One synchronous write port
- Byte-level write enable
- Read-after-write forwarding
- Active-high synchronous reset
- Protected register zero

## 2. Architecture and Features

| Feature | Description |
|---|---|
| Register count | 32 |
| Register width | 32 bits |
| Read ports | 2 asynchronous |
| Write ports | 1 synchronous |
| Write enable | Active-high |
| Byte enable | 4 bits |
| Reset | Active-high synchronous |
| Register zero | Always reads as zero; writes ignored |
| Forwarding | Combinational write-through |

### 2.1 Dual Asynchronous Read Ports

Two independent read addresses can access the register file without waiting for a clock edge.

### 2.2 Synchronous Write Operation

Data is written into the selected register on the active clock edge when write enable is asserted.

### 2.3 Byte-Level Write Enable

Individual bytes can be updated without modifying the remaining bytes of a register.

For a 32-bit register:

| `byte_enable` | Operation |
|---|---|
| `0001` | Update byte 0 |
| `0010` | Update byte 1 |
| `0100` | Update byte 2 |
| `1000` | Update byte 3 |
| `1111` | Update all four bytes |
| `0000` | No bytes updated |

### 2.4 Read-After-Write Forwarding

When a write and read target the same register, the read ports can receive the updated write data before the next active clock edge.

For partial writes, the forwarding logic combines the newly written bytes with the existing contents of the register.

### 2.5 Register Zero Protection

Register R0 always returns zero, and write operations targeting R0 are ignored.

### 2.6 Invalid Address Handling

Invalid read addresses return zero, while invalid write addresses are ignored.

## 3. RTL Design

The main RTL module is `registerfile`.

### Module Parameters

| Parameter | Default | Description |
|---|---:|---|
| `data_width` | 32 | Width of each register |
| `num_reg` | 32 | Number of registers |
| `addr_width` | 5 | Width of register address |

### Interface Signals

| Signal | Direction | Description |
|---|---|---|
| `clk` | Input | Clock |
| `reset` | Input | Synchronous reset |
| `writeenable` | Input | Write control |
| `write_address` | Input | Destination register |
| `write_data` | Input | Data to write |
| `byte_enable` | Input | Byte-level write control |
| `read_address1` | Input | First read address |
| `read_address2` | Input | Second read address |
| `read_data1` | Output | First read data |
| `read_data2` | Output | Second read data |

## 4. Verification and Simulation

A self-checking Verilog testbench was developed to validate the functionality of the register file.

### Test Scenarios

- Synchronous reset operation
- Full-width register writes
- Independent dual-port reads
- Read-after-write forwarding
- Partial byte writes
- Register zero protection
- Write-disabled operation
- All byte enables disabled
- Boundary register access
- Randomized write and read transactions
- Reset verification

### Simulation Result

**Functional simulation: PASSED**

| Verification Metric | Result |
|---|---:|
| Test errors | 0 |
| Testbench result | ALL TESTS PASSED |

The testbench compares actual outputs against expected values using a reference model.



![FIFO Simulation Waveform](assets/waveform.png)

## 5. FPGA Synthesis Results

The design was synthesized using **Xilinx Vivado 2018.2**.

- **Target FPGA family:** Spartan-7
- **Device:** `xc7s50csga324-1`

### Resource Utilization

| FPGA Resource | Used | Available | Utilization |
|---|---:|---:|---:|
| Slice LUTs | 1,018 | 32,600 | 3.12% |
| Slice Registers | 1,024 | 65,200 | 1.57% |
| F7 Muxes | 384 | 16,300 | 2.36% |
| F8 Muxes | 192 | 8,150 | 2.36% |
| Block RAM | 0 | 75 | 0% |
| DSP | 0 | 120 | 0% |

### Synthesis Observations

- The design uses 1,024 flip-flops, corresponding to 32 registers × 32 bits.
- LUTs implement combinational read selection and forwarding logic.
- No block RAM was inferred in this implementation.
- No latches were inferred.
- Synthesis completed with zero errors.

**Note:** These figures are from the synthesis utilization report. Post-implementation timing analysis and timing closure have not been established.

Detailed utilization report: [`reports/vivado_utilization_report.txt`](reports/vivado_utilization_report.txt)

## 6. Project Directory Structure

```text
Enhanced-Register-File/
│
├── register_file.v
├── registerfile_tb.v
├── README.md
│
├── reports/
│   └── vivado_utilization_report.txt
│
├── run_vivado.tcl
├── waveform_setup.tcl
└── run_iverilog.sh
```

## 7. Tools and Technologies

- **HDL:** Verilog
- **Simulation and Synthesis:** Xilinx Vivado 2018.2
- **Target FPGA:** Spartan-7
- **Verification:** Self-checking testbench
- **Version Control:** Git and GitHub

## 8. Concepts Demonstrated

- RTL design and synthesizable Verilog
- Sequential and combinational logic
- Register-based storage architectures
- Synchronous reset and clocked operations
- Multiport register-file architecture
- Byte-enable write operations
- Read-after-write data forwarding
- Self-checking testbench development
- FPGA synthesis and resource utilization analysis

## 9. Future Scope

Potential extensions include:

- Configurable numbers of read and write ports
- Integration with a processor datapath
- Integration with a simple RISC-V processor
- Comparison of alternative register-file implementation styles

## 10. Conclusion

This project implements and verifies an enhanced register-file architecture using Verilog HDL. It combines dual asynchronous reads, synchronous writes, byte-level updates, and forwarding logic in a synthesizable RTL design.

The project provides practical experience in digital hardware design, functional verification, and FPGA synthesis, forming a foundation for understanding processor datapaths and register-file architectures.

---

**Author:** Anit Maurya  
**Project:** Enhanced 32×32 Register File Using Verilog HDL

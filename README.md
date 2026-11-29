## Berk Muammer Kuzu

Digital Design Engineer in Ankara,Türkiye

### BLogic MCU — AI-Accelerated RISC-V Microcontroller

An open-source **RISC-V MCU with a custom TinyConv AI accelerator** for keyword spotting. Built around the **CV32E40P (RV32IMC)** core with AXI4 connectivity, FPGA validation and a **SKY130 ASIC** implementation.

Developed for TEKNOFEST 2026.

<table>
  <tr>
    <th width="66%">System Architecture</th>
    <th width="34%">SKY130 ASIC Layout</th>
  </tr>
  <tr>
    <td align="center">
      <a href="https://github.com/BLogic-Microelectronic/BLogic-MCU/blob/ba9c265ff537d47a3ea555e616a9f72481586d22/images/system_architecture_jtag.png">
        <img src="https://raw.githubusercontent.com/BLogic-Microelectronic/BLogic-MCU/ba9c265ff537d47a3ea555e616a9f72481586d22/images/system_architecture_jtag.png" width="560" alt="BLogic MCU system architecture: RISC-V core, AI accelerator, AXI4 interconnect, memories, peripherals and JTAG debug">
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/BLogic-Microelectronic/BLogic-MCU/blob/ba9c265ff537d47a3ea555e616a9f72481586d22/asic/results/images/asic_top_render_hd.png">
        <img src="https://raw.githubusercontent.com/BLogic-Microelectronic/BLogic-MCU/ba9c265ff537d47a3ea555e616a9f72481586d22/asic/results/images/asic_top_render_hd.png" width="280" alt="BLogic MCU SKY130 ASIC GDSII layout with SRAM macros and routed logic">
      </a>
    </td>
  </tr>
</table>

[Explore the project →](https://github.com/BLogic-Microelectronic/BLogic-MCU)

### Digital Design Drills — Building Blocks for My Own RISC-V Core

Nine small **VHDL-2008** drills, each with a spec and self-checking **cocotb** tests (most also have a plain VHDL testbench), checked against deliberately planted bugs. Three also have **SymbiYosys** proofs: round-robin fairness, the AXI4-Lite protocol and x0 = 0. Open-source flow (GHDL, Yosys, SymbiYosys, cocotb), run in CI.

| Clock domain crossing | Interfaces | RISC-V datapath |
|---|---|---|
| 2-FF synchronizer + metastability model | UART (8N1) | RV32I ALU + register file |
| Async FIFO with Gray pointers | AXI4-Lite slave | RV32M multiplier / divider |
| Sync FIFO + skid buffer | Round-robin arbiter | Direct-mapped cache |

[Explore the drills →](https://github.com/BerkmKuzu1/digital_design_drills)

### GitHub contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/contributions-dark.svg">
  <img src="assets/contributions-light.svg" alt="Donut charts of my GitHub contributions: the total since 2025 split by year, and each year split by type">
</picture>

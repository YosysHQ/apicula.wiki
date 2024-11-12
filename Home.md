This guide covers the main tools used in the open source FPGA development flow for Gowin FPGAs:

## Tool Flow Overview

1. [Yosys](https://github.com/yosyshq/yosys) - Synthesis
   - Converts your Verilog code into a netlist of basic logic elements
   - Optimizes and maps designs to FPGA primitives
   - Outputs JSON format for place & route

2. [nextpnr-himbaechel](https://github.com/YosysHQ/nextpnr) - Place & Route
   - Places logic elements on the physical FPGA
   - Routes connections between elements
   - Ensures timing constraints are met
   - Takes JSON from Yosys and outputs placed design

3. [gowin_pack](https://github.com/YosysHQ/apicula) - Bitstream Generation
   - Converts placed & routed design into binary bitstream
   - Handles device-specific configurations
   - Creates final `.fs` file for programming

4. [openFPGALoader](https://github.com/trabucayre/openFPGALoader) - Programming
   - Programs the bitstream onto the physical FPGA
   - Supports multiple programming interfaces
   - Handles device detection and configuration

## Basic Flow Example

```bash
# 1. Synthesize Verilog to JSON netlist
yosys -p "read_verilog design.v; synth_gowin -json design.json"

# 2. Place and route the design
nextpnr-himbaechel --json design.json --write placed.json \
                   --device GW1NR-LV9QN88PC6/I5 \
                   --vopt cst=constraints.cst

# 3. Generate bitstream
gowin_pack -d GW1N-9C -o final.fs placed.json

# 4. Program the FPGA
openFPGALoader -b tangnano9k final.fs
```

Check the individual tool documentation for detailed options and advanced usage.
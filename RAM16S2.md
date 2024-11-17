The RAM16S2 is a single-port SSRAM (Static Shift Register Array Memory) with 16 address depth and 2-bit data width. It has synchronous write and asynchronous read operations, implemented using LUTs in the CFU. The write operation is performed when WRE (Write Enable) is high, at the rising edge of CLK, while the read operation reads the data specified by the address corresponding to the data stored in RAM.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| AD | 4 | input |
| CLK | 1 | input |
| DI | 2 | input |
| DO | 2 | output |
| WRE | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT\_0 | 0 (0b0000000000000000) |
| INIT\_1 | 0 (0b0000000000000000) |


## Verilog Instantiation
```verilog
RAM16S2 #(
    .INIT_0(INIT_0),
    .INIT_1(INIT_1)
) ram16s2_inst (
    .AD(AD),
    .CLK(CLK),
    .DI(DI),
    .DO(DO),
    .WRE(WRE)
);
```

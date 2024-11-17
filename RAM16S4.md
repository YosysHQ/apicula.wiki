The RAM16S4 primitive is a single-port SSRAM with 16 address depth and 4-bit data width. It allows for both synchronous write and asynchronous read operations, with the same address used for both read and write operations. When WRE (Write Enable) is high, the data is loaded into the corresponding address in the memory at the rising edge of CLK (Clock). In a read operation, the data stored in RAM is read out based on the address specified.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| AD | 4 | input |
| CLK | 1 | input |
| DI | 4 | input |
| DO | 4 | output |
| WRE | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT\_0 | 0 (0b0000000000000000) |
| INIT\_1 | 0 (0b0000000000000000) |
| INIT\_2 | 0 (0b0000000000000000) |
| INIT\_3 | 0 (0b0000000000000000) |


## Verilog Instantiation
```verilog
RAM16S4 #(
    .INIT_0(INIT_0),
    .INIT_1(INIT_1),
    .INIT_2(INIT_2),
    .INIT_3(INIT_3)
) ram16s4_inst (
    .AD(AD),
    .CLK(CLK),
    .DI(DI),
    .DO(DO),
    .WRE(WRE)
);
```

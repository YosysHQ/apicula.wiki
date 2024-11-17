The RAM16S1 primitive is a single-port SSRAM with an address depth of 16 and a data width of 1. It has synchronous write operation, where data is loaded into the corresponding memory address at the rising edge of the clock (CLK) when the Write Enable (WRE) signal is high. The read and write addresses are the same, and during read operation, the data stored in RAM is retrieved based on the specified address.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| AD | 4 | input |
| CLK | 1 | input |
| DI | 1 | input |
| DO | 1 | output |
| WRE | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT\_0 | 0 (0b0000000000000000) |


## Verilog Instantiation
```verilog
RAM16S1 #(
    .INIT_0(INIT_0)
) ram16s1_inst (
    .AD(AD),
    .CLK(CLK),
    .DI(DI),
    .DO(DO),
    .WRE(WRE)
);
```

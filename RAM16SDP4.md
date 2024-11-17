The Gowin RAM16SDP4 primitive is a semi-dual-port SSRAM with 16 address depth and 4-bit data width. It has two asynchronous addresses, write address WAD and read address RAD, and performs write operations when WRE is high at the rising edge of CLK, loading data into the corresponding write address in the memory. Read operations are based on the read address to determine data in the corresponding location for output in the RAM.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLK | 1 | input |
| DI | 4 | input |
| DO | 4 | output |
| RAD | 4 | input |
| WAD | 4 | input |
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
RAM16SDP4 #(
    .INIT_0(INIT_0),
    .INIT_1(INIT_1),
    .INIT_2(INIT_2),
    .INIT_3(INIT_3)
) ram16sdp4_inst (
    .CLK(CLK),
    .DI(DI),
    .DO(DO),
    .RAD(RAD),
    .WAD(WAD),
    .WRE(WRE)
);
```

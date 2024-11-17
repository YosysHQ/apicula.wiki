The RAM16SDP1 primitive is a semi-dual-port SSRAM with 16 address depth and 1-bit data width. It has two asynchronous addresses, write address WAD and read address RAD. The write operation is performed when WRE is high, at the rising edge of CLK, loading data into the corresponding write address in memory. The read operation determines the output data by the read address, with no timing diagram provided to illustrate this functionality.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLK | 1 | input |
| DI | 1 | input |
| DO | 1 | output |
| RAD | 4 | input |
| WAD | 4 | input |
| WRE | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT\_0 | 0 (0b0000000000000000) |


## Verilog Instantiation
```verilog
RAM16SDP1 #(
    .INIT_0(INIT_0)
) ram16sdp1_inst (
    .CLK(CLK),
    .DI(DI),
    .DO(DO),
    .RAD(RAD),
    .WAD(WAD),
    .WRE(WRE)
);
```

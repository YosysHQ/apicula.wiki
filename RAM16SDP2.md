# RAM16SDP2

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLK | 1 | input |
| DI | 2 | input |
| DO | 2 | output |
| RAD | 4 | input |
| WAD | 4 | input |
| WRE | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT\_0 | 0 (0b0000000000000000) |
| INIT\_1 | 0 (0b0000000000000000) |


## Verilog Instantiation
```verilog
RAM16SDP2 #(
    .INIT_0(INIT_0),
    .INIT_1(INIT_1)
) ram16sdp2_inst (
    .CLK(CLK),
    .DI(DI),
    .DO(DO),
    .RAD(RAD),
    .WAD(WAD),
    .WRE(WRE)
);
```

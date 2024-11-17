# RAM16SDP1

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

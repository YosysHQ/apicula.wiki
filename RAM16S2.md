# RAM16S2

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

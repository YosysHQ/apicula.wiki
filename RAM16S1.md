# RAM16S1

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

# LUT2

## Ports

| Port | Size | Direction |
|------|------|-----------|
| F | 1 | output |
| I0 | 1 | input |
| I1 | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b0000) |


## Verilog Instantiation
```verilog
LUT2 #(
    .INIT(INIT)
) lut2_inst (
    .F(F),
    .I0(I0),
    .I1(I1)
);
```

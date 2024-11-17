# LUT1

## Ports

| Port | Size | Direction |
|------|------|-----------|
| F | 1 | output |
| I0 | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b00) |


## Verilog Instantiation
```verilog
LUT1 #(
    .INIT(INIT)
) lut1_inst (
    .F(F),
    .I0(I0)
);
```

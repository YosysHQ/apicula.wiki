# SAMB

## Ports

| Port | Size | Direction |
|------|------|-----------|
| ADWSEL | 1 | input |
| LOAD | 1 | input |
| SPIAD | 24 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| MODE | 0 (0b00) |


## Verilog Instantiation
```verilog
SAMB #(
    .MODE(MODE)
) samb_inst (
    .ADWSEL(ADWSEL),
    .LOAD(LOAD),
    .SPIAD(SPIAD)
);
```

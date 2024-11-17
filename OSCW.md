# OSCW

## Ports

| Port | Size | Direction |
|------|------|-----------|
| OSCOUT | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| FREQ\_DIV | 80 (0b00000000000000000000000001010000) |


## Verilog Instantiation
```verilog
OSCW #(
    .FREQ_DIV(FREQ_DIV)
) oscw_inst (
    .OSCOUT(OSCOUT)
);
```

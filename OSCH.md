# OSCH

## Ports

| Port | Size | Direction |
|------|------|-----------|
| OSCOUT | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| FREQ\_DIV | 96 (0b00000000000000000000000001100000) |


## Verilog Instantiation
```verilog
OSCH #(
    .FREQ_DIV(FREQ_DIV)
) osch_inst (
    .OSCOUT(OSCOUT)
);
```

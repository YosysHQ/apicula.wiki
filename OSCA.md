# OSCA

## Ports

| Port | Size | Direction |
|------|------|-----------|
| OSCEN | 1 | input |
| OSCOUT | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| FREQ\_DIV | 100 (0b00000000000000000000000001100100) |


## Verilog Instantiation
```verilog
OSCA #(
    .FREQ_DIV(FREQ_DIV)
) osca_inst (
    .OSCEN(OSCEN),
    .OSCOUT(OSCOUT)
);
```

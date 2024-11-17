


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| OSCEN | 1 | input |
| OSCOUT | 1 | output |
| OSCOUT30M | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| FREQ\_DIV | 100 (0b00000000000000000000000001100100) |


## Verilog Instantiation
```verilog
OSCF #(
    .FREQ_DIV(FREQ_DIV)
) oscf_inst (
    .OSCEN(OSCEN),
    .OSCOUT(OSCOUT),
    .OSCOUT30M(OSCOUT30M)
);
```

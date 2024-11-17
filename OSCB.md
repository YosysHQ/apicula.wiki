


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| FMODE | 1 | input |
| OSCEN | 1 | input |
| OSCOUT | 1 | output |
| OSCREF | 1 | output |
| RTCTRIM | 6 | input |
| RTRIM | 8 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| DYN\_TRIM\_EN | FALSE |
| FREQ\_DIV | 10 (0b00000000000000000000000000001010) |
| FREQ\_MODE | 25 |


## Verilog Instantiation
```verilog
OSCB #(
    .DYN_TRIM_EN(DYN_TRIM_EN),
    .FREQ_DIV(FREQ_DIV),
    .FREQ_MODE(FREQ_MODE)
) oscb_inst (
    .FMODE(FMODE),
    .OSCEN(OSCEN),
    .OSCOUT(OSCOUT),
    .OSCREF(OSCREF),
    .RTCTRIM(RTCTRIM),
    .RTRIM(RTRIM)
);
```

The GOWIN OSCO primitive supports dynamic shutdowning of the oscillator and regulator power supply, utilizing an on-chip crystal.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| OSCEN | 1 | input |
| OSCOUT | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| FREQ\_DIV | 100 (0b00000000000000000000000001100100) |
| REGULATOR\_EN | 0 (0b0) |


## Verilog Instantiation
```verilog
OSCO #(
    .FREQ_DIV(FREQ_DIV),
    .REGULATOR_EN(REGULATOR_EN)
) osco_inst (
    .OSCEN(OSCEN),
    .OSCOUT(OSCOUT)
);
```

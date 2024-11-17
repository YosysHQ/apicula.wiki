The Gowin OSCZ primitive is an on-chip oscillator that supports dynamically shutting down, with a clock accuracy up to ±5%. It provides a clock source for MSPI programming and user designs. The output clock frequency can be obtained by dividing the OSC oscillation frequency (foscz) by the FREQ\_DIV parameter, which has a range of 2~128 and must be an even number.


This device is supported in Apicula.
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
OSCZ #(
    .FREQ_DIV(FREQ_DIV)
) oscz_inst (
    .OSCEN(OSCEN),
    .OSCOUT(OSCOUT)
);
```

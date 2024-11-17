The Gowin OSCA primitive is a programmable on-chip crystal oscillator that provides a clock source for MSPI programming mode, supports dynamic on/off, and offers a clock resource for user designs. It can be configured to produce up to 64 different clock frequencies by setting the FREQ\_DIV parameter, with an output clock frequency calculated by fCLKOUT = fossc/FREQ\_DIV, where fossc is the OSC oscillation frequency.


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


## Verilog Instantiation
```verilog
OSCA #(
    .FREQ_DIV(FREQ_DIV)
) osca_inst (
    .OSCEN(OSCEN),
    .OSCOUT(OSCOUT)
);
```

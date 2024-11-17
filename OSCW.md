The Gowin OSCW primitive, also known as on-chip crystal oscillator, is a clocking component that generates a clock signal. It takes in an enable input (OSCEN) and produces an output clock signal (OSCOUT). The frequency of the generated clock can be set using the FREQ\_DIV parameter, which has been defined with a default value of 100. The REGULATOR\_EN bit, which is initially disabled (set to '0'), appears to be related to the regulation or control of the oscillator's operation.


This device is not yet supported in Apicula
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

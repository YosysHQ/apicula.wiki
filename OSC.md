# OSC

## Ports

| Port | Size | Direction |
|------|------|-----------|
| OSCOUT | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| DEVICE | GW1N-4 |
| FREQ\_DIV | 100 (0b00000000000000000000000001100100) |


## Verilog Instantiation
```verilog
OSC #(
    .DEVICE(DEVICE),
    .FREQ_DIV(FREQ_DIV)
) osc_inst (
    .OSCOUT(OSCOUT)
);
```

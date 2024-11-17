The Gowin DFFPE primitive is a D flip-flop with clock enable and asynchronous preset, which is pos-edge triggered. It has ports for data input (D), clock input (CLK), asynchronous preset (PRESET), and clock enable (CE). The primitive is designed to update the output (Q) based on the rising edge of the CLK signal when CE is high, and can be preset to a specific value using the PRESET input.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
| CLK | 1 | input |
| D | 1 | input |
| PRESET | 1 | input |
| Q | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 1 (0b1) |


## Verilog Instantiation
```verilog
DFFPE #(
    .INIT(INIT)
) dffpe_inst (
    .CE(CE),
    .CLK(CLK),
    .D(D),
    .PRESET(PRESET),
    .Q(Q)
);
```

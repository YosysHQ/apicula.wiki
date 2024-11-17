The DFFNPE primitive, also known as a D Flip-Flop with clock enable and asynchronous preset, is neg-edge triggered. It has four ports: D (data input), CLK (clock input), PRESET (asynchronous preset input), CE (clock enable input), and Q (output data). The primitive can be configured to have an initial value of either 1'b0 or 1'b1.


This device is not yet supported in Apicula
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
DFFNPE #(
    .INIT(INIT)
) dffnpe_inst (
    .CE(CE),
    .CLK(CLK),
    .D(D),
    .PRESET(PRESET),
    .Q(Q)
);
```

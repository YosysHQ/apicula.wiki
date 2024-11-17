The Gowin DFFSE primitive is a D flip-flop with clock enable and synchronous set, triggered by the rising edge. It has five ports: D (data input), CLK (clock input), SET (synchronous set signal), CE (clock enable signal), and Q (output data output). The parameters include INIT, which sets the initial value of the DFFSE to 1'b1. This primitive can be instantiated in a Verilog description using the following syntax: `DFFSE instName (.D(D), .CLK(CLK), .SET(SET), .CE(CE), .Q(Q));`. The SET signal is active-high, meaning it must be asserted high to set the output Q to 1.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
| CLK | 1 | input |
| D | 1 | input |
| Q | 1 | output |
| SET | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 1 (0b1) |


## Verilog Instantiation
```verilog
DFFSE #(
    .INIT(INIT)
) dffse_inst (
    .CE(CE),
    .CLK(CLK),
    .D(D),
    .Q(Q),
    .SET(SET)
);
```

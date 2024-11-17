The DFFNS primitive is a digital flip-flop that captures the input data (D) on the falling edge of the clock signal (CLK), storing it in the output register Q. The SET input, active-high, has the effect of setting the output to 1 when asserted, regardless of the current state of the flip-flop.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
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
DFFNS #(
    .INIT(INIT)
) dffns_inst (
    .CLK(CLK),
    .D(D),
    .Q(Q),
    .SET(SET)
);
```

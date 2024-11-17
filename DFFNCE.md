The DFFNCE primitive is a D Flip-Flop with clock enable and asynchronous clear. It has three ports: Q (output), D (input data), CLK (clock input), CLEAR (asynchronous clear), and CE (clock enable). The flip-flop is neg-edge triggered, meaning it captures the input value on the falling edge of the clock signal when the clock enable (CE) is high.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
| CLEAR | 1 | input |
| CLK | 1 | input |
| D | 1 | input |
| Q | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b0) |


## Verilog Instantiation
```verilog
DFFNCE #(
    .INIT(INIT)
) dffnce_inst (
    .CE(CE),
    .CLEAR(CLEAR),
    .CLK(CLK),
    .D(D),
    .Q(Q)
);
```

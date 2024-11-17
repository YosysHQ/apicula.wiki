The DFFRE primitive, also known as a D Flip-Flop with Clock Enable and Synchronous Reset, is a digital logic primitive that captures the input data on the rising edge of the clock (pos-edge triggered) when the clock enable signal is active. The synchronous reset signal can be used to reset the output to its initial value when high.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
| CLK | 1 | input |
| D | 1 | input |
| Q | 1 | output |
| RESET | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b0) |


## Verilog Instantiation
```verilog
DFFRE #(
    .INIT(INIT)
) dffre_inst (
    .CE(CE),
    .CLK(CLK),
    .D(D),
    .Q(Q),
    .RESET(RESET)
);
```

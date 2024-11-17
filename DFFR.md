The Gowin DFFR primitive is a D flip-flop with synchronous reset. It has four ports: D (data input), CLK (clock), Q (output), and RESET, but the functionality of the RESET port is not specified in the provided text. The primitive is pos-edge triggered, meaning that it updates its output on the rising edge of the clock signal.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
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
DFFR #(
    .INIT(INIT)
) dffr_inst (
    .CLK(CLK),
    .D(D),
    .Q(Q),
    .RESET(RESET)
);
```

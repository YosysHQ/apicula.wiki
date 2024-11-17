The Gowin DFFC (D Flip-Flop with asynchronous clear) primitive is a pos-edge triggered flip-flop, meaning that it captures the input data on the rising edge of the clock signal. The primitive has three ports: D for input data, CLK for clock input, and CLEAR for asynchronous clear, which is active-high. When CLEAR is high, the output Q is cleared to its initial value, which is 0 by default.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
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
DFFC #(
    .INIT(INIT)
) dffc_inst (
    .CLEAR(CLEAR),
    .CLK(CLK),
    .D(D),
    .Q(Q)
);
```

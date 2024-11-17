The DFFNR primitive is a generic flip-flop with synchronous reset, which is neg-edge triggered. It has four ports: D (data input), CLK (clock input), RESET (synchronous reset active-high), and Q (data output). The initial value of the data output is '0' by default.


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
DFFNR #(
    .INIT(INIT)
) dffnr_inst (
    .CLK(CLK),
    .D(D),
    .Q(Q),
    .RESET(RESET)
);
```

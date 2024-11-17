The DFFN primitive is a generic D Flip-Flop with neg-edge clock, where data (D) is captured on the falling edge of the clock (CLK). The output (Q) will be the same as the input (D) at the next clock cycle. The initial value of the flip-flop is pre-set to '0' by default.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLK | 1 | input |
| D | 1 | input |
| Q | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b0) |


## Verilog Instantiation
```verilog
DFFN #(
    .INIT(INIT)
) dffn_inst (
    .CLK(CLK),
    .D(D),
    .Q(Q)
);
```

The DFFNP primitive is a digital flip-flop with asynchronous preset, which means that it can be preset (i.e., cleared) by an active-low asynchronous input. The functionality of this primitive is summarized as follows: the Q output will follow the D input when the CLK input is high, and the Q output will be set to 0 (reset) when the RESET input is low, regardless of the state of the other inputs.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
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
DFFNP #(
    .INIT(INIT)
) dffnp_inst (
    .CLK(CLK),
    .D(D),
    .PRESET(PRESET),
    .Q(Q)
);
```

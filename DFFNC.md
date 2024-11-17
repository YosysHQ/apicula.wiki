The DFFNC primitive is a neg-edge triggered D Flip-Flop with asynchronous clear. It has four ports: D (input data), CLK (clock input), CLEAR (asynchronous clear, active-high), and Q (output data). The default initial value of the DFFNC is 1'b0.


This device is not yet supported in Apicula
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
DFFNC #(
    .INIT(INIT)
) dffnc_inst (
    .CLEAR(CLEAR),
    .CLK(CLK),
    .D(D),
    .Q(Q)
);
```

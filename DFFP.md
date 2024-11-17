The Gowin DFFP primitive is a D Flip-Flop with asynchronous preset, which is pos-edge triggered. It has four ports: "D" for data input, "CLK" for clock input, "PRESET" for asynchronous preset (active-high), and "Q" for data output. The default initial value of the primitive is 1'b1.


This device is supported in Apicula.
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
DFFP #(
    .INIT(INIT)
) dffp_inst (
    .CLK(CLK),
    .D(D),
    .PRESET(PRESET),
    .Q(Q)
);
```

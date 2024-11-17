The DFFS primitive is a D Flip-Flop with synchronous set, which is pos-edge triggered. It has three ports: D for input data, CLK for clock input, and SET for synchronous set, active-high.


This device is supported in Apicula.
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
DFFS #(
    .INIT(INIT)
) dffs_inst (
    .CLK(CLK),
    .D(D),
    .Q(Q),
    .SET(SET)
);
```

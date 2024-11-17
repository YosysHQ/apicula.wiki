# DFFPE

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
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
DFFPE #(
    .INIT(INIT)
) dffpe_inst (
    .CE(CE),
    .CLK(CLK),
    .D(D),
    .PRESET(PRESET),
    .Q(Q)
);
```

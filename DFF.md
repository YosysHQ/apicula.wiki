# DFF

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
DFF #(
    .INIT(INIT)
) dff_inst (
    .CLK(CLK),
    .D(D),
    .Q(Q)
);
```

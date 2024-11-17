# IDDRC

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLEAR | 1 | input |
| CLK | 1 | input |
| D | 1 | input |
| Q0 | 1 | output |
| Q1 | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| Q0\_INIT | 0 (0b0) |
| Q1\_INIT | 0 (0b0) |


## Verilog Instantiation
```verilog
IDDRC #(
    .Q0_INIT(Q0_INIT),
    .Q1_INIT(Q1_INIT)
) iddrc_inst (
    .CLEAR(CLEAR),
    .CLK(CLK),
    .D(D),
    .Q0(Q0),
    .Q1(Q1)
);
```

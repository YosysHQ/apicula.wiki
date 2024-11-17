


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| IB | 1 | input |
| O | 1 | output |
| RTEN | 1 | input |


## Verilog Instantiation
```verilog
ELVDS_IBUF_R elvds_ibuf_r_inst (
    .I(I),
    .IB(IB),
    .O(O),
    .RTEN(RTEN)
);
```

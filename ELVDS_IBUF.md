


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| IB | 1 | input |
| O | 1 | output |


## Verilog Instantiation
```verilog
ELVDS_IBUF elvds_ibuf_inst (
    .I(I),
    .IB(IB),
    .O(O)
);
```

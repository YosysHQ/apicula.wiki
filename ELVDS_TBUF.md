


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| O | 1 | output |
| OB | 1 | output |
| OEN | 1 | input |


## Verilog Instantiation
```verilog
ELVDS_TBUF elvds_tbuf_inst (
    .I(I),
    .O(O),
    .OB(OB),
    .OEN(OEN)
);
```

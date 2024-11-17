# TBUF

## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| O | 1 | output |
| OEN | 1 | input |


## Verilog Instantiation
```verilog
TBUF tbuf_inst (
    .I(I),
    .O(O),
    .OEN(OEN)
);
```

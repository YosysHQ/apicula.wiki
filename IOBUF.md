# IOBUF

## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| IO | 1 | inout |
| O | 1 | output |
| OEN | 1 | input |


## Verilog Instantiation
```verilog
IOBUF iobuf_inst (
    .I(I),
    .IO(IO),
    .O(O),
    .OEN(OEN)
);
```

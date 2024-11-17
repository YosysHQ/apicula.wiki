# I3C\_IOBUF

## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| IO | 1 | inout |
| MODESEL | 1 | input |
| O | 1 | output |


## Verilog Instantiation
```verilog
I3C_IOBUF i3c_iobuf_inst (
    .I(I),
    .IO(IO),
    .MODESEL(MODESEL),
    .O(O)
);
```

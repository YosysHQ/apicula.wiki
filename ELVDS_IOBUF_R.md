# ELVDS\_IOBUF\_R

## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| IO | 1 | inout |
| IOB | 1 | inout |
| O | 1 | output |
| OEN | 1 | input |
| RTEN | 1 | input |


## Verilog Instantiation
```verilog
ELVDS_IOBUF_R elvds_iobuf_r_inst (
    .I(I),
    .IO(IO),
    .IOB(IOB),
    .O(O),
    .OEN(OEN),
    .RTEN(RTEN)
);
```

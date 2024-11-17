


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| IO | 1 | inout |
| IOB | 1 | inout |
| O | 1 | output |
| OEN | 1 | input |


## Verilog Instantiation
```verilog
TLVDS_IOBUF tlvds_iobuf_inst (
    .I(I),
    .IO(IO),
    .IOB(IOB),
    .O(O),
    .OEN(OEN)
);
```

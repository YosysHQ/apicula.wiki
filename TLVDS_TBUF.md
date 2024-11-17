# TLVDS\_TBUF

## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| O | 1 | output |
| OB | 1 | output |
| OEN | 1 | input |


## Verilog Instantiation
```verilog
TLVDS_TBUF tlvds_tbuf_inst (
    .I(I),
    .O(O),
    .OB(OB),
    .OEN(OEN)
);
```

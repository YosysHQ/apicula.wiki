


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| O | 1 | output |
| OB | 1 | output |


## Verilog Instantiation
```verilog
TLVDS_OBUF tlvds_obuf_inst (
    .I(I),
    .O(O),
    .OB(OB)
);
```

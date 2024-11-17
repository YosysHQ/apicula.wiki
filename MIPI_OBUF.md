# MIPI\_OBUF

## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| IB | 1 | input |
| MODESEL | 1 | input |
| O | 1 | output |
| OB | 1 | output |


## Verilog Instantiation
```verilog
MIPI_OBUF mipi_obuf_inst (
    .I(I),
    .IB(IB),
    .MODESEL(MODESEL),
    .O(O),
    .OB(OB)
);
```

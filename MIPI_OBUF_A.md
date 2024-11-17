# MIPI\_OBUF\_A

## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| IB | 1 | input |
| IL | 1 | input |
| IO | 1 | inout |
| IOB | 1 | inout |
| MODESEL | 1 | input |
| O | 1 | output |
| OB | 1 | output |
| OEN | 1 | input |
| OENB | 1 | input |


## Verilog Instantiation
```verilog
MIPI_OBUF_A mipi_obuf_a_inst (
    .I(I),
    .IB(IB),
    .IL(IL),
    .IO(IO),
    .IOB(IOB),
    .MODESEL(MODESEL),
    .O(O),
    .OB(OB),
    .OEN(OEN),
    .OENB(OENB)
);
```

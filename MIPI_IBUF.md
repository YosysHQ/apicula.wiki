# MIPI\_IBUF

## Ports

| Port | Size | Direction |
|------|------|-----------|
| HSEN | 1 | input |
| HSREN | 1 | input |
| I | 1 | input |
| IB | 1 | input |
| IO | 1 | inout |
| IOB | 1 | inout |
| OB | 1 | output |
| OEN | 1 | input |
| OENB | 1 | input |
| OH | 1 | output |
| OL | 1 | output |


## Verilog Instantiation
```verilog
MIPI_IBUF mipi_ibuf_inst (
    .HSEN(HSEN),
    .HSREN(HSREN),
    .I(I),
    .IB(IB),
    .IO(IO),
    .IOB(IOB),
    .OB(OB),
    .OEN(OEN),
    .OENB(OENB),
    .OH(OH),
    .OL(OL)
);
```

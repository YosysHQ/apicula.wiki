The MIPI\_OBUF\_A primitive is used as a (HS) MIPI output buffer when MODESEL is high, and as a (LP) MIPI output buffer with IL signal input in LP mode when MODESEL is low. It supports devices from the LittleBee GW1N and GW1NR series, apart from those listed in Table 3-12, as per Table 3-14, and does not support certain specific devices such as GW5A-138B, GW5AS-138B, GW5AST-138B, GW5AT-138B, and GW5AT-75B.


This device is not yet supported in Apicula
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

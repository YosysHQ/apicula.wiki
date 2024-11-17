The Gowin MIPI\_OBUF\_A primitive is a MIPI output buffer that includes both High-Speed (HS) mode and Low-Power (LP) mode. When MODESEL is high, it operates in HS mode; when MODESEL is low, it operates in LP mode. In LP mode, the IL port is used as an A input, whereas in HS mode, only I is used. This primitive supports devices such as GW1N and GW1NR series from LittleBee.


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

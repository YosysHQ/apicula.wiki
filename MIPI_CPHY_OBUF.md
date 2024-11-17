The MIPI\_CPHY\_OBUF primitive includes HS (high-speed) and LP (low-power) modes. In HS mode, when MODESEL is high, it acts as a MIPI CPHY output buffer with three pairs of I/Os: (I0, O0), (I1, O1), and (I2, O2). When MODESEL is low, it acts as an LP MIPI CPHY bi-directional buffer.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| I0 | 1 | input |
| I1 | 1 | input |
| I2 | 1 | input |
| IB0 | 1 | input |
| IB1 | 1 | input |
| IB2 | 1 | input |
| IL0 | 1 | input |
| IL1 | 1 | input |
| IL2 | 1 | input |
| IO0 | 1 | inout |
| IO1 | 1 | inout |
| IO2 | 1 | inout |
| IOB0 | 1 | inout |
| IOB1 | 1 | inout |
| IOB2 | 1 | inout |
| MODESEL | 1 | input |
| O0 | 1 | output |
| O1 | 1 | output |
| O2 | 1 | output |
| OB0 | 1 | output |
| OB1 | 1 | output |
| OB2 | 1 | output |
| OEN | 1 | input |
| OENB | 1 | input |
| VCOME | 1 | input |


## Verilog Instantiation
```verilog
MIPI_CPHY_OBUF mipi_cphy_obuf_inst (
    .I0(I0),
    .I1(I1),
    .I2(I2),
    .IB0(IB0),
    .IB1(IB1),
    .IB2(IB2),
    .IL0(IL0),
    .IL1(IL1),
    .IL2(IL2),
    .IO0(IO0),
    .IO1(IO1),
    .IO2(IO2),
    .IOB0(IOB0),
    .IOB1(IOB1),
    .IOB2(IOB2),
    .MODESEL(MODESEL),
    .O0(O0),
    .O1(O1),
    .O2(O2),
    .OB0(OB0),
    .OB1(OB1),
    .OB2(OB2),
    .OEN(OEN),
    .OENB(OENB),
    .VCOME(VCOME)
);
```

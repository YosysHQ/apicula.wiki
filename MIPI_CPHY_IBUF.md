The MIPI\_CPHY\_IBUF primitive supports both LP (Low Power) mode and HS (High Speed) mode. In LP mode, it allows for bidirectional functionality when OEN is low, and switching between input and output based on the states of OEN, OENB, OL0/OL1/OL2, and OB0/OB1/OB2. In HS mode, IO0, IOB0, IO1, IOB1, IO2, and IOB2 are differential inputs with outputs OH0, OH1, and OH2 controlled by HSEN.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| HSEN | 1 | input |
| I0 | 1 | input |
| I1 | 1 | input |
| I2 | 1 | input |
| IB0 | 1 | input |
| IB1 | 1 | input |
| IB2 | 1 | input |
| IO0 | 1 | inout |
| IO1 | 1 | inout |
| IO2 | 1 | inout |
| IOB0 | 1 | inout |
| IOB1 | 1 | inout |
| IOB2 | 1 | inout |
| OB0 | 1 | output |
| OB1 | 1 | output |
| OB2 | 1 | output |
| OEN | 1 | input |
| OENB | 1 | input |
| OH0 | 1 | output |
| OH1 | 1 | output |
| OH2 | 1 | output |
| OL0 | 1 | output |
| OL1 | 1 | output |
| OL2 | 1 | output |


## Verilog Instantiation
```verilog
MIPI_CPHY_IBUF mipi_cphy_ibuf_inst (
    .HSEN(HSEN),
    .I0(I0),
    .I1(I1),
    .I2(I2),
    .IB0(IB0),
    .IB1(IB1),
    .IB2(IB2),
    .IO0(IO0),
    .IO1(IO1),
    .IO2(IO2),
    .IOB0(IOB0),
    .IOB1(IOB1),
    .IOB2(IOB2),
    .OB0(OB0),
    .OB1(OB1),
    .OB2(OB2),
    .OEN(OEN),
    .OENB(OENB),
    .OH0(OH0),
    .OH1(OH1),
    .OH2(OH2),
    .OL0(OL0),
    .OL1(OL1),
    .OL2(OL2)
);
```

The MIPI\_IBUF primitive supports two modes: LP (Low-Power) mode and HS (High-Speed) mode. In LP mode, it provides bi-directional functionality with different behavior based on the state of the OEN and OENB inputs. When OEN is low, I is input and IO is output; when OEN is high, IO is input and OL is output; when OENB is low, IB is input and IOB is output; when OENB is high, IOB is input and OB is output. In HS mode, IO and IOB are the differential inputs, with OH as the output, and HSREN controlling the termination resistor.


This device is not yet supported in Apicula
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

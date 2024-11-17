The ELVDS\_IBUF\_MIPI primitive supports both Low-Power (LP) and High-Speed (HS) modes, with Port I and Port IB connected to a pad. In LP mode, Port IB is an input and Port OL is an output, while in HS mode, Port I and Port IB are differential inputs and Port OH is an output.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| IB | 1 | input |
| OH | 1 | output |
| OL | 1 | output |


## Verilog Instantiation
```verilog
ELVDS_IBUF_MIPI elvds_ibuf_mipi_inst (
    .I(I),
    .IB(IB),
    .OH(OH),
    .OL(OL)
);
```

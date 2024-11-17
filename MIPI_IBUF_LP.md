


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| IB | 1 | input |
| OB | 1 | output |
| OL | 1 | output |


## Verilog Instantiation
```verilog
MIPI_IBUF_LP mipi_ibuf_lp_inst (
    .I(I),
    .IB(IB),
    .OB(OB),
    .OL(OL)
);
```

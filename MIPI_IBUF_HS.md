


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| IB | 1 | input |
| OH | 1 | output |


## Verilog Instantiation
```verilog
MIPI_IBUF_HS mipi_ibuf_hs_inst (
    .I(I),
    .IB(IB),
    .OH(OH)
);
```

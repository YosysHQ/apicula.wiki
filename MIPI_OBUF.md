The MIPI\_OBUF primitive is used as an (HS) MIPI output buffer when the MODESEL input is high, and as a (LP) MIPI output buffer when the MODESEL input is low. It does not provide any additional information about its functionality beyond this mode-dependent behavior.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| IB | 1 | input |
| MODESEL | 1 | input |
| O | 1 | output |
| OB | 1 | output |


## Verilog Instantiation
```verilog
MIPI_OBUF mipi_obuf_inst (
    .I(I),
    .IB(IB),
    .MODESEL(MODESEL),
    .O(O),
    .OB(OB)
);
```

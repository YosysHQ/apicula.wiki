The Gowin MIPI\_OBUF primitive is a configurable output buffer that can function as either a (HS) High-Speed MIPI output buffer when MODESEL is high or as a (LP) Low-Power MIPI output buffer when MODESEL is low, without further specifying its functionality.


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

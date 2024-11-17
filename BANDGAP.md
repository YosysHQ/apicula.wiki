The BANDGAP primitive is used to provide constant voltage and current for certain modules in the chip, including OSC, PLL, and FLASH. If turned off, this can reduce power consumption. It is supported by the LittleBee family series, specifically devices GW1NZ, GW1N, and GW1NR.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| BGEN | 1 | input |


## Verilog Instantiation
```verilog
BANDGAP bandgap_inst (
    .BGEN(BGEN)
);
```

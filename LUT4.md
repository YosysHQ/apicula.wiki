The Gowin LUT4 primitive is a 4-input look-up table that stores 16-bit data. After initialization, it allows for data lookup based on a 4-bit input address, outputting the corresponding 16-bit data value. The LUT4 has four inputs (I0-I3) and one output (F), with an optional parameter (INIT) to set the initial contents of the table from 0 to 65535 (hexadecimal values 0000 to ffff).


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| F | 1 | output |
| I0 | 1 | input |
| I1 | 1 | input |
| I2 | 1 | input |
| I3 | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b0000000000000000) |


## Verilog Instantiation
```verilog
LUT4 #(
    .INIT(INIT)
) lut4_inst (
    .F(F),
    .I0(I0),
    .I1(I1),
    .I2(I2),
    .I3(I3)
);
```

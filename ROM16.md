The ROM16 primitive is a read-only memory with 16 address depth and 1-bit data width. It reads the data specified by the address corresponding to the data stored in ROM, as described in the functional description of the primitive.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| AD | 4 | input |
| DO | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT\_0 | 0 (0b0000000000000000) |


## Verilog Instantiation
```verilog
ROM16 #(
    .INIT_0(INIT_0)
) rom16_inst (
    .AD(AD),
    .DO(DO)
);
```

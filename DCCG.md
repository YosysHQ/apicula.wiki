The HCLK duty cycle correction module (DCCG) is a primitive that takes in an input clock signal (CLKIN) and outputs a corrected clock signal (CLKOUT). It has four modes of operation, including buffered mode, +80ps mode, -80ps mode, and another +80ps mode. The DCCG can be instantiated using the following Verilog code: `PORT MAP(CLKIN=>clkin, CLKOUT=>clkout);`.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CLKIN | 1 | input |
| CLKOUT | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| DCC\_MODE | 0 (0b00) |


## Verilog Instantiation
```verilog
DCCG #(
    .DCC_MODE(DCC_MODE)
) dccg_inst (
    .CLKIN(CLKIN),
    .CLKOUT(CLKOUT)
);
```

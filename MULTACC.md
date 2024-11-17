


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CASI | 24 | input |
| CASO | 24 | output |
| CE | 1 | input |
| CLK | 1 | input |
| COFFIN0 | 6 | input |
| COFFIN1 | 6 | input |
| COFFIN2 | 6 | input |
| DATAIN0 | 10 | input |
| DATAIN1 | 10 | input |
| DATAIN2 | 10 | input |
| DATAO | 24 | output |
| RSTN | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| ACC\_EN | FALSE |
| CASI\_EN | FALSE |
| CASO\_EN | FALSE |
| COFFIN\_WIDTH | 4 (0b00000000000000000000000000000100) |
| DATAIN\_WIDTH | 8 (0b00000000000000000000000000001000) |
| IREG | 0 (0b0) |
| OREG | 0 (0b0) |
| PREG | 0 (0b0) |


## Verilog Instantiation
```verilog
MULTACC #(
    .ACC_EN(ACC_EN),
    .CASI_EN(CASI_EN),
    .CASO_EN(CASO_EN),
    .COFFIN_WIDTH(COFFIN_WIDTH),
    .DATAIN_WIDTH(DATAIN_WIDTH),
    .IREG(IREG),
    .OREG(OREG),
    .PREG(PREG)
) multacc_inst (
    .CASI(CASI),
    .CASO(CASO),
    .CE(CE),
    .CLK(CLK),
    .COFFIN0(COFFIN0),
    .COFFIN1(COFFIN1),
    .COFFIN2(COFFIN2),
    .DATAIN0(DATAIN0),
    .DATAIN1(DATAIN1),
    .DATAIN2(DATAIN2),
    .DATAO(DATAO),
    .RSTN(RSTN)
);
```

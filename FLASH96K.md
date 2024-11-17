FLASH96K has the following features. 
 100,000 write cycles 
 Data retention for more than 10 years (+85℃) 
 8/16/32 bits data-in and data-out 
 Size: 48 rows * 64 columns * 32 bits = 96 Kbits 
 Page size: 256 bytes 
 3 μA standby current


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| ACLK | 1 | input |
| CA | 6 | input |
| DIN | 32 | input |
| DOUT | 32 | output |
| MODE | 4 | input |
| OE | 1 | input |
| PA | 6 | input |
| PE | 1 | input |
| PW | 1 | input |
| RA | 6 | input |
| RBYTESEL | 2 | input |
| RESET | 1 | input |
| RMODE | 2 | input |
| SEQ | 2 | input |
| WBYTESEL | 2 | input |
| WMODE | 2 | input |


## Verilog Instantiation
```verilog
FLASH96K flash96k_inst (
    .ACLK(ACLK),
    .CA(CA),
    .DIN(DIN),
    .DOUT(DOUT),
    .MODE(MODE),
    .OE(OE),
    .PA(PA),
    .PE(PE),
    .PW(PW),
    .RA(RA),
    .RBYTESEL(RBYTESEL),
    .RESET(RESET),
    .RMODE(RMODE),
    .SEQ(SEQ),
    .WBYTESEL(WBYTESEL),
    .WMODE(WMODE)
);
```




This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| ADA | 11 | input |
| ADB | 11 | input |
| CLKA | 1 | input |
| CLKB | 1 | input |
| DI | 68 | input |
| DO | 68 | output |
| RE | 1 | input |
| WE | 1 | input |


## Verilog Instantiation
```verilog
SDP136K sdp136k_inst (
    .ADA(ADA),
    .ADB(ADB),
    .CLKA(CLKA),
    .CLKB(CLKB),
    .DI(DI),
    .DO(DO),
    .RE(RE),
    .WE(WE)
);
```

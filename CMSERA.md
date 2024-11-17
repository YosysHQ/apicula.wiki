The CMSERA primitive continuously monitors configuration memory, detects soft errors, and attempts to correct them within its capabilities. This is accomplished by reading the configuration memory frame by frame, performing ECC decoding and CRC, correcting a limited number of error bits by reprogramming the corrected frame data back into SRAM, and using the SEREN signal to start or stop this process based on critical signal transitions.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| ASRINC | 1 | output |
| ASRRESET | 1 | output |
| CLK | 1 | input |
| CRCDONE | 1 | output |
| CRCERR | 1 | output |
| DSRRD | 1 | output |
| DSRWR | 1 | output |
| ECCCORR | 1 | output |
| ECCDEC | 1 | output |
| ECCUNCORR | 1 | output |
| ERR0INJECT | 1 | input |
| ERR0LOC | 27 | output |
| ERR1INJECT | 1 | input |
| ERR1LOC | 27 | output |
| ERRINJ0LOC | 7 | input |
| ERRINJ1LOC | 7 | input |
| REFCLK | 1 | output |
| RUNNING | 1 | output |
| SEREN | 3 | input |


## Verilog Instantiation
```verilog
CMSERA cmsera_inst (
    .ASRINC(ASRINC),
    .ASRRESET(ASRRESET),
    .CLK(CLK),
    .CRCDONE(CRCDONE),
    .CRCERR(CRCERR),
    .DSRRD(DSRRD),
    .DSRWR(DSRWR),
    .ECCCORR(ECCCORR),
    .ECCDEC(ECCDEC),
    .ECCUNCORR(ECCUNCORR),
    .ERR0INJECT(ERR0INJECT),
    .ERR0LOC(ERR0LOC),
    .ERR1INJECT(ERR1INJECT),
    .ERR1LOC(ERR1LOC),
    .ERRINJ0LOC(ERRINJ0LOC),
    .ERRINJ1LOC(ERRINJ1LOC),
    .REFCLK(REFCLK),
    .RUNNING(RUNNING),
    .SEREN(SEREN)
);
```

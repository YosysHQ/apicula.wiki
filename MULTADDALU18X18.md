


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| A0 | 18 | input |
| A1 | 18 | input |
| ACCLOAD | 1 | input |
| ASEL | 2 | input |
| ASIGN | 2 | input |
| B0 | 18 | input |
| B1 | 18 | input |
| BSEL | 2 | input |
| BSIGN | 2 | input |
| C | 54 | input |
| CASI | 55 | input |
| CASO | 55 | output |
| CE | 1 | input |
| CLK | 1 | input |
| DOUT | 54 | output |
| RESET | 1 | input |
| SIA | 18 | input |
| SIB | 18 | input |
| SOA | 18 | output |
| SOB | 18 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| A0REG | 0 (0b0) |
| A1REG | 0 (0b0) |
| ACCLOAD\_REG0 | 0 (0b0) |
| ACCLOAD\_REG1 | 0 (0b0) |
| ASIGN0\_REG | 0 (0b0) |
| ASIGN1\_REG | 0 (0b0) |
| B0REG | 0 (0b0) |
| B1REG | 0 (0b0) |
| BSIGN0\_REG | 0 (0b0) |
| BSIGN1\_REG | 0 (0b0) |
| B\_ADD\_SUB | 0 (0b0) |
| CREG | 0 (0b0) |
| C\_ADD\_SUB | 0 (0b0) |
| MULTADDALU18X18\_MODE | 0 (0b00000000000000000000000000000000) |
| MULT\_RESET\_MODE | SYNC |
| OUT\_REG | 0 (0b0) |
| PIPE0\_REG | 0 (0b0) |
| PIPE1\_REG | 0 (0b0) |
| SOA\_REG | 0 (0b0) |


## Verilog Instantiation
```verilog
MULTADDALU18X18 #(
    .A0REG(A0REG),
    .A1REG(A1REG),
    .ACCLOAD_REG0(ACCLOAD_REG0),
    .ACCLOAD_REG1(ACCLOAD_REG1),
    .ASIGN0_REG(ASIGN0_REG),
    .ASIGN1_REG(ASIGN1_REG),
    .B0REG(B0REG),
    .B1REG(B1REG),
    .BSIGN0_REG(BSIGN0_REG),
    .BSIGN1_REG(BSIGN1_REG),
    .B_ADD_SUB(B_ADD_SUB),
    .CREG(CREG),
    .C_ADD_SUB(C_ADD_SUB),
    .MULTADDALU18X18_MODE(MULTADDALU18X18_MODE),
    .MULT_RESET_MODE(MULT_RESET_MODE),
    .OUT_REG(OUT_REG),
    .PIPE0_REG(PIPE0_REG),
    .PIPE1_REG(PIPE1_REG),
    .SOA_REG(SOA_REG)
) multaddalu18x18_inst (
    .A0(A0),
    .A1(A1),
    .ACCLOAD(ACCLOAD),
    .ASEL(ASEL),
    .ASIGN(ASIGN),
    .B0(B0),
    .B1(B1),
    .BSEL(BSEL),
    .BSIGN(BSIGN),
    .C(C),
    .CASI(CASI),
    .CASO(CASO),
    .CE(CE),
    .CLK(CLK),
    .DOUT(DOUT),
    .RESET(RESET),
    .SIA(SIA),
    .SIB(SIB),
    .SOA(SOA),
    .SOB(SOB)
);
```

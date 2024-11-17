# ALU

## Ports

| Port | Size | Direction |
|------|------|-----------|
| CIN | 1 | input |
| COUT | 1 | output |
| I0 | 1 | input |
| I1 | 1 | input |
| I3 | 1 | input |
| SUM | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| ALU\_MODE | 0 (0b00000000000000000000000000000000) |


## Verilog Instantiation
```verilog
ALU #(
    .ALU_MODE(ALU_MODE)
) alu_inst (
    .CIN(CIN),
    .COUT(COUT),
    .I0(I0),
    .I1(I1),
    .I3(I3),
    .SUM(SUM)
);
```

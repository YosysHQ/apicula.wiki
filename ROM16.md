# ROM16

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

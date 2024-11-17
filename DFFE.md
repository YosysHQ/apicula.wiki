The DFFE (D Flip-Flop with clock enable) primitive is a pos-edge triggered device that accepts data input "D" and enables its clocking based on signal "CE". The output "Q" provides the last valid value of "D" when "CE" is asserted. It has an initial value of 0, as specified by the parameter "INIT".


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
| CLK | 1 | input |
| D | 1 | input |
| Q | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b0) |


## Verilog Instantiation
```verilog
DFFE #(
    .INIT(INIT)
) dffe_inst (
    .CE(CE),
    .CLK(CLK),
    .D(D),
    .Q(Q)
);
```

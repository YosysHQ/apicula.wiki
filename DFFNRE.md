The DFFNRE (D Flip-Flop with clock enable and synchronous reset) primitive is a neg-edge triggered flip-flop, meaning that it captures the input data (D) on the falling edge of the clock signal. The "N" in its name indicates this characteristic. It has four ports: D for data input, CLK for clock input, RESET for synchronous reset (active-high), and CE for clock enable. When enabled by CE, the flip-flop can be clocked to update its output Q with the current value of D on each falling edge of CLK. If RESET is asserted high, it will immediately set Q to its initial value, which is 0 by default.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
| CLK | 1 | input |
| D | 1 | input |
| Q | 1 | output |
| RESET | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b0) |


## Verilog Instantiation
```verilog
DFFNRE #(
    .INIT(INIT)
) dffnre_inst (
    .CE(CE),
    .CLK(CLK),
    .D(D),
    .Q(Q),
    .RESET(RESET)
);
```

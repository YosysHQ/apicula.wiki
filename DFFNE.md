The Gowin DFFNE (D Flip-Flop with clock enable) primitive is a neg-edge triggered flip-flop. It has four ports: D (input), Q (output), CLK (clock input), and CE (clock enable input). The CE port is not mentioned in the summary, but according to the provided text, the functionality of this primitive includes a "CE" (clock enable) port.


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
DFFNE #(
    .INIT(INIT)
) dffne_inst (
    .CE(CE),
    .CLK(CLK),
    .D(D),
    .Q(Q)
);
```

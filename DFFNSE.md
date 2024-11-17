The DFFNSE primitive is a neg-edge triggered D Flip-Flop with clock enable and synchronous set. It has four ports: Q (output), D (input), CLK (clock input), SET (set input), and CE (clock enable input). The functionality of this primitive can be summarized as follows: the data from the D port is loaded into the flip-flop on the neg-edge of the clock signal when the clock enable input CE is high, and the set input SET can also load a new value into the flip-flop synchronously.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
| CLK | 1 | input |
| D | 1 | input |
| Q | 1 | output |
| SET | 1 | input |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 1 (0b1) |


## Verilog Instantiation
```verilog
DFFNSE #(
    .INIT(INIT)
) dffnse_inst (
    .CE(CE),
    .CLK(CLK),
    .D(D),
    .Q(Q),
    .SET(SET)
);
```

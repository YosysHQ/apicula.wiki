The Gowin DFFCE primitive is a D flip-flop with clock enable and asynchronous clear. It is triggered by the rising edge, meaning it captures data on the rising edge of the clock input signal. The primitive has four inputs: D (data), CLK (clock), CLEAR (asynchronous clear), and CE (clock enable). When the CLEAR input is high, the output QDFFCE is asynchronously cleared to a logic 0. The primitive also has an optional parameter INIT that specifies the initial value of the flip-flop when powered on, which can be set to either '0' or '1'.


This device is supported in Apicula.
## Ports

| Port | Size | Direction |
|------|------|-----------|
| CE | 1 | input |
| CLEAR | 1 | input |
| CLK | 1 | input |
| D | 1 | input |
| Q | 1 | output |


## Parameters

| Parameter | Default Value |
|-----------|---------------|
| INIT | 0 (0b0) |


## Verilog Instantiation
```verilog
DFFCE #(
    .INIT(INIT)
) dffce_inst (
    .CE(CE),
    .CLEAR(CLEAR),
    .CLK(CLK),
    .D(D),
    .Q(Q)
);
```

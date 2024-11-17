The Gowin ELVDS\_IOBUF\_R primitive is an emulated LVDS bidirectional buffer with dynamic ODT, which means it provides a bidirectional buffer that can drive or receive LVDS signals with dynamic on-the-fly switching of its output driver (ODT). This allows the primitive to adaptively switch between transmitting and receiving modes based on user-specified control inputs.


This device is not yet supported in Apicula
## Ports

| Port | Size | Direction |
|------|------|-----------|
| I | 1 | input |
| IO | 1 | inout |
| IOB | 1 | inout |
| O | 1 | output |
| OEN | 1 | input |
| RTEN | 1 | input |


## Verilog Instantiation
```verilog
ELVDS_IOBUF_R elvds_iobuf_r_inst (
    .I(I),
    .IO(IO),
    .IOB(IOB),
    .O(O),
    .OEN(OEN),
    .RTEN(RTEN)
);
```

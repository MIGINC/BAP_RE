# LSG 0x2F MDI, DF 3.0

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 768 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | fixedByteSequence | 8 | 0 |
| 0x04 | HeartBeat | Property | uint8 | 1 | 0 |
| 0x0E | FSG-Setup | Property | uint8 | 1 | 0 |
| 0x0F | FSG-OperationState | Property | uint8 | 1 | 0 |
| 0x10 | MDserviceSupport | Property | fixedByteSequence | 8 | 0 |
| 0x11 | MDactive | Property | byteSequence | 32 var | 0 |
| 0x12 | MDlist | Array | byteSequence | 333 var | 5 |
| 0x13 | MDactivate | Method | uint8 | 1 | 1 |
| 0x14 | PlayStatus | Property | uint8 | 1 | 1 |
| 0x15 | PlayMode | Property | uint8 | 1 | 1 |
| 0x16 | MediaEvent | Property | uint8 | 1 | 0 |
| 0x17 | TimePosition | Property | fixedByteSequence | 4 | 4 |
| 0x18 | TrackPosition | Property | fixedByteSequence | 4 | 4 |
| 0x19 | SkipForward | Method | uint8 | 1 | 2 |
| 0x1A | SkipBackward | Method | uint8 | 1 | 2 |
| 0x1B | Random | Property | uint8 | 1 | 1 |
| 0x1C | Scan | Property | uint8 | 1 | 1 |
| 0x1D | Repeat | Property | uint8 | 1 | 1 |
| 0x1E | CurrentFileName | Property | byteSequence | 151 var | 0 |
| 0x1F | CurrentFileInfo | Property | byteSequence | 273 var | 0 |
| 0x20 | Fct_20 | Property | uint8 | 1 | 1 |
| 0x21 | FClist | Array | byteSequence | 929 var | 5 |
| 0x22 | FCpath | Property | byteSequence | 258 var | 0 |
| 0x23 | FCcontrol | Method | uint8 | 1 | 3 |
| 0x25 | AuxInOnOff | Property | uint8 | 1 | 1 |
| 0x26 | AuxInOffset | Property | uint8 | 1 | 1 |

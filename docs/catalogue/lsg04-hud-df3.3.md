# LSG 0x04 HUD, DF 3.3

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 41 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | HUDSetFactoryDefault_HUDSystemOnOff | Property | int8 | 1 | 1 |
| 0x0E | FSG-Setup | Property | fixedByteSequence | 2 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | HUDBrightness | Property | fixedByteSequence | 2 | 2 |
| 0x11 | HUDContent | Property | fixedByteSequence | 3 | 3 |
| 0x12 | HUDHeightAdjustment | Property | fixedByteSequence | 2 | 2 |
| 0x13 | HUDInfo | Property | int8 | 1 | 0 |
| 0x14 | HUDRotationAdjustment | Property | fixedByteSequence | 2 | 2 |
| 0x15 | COLOURDESIGN/COLOUR | Property | fixedByteSequence | 6 | 0 |
| 0x16 | HUDColour | Property | fixedByteSequence | 2 | 2 |
| 0x17 | HUDLicense | Property | fixedByteSequence | 2 | 2 |

# LSG 0x21 VZA, DF 4.6

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 251 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | TsdSetFactoryDefault | Property | int8 | 1 | 1 |
| 0x0E | FSG-Setup | Property | fixedByteSequence | 3 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | RoadSign | Property | byteSequence | 126 var | 0 |
| 0x11 | RoadSignFilter | Property | fixedByteSequence | 2 | 2 |
| 0x12 | Trailermode | Property | int8 | 1 | 0 |
| 0x13 | SystemMessages | Property | fixedByteSequence | 3 | 0 |
| 0x14 | SpeedWarningThreshold | Property | fixedByteSequence | 4 | 4 |
| 0x15 | TrailerSpeedLimit | Property | fixedByteSequence | 3 | 3 |
| 0x16 | TSDSpeedWarningAcoustics | Property | fixedByteSequence | 2 | 2 |
| 0x17 | RoadSign2 | Property | byteSequence | 84 var | 0 |

# LSG 0x1B AWV, DF 4.3

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 29 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0C | AWVViewOptions | Property | int8 | 1 | 0 |
| 0x0D | FSG_Control | Property | int8 | 1 | 1 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | AWVGong | Property | int8 | 1 | 1 |
| 0x11 | AWVGongVolume | Property | int8 | 1 | 1 |
| 0x12 | AWVWarning | Property | fixedByteSequence | 2 | 2 |
| 0x13 | AWVBrakeJerk | Property | int8 | 1 | 1 |
| 0x14 | AWVEmergencyBrake | Property | int8 | 1 | 1 |
| 0x15 | AWVDistanceWarning | Property | int8 | 1 | 1 |
| 0x16 | AWVWarningTimegap | Property | fixedByteSequence | 2 | 2 |

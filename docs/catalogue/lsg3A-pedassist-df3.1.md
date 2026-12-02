# LSG 0x3A PedAssist, DF 3.1

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 26 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0C | Fct_0C | Property | fixedByteSequence | 3 | 0 |
| 0x0D | PASetFactoryDefault_PASystemOnOff | Property | int8 | 1 | 1 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | PAConfigInformation_PAConfigWarning | Property | fixedByteSequence | 2 | 2 |
| 0x11 | PAWarningTimegap | Property | fixedByteSequence | 2 | 2 |

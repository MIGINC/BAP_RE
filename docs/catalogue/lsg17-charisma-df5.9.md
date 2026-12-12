# LSG 0x17 Charisma, DF 5.9

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 74 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | FSG_Control | Property | int8 | 1 | 1 |
| 0x0E | FSG-Setup | Property | fixedByteSequence | 6 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | ProfileConfiguration | Array | byteSequence | 95 var | 94 |
| 0x11 | ActiveProfile | Property | int8 | 1 | 1 |
| 0x12 | DP_Presentation | Property | fixedByteSequence | 2 | 2 |
| 0x13 | Trailer | Property | fixedByteSequence | 3 | 3 |
| 0x14 | ProfilesModification | Property | byteSequence | 11 var | 0 |
| 0x15 | ProgrammableButtonControl | Property | int8 | 1 | 1 |
| 0x16 | SetupOperationMode | Property | int8 | 1 | 1 |
| 0x17 | OperationModeModification | Property | byteSequence | 10 var | 0 |
| 0x18 | ProfilesModification2 | Property | byteSequence | 8 var | 0 |
| 0x19 | ProfileConfiguration_Extended | Array | byteSequence | 185 var | 184 |
| 0x1A | CharismaSound | Property | fixedByteSequence | 2 | 2 |
| 0x1B | CharismaHybridSport | Property | fixedByteSequence | 3 | 3 |
| 0x1C | CharismaOperationModePreselection | Property | int8 | 1 | 1 |

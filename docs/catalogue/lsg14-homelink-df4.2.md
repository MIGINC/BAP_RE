# LSG 0x14 Homelink, DF 4.2

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 33 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | UGDOSetFactoryDefault | Property | int8 | 1 | 1 |
| 0x0E | FSG-Setup | Property | fixedByteSequence | 3 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | UGDOButtonListTotalNumberOfElements | Array | byteSequence | 134 var | 47 |
| 0x11 | abortUGDOLearning_UGDOLearning | Method | fixedByteSequence | 2 | 2 |
| 0x12 | UGDOSynchronisation | Property | fixedByteSequence | 2 | 2 |
| 0x13 | UGDODestinationReached | Property | fixedByteSequence | 1 | 1 |
| 0x14 | Fct_14 | Property | int16 | 2 | 2 |
| 0x15 | deleteUGDOButton | Method | int8 | 1 | 2 |
| 0x16 | UGDOVersionData | Property | fixedByteSequence | 3 | 0 |
| 0x17 | UGDOContent | Property | fixedByteSequence | 2 | 2 |
| 0x18 | UGDOButtonState | Property | fixedByteSequence | 1 | 1 |

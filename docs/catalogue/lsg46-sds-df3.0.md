# LSG 0x46 SDS, DF 3.0

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 136 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0E | FSG-Setup | Property | fixedByteSequence | 6 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | ASG_Capabilities | Property | fixedByteSequence | 6 | 6 |
| 0x11 | SDS_ContextState | Property | byteSequence | 98 var | 0 |
| 0x12 | CommandList | Array | byteSequence | 269 var | 4 |
| 0x13 | ResultList | Array | byteSequence | 180 var | 4 |
| 0x14 | InfoStates | Property | fixedByteSequence | 6 | 0 |

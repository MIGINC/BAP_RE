# LSG 0x22 MKE, DF 3.1

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 29 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | MKESystemOnOff | Property | int8 | 1 | 1 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | MKEMessage | Property | int8 | 1 | 0 |
| 0x11 | MKERestAreaRecommendation | Property | fixedByteSequence | 5 | 5 |
| 0x12 | MKEDrivingTime | Property | fixedByteSequence | 4 | 0 |

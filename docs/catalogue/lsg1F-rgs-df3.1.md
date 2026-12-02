# LSG 0x1F RGS, DF 3.1

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 51 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | RgsSetFactoryDefault | Property | int8 | 1 | 1 |
| 0x0E | FSG-Setup | Property | int8 | 1 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | RGSBeltPretensionerDataFront | Property | fixedByteSequence | 2 | 2 |
| 0x11 | RGSBeltPretensionerDataRear | Property | fixedByteSequence | 2 | 2 |
| 0x12 | RGSPreCrashSystem | Property | fixedByteSequence | 2 | 2 |
| 0x13 | RGSPreSenseSystem | Property | fixedByteSequence | 2 | 2 |
| 0x14 | RGSPreSenseWarning | Property | fixedByteSequence | 2 | 2 |
| 0x15 | RGSLocalHazardDetection | Property | byteSequence | 13 var | 13 |
| 0x16 | RGSLocalHazardInformation | Property | fixedByteSequence | 6 | 6 |

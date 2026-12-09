# LSG 0x29 Telefon2, DF 4.1

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 156 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0E | FSG-Setup | Property | fixedByteSequence | 6 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | MobileServiceSupport | Property | byteSequence | 8 var | 0 |
| 0x11 | RegisterState2 | Property | fixedByteSequence | 3 | 0 |
| 0x12 | LockState2 | Property | int8 | 1 | 0 |
| 0x13 | NetworkProvider2 | Property | byteSequence | 82 var | 0 |
| 0x14 | SignalQuality2 | Property | int8 | 1 | 0 |
| 0x15 | DataConnectionIndication2 | Property | byteSequence | 9 var | 0 |
| 0x16 | EmailState | Property | fixedByteSequence | 3 | 0 |
| 0x17 | PhoneModuleState | Property | fixedByteSequence | 5 | 0 |
| 0x18 | ConnectionState | Property | fixedByteSequence | 6 | 0 |
| 0x19 | AutomaticCallForwarding | Property | int16 | 2 | 0 |
| 0x1A | PhonebookDownloadProgress | Property | fixedByteSequence | 6 | 0 |

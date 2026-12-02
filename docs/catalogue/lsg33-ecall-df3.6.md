# LSG 0x33 eCall, DF 3.6

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 146 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | FSG_Control | Property | int8 | 1 | 1 |
| 0x0E | FSG-Setup | Property | fixedByteSequence | 3 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | AudioState | Property | fixedByteSequence | 2 | 2 |
| 0x11 | CallState | Property | byteSequence | 8 var | 8 |
| 0x12 | HangupCall | Method | int8 | 1 | 1 |
| 0x13 | AcceptCall | Method | int8 | 1 | 0 |
| 0x14 | DisconnectReason | Property | int8 | 1 | 0 |
| 0x15 | RegisterState | Property | fixedByteSequence | 4 | 0 |
| 0x16 | NetworkProvider | Property | byteSequence | 82 var | 0 |
| 0x17 | SignalQuality | Property | int8 | 1 | 0 |
| 0x18 | ServiceRequest | Property | int32 | 4 | 0 |
| 0x19 | ServiceControl | Method | int8 | 1 | 2 |
| 0x1A | ServiceState | Property | fixedByteSequence | 6 | 0 |
| 0x1B | SupportedServices | Property | fixedByteSequence | 6 | 0 |
| 0x1C | FunctionalRestrictions | Property | fixedByteSequence | 6 | 0 |

# LSG 0x29 Telefon2, DF 3.0

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | fixedByteSequence | 8 | 0 |
| 0x04 | HeartBeat | Property | uint8 | 1 | 0 |
| 0x0E | FSG-Setup | Property | uint8 | 1 | 0 |
| 0x0F | FSG-OperationState | Property | uint8 | 1 | 0 |
| 0x10 | MobileServiceSupport | Property | byteSequence | 8 var | 0 |
| 0x11 | MissedCallIndication | Property | fixedByteSequence | 4 | 4 |
| 0x12 | MissedCalls | Array | byteSequence | 738 var | 5 |
| 0x13 | ReceivedCalls | Array | byteSequence | 738 var | 5 |
| 0x14 | DialedNumbers | Array | byteSequence | 738 var | 5 |
| 0x15 | CallStackDeleteAll | Method | void | 0 | 1 |
| 0x16 | PbState | Property | fixedByteSequence | 3 | 0 |
| 0x17 | Phonebook | Array | byteSequence | 1545 var | 5 |
| 0x18 | PbSpeller | Method | fixedByteSequence | 4 | 51 |
| 0x19 | VoiceMailboxNumber | Property | byteSequence | 40 var | 40 |
| 0x1A | PbStartDownload | Method | void | 0 | 0 |
| 0x1B | SMSState | Property | fixedByteSequence | 4 | 4 |
| 0x1C | SMSFlash | Property | byteSequence | 480 var | 480 |
| 0x1D | SMSReceived | Array | byteSequence | 947 var | 8 |
| 0x1E | SMSTemplate | Array | byteSequence | 535 var | 535 |
| 0x20 | SMSSend | Method | void | 0 | 841 |
| 0x21 | SMSCopyToMobile | Method | void | 0 | 3 |
| 0x22 | SMSDeleteAll | Method | void | 0 | 1 |

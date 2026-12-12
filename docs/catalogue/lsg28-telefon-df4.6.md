# LSG 0x28 Telefon, DF 4.6

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 1407 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0E | FSG-Setup | Property | fixedByteSequence | 2 | 0 |
| 0x0F | FSG-OperationState | Property | fixedByteSequence | 3 | 0 |
| 0x10 | MobileServiceSupport | Property | byteSequence | 8 var | 0 |
| 0x11 | ActiveUser | Property | byteSequence | 50 var | 0 |
| 0x12 | RegisterState | Property | fixedByteSequence | 3 | 0 |
| 0x13 | LockState | Property | int8 | 1 | 0 |
| 0x14 | NetworkProvider | Property | byteSequence | 82 var | 0 |
| 0x15 | SignalQuality | Property | int8 | 1 | 0 |
| 0x16 | CallState | Property | byteSequence | 16 var | 0 |
| 0x17 | CallInfo | Property | byteSequence | 994 var | 0 |
| 0x18 | CallDurationSync | Property | byteSequence | 14 var | 0 |
| 0x19 | DisconnectReason | Property | int8 | 1 | 0 |
| 0x1A | DialNumber | Method | int8 | 1 | 191 |
| 0x1B | DialService | Method | int8 | 1 | 1 |
| 0x1C | ConfirmEmergencyCall | Method | int8 | 1 | 1 |
| 0x1D | HangupCall | Method | int8 | 1 | 1 |
| 0x1E | AcceptCall | Method | int8 | 1 | 0 |
| 0x1F | CallHold | Method | int8 | 1 | 0 |
| 0x20 | ResumeCall | Method | int8 | 1 | 0 |
| 0x21 | HandsFreeOnOff | Property | int8 | 1 | 1 |
| 0x22 | MicroMuteOnOff | Property | int8 | 1 | 1 |
| 0x23 | MPRelActiveCallAcceptWC | Method | int8 | 1 | 0 |
| 0x24 | MPSwap | Method | int8 | 1 | 0 |
| 0x25 | MPCallHoldAcceptWC | Method | int8 | 1 | 0 |
| 0x26 | MPRelAllCallsAcceptWC | Method | int8 | 1 | 0 |
| 0x27 | MPSetWaitingCallOnHold | Method | int8 | 1 | 0 |
| 0x28 | CCJoin | Method | int8 | 1 | 0 |
| 0x29 | CCSplit | Method | int8 | 1 | 1 |
| 0x2A | Keypad | Property | int8 | 1 | 0 |
| 0x2B | MobileBatteryLevel | Property | fixedByteSequence | 5 | 0 |
| 0x2C | DataConnectionIndication | Property | byteSequence | 9 var | 0 |
| 0x2D | MissedCallIndication | Property | fixedByteSequence | 4 | 4 |
| 0x2E | MissedCalls | Array | byteSequence | 607 var | 8 |
| 0x2F | ReceivedCalls | Array | byteSequence | 607 var | 8 |
| 0x30 | DialedNumbers | Array | byteSequence | 607 var | 8 |
| 0x31 | CombinedNumbers | Array | byteSequence | 607 var | 8 |
| 0x32 | CallStackDeleteAll | Method | int8 | 1 | 1 |
| 0x33 | PbState | Property | fixedByteSequence | 3 | 0 |
| 0x34 | Phonebook | Array | byteSequence | 525 var | 6 |
| 0x35 | PbSpeller | Method | fixedByteSequence | 5 | 51 |
| 0x36 | GetNextListPos | Method | byteSequence | 7 var | 5 |
| 0x37 | SMSState | Property | fixedByteSequence | 4 | 4 |
| 0x38 | RingToneMuteOnOff | Property | int8 | 1 | 1 |
| 0x39 | AutomaticRedial | Property | int8 | 1 | 1 |
| 0x3A | AutomaticRedialExtendedInfo | Property | byteSequence | 144 var | 0 |
| 0x3B | SupportedServiceNumbers | Property | fixedByteSequence | 3 | 0 |
| 0x3C | FavoriteList | Array | byteSequence | 583 var | 150 |
| 0x3D | Fct_3D | Property | byteSequence | 10 var | 0 |
| 0x3E | Fct_3E | Property | byteSequence | 8 var | 0 |
| 0x3F | Fct_3F | Method | fixedByteSequence | 2 | 195 |

# LSG 0x28 Telefon, DF 3.0

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 224 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | uint8 | 1 | 0 |
| 0x0E | FSG-Setup | Property | fixedByteSequence | 4 | 0 |
| 0x0F | FSG-OperationState | Property | uint8 | 1 | 0 |
| 0x10 | MobileServiceSupport | Property | byteSequence | 8 var | 0 |
| 0x11 | UserList | Array | byteSequence | 525 var | 5 |
| 0x12 | ActiveUser | Property | byteSequence | 130 var | 0 |
| 0x13 | RegisterState | Property | uint8 | 1 | 0 |
| 0x14 | LockState | Property | uint8 | 1 | 0 |
| 0x15 | PhoneEnable | Method | void | 0 | 21 |
| 0x16 | NetworkProvider | Property | byteSequence | 40 var | 0 |
| 0x17 | SignalQuality | Property | uint8 | 1 | 0 |
| 0x18 | NetInfo | Property | uint8 | 1 | 0 |
| 0x19 | LineState | Property | uint8 | 1 | 0 |
| 0x1A | CallState | Property | byteSequence | 8 var | 0 |
| 0x1B | CallInfo | Array | byteSequence | 985 var | 5 |
| 0x1C | DialNumber | Method | void | 0 | 190 |
| 0x1D | HangupCall | Method | void | 0 | 1 |
| 0x1E | AcceptCall | Method | void | 0 | 0 |
| 0x1F | CallHold | Method | void | 0 | 0 |
| 0x20 | ResumeCall | Method | void | 0 | 0 |
| 0x21 | HandsFreeOnOff | Property | uint8 | 1 | 1 |
| 0x22 | MicroMuteOnOff | Property | uint8 | 1 | 1 |
| 0x24 | SendDTMF | Method | void | 0 | 40 |
| 0x26 | MPReleaseActiveCallAcceptWaitingCall | Method | void | 0 | 0 |
| 0x27 | MPSwap | Method | void | 0 | 0 |
| 0x28 | MPCallHoldAcceptWaitingCall | Method | void | 0 | 0 |
| 0x2B | CCJoin | Method | void | 0 | 0 |
| 0x2C | CCSplit | Method | void | 0 | 1 |
| 0x2D | Keypad | Property | uint8 | 1 | 0 |
| 0x30 | RestoreFactorySettings | Method | void | 0 | 1 |

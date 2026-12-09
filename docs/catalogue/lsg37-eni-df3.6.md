# LSG 0x37 ENI, DF 3.6

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 3972 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | FSG_Control | Property | int8 | 1 | 1 |
| 0x0E | FSG-Setup | Property | int8 | 1 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | DestinationsList | Array | byteSequence | 589 var | 587 |
| 0x11 | DestinationListASGCapacity | Property | int16 | 2 | 2 |
| 0x12 | TriggerRemoteProcess | Method | int8 | 1 | 347 |
| 0x13 | RemoteProcessCommands | Property | fixedByteSequence | 6 | 0 |
| 0x14 | RemoteProcessState | Property | fixedByteSequence | 4 | 0 |
| 0x15 | UserList | Array | byteSequence | 740 var | 4 |
| 0x16 | ServiceList | Array | byteSequence | 173 var | 172 |
| 0x17 | ActiveMonitorings | Property | fixedByteSequence | 4 | 0 |
| 0x18 | PrivacySetup | Property | fixedByteSequence | 2 | 2 |
| 0x19 | AlertList | Array | byteSequence | 416 var | 4 |
| 0x1A | MobileDeviceKeyCount | Property | fixedByteSequence | 6 | 0 |
| 0x1B | VTANDataEncrypted | Property | byteSequence | 700 var | 0 |
| 0x1C | OnlineUpdateState_Deprecated | Property | byteSequence | 3128 var | 0 |
| 0x1D | ConnectionState | Property | fixedByteSequence | 6 | 0 |
| 0x1E | ChallengeData | Array | byteSequence | 662 var | 5 |
| 0x1F | FoDList | Array | byteSequence | 325 var | 4 |
| 0x20 | FoDState | Property | fixedByteSequence | 4 | 0 |
| 0x21 | ActiveTrip | Property | byteSequence | 31 var | 31 |
| 0x22 | OLBSettings | Property | fixedByteSequence | 6 | 6 |
| 0x23 | OLBTripList | Array | byteSequence | 3029 var | 3028 |
| 0x24 | CurrentOnlineUpdateState | Property | byteSequence | 45 var | 0 |
| 0x25 | OnlineUpdateList | Array | byteSequence | 3108 var | 3107 |

# LSG 0x32 Navigation, DF 4.4

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 1055 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | CompassInfo | Property | fixedByteSequence | 3 | 0 |
| 0x11 | RG_Status | Property | int8 | 1 | 0 |
| 0x12 | DistanceToNextManeuver | Property | byteSequence | 8 var | 0 |
| 0x13 | CurrentPositionInfo | Property | byteSequence | 97 var | 0 |
| 0x14 | TurnToInfo | Property | byteSequence | 107 var | 0 |
| 0x15 | DistanceToDestination | Property | fixedByteSequence | 6 | 0 |
| 0x16 | TimeToDestination | Property | byteSequence | 7 var | 0 |
| 0x17 | ManeuverDescriptor | Property | byteSequence | 60 var | 0 |
| 0x18 | LaneGuidance | Array | byteSequence | 181 var | 4 |
| 0x19 | TMCinfo | Property | byteSequence | 252 var | 252 |
| 0x1A | MagnetFieldZone | Property | int8 | 1 | 1 |
| 0x1B | Calibration | Property | int8 | 1 | 1 |
| 0x1C | ASG_Capabilities | Property | fixedByteSequence | 1 | 1 |
| 0x1D | LastDest_List | Array | byteSequence | 401 var | 4 |
| 0x1E | FavoriteDest_List | Array | byteSequence | 401 var | 4 |
| 0x1F | PreferredDest_List | Property | int8 | 1 | 0 |
| 0x20 | NavBook | Array | byteSequence | 504 var | 6 |
| 0x21 | Address_List | Array | byteSequence | 1039 var | 9 |
| 0x22 | RG_ActDeact | Method | int8 | 1 | 3 |
| 0x23 | RepeatLastNavAnnouncement | Method | int8 | 1 | 0 |
| 0x24 | VoiceGuidance | Property | int8 | 1 | 1 |
| 0x25 | FunctionSynchronisation | Property | byteSequence | 8 var | 0 |
| 0x26 | InfoStates | Property | int8 | 1 | 0 |
| 0x27 | ActiveRgType | Property | int8 | 1 | 1 |
| 0x28 | TrafficBlock_Indication | Property | int8 | 1 | 0 |
| 0x29 | GetNextListPos | Method | byteSequence | 7 var | 5 |
| 0x2A | NbSpeller | Method | fixedByteSequence | 5 | 52 |
| 0x2B | MapColorAndType | Property | fixedByteSequence | 4 | 4 |
| 0x2C | MapViewAndOrientation | Property | byteSequence | 7 var | 7 |
| 0x2D | MapScale | Property | fixedByteSequence | 6 | 6 |
| 0x2E | DestinationInfo | Property | byteSequence | 405 var | 0 |
| 0x2F | Altitude | Property | fixedByteSequence | 3 | 0 |
| 0x30 | OnlineNavigationState | Property | fixedByteSequence | 3 | 0 |
| 0x31 | Exitview | Property | fixedByteSequence | 3 | 0 |
| 0x32 | SemidynamicRouteGuidance | Property | byteSequence | 16 var | 0 |
| 0x33 | POI_Search | Method | fixedByteSequence | 2 | 2 |
| 0x34 | POI_List | Array | byteSequence | 1829 var | 4 |
| 0x35 | FSG_Setup | Property | fixedByteSequence | 6 | 0 |
| 0x36 | Map_Presentation | Property | int8 | 1 | 1 |
| 0x37 | ManeuverState | Property | fixedByteSequence | 4 | 0 |
| 0x38 | ETC_Status | Property | fixedByteSequence | 2 | 0 |

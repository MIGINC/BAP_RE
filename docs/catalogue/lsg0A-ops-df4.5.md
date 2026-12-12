# LSG 0x0A OPS, DF 4.5

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 142 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | PDCSystemOnOff | Property | int8 | 1 | 1 |
| 0x0E | FSG-Setup | Property | fixedByteSequence | 6 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | PDCSoundFront | Property | fixedByteSequence | 2 | 2 |
| 0x11 | PDCSoundRear | Property | fixedByteSequence | 2 | 2 |
| 0x12 | PDCDistanceFront | Property | fixedByteSequence | 6 | 0 |
| 0x13 | PDCDistanceRear | Property | fixedByteSequence | 6 | 0 |
| 0x14 | PDCMute | Property | fixedByteSequence | 2 | 2 |
| 0x15 | OPS_Control | Property | fixedByteSequence | 2 | 2 |
| 0x16 | PDCDefaultParkingMode | Property | int8 | 1 | 1 |
| 0x17 | PDCTrailerHitched | Property | int8 | 1 | 0 |
| 0x18 | PDCAutoActivation | Property | fixedByteSequence | 2 | 2 |
| 0x19 | PDCDistanceRight | Property | fixedByteSequence | 6 | 0 |
| 0x1A | PDCDistanceLeft | Property | fixedByteSequence | 6 | 0 |
| 0x1B | PDCSoundRight | Property | fixedByteSequence | 2 | 2 |
| 0x1C | PDCSoundLeft | Property | fixedByteSequence | 2 | 2 |
| 0x1D | PDCFlankGuard | Property | fixedByteSequence | 2 | 2 |
| 0x1E | PDCCrashWarning | Property | fixedByteSequence | 2 | 0 |
| 0x1F | PDCSteeringInformation | Property | fixedByteSequence | 6 | 0 |
| 0x20 | PDCSoundReproduction | Property | fixedByteSequence | 2 | 2 |
| 0x21 | PDCInfo | Property | int16 | 2 | 0 |
| 0x22 | PDCDistanceFrontExt | Property | fixedByteSequence | 6 | 0 |
| 0x23 | PDCDistanceRearExt | Property | fixedByteSequence | 6 | 0 |
| 0x24 | PDCWallDetection | Property | fixedByteSequence | 4 | 0 |
| 0x25 | PDCPLAStatus | Property | fixedByteSequence | 5 | 5 |
| 0x26 | PDCPLABargraph | Property | fixedByteSequence | 1 | 0 |
| 0x27 | PDCPLAMessage | Property | int8 | 1 | 0 |
| 0x28 | PDCPLAParkMode | Property | fixedByteSequence | 2 | 2 |
| 0x29 | PDCPLASystemState | Property | fixedByteSequence | 2 | 2 |
| 0x2A | PDCOffroadMode | Property | fixedByteSequence | 2 | 2 |
| 0x2B | PDCParkboxVisualisation | Property | fixedByteSequence | 3 | 3 |
| 0x2C | PDCOPSVisualisationPosition | Property | fixedByteSequence | 2 | 2 |
| 0x2D | PDCManeuverAssistConfig | Property | fixedByteSequence | 2 | 2 |
| 0x2E | PDCManeuverAssist | Property | fixedByteSequence | 2 | 2 |
| 0x2F | PDCManeuverAssistState | Property | fixedByteSequence | 4 | 0 |
| 0x30 | PDCIpaConfig | Property | fixedByteSequence | 2 | 2 |
| 0x31 | PDCPiloPaSystemState | Property | fixedByteSequence | 5 | 5 |
| 0x32 | PDCIPAMessage | Property | fixedByteSequence | 2 | 0 |
| 0x33 | PDCContinueDrivingAssist | Property | fixedByteSequence | 2 | 2 |
| 0x34 | Fct_34 | Property | fixedByteSequence | 6 | 0 |
| 0x35 | PDCPLAParksideSelection | Property | fixedByteSequence | 4 | 4 |

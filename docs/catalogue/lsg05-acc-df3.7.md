# LSG 0x05 ACC, DF 3.7

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 68 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | GongState | Property | int8 | 1 | 1 |
| 0x11 | GongVolume | Property | int8 | 1 | 1 |
| 0x12 | DefaultMode | Property | int8 | 1 | 1 |
| 0x13 | TimeGap | Property | fixedByteSequence | 2 | 2 |
| 0x14 | DrivingProgram | Property | fixedByteSequence | 2 | 2 |
| 0x15 | CurveAssist | Property | fixedByteSequence | 2 | 2 |
| 0x16 | SpeedLimitAdoption | Property | fixedByteSequence | 2 | 2 |
| 0x17 | SpeedLimitOffset | Property | fixedByteSequence | 3 | 3 |
| 0x18 | TrafficJamAssist | Property | fixedByteSequence | 2 | 2 |
| 0x19 | DistanceWarning | Property | fixedByteSequence | 3 | 3 |
| 0x1A | FSG_Setup | Property | fixedByteSequence | 3 | 0 |
| 0x1B | FSG_Control | Property | int8 | 1 | 1 |
| 0x1C | PACCSensibility | Property | int8 | 1 | 1 |
| 0x1D | PACCMaxSpeed | Property | fixedByteSequence | 4 | 4 |
| 0x1E | PACCMeanVelocity | Property | fixedByteSequence | 3 | 0 |
| 0x1F | Fct_1F | Property | fixedByteSequence | 3 | 0 |
| 0x20 | PACCCoastingPercentage | Property | int8 | 1 | 0 |
| 0x21 | PACCDrivingProgram | Property | fixedByteSequence | 2 | 2 |
| 0x22 | PACCSystemState | Property | int8 | 1 | 0 |
| 0x23 | ACCCrossRail | Property | fixedByteSequence | 2 | 2 |
| 0x24 | ACCTurnAssist | Property | fixedByteSequence | 4 | 4 |
| 0x25 | ACCEvasiveSteeringSupport | Property | fixedByteSequence | 4 | 4 |
| 0x26 | ACCDistanceWarningTimeGap | Property | fixedByteSequence | 2 | 2 |

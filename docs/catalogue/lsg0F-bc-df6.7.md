# LSG 0x0F BC, DF 6.7

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 302 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | BcSetFactoryDefault | Property | int8 | 1 | 1 |
| 0x0E | FSG-Setup | Property | fixedByteSequence | 3 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | MFA_MenueSetup | Property | byteSequence | 7 var | 7 |
| 0x11 | resetBCMenue | Method | int8 | 1 | 1 |
| 0x12 | BCSpeedWarning | Property | fixedByteSequence | 3 | 3 |
| 0x13 | BCGearRecommendation | Property | int8 | 1 | 1 |
| 0x14 | BCRearSeatbeltWarning | Property | int8 | 1 | 1 |
| 0x15 | CurrentConsumption | Property | fixedByteSequence | 6 | 0 |
| 0x16 | BCCurrentRange1_BCCurrentRange2 | Property | fixedByteSequence | 6 | 0 |
| 0x17 | BCTotalDistance | Property | fixedByteSequence | 5 | 0 |
| 0x18 | BCShortTermGeneral | Property | byteSequence | 18 var | 0 |
| 0x19 | BCLongTermGeneral | Property | byteSequence | 18 var | 0 |
| 0x1A | BCCycleGeneral | Property | byteSequence | 18 var | 0 |
| 0x1B | BCConsumerDisplay_BCLifeTipsDisplay_BCVZADisplay | Property | fixedByteSequence | 4 | 4 |
| 0x1C | BCTankLevel1_BCTankLevel2 | Property | fixedByteSequence | 2 | 0 |
| 0x1D | BCRefuelVolume1_BCRefuelVolume2 | Property | fixedByteSequence | 4 | 0 |
| 0x1E | BCIndications | Property | fixedByteSequence | 2 | 0 |
| 0x1F | VehicleStateList | Array | byteSequence | 360 var | 6 |
| 0x20 | BCOutsideTemperature | Property | fixedByteSequence | 4 | 0 |
| 0x21 | BCStatisticsDistanceAC1_BCStatisticsDistanceAC2 | Property | byteSequence | 8 var | 0 |
| 0x22 | BCStatisticsDistanceRE | Property | fixedByteSequence | 3 | 0 |
| 0x23 | BCStatisticsDistanceZE | Property | fixedByteSequence | 5 | 0 |
| 0x24 | BCStatisticsTimeAC1_BCStatisticsTimeAC2 | Property | byteSequence | 8 var | 0 |
| 0x25 | BCStatisticsTimeRE | Property | fixedByteSequence | 3 | 0 |
| 0x26 | BCStatisticsTimeZE | Property | fixedByteSequence | 5 | 0 |
| 0x27 | BCStatisticsDistanceCurrentIntervalAC1_BCStatisticsDistanceCurrentIntervalAC2 | Property | fixedByteSequence | 6 | 0 |
| 0x28 | BCStatisticsDistanceCurrentIntervalRE | Property | int8 | 1 | 0 |
| 0x29 | BCStatisticsDistanceCurrentIntervalZE | Property | fixedByteSequence | 3 | 0 |
| 0x2A | BCStatisticsTimeCurrentPeriodAC1_BCStatisticsTimeCurrentPeriodAC2 | Property | fixedByteSequence | 6 | 0 |
| 0x2B | BCStatisticsTimeCurrentPeriodRE | Property | int8 | 1 | 0 |
| 0x2C | BCStatisticsTimeCurrentPeriodZE | Property | fixedByteSequence | 3 | 0 |
| 0x2D | BCStatisticsConfig | Property | fixedByteSequence | 3 | 3 |
| 0x2E | resetBCStatistics | Method | int8 | 1 | 1 |
| 0x2F | RDMaxRange1_RDMaxRange2 | Property | fixedByteSequence | 5 | 0 |
| 0x30 | RDResidualEnergy1_RDResidualEnergy2 | Property | fixedByteSequence | 6 | 0 |
| 0x31 | RDConsumptionMotorway1_RDConsumptionMotorway2 | Property | fixedByteSequence | 6 | 0 |
| 0x32 | RDConsumptionHighway1_RDConsumptionHighway2 | Property | fixedByteSequence | 6 | 0 |
| 0x33 | RDConsumptionCountryRoad1_RDConsumptionCountryRoad2 | Property | fixedByteSequence | 6 | 0 |
| 0x34 | RDConsumptionDistrictRoad1_RDConsumptionDistrictRoad2 | Property | fixedByteSequence | 6 | 0 |
| 0x35 | RDConsumptionLocalRoad1_RDConsumptionLocalRoad2 | Property | fixedByteSequence | 6 | 0 |
| 0x36 | RDConsumptionRuralRoad1_RDConsumptionRuralRoad2 | Property | fixedByteSequence | 6 | 0 |
| 0x37 | RDConsumptionUnclassifiedRoad1_RDConsumptionUnclassifiedRoad2 | Property | fixedByteSequence | 6 | 0 |
| 0x38 | BCComfortPowerConsumption | Property | byteSequence | 7 var | 0 |
| 0x39 | BCOilTemperatureValue | Property | fixedByteSequence | 4 | 0 |
| 0x3A | BCCoolantTemperature | Property | fixedByteSequence | 4 | 0 |
| 0x3B | BCStatisticDistanceEUkm | Property | byteSequence | 7 var | 0 |
| 0x3C | BCStatisticDistanceEUmls | Property | byteSequence | 7 var | 0 |
| 0x3D | BCLongTermAverageConsumption | Property | byteSequence | 18 var | 0 |
| 0x3E | Fct_3E | Property | fixedByteSequence | 6 | 0 |

# LSG 0x39 RangeData, DF 3.0

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 75 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | RDSetFactoryDefault | Property | int8 | 1 | 1 |
| 0x0E | FSG-Setup | Property | fixedByteSequence | 3 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | RDMaxRange1_RDMaxRange2 | Property | fixedByteSequence | 5 | 0 |
| 0x11 | RDResidualEnergy1_RDResidualEnergy2 | Property | fixedByteSequence | 6 | 0 |
| 0x12 | RDConsumptionMotorway1_RDConsumptionMotorway2 | Property | fixedByteSequence | 6 | 0 |
| 0x13 | RDConsumptionHighway1_RDConsumptionHighway2 | Property | fixedByteSequence | 6 | 0 |
| 0x14 | RDConsumptionCountryRoad1_RDConsumptionCountryRoad2 | Property | fixedByteSequence | 6 | 0 |
| 0x15 | RDConsumptionDistrictRoad1_RDConsumptionDistrictRoad2 | Property | fixedByteSequence | 6 | 0 |
| 0x16 | RDConsumptionLocalRoad1_RDConsumptionLocalRoad2 | Property | fixedByteSequence | 6 | 0 |
| 0x17 | RDConsumptionRuralRoad1_RDConsumptionRuralRoad2 | Property | fixedByteSequence | 6 | 0 |
| 0x18 | RDConsumptionUnclassifiedRoad1_RDConsumptionUnclassifiedRoad2 | Property | fixedByteSequence | 6 | 0 |

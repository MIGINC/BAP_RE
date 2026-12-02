# LSG 0x13 Einheiten, DF 3.7

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 39 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | UmSetFactoryDefault | Property | int8 | 1 | 1 |
| 0x0E | FSG-Setup | Property | int8 | 1 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | MenuLanguage | Property | int8 | 1 | 1 |
| 0x11 | TemperatureUnit | Property | int8 | 1 | 1 |
| 0x12 | DistanceUnit_SpeedUnit | Property | fixedByteSequence | 1 | 1 |
| 0x13 | PressureUnit | Property | int8 | 1 | 1 |
| 0x14 | VolumeUnit | Property | int8 | 1 | 1 |
| 0x15 | ClockFormat_DateFormat | Property | fixedByteSequence | 1 | 1 |
| 0x16 | ConsumptionPetrolUnit | Property | int8 | 1 | 1 |
| 0x17 | ConsumptionGasUnit | Property | int8 | 1 | 1 |
| 0x18 | ConsumptionElectricUnit | Property | int8 | 1 | 1 |
| 0x19 | UnitmasterViewOptions | Property | fixedByteSequence | 6 | 0 |
| 0x1A | Skin | Property | fixedByteSequence | 2 | 2 |
| 0x1B | WeightUnit | Property | fixedByteSequence | 2 | 2 |

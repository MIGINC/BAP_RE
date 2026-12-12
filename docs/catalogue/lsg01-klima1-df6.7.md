# LSG 0x01 Klima1, DF 6.7

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 107 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | AirconSystemOnOffRow1 | Property | int8 | 1 | 1 |
| 0x0E | FSG-Setup | Property | byteSequence | 8 var | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | AirconAirCirculationMan | Property | int8 | 1 | 1 |
| 0x11 | AirconAirCirculationAuto | Property | int8 | 1 | 1 |
| 0x12 | AirconAC_AirconEcoAC_AirconMaxAC | Property | fixedByteSequence | 1 | 1 |
| 0x13 | AirconSolar | Property | int8 | 1 | 1 |
| 0x14 | Fct_14 | Property | int8 | 1 | 1 |
| 0x15 | AirconSynchronisation | Property | fixedByteSequence | 2 | 2 |
| 0x16 | AirconContent | Property | fixedByteSequence | 4 | 4 |
| 0x17 | Fct_17 | Property | fixedByteSequence | 3 | 3 |
| 0x18 | AirconRearWindowHeater | Property | int8 | 1 | 1 |
| 0x19 | AirconIndirectVentilation | Property | int8 | 1 | 1 |
| 0x1A | AirconPopupTime | Property | int8 | 1 | 1 |
| 0x1B | AirconTempZone1 | Property | fixedByteSequence | 2 | 2 |
| 0x1C | AirconAirVolumeZone1 | Property | int8 | 1 | 1 |
| 0x1D | AirconAirVolumeZone1 | Property | int8 | 1 | 1 |
| 0x1E | AirconAirDistributionZone1_AirconAirVolumeZone1 | Property | fixedByteSequence | 5 | 5 |
| 0x1F | AirconSeatHeaterZone1 | Property | int8 | 1 | 1 |
| 0x20 | AirconSeatVentilationZone1 | Property | int8 | 1 | 1 |
| 0x21 | AirconTempZone2 | Property | fixedByteSequence | 2 | 2 |
| 0x22 | AirconAirVolumeZone2 | Property | int8 | 1 | 1 |
| 0x23 | AirconAirVolumeZone2 | Property | int8 | 1 | 1 |
| 0x24 | AirconAirDistributionZone2_AirconAirVolumeZone2 | Property | fixedByteSequence | 5 | 5 |
| 0x25 | AirconSeatHeaterZone2 | Property | int8 | 1 | 1 |
| 0x26 | AirconSeatVentilationZone2 | Property | int8 | 1 | 1 |
| 0x27 | AirconRearControl_AirconRearControlFondPlus | Property | fixedByteSequence | 2 | 2 |
| 0x28 | Fct_28 | Property | int8 | 1 | 1 |
| 0x29 | AirconResidualHeat | Property | int8 | 1 | 1 |
| 0x2A | AirconHeater | Property | fixedByteSequence | 2 | 2 |
| 0x2B | AirconClimateStyleZone1_AirconClimateStyleZone2 | Property | int8 | 1 | 1 |
| 0x2C | AirconRearAuxHeater | Property | int8 | 1 | 1 |
| 0x2D | AirconFrontWindowHeater | Property | fixedByteSequence | 2 | 2 |
| 0x2E | AirconDefrost_AirconMaxDefrost | Property | int8 | 1 | 1 |
| 0x2F | AirconSuppressVisualisation | Property | int8 | 1 | 1 |
| 0x30 | AirconBlowerCompensation | Property | int8 | 1 | 1 |
| 0x31 | AirconFootwellTempZone1 | Property | int8 | 1 | 1 |
| 0x32 | AirconFootwellTempZone2 | Property | int8 | 1 | 1 |
| 0x33 | AirconFrontWindowHeaterAuto | Property | fixedByteSequence | 2 | 2 |
| 0x34 | AirconSteeringWheelHeater | Property | fixedByteSequence | 3 | 3 |
| 0x35 | Fct_35 | Property | fixedByteSequence | 2 | 0 |
| 0x36 | AirconSeatHeaterDistributionZone1 | Property | int8 | 1 | 1 |
| 0x37 | AirconSeatVentilationDistributionZone1 | Property | int8 | 1 | 1 |
| 0x38 | AirconSeatHeaterDistributionZone2 | Property | int8 | 1 | 1 |
| 0x39 | AirconSeatVentilationDistributionZone2 | Property | int8 | 1 | 1 |
| 0x3A | AirconTempStepZone1 | Property | fixedByteSequence | 2 | 2 |
| 0x3B | AirconTempStepZone2 | Property | fixedByteSequence | 2 | 2 |
| 0x3C | AirconClimateStateZone1_AirconClimateStateZone2 | Property | fixedByteSequence | 4 | 4 |
| 0x3D | AirconIonisatorZone1_AirconIonisatorZone2 | Property | fixedByteSequence | 2 | 2 |
| 0x3E | Fct_3E | Array | byteSequence | 138 var | 137 |
| 0x3F | AirconSeatSurfaceHeaterZone1_AirconSeatSurfaceHeaterZone2 | Property | fixedByteSequence | 3 | 3 |

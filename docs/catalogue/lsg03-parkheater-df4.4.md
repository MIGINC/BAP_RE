# LSG 0x03 ParkHeater, DF 4.4

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 74 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | AuxHeaterSetFactoryDefault | Property | int8 | 1 | 1 |
| 0x0E | FSG-Setup | Property | int8 | 1 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | Fct_10 | Property | int8 | 1 | 1 |
| 0x11 | AuxHeaterCoolerRunningTime | Property | fixedByteSequence | 2 | 2 |
| 0x12 | VENTILATION | Property | int8 | 1 | 1 |
| 0x13 | AuxHeaterCoolerEngineHeater | Property | int8 | 1 | 1 |
| 0x14 | AuxHeaterCoolerErrorReason | Property | int8 | 1 | 0 |
| 0x15 | AuxHeaterCoolerActiveTimer | Property | int8 | 1 | 1 |
| 0x16 | DepartureTime1 | Property | fixedByteSequence | 6 | 6 |
| 0x17 | DepartureTime2 | Property | fixedByteSequence | 6 | 6 |
| 0x18 | DepartureTime3 | Property | fixedByteSequence | 6 | 6 |
| 0x19 | WEEKDAY | Property | int8 | 1 | 1 |
| 0x1A | AuxHeaterCoolerDefaultStartMode | Property | int8 | 1 | 1 |
| 0x1B | AuxHeaterCoolerOnOff | Property | int8 | 1 | 1 |
| 0x1C | AuxHeaterCoolerMode | Property | fixedByteSequence | 2 | 2 |
| 0x1D | AuxHeaterCoolerCurrentHeaterState | Property | int8 | 1 | 0 |
| 0x1E | AuxHeaterCoolerPopup | Property | fixedByteSequence | 3 | 3 |
| 0x1F | AuxHeaterCoolerExtendedConditioning | Property | fixedByteSequence | 6 | 6 |
| 0x20 | AuxHeaterCoolerWindowHeating | Property | fixedByteSequence | 3 | 3 |
| 0x21 | AuxHeaterCoolerUnlockClimating | Property | fixedByteSequence | 3 | 3 |
| 0x22 | AuxHeaterCoolerTargetTemperature | Property | fixedByteSequence | 5 | 5 |
| 0x23 | AuxHeaterCoolerAirQuality | Property | fixedByteSequence | 3 | 3 |

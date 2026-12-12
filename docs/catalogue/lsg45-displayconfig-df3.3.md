# LSG 0x45 DisplayConfig, DF 3.3

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 133 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | DCSetFactoryDefault | Property | int8 | 1 | 1 |
| 0x0E | FSG-Setup | Property | fixedByteSequence | 6 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | DCBrightness | Property | fixedByteSequence | 2 | 2 |
| 0x11 | DCVolume | Property | fixedByteSequence | 2 | 2 |
| 0x12 | DCElementContentSelectionList | Array | byteSequence | 65 var | 64 |
| 0x13 | DCDisplay1Setup | Property | byteSequence | 21 var | 0 |
| 0x14 | DCDisplay1MainSelection | Property | fixedByteSequence | 5 | 5 |
| 0x15 | DCDisplay2Setup | Property | byteSequence | 21 var | 0 |
| 0x16 | DCDisplay2MainSelection | Property | fixedByteSequence | 5 | 5 |
| 0x17 | DCDisplay3Setup | Property | byteSequence | 21 var | 0 |
| 0x18 | DCDisplay3MainSelection | Property | fixedByteSequence | 5 | 5 |
| 0x19 | DCAdditionalInstrumentSetup | Property | fixedByteSequence | 3 | 3 |
| 0x1A | DCAdditionalInstrument2Setup | Property | int8 | 1 | 1 |
| 0x1B | DCDisplayPresetsList | Array | byteSequence | 665 var | 664 |
| 0x1C | DCDisplayDependencySetup | Property | fixedByteSequence | 4 | 4 |
| 0x1D | DCActiveDisplayPreset | Property | fixedByteSequence | 2 | 2 |
| 0x1E | DCDisplayViewConfiguration | Property | fixedByteSequence | 4 | 4 |
| 0x1F | DCLEDConfiguration | Property | fixedByteSequence | 6 | 6 |

# LSG 0x23 BCmE, DF 4.6

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 58 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | BcmeSetFactoryDefault | Property | int8 | 1 | 1 |
| 0x0E | FSG-Setup | Property | fixedByteSequence | 1 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | BCmEConsumerList | Array | byteSequence | 24 var | 3 |
| 0x11 | BCmEConsumption | Property | fixedByteSequence | 5 | 0 |
| 0x12 | BCmELiveTip | Property | fixedByteSequence | 2 | 2 |
| 0x13 | BCmEEnergyFlowComfort | Property | int8 | 1 | 0 |
| 0x14 | BCmERangeGainTotal | Property | fixedByteSequence | 3 | 0 |
| 0x15 | BCmEConsumerListConsumption | Array | byteSequence | 35 var | 4 |
| 0x16 | BCmEConsumerListRange | Array | byteSequence | 75 var | 4 |
| 0x17 | BCmECurrentRange | Property | byteSequence | 13 var | 0 |
| 0x18 | BCmECurrentRangeSOC | Property | fixedByteSequence | 6 | 0 |
| 0x19 | BCmECatalogueRange | Property | fixedByteSequence | 6 | 0 |

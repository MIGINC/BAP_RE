# LSG 0x1D LSG_1D, DF 5.4

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 59 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | Fct_0D | Property | int8 | 1 | 0 |
| 0x0E | FSG-Setup | Property | fixedByteSequence | 6 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | HybridEnergyFlowState | Property | fixedByteSequence | 5 | 0 |
| 0x11 | HybridCharge | Property | int8 | 1 | 0 |
| 0x12 | HybridEnergyFlow | Property | int8 | 1 | 0 |
| 0x13 | HybridRecoveredEnergy | Property | int16 | 2 | 0 |
| 0x14 | HybridTargetRange | Property | fixedByteSequence | 3 | 3 |
| 0x15 | HybridEnergyAssistControl | Property | fixedByteSequence | 2 | 2 |
| 0x16 | HybridEnergyAssistState | Property | fixedByteSequence | 6 | 0 |
| 0x17 | HybridInhibitReason | Property | fixedByteSequence | 6 | 0 |
| 0x18 | HybridActivePedal | Property | fixedByteSequence | 2 | 2 |
| 0x19 | HybridChargeTrend | Property | fixedByteSequence | 6 | 6 |

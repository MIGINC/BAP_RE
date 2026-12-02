# LSG 0x1D LSG_1D, DF 3.2

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 24 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | fixedByteSequence | 8 | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | Fct_0D | Property | int8 | 1 | 0 |
| 0x0E | FSG-Setup | Property | int8 | 1 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | HybridEnergyFlowState | Property | int8 | 1 | 0 |
| 0x11 | HybridCharge | Property | int8 | 1 | 0 |
| 0x12 | Fct_12 | Property | int8 | 1 | 0 |
| 0x13 | HybridRecoveredEnergy | Property | int8 | 1 | 0 |
| 0x14 | HybridTargetRange | Property | fixedByteSequence | 2 | 0 |

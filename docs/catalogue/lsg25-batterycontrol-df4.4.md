# LSG 0x25 BatteryControl, DF 4.4

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 122 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0D | BatteryControlSetFactoryDefault | Property | int8 | 1 | 1 |
| 0x0E | FSG-Setup | Property | fixedByteSequence | 6 | 0 |
| 0x0F | FSG-OperationState | Property | int8 | 1 | 0 |
| 0x10 | Fct_10 | Property | fixedByteSequence | 2 | 2 |
| 0x11 | BatteryControlChargeState | Property | byteSequence | 9 var | 0 |
| 0x12 | Fct_12 | Property | byteSequence | 7 var | 0 |
| 0x13 | BatteryControlTimerState | Property | fixedByteSequence | 2 | 2 |
| 0x14 | BatteryControlTimer1 | Property | byteSequence | 8 var | 8 |
| 0x15 | BatteryControlTimer2 | Property | byteSequence | 8 var | 8 |
| 0x16 | BatteryControlTimer3 | Property | byteSequence | 8 var | 8 |
| 0x17 | BatteryControlTimer4 | Property | byteSequence | 8 var | 8 |
| 0x18 | BatteryControlImmediately | Method | int8 | 1 | 2 |
| 0x19 | BatteryControlProfileList | Array | byteSequence | 333 var | 86 |
| 0x1A | BatteryControlPowerProvider | Array | byteSequence | 531 var | 137 |
| 0x1B | BatteryControlPastErrorReason | Property | fixedByteSequence | 2 | 2 |
| 0x1C | BatteryControlPlugDisplayState | Property | fixedByteSequence | 1 | 0 |
| 0x1D | BatteryControlRemainingChargeTime | Property | byteSequence | 7 var | 7 |
| 0x1E | BatteryControlLowestMaxCurrent | Property | int8 | 1 | 0 |
| 0x1F | BatteryControlWCConnectionState | Property | fixedByteSequence | 3 | 0 |
| 0x20 | BatteryControlWCChargeState | Property | fixedByteSequence | 4 | 0 |
| 0x21 | BatteryControlWCDisplayState | Property | fixedByteSequence | 2 | 0 |
| 0x22 | BatteryControlWCSystemState | Property | fixedByteSequence | 2 | 2 |
| 0x23 | BatteryControlWCPastErrorReason | Property | fixedByteSequence | 2 | 2 |
| 0x24 | BatteryControlWCTempDeactivation | Property | fixedByteSequence | 2 | 2 |
| 0x25 | BatteryControlChargingIndication | Property | fixedByteSequence | 3 | 3 |
| 0x26 | BatteryControlChargeModeSelection | Property | fixedByteSequence | 2 | 2 |

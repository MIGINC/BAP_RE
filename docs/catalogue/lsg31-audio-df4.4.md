# LSG 0x31 Audio, DF 4.4

Sizes are bytes; `var` = up to the size.

| FCT | Name | Class | Type | TX | RX |
|---|---|---|---|---|---|
| 0x01 | GetAll | Cache | byteSequence | 727 var | 0 |
| 0x02 | BAP-Config | Property | fixedByteSequence | 6 | 0 |
| 0x03 | FunctionList | Property | byteSequence | 8 var | 0 |
| 0x04 | HeartBeat | Property | int8 | 1 | 0 |
| 0x0E | FSG-Setup | Property | fixedByteSequence | 4 | 0 |
| 0x0F | FSG-OperationState | Property | fixedByteSequence | 2 | 0 |
| 0x10 | ActiveSource | Property | fixedByteSequence | 6 | 0 |
| 0x11 | ActiveSourceName | Property | byteSequence | 61 var | 0 |
| 0x12 | CurrentVolume | Property | fixedByteSequence | 6 | 0 |
| 0x13 | Mute | Property | int8 | 1 | 1 |
| 0x14 | SourceState | Property | fixedByteSequence | 2 | 2 |
| 0x15 | CurrentStationInfo | Property | byteSequence | 302 var | 0 |
| 0x16 | CurrentStation_Handle | Property | byteSequence | 10 var | 0 |
| 0x17 | ReceptionList | Array | byteSequence | 363 var | 9 |
| 0x18 | DedicatedAudioControl | Method | int8 | 1 | 4 |
| 0x19 | GeneralInfoSwitches | Property | fixedByteSequence | 2 | 2 |
| 0x1A | TpMemoInfo | Property | byteSequence | 53 var | 0 |
| 0x1B | TpMemoList | Array | byteSequence | 164 var | 4 |
| 0x1C | AnnouncementInfo | Property | byteSequence | 50 var | 0 |
| 0x1D | AnnouncementEscape | Method | int8 | 1 | 0 |
| 0x1E | InfoStates | Property | int8 | 1 | 0 |
| 0x1F | ReceptionListType | Property | int8 | 1 | 0 |
| 0x20 | SourceList | Array | byteSequence | 276 var | 6 |
| 0x21 | RadioTV_PresetList | Array | byteSequence | 221 var | 4 |
| 0x22 | SwitchSource | Method | int8 | 1 | 2 |
| 0x23 | MediaBrowser_FolderLevel | Property | fixedByteSequence | 5 | 0 |
| 0x24 | MediaBrowser | Array | byteSequence | 418 var | 6 |
| 0x25 | MediaPath | Property | byteSequence | 153 var | 0 |
| 0x26 | MediaBrowserControl | Method | int8 | 1 | 3 |
| 0x27 | MediaFileInfo | Method | byteSequence | 229 var | 2 |
| 0x28 | PreferredList | Property | int8 | 1 | 1 |
| 0x29 | SDS_State | Property | int8 | 1 | 1 |
| 0x2A | FunctionSynchronisation | Property | byteSequence | 8 var | 0 |
| 0x2B | ASG_Capabilities | Property | int8 | 1 | 1 |
| 0x2C | GetNextListPos | Method | byteSequence | 7 var | 5 |
| 0x2D | SwitchRadioMedia | Method | int8 | 1 | 1 |
| 0x2E | MediaImportState | Property | fixedByteSequence | 4 | 0 |
| 0x2F | CurrentVolumeExtended | Property | fixedByteSequence | 4 | 4 |
| 0x30 | CustomerDownloadState | Property | fixedByteSequence | 2 | 0 |
| 0x31 | OnlineMusic_State | Property | fixedByteSequence | 4 | 0 |
| 0x32 | SiriusAlertList | Array | byteSequence | 356 var | 6 |
| 0x33 | CurrentStation_Handle2 | Property | fixedByteSequence | 6 | 0 |
| 0x34 | PlayPosition | Property | fixedByteSequence | 6 | 0 |

## com.apple.AppleSunriseWLAN

> `/System/Library/DriverExtensions/com.apple.AppleSunriseWLAN.dext/com.apple.AppleSunriseWLAN`

```diff

-283.10.0.0.0
-  __TEXT.__text: 0x388258
+290.14.0.0.0
+  __TEXT.__text: 0x3896e8
   __TEXT.__auth_stubs: 0x13e0
-  __TEXT.__cstring: 0xe0af7
-  __TEXT.__const: 0xcef0
-  __TEXT.__unwind_info: 0x4b88
+  __TEXT.__cstring: 0xe11bb
+  __TEXT.__const: 0xc030
+  __TEXT.__unwind_info: 0x4b90
   __TEXT.__oslogstring: 0x18f
   __DATA_CONST.__auth_got: 0x9f0
   __DATA_CONST.__got: 0xf0
-  __DATA_CONST.__const: 0xe190
+  __DATA_CONST.__const: 0xe1f0
   __DATA_CONST.__osclassinfo: 0xd8
-  __DATA.__data: 0xd570
+  __DATA.__data: 0xd588
   __DATA.__common: 0x1f5810
-  __DATA.__bss: 0xe660
+  __DATA.__bss: 0xe7b0
   - /System/DriverKit/System/Library/Frameworks/DriverKit.framework/DriverKit
   - /System/DriverKit/System/Library/Frameworks/NetworkingDriverKit.framework/NetworkingDriverKit
   - /System/DriverKit/System/Library/Frameworks/PCIDriverKit.framework/PCIDriverKit

   - /System/DriverKit/System/Library/PrivateFrameworks/IO80211DriverKit.framework/IO80211DriverKit
   - /System/DriverKit/System/Library/PrivateFrameworks/IOFileValidation.framework/IOFileValidation
   - /System/DriverKit/usr/lib/libc++.dylib
-  UUID: AB44FB0F-FE02-3200-AB7B-1D42D8FE1349
-  Functions: 7884
-  Symbols:   10312
+  UUID: 00C97251-8D2A-392D-A659-27AC01894B32
+  Functions: 7883
+  Symbols:   10314
   CStrings:  0
 
Symbols:
+ __Z26wlanWfTrxInfoBackupRestoreP31PARAM_CUSTOM_WF_TRX_INFO_STRUCTS0_h
+ __ZN17IOUserNetworkWLAN21restoreMulticastStateEv
+ __ZThn64_N17IOUserNetworkWLAN21restoreMulticastStateEv
+ __ZZ21kalArpFrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3531
+ __ZZ21kalArpFrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3531
+ __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3372
+ __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3400
+ __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3372
+ __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3400
+ __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3467
+ __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3495
+ __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3467
+ __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3495
+ __ZZ26gl_io80211_get_wf_trx_infoE11arWfTrxInfo
+ _kalP2PHandleEapolRxEvent
+ _kalStartHapdThread
+ _mtk_cfg80211_vendor_event_fw_supp_assoc_reqinfo
+ _priv_driver_set_6g_force_roam_offset
+ _wlanStatsWlanInfoBackupRestore
+ wlanPktTxDone.count16209
+ wlanPktTxDone.count16241
+ wlanPktTxDone.count16250
+ wlanPktTxDone.count16257
+ wlanPktTxDone.time16209
+ wlanPktTxDone.time16241
+ wlanPktTxDone.time16250
+ wlanPktTxDone.time16257
+ wlanStatsWlanInfoBackupRestore.arWlanInfoBackup
- __ZL15sap_worker_data
- __ZZ21kalArpFrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3538
- __ZZ21kalArpFrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3538
- __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3386
- __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3407
- __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3386
- __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3407
- __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3481
- __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3502
- __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3481
- __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3502
- _kalDeinitSapRxEapolWork
- _kalInitSapRxEapolWork
- _kalP2PHandleSapWorker
- _kalScheduleWork
- _kalSetHapdChSwitch
- _kalSetHapdStart
- _kalSetHapdStop
- wlanPktTxDone.count16205
- wlanPktTxDone.count16237
- wlanPktTxDone.count16246
- wlanPktTxDone.count16253
- wlanPktTxDone.time16205
- wlanPktTxDone.time16237
- wlanPktTxDone.time16246
- wlanPktTxDone.time16253

```

## com.apple.AppleSunriseWLAN

> `/System/Library/DriverExtensions/com.apple.AppleSunriseWLAN.dext/com.apple.AppleSunriseWLAN`

```diff

-280.16.0.0.0
-  __TEXT.__text: 0x385a94
+283.10.0.0.0
+  __TEXT.__text: 0x388258
   __TEXT.__auth_stubs: 0x13e0
-  __TEXT.__cstring: 0xdfdf3
-  __TEXT.__const: 0xce90
-  __TEXT.__unwind_info: 0x4b60
+  __TEXT.__cstring: 0xe0af7
+  __TEXT.__const: 0xcef0
+  __TEXT.__unwind_info: 0x4b88
   __TEXT.__oslogstring: 0x18f
   __DATA_CONST.__auth_got: 0x9f0
   __DATA_CONST.__got: 0xf0
-  __DATA_CONST.__const: 0xe158
+  __DATA_CONST.__const: 0xe190
   __DATA_CONST.__osclassinfo: 0xd8
   __DATA.__data: 0xd570
-  __DATA.__common: 0x1bfb20
-  __DATA.__bss: 0xe668
+  __DATA.__common: 0x1f5810
+  __DATA.__bss: 0xe660
   - /System/DriverKit/System/Library/Frameworks/DriverKit.framework/DriverKit
   - /System/DriverKit/System/Library/Frameworks/NetworkingDriverKit.framework/NetworkingDriverKit
   - /System/DriverKit/System/Library/Frameworks/PCIDriverKit.framework/PCIDriverKit

   - /System/DriverKit/System/Library/PrivateFrameworks/IO80211DriverKit.framework/IO80211DriverKit
   - /System/DriverKit/System/Library/PrivateFrameworks/IOFileValidation.framework/IOFileValidation
   - /System/DriverKit/usr/lib/libc++.dylib
-  UUID: F6758F46-9BCB-3AD1-B072-F095AEE6EF86
-  Functions: 7868
-  Symbols:   10290
+  UUID: AB44FB0F-FE02-3200-AB7B-1D42D8FE1349
+  Functions: 7884
+  Symbols:   10312
   CStrings:  0
 
Symbols:
+ _OUTLINED_FUNCTION_24
+ _OUTLINED_FUNCTION_25
+ __ZN16AppleSunriseWLAN18updateIfcalTriggerEv
+ __ZN21AppleSunriseHALClient22getSunriseIfcalTriggerEP8OSStringPbPFiP15OSMetaClassBase5IORPCE
+ __ZN21AppleSunriseHALClient26halGetIfcalTriggerPropertyEP8OSStringS1_PbPFiP15OSMetaClassBase5IORPCE
+ __ZN21AppleSunriseHALClient27getSunriseIfcalTrigger_ImplEP8OSStringPb
+ __ZN21AppleSunriseHALClient29getSunriseIfcalTrigger_InvokeE5IORPCP15OSMetaClassBasePFiS2_P8OSStringPbE
+ __ZNK20IO80211ConfigManager23isUnifiedLoggingEnabledEv
+ __ZThn40_NK20IO80211ConfigManager23isUnifiedLoggingEnabledEv
+ __ZZ21kalArpFrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3538
+ __ZZ21kalArpFrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3538
+ __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3379
+ __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3386
+ __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3407
+ __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3379
+ __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3386
+ __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3407
+ __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3474
+ __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3481
+ __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3502
+ __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3474
+ __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3481
+ __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3502
+ ___ZN16AppleSunriseWLAN18SetPowerState_ImplEj_block_invoke.268
+ __block_descriptor_tmp.128
+ __block_descriptor_tmp.226
+ __block_descriptor_tmp.250
+ __block_descriptor_tmp.255
+ __block_descriptor_tmp.265
+ __block_descriptor_tmp.266
+ __block_descriptor_tmp.269
+ __block_descriptor_tmp.40
+ __block_descriptor_tmp.45
+ _bssUpdateIotApBrandByVendorIe
+ _gucProtOfldDropDump
+ _nanSchedResetPeerSchDesc
+ _nanUtilCompareStaAvailAttribute
+ _nanUtilCompareStaDevCapAttribute
+ _nicCmdEventProtocolOffloadDump
+ _rlmDomainCheckUnsupportedRate
+ _rlmDomainExtractP2pVlpTxPwrLimitData
+ _rlmDomainPhyRateToNsBitmap
+ _rlmDomainSetChUnsupportedRate
+ _rlmDomainTxPwrLimitSendNotSupportRateBitmapCmd
+ _wlanoidQueryHighestRxRate
+ halPcieDbgDump.count3177
+ halPcieDbgDump.time3177
+ halRxReceiveRFBs.count2933
+ halRxReceiveRFBs.time2933
+ halWpdmaFillTxRing.count4751
+ halWpdmaFillTxRing.time4751
+ halWpdmaProcessDataDmaDone.count4392
+ halWpdmaProcessDataDmaDone.time4392
+ nicEventReduceBubbleTimer.count10143
+ nicEventReduceBubbleTimer.time10143
+ nicEventUpdateCoexPhyrate.count10118
+ nicEventUpdateCoexPhyrate.time10118
+ nicRxDataRateStatistics.fgLowRateDataFrame
+ nicRxDataRateStatistics.u4HighestInstRxV
+ nicRxDataRateStatistics.u4ResetSampTime
+ qmHandleRxReplay.count10172
+ qmHandleRxReplay.count10183
+ qmHandleRxReplay.count10230
+ qmHandleRxReplay.count10234
+ qmHandleRxReplay.time10172
+ qmHandleRxReplay.time10183
+ qmHandleRxReplay.time10230
+ qmHandleRxReplay.time10234
+ qmInsertReorderPkt.count5124
+ qmInsertReorderPkt.count5272
+ qmInsertReorderPkt.count5276
+ qmInsertReorderPkt.time5124
+ qmInsertReorderPkt.time5272
+ qmInsertReorderPkt.time5276
+ qmPopOutDueToFallAhead.count5821
+ qmPopOutDueToFallAhead.time5821
+ wlanPktTxDone.count16205
+ wlanPktTxDone.count16237
+ wlanPktTxDone.count16246
+ wlanPktTxDone.count16253
+ wlanPktTxDone.time16205
+ wlanPktTxDone.time16237
+ wlanPktTxDone.time16246
+ wlanPktTxDone.time16253
- __ZZ21kalArpFrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3537
- __ZZ21kalArpFrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3537
- __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3378
- __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3385
- __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3406
- __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3378
- __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3385
- __ZZ22kalIPv4FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3406
- __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3473
- __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3480
- __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE8time3501
- __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3473
- __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3480
- __ZZ22kalIPv6FrameClassifierP9GLUE_INFOPvPhP14TX_PACKET_INFOE9count3501
- ___ZN16AppleSunriseWLAN18SetPowerState_ImplEj_block_invoke.266
- __block_descriptor_tmp.126
- __block_descriptor_tmp.224
- __block_descriptor_tmp.248
- __block_descriptor_tmp.253
- __block_descriptor_tmp.262
- __block_descriptor_tmp.263
- __block_descriptor_tmp.267
- __block_descriptor_tmp.38
- _rlmDomainTxPwrLimitSendCddNotSupportBitmapCmd
- _rlmGetCenterChBySubCh
- asicConnac2xRxPerfIndProcessRXV.u4HighestInstRxV
- asicConnac2xRxPerfIndProcessRXV.u4ResetSampTime
- halPcieDbgDump.count3180
- halPcieDbgDump.time3180
- halRxReceiveRFBs.count2912
- halRxReceiveRFBs.time2912
- halWpdmaFillTxRing.count4728
- halWpdmaFillTxRing.time4728
- halWpdmaProcessDataDmaDone.count4369
- halWpdmaProcessDataDmaDone.time4369
- nicEventReduceBubbleTimer.count10124
- nicEventReduceBubbleTimer.time10124
- nicEventUpdateCoexPhyrate.count10099
- nicEventUpdateCoexPhyrate.time10099
- qmHandleRxReplay.count10127
- qmHandleRxReplay.count10138
- qmHandleRxReplay.count10144
- qmHandleRxReplay.count10185
- qmHandleRxReplay.time10127
- qmHandleRxReplay.time10138
- qmHandleRxReplay.time10144
- qmHandleRxReplay.time10185
- qmInsertReorderPkt.count5118
- qmInsertReorderPkt.count5266
- qmInsertReorderPkt.count5270
- qmInsertReorderPkt.time5118
- qmInsertReorderPkt.time5266
- qmInsertReorderPkt.time5270
- qmPopOutDueToFallAhead.count5776
- qmPopOutDueToFallAhead.time5776
- wlanPktTxDone.count16210
- wlanPktTxDone.count16242
- wlanPktTxDone.count16251
- wlanPktTxDone.count16258
- wlanPktTxDone.time16210
- wlanPktTxDone.time16242
- wlanPktTxDone.time16251
- wlanPktTxDone.time16258

```

## APTransport

> `/System/Library/PrivateFrameworks/APTransport.framework/Versions/A/APTransport`

```diff

-920.10.1.0.0
-  __TEXT.__text: 0x84ca8
-  __TEXT.__auth_stubs: 0x2ef0
+925.5.1.0.0
+  __TEXT.__text: 0x83958
+  __TEXT.__auth_stubs: 0x2db0
   __TEXT.__objc_methlist: 0x116c
-  __TEXT.__cstring: 0x21de9
+  __TEXT.__cstring: 0x2191a
   __TEXT.__const: 0x328
-  __TEXT.__gcc_except_tab: 0x574
+  __TEXT.__gcc_except_tab: 0x558
   __TEXT.__dlopen_cstrs: 0xfe
-  __TEXT.__unwind_info: 0x1f98
+  __TEXT.__unwind_info: 0x1f60
   __TEXT.__objc_classname: 0x174
-  __TEXT.__objc_methname: 0x3c0b
+  __TEXT.__objc_methname: 0x3c37
   __TEXT.__objc_methtype: 0xa80
-  __TEXT.__objc_stubs: 0x33a0
+  __TEXT.__objc_stubs: 0x3460
   __DATA_CONST.__got: 0x360
-  __DATA_CONST.__const: 0x1960
+  __DATA_CONST.__const: 0x1890
   __DATA_CONST.__objc_classlist: 0x48
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1018
+  __DATA_CONST.__objc_selrefs: 0x1048
   __DATA_CONST.__objc_superrefs: 0x40
   __DATA_CONST.__objc_arraydata: 0x28
-  __AUTH_CONST.__auth_got: 0x1788
-  __AUTH_CONST.__const: 0x3260
-  __AUTH_CONST.__cfstring: 0x5360
+  __AUTH_CONST.__auth_got: 0x16e8
+  __AUTH_CONST.__const: 0x3230
+  __AUTH_CONST.__cfstring: 0x50c0
   __AUTH_CONST.__objc_const: 0x1918
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_intobj: 0x30

   - /usr/lib/libIOReport.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 2D87D467-B6A8-368A-9178-934C6A6C54AF
-  Functions: 3645
-  Symbols:   6043
+  UUID: 703E3029-2158-34F7-9BE3-628A0AD0CE8D
+  Functions: 3621
+  Symbols:   5998
   CStrings:  0
 
Symbols:
+ GCC_except_table54
+ GCC_except_table66
+ GCC_except_table67
+ GCC_except_table72
+ GCC_except_table73
+ GCC_except_table74
+ GCC_except_table94
+ _APConnectivityHelperGetRSSI
+ _APConnectivityHelperGetWiFiBand
+ __APConnectivityHelperGetRSSI_block_invoke.cold.1
+ __APConnectivityHelperGetRSSI_block_invoke.cold.2
+ ___APConnectivityHelperGetRSSI_block_invoke
+ ___APConnectivityHelperGetWiFiBand_block_invoke
+ ____APConnectivityHelperGetRSSI_block_invoke
+ ____APConnectivityHelperGetWiFiBand_block_invoke
+ __block_descriptor_tmp.98
+ _objc_msgSend$RSSI
+ _objc_msgSend$channel
+ _objc_msgSend$is2GHz
+ _objc_msgSend$is5GHz
+ _objc_msgSend$is6GHz
+ _objc_msgSend$is6GHzPSC
- GCC_except_table63
- GCC_except_table68
- GCC_except_table69
- GCC_except_table70
- GCC_except_table86
- _APTransportWifiManagerClientCopyWifiStatistics
- _APTransportWifiManagerClientGetPeerRSSI
- _Apple80211ErrToStr
- _Apple80211GetIOReportingService
- _CFSetCreate
- _CFStringTrimWhitespace
- _DataBuffer_Append
- _DataBuffer_Commit
- _DataBuffer_Free
- _DataBuffer_Init
- _IOReportChannelGetChannelName
- _IOReportChannelGetGroup
- _IOReportChannelGetSubGroup
- _IOReportChannelGetUnitLabel
- _IOReportCopyChannelsForDriver
- _IOReportCreateSamples
- _IOReportCreateSubscription
- _IOReportGetChannelCount
- _IOReportIterate
- _IOReportPrune
- _IOReportSelectChannelsInGroup
- _IOReportSimpleGetIntegerValue
- __APTransportWifiManagerClientCopyWifiStatistics_block_invoke.cold.1
- __APTransportWifiManagerClientCopyWifiStatistics_block_invoke.cold.2
- __APTransportWifiManagerClientCopyWifiStatistics_block_invoke.cold.3
- __APTransportWifiManagerClientCopyWifiStatistics_block_invoke.cold.4
- __APTransportWifiManagerClientGetPeerRSSI_block_invoke.cold.1
- __APTransportWifiManagerClientGetPeerRSSI_block_invoke.cold.2
- __APTransportWifiManagerClientGetPeerRSSI_block_invoke.cold.3
- __APTransportWifiManagerClientGetPeerRSSI_block_invoke.cold.4
- __APTransportWifiManagerClientGetPeerRSSI_block_invoke.cold.5
- __APTransportWifiManagerClientGetPeerRSSI_block_invoke.cold.6
- ___APTransportWifiManagerClientCopyWifiStatistics_block_invoke
- ___APTransportWifiManagerClientGetPeerRSSI_block_invoke
- ___block_descriptor_40_e25_i16?0^{__CFDictionary=}8l
- ___block_descriptor_48_e25_i16?0^{__CFDictionary=}8l
- ___block_descriptor_56_e8_32r40r48r_e25_i16?0^{__CFDictionary=}8l
- ___wifiManagerClient_copyWifiStatistics_block_invoke
- ___wifiManagerClient_getPeerRSSI_block_invoke
- ___wifiManagerClient_printSamples_block_invoke
- ___wifiManagerClient_pruneIOReport_block_invoke
- ___wifiManagerClient_registerInternal_block_invoke
- ___wifiManagerClient_unregisterInternal_block_invoke
- __block_descriptor_tmp.99
- __wifiManagerClient_printSamples_block_invoke.cold.1
- __wifiManagerClient_printSamples_block_invoke.cold.2
- __wifiManagerClient_printSamples_block_invoke.cold.3
- __wifiManagerClient_printSamples_block_invoke.cold.4
- __wifiManagerClient_printSamples_block_invoke.cold.5
- __wifiManagerClient_printSamples_block_invoke.cold.6
- _kAPTransportWifiManagerClientWifiStatistic_InfrastructureCCA
- _kAPTransportWifiManagerClientWifiStatistic_InfrastructureRSSI
- _kAPTransportWifiManagerClientWifiStatistic_InfrastructureSNR
- _kAPTransportWifiManagerClientWifiStatistic_PeerToPeerCCA
- _wifiManagerClient_dumpWifiStatistics
- _wifiManagerClient_ensureSubscribedForStatistics
- wifiManagerClient_dumpWifiStatistics.cold.1
- wifiManagerClient_dumpWifiStatistics.cold.2
- wifiManagerClient_dumpWifiStatistics.cold.3

```

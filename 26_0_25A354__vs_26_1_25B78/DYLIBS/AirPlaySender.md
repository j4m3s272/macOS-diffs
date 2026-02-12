## AirPlaySender

> `/System/Library/PrivateFrameworks/AirPlaySender.framework/Versions/A/AirPlaySender`

```diff

-890.79.5.1.0
-  __TEXT.__text: 0x1a9990
-  __TEXT.__auth_stubs: 0x4cf0
+920.10.1.0.0
+  __TEXT.__text: 0x1ab650
+  __TEXT.__auth_stubs: 0x4d10
   __TEXT.__objc_methlist: 0x924
   __TEXT.__const: 0xd230
-  __TEXT.__gcc_except_tab: 0x5cc
-  __TEXT.__cstring: 0x67d56
-  __TEXT.__dlopen_cstrs: 0x164
+  __TEXT.__gcc_except_tab: 0x604
+  __TEXT.__cstring: 0x68367
+  __TEXT.__dlopen_cstrs: 0x1b8
   __TEXT.__oslogstring: 0x3f8
-  __TEXT.__unwind_info: 0x3e98
+  __TEXT.__unwind_info: 0x3ee8
   __TEXT.__objc_classname: 0x104
   __TEXT.__objc_methname: 0x2219
   __TEXT.__objc_methtype: 0xcfa
   __TEXT.__objc_stubs: 0x1e60
-  __DATA_CONST.__got: 0x1a58
-  __DATA_CONST.__const: 0x3950
+  __DATA_CONST.__got: 0x1a60
+  __DATA_CONST.__const: 0x3970
   __DATA_CONST.__objc_classlist: 0x20
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x30

   __DATA_CONST.__objc_selrefs: 0x9f8
   __DATA_CONST.__objc_superrefs: 0x20
   __DATA_CONST.__objc_arraydata: 0x88
-  __AUTH_CONST.__auth_got: 0x2688
+  __AUTH_CONST.__auth_got: 0x2698
   __AUTH_CONST.__const: 0x7c20
-  __AUTH_CONST.__cfstring: 0xe860
+  __AUTH_CONST.__cfstring: 0xe9a0
   __AUTH_CONST.__objc_const: 0xc50
   __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH_CONST.__objc_intobj: 0x48

   __AUTH.__data: 0x780
   __DATA.__objc_ivar: 0x84
   __DATA.__data: 0x178c0
-  __DATA.__bss: 0xdd0
+  __DATA.__bss: 0xdf0
   __DATA_DIRTY.__data: 0xb80
   __DATA_DIRTY.__bss: 0x248
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: DF472207-0DCE-3A9A-8D2F-43C637803166
-  Functions: 7569
-  Symbols:   11810
+  UUID: A90E27A4-494F-36B6-B8BF-B1E8F3969B0F
+  Functions: 7602
+  Symbols:   11858
   CStrings:  0
 
Symbols:
+ GCC_except_table16
+ _APSRoundToSignificantFigures
+ _APSenderSessionUtilityCopyGetInfoResponseWithUGLAddressesUpdatedFromSenderSession
+ _APSenderSessionUtilityCopyGetInfoResponseWithUGLAddressesUpdatedFromTransportStream
+ _APTransportStreamCopyConvertedLinkLocalIPv6Addresses
+ ___apEndpointRemoteControlSession_startMessageHandling_block_invoke
+ ___block_descriptor_48_e8_32o_e38_i24?0^{__CFString=}8r^^{__CFString}16l
+ ___block_descriptor_57_e5_v8?0l
+ ___getkMRMediaRemoteNowPlayingInfoTypeAudioSymbolLoc_block_invoke
+ ___getkMRMediaRemoteNowPlayingInfoTypeVideoSymbolLoc_block_invoke
+ __block_descriptor_tmp.168
+ __block_descriptor_tmp.177
+ __block_descriptor_tmp.184
+ __block_descriptor_tmp.206
+ __block_descriptor_tmp.276
+ __block_descriptor_tmp.281
+ __block_descriptor_tmp.317
+ __block_descriptor_tmp.328
+ __block_descriptor_tmp.68
+ __block_descriptor_tmp.69
+ __block_descriptor_tmp.76
+ __block_literal_global.529
+ __manager_copyShowInfo_block_invoke.268
+ __manager_copyShowInfo_block_invoke.268.cold.1
+ _apEndpointRemoteControlSession_postNotification
+ _apEndpoint_handleUpdateInfoCommand
+ _endpoint_handleRCSFailed
+ _getkMRMediaRemoteNowPlayingInfoMediaType
+ _getkMRMediaRemoteNowPlayingInfoTypeVideo
+ _kAPEndpointProperty_ActualTransportType
+ _kAPEndpointProperty_CurrentCarPlayModesAndStates
+ _kAPEndpointRemoteControlSessionNotification_Failed
+ _kAPSenderSessionActualTransportType_AWDL
+ _kAPSenderSessionActualTransportType_DirectLink
+ _kAPSenderSessionActualTransportType_Infra
+ _kAPSenderSessionActualTransportType_Mixed
+ _kAPSenderSessionActualTransportType_NAN
+ _kAPSenderSessionActualTransportType_None
+ _kAPSenderSessionProperty_ActualTransportType
+ _kFigEndpointProperty_TransportTypeForMetrics
+ _manager_removeAllEndpointsForDictIfNeeded
+ apEndpointRemoteControlSession_postNotification.cold.1
+ apEndpointRemoteControlSession_postNotification.cold.2
+ apEndpoint_handleUpdateInfoCommand.cold.1
+ apsession_fetchInfo.cold.8
+ endpointCluster_metricsTimerFired.cold.1
+ epp_Dissociate.cold.1
+ getkMRMediaRemoteNowPlayingInfoMediaType.cold.1
+ getkMRMediaRemoteNowPlayingInfoTypeAudioSymbolLoc.ptr
+ getkMRMediaRemoteNowPlayingInfoTypeVideo.cold.1
+ getkMRMediaRemoteNowPlayingInfoTypeVideoSymbolLoc.ptr
+ metadataSender_sendMRNowPlayingInfo.cold.1
+ metadataSender_sendMRNowPlayingInfo.cold.2
+ metadataSender_sendMRNowPlayingInfo.cold.3
+ metadataSender_sendMRNowPlayingInfo.cold.4
+ metadataSender_sendMRNowPlayingInfo.cold.5
+ metadataSender_sendMRNowPlayingInfo.cold.6
+ metadataSender_sendMRNowPlayingInfo.cold.7
- GCC_except_table96
- ___block_descriptor_48_e8_32o_e38_v24?0^{__CFString=}8r^^{__CFString}16l
- __apEndpointRemoteControlSession_invalidateInternal_block_invoke.cold.2
- __block_descriptor_tmp.165
- __block_descriptor_tmp.252
- __block_descriptor_tmp.269
- __block_descriptor_tmp.308
- __block_descriptor_tmp.319
- __block_descriptor_tmp.52
- __block_descriptor_tmp.73
- __block_literal_global.528
- __manager_copyShowInfo_block_invoke.267
- __manager_copyShowInfo_block_invoke.267.cold.1
- apsession_ensureConnectedInternal.cold.59

```

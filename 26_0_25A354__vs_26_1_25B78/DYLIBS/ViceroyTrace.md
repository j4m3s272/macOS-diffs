## ViceroyTrace

> `/System/Library/PrivateFrameworks/AVConference.framework/Frameworks/ViceroyTrace.framework/Versions/A/ViceroyTrace`

```diff

-2145.62.5.2.0
-  __TEXT.__text: 0xac9a0
+2175.14.1.0.0
+  __TEXT.__text: 0xadcbc
   __TEXT.__auth_stubs: 0xc60
-  __TEXT.__objc_methlist: 0x8cf0
-  __TEXT.__const: 0x23b0
-  __TEXT.__cstring: 0xe74b
-  __TEXT.__oslogstring: 0xd099
+  __TEXT.__objc_methlist: 0x8e38
+  __TEXT.__const: 0x2420
+  __TEXT.__cstring: 0xe919
+  __TEXT.__oslogstring: 0xd1dd
   __TEXT.__gcc_except_tab: 0x388
   __TEXT.__dlopen_cstrs: 0x4e
-  __TEXT.__unwind_info: 0x1688
+  __TEXT.__unwind_info: 0x16b0
   __TEXT.__eh_frame: 0x48
   __TEXT.__objc_classname: 0x599
-  __TEXT.__objc_methname: 0x1bb1c
-  __TEXT.__objc_methtype: 0x2424
-  __TEXT.__objc_stubs: 0xeda0
+  __TEXT.__objc_methname: 0x1c0cc
+  __TEXT.__objc_methtype: 0x245b
+  __TEXT.__objc_stubs: 0xefa0
   __DATA_CONST.__got: 0x228
-  __DATA_CONST.__const: 0x540
+  __DATA_CONST.__const: 0x558
   __DATA_CONST.__objc_classlist: 0x1d0
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x42c0
+  __DATA_CONST.__objc_selrefs: 0x4368
   __DATA_CONST.__objc_superrefs: 0x1a0
   __DATA_CONST.__objc_arraydata: 0x220
   __AUTH_CONST.__auth_got: 0x640
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0xb80
-  __AUTH_CONST.__cfstring: 0xdc00
-  __AUTH_CONST.__objc_const: 0x16798
+  __AUTH_CONST.__cfstring: 0xdde0
+  __AUTH_CONST.__objc_const: 0x16a78
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_intobj: 0x468
   __AUTH_CONST.__objc_arrayobj: 0x60
-  __AUTH.__objc_data: 0x1e0
-  __DATA.__objc_ivar: 0x2004
+  __AUTH.__objc_data: 0x190
+  __DATA.__objc_ivar: 0x204c
   __DATA.__data: 0x730
   __DATA.__bss: 0x40
   __DATA.__common: 0x1
-  __DATA_DIRTY.__objc_data: 0x1040
+  __DATA_DIRTY.__objc_data: 0x1090
   __DATA_DIRTY.__data: 0x50
-  __DATA_DIRTY.__bss: 0xa0
+  __DATA_DIRTY.__bss: 0xa8
   __DATA_DIRTY.__common: 0x22
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/Cocoa.framework/Versions/A/Cocoa

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 7FF6457F-53CF-321B-924B-7CE8D4185DB3
-  Functions: 3962
-  Symbols:   9032
+  UUID: 4FF9926B-D20E-3006-BC8B-923991134DA9
+  Functions: 3992
+  Symbols:   9100
   CStrings:  0
 
Symbols:
+ +[VCAggregator firstOrientation:matchesSecondOrientation:]
+ -[MultiwayCall currentLocalSatelliteStatus]
+ -[MultiwayCall currentRemoteOrientation]
+ -[MultiwayCall currentRemoteSatelliteStatus]
+ -[MultiwayCall matchedOrientationBucketed]
+ -[MultiwayCall matchedOrientationDurations]
+ -[MultiwayCall mismatchedOrientationBucketed]
+ -[MultiwayCall setCurrentLocalSatelliteStatus:]
+ -[MultiwayCall setCurrentRemoteOrientation:]
+ -[MultiwayCall setCurrentRemoteSatelliteStatus:]
+ -[MultiwaySegment alwaysFullBleedStatus]
+ -[MultiwaySegment currentLocalSatelliteStatus]
+ -[MultiwaySegment currentRemoteSatelliteStatus]
+ -[MultiwaySegment setAlwaysFullBleedStatus:]
+ -[MultiwaySegment setCurrentLocalSatelliteStatus:]
+ -[MultiwaySegment setCurrentRemoteSatelliteStatus:]
+ -[RTCReportingAgent realtimeEventsEnabled]
+ -[VCAggregator alwaysFullBleedUserPreferenceStatus]
+ -[VCAggregator finalizeSession]
+ -[VCAggregator processAlwaysFullBleedUserPrefer:]
+ -[VCAggregator setAlwaysFullBleedUserPreferenceStatus:]
+ -[VCAggregator setPeriodicAggregationOccurredHandler:]
+ -[VCAggregatorAudioStream processSenderOnlyStats:]
+ -[VCAggregatorMultiway finalizeSession]
+ -[VCAggregatorMultiway processAlwaysFullBleedUserPrefer:]
+ -[VCAggregatorMultiway processDeviceOrientation:]
+ -[VCAggregatorMultiway updateCurrentSatelliteNetworkStatusWithPayload:]
+ -[VCSymptomReporter reportVideoReceiverEnqueueFrameRateTooHighWithOptionalDictionary:]
+ GCC_except_table135
+ GCC_except_table240
+ GCC_except_table241
+ GCC_except_table259
+ GCC_except_table45
+ GCC_except_table58
+ GCC_except_table84
+ OBJC_IVAR_$_MultiwayCall._currentLocalSatelliteStatus
+ OBJC_IVAR_$_MultiwayCall._currentRemoteOrientation
+ OBJC_IVAR_$_MultiwayCall._currentRemoteSatelliteStatus
+ OBJC_IVAR_$_MultiwayCall._matchedOrientationBucketed
+ OBJC_IVAR_$_MultiwayCall._matchedOrientationDurations
+ OBJC_IVAR_$_MultiwayCall._mismatchedOrientationBucketed
+ OBJC_IVAR_$_MultiwaySegment._alwaysFullBleedStatus
+ OBJC_IVAR_$_MultiwaySegment._currentLocalSatelliteStatus
+ OBJC_IVAR_$_MultiwaySegment._currentRemoteSatelliteStatus
+ OBJC_IVAR_$_VCAggregator._alwaysFullBleedStatus
+ OBJC_IVAR_$_VCAggregator._alwaysFullBleedUserPreferenceStatus
+ OBJC_IVAR_$_VCAggregator._periodicAggregationOccurredHandler
+ OBJC_IVAR_$_VCAggregatorMultiway._currentLocalOrientation
+ OBJC_IVAR_$_VCAggregatorMultiway._landscapeLeftOrientationBucketed
+ OBJC_IVAR_$_VCAggregatorMultiway._landscapeRightOrientationBucketed
+ OBJC_IVAR_$_VCAggregatorMultiway._localOrientationChangeCount
+ OBJC_IVAR_$_VCAggregatorMultiway._localOrientationDurations
+ OBJC_IVAR_$_VCAggregatorMultiway._portraitOrientationBucketed
+ OBJC_IVAR_$_VCAggregatorMultiway._portraitUpsideDownOrientationBucketed
+ _VRTraceIsInternalOSInstalled.hasChecked
+ _VRTraceIsInternalOSInstalled.isInternal
+ _VRTraceIsInternalOSInstalled.simulateCustomerBuild
+ __64-[VCAggregatorMultiway processSessionInitWithPayload:timestamp:]_block_invoke.5669
+ __81-[RTCReportingAgent startLogTimerWithInterval:reportingMultiplier:category:type:]_block_invoke.235
+ __VRTraceIsInternalOSInstalled
+ __VRTraceReset__block_invoke.30
+ ___39-[VCAggregatorMultiway finalizeSession]_block_invoke
+ ___54-[VCAggregator setPeriodicAggregationOccurredHandler:]_block_invoke
+ ___reportingSetPeriodicAggregationOccurredHandler_block_invoke
+ __block_descriptor_tmp.11
+ __block_descriptor_tmp.26
+ __block_descriptor_tmp.31
+ __block_literal_global.232
+ __block_literal_global.28
+ __block_literal_global.33
+ __block_literal_global.547
+ __block_literal_global.556
+ __block_literal_global.647
+ __reportingSetUserInfo_block_invoke.552
+ __reportingSetUserInfo_block_invoke.553
+ __reportingSetUserInfo_block_invoke.553.cold.1
+ _matchedOrientation
+ _objc_msgSend$currentRemoteOrientation
+ _objc_msgSend$finalizeSession
+ _objc_msgSend$firstOrientation:matchesSecondOrientation:
+ _objc_msgSend$matchedOrientationBucketed
+ _objc_msgSend$matchedOrientationDurations
+ _objc_msgSend$mismatchedOrientationBucketed
+ _objc_msgSend$processAlwaysFullBleedUserPrefer:
+ _objc_msgSend$processDeviceOrientation:
+ _objc_msgSend$processSenderOnlyStats:
+ _objc_msgSend$realtimeEventsEnabled
+ _objc_msgSend$reportVideoReceiverEnqueueFrameRateTooHighWithOptionalDictionary:
+ _objc_msgSend$setAlwaysFullBleedUserPreferenceStatus:
+ _objc_msgSend$setCurrentLocalSatelliteStatus:
+ _objc_msgSend$setCurrentRemoteOrientation:
+ _objc_msgSend$setCurrentRemoteSatelliteStatus:
+ _objc_msgSend$setPeriodicAggregationOccurredHandler:
+ _objc_msgSend$updateCurrentSatelliteNetworkStatusWithPayload:
+ _orientationDurationBucketRanges
+ _orientationType
+ _reportingSetPeriodicAggregationOccurredHandler
+ _reportingVCRunOnce.cold.2
+ _sRTCReportingAPI_RelaxSessionLimit
+ reportingSetPeriodicAggregationOccurredHandler.cold.1
- -[VCAggregator setPeriodicAggregationOccuredHandler:]
- GCC_except_table133
- GCC_except_table235
- GCC_except_table236
- GCC_except_table258
- GCC_except_table44
- GCC_except_table57
- GCC_except_table83
- OBJC_IVAR_$_VCAggregator._periodicAggregationOccuredHandler
- VRTraceIsInternalOSInstalled.hasChecked
- VRTraceIsInternalOSInstalled.isInternal
- __64-[VCAggregatorMultiway processSessionInitWithPayload:timestamp:]_block_invoke.5602
- __81-[RTCReportingAgent startLogTimerWithInterval:reportingMultiplier:category:type:]_block_invoke.229
- __VRTraceReset__block_invoke.27
- ___53-[VCAggregator setPeriodicAggregationOccuredHandler:]_block_invoke
- ___reportingSetPeriodicAggregationOccuredHandler_block_invoke
- __block_descriptor_tmp.23
- __block_descriptor_tmp.28
- __block_descriptor_tmp.7
- __block_literal_global.226
- __block_literal_global.25
- __block_literal_global.30
- __block_literal_global.540
- __block_literal_global.549
- __block_literal_global.640
- __reportingSetUserInfo_block_invoke.545
- __reportingSetUserInfo_block_invoke.546
- __reportingSetUserInfo_block_invoke.546.cold.1
- _objc_msgSend$setPeriodicAggregationOccuredHandler:
- _reportingSetPeriodicAggregationOccuredHandler
- reportingSetPeriodicAggregationOccuredHandler.cold.1

```

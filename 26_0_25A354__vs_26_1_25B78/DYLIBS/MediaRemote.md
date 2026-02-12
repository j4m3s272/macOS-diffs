## MediaRemote

> `/System/Library/PrivateFrameworks/MediaRemote.framework/Versions/A/MediaRemote`

```diff

-4025.140.1.0.0
-  __TEXT.__text: 0x309a2c
-  __TEXT.__auth_stubs: 0x1450
-  __TEXT.__objc_methlist: 0x29d24
+4025.240.1.0.0
+  __TEXT.__text: 0x30f0cc
+  __TEXT.__auth_stubs: 0x1460
+  __TEXT.__objc_methlist: 0x2a104
   __TEXT.__const: 0x580
-  __TEXT.__cstring: 0x2a0fc
-  __TEXT.__oslogstring: 0xc32b
-  __TEXT.__gcc_except_tab: 0x5750
+  __TEXT.__cstring: 0x2a437
+  __TEXT.__oslogstring: 0xc603
+  __TEXT.__gcc_except_tab: 0x5830
   __TEXT.__dlopen_cstrs: 0x212
-  __TEXT.__ustring: 0x7a2
-  __TEXT.__unwind_info: 0xa7b8
-  __TEXT.__objc_classname: 0x4b26
-  __TEXT.__objc_methname: 0x4a37a
-  __TEXT.__objc_methtype: 0x8a04
-  __TEXT.__objc_stubs: 0x261a0
-  __DATA_CONST.__got: 0x13a8
-  __DATA_CONST.__const: 0x44d0
-  __DATA_CONST.__objc_classlist: 0x1130
+  __TEXT.__ustring: 0x796
+  __TEXT.__unwind_info: 0xa8f0
+  __TEXT.__objc_classname: 0x4ba2
+  __TEXT.__objc_methname: 0x4ac2c
+  __TEXT.__objc_methtype: 0x8b29
+  __TEXT.__objc_stubs: 0x26640
+  __DATA_CONST.__got: 0x13b0
+  __DATA_CONST.__const: 0x4408
+  __DATA_CONST.__objc_classlist: 0x1150
   __DATA_CONST.__objc_catlist: 0x60
-  __DATA_CONST.__objc_protolist: 0x220
+  __DATA_CONST.__objc_protolist: 0x228
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xe608
+  __DATA_CONST.__objc_selrefs: 0xe7d0
   __DATA_CONST.__objc_protorefs: 0x80
-  __DATA_CONST.__objc_superrefs: 0xf78
+  __DATA_CONST.__objc_superrefs: 0xf88
   __DATA_CONST.__objc_arraydata: 0x260
-  __AUTH_CONST.__auth_got: 0xa38
+  __AUTH_CONST.__auth_got: 0xa40
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x9ac0
-  __AUTH_CONST.__cfstring: 0x22600
-  __AUTH_CONST.__objc_const: 0x43cb0
+  __AUTH_CONST.__const: 0x9ca0
+  __AUTH_CONST.__cfstring: 0x22640
+  __AUTH_CONST.__objc_const: 0x44400
   __AUTH_CONST.__objc_arrayobj: 0x180
   __AUTH_CONST.__objc_intobj: 0x498
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0x7e40
-  __DATA.__objc_ivar: 0x30e4
-  __DATA.__data: 0x19e0
-  __DATA.__bss: 0x740
+  __AUTH.__objc_data: 0x7f30
+  __DATA.__objc_ivar: 0x3138
+  __DATA.__data: 0x1a40
+  __DATA.__bss: 0x760
   __DATA.__common: 0x8
-  __DATA_DIRTY.__objc_data: 0x2da0
+  __DATA_DIRTY.__objc_data: 0x2df0
   __DATA_DIRTY.__data: 0x48
-  __DATA_DIRTY.__bss: 0x4b8
+  __DATA_DIRTY.__bss: 0x4d8
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/AVRouting.framework/Versions/A/AVRouting
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox
+  - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices

   - /usr/lib/libAccessibility.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 03B322D6-0D30-35C9-A568-55F33FEB9B2B
-  Functions: 19613
-  Symbols:   35673
+  UUID: 2BEFD362-C54F-3378-89CB-CBFE0A8E9891
+  Functions: 19738
+  Symbols:   35886
   CStrings:  0
 
Symbols:
+ +[MRCBProductInfo cbProductIDFromModelID:]
+ +[MRCBProductInfo isAirPodsDeviceWithModelID:]
+ +[MRCBProductInfo isAirPodsMaxDeviceWithModelID:]
+ +[MRCBProductInfo isBeatsDeviceWithModelID:]
+ +[MRCBProductInfo isW1DeviceWithModelID:]
+ +[MRCBProductInfo isW2DeviceWithModelID:]
+ +[MRCBProductInfo isW3DeviceWithModelID:]
+ -[MRAVEndpoint groupLeaderIsPlaceholder]
+ -[MRAVOutputDevice belongsToLocalCluster]
+ -[MRAVOutputDevice hasPlaceholderName]
+ -[MRAVOutputDevice isAirpodsMaxDevice]
+ -[MRAVOutputDevice isLocalDeviceOrBelongsToLocalCluster]
+ -[MRContentItemMetadata setTransitionInfo:]
+ -[MRContentItemMetadata transitionInfo]
+ -[MRHeadphonesRouteDetectorDataSource relevantRouteDetector:isEndpointRelevant:]
+ -[MRHeadphonesRouteDetectorDataSource relevantRouteDetector:isOutputDeviceRelevant:]
+ -[MRNowPlayingOriginClientManager playbackQueueDataSourceOperationQueue]
+ -[MRNowPlayingOriginClientManager playbackQueueDataSourceOperationQueue].cold.1
+ -[MRNowPlayingPlayerClientCallbacks registerNowPlayingInfoBackedPlaybackQueueDataSourceCallbacks].cold.1
+ -[MROperation .cxx_destruct]
+ -[MROperation cancel]
+ -[MROperation cancellationDate]
+ -[MROperation completionHandler]
+ -[MROperation creationDate]
+ -[MROperation endDate]
+ -[MROperation executionDuration]
+ -[MROperation initWithBlock:completionHandler:]
+ -[MROperation main]
+ -[MROperation operationBlock]
+ -[MROperation setCancellationDate:]
+ -[MROperation setCompletionHandler:]
+ -[MROperation setCreationDate:]
+ -[MROperation setEndDate:]
+ -[MROperation setOperationBlock:]
+ -[MROperation setStartDate:]
+ -[MROperation startDate]
+ -[MROperation totalDuration]
+ -[MROperation waitDuration]
+ -[MRPlaybackSessionMigrateRequest _finalizeRequestWithAnalytics:]
+ -[MRPlaybackSessionMigrateRequest _findEventWithName:role:]
+ -[MRPlaybackSessionMigrateRequest _findEventWithName:role:inEvents:]
+ -[MRPlaybackSessionMigrateRequest _gatherMPPMetricsWithCompletion:]
+ -[MRPlaybackSessionMigrateRequest finalizeWithCompletion:]
+ -[MRPlaybackSessionRequest isPreflight]
+ -[MRPlaybackSessionRequest setIsPreflight:]
+ -[MRRelevantRouteDetector .cxx_destruct]
+ -[MRRelevantRouteDetector _handleEndpointDidDisconnectNotification:]
+ -[MRRelevantRouteDetector _handleOutputDevicesDidChangeNotification:]
+ -[MRRelevantRouteDetector _isEndpointRelevant:]
+ -[MRRelevantRouteDetector _isEndpointRelevant:].cold.1
+ -[MRRelevantRouteDetector _isEndpointRelevant:].cold.2
+ -[MRRelevantRouteDetector _isOutputDeviceRelevant:]
+ -[MRRelevantRouteDetector _isOutputDeviceRelevant:].cold.1
+ -[MRRelevantRouteDetector _isOutputDeviceRelevant:].cold.2
+ -[MRRelevantRouteDetector _onQueue_addRelevantEndpoints:withReason:]
+ -[MRRelevantRouteDetector _onQueue_reevaluateWithReason:]
+ -[MRRelevantRouteDetector _onQueue_reevaluateWithReason:].cold.1
+ -[MRRelevantRouteDetector _onQueue_relevantRouteCurrentlyDetected]
+ -[MRRelevantRouteDetector _onQueue_startMonitoring]
+ -[MRRelevantRouteDetector _registerForNotificationsForEndpoint:]
+ -[MRRelevantRouteDetector _stopMonitoring]
+ -[MRRelevantRouteDetector _unregisterForNotificationsForEndpoint:]
+ -[MRRelevantRouteDetector dataSource]
+ -[MRRelevantRouteDetector dealloc]
+ -[MRRelevantRouteDetector debugDescription]
+ -[MRRelevantRouteDetector delegateQueue]
+ -[MRRelevantRouteDetector delegate]
+ -[MRRelevantRouteDetector description]
+ -[MRRelevantRouteDetector discoverySession]
+ -[MRRelevantRouteDetector initWithInitiator:delegate:dataSource:delegateQueue:]
+ -[MRRelevantRouteDetector initiator]
+ -[MRRelevantRouteDetector isMonitoring]
+ -[MRRelevantRouteDetector queue]
+ -[MRRelevantRouteDetector relevantEndpoints]
+ -[MRRelevantRouteDetector relevantRouteDetected]
+ -[MRRelevantRouteDetector setDelegate:]
+ -[MRRelevantRouteDetector setDiscoverySession:]
+ -[MRRelevantRouteDetector setIsMonitoring:]
+ -[MRRelevantRouteDetector setQueue:]
+ -[MRRelevantRouteDetector setRelevantEndpoints:]
+ -[MRRelevantRouteDetector setRelevantRouteDetected:]
+ -[MRRelevantRouteDetector startMonitoring]
+ -[MRRelevantRouteDetector stopMonitoring]
+ -[MRSharedSettings staticWaveform]
+ -[MRUserSettings staticWaveform]
+ -[MRUserSettings verbosePlaybackQueueRequestLogging]
+ -[_MRContentItemMetadataProtobuf hasTransitionInfoData]
+ -[_MRContentItemMetadataProtobuf setTransitionInfoData:]
+ -[_MRContentItemMetadataProtobuf transitionInfoData]
+ -[_MRPlaybackSessionRequestProtobuf hasIsPreflight]
+ -[_MRPlaybackSessionRequestProtobuf isPreflight]
+ -[_MRPlaybackSessionRequestProtobuf setHasIsPreflight:]
+ -[_MRPlaybackSessionRequestProtobuf setIsPreflight:]
+ GCC_except_table253
+ GCC_except_table285
+ GCC_except_table369
+ OBJC_IVAR_$_MRContentItemMetadata._transitionInfo
+ OBJC_IVAR_$_MROperation._cancellationDate
+ OBJC_IVAR_$_MROperation._completionHandler
+ OBJC_IVAR_$_MROperation._creationDate
+ OBJC_IVAR_$_MROperation._endDate
+ OBJC_IVAR_$_MROperation._lock
+ OBJC_IVAR_$_MROperation._operationBlock
+ OBJC_IVAR_$_MROperation._startDate
+ OBJC_IVAR_$_MRPlaybackSessionRequest._isPreflight
+ OBJC_IVAR_$_MRRelevantRouteDetector._dataSource
+ OBJC_IVAR_$_MRRelevantRouteDetector._delegate
+ OBJC_IVAR_$_MRRelevantRouteDetector._delegateQueue
+ OBJC_IVAR_$_MRRelevantRouteDetector._discoverySession
+ OBJC_IVAR_$_MRRelevantRouteDetector._initiator
+ OBJC_IVAR_$_MRRelevantRouteDetector._isMonitoring
+ OBJC_IVAR_$_MRRelevantRouteDetector._queue
+ OBJC_IVAR_$_MRRelevantRouteDetector._relevantEndpoints
+ OBJC_IVAR_$_MRRelevantRouteDetector._relevantRouteDetected
+ OBJC_IVAR_$__MRContentItemMetadataProtobuf._transitionInfoData
+ OBJC_IVAR_$__MRPlaybackSessionRequestProtobuf._has
+ OBJC_IVAR_$__MRPlaybackSessionRequestProtobuf._isPreflight
+ _CBProductIDFromNSString
+ _MRContentItemCopyTransitionInfo
+ _MRContentItemGetTransitionInfo
+ _MRContentItemSetTransitionInfo
+ _MREnqueueAndHandlePlaybackQueueRequest.cold.1
+ _MREnqueueAndHandlePlaybackQueueRequest.cold.2
+ _MREnqueueAndHandlePlaybackQueueRequest.cold.3
+ _MREnqueueAndHandlePlaybackQueueRequest.cold.4
+ _MRPlaybackQueueDataSourceSetMaxConcurrentRequestCount
+ _MRRequestDetailsInitiatorWorkout
+ _MRSystemAppPlaybackQueueCopy
+ _OBJC_CLASS_$_MRCBProductInfo
+ _OBJC_CLASS_$_MRHeadphonesRouteDetectorDataSource
+ _OBJC_CLASS_$_MROperation
+ _OBJC_CLASS_$_MRRelevantRouteDetector
+ _OBJC_CLASS_$_NSOperation
+ _OBJC_METACLASS_$_MRCBProductInfo
+ _OBJC_METACLASS_$_MRHeadphonesRouteDetectorDataSource
+ _OBJC_METACLASS_$_MROperation
+ _OBJC_METACLASS_$_MRRelevantRouteDetector
+ _OBJC_METACLASS_$_NSOperation
+ __111-[MRNowPlayingOriginClientManager handleActiveSystemEndpointOutputDeviceUIDForType:requestID:queue:completion:]_block_invoke.59
+ __111-[MRNowPlayingOriginClientManager handleActiveSystemEndpointOutputDeviceUIDForType:requestID:queue:completion:]_block_invoke.62
+ __131-[MRNowPlayingOriginClientManager _resolveActiveSystemEndpointWithType:requestName:requestType:requestID:timeout:queue:completion:]_block_invoke.115
+ __131-[MRNowPlayingOriginClientManager _resolveActiveSystemEndpointWithType:requestName:requestType:requestID:timeout:queue:completion:]_block_invoke.94
+ __131-[MRNowPlayingOriginClientManager _resolveActiveSystemEndpointWithType:requestName:requestType:requestID:timeout:queue:completion:]_block_invoke.94.cold.1
+ __32-[MRAVOutputDevice containsUID:]_block_invoke.253
+ __51-[MRRelevantRouteDetector _onQueue_startMonitoring]_block_invoke.37
+ __67-[MRPlaybackSessionMigrateRequest _gatherMPPMetricsWithCompletion:]_block_invoke.cold.1
+ __68-[MRRelevantRouteDetector _onQueue_addRelevantEndpoints:withReason:]_block_invoke.46
+ __96-[MRNowPlayingOriginClientManager resolveActiveSystemEndpointWithType:timeout:queue:completion:]_block_invoke.79
+ __96-[MRNowPlayingOriginClientManager resolveActiveSystemEndpointWithType:timeout:queue:completion:]_block_invoke.81
+ __MRAnalyticsSendEvent_block_invoke.389
+ __MRAnalyticsSendEvent_block_invoke.390
+ __MREnqueueAndHandlePlaybackQueueRequest
+ __OBJC_$_CLASS_METHODS_MRCBProductInfo
+ __OBJC_$_INSTANCE_METHODS_MRHeadphonesRouteDetectorDataSource
+ __OBJC_$_INSTANCE_METHODS_MROperation
+ __OBJC_$_INSTANCE_METHODS_MRRelevantRouteDetector
+ __OBJC_$_INSTANCE_VARIABLES_MROperation
+ __OBJC_$_INSTANCE_VARIABLES_MRRelevantRouteDetector
+ __OBJC_$_PROP_LIST_MRHeadphonesRouteDetectorDataSource
+ __OBJC_$_PROP_LIST_MROperation
+ __OBJC_$_PROP_LIST_MRRelevantRouteDetector
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_MRRelevantRouteDetectorDataSource
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_MRRelevantRouteDetectorDataSource
+ __OBJC_$_PROTOCOL_METHOD_TYPES_MRRelevantRouteDetectorDataSource
+ __OBJC_$_PROTOCOL_REFS_MRRelevantRouteDetectorDataSource
+ __OBJC_CLASS_PROTOCOLS_$_MRHeadphonesRouteDetectorDataSource
+ __OBJC_CLASS_RO_$_MRCBProductInfo
+ __OBJC_CLASS_RO_$_MRHeadphonesRouteDetectorDataSource
+ __OBJC_CLASS_RO_$_MROperation
+ __OBJC_CLASS_RO_$_MRRelevantRouteDetector
+ __OBJC_LABEL_PROTOCOL_$_MRRelevantRouteDetectorDataSource
+ __OBJC_METACLASS_RO_$_MRCBProductInfo
+ __OBJC_METACLASS_RO_$_MRHeadphonesRouteDetectorDataSource
+ __OBJC_METACLASS_RO_$_MROperation
+ __OBJC_METACLASS_RO_$_MRRelevantRouteDetector
+ __OBJC_PROTOCOL_$_MRRelevantRouteDetectorDataSource
+ ___32-[MRUserSettings staticWaveform]_block_invoke
+ ___39-[MRRelevantRouteDetector isMonitoring]_block_invoke
+ ___41-[MRRelevantRouteDetector stopMonitoring]_block_invoke
+ ___42-[MRRelevantRouteDetector startMonitoring]_block_invoke
+ ___43-[MRRelevantRouteDetector debugDescription]_block_invoke
+ ___47-[MROperation initWithBlock:completionHandler:]_block_invoke
+ ___48-[MRRelevantRouteDetector relevantRouteDetected]_block_invoke
+ ___51-[MRRelevantRouteDetector _onQueue_startMonitoring]_block_invoke
+ ___51-[MRRelevantRouteDetector _onQueue_startMonitoring]_block_invoke_2
+ ___52-[MRUserSettings verbosePlaybackQueueRequestLogging]_block_invoke
+ ___57-[MRRelevantRouteDetector _onQueue_reevaluateWithReason:]_block_invoke
+ ___58-[MRPlaybackSessionMigrateRequest finalizeWithCompletion:]_block_invoke
+ ___65-[MRPlaybackSessionMigrateRequest _finalizeRequestWithAnalytics:]_block_invoke
+ ___66-[MRRelevantRouteDetector _onQueue_relevantRouteCurrentlyDetected]_block_invoke
+ ___66-[MRRelevantRouteDetector _onQueue_relevantRouteCurrentlyDetected]_block_invoke_2
+ ___67-[MRPlaybackSessionMigrateRequest _gatherMPPMetricsWithCompletion:]_block_invoke
+ ___68-[MRRelevantRouteDetector _handleEndpointDidDisconnectNotification:]_block_invoke
+ ___68-[MRRelevantRouteDetector _onQueue_addRelevantEndpoints:withReason:]_block_invoke
+ ___69-[MRRelevantRouteDetector _handleOutputDevicesDidChangeNotification:]_block_invoke
+ ___72-[MRNowPlayingOriginClientManager playbackQueueDataSourceOperationQueue]_block_invoke
+ ___97-[MRNowPlayingPlayerClientCallbacks registerNowPlayingInfoBackedPlaybackQueueDataSourceCallbacks]_block_invoke
+ ___MRContentItemSetTransitionInfo_block_invoke
+ ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke.125
+ ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke.125.cold.1
+ ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke.126
+ ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke.132
+ ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke.138
+ ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke.cold.1
+ ___MREnqueueAndHandlePlaybackQueueRequest_block_invoke_2.142
+ ___MRHandlePlaybackQueueRequest_block_invoke.113
+ ___MRMediaRemotePlaybackSessionIsMigrationPossibleForPlayer_block_invoke_2
+ ___MRPSMDetermineRecipe_block_invoke.257
+ ___MRPSMDetermineRecipe_block_invoke.263
+ ___MRPSMDetermineRecipe_block_invoke_2.259
+ ___MRPSMPerformLegacyMigration_block_invoke.130
+ ___MRPSMPerformLegacyMigration_block_invoke.134
+ ___MRPSMPerformLegacyMigration_block_invoke.137
+ ___MRPSMPerformLegacyMigration_block_invoke.144
+ ___MRPSMPerformLegacyMigration_block_invoke.154
+ ___MRPSMPerformLegacyMigration_block_invoke.162
+ ___MRPSMPerformLegacyMigration_block_invoke.165
+ ___MRPSMPerformLegacyMigration_block_invoke.168
+ ___MRPSMPerformLegacyMigration_block_invoke.171
+ ___MRPSMPerformLegacyMigration_block_invoke.175
+ ___MRPSMPerformLegacyMigration_block_invoke.185
+ ___MRPSMPerformLegacyMigration_block_invoke.193
+ ___MRPSMPerformLegacyMigration_block_invoke.205
+ ___MRPSMPerformLegacyMigration_block_invoke.213
+ ___MRPSMPerformLegacyMigration_block_invoke_2.131
+ ___MRPSMPerformLegacyMigration_block_invoke_2.138
+ ___MRPSMPerformLegacyMigration_block_invoke_2.145
+ ___MRPSMPerformLegacyMigration_block_invoke_2.155
+ ___MRPSMPerformLegacyMigration_block_invoke_2.163
+ ___MRPSMPerformLegacyMigration_block_invoke_2.176
+ ___MRPSMPerformLegacyMigration_block_invoke_2.189
+ ___MRPSMPerformLegacyMigration_block_invoke_2.201
+ ___MRPSMPerformLegacyMigration_block_invoke_2.210
+ ___MRPSMPerformLegacyMigration_block_invoke_2.210.cold.1
+ ___MRPSMPerformLegacyMigration_block_invoke_2.217
+ ___MRPSMPerformLegacyMigration_block_invoke_3.149
+ ___MRPSMPerformLegacyMigration_block_invoke_3.160
+ ___MRPSMPerformLegacyMigration_block_invoke_3.180
+ ___MRPSMPerformLegacyMigration_block_invoke_3.218
+ ___MRPSMPerformLegacyMigration_block_invoke_4.150
+ ___MRPSMPerformLegacyMigration_block_invoke_4.181
+ ___MRPSMPerformLegacyMigration_block_invoke_4.219
+ ___MRPSMPerformLegacyMigration_block_invoke_5.151
+ ___MRPSMPerformLegacyMigration_block_invoke_5.182
+ ___MRPSMPerformOneShotMigration_block_invoke.104
+ ___MRPSMPerformOneShotMigration_block_invoke.112
+ ___MRPSMPerformOneShotMigration_block_invoke.91
+ ___MRPSMPerformOneShotMigration_block_invoke_2.101
+ ___MRPSMPerformOneShotMigration_block_invoke_2.108
+ ___MRPSMPerformOneShotMigration_block_invoke_2.92
+ ____MREnqueueAndHandlePlaybackQueueRequest_block_invoke
+ ____MREnqueueAndHandlePlaybackQueueRequest_block_invoke_2
+ ___block_descriptor_40_e8_32bs_e21_v16?0"MROperation"8l
+ ___block_descriptor_40_e8_32s_e21_v16?0"MROperation"8l
+ ___block_descriptor_48_e8_32bs40r_e5_v8?0l
+ ___block_descriptor_48_e8_32s40bs_e56_v32?0"MRPlayerPath"8"MRPlayerPath"16"_MRPSMRecipe"24l
+ ___block_descriptor_48_e8_32s40s_e19_"NSDictionary"8?0l
+ ___block_descriptor_52_e8_32s40bs_e57_v24?0"MRPlaybackSessionMigratePostMessage"8"NSError"16l
+ ___block_descriptor_56_e8_32s40s48bs_e54_v24?0"MRPlaybackSessionResponseMessage"8"NSError"16l
+ ___block_descriptor_72_e8_32s40s48s56s64bs_e21_v16?0"MROperation"8l
+ ___block_descriptor_72_e8_32s40s48s56s64bs_e37_v24?0"MRPlaybackQueue"8"NSError"16l
+ __block_literal_global.258
+ __block_literal_global.262
+ __block_literal_global.312
+ __block_literal_global.385
+ _objc_msgSend$_isEndpointRelevant:
+ _objc_msgSend$_isOutputDeviceRelevant:
+ _objc_msgSend$_onQueue_addRelevantEndpoints:withReason:
+ _objc_msgSend$_onQueue_reevaluateWithReason:
+ _objc_msgSend$_onQueue_relevantRouteCurrentlyDetected
+ _objc_msgSend$_onQueue_startMonitoring
+ _objc_msgSend$_registerForNotificationsForEndpoint:
+ _objc_msgSend$_stopMonitoring
+ _objc_msgSend$_unregisterForNotificationsForEndpoint:
+ _objc_msgSend$addOperation:
+ _objc_msgSend$belongsToLocalCluster
+ _objc_msgSend$cbProductIDFromModelID:
+ _objc_msgSend$completionHandler
+ _objc_msgSend$executionDuration
+ _objc_msgSend$finalizeWithCompletion:
+ _objc_msgSend$hasPlaceholderName
+ _objc_msgSend$hasTransitionInfoData
+ _objc_msgSend$initWithBlock:completionHandler:
+ _objc_msgSend$initWithIdentifier:type:
+ _objc_msgSend$isAirPodsDeviceWithModelID:
+ _objc_msgSend$isAirPodsMaxDeviceWithModelID:
+ _objc_msgSend$isAirpodsMaxDevice
+ _objc_msgSend$isCancelled
+ _objc_msgSend$isMonitoring
+ _objc_msgSend$isPreflight
+ _objc_msgSend$isW3DeviceWithModelID:
+ _objc_msgSend$maxConcurrentOperationCount
+ _objc_msgSend$operationBlock
+ _objc_msgSend$operationCount
+ _objc_msgSend$playbackQueueDataSourceOperationQueue
+ _objc_msgSend$relevantEndpoints
+ _objc_msgSend$relevantRouteDetected
+ _objc_msgSend$relevantRouteDetector:didDetectRelevantRoute:
+ _objc_msgSend$relevantRouteDetector:isEndpointRelevant:
+ _objc_msgSend$relevantRouteDetector:isOutputDeviceRelevant:
+ _objc_msgSend$setIsPreflight:
+ _objc_msgSend$setTransitionInfo:
+ _objc_msgSend$setTransitionInfoData:
+ _objc_msgSend$staticWaveform
+ _objc_msgSend$totalDuration
+ _objc_msgSend$transitionInfo
+ _objc_msgSend$transitionInfoData
+ _objc_msgSend$verbosePlaybackQueueRequestLogging
+ _objc_msgSend$waitDuration
+ playbackQueueDataSourceOperationQueue.onceToken
+ playbackQueueDataSourceOperationQueue.operationQueue
+ registerNowPlayingInfoBackedPlaybackQueueDataSourceCallbacks.onceToken
+ registerNowPlayingInfoBackedPlaybackQueueDataSourceCallbacks.queue
+ staticWaveform.__once
+ staticWaveform.__static
+ verbosePlaybackQueueRequestLogging.__once
+ verbosePlaybackQueueRequestLogging.__should
- -[MRAVOutputDevice isB298Device]
- -[MRAVOutputDevice isB515CDevice]
- -[MRAVOutputDevice isB515Device]
- -[MRAVOutputDevice isB688Device]
- -[MRAVOutputDevice isB698CDevice]
- -[MRAVOutputDevice isB698Device]
- -[MRAVOutputDevice isB735Device]
- -[MRAVOutputDevice isB768Device]
- -[MRPlaybackSessionMigrateRequest finalize]
- -[MRPlaybackSessionMigrateRequest finalize].cold.1
- -[MRPlaybackSessionMigrateRequest finalize].cold.2
- GCC_except_table123
- GCC_except_table125
- GCC_except_table252
- GCC_except_table283
- GCC_except_table368
- GCC_except_table45
- GCC_except_table79
- _MRAVOutputDeviceB188ModelID
- _MRAVOutputDeviceB282ModelID
- _MRAVOutputDeviceB288ModelID
- _MRAVOutputDeviceB298ModelID
- _MRAVOutputDeviceB312ModelID
- _MRAVOutputDeviceB352ModelID
- _MRAVOutputDeviceB364ModelID
- _MRAVOutputDeviceB372ModelID
- _MRAVOutputDeviceB419ModelID
- _MRAVOutputDeviceB443ModelID
- _MRAVOutputDeviceB444ModelID
- _MRAVOutputDeviceB494ModelID
- _MRAVOutputDeviceB498ModelID
- _MRAVOutputDeviceB507ModelID
- _MRAVOutputDeviceB515CModelID
- _MRAVOutputDeviceB515ModelID
- _MRAVOutputDeviceB607ModelID
- _MRAVOutputDeviceB688ModelID
- _MRAVOutputDeviceB698CModelID
- _MRAVOutputDeviceB698ModelID
- _MRAVOutputDeviceB735EModelID
- _MRAVOutputDeviceB735MModelID
- _MRAVOutputDeviceB768CHEModelID
- _MRAVOutputDeviceB768CHMModelID
- _MRAVOutputDeviceB768EModelID
- _MRAVOutputDeviceB768MModelID
- _MRHandlePlaybackQueueRequest.cold.5
- __111-[MRNowPlayingOriginClientManager handleActiveSystemEndpointOutputDeviceUIDForType:requestID:queue:completion:]_block_invoke.53
- __111-[MRNowPlayingOriginClientManager handleActiveSystemEndpointOutputDeviceUIDForType:requestID:queue:completion:]_block_invoke.56
- __131-[MRNowPlayingOriginClientManager _resolveActiveSystemEndpointWithType:requestName:requestType:requestID:timeout:queue:completion:]_block_invoke.109
- __131-[MRNowPlayingOriginClientManager _resolveActiveSystemEndpointWithType:requestName:requestType:requestID:timeout:queue:completion:]_block_invoke.88
- __131-[MRNowPlayingOriginClientManager _resolveActiveSystemEndpointWithType:requestName:requestType:requestID:timeout:queue:completion:]_block_invoke.88.cold.1
- __32-[MRAVOutputDevice containsUID:]_block_invoke.251
- __96-[MRNowPlayingOriginClientManager resolveActiveSystemEndpointWithType:timeout:queue:completion:]_block_invoke.73
- __96-[MRNowPlayingOriginClientManager resolveActiveSystemEndpointWithType:timeout:queue:completion:]_block_invoke.75
- __MRAnalyticsSendEvent_block_invoke.383
- __MRAnalyticsSendEvent_block_invoke.384
- ___43-[MRPlaybackSessionMigrateRequest finalize]_block_invoke
- ___MRHandlePlaybackQueueRequest_block_invoke.102
- ___MRHandlePlaybackQueueRequest_block_invoke.99
- ___MRPSMDetermineRecipe_block_invoke.262
- ___MRPSMDetermineRecipe_block_invoke.268
- ___MRPSMDetermineRecipe_block_invoke_2.264
- ___MRPSMPerformLegacyMigration_block_invoke.135
- ___MRPSMPerformLegacyMigration_block_invoke.139
- ___MRPSMPerformLegacyMigration_block_invoke.142
- ___MRPSMPerformLegacyMigration_block_invoke.149
- ___MRPSMPerformLegacyMigration_block_invoke.159
- ___MRPSMPerformLegacyMigration_block_invoke.167
- ___MRPSMPerformLegacyMigration_block_invoke.170
- ___MRPSMPerformLegacyMigration_block_invoke.173
- ___MRPSMPerformLegacyMigration_block_invoke.176
- ___MRPSMPerformLegacyMigration_block_invoke.180
- ___MRPSMPerformLegacyMigration_block_invoke.190
- ___MRPSMPerformLegacyMigration_block_invoke.198
- ___MRPSMPerformLegacyMigration_block_invoke.210
- ___MRPSMPerformLegacyMigration_block_invoke.218
- ___MRPSMPerformLegacyMigration_block_invoke_2.136
- ___MRPSMPerformLegacyMigration_block_invoke_2.143
- ___MRPSMPerformLegacyMigration_block_invoke_2.150
- ___MRPSMPerformLegacyMigration_block_invoke_2.160
- ___MRPSMPerformLegacyMigration_block_invoke_2.168
- ___MRPSMPerformLegacyMigration_block_invoke_2.181
- ___MRPSMPerformLegacyMigration_block_invoke_2.194
- ___MRPSMPerformLegacyMigration_block_invoke_2.206
- ___MRPSMPerformLegacyMigration_block_invoke_2.215
- ___MRPSMPerformLegacyMigration_block_invoke_2.215.cold.1
- ___MRPSMPerformLegacyMigration_block_invoke_2.222
- ___MRPSMPerformLegacyMigration_block_invoke_3.154
- ___MRPSMPerformLegacyMigration_block_invoke_3.165
- ___MRPSMPerformLegacyMigration_block_invoke_3.185
- ___MRPSMPerformLegacyMigration_block_invoke_3.223
- ___MRPSMPerformLegacyMigration_block_invoke_4.155
- ___MRPSMPerformLegacyMigration_block_invoke_4.186
- ___MRPSMPerformLegacyMigration_block_invoke_4.224
- ___MRPSMPerformLegacyMigration_block_invoke_5.156
- ___MRPSMPerformLegacyMigration_block_invoke_5.187
- ___MRPSMPerformOneShotMigration_block_invoke.101
- ___MRPSMPerformOneShotMigration_block_invoke.109
- ___MRPSMPerformOneShotMigration_block_invoke.117
- ___MRPSMPerformOneShotMigration_block_invoke_2.105
- ___MRPSMPerformOneShotMigration_block_invoke_2.118
- ___MRPSMPerformOneShotMigration_block_invoke_2.98
- ___block_descriptor_40_e8_32bs_e56_v32?0"MRPlayerPath"8"MRPlayerPath"16"_MRPSMRecipe"24l
- __block_literal_global.254
- __block_literal_global.260
- __block_literal_global.309
- __block_literal_global.379
- _objc_msgSend$finalize
- _objc_msgSend$isB298Device
- _objc_msgSend$isB515CDevice
- _objc_msgSend$isB515Device
- _objc_msgSend$isB688Device
- _objc_msgSend$isB698CDevice
- _objc_msgSend$isB698Device

```

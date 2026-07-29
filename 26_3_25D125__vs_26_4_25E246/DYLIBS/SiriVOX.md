## SiriVOX

> `/System/Library/PrivateFrameworks/SiriVOX.framework/Versions/A/SiriVOX`

```diff

-3500.16.1.0.0
-  __TEXT.__text: 0x89bf0
+3520.28.1.0.0
+  __TEXT.__text: 0x8c038
   __TEXT.__auth_stubs: 0x7c0
-  __TEXT.__objc_methlist: 0x7ff8
-  __TEXT.__const: 0x9c
-  __TEXT.__gcc_except_tab: 0x7b0
-  __TEXT.__cstring: 0x1067c
-  __TEXT.__oslogstring: 0x7394
+  __TEXT.__objc_methlist: 0x8198
+  __TEXT.__const: 0xb4
+  __TEXT.__constg_swiftt: 0x28
+  __TEXT.__swift5_typeref: 0x6
+  __TEXT.__swift5_fieldmd: 0x10
+  __TEXT.__swift5_types: 0x4
+  __TEXT.__gcc_except_tab: 0x798
+  __TEXT.__cstring: 0x10a98
+  __TEXT.__oslogstring: 0x7647
   __TEXT.__dlopen_cstrs: 0xda
-  __TEXT.__unwind_info: 0x2228
-  __TEXT.__objc_classname: 0x2134
-  __TEXT.__objc_methname: 0x10d05
-  __TEXT.__objc_methtype: 0x5274
-  __TEXT.__objc_stubs: 0xba40
-  __DATA_CONST.__got: 0x6a0
-  __DATA_CONST.__const: 0xf10
-  __DATA_CONST.__objc_classlist: 0x600
+  __TEXT.__unwind_info: 0x22a0
+  __TEXT.__objc_classname: 0x21bd
+  __TEXT.__objc_methname: 0x1133f
+  __TEXT.__objc_methtype: 0x5300
+  __TEXT.__objc_stubs: 0xbd20
+  __DATA_CONST.__got: 0x6b8
+  __DATA_CONST.__const: 0xf50
+  __DATA_CONST.__objc_classlist: 0x620
   __DATA_CONST.__objc_catlist: 0x48
-  __DATA_CONST.__objc_protolist: 0x298
+  __DATA_CONST.__objc_protolist: 0x2a8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3738
+  __DATA_CONST.__objc_selrefs: 0x3820
   __DATA_CONST.__objc_protorefs: 0x48
-  __DATA_CONST.__objc_superrefs: 0x450
-  __DATA_CONST.__objc_arraydata: 0x940
+  __DATA_CONST.__objc_superrefs: 0x468
+  __DATA_CONST.__objc_arraydata: 0x960
   __AUTH_CONST.__auth_got: 0x3f0
-  __AUTH_CONST.__const: 0x29c0
-  __AUTH_CONST.__cfstring: 0x5cc0
-  __AUTH_CONST.__objc_const: 0x12080
+  __AUTH_CONST.__const: 0x2970
+  __AUTH_CONST.__cfstring: 0x5d60
+  __AUTH_CONST.__objc_const: 0x125d0
   __AUTH_CONST.__objc_arrayobj: 0x78
-  __AUTH_CONST.__objc_intobj: 0xdf8
+  __AUTH_CONST.__objc_intobj: 0xe28
   __AUTH_CONST.__objc_dictobj: 0x348
-  __AUTH.__objc_data: 0x3c00
+  __AUTH.__objc_data: 0x3d40
   __AUTH.__data: 0x8
-  __DATA.__objc_ivar: 0xbb0
-  __DATA.__data: 0x1f28
+  __DATA.__objc_ivar: 0xbf8
+  __DATA.__data: 0x1fe8
   __DATA.__bss: 0x238
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/PrivateFrameworks/SiriAnalytics.framework/Versions/A/SiriAnalytics
   - /System/Library/PrivateFrameworks/SiriCore.framework/Versions/A/SiriCore
   - /System/Library/PrivateFrameworks/SiriCrossDeviceArbitration.framework/Versions/A/SiriCrossDeviceArbitration
+  - /System/Library/PrivateFrameworks/SiriDeviceSelection.framework/Versions/A/SiriDeviceSelection
   - /System/Library/PrivateFrameworks/SiriInstrumentation.framework/Versions/A/SiriInstrumentation
   - /System/Library/PrivateFrameworks/SiriTTSService.framework/Versions/A/SiriTTSService
   - /System/Library/PrivateFrameworks/SiriUIFoundation.framework/Versions/A/SiriUIFoundation

   - /System/Library/PrivateFrameworks/UserActivity.framework/Versions/A/UserActivity
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 81DE1720-0FC0-398A-AA02-3615FFF76E1E
-  Functions: 2945
-  Symbols:   7823
+  - /usr/lib/swift/libswiftCore.dylib
+  - /usr/lib/swift/libswiftCoreFoundation.dylib
+  - /usr/lib/swift/libswiftDispatch.dylib
+  - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftXPC.dylib
+  - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswiftos.dylib
+  UUID: 33D829F1-BF59-35C3-BEE0-F7D8C735ACE1
+  Functions: 2974
+  Symbols:   7949
   CStrings:  0
 
Symbols:
+ -[SVXAFConnectionManager .cxx_destruct]
+ -[SVXAFConnectionManager _createClientConfiguration:storeDemo:preferences:]
+ -[SVXAFConnectionManager connectionDelegate]
+ -[SVXAFConnectionManager getConnection:]
+ -[SVXAFConnectionManager initWithPerformer:instanceContext:preferences:]
+ -[SVXAFConnectionManager invalidateConnection]
+ -[SVXAFConnectionManager setConnectionDelegate:]
+ -[SVXAFConnectionManager updateClientConfigurationWithContext:storeDemo:createIfAbsent:]
+ -[SVXAceViewHandler firstTimestamp]
+ -[SVXAceViewHandler setFirstTimestamp:]
+ -[SVXAceViewHandler setTaskTrackers:]
+ -[SVXAceViewHandler taskTrackers]
+ -[SVXMyriadDeviceManager managingHostDevice]
+ -[SVXRequestPrewarmer .cxx_destruct]
+ -[SVXRequestPrewarmer _preheatWithStyle:]
+ -[SVXRequestPrewarmer initWithConnectionManager:speechSynthesizer:idleTimer:performer:]
+ -[SVXRequestPrewarmer preheatWithStyle:]
+ -[SVXRequestPrewarmer prewarmWithContext:completion:]
+ -[SVXServiceCommandResult convertToResponseForCommand:]
+ -[SVXSession allTimersIdle]
+ -[SVXSession connectionManager]
+ -[SVXSession handleShouldSpeak:]
+ -[SVXSession initWithPerformer:serviceCommandHandler:powerLevelManager:speechSynthesizer:connectionManager:requestPrewarmer:instanceContext:preferences:analytics:delegate:]
+ -[SVXSession requestPrewarmer]
+ -[SVXSessionFactory createWithPerformer:serviceCommandHandler:powerLevelManager:speechSynthesizer:connectionManager:requestPrewarmer:instanceContext:preferences:analytics:delegate:]
+ -[SVXSessionIdleAssertion initWithTimestamp:sessionTimer:]
+ -[SVXSessionIdleAssertion sessionTimer]
+ -[SVXSessionIdleTimer .cxx_destruct]
+ -[SVXSessionIdleTimer _handleSessionIdleTimerFireEventWithAssertion:timerInterval:]
+ -[SVXSessionIdleTimer _sessionIdleFiredWithAssertion:]
+ -[SVXSessionIdleTimer delegate]
+ -[SVXSessionIdleTimer init]
+ -[SVXSessionIdleTimer setDelegate:]
+ -[SVXSessionIdleTimer startSessionIdleTimerWithTimeInterval:]
+ -[SVXSessionIdleTimer stopSessionIdleTimer]
+ -[SVXSessionManager _sendActivationTriggerToDeviceSelection:]
+ -[SVXSpeechSynthesizer _handleDidFinishStreamingWithSpeechRequest:success:error:]
+ -[SVXSpeechSynthesizer _handleDidGenerateAudioChunkData:forSynthesisRequest:]
+ -[SVXSpeechSynthesizer _handleDidReceiveSpeechWordTimingInfoArray:forSynthesisRequest:]
+ -[SVXSpeechSynthesizer _withSpeechRequest:didGenerateAudioChunk:]
+ -[SVXSpeechSynthesizer _withSpeechRequest:didReceiveTimingInfo:]
+ -[SVXSpeechSynthesizer _withSynthesisRequest:didGenerateAudioChunk:]
+ -[SVXSpeechSynthesizer _withSynthesisRequest:didReceiveTimingInfo:]
+ -[SVXSpeechSynthesizer didFinishStreamingRequest:successfully:withError:]
+ GCC_except_table1092
+ GCC_except_table1107
+ GCC_except_table1163
+ GCC_except_table120
+ GCC_except_table1434
+ GCC_except_table1591
+ GCC_except_table1599
+ GCC_except_table1600
+ GCC_except_table1730
+ GCC_except_table1732
+ GCC_except_table1733
+ GCC_except_table1838
+ GCC_except_table2179
+ GCC_except_table2196
+ GCC_except_table2197
+ GCC_except_table2316
+ GCC_except_table2318
+ GCC_except_table2321
+ GCC_except_table2624
+ GCC_except_table2780
+ GCC_except_table2855
+ GCC_except_table2892
+ GCC_except_table2895
+ GCC_except_table2901
+ GCC_except_table2904
+ GCC_except_table337
+ GCC_except_table477
+ GCC_except_table494
+ GCC_except_table506
+ GCC_except_table718
+ OBJC_IVAR_$_SVXAFConnectionManager._connection
+ OBJC_IVAR_$_SVXAFConnectionManager._connectionDelegate
+ OBJC_IVAR_$_SVXAFConnectionManager._connectionFactory
+ OBJC_IVAR_$_SVXAFConnectionManager._deviceSetupContext
+ OBJC_IVAR_$_SVXAFConnectionManager._instanceContext
+ OBJC_IVAR_$_SVXAFConnectionManager._performer
+ OBJC_IVAR_$_SVXAFConnectionManager._preferences
+ OBJC_IVAR_$_SVXAFConnectionManager._soundUtils
+ OBJC_IVAR_$_SVXAceViewHandler._firstTimestamp
+ OBJC_IVAR_$_SVXAceViewHandler._taskTrackers
+ OBJC_IVAR_$_SVXRequestPrewarmer._connectionManager
+ OBJC_IVAR_$_SVXRequestPrewarmer._idleTimer
+ OBJC_IVAR_$_SVXRequestPrewarmer._performer
+ OBJC_IVAR_$_SVXRequestPrewarmer._speechSynthesizer
+ OBJC_IVAR_$_SVXSession._connectionManager
+ OBJC_IVAR_$_SVXSession._idleTimer
+ OBJC_IVAR_$_SVXSession._requestPrewarmer
+ OBJC_IVAR_$_SVXSessionIdleAssertion._sessionTimer
+ OBJC_IVAR_$_SVXSessionIdleTimer._delegate
+ OBJC_IVAR_$_SVXSessionIdleTimer._performer
+ OBJC_IVAR_$_SVXSessionIdleTimer._sessionIdleAssertions
+ OBJC_IVAR_$_SVXSessionManager._sessionFactory
+ TapToRadarKitLibraryCore.frameworkLibrary.8117
+ _AFDeviceSupportsDeviceSelection
+ _OBJC_CLASS_$_DeviceSelectionSignalDonation
+ _OBJC_CLASS_$_DeviceSelectionTriggerContext
+ _OBJC_CLASS_$_DeviceSelectionTriggerSource
+ _OBJC_CLASS_$_OS_os_log
+ _OBJC_CLASS_$_SVXAFConnectionManager
+ _OBJC_CLASS_$_SVXRequestPrewarmer
+ _OBJC_CLASS_$_SVXSessionFactory
+ _OBJC_CLASS_$_SVXSessionIdleTimer
+ _OBJC_METACLASS_$_SVXAFConnectionManager
+ _OBJC_METACLASS_$_SVXRequestPrewarmer
+ _OBJC_METACLASS_$_SVXSessionFactory
+ _OBJC_METACLASS_$_SVXSessionIdleTimer
+ __156-[SVXSession _startSpeechSynthesisRequest:languageCode:voiceName:gender:introductionSoundID:conclusionSoundID:taskTracker:postActivationHandler:completion:]_block_invoke.174
+ __156-[SVXSession _startSpeechSynthesisRequest:languageCode:voiceName:gender:introductionSoundID:conclusionSoundID:taskTracker:postActivationHandler:completion:]_block_invoke.182
+ __156-[SVXSession _startSpeechSynthesisRequest:languageCode:voiceName:gender:introductionSoundID:conclusionSoundID:taskTracker:postActivationHandler:completion:]_block_invoke_2.175
+ __156-[SVXSession _startSpeechSynthesisRequest:languageCode:voiceName:gender:introductionSoundID:conclusionSoundID:taskTracker:postActivationHandler:completion:]_block_invoke_3.176
+ __156-[SVXSession _startSpeechSynthesisRequest:languageCode:voiceName:gender:introductionSoundID:conclusionSoundID:taskTracker:postActivationHandler:completion:]_block_invoke_4.177
+ __181-[SVXSession activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:completion:]_block_invoke.58
+ __194-[SVXSession _activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:taskTracker:completion:]_block_invoke.136
+ __194-[SVXSession _activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:taskTracker:completion:]_block_invoke.140
+ __194-[SVXSession _activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:taskTracker:completion:]_block_invoke.148
+ __194-[SVXSession _activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:taskTracker:completion:]_block_invoke.152
+ __194-[SVXSession _activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:taskTracker:completion:]_block_invoke.153
+ __194-[SVXSession _activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:taskTracker:completion:]_block_invoke.156
+ __194-[SVXSession _activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:taskTracker:completion:]_block_invoke_2.157
+ __194-[SVXSession _activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:taskTracker:completion:]_block_invoke_2.167
+ __37-[SVXSession _resignActiveForReason:]_block_invoke.223
+ __37-[SVXSession _resignActiveForReason:]_block_invoke.226
+ __37-[SVXSession _resignActiveForReason:]_block_invoke.227
+ __37-[SVXSession _resignActiveForReason:]_block_invoke.231
+ __37-[SVXSession _resignActiveForReason:]_block_invoke.232
+ __37-[SVXSession _resignActiveForReason:]_block_invoke.233
+ __37-[SVXSession _resignActiveForReason:]_block_invoke.237
+ __38-[SVXSpeechSynthesizer _startContext:]_block_invoke.76
+ __38-[SVXSpeechSynthesizer _startContext:]_block_invoke.81
+ __43-[SVXSession _checkIsActiveWithCompletion:]_block_invoke.215
+ __43-[SVXSession _checkIsActiveWithCompletion:]_block_invoke.217
+ __43-[SVXSessionManager _processNextOperations]_block_invoke.76
+ __43-[SVXSessionManager _processNextOperations]_block_invoke.80
+ __43-[SVXSessionManager _processNextOperations]_block_invoke.86
+ __43-[SVXSessionManager _processNextOperations]_block_invoke.87
+ __45-[SVXSessionManager queue:didEnqueueObjects:]_block_invoke.72
+ __47-[SVXSession deactivateWithContext:completion:]_block_invoke.65
+ __47-[SVXSpeechSynthesizer _processPendingContexts]_block_invoke.73
+ __51-[SVXSession _presentError:taskTracker:completion:]_block_invoke.335
+ __51-[SVXSession _presentError:taskTracker:completion:]_block_invoke.338
+ __51-[SVXSession _presentError:taskTracker:completion:]_block_invoke.342
+ __52-[SVXSessionManager activateWithContext:completion:]_block_invoke.67
+ __52-[SVXSessionManager activateWithContext:completion:]_block_invoke.70
+ __54-[SVXSession acquireAudioSessionForReason:completion:]_block_invoke.95
+ __54-[SVXSession acquireAudioSessionForReason:completion:]_block_invoke.96
+ __54-[SVXSession acquireAudioSessionForReason:completion:]_block_invoke.98
+ __56-[SVXSpeechSynthesizer _cancelPendingContextsAtIndexes:]_block_invoke.115
+ __56-[SVXSpeechSynthesizer _cancelPendingContextsAtIndexes:]_block_invoke.117
+ __57-[SVXSessionManager _fetchStereoPairStateWithCompletion:]_block_invoke.106
+ __57-[SVXSessionManager _fetchStereoPartnerLastMyriadWinDate]_block_invoke.104
+ __59-[SVXSession _getAlarmAndTimerFiringContextWithCompletion:]_block_invoke.207
+ __60-[SVXSpeechSynthesizer _startSpeechRequestForContext:error:]_block_invoke.100
+ __60-[SVXSpeechSynthesizer _startSpeechRequestForContext:error:]_block_invoke.104
+ __60-[SVXSpeechSynthesizer _startSpeechRequestForContext:error:]_block_invoke.105
+ __60-[SVXSpeechSynthesizer _startSpeechRequestForContext:error:]_block_invoke.108
+ __60-[SVXSpeechSynthesizer _startSpeechRequestForContext:error:]_block_invoke.109
+ __60-[SVXSpeechSynthesizer _startSpeechRequestForContext:error:]_block_invoke.96
+ __62-[SVXSession _forceAudioSessionInactiveWithReason:completion:]_block_invoke.196
+ __62-[SVXSession _forceAudioSessionInactiveWithReason:completion:]_block_invoke.197
+ __66-[SVXSessionManager continuousVoiceTriggerDetectedWithCompletion:]_block_invoke.59
+ __68-[SVXSession _forceAudioSessionActiveWithOptions:reason:completion:]_block_invoke.193
+ __71-[SVXAceViewHandler handleAceView:isExpository:taskTracker:completion:]_block_invoke.14
+ __71-[SVXAceViewHandler handleAceView:isExpository:taskTracker:completion:]_block_invoke.16
+ __73-[SVXSpeechSynthesizer _startPresynthesizedAudioRequestForContext:error:]_block_invoke.92
+ __73-[SVXSpeechSynthesizer _startPresynthesizedAudioRequestForContext:error:]_block_invoke.93
+ __74-[SVXSessionManager startWithModuleInstanceProvider:platformDependencies:]_block_invoke.40
+ __74-[SVXSessionManager startWithModuleInstanceProvider:platformDependencies:]_block_invoke.44
+ __74-[SVXSessionManager startWithModuleInstanceProvider:platformDependencies:]_block_invoke_2.45
+ __76-[SVXSession _startActiveAudioSessionRequestForType:taskTracker:completion:]_block_invoke.187
+ __Block_byref_object_copy_.13147
+ __Block_byref_object_copy_.13956
+ __Block_byref_object_copy_.9138
+ __Block_byref_object_dispose_.13148
+ __Block_byref_object_dispose_.13957
+ __Block_byref_object_dispose_.9139
+ __OBJC_$_INSTANCE_METHODS_SVXAFConnectionManager
+ __OBJC_$_INSTANCE_METHODS_SVXRequestPrewarmer
+ __OBJC_$_INSTANCE_METHODS_SVXSessionFactory
+ __OBJC_$_INSTANCE_METHODS_SVXSessionIdleTimer
+ __OBJC_$_INSTANCE_VARIABLES_SVXAFConnectionManager
+ __OBJC_$_INSTANCE_VARIABLES_SVXRequestPrewarmer
+ __OBJC_$_INSTANCE_VARIABLES_SVXSessionIdleTimer
+ __OBJC_$_PROP_LIST_SVXAFConnectionManager
+ __OBJC_$_PROP_LIST_SVXAceViewHandler
+ __OBJC_$_PROP_LIST_SVXSessionIdleTimer
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_SVXAFConnectionDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_SVXSessionIdleTimerDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_SVXAFConnectionDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_SVXSessionIdleTimerDelegate
+ __OBJC_$_PROTOCOL_REFS_SVXAFConnectionDelegate
+ __OBJC_CLASS_RO_$_SVXAFConnectionManager
+ __OBJC_CLASS_RO_$_SVXRequestPrewarmer
+ __OBJC_CLASS_RO_$_SVXSessionFactory
+ __OBJC_CLASS_RO_$_SVXSessionIdleTimer
+ __OBJC_LABEL_PROTOCOL_$_SVXAFConnectionDelegate
+ __OBJC_LABEL_PROTOCOL_$_SVXSessionIdleTimerDelegate
+ __OBJC_METACLASS_RO_$_SVXAFConnectionManager
+ __OBJC_METACLASS_RO_$_SVXRequestPrewarmer
+ __OBJC_METACLASS_RO_$_SVXSessionFactory
+ __OBJC_METACLASS_RO_$_SVXSessionIdleTimer
+ __OBJC_PROTOCOL_$_SVXAFConnectionDelegate
+ __OBJC_PROTOCOL_$_SVXSessionIdleTimerDelegate
+ __TapToRadarKitLibraryCore_block_invoke.8118
+ ___27-[SVXSession allTimersIdle]_block_invoke
+ ___40-[SVXRequestPrewarmer preheatWithStyle:]_block_invoke
+ ___43-[SVXSessionIdleTimer stopSessionIdleTimer]_block_invoke
+ ___53-[SVXRequestPrewarmer prewarmWithContext:completion:]_block_invoke
+ ___55-[SVXSessionManager _handleMyriadForActivationContext:]_block_invoke
+ ___61-[SVXSessionIdleTimer startSessionIdleTimerWithTimeInterval:]_block_invoke
+ ___61-[SVXSessionManager _sendActivationTriggerToDeviceSelection:]_block_invoke
+ ___64-[SVXSpeechSynthesizer _withSpeechRequest:didReceiveTimingInfo:]_block_invoke
+ ___65-[SVXSpeechSynthesizer _withSpeechRequest:didGenerateAudioChunk:]_block_invoke
+ ___67-[SVXSpeechSynthesizer _withSynthesisRequest:didReceiveTimingInfo:]_block_invoke
+ ___68-[SVXSpeechSynthesizer _withSynthesisRequest:didGenerateAudioChunk:]_block_invoke
+ ___73-[SVXSpeechSynthesizer didFinishStreamingRequest:successfully:withError:]_block_invoke
+ ___75-[SVXAFConnectionManager _createClientConfiguration:storeDemo:preferences:]_block_invoke
+ ___88-[SVXAFConnectionManager updateClientConfigurationWithContext:storeDemo:createIfAbsent:]_block_invoke
+ ___swift_reflection_version
+ __block_literal_global.1086
+ __block_literal_global.11086
+ __block_literal_global.1115
+ __block_literal_global.11716
+ __block_literal_global.11785
+ __block_literal_global.11846
+ __block_literal_global.12473
+ __block_literal_global.12692
+ __block_literal_global.12865
+ __block_literal_global.12897
+ __block_literal_global.13421
+ __block_literal_global.1836
+ __block_literal_global.1935
+ __block_literal_global.202
+ __block_literal_global.205
+ __block_literal_global.2216
+ __block_literal_global.2429
+ __block_literal_global.257
+ __block_literal_global.26.4987
+ __block_literal_global.2790
+ __block_literal_global.2961
+ __block_literal_global.3052
+ __block_literal_global.31.6295
+ __block_literal_global.379
+ __block_literal_global.3940
+ __block_literal_global.4402
+ __block_literal_global.4933
+ __block_literal_global.5003
+ __block_literal_global.5078
+ __block_literal_global.5416
+ __block_literal_global.5529
+ __block_literal_global.5785
+ __block_literal_global.624
+ __block_literal_global.6303
+ __block_literal_global.6539
+ __block_literal_global.6771
+ __block_literal_global.7074
+ __block_literal_global.75.13381
+ __block_literal_global.816
+ __block_literal_global.820
+ __block_literal_global.8276
+ __block_literal_global.8563
+ __block_literal_global.8653
+ __block_literal_global.9111
+ __block_literal_global.9335
+ __block_literal_global.9422
+ __block_literal_global.9637
+ __block_literal_global.9801
+ __block_literal_global.9994
+ __swift_FORCE_LOAD_$_swiftCoreFoundation
+ __swift_FORCE_LOAD_$_swiftCoreFoundation_$_SiriVOX
+ __swift_FORCE_LOAD_$_swiftDispatch
+ __swift_FORCE_LOAD_$_swiftDispatch_$_SiriVOX
+ __swift_FORCE_LOAD_$_swiftFoundation
+ __swift_FORCE_LOAD_$_swiftFoundation_$_SiriVOX
+ __swift_FORCE_LOAD_$_swiftIOKit
+ __swift_FORCE_LOAD_$_swiftIOKit_$_SiriVOX
+ __swift_FORCE_LOAD_$_swiftObjectiveC
+ __swift_FORCE_LOAD_$_swiftObjectiveC_$_SiriVOX
+ __swift_FORCE_LOAD_$_swiftXPC
+ __swift_FORCE_LOAD_$_swiftXPC_$_SiriVOX
+ __swift_FORCE_LOAD_$_swift_Builtin_float
+ __swift_FORCE_LOAD_$_swift_Builtin_float_$_SiriVOX
+ __swift_FORCE_LOAD_$_swiftos
+ __swift_FORCE_LOAD_$_swiftos_$_SiriVOX
+ _objc_msgSend$_handleDidFinishStreamingWithSpeechRequest:success:error:
+ _objc_msgSend$_handleDidGenerateAudioChunkData:forSynthesisRequest:
+ _objc_msgSend$_handleDidReceiveSpeechWordTimingInfoArray:forSynthesisRequest:
+ _objc_msgSend$_sendActivationTriggerToDeviceSelection:
+ _objc_msgSend$_withSpeechRequest:didReceiveTimingInfo:
+ _objc_msgSend$_withSynthesisRequest:didGenerateAudioChunk:
+ _objc_msgSend$_withSynthesisRequest:didReceiveTimingInfo:
+ _objc_msgSend$allTimersIdle
+ _objc_msgSend$connectionManager
+ _objc_msgSend$convertToResponseForCommand:
+ _objc_msgSend$createWithPerformer:serviceCommandHandler:powerLevelManager:speechSynthesizer:connectionManager:requestPrewarmer:instanceContext:preferences:analytics:delegate:
+ _objc_msgSend$donateTriggerSource:withCompletion:
+ _objc_msgSend$getConnection:
+ _objc_msgSend$handleShouldSpeak:
+ _objc_msgSend$initWithConnectionManager:speechSynthesizer:idleTimer:performer:
+ _objc_msgSend$initWithIsConnectedToCarPlay:isSiriDisplayed:isSiriSpeaking:
+ _objc_msgSend$initWithPerformer:instanceContext:preferences:
+ _objc_msgSend$initWithPerformer:serviceCommandHandler:powerLevelManager:speechSynthesizer:connectionManager:requestPrewarmer:instanceContext:preferences:analytics:delegate:
+ _objc_msgSend$initWithTimestamp:sessionTimer:
+ _objc_msgSend$initWithTriggerType:context:
+ _objc_msgSend$invalidateConnection
+ _objc_msgSend$isConnectedToCarPlay
+ _objc_msgSend$isMemberOfClass:
+ _objc_msgSend$isSiriDisplayed
+ _objc_msgSend$isSiriSpeaking
+ _objc_msgSend$managingHostDevice
+ _objc_msgSend$requestPrewarmer
+ _objc_msgSend$setConnectionDelegate:
+ _objc_msgSend$startListenerSelectionWithDate:requestSessionId:resultCallback:
+ _objc_msgSend$startSessionIdleTimerWithTimeInterval:
+ _objc_msgSend$stopSessionIdleTimer
+ _objc_msgSend$updateClientConfigurationWithContext:storeDemo:createIfAbsent:
+ _objc_opt_self
+ _swift_getObjCClassMetadata
+ _swift_once
+ _swift_slowAlloc
+ _symbolic _____ 7SiriVOX6LoggerO
+ audit_stringTapToRadarKit.8133
- -[SVXSession _connection:]
- -[SVXSession _createClientConfiguration:storeDemo:preferences:]
- -[SVXSession _handleSessionIdleTimerFireEventWithAssertion:timerInterval:]
- -[SVXSession _handleShouldSpeak:]
- -[SVXSession _invalidateConnection]
- -[SVXSession _preheatWithStyle:]
- -[SVXSession _sessionIdleFiredWithAssertion:]
- -[SVXSession _startSessionIdleTimerWithTimeInterval:]
- -[SVXSession _stopSessionIdleTimer]
- -[SVXSession initWithPerformer:serviceCommandHandler:powerLevelManager:speechSynthesizer:instanceContext:preferences:analytics:delegate:]
- -[SVXSession preheatWithStyle:]
- -[SVXSession prewarmWithContext:completion:]
- -[SVXSessionIdleAssertion initWithTimestamp:session:]
- -[SVXSessionIdleAssertion session]
- -[SVXSpeechSynthesizer withRequest:didGenerateAudioChunk:]
- -[SVXSpeechSynthesizer withRequest:didReceiveTimingInfo:]
- GCC_except_table1072
- GCC_except_table1133
- GCC_except_table119
- GCC_except_table1397
- GCC_except_table1551
- GCC_except_table1559
- GCC_except_table1560
- GCC_except_table1689
- GCC_except_table1691
- GCC_except_table1692
- GCC_except_table1797
- GCC_except_table2130
- GCC_except_table2144
- GCC_except_table2161
- GCC_except_table2162
- GCC_except_table2281
- GCC_except_table2283
- GCC_except_table2286
- GCC_except_table2596
- GCC_except_table2752
- GCC_except_table2827
- GCC_except_table2864
- GCC_except_table2867
- GCC_except_table2873
- GCC_except_table2876
- GCC_except_table342
- GCC_except_table482
- GCC_except_table499
- GCC_except_table511
- GCC_except_table714
- OBJC_IVAR_$_SVXSession._connection
- OBJC_IVAR_$_SVXSession._connectionFactory
- OBJC_IVAR_$_SVXSession._sessionIdleAssertions
- OBJC_IVAR_$_SVXSessionIdleAssertion._session
- TapToRadarKitLibraryCore.frameworkLibrary.7985
- _SVXLocalizationTableDeviceSetup
- _SVXLocalizationTableInterstitials
- __156-[SVXSession _startSpeechSynthesisRequest:languageCode:voiceName:gender:introductionSoundID:conclusionSoundID:taskTracker:postActivationHandler:completion:]_block_invoke.188
- __156-[SVXSession _startSpeechSynthesisRequest:languageCode:voiceName:gender:introductionSoundID:conclusionSoundID:taskTracker:postActivationHandler:completion:]_block_invoke.196
- __156-[SVXSession _startSpeechSynthesisRequest:languageCode:voiceName:gender:introductionSoundID:conclusionSoundID:taskTracker:postActivationHandler:completion:]_block_invoke_2.189
- __156-[SVXSession _startSpeechSynthesisRequest:languageCode:voiceName:gender:introductionSoundID:conclusionSoundID:taskTracker:postActivationHandler:completion:]_block_invoke_3.190
- __156-[SVXSession _startSpeechSynthesisRequest:languageCode:voiceName:gender:introductionSoundID:conclusionSoundID:taskTracker:postActivationHandler:completion:]_block_invoke_4.191
- __181-[SVXSession activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:completion:]_block_invoke.80
- __194-[SVXSession _activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:taskTracker:completion:]_block_invoke.157
- __194-[SVXSession _activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:taskTracker:completion:]_block_invoke.161
- __194-[SVXSession _activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:taskTracker:completion:]_block_invoke.162
- __194-[SVXSession _activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:taskTracker:completion:]_block_invoke.167
- __194-[SVXSession _activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:taskTracker:completion:]_block_invoke.170
- __194-[SVXSession _activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:taskTracker:completion:]_block_invoke.180
- __194-[SVXSession _activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:taskTracker:completion:]_block_invoke_2.171
- __194-[SVXSession _activateWithContext:options:deviceSetupContext:deviceProblemsState:localDeviceContext:speechSynthesisRecord:speechSynthesisState:speechRecordingAlertPolicy:taskTracker:completion:]_block_invoke_2.181
- __37-[SVXSession _resignActiveForReason:]_block_invoke.238
- __37-[SVXSession _resignActiveForReason:]_block_invoke.241
- __37-[SVXSession _resignActiveForReason:]_block_invoke.242
- __37-[SVXSession _resignActiveForReason:]_block_invoke.246
- __37-[SVXSession _resignActiveForReason:]_block_invoke.247
- __37-[SVXSession _resignActiveForReason:]_block_invoke.248
- __37-[SVXSession _resignActiveForReason:]_block_invoke.252
- __38-[SVXSpeechSynthesizer _startContext:]_block_invoke.60
- __38-[SVXSpeechSynthesizer _startContext:]_block_invoke.65
- __43-[SVXSession _checkIsActiveWithCompletion:]_block_invoke.230
- __43-[SVXSession _checkIsActiveWithCompletion:]_block_invoke.232
- __43-[SVXSessionManager _processNextOperations]_block_invoke.68
- __43-[SVXSessionManager _processNextOperations]_block_invoke.72
- __43-[SVXSessionManager _processNextOperations]_block_invoke.78
- __43-[SVXSessionManager _processNextOperations]_block_invoke.79
- __45-[SVXSessionManager queue:didEnqueueObjects:]_block_invoke.66
- __47-[SVXSession deactivateWithContext:completion:]_block_invoke.86
- __47-[SVXSpeechSynthesizer _processPendingContexts]_block_invoke.57
- __51-[SVXSession _presentError:taskTracker:completion:]_block_invoke.350
- __51-[SVXSession _presentError:taskTracker:completion:]_block_invoke.353
- __51-[SVXSession _presentError:taskTracker:completion:]_block_invoke.357
- __52-[SVXSessionManager activateWithContext:completion:]_block_invoke.61
- __52-[SVXSessionManager activateWithContext:completion:]_block_invoke.64
- __54-[SVXSession acquireAudioSessionForReason:completion:]_block_invoke.116
- __54-[SVXSession acquireAudioSessionForReason:completion:]_block_invoke.117
- __54-[SVXSession acquireAudioSessionForReason:completion:]_block_invoke.119
- __56-[SVXSpeechSynthesizer _cancelPendingContextsAtIndexes:]_block_invoke.101
- __56-[SVXSpeechSynthesizer _cancelPendingContextsAtIndexes:]_block_invoke.99
- __57-[SVXSessionManager _fetchStereoPairStateWithCompletion:]_block_invoke.98
- __57-[SVXSessionManager _fetchStereoPartnerLastMyriadWinDate]_block_invoke.96
- __59-[SVXSession _getAlarmAndTimerFiringContextWithCompletion:]_block_invoke.222
- __60-[SVXSpeechSynthesizer _startSpeechRequestForContext:error:]_block_invoke.80
- __60-[SVXSpeechSynthesizer _startSpeechRequestForContext:error:]_block_invoke.84
- __60-[SVXSpeechSynthesizer _startSpeechRequestForContext:error:]_block_invoke.88
- __60-[SVXSpeechSynthesizer _startSpeechRequestForContext:error:]_block_invoke.89
- __60-[SVXSpeechSynthesizer _startSpeechRequestForContext:error:]_block_invoke.92
- __60-[SVXSpeechSynthesizer _startSpeechRequestForContext:error:]_block_invoke.93
- __62-[SVXSession _forceAudioSessionInactiveWithReason:completion:]_block_invoke.211
- __62-[SVXSession _forceAudioSessionInactiveWithReason:completion:]_block_invoke.212
- __63-[SVXServiceCommandHandler handleResult:forCommand:completion:]_block_invoke.26
- __63-[SVXServiceCommandHandler handleResult:forCommand:completion:]_block_invoke.32
- __63-[SVXServiceCommandHandler handleResult:forCommand:completion:]_block_invoke.35
- __68-[SVXSession _forceAudioSessionActiveWithOptions:reason:completion:]_block_invoke.208
- __71-[SVXAceViewHandler handleAceView:isExpository:taskTracker:completion:]_block_invoke.13
- __71-[SVXAceViewHandler handleAceView:isExpository:taskTracker:completion:]_block_invoke.15
- __73-[SVXSpeechSynthesizer _startPresynthesizedAudioRequestForContext:error:]_block_invoke.76
- __73-[SVXSpeechSynthesizer _startPresynthesizedAudioRequestForContext:error:]_block_invoke.77
- __74-[SVXSessionManager startWithModuleInstanceProvider:platformDependencies:]_block_invoke.38
- __74-[SVXSessionManager startWithModuleInstanceProvider:platformDependencies:]_block_invoke.42
- __74-[SVXSessionManager startWithModuleInstanceProvider:platformDependencies:]_block_invoke_2.43
- __76-[SVXSession _startActiveAudioSessionRequestForType:taskTracker:completion:]_block_invoke.202
- __Block_byref_object_copy_.12939
- __Block_byref_object_copy_.13744
- __Block_byref_object_copy_.8992
- __Block_byref_object_dispose_.12940
- __Block_byref_object_dispose_.13745
- __Block_byref_object_dispose_.8993
- __TapToRadarKitLibraryCore_block_invoke.7986
- ___31-[SVXSession preheatWithStyle:]_block_invoke
- ___39-[SVXSession updateDeviceSetupContext:]_block_invoke
- ___44-[SVXSession prewarmWithContext:completion:]_block_invoke
- ___45-[SVXSession _sessionIdleFiredWithAssertion:]_block_invoke
- ___47-[SVXSession taskTrackingCenterWillBecomeBusy:]_block_invoke
- ___53-[SVXSession _startSessionIdleTimerWithTimeInterval:]_block_invoke
- ___57-[SVXSpeechSynthesizer withRequest:didReceiveTimingInfo:]_block_invoke
- ___58-[SVXSpeechSynthesizer withRequest:didGenerateAudioChunk:]_block_invoke
- ___63-[SVXServiceCommandHandler handleResult:forCommand:completion:]_block_invoke
- ___63-[SVXServiceCommandHandler handleResult:forCommand:completion:]_block_invoke_2
- ___63-[SVXSession _createClientConfiguration:storeDemo:preferences:]_block_invoke
- ___block_descriptor_40_e8_32bs_e33_v16?0"AceObject<SAAceCommand>"8l
- ___block_descriptor_48_e8_32s40bs_e21_v24?0q8"NSString"16l
- ___block_descriptor_72_e8_32s40bs48bs56bs64bs_e5_v8?0l
- ___copy_helper_block_e8_32s40b48b56b64b
- __block_literal_global.1085
- __block_literal_global.10909
- __block_literal_global.1111
- __block_literal_global.11536
- __block_literal_global.11605
- __block_literal_global.11682
- __block_literal_global.12268
- __block_literal_global.12484
- __block_literal_global.12657
- __block_literal_global.12689
- __block_literal_global.13214
- __block_literal_global.1842
- __block_literal_global.1941
- __block_literal_global.217
- __block_literal_global.220
- __block_literal_global.2253
- __block_literal_global.2471
- __block_literal_global.26.5003
- __block_literal_global.272
- __block_literal_global.2831
- __block_literal_global.3002
- __block_literal_global.3093
- __block_literal_global.31.6200
- __block_literal_global.3953
- __block_literal_global.397
- __block_literal_global.4415
- __block_literal_global.4948
- __block_literal_global.5019
- __block_literal_global.5094
- __block_literal_global.5378
- __block_literal_global.5491
- __block_literal_global.5746
- __block_literal_global.59
- __block_literal_global.616
- __block_literal_global.6208
- __block_literal_global.6412
- __block_literal_global.6644
- __block_literal_global.6948
- __block_literal_global.8144
- __block_literal_global.841
- __block_literal_global.8430
- __block_literal_global.845
- __block_literal_global.8520
- __block_literal_global.9177
- __block_literal_global.9264
- __block_literal_global.9479
- __block_literal_global.9643
- __block_literal_global.9835
- _objc_msgSend$_connection:
- _objc_msgSend$_handleShouldSpeak:
- _objc_msgSend$_invalidateConnection
- _objc_msgSend$_startSessionIdleTimerWithTimeInterval:
- _objc_msgSend$_stopSessionIdleTimer
- _objc_msgSend$initWithPerformer:serviceCommandHandler:powerLevelManager:speechSynthesizer:instanceContext:preferences:analytics:delegate:
- _objc_msgSend$initWithTimestamp:session:
- _objc_msgSend$withRequest:didGenerateAudioChunk:
- _objc_msgSend$withRequest:didReceiveTimingInfo:
- _objc_retainAutoreleaseReturnValue
- audit_stringTapToRadarKit.8001

```

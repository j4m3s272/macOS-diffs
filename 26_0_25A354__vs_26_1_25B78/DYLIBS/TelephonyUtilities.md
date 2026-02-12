## TelephonyUtilities

> `/System/Library/PrivateFrameworks/TelephonyUtilities.framework/Versions/A/TelephonyUtilities`

```diff

-1575.100.1.1.14
-  __TEXT.__text: 0x180988
-  __TEXT.__auth_stubs: 0x1e70
-  __TEXT.__objc_methlist: 0x1a530
-  __TEXT.__cstring: 0x118d8
-  __TEXT.__const: 0x1054
-  __TEXT.__oslogstring: 0x11582
-  __TEXT.__gcc_except_tab: 0x1490
+1576.200.81.1.2
+  __TEXT.__text: 0x182ae8
+  __TEXT.__auth_stubs: 0x1e90
+  __TEXT.__objc_methlist: 0x1a658
+  __TEXT.__cstring: 0x11ad8
+  __TEXT.__const: 0x1208
+  __TEXT.__oslogstring: 0x117b2
+  __TEXT.__gcc_except_tab: 0x1510
   __TEXT.__ustring: 0xde
   __TEXT.__dlopen_cstrs: 0x535
   __TEXT.__constg_swiftt: 0x578

   __TEXT.__swift_as_ret: 0x84
   __TEXT.__swift5_protos: 0xc
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x5770
+  __TEXT.__unwind_info: 0x5800
   __TEXT.__eh_frame: 0x1378
-  __TEXT.__objc_classname: 0x27c8
-  __TEXT.__objc_methname: 0x3c07b
-  __TEXT.__objc_methtype: 0x82b7
-  __TEXT.__objc_stubs: 0x206a0
+  __TEXT.__objc_classname: 0x27f0
+  __TEXT.__objc_methname: 0x3c46b
+  __TEXT.__objc_methtype: 0x8327
+  __TEXT.__objc_stubs: 0x208e0
   __DATA_CONST.__got: 0xdd0
-  __DATA_CONST.__const: 0x18b8
+  __DATA_CONST.__const: 0x18c0
   __DATA_CONST.__objc_classlist: 0x838
   __DATA_CONST.__objc_catlist: 0xb8
-  __DATA_CONST.__objc_protolist: 0x420
+  __DATA_CONST.__objc_protolist: 0x428
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xae60
+  __DATA_CONST.__objc_selrefs: 0xaf10
   __DATA_CONST.__objc_protorefs: 0x108
   __DATA_CONST.__objc_superrefs: 0x6c0
   __DATA_CONST.__objc_arraydata: 0x6f8
-  __AUTH_CONST.__auth_got: 0xf48
+  __AUTH_CONST.__auth_got: 0xf58
   __AUTH_CONST.__auth_ptr: 0x338
-  __AUTH_CONST.__const: 0x4970
-  __AUTH_CONST.__cfstring: 0x11a80
-  __AUTH_CONST.__objc_const: 0x28578
+  __AUTH_CONST.__const: 0x4a50
+  __AUTH_CONST.__cfstring: 0x11a60
+  __AUTH_CONST.__objc_const: 0x286b0
   __AUTH_CONST.__objc_intobj: 0x300
   __AUTH_CONST.__objc_arrayobj: 0x228
   __AUTH_CONST.__objc_doubleobj: 0x40
-  __AUTH.__objc_data: 0x2060
+  __AUTH.__objc_data: 0x2010
   __AUTH.__data: 0x588
-  __DATA.__objc_ivar: 0x17f8
-  __DATA.__data: 0x33c0
-  __DATA.__bss: 0x1210
+  __DATA.__objc_ivar: 0x180c
+  __DATA.__data: 0x3438
+  __DATA.__bss: 0x1230
   __DATA.__common: 0x28
-  __DATA_DIRTY.__objc_data: 0x3278
-  __DATA_DIRTY.__data: 0xa0
+  __DATA_DIRTY.__objc_data: 0x32c8
+  __DATA_DIRTY.__data: 0x90
   __DATA_DIRTY.__bss: 0x428
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/CallKit.framework/Versions/A/CallKit

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: C6E981C9-97BF-3743-A3D9-02543DB81FB9
-  Functions: 9858
-  Symbols:   20115
+  UUID: 03197A90-90C9-3A2E-9E0E-7F5D266BDB72
+  Functions: 9905
+  Symbols:   20205
   CStrings:  0
 
Symbols:
+ -[TUAudioRoute bluetoothProductIdentifierAsUInt32]
+ -[TUAudioRoute bluetoothProductIdentifierAsUInt32].cold.1
+ -[TUAudioRoute bluetoothProductIdentifierAsUInt32].cold.2
+ -[TUAudioRoute bluetoothProductIdentifierAsUInt32].cold.3
+ -[TUAudioRoute cachedModelIdentifier]
+ -[TUAudioRoute modelIdentifierCached]
+ -[TUAudioRoute modelIdentifier]
+ -[TUAudioRoute modelIdentifier].cold.1
+ -[TUAudioRoute modelIdentifier].cold.2
+ -[TUAudioRoute modelIdentifier].cold.3
+ -[TUAudioRoute modelIdentifier].cold.4
+ -[TUAudioRoute mxBluetoothProductIdentifier]
+ -[TUAudioRoute setCachedModelIdentifier:]
+ -[TUAudioRoute setModelIdentifierCached:]
+ -[TUCall resolvedStatus]
+ -[TUCallCenter _isCallingAvailableOnSecondaryDeviceWithRelayCallingAvailability:isProviderAvailable:isRelayAllowed:isEmergency:supportsBasebandCalling:shouldUseRelay:isTelephonyProvider:deviceType:]
+ -[TUCallCenter validateIMAVPush:]
+ -[TUCallFilterController isRestrictedExclusivelyByScreenTimeForDialRequest:]
+ -[TUCallHistoryController markUnreadRecentCallsAsReadWithPredicate:]
+ -[TUCallNotificationManager callTranslationAvailabilityChangedForCall:newValue:]
+ -[TUCallServicesInterface isRestrictedExclusivelyByScreenTime:forBundleIdentifier:performSynchronously:]
+ -[TUCallServicesInterface validateIMAVPush:]
+ -[TUConfigurationProvider isCallHapticsAvailable]
+ -[TUConfigurationProvider isCallHapticsEnabled]
+ -[TUConfigurationProvider setCallHapticsEnabled:]
+ -[TUFeatureFlags IMAVSunsetEnabled]
+ -[TUFeatureFlags imageBadgeRendererEnabled]
+ -[TUFeatureFlags phoneAppCoupledRelayEnabled]
+ -[TUMetadataCache updateCacheWithDestinationIDs:didMakeChanges:]
+ -[TURoute modelIdentifier]
+ -[TURoute setModelIdentifier:]
+ -[TUSmartHoldingEvent confidenceScore]
+ -[TUSmartHoldingEvent initWithType:text:date:confidenceScore:]
+ -[TUSoundPlayer configurationProvider]
+ -[TUUserConfiguration isCallHapticsEnabled]
+ -[TUUserConfiguration setCallHapticsEnabled:]
+ -[TUVideoDeviceControllerProvider invalidateInputDevicesCache]
+ -[TUVideoDeviceControllerProvider queryAVCaptureDeviceWithType:mediaType:position:]
+ GCC_except_table114
+ GCC_except_table117
+ GCC_except_table184
+ GCC_except_table187
+ GCC_except_table62
+ GCC_except_table71
+ GCC_except_table74
+ GCC_except_table77
+ GCC_except_table83
+ OBJC_IVAR_$_TUAudioRoute._cachedModelIdentifier
+ OBJC_IVAR_$_TUAudioRoute._modelIdentifierCached
+ OBJC_IVAR_$_TURoute._modelIdentifier
+ OBJC_IVAR_$_TUSmartHoldingEvent._confidenceScore
+ OBJC_IVAR_$_TUSoundPlayer._configurationProvider
+ OBJC_IVAR_$_TUVideoDeviceControllerProvider._cachedInputDevices
+ TUSoundPlayerInfiniteIterations_block_invoke._kAudioServicesPlaySystemSoundOptionFlagsKey
+ TUSoundPlayerInfiniteIterations_block_invoke._pred__kAudioServicesPlaySystemSoundOptionFlagsKey
+ _OBJC_$_PROP_LIST_TUVideoDeviceControllerProvider.274
+ _OBJC_CLASS_$_NSRegularExpression
+ _TUCallHapticsEnabledKey
+ _TUHoldAssistActivatable
+ _TUHoldAssistSupportedLocales
+ _TURemoveIDSAvailabilityListener
+ _TUUserManuallySetDefaultCallingApp
+ _TUUserManuallySetDefaultCallingAppKey
+ __103-[TUSenderIdentityCapabilities _sendNotificationsAndCallbacksComparingToOldSenderIdentityCapabilities:]_block_invoke.12
+ __103-[TUSenderIdentityCapabilities _sendNotificationsAndCallbacksComparingToOldSenderIdentityCapabilities:]_block_invoke.15
+ __103-[TUSenderIdentityCapabilities _sendNotificationsAndCallbacksComparingToOldSenderIdentityCapabilities:]_block_invoke.18
+ __103-[TUSenderIdentityCapabilities _sendNotificationsAndCallbacksComparingToOldSenderIdentityCapabilities:]_block_invoke.21
+ __104-[TUCallServicesInterface isRestrictedExclusivelyByScreenTime:forBundleIdentifier:performSynchronously:]_block_invoke.141
+ __104-[TUCallServicesInterface isRestrictedExclusivelyByScreenTime:forBundleIdentifier:performSynchronously:]_block_invoke.cold.1
+ __129-[TUConversationManagerXPCClient launchApplicationForActivitySessionUUID:authorizedExternally:forceBackground:completionHandler:]_block_invoke.57
+ __170-[TUAudioController(Internal) _requestUpdatedValueWithBlock:object:isRequestingPointer:forceNewRequest:scheduleTimePointer:notificationString:notificationUserInfo:queue:]_block_invoke.9
+ __28-[TUSoundPlayer stopPlaying]_block_invoke.34
+ __34-[TUCallCenter answerWithRequest:]_block_invoke.242
+ __34-[TUCallCenter answerWithRequest:]_block_invoke.244
+ __36-[TUMomentsControllerXPCClient init]_block_invoke.3
+ __38-[TUConversationManagerXPCClient init]_block_invoke.2
+ __38-[TUConversationManagerXPCClient init]_block_invoke.7
+ __38-[TUConversationManagerXPCClient init]_block_invoke.9
+ __38-[TUConversationManagerXPCClient init]_block_invoke_2.10
+ __38-[TUConversationManagerXPCClient init]_block_invoke_2.3
+ __38-[TUConversationManagerXPCClient init]_block_invoke_2.8
+ __40-[TUCallHistoryControllerXPCClient init]_block_invoke.2
+ __42-[TUCallServicesInterface defaultGreeting]_block_invoke.69
+ __44-[TUCallCapabilitiesXPCClient xpcConnection]_block_invoke.10
+ __44-[TUCallCapabilitiesXPCClient xpcConnection]_block_invoke_2.11
+ __44-[TUCallServicesInterface fetchCurrentCalls]_block_invoke.31
+ __44-[TUCallServicesInterface fetchCurrentCalls]_block_invoke.32
+ __44-[TUCallServicesInterface validateIMAVPush:]_block_invoke.114
+ __44-[TUCallServicesInterface validateIMAVPush:]_block_invoke.cold.1
+ __45-[TUCallCapabilitiesXPCClient _retrieveState]_block_invoke.21
+ __45-[TUMomentsControllerXPCClient xpcConnection]_block_invoke.21
+ __45-[TUMomentsControllerXPCClient xpcConnection]_block_invoke_2.22
+ __46-[TUCallHistoryManagerXPCClient xpcConnection]_block_invoke.72
+ __46-[TUCallHistoryManagerXPCClient xpcConnection]_block_invoke_2.73
+ __46-[TUCallServicesInterface _setUpXPCConnection]_block_invoke.18
+ __46-[TUCallServicesInterface _setUpXPCConnection]_block_invoke.22
+ __46-[TUCallServicesInterface _setUpXPCConnection]_block_invoke.23
+ __46-[TUConversationProviderManagerXPCClient init]_block_invoke.2
+ __46-[TUUIXPCClientConnection fetchInCallUIState:]_block_invoke.95
+ __47-[TUCallProviderManagerXPCClient xpcConnection]_block_invoke.30
+ __47-[TUCallProviderManagerXPCClient xpcConnection]_block_invoke_2.31
+ __47-[TUConversationManagerXPCClient xpcConnection]_block_invoke.129
+ __47-[TUConversationManagerXPCClient xpcConnection]_block_invoke.132
+ __47-[TUConversationManagerXPCClient xpcConnection]_block_invoke.133
+ __49-[TUCallHistoryControllerXPCClient xpcConnection]_block_invoke.13
+ __49-[TUCallHistoryControllerXPCClient xpcConnection]_block_invoke_2.14
+ __49-[TUCallProviderManagerXPCClient sortedProviders]_block_invoke.20
+ __50-[TUCallServicesInterface fetchCurrentCallUpdates]_block_invoke.72
+ __51-[TUMomentsControllerXPCClient _registerConnection]_block_invoke.15
+ __52-[TUCallProviderManagerXPCClient defaultAppProvider]_block_invoke.16
+ __52-[TUUserNotificationProviderXPCClient xpcConnection]_block_invoke.7
+ __52-[TUUserNotificationProviderXPCClient xpcConnection]_block_invoke_2.8
+ __53-[TUCallServicesInterface resetCallProvisionalStates]_block_invoke.151
+ __54-[TUCallProviderManagerXPCClient _requestInitialState]_block_invoke.36
+ __54-[TUCallServicesInterface dialWithRequest:completion:]_block_invoke.41
+ __54-[TUCallServicesInterface dialWithRequest:completion:]_block_invoke_2.42
+ __54-[TUConversationManagerXPCClient isSharePlayAvailable]_block_invoke.26
+ __54-[TUConversationManagerXPCClient pseudonymsByCallUUID]_block_invoke.21
+ __55-[TUConversationProviderManagerXPCClient xpcConnection]_block_invoke.13
+ __55-[TUConversationProviderManagerXPCClient xpcConnection]_block_invoke.14
+ __55-[TUConversationProviderManagerXPCClient xpcConnection]_block_invoke_2.15
+ __56-[TUCallCenter joinConversationWithConversationRequest:]_block_invoke.269
+ __56-[TUCallServicesInterface customGreetingForAccountUUID:]_block_invoke.63
+ __56-[TUConversationManagerXPCClient advertisementsOnSystem]_block_invoke.16
+ __58-[TUConversationManagerXPCClient isScreenSharingAvailable]_block_invoke.31
+ __59-[TUSimulatedConversationControllerXPCClient xpcConnection]_block_invoke.12
+ __59-[TUSimulatedConversationControllerXPCClient xpcConnection]_block_invoke.13
+ __59-[TUSimulatedConversationControllerXPCClient xpcConnection]_block_invoke_2.14
+ __60-[TUCallProviderManager launchAppForDialRequest:completion:]_block_invoke.43
+ __60-[TUCallProviderManager launchAppForDialRequest:completion:]_block_invoke_2.44
+ __60-[TUConversationManagerXPCClient activatedConversationLinks]_block_invoke.22
+ __63-[TUUIXPCClientConnection initWithListenerEndpoint:callCenter:]_block_invoke.84
+ __63-[TUUIXPCClientConnection initWithListenerEndpoint:callCenter:]_block_invoke_2.85
+ __64-[TUProxyCall remoteVideoClient:remoteVideoAttributesDidChange:]_block_invoke.64
+ __65-[TUProxyCall remoteVideoClient:remoteScreenAttributesDidChange:]_block_invoke.63
+ __66-[TUCallCenter _existingCallsAllowDialRequest:allowVoiceWithData:]_block_invoke.215
+ __66-[TUCallCenter initWithQueue:wantsCallNotifications:featureFlags:]_block_invoke.165
+ __66-[TUCallServicesInterface policyForAddresses:forBundleIdentifier:]_block_invoke.123
+ __67-[TUMetadataCache dataProvider:requestedRefreshWithDestinationIDs:]_block_invoke.27
+ __69-[TUCallHistoryController callHistoryManagerRecentCallsDispatchBlock]_block_invoke.68
+ __69-[TUCallServicesInterface willRestrictAddresses:forBundleIdentifier:]_block_invoke.126
+ __69-[TUIDSLookupManager filteredDestinationForMultiway:completionBlock:]_block_invoke.107
+ __69-[TUIDSLookupManager filteredDestinationForMultiway:completionBlock:]_block_invoke.112
+ __69-[TUIDSLookupManager filteredDestinationForMultiway:completionBlock:]_block_invoke.116
+ __69-[TUIDSLookupManager filteredDestinationForMultiway:completionBlock:]_block_invoke_2.117
+ __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.104
+ __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.109
+ __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.114
+ __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.123
+ __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.69
+ __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.74
+ __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.79
+ __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.84
+ __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.89
+ __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.94
+ __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.99
+ __70-[TUCallServicesInterface routesByUniqueIdentifierForRouteController:]_block_invoke.103
+ __70-[TUCallServicesInterface routesByUniqueIdentifierForRouteController:]_block_invoke.103.cold.1
+ __70-[TUCallServicesInterface routesByUniqueIdentifierForRouteController:]_block_invoke.106
+ __70-[TUCallServicesInterface routesByUniqueIdentifierForRouteController:]_block_invoke.99
+ __72-[TUCallServicesInterface _handleCurrentCallsChanged:callsDisconnected:]_block_invoke.150
+ __72-[TUCallServicesInterface filterStatusForAddresses:forBundleIdentifier:]_block_invoke.132
+ __73-[TUConversationManagerXPCClient fetchInitialStateWithCompletionHandler:]_block_invoke.104
+ __73-[TUConversationManagerXPCClient fetchInitialStateWithCompletionHandler:]_block_invoke_2.106
+ __73-[TUConversationManagerXPCClient incomingPendingConversationsByGroupUUID]_block_invoke.20
+ __74-[TUIDSLookupManager handleIDSQueryResultWithDestinationStatus:onService:]_block_invoke.89
+ __74-[TUIDSLookupManager handleIDSQueryResultWithDestinationStatus:onService:]_block_invoke.90
+ __74-[TUIDSLookupManager handleIDSQueryResultWithDestinationStatus:onService:]_block_invoke.91
+ __74-[TUIDSLookupManager handleIDSQueryResultWithDestinationStatus:onService:]_block_invoke.92
+ __74-[TUIDSLookupManager handleIDSQueryResultWithDestinationStatus:onService:]_block_invoke.93
+ __76-[TUCallCenter createSplitSessionWithDeviceMediaRouteIdentifier:completion:]_block_invoke.279
+ __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke.109
+ __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke.112
+ __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke.112.cold.1
+ __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke.113
+ __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke.118
+ __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke.122
+ __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke.122.cold.1
+ __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke.123
+ __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke_2.119
+ __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke_2.124
+ __78-[TUCallHistoryController callHistoryManagerLoadOlderRecentCallsDispatchBlock]_block_invoke.70
+ __80-[TUMetadataCache _updateCacheWithDestinationIDs:onlyEmptyProviders:completion:]_block_invoke.12
+ __80-[TUSoundPlayer playSound:iterations:pauseDurationBetweenIterations:completion:]_block_invoke.6
+ __80-[TUSoundPlayer playSound:iterations:pauseDurationBetweenIterations:completion:]_block_invoke_2.18
+ __80-[TUSoundPlayer playSound:iterations:pauseDurationBetweenIterations:completion:]_block_invoke_2.cold.4
+ __80-[TUSoundPlayer playSound:iterations:pauseDurationBetweenIterations:completion:]_block_invoke_2.cold.5
+ __82-[TUCallServicesInterface isUnknownAddress:normalizedAddress:forBundleIdentifier:]_block_invoke.138
+ __88-[TUCallServicesInterface routesByUniqueIdentifierForRouteController:completionHandler:]_block_invoke.109
+ __88-[TUCallServicesInterface routesByUniqueIdentifierForRouteController:completionHandler:]_block_invoke.109.cold.1
+ __92-[TUCallServicesInterface shouldRestrictAddresses:forBundleIdentifier:performSynchronously:]_block_invoke.129
+ __93-[TUCallServicesInterface containsRestrictedHandle:forBundleIdentifier:performSynchronously:]_block_invoke.120
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_TUFaceTimeIMAVPushValidatorXPCServer
+ __OBJC_$_PROTOCOL_METHOD_TYPES_TUFaceTimeIMAVPushValidatorXPCServer
+ __OBJC_$_PROTOCOL_REFS_TUFaceTimeIMAVPushValidatorXPCServer
+ __OBJC_LABEL_PROTOCOL_$_TUFaceTimeIMAVPushValidatorXPCServer
+ __OBJC_PROTOCOL_$_TUFaceTimeIMAVPushValidatorXPCServer
+ __TUUserManuallySetDefaultCallingApp
+ ___104-[TUCallServicesInterface isRestrictedExclusivelyByScreenTime:forBundleIdentifier:performSynchronously:]_block_invoke
+ ___44-[TUCallServicesInterface validateIMAVPush:]_block_invoke
+ ___50-[TUAudioRoute bluetoothProductIdentifierAsUInt32]_block_invoke
+ ___60-[TUMetadataCache updateCacheWithDestinationIDs:completion:]_block_invoke
+ ___80-[TUSoundPlayer playSound:iterations:pauseDurationBetweenIterations:completion:]_block_invoke_3
+ ___81-[TUMetadataCache updateCacheForEmptyDataProvidersWithDestinationIDs:completion:]_block_invoke
+ ___block_descriptor_40_e8_32bs_e8_v12?0B8l
+ ___block_descriptor_56_e8_32s40bs48r_e5_v8?0l
+ ___block_descriptor_68_e8_32s_e14_v16?0?<v?>8l
+ ___block_descriptor_76_e8_32s40bs_e5_v8?0l
+ ___copy_helper_block_e8_32s40b48r
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.101
+ __block_literal_global.111
+ __block_literal_global.119
+ __block_literal_global.125
+ __block_literal_global.128
+ __block_literal_global.133
+ __block_literal_global.135
+ __block_literal_global.15
+ __block_literal_global.151
+ __block_literal_global.153
+ __block_literal_global.155
+ __block_literal_global.157
+ __block_literal_global.159
+ __block_literal_global.161
+ __block_literal_global.163
+ __block_literal_global.165
+ __block_literal_global.168
+ __block_literal_global.2000
+ __block_literal_global.2006
+ __block_literal_global.204
+ __block_literal_global.206
+ __block_literal_global.208
+ __block_literal_global.210
+ __block_literal_global.212
+ __block_literal_global.234
+ __block_literal_global.242
+ __block_literal_global.247
+ __block_literal_global.27
+ __block_literal_global.274
+ __block_literal_global.276
+ __block_literal_global.363
+ __block_literal_global.54
+ __block_literal_global.56
+ __block_literal_global.58
+ __block_literal_global.62
+ __block_literal_global.64
+ __block_literal_global.66
+ __block_literal_global.68
+ __block_literal_global.7
+ __block_literal_global.72
+ __block_literal_global.74
+ __block_literal_global.9
+ __os_signpost_emit_with_name_impl
+ _objc_msgSend$_isCallingAvailableOnSecondaryDeviceWithRelayCallingAvailability:isProviderAvailable:isRelayAllowed:isEmergency:supportsBasebandCalling:shouldUseRelay:isTelephonyProvider:deviceType:
+ _objc_msgSend$bluetoothProductIdentifierAsUInt32
+ _objc_msgSend$cachedModelIdentifier
+ _objc_msgSend$callTranslationAvailabilityChangedForCall:newValue:
+ _objc_msgSend$confidenceScore
+ _objc_msgSend$firstMatchInString:options:range:
+ _objc_msgSend$initWithType:text:date:confidenceScore:
+ _objc_msgSend$invalidateInputDevicesCache
+ _objc_msgSend$isCallHapticsAvailable
+ _objc_msgSend$isCallHapticsEnabled
+ _objc_msgSend$isRestrictedExclusivelyByScreenTime:forBundleIdentifier:performSynchronously:
+ _objc_msgSend$isRestrictedExclusivelyByScreenTime:forBundleIdentifier:performSynchronously:reply:
+ _objc_msgSend$markUnreadRecentCallsAsReadWithPredicate:
+ _objc_msgSend$modelIdentifierCached
+ _objc_msgSend$mxBluetoothProductIdentifier
+ _objc_msgSend$phoneAppCoupledRelayEnabled
+ _objc_msgSend$rangeAtIndex:
+ _objc_msgSend$regularExpressionWithPattern:options:error:
+ _objc_msgSend$removeListenerID:forService:
+ _objc_msgSend$resolvedStatus
+ _objc_msgSend$setCachedModelIdentifier:
+ _objc_msgSend$setCallHapticsEnabled:
+ _objc_msgSend$setModelIdentifierCached:
+ _objc_msgSend$substringWithRange:
+ _objc_msgSend$validateIMAVPush:
+ _objc_msgSend$validateIMAVPush:reply:
+ _os_signpost_enabled
+ bluetoothProductIdentifierAsUInt32.onceToken
+ bluetoothProductIdentifierAsUInt32.productIdRegex
- +[TUCallCapabilities callNotificationEligibleDevices]
- +[TUCallCapabilities devicesAvailableForCallNotifications]
- -[TUAudioController .cxx_destruct]
- -[TUAudioRoute bluetoothProductIdentifier]
- -[TUCallCapabilitiesState callNotificationEligibleDevices]
- -[TUCallCapabilitiesState setCallNotificationEligibleDevices:]
- -[TUCallCenter _isCallingAvailableOnSecondaryDeviceWithRelayCallingAvailability:isProviderAvailable:isRelayAllowed:isEmergency:supportsBasebandCalling:shouldUseRelay:isTelephonyProvider:]
- -[TUCallNotificationManager callTranslationAvailabilityChangedForCall:]
- -[TUFeatureFlags callEndSpamUIEnhancementEnabled]
- -[TUFeatureFlags contactsIntroductionsEnabled]
- -[TUFeatureFlags unknownInitiatorReportEnabled]
- GCC_except_table112
- GCC_except_table115
- GCC_except_table48
- GCC_except_table61
- GCC_except_table73
- OBJC_IVAR_$_TUCallCapabilitiesState._callNotificationEligibleDevices
- _OBJC_$_PROP_LIST_TUVideoDeviceControllerProvider.269
- _OBJC_CLASS_$_AKRemoteDevice
- _TUCallCapabilitiesCallsOnOtherDevicesChangedNotification
- _TUSmartHoldingSupportedLocales
- __103-[TUSenderIdentityCapabilities _sendNotificationsAndCallbacksComparingToOldSenderIdentityCapabilities:]_block_invoke.30
- __103-[TUSenderIdentityCapabilities _sendNotificationsAndCallbacksComparingToOldSenderIdentityCapabilities:]_block_invoke.33
- __103-[TUSenderIdentityCapabilities _sendNotificationsAndCallbacksComparingToOldSenderIdentityCapabilities:]_block_invoke.36
- __103-[TUSenderIdentityCapabilities _sendNotificationsAndCallbacksComparingToOldSenderIdentityCapabilities:]_block_invoke.39
- __129-[TUConversationManagerXPCClient launchApplicationForActivitySessionUUID:authorizedExternally:forceBackground:completionHandler:]_block_invoke.73
- __170-[TUAudioController(Internal) _requestUpdatedValueWithBlock:object:isRequestingPointer:forceNewRequest:scheduleTimePointer:notificationString:notificationUserInfo:queue:]_block_invoke.11
- __28-[TUSoundPlayer stopPlaying]_block_invoke.30
- __34-[TUCallCenter answerWithRequest:]_block_invoke.259
- __34-[TUCallCenter answerWithRequest:]_block_invoke.261
- __36-[TUMomentsControllerXPCClient init]_block_invoke.19
- __38-[TUConversationManagerXPCClient init]_block_invoke.18
- __38-[TUConversationManagerXPCClient init]_block_invoke.23
- __38-[TUConversationManagerXPCClient init]_block_invoke.25
- __38-[TUConversationManagerXPCClient init]_block_invoke_2.19
- __38-[TUConversationManagerXPCClient init]_block_invoke_2.24
- __38-[TUConversationManagerXPCClient init]_block_invoke_2.26
- __40-[TUCallHistoryControllerXPCClient init]_block_invoke.18
- __42-[TUCallServicesInterface defaultGreeting]_block_invoke.87
- __44-[TUCallCapabilitiesXPCClient xpcConnection]_block_invoke.28
- __44-[TUCallCapabilitiesXPCClient xpcConnection]_block_invoke_2.29
- __44-[TUCallServicesInterface fetchCurrentCalls]_block_invoke.49
- __44-[TUCallServicesInterface fetchCurrentCalls]_block_invoke.50
- __45-[TUCallCapabilitiesXPCClient _retrieveState]_block_invoke.39
- __45-[TUMomentsControllerXPCClient xpcConnection]_block_invoke.37
- __45-[TUMomentsControllerXPCClient xpcConnection]_block_invoke_2.38
- __46-[TUCallHistoryManagerXPCClient xpcConnection]_block_invoke.90
- __46-[TUCallHistoryManagerXPCClient xpcConnection]_block_invoke_2.91
- __46-[TUCallServicesInterface _setUpXPCConnection]_block_invoke.36
- __46-[TUCallServicesInterface _setUpXPCConnection]_block_invoke.40
- __46-[TUCallServicesInterface _setUpXPCConnection]_block_invoke.41
- __46-[TUConversationProviderManagerXPCClient init]_block_invoke.18
- __46-[TUUIXPCClientConnection fetchInCallUIState:]_block_invoke.111
- __47-[TUCallProviderManagerXPCClient xpcConnection]_block_invoke.48
- __47-[TUCallProviderManagerXPCClient xpcConnection]_block_invoke_2.49
- __47-[TUConversationManagerXPCClient xpcConnection]_block_invoke.147
- __47-[TUConversationManagerXPCClient xpcConnection]_block_invoke.150
- __47-[TUConversationManagerXPCClient xpcConnection]_block_invoke.151
- __49-[TUCallHistoryControllerXPCClient xpcConnection]_block_invoke.31
- __49-[TUCallHistoryControllerXPCClient xpcConnection]_block_invoke_2.32
- __49-[TUCallProviderManagerXPCClient sortedProviders]_block_invoke.38
- __50-[TUCallServicesInterface fetchCurrentCallUpdates]_block_invoke.90
- __51-[TUMomentsControllerXPCClient _registerConnection]_block_invoke.31
- __52-[TUCallProviderManagerXPCClient defaultAppProvider]_block_invoke.34
- __52-[TUUserNotificationProviderXPCClient xpcConnection]_block_invoke.25
- __52-[TUUserNotificationProviderXPCClient xpcConnection]_block_invoke_2.26
- __53-[TUCallServicesInterface resetCallProvisionalStates]_block_invoke.163
- __54-[TUCallProviderManagerXPCClient _requestInitialState]_block_invoke.54
- __54-[TUCallServicesInterface dialWithRequest:completion:]_block_invoke.59
- __54-[TUCallServicesInterface dialWithRequest:completion:]_block_invoke_2.60
- __54-[TUConversationManagerXPCClient isSharePlayAvailable]_block_invoke.42
- __54-[TUConversationManagerXPCClient pseudonymsByCallUUID]_block_invoke.37
- __55-[TUConversationProviderManagerXPCClient xpcConnection]_block_invoke.31
- __55-[TUConversationProviderManagerXPCClient xpcConnection]_block_invoke.32
- __55-[TUConversationProviderManagerXPCClient xpcConnection]_block_invoke_2.33
- __56-[TUCallCenter joinConversationWithConversationRequest:]_block_invoke.286
- __56-[TUCallServicesInterface customGreetingForAccountUUID:]_block_invoke.81
- __56-[TUConversationManagerXPCClient advertisementsOnSystem]_block_invoke.32
- __58-[TUConversationManagerXPCClient isScreenSharingAvailable]_block_invoke.47
- __59-[TUSimulatedConversationControllerXPCClient xpcConnection]_block_invoke.30
- __59-[TUSimulatedConversationControllerXPCClient xpcConnection]_block_invoke.31
- __59-[TUSimulatedConversationControllerXPCClient xpcConnection]_block_invoke_2.32
- __60-[TUCallProviderManager launchAppForDialRequest:completion:]_block_invoke.61
- __60-[TUCallProviderManager launchAppForDialRequest:completion:]_block_invoke_2.62
- __60-[TUConversationManagerXPCClient activatedConversationLinks]_block_invoke.38
- __63-[TUUIXPCClientConnection initWithListenerEndpoint:callCenter:]_block_invoke.100
- __63-[TUUIXPCClientConnection initWithListenerEndpoint:callCenter:]_block_invoke_2.101
- __64-[TUProxyCall remoteVideoClient:remoteVideoAttributesDidChange:]_block_invoke.82
- __65-[TUProxyCall remoteVideoClient:remoteScreenAttributesDidChange:]_block_invoke.81
- __66-[TUCallCenter _existingCallsAllowDialRequest:allowVoiceWithData:]_block_invoke.233
- __66-[TUCallCenter initWithQueue:wantsCallNotifications:featureFlags:]_block_invoke.183
- __66-[TUCallServicesInterface policyForAddresses:forBundleIdentifier:]_block_invoke.138
- __67-[TUMetadataCache dataProvider:requestedRefreshWithDestinationIDs:]_block_invoke.26
- __69-[TUCallHistoryController callHistoryManagerRecentCallsDispatchBlock]_block_invoke.86
- __69-[TUCallServicesInterface willRestrictAddresses:forBundleIdentifier:]_block_invoke.141
- __69-[TUIDSLookupManager filteredDestinationForMultiway:completionBlock:]_block_invoke.125
- __69-[TUIDSLookupManager filteredDestinationForMultiway:completionBlock:]_block_invoke.130
- __69-[TUIDSLookupManager filteredDestinationForMultiway:completionBlock:]_block_invoke.134
- __69-[TUIDSLookupManager filteredDestinationForMultiway:completionBlock:]_block_invoke_2.135
- __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.100
- __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.105
- __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.110
- __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.115
- __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.120
- __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.125
- __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.130
- __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.135
- __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.144
- __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.90
- __70+[TUCallCapabilities _sendNotificationsAndCallbacksAfterRunningBlock:]_block_invoke.95
- __70-[TUCallServicesInterface routesByUniqueIdentifierForRouteController:]_block_invoke.117
- __70-[TUCallServicesInterface routesByUniqueIdentifierForRouteController:]_block_invoke.121
- __70-[TUCallServicesInterface routesByUniqueIdentifierForRouteController:]_block_invoke.121.cold.1
- __70-[TUCallServicesInterface routesByUniqueIdentifierForRouteController:]_block_invoke.124
- __72-[TUCallServicesInterface _handleCurrentCallsChanged:callsDisconnected:]_block_invoke.162
- __72-[TUCallServicesInterface filterStatusForAddresses:forBundleIdentifier:]_block_invoke.147
- __73-[TUConversationManagerXPCClient fetchInitialStateWithCompletionHandler:]_block_invoke.120
- __73-[TUConversationManagerXPCClient fetchInitialStateWithCompletionHandler:]_block_invoke_2.122
- __73-[TUConversationManagerXPCClient incomingPendingConversationsByGroupUUID]_block_invoke.36
- __74-[TUIDSLookupManager handleIDSQueryResultWithDestinationStatus:onService:]_block_invoke.107
- __74-[TUIDSLookupManager handleIDSQueryResultWithDestinationStatus:onService:]_block_invoke.108
- __74-[TUIDSLookupManager handleIDSQueryResultWithDestinationStatus:onService:]_block_invoke.109
- __74-[TUIDSLookupManager handleIDSQueryResultWithDestinationStatus:onService:]_block_invoke.110
- __74-[TUIDSLookupManager handleIDSQueryResultWithDestinationStatus:onService:]_block_invoke.111
- __76-[TUCallCenter createSplitSessionWithDeviceMediaRouteIdentifier:completion:]_block_invoke.296
- __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke.125
- __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke.128
- __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke.128.cold.1
- __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke.129
- __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke.136
- __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke.140
- __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke.140.cold.1
- __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke.141
- __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke_2.137
- __76-[TUConversationManagerXPCClient _requestInitialStateWithCompletionHandler:]_block_invoke_2.142
- __78-[TUCallHistoryController callHistoryManagerLoadOlderRecentCallsDispatchBlock]_block_invoke.88
- __80-[TUMetadataCache _updateCacheWithDestinationIDs:onlyEmptyProviders:completion:]_block_invoke.11
- __80-[TUSoundPlayer playSound:iterations:pauseDurationBetweenIterations:completion:]_block_invoke.4
- __80-[TUSoundPlayer playSound:iterations:pauseDurationBetweenIterations:completion:]_block_invoke_2.17
- __82-[TUCallServicesInterface isUnknownAddress:normalizedAddress:forBundleIdentifier:]_block_invoke.153
- __88-[TUCallServicesInterface routesByUniqueIdentifierForRouteController:completionHandler:]_block_invoke.127
- __88-[TUCallServicesInterface routesByUniqueIdentifierForRouteController:completionHandler:]_block_invoke.127.cold.1
- __92-[TUCallServicesInterface shouldRestrictAddresses:forBundleIdentifier:performSynchronously:]_block_invoke.144
- __93-[TUCallServicesInterface containsRestrictedHandle:forBundleIdentifier:performSynchronously:]_block_invoke.132
- ___block_descriptor_64_e8_32s_e14_v16?0?<v?>8l
- ___block_descriptor_72_e8_32s40bs_e5_v8?0l
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.100
- __block_literal_global.104
- __block_literal_global.107
- __block_literal_global.110
- __block_literal_global.112
- __block_literal_global.114
- __block_literal_global.117
- __block_literal_global.123
- __block_literal_global.126
- __block_literal_global.127
- __block_literal_global.129
- __block_literal_global.132
- __block_literal_global.145
- __block_literal_global.146
- __block_literal_global.147
- __block_literal_global.149
- __block_literal_global.152
- __block_literal_global.169
- __block_literal_global.173
- __block_literal_global.175
- __block_literal_global.177
- __block_literal_global.179
- __block_literal_global.181
- __block_literal_global.183
- __block_literal_global.186
- __block_literal_global.2001
- __block_literal_global.2007
- __block_literal_global.21
- __block_literal_global.222
- __block_literal_global.224
- __block_literal_global.226
- __block_literal_global.228
- __block_literal_global.230
- __block_literal_global.235
- __block_literal_global.246
- __block_literal_global.25
- __block_literal_global.254
- __block_literal_global.264
- __block_literal_global.28
- __block_literal_global.291
- __block_literal_global.293
- __block_literal_global.381
- __block_literal_global.42
- __block_literal_global.44
- __block_literal_global.57
- __block_literal_global.59
- __block_literal_global.75
- __block_literal_global.83
- _objc_msgSend$_isCallingAvailableOnSecondaryDeviceWithRelayCallingAvailability:isProviderAvailable:isRelayAllowed:isEmergency:supportsBasebandCalling:shouldUseRelay:isTelephonyProvider:
- _objc_msgSend$areCallsOnOtherDevicesEnabled
- _objc_msgSend$bluetoothProductIdentifier
- _objc_msgSend$callConnectHapticsEnabled
- _objc_msgSend$callNotificationEligibleDevices
- _objc_msgSend$callTranslationAvailabilityChangedForCall:
- _objc_msgSend$devicesAvailableForCallNotifications
- _objc_msgSend$setCallNotificationEligibleDevices:

```

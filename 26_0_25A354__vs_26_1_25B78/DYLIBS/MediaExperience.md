## MediaExperience

> `/System/Library/PrivateFrameworks/MediaExperience.framework/Versions/A/MediaExperience`

```diff

-270.76.5.1.0
-  __TEXT.__text: 0x8ad94
-  __TEXT.__auth_stubs: 0x1470
+300.10.1.0.0
+  __TEXT.__text: 0x93c6c
+  __TEXT.__auth_stubs: 0x14d0
   __TEXT.__delay_helper: 0xc8
-  __TEXT.__objc_methlist: 0x17dc
+  __TEXT.__objc_methlist: 0x1be4
   __TEXT.__const: 0x1a8
-  __TEXT.__cstring: 0xfe05
-  __TEXT.__oslogstring: 0xbaba
-  __TEXT.__gcc_except_tab: 0xbec
-  __TEXT.__dlopen_cstrs: 0x104
-  __TEXT.__unwind_info: 0x17c8
-  __TEXT.__objc_classname: 0x2e8
-  __TEXT.__objc_methname: 0x4b2f
-  __TEXT.__objc_methtype: 0xb9a
-  __TEXT.__objc_stubs: 0x2ee0
-  __DATA_CONST.__got: 0x750
-  __DATA_CONST.__const: 0x2598
-  __DATA_CONST.__objc_classlist: 0xc0
-  __DATA_CONST.__objc_protolist: 0x28
+  __TEXT.__cstring: 0x10a90
+  __TEXT.__oslogstring: 0xd4b7
+  __TEXT.__gcc_except_tab: 0xd68
+  __TEXT.__dlopen_cstrs: 0x16e
+  __TEXT.__unwind_info: 0x1918
+  __TEXT.__objc_classname: 0x378
+  __TEXT.__objc_methname: 0x54f1
+  __TEXT.__objc_methtype: 0xc9a
+  __TEXT.__objc_stubs: 0x3640
+  __DATA_CONST.__got: 0x760
+  __DATA_CONST.__const: 0x2618
+  __DATA_CONST.__objc_classlist: 0xe8
+  __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xf88
-  __DATA_CONST.__objc_superrefs: 0xa8
-  __AUTH_CONST.__auth_got: 0xa48
-  __AUTH_CONST.__const: 0x21a8
-  __AUTH_CONST.__cfstring: 0x9b80
-  __AUTH_CONST.__objc_const: 0x28a0
+  __DATA_CONST.__objc_selrefs: 0x1170
+  __DATA_CONST.__objc_superrefs: 0xd0
+  __DATA_CONST.__objc_arraydata: 0x70
+  __AUTH_CONST.__auth_got: 0xa78
+  __AUTH_CONST.__const: 0x2278
+  __AUTH_CONST.__cfstring: 0xa2e0
+  __AUTH_CONST.__objc_const: 0x2db0
+  __AUTH_CONST.__objc_dictobj: 0x118
   __AUTH_CONST.__objc_intobj: 0x30
-  __DATA.__objc_ivar: 0x220
-  __DATA.__data: 0x350
-  __DATA.__bss: 0x798
+  __DATA.__objc_ivar: 0x254
+  __DATA.__data: 0x3b0
+  __DATA.__bss: 0x7f8
   __DATA.__common: 0x1b0
-  __DATA_DIRTY.__objc_data: 0x780
-  __DATA_DIRTY.__bss: 0x274
+  __DATA_DIRTY.__objc_data: 0x910
+  __DATA_DIRTY.__bss: 0x29c
   __DATA_DIRTY.__common: 0x60
   - /System/Library/Frameworks/CoreAudio.framework/Versions/A/CoreAudio
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 28725332-9F6A-3177-B6DB-546C164863B8
-  Functions: 2137
-  Symbols:   5100
+  UUID: 9D344825-1ED8-36D0-88ED-DAF41EB49E45
+  Functions: 2252
+  Symbols:   5379
   CStrings:  0
 
Symbols:
+ +[MXExclaves sensorStatusToString:]
+ +[MXExclaves sharedInstance]
+ +[MXExclaves sharedInstance].cold.1
+ +[MXHALInterface sharedInstance].cold.1
+ +[MXSessionManagerBase initialize]
+ +[MXSessionManagerSecure sharedInstance]
+ +[MXSessionManagerSecure sharedInstance].cold.1
+ +[MXSessionSecure getSetPropertiesOrder]
+ +[MXSessionSecure initialize]
+ +[MXSessionSecure isNonSerializedCopyProperty:]
+ +[MXSessionSecure isNonSerializedSetProperty:]
+ +[MXSessionSecure isNonSerializedSetPropertyWhenSessionIsInactive:]
+ -[MXCoreAudioOrchestrationEventCallback handleIncomingConfigurationEvent:]
+ -[MXCoreAudioOrchestrationEventCallback initInternal]
+ -[MXCoreSession requiresExclaveSensor]
+ -[MXCoreSessionBase hasEntitlementToSetIsUsingBuiltInMicForRecording]
+ -[MXCoreSessionBase isUsingBuiltInMicForRecording]
+ -[MXCoreSessionBase isUsingExclaveSensor]
+ -[MXCoreSessionBase requiresExclaveSensor]
+ -[MXCoreSessionBase resumeBackgroundAppUpdaterTimer]
+ -[MXCoreSessionBase setHasEntitlementToSetIsUsingBuiltInMicForRecording:]
+ -[MXCoreSessionBase setIsUsingBuiltInMicForRecording:]
+ -[MXCoreSessionBase setIsUsingExclaveSensor:]
+ -[MXCoreSessionBase setResumeBackgroundAppUpdaterTimer:]
+ -[MXCoreSessionSecure _beginInterruptionWithSecTask:andFlags:]
+ -[MXCoreSessionSecure _endInterruptionWithSecTask:andStatus:]
+ -[MXCoreSessionSecure addMXSessionSecure:]
+ -[MXCoreSessionSecure copyMXSessionSecureList]
+ -[MXCoreSessionSecure copyPropertyForKey:valueOut:]
+ -[MXCoreSessionSecure copyPropertyForKey:valueOut:].cold.1
+ -[MXCoreSessionSecure copyPropertyForKey:valueOut:].cold.2
+ -[MXCoreSessionSecure copyPropertyForKey:valueOut:].cold.3
+ -[MXCoreSessionSecure dealloc]
+ -[MXCoreSessionSecure dumpDebugInfo]
+ -[MXCoreSessionSecure getIsolatedAudioUseCaseIDAsString]
+ -[MXCoreSessionSecure initWithOptions:]
+ -[MXCoreSessionSecure isolatedAudioUseCaseID]
+ -[MXCoreSessionSecure removeMXSessionSecure:]
+ -[MXCoreSessionSecure setIsolatedAudioUseCaseID:]
+ -[MXCoreSessionSecure setPropertyForKey:value:]
+ -[MXCoreSessionSecure setPropertyForKey:value:].cold.1
+ -[MXCoreSessionSecure setPropertyForKey:value:].cold.10
+ -[MXCoreSessionSecure setPropertyForKey:value:].cold.11
+ -[MXCoreSessionSecure setPropertyForKey:value:].cold.2
+ -[MXCoreSessionSecure setPropertyForKey:value:].cold.3
+ -[MXCoreSessionSecure setPropertyForKey:value:].cold.4
+ -[MXCoreSessionSecure setPropertyForKey:value:].cold.5
+ -[MXCoreSessionSecure setPropertyForKey:value:].cold.6
+ -[MXCoreSessionSecure setPropertyForKey:value:].cold.7
+ -[MXCoreSessionSecure setPropertyForKey:value:].cold.8
+ -[MXCoreSessionSecure setPropertyForKey:value:].cold.9
+ -[MXExclaves dealloc]
+ -[MXExclaves dumpDebugInfo]
+ -[MXExclaves getSensorAccessCount]
+ -[MXExclaves init]
+ -[MXExclaves updateSensorStatus:reason:]
+ -[MXHALInterface activateConfiguration]
+ -[MXHALInterface createConfiguration:]
+ -[MXHALInterface deactivateConfiguration]
+ -[MXHALInterface destroyConfiguration]
+ -[MXHALInterface getAudioDeviceForUID:]
+ -[MXHALInterface getProperty:payload:]
+ -[MXHALInterface getPropertyForEventDescription:eventDescription:]
+ -[MXHALInterface getStatusResponse:statusResponseField:]
+ -[MXHALInterface getStravinskyProperty:deviceUID:]
+ -[MXHALInterface init].cold.1
+ -[MXHALInterface isIsolatedUseCaseAvailable:]
+ -[MXHALInterface isolatedUseCaseAvailabilityChangedSubscriptionToken]
+ -[MXHALInterface isolatedUseCaseSiriIDConfigurationToken]
+ -[MXHALInterface registerForEventCallback]
+ -[MXHALInterface setIsolatedUseCaseAvailabilityChangedSubscriptionToken:]
+ -[MXHALInterface setIsolatedUseCaseSiriIDConfigurationToken:]
+ -[MXHALInterface setProperty:propertyAddress:value:valueType:]
+ -[MXHALInterface subscribeForIsolatedUseCaseDevicesAvailabilityChangedNotification]
+ -[MXHALInterface subscribeForNotification:payload:]
+ -[MXHALInterface subscribeForNotificationWithPropertyAddress:deviceUID:]
+ -[MXHALInterface unsubscribeFromNotification:subscriptionToken:]
+ -[MXHALInterface validateStravinskyMessageResponse:expectedHeaderResponseType:]
+ -[MXSession(InterfaceImpl) setPropertyForKeyInternal:value:].cold.17
+ -[MXSession(InterfaceImpl) setPropertyForKeyInternal:value:].cold.18
+ -[MXSession(InterfaceImpl) setPropertyForKeyInternal:value:].cold.19
+ -[MXSession(InterfaceImpl) setPropertyForKeyInternal:value:].cold.20
+ -[MXSessionManagerSecure _beginInterruption:withSecTask:andFlags:]
+ -[MXSessionManagerSecure _endInterruption:withSecTask:andStatus:]
+ -[MXSessionManagerSecure addMXCoreSessionSecure:]
+ -[MXSessionManagerSecure copyMXCoreSessionSecureList]
+ -[MXSessionManagerSecure copySessionWithAudioSessionID:]
+ -[MXSessionManagerSecure dealloc]
+ -[MXSessionManagerSecure dumpDebugInfo]
+ -[MXSessionManagerSecure init]
+ -[MXSessionManagerSecure isSessionWithAudioModeActive:]
+ -[MXSessionManagerSecure removeMXCoreSessionSecure:]
+ -[MXSessionSecure _beginInterruptionWithSecTask:andFlags:]
+ -[MXSessionSecure _endInterruptionWithSecTask:andStatus:]
+ -[MXSessionSecure copyPropertyForKeyInternal:valueOut:]
+ -[MXSessionSecure copyPropertyForKeyInternal:valueOut:].cold.1
+ -[MXSessionSecure copyPropertyForKeyInternal:valueOut:].cold.2
+ -[MXSessionSecure copyPropertyForKeyInternal:valueOut:].cold.3
+ -[MXSessionSecure dealloc]
+ -[MXSessionSecure dumpDebugInfo]
+ -[MXSessionSecure initWithOptions:]
+ -[MXSessionSecure setPropertyForKeyInternal:value:fromPropertiesBatch:]
+ -[MXSessionSecure setPropertyForKeyInternal:value:fromPropertiesBatch:].cold.1
+ -[MXSessionSecure setPropertyForKeyInternal:value:fromPropertiesBatch:].cold.2
+ CMSMDeviceState_DeviceHasExclaveCapability.cold.1
+ CMSMDeviceState_DeviceHasExclaveCapability.deviceHasExclaveCapability
+ CMSMDeviceState_DeviceHasExclaveCapability.once
+ CoreAudioOrchestrationLibraryCore.frameworkLibrary
+ MX_FeatureFlags_IsStravinskyOrchestrationEnabled.cold.1
+ MX_FeatureFlags_IsStravinskyOrchestrationEnabled.isStravinskyOrchestrationEnabled
+ MX_FeatureFlags_IsStravinskyOrchestrationEnabled.onceToken
+ OBJC_IVAR_$_MXCoreSessionBase._hasEntitlementToSetIsUsingBuiltInMicForRecording
+ OBJC_IVAR_$_MXCoreSessionBase._isUsingBuiltInMicForRecording
+ OBJC_IVAR_$_MXCoreSessionBase._isUsingExclaveSensor
+ OBJC_IVAR_$_MXCoreSessionBase._resumeBackgroundAppUpdaterTimer
+ OBJC_IVAR_$_MXCoreSessionSecure._isolatedAudioUseCaseID
+ OBJC_IVAR_$_MXCoreSessionSecure.mMXSessionSecureList
+ OBJC_IVAR_$_MXCoreSessionSecure.mMXSessionSecureListLock
+ OBJC_IVAR_$_MXExclaves.mSensorAccessCount
+ OBJC_IVAR_$_MXExclaves.mSensorPort
+ OBJC_IVAR_$_MXExclaves.mSensorPortLock
+ OBJC_IVAR_$_MXHALInterface._isolatedUseCaseAvailabilityChangedSubscriptionToken
+ OBJC_IVAR_$_MXHALInterface._isolatedUseCaseSiriIDConfigurationToken
+ OBJC_IVAR_$_MXHALInterface.mOrchestrator
+ OBJC_IVAR_$_MXSessionManagerSecure.mMXCoreSessionSecureList
+ OBJC_IVAR_$_MXSessionManagerSecure.mMXCoreSessionSecureListLock
+ _CMSMDeviceState_DeviceHasExclaveCapability
+ _FigRouteDiscovererIsFastDiscoveryEnabledForDiscoverer
+ _MGGetBoolAnswer
+ _MX_FeatureFlags_IsStravinskyOrchestrationEnabled
+ _OBJC_CLASS_$_MXCoreAudioOrchestrationEventCallback
+ _OBJC_CLASS_$_MXCoreSessionSecure
+ _OBJC_CLASS_$_MXExclaves
+ _OBJC_CLASS_$_MXSessionManagerSecure
+ _OBJC_CLASS_$_MXSessionSecure
+ _OBJC_CLASS_$_NSConstantDictionary
+ _OBJC_CLASS_$_NSOrderedSet
+ _OBJC_METACLASS_$_MXCoreAudioOrchestrationEventCallback
+ _OBJC_METACLASS_$_MXCoreSessionSecure
+ _OBJC_METACLASS_$_MXExclaves
+ _OBJC_METACLASS_$_MXSessionManagerSecure
+ _OBJC_METACLASS_$_MXSessionSecure
+ __OBJC_$_CLASS_METHODS_MXExclaves
+ __OBJC_$_CLASS_METHODS_MXSessionManagerBase
+ __OBJC_$_CLASS_METHODS_MXSessionManagerSecure
+ __OBJC_$_CLASS_METHODS_MXSessionSecure
+ __OBJC_$_INSTANCE_METHODS_MXCoreAudioOrchestrationEventCallback
+ __OBJC_$_INSTANCE_METHODS_MXCoreSessionSecure
+ __OBJC_$_INSTANCE_METHODS_MXExclaves
+ __OBJC_$_INSTANCE_METHODS_MXSessionManagerSecure
+ __OBJC_$_INSTANCE_METHODS_MXSessionSecure
+ __OBJC_$_INSTANCE_VARIABLES_MXCoreSessionSecure
+ __OBJC_$_INSTANCE_VARIABLES_MXExclaves
+ __OBJC_$_INSTANCE_VARIABLES_MXHALInterface
+ __OBJC_$_INSTANCE_VARIABLES_MXSessionManagerSecure
+ __OBJC_$_PROP_LIST_MXCoreSessionSecure
+ __OBJC_$_PROP_LIST_MXHALInterface
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CoreAudioOrchestrationEventCallback
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CoreAudioOrchestrationEventCallback
+ __OBJC_CLASS_PROTOCOLS_$_MXCoreAudioOrchestrationEventCallback
+ __OBJC_CLASS_RO_$_MXCoreAudioOrchestrationEventCallback
+ __OBJC_CLASS_RO_$_MXCoreSessionSecure
+ __OBJC_CLASS_RO_$_MXExclaves
+ __OBJC_CLASS_RO_$_MXSessionManagerSecure
+ __OBJC_CLASS_RO_$_MXSessionSecure
+ __OBJC_LABEL_PROTOCOL_$_CoreAudioOrchestrationEventCallback
+ __OBJC_METACLASS_RO_$_MXCoreAudioOrchestrationEventCallback
+ __OBJC_METACLASS_RO_$_MXCoreSessionSecure
+ __OBJC_METACLASS_RO_$_MXExclaves
+ __OBJC_METACLASS_RO_$_MXSessionManagerSecure
+ __OBJC_METACLASS_RO_$_MXSessionSecure
+ __OBJC_PROTOCOL_$_CoreAudioOrchestrationEventCallback
+ ___28+[MXExclaves sharedInstance]_block_invoke
+ ___32+[MXHALInterface sharedInstance]_block_invoke
+ ___40+[MXSessionManagerSecure sharedInstance]_block_invoke
+ ___47-[MXCoreSessionSecure setPropertyForKey:value:]_block_invoke
+ ___74-[MXCoreAudioOrchestrationEventCallback handleIncomingConfigurationEvent:]_block_invoke
+ ___CMSMDeviceState_DeviceHasExclaveCapability_block_invoke
+ ___CoreAudioOrchestrationLibraryCore_block_invoke
+ ___MXSessionEndInterruption_block_invoke
+ ___MX_FeatureFlags_IsStravinskyOrchestrationEnabled_block_invoke
+ ___block_descriptor_44_e8_32w_e5_v8?0l
+ ___getGetCoreAudioOrchestratorSymbolLoc_block_invoke
+ __block_literal_global.110
+ __block_literal_global.132
+ _audit_stringCoreAudioOrchestration
+ _exclaves_sensor_create
+ _exclaves_sensor_start
+ _exclaves_sensor_status
+ _exclaves_sensor_stop
+ _gMXHALInterfaceSharedInstance
+ _gMXOrchestrationEventCallbackSharedInstance
+ _kFigRouteDiscovererProperty_FastDiscoveryEnabled
+ _kMXSessionCreationOption_IsolatedAudioUseCaseID
+ _kMXSessionNotificationKey_AllowEnhancedDialogueDidChange_AllowEnhancedDialogue
+ _kMXSessionNotification_AllowEnhancedDialogueDidChange
+ _kMXSessionProperty_AllowEnhancedDialogue
+ _kMXSessionProperty_ContentIsEligibleForEnhancedDialogue
+ _kMXSessionProperty_IsUsingBuiltInMicForRecording
+ _kMXSessionProperty_PreferredMinimumMicrophoneIndicatorLightOnTime
+ _kMXSessionProperty_PrefersEnhancedDialogue
+ _mach_port_deallocate
+ _mach_task_self_
+ _objc_msgSend$_beginInterruption:withSecTask:andFlags:
+ _objc_msgSend$_beginInterruptionWithSecTask:andFlags:
+ _objc_msgSend$_endInterruption:withSecTask:andStatus:
+ _objc_msgSend$_endInterruptionWithSecTask:andStatus:
+ _objc_msgSend$activateConfiguration
+ _objc_msgSend$activateConfiguration:
+ _objc_msgSend$addMXCoreSessionSecure:
+ _objc_msgSend$addMXSessionSecure:
+ _objc_msgSend$arrayWithObjects:count:
+ _objc_msgSend$auditToken
+ _objc_msgSend$copyMXCoreSessionSecureList
+ _objc_msgSend$copyMXSessionSecureList
+ _objc_msgSend$createConfiguration:
+ _objc_msgSend$deactivateConfiguration
+ _objc_msgSend$deactivateConfiguration:
+ _objc_msgSend$destroyConfiguration
+ _objc_msgSend$destroyConfiguration:
+ _objc_msgSend$dumpDebugInfo
+ _objc_msgSend$extractAndSetAuditToken:
+ _objc_msgSend$getIsolatedAudioUseCaseIDAsString
+ _objc_msgSend$getProperty:
+ _objc_msgSend$getProperty:payload:
+ _objc_msgSend$getPropertyForEventDescription:eventDescription:
+ _objc_msgSend$getStatusResponse:statusResponseField:
+ _objc_msgSend$getStravinskyProperty:deviceUID:
+ _objc_msgSend$hasAudioMode:
+ _objc_msgSend$hasEntitlementToSetIsUsingBuiltInMicForRecording
+ _objc_msgSend$initWithBytes:length:
+ _objc_msgSend$initWithInt:
+ _objc_msgSend$isEqual:
+ _objc_msgSend$isEqualToArray:
+ _objc_msgSend$isEqualToNumber:
+ _objc_msgSend$isIsolatedUseCaseAvailable:
+ _objc_msgSend$isUsingBuiltInMicForRecording
+ _objc_msgSend$isUsingExclaveSensor
+ _objc_msgSend$isolatedAudioUseCaseID
+ _objc_msgSend$isolatedUseCaseAvailabilityChangedSubscriptionToken
+ _objc_msgSend$isolatedUseCaseSiriIDConfigurationToken
+ _objc_msgSend$pointerAtIndex:
+ _objc_msgSend$registerEventCallback:
+ _objc_msgSend$registerForEventCallback
+ _objc_msgSend$requiresExclaveSensor
+ _objc_msgSend$sensorStatusToString:
+ _objc_msgSend$setHasEntitlementToSetIsUsingBuiltInMicForRecording:
+ _objc_msgSend$setIsUsingBuiltInMicForRecording:
+ _objc_msgSend$setIsUsingExclaveSensor:
+ _objc_msgSend$setIsolatedAudioUseCaseID:
+ _objc_msgSend$setIsolatedUseCaseAvailabilityChangedSubscriptionToken:
+ _objc_msgSend$setIsolatedUseCaseSiriIDConfigurationToken:
+ _objc_msgSend$setParentCoreSession:
+ _objc_msgSend$setProperty:
+ _objc_msgSend$setReporterIDs:
+ _objc_msgSend$subscribeForIsolatedUseCaseDevicesAvailabilityChangedNotification
+ _objc_msgSend$subscribeForNotification:payload:
+ _objc_msgSend$subscribeToEvent:
+ _objc_msgSend$unsubscribeFromEvent:
+ _objc_msgSend$unsubscribeFromNotification:subscriptionToken:
+ _objc_msgSend$updateSensorStatus:reason:
+ _objc_msgSend$validateStravinskyMessageResponse:expectedHeaderResponseType:
+ _sNonSerializedCopyProperties
+ _sNonSerializedSetProperties
+ _sNonSerializedSetPropertiesWhenSessionIsInactive
+ _sOrderedMXSessionSecureProperties
+ getGetCoreAudioOrchestratorSymbolLoc.ptr
- -[MXCoreSessionBase allowsAirPlayBuffered]
- -[MXCoreSessionBase allowsAirPlayVideo]
- MXSessionEndInterruption.cold.1
- OBJC_IVAR_$_MXCoreSessionBase._allowsAirPlayBuffered
- OBJC_IVAR_$_MXCoreSessionBase._allowsAirPlayVideo
- _FigRouteDiscovererIsAudioInputDiscoverer
- __block_literal_global.126

```

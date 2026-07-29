## AudioAccessoryServices

> `/System/Library/PrivateFrameworks/AudioAccessoryServices.framework/Versions/A/AudioAccessoryServices`

```diff

-33.1.0.0.0
-  __TEXT.__text: 0x40030
-  __TEXT.__auth_stubs: 0x700
-  __TEXT.__objc_methlist: 0x51b4
-  __TEXT.__const: 0x200
-  __TEXT.__gcc_except_tab: 0x1564
-  __TEXT.__cstring: 0xa05a
-  __TEXT.__unwind_info: 0x1088
-  __TEXT.__objc_classname: 0x621
-  __TEXT.__objc_methname: 0xb593
-  __TEXT.__objc_methtype: 0x1330
-  __TEXT.__objc_stubs: 0x5a60
-  __DATA_CONST.__got: 0x1c8
-  __DATA_CONST.__const: 0x750
-  __DATA_CONST.__objc_classlist: 0x170
+34.29.0.1.0
+  __TEXT.__text: 0x4a5a0
+  __TEXT.__auth_stubs: 0x760
+  __TEXT.__objc_methlist: 0x5984
+  __TEXT.__const: 0x240
+  __TEXT.__gcc_except_tab: 0x168c
+  __TEXT.__cstring: 0xbf30
+  __TEXT.__unwind_info: 0x15f0
+  __TEXT.__objc_classname: 0x6ea
+  __TEXT.__objc_methname: 0xc509
+  __TEXT.__objc_methtype: 0x15b3
+  __TEXT.__objc_stubs: 0x6240
+  __DATA_CONST.__got: 0x1f8
+  __DATA_CONST.__const: 0x818
+  __DATA_CONST.__objc_classlist: 0x1a8
   __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2430
+  __DATA_CONST.__objc_selrefs: 0x2738
   __DATA_CONST.__objc_protorefs: 0x40
-  __DATA_CONST.__objc_superrefs: 0x120
-  __AUTH_CONST.__auth_got: 0x390
-  __AUTH_CONST.__const: 0x9e0
-  __AUTH_CONST.__cfstring: 0x2440
-  __AUTH_CONST.__objc_const: 0x92b0
-  __AUTH.__objc_data: 0x690
+  __DATA_CONST.__objc_superrefs: 0x150
+  __AUTH_CONST.__auth_got: 0x3c0
+  __AUTH_CONST.__const: 0xc60
+  __AUTH_CONST.__cfstring: 0x2660
+  __AUTH_CONST.__objc_const: 0x9fd8
+  __AUTH.__objc_data: 0xa0
   __AUTH.__data: 0x8
-  __DATA.__objc_ivar: 0x8a0
-  __DATA.__data: 0xb08
+  __DATA.__objc_ivar: 0x958
+  __DATA.__data: 0xcc8
   __DATA.__common: 0x8
-  __DATA.__bss: 0x28
-  __DATA_DIRTY.__objc_data: 0x7d0
-  __DATA_DIRTY.__data: 0x380
-  __DATA_DIRTY.__bss: 0xd0
+  __DATA.__bss: 0x48
+  __DATA_DIRTY.__objc_data: 0xff0
+  __DATA_DIRTY.__data: 0x3f0
+  __DATA_DIRTY.__bss: 0x100
   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /System/Library/PrivateFrameworks/Sharing.framework/Versions/A/Sharing
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: F4CB5A9F-CD15-3EB2-B2A6-F4345DCA8561
-  Functions: 2133
-  Symbols:   4246
+  UUID: A1765B23-BB80-3D93-93E4-21FC969C06AE
+  Functions: 2461
+  Symbols:   4797
   CStrings:  0
 
Symbols:
+ +[AA3PDeviceRoutingControl supportsSecureCoding]
+ +[AAAccessoryFeatureFlagConfiguration createQueryMessage]
+ +[AAAccessoryFeatureFlagConfiguration createQueryMessage].cold.1
+ +[AAAccessoryFeatureFlagConfiguration createSetFeatureFlagMessage:]
+ +[AAAccessoryFeatureFlagConfiguration supportsSecureCoding]
+ +[AAAccessoryFeatureFlagEntry supportsSecureCoding]
+ +[AAAccessoryFeatureFlagRules defaultRules]
+ +[AAAccessoryFeatureFlagRules defaultRules].cold.1
+ +[AAAssetHelper _bluetoothProductIDToCaseAsset:withColor:].cold.3
+ +[AAAssetHelper _bluetoothProductIDToCaseAsset:withColor:].cold.4
+ +[AAAssetHelper productColorAssetExists:withColor:]
+ +[AAAssetHelper productHasColors:isCase:]
+ +[AAControllerSharedXPCManager sharedManager]
+ +[AAControllerSharedXPCManager sharedManager].cold.1
+ +[AAHeadphoneActivityProvider supportsSecureCoding]
+ -[AA3PDeviceRoutingControl .cxx_destruct]
+ -[AA3PDeviceRoutingControl _ensureXPCStarted]
+ -[AA3PDeviceRoutingControl _ensureXPCStarted].cold.1
+ -[AA3PDeviceRoutingControl _handleServerDied]
+ -[AA3PDeviceRoutingControl _interrupted]
+ -[AA3PDeviceRoutingControl _interrupted].cold.1
+ -[AA3PDeviceRoutingControl _invalidated]
+ -[AA3PDeviceRoutingControl _invalidated].cold.1
+ -[AA3PDeviceRoutingControl _invalidated].cold.2
+ -[AA3PDeviceRoutingControl _reportError:]
+ -[AA3PDeviceRoutingControl _reportError:].cold.1
+ -[AA3PDeviceRoutingControl clientID]
+ -[AA3PDeviceRoutingControl description]
+ -[AA3PDeviceRoutingControl deviceAddress]
+ -[AA3PDeviceRoutingControl dispatchQueue]
+ -[AA3PDeviceRoutingControl encodeWithCoder:]
+ -[AA3PDeviceRoutingControl initWithCoder:]
+ -[AA3PDeviceRoutingControl init]
+ -[AA3PDeviceRoutingControl invalidate]
+ -[AA3PDeviceRoutingControl isSystemContext]
+ -[AA3PDeviceRoutingControl isSystemContext].cold.1
+ -[AA3PDeviceRoutingControl setClientID:]
+ -[AA3PDeviceRoutingControl setDeviceAddress:]
+ -[AA3PDeviceRoutingControl setDispatchQueue:]
+ -[AA3PDeviceRoutingControl setInEarState:inEarStateSecondary:]
+ -[AA3PDeviceRoutingControl setInEarState:inEarStateSecondary:].cold.1
+ -[AA3PDeviceRoutingControl setInEarState:inEarStateSecondary:].cold.2
+ -[AA3PDeviceRoutingControl setInEarState:inEarStateSecondary:].cold.3
+ -[AA3PDeviceRoutingControl setProperty:value:]
+ -[AA3PDeviceRoutingControl setProperty:value:].cold.1
+ -[AA3PDeviceRoutingControl setProperty:value:].cold.2
+ -[AA3PDeviceRoutingControl setTestListenerEndpoint:]
+ -[AA3PDeviceRoutingControl testListenerEndpoint]
+ -[AAAccessoryFeatureFlagConfiguration .cxx_destruct]
+ -[AAAccessoryFeatureFlagConfiguration _applyConfigurationUpdate:]
+ -[AAAccessoryFeatureFlagConfiguration _isConfigurationUpdateMessageValid:]
+ -[AAAccessoryFeatureFlagConfiguration _isConfigurationUpdateMessageValid:].cold.1
+ -[AAAccessoryFeatureFlagConfiguration _isConfigurationUpdateMessageValid:].cold.2
+ -[AAAccessoryFeatureFlagConfiguration encodeWithCoder:]
+ -[AAAccessoryFeatureFlagConfiguration featureFlags]
+ -[AAAccessoryFeatureFlagConfiguration handleUpdate:]
+ -[AAAccessoryFeatureFlagConfiguration identifier]
+ -[AAAccessoryFeatureFlagConfiguration initWithCoder:]
+ -[AAAccessoryFeatureFlagConfiguration initWithIdentifier:]
+ -[AAAccessoryFeatureFlagConfiguration routed]
+ -[AAAccessoryFeatureFlagConfiguration setFeatureFlags:]
+ -[AAAccessoryFeatureFlagConfiguration setRouted:]
+ -[AAAccessoryFeatureFlagEntry .cxx_destruct]
+ -[AAAccessoryFeatureFlagEntry appendMessageToBuffer:]
+ -[AAAccessoryFeatureFlagEntry coreID]
+ -[AAAccessoryFeatureFlagEntry description]
+ -[AAAccessoryFeatureFlagEntry encodeWithCoder:]
+ -[AAAccessoryFeatureFlagEntry featureID]
+ -[AAAccessoryFeatureFlagEntry initWithCoder:]
+ -[AAAccessoryFeatureFlagEntry initWithFeatureID:coreID:state:payload:]
+ -[AAAccessoryFeatureFlagEntry messageSize]
+ -[AAAccessoryFeatureFlagEntry payload]
+ -[AAAccessoryFeatureFlagEntry state]
+ -[AAAccessoryFeatureFlagRules .cxx_destruct]
+ -[AAAccessoryFeatureFlagRules addRuleForFeatureID:stateDeterminer:]
+ -[AAAccessoryFeatureFlagRules addRuleForFeatureID:stateDeterminer:payloadGenerator:]
+ -[AAAccessoryFeatureFlagRules applyRulesToAccessory:]
+ -[AAAccessoryFeatureFlagRules applyRulesToAccessory:].cold.1
+ -[AAAccessoryFeatureFlagRules applyRulesToAccessory:].cold.2
+ -[AAAccessoryFeatureFlagRules applyRulesToAccessory:].cold.3
+ -[AAAccessoryFeatureFlagRules init]
+ -[AAController _activate:]
+ -[AAController _registerWithSharedManager:]
+ -[AAController _registerWithSharedManager:].cold.1
+ -[AAController _registerWithSharedManager:].cold.2
+ -[AAController _requestAllAADeviceInfosWithCompletionHandler:]
+ -[AAController _requestAllAADeviceInfosWithCompletionHandler:].cold.1
+ -[AAController _setFeatureFlagMessageReceived:fromDevice:]
+ -[AAController requestAllAADeviceInfosWithCompletionHandler:]
+ -[AAController sendFeatureFlagMessage:destinationIdentifier:completionHandler:]
+ -[AAController sendPTEventMessage:destinationIdentifier:completionHandler:]
+ -[AAController setFeatureFlagMessageHandler]
+ -[AAController setSetFeatureFlagMessageHandler:]
+ -[AAControllerSharedXPCManager .cxx_destruct]
+ -[AAControllerSharedXPCManager _activateSharedConnection]
+ -[AAControllerSharedXPCManager _activateSharedConnection].cold.1
+ -[AAControllerSharedXPCManager _distributeXPCMessage:]
+ -[AAControllerSharedXPCManager _ensureSharedConnectionWithCompletion:]
+ -[AAControllerSharedXPCManager _ensureSharedConnectionWithCompletion:].cold.1
+ -[AAControllerSharedXPCManager _handleActivationReply:]
+ -[AAControllerSharedXPCManager _handleActivationReply:].cold.1
+ -[AAControllerSharedXPCManager _handleActivationReply:].cold.2
+ -[AAControllerSharedXPCManager _handleConnectionInterruption]
+ -[AAControllerSharedXPCManager _handleConnectionInterruption].cold.1
+ -[AAControllerSharedXPCManager _handleConnectionInvalidation]
+ -[AAControllerSharedXPCManager _handleXPCEvent:]
+ -[AAControllerSharedXPCManager _handleXPCEvent:].cold.1
+ -[AAControllerSharedXPCManager _handleXPCEvent:].cold.2
+ -[AAControllerSharedXPCManager _handleXPCEvent:].cold.3
+ -[AAControllerSharedXPCManager _handleXPCEvent:].cold.4
+ -[AAControllerSharedXPCManager _invalidateConnection]
+ -[AAControllerSharedXPCManager _processPendingMessages]
+ -[AAControllerSharedXPCManager _processPendingMessages].cold.1
+ -[AAControllerSharedXPCManager _sendMessage:controller:queue:replyHandler:]
+ -[AAControllerSharedXPCManager _sendMessage:controller:queue:replyHandler:].cold.1
+ -[AAControllerSharedXPCManager connectionActive]
+ -[AAControllerSharedXPCManager dealloc]
+ -[AAControllerSharedXPCManager init]
+ -[AAControllerSharedXPCManager init].cold.1
+ -[AAControllerSharedXPCManager invalidateCalled]
+ -[AAControllerSharedXPCManager invalidate]
+ -[AAControllerSharedXPCManager managerQueue]
+ -[AAControllerSharedXPCManager pendingMessages]
+ -[AAControllerSharedXPCManager registerController:completion:]
+ -[AAControllerSharedXPCManager registeredControllers]
+ -[AAControllerSharedXPCManager sendMessage:controller:queue:replyHandler:]
+ -[AAControllerSharedXPCManager setConnectionActive:]
+ -[AAControllerSharedXPCManager setInvalidateCalled:]
+ -[AAControllerSharedXPCManager setManagerQueue:]
+ -[AAControllerSharedXPCManager setPendingMessages:]
+ -[AAControllerSharedXPCManager setRegisteredControllers:]
+ -[AAControllerSharedXPCManager unregisterController:]
+ -[AADeviceBatteryInfo reportLowBatteryFromMain]
+ -[AADeviceManager fetchAccessoryFeatureFlagConfigurationsWithError:]
+ -[AADeviceManager fetchAccessoryFeatureFlagConfigurationsWithError:].cold.1
+ -[AADeviceManager fetchAudioAccessoryDeviceForIdentifier:]
+ -[AAHeadphoneActivityProvider .cxx_destruct]
+ -[AAHeadphoneActivityProvider _activate:]
+ -[AAHeadphoneActivityProvider _activate:].cold.1
+ -[AAHeadphoneActivityProvider _activateDirect:]
+ -[AAHeadphoneActivityProvider _activateDirect:].cold.1
+ -[AAHeadphoneActivityProvider _activateXPC:reactivate:]
+ -[AAHeadphoneActivityProvider _activateXPC:reactivate:].cold.1
+ -[AAHeadphoneActivityProvider _activateXPC:reactivate:].cold.2
+ -[AAHeadphoneActivityProvider _ensureXPCStarted]
+ -[AAHeadphoneActivityProvider _ensureXPCStarted].cold.1
+ -[AAHeadphoneActivityProvider _interrupted]
+ -[AAHeadphoneActivityProvider _interrupted].cold.1
+ -[AAHeadphoneActivityProvider _invalidateDirect]
+ -[AAHeadphoneActivityProvider _invalidated]
+ -[AAHeadphoneActivityProvider _invalidated].cold.1
+ -[AAHeadphoneActivityProvider _invalidated].cold.2
+ -[AAHeadphoneActivityProvider _reportError:]
+ -[AAHeadphoneActivityProvider _reportError:].cold.1
+ -[AAHeadphoneActivityProvider activateWithCompletion:]
+ -[AAHeadphoneActivityProvider clientID]
+ -[AAHeadphoneActivityProvider conversationAwarenessStateUpdateHandler]
+ -[AAHeadphoneActivityProvider conversationAwarenessStateUpdated:forDeviceAddress:]
+ -[AAHeadphoneActivityProvider conversationAwarenessStateUpdated:forDeviceAddress:].cold.1
+ -[AAHeadphoneActivityProvider dispatchQueue]
+ -[AAHeadphoneActivityProvider encodeWithCoder:]
+ -[AAHeadphoneActivityProvider getConversationAwarenessStateForDeviceAddress:completion:]
+ -[AAHeadphoneActivityProvider getSleepStateForDeviceAddress:completion:]
+ -[AAHeadphoneActivityProvider headphoneActivityProviderFlags]
+ -[AAHeadphoneActivityProvider initWithCoder:]
+ -[AAHeadphoneActivityProvider init]
+ -[AAHeadphoneActivityProvider interruptionHandler]
+ -[AAHeadphoneActivityProvider invalidate]
+ -[AAHeadphoneActivityProvider invalidationHandler]
+ -[AAHeadphoneActivityProvider isSystemContext]
+ -[AAHeadphoneActivityProvider isSystemContext].cold.1
+ -[AAHeadphoneActivityProvider setClientID:]
+ -[AAHeadphoneActivityProvider setConversationAwarenessStateUpdateHandler:]
+ -[AAHeadphoneActivityProvider setDispatchQueue:]
+ -[AAHeadphoneActivityProvider setHeadphoneActivityProviderFlags:]
+ -[AAHeadphoneActivityProvider setInterruptionHandler:]
+ -[AAHeadphoneActivityProvider setInvalidationHandler:]
+ -[AAHeadphoneActivityProvider setSleepStateUpdateHandler:]
+ -[AAHeadphoneActivityProvider setTestListenerEndpoint:]
+ -[AAHeadphoneActivityProvider sleepStateUpdateHandler]
+ -[AAHeadphoneActivityProvider sleepStateUpdated:sleepTimestamp:forDeviceAddress:]
+ -[AAHeadphoneActivityProvider sleepStateUpdated:sleepTimestamp:forDeviceAddress:].cold.1
+ -[AAHeadphoneActivityProvider testListenerEndpoint]
+ -[AASensorService _sendPTEventToAccessory:value:completion:]
+ -[AASensorService sendPTEventToAccessory:value:completion:]
+ -[AudioAccessoryDevice color]
+ -[AudioAccessoryDevice lastSeenConnectedOnHeadTime]
+ -[AudioAccessoryDevice setColor:]
+ -[AudioAccessoryDevice setLastSeenConnectedOnHeadTime:]
+ -[AudioAccessoryDevice setSmartRoutingVersion:]
+ -[AudioAccessoryDevice setWiredLosslessAudioCapability:]
+ -[AudioAccessoryDevice smartRoutingVersion]
+ -[AudioAccessoryDevice wiredLosslessAudioCapability]
+ -[BTMagicPairingSettings crownRotationDirection]
+ -[BTMagicPairingSettings setCrownRotationDirection:]
+ -[_FeatureFlagRule .cxx_destruct]
+ -[_FeatureFlagRule payloadGenerator]
+ -[_FeatureFlagRule setPayloadGenerator:]
+ -[_FeatureFlagRule setStateDeterminer:]
+ -[_FeatureFlagRule stateDeterminer]
+ GCC_except_table2
+ GCC_except_table22
+ GCC_except_table26
+ GCC_except_table27
+ GCC_except_table40
+ GCC_except_table55
+ GCC_except_table59
+ GCC_except_table67
+ GCC_except_table71
+ GCC_except_table72
+ OBJC_IVAR_$_AA3PDeviceRoutingControl._activateCalled
+ OBJC_IVAR_$_AA3PDeviceRoutingControl._activateCompletion
+ OBJC_IVAR_$_AA3PDeviceRoutingControl._clientID
+ OBJC_IVAR_$_AA3PDeviceRoutingControl._deviceAddress
+ OBJC_IVAR_$_AA3PDeviceRoutingControl._direct
+ OBJC_IVAR_$_AA3PDeviceRoutingControl._dispatchQueue
+ OBJC_IVAR_$_AA3PDeviceRoutingControl._invalidateCalled
+ OBJC_IVAR_$_AA3PDeviceRoutingControl._invalidateDone
+ OBJC_IVAR_$_AA3PDeviceRoutingControl._testListenerEndpoint
+ OBJC_IVAR_$_AA3PDeviceRoutingControl._xpcCnx
+ OBJC_IVAR_$_AAAccessoryFeatureFlagConfiguration._featureFlags
+ OBJC_IVAR_$_AAAccessoryFeatureFlagConfiguration._identifier
+ OBJC_IVAR_$_AAAccessoryFeatureFlagConfiguration._routed
+ OBJC_IVAR_$_AAAccessoryFeatureFlagEntry._coreID
+ OBJC_IVAR_$_AAAccessoryFeatureFlagEntry._featureID
+ OBJC_IVAR_$_AAAccessoryFeatureFlagEntry._payload
+ OBJC_IVAR_$_AAAccessoryFeatureFlagEntry._state
+ OBJC_IVAR_$_AAAccessoryFeatureFlagRules._rulesByFeatureID
+ OBJC_IVAR_$_AAController._registeredWithManager
+ OBJC_IVAR_$_AAController._setFeatureFlagMessageHandler
+ OBJC_IVAR_$_AAControllerSharedXPCManager._connectionActive
+ OBJC_IVAR_$_AAControllerSharedXPCManager._connectionEstablished
+ OBJC_IVAR_$_AAControllerSharedXPCManager._invalidateCalled
+ OBJC_IVAR_$_AAControllerSharedXPCManager._managerQueue
+ OBJC_IVAR_$_AAControllerSharedXPCManager._pendingActivations
+ OBJC_IVAR_$_AAControllerSharedXPCManager._pendingMessages
+ OBJC_IVAR_$_AAControllerSharedXPCManager._registeredControllers
+ OBJC_IVAR_$_AAControllerSharedXPCManager._sharedXPCConnection
+ OBJC_IVAR_$_AAHeadphoneActivityProvider._activateCalled
+ OBJC_IVAR_$_AAHeadphoneActivityProvider._activateCompletion
+ OBJC_IVAR_$_AAHeadphoneActivityProvider._clientID
+ OBJC_IVAR_$_AAHeadphoneActivityProvider._conversationAwarenessStateUpdateHandler
+ OBJC_IVAR_$_AAHeadphoneActivityProvider._direct
+ OBJC_IVAR_$_AAHeadphoneActivityProvider._dispatchQueue
+ OBJC_IVAR_$_AAHeadphoneActivityProvider._headphoneActivityProviderFlags
+ OBJC_IVAR_$_AAHeadphoneActivityProvider._interruptionHandler
+ OBJC_IVAR_$_AAHeadphoneActivityProvider._invalidateCalled
+ OBJC_IVAR_$_AAHeadphoneActivityProvider._invalidateDone
+ OBJC_IVAR_$_AAHeadphoneActivityProvider._invalidationHandler
+ OBJC_IVAR_$_AAHeadphoneActivityProvider._sleepStateUpdateHandler
+ OBJC_IVAR_$_AAHeadphoneActivityProvider._testListenerEndpoint
+ OBJC_IVAR_$_AAHeadphoneActivityProvider._xpcCnx
+ OBJC_IVAR_$_AudioAccessoryDevice._color
+ OBJC_IVAR_$_AudioAccessoryDevice._lastSeenConnectedOnHeadTime
+ OBJC_IVAR_$_AudioAccessoryDevice._smartRoutingVersion
+ OBJC_IVAR_$_AudioAccessoryDevice._wiredLosslessAudioCapability
+ OBJC_IVAR_$_BTMagicPairingSettings._crownRotationDirection
+ OBJC_IVAR_$__FeatureFlagRule._payloadGenerator
+ OBJC_IVAR_$__FeatureFlagRule._stateDeterminer
+ _NSStringFromClass
+ _OBJC_CLASS_$_AA3PDeviceRoutingControl
+ _OBJC_CLASS_$_AAAccessoryFeatureFlagConfiguration
+ _OBJC_CLASS_$_AAAccessoryFeatureFlagEntry
+ _OBJC_CLASS_$_AAAccessoryFeatureFlagRules
+ _OBJC_CLASS_$_AAControllerSharedXPCManager
+ _OBJC_CLASS_$_AAHeadphoneActivityProvider
+ _OBJC_CLASS_$_NSMutableData
+ _OBJC_CLASS_$_NSMutableSet
+ _OBJC_CLASS_$__FeatureFlagRule
+ _OBJC_METACLASS_$_AA3PDeviceRoutingControl
+ _OBJC_METACLASS_$_AAAccessoryFeatureFlagConfiguration
+ _OBJC_METACLASS_$_AAAccessoryFeatureFlagEntry
+ _OBJC_METACLASS_$_AAAccessoryFeatureFlagRules
+ _OBJC_METACLASS_$_AAControllerSharedXPCManager
+ _OBJC_METACLASS_$_AAHeadphoneActivityProvider
+ _OBJC_METACLASS_$__FeatureFlagRule
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ __36-[AADeviceManager _ensureXPCStarted]_block_invoke.57
+ __36-[AASensorService _ensureXPCStarted]_block_invoke.53
+ __38-[AA3PDeviceRoutingControl invalidate]_block_invoke.cold.1
+ __41-[AAHeadphoneActivityProvider _activate:]_block_invoke.cold.1
+ __41-[AAHeadphoneActivityProvider _activate:]_block_invoke.cold.2
+ __41-[AAHeadphoneActivityProvider invalidate]_block_invoke.cold.1
+ __41-[AASystemStateMonitor _ensureXPCStarted]_block_invoke.117
+ __42-[AAAudioSessionControl _ensureXPCStarted]_block_invoke.62
+ __42-[AAControllerSharedXPCManager invalidate]_block_invoke.cold.1
+ __43-[AAController _registerWithSharedManager:]_block_invoke.cold.1
+ __43-[AAController _registerWithSharedManager:]_block_invoke.cold.2
+ __45-[AA3PDeviceRoutingControl _ensureXPCStarted]_block_invoke.32
+ __45-[AA3PDeviceRoutingControl _handleServerDied]_block_invoke.cold.1
+ __46-[AA3PDeviceRoutingControl setProperty:value:]_block_invoke.cold.1
+ __48-[AAHeadphoneActivityProvider _ensureXPCStarted]_block_invoke.88
+ __48-[AAUSBSupportedDeviceManager _ensureXPCStarted]_block_invoke.35
+ __53-[AAControllerSharedXPCManager unregisterController:]_block_invoke.cold.1
+ __53-[AAControllerSharedXPCManager unregisterController:]_block_invoke.cold.2
+ __54-[AAHeadphoneActivityProvider activateWithCompletion:]_block_invoke.cold.1
+ __55-[AAHeadphoneActivityProvider _activateXPC:reactivate:]_block_invoke.44
+ __55-[AAHeadphoneActivityProvider _activateXPC:reactivate:]_block_invoke.cold.1
+ __55-[AAHeadphoneActivityProvider _activateXPC:reactivate:]_block_invoke.cold.2
+ __58-[AADeviceManager fetchAudioAccessoryDeviceForIdentifier:]_block_invoke_2.cold.1
+ __60-[AASensorService _sendPTEventToAccessory:value:completion:]_block_invoke.cold.1
+ __60-[AASensorService _sendPTEventToAccessory:value:completion:]_block_invoke_2.cold.1
+ __61-[AAController requestAllAADeviceInfosWithCompletionHandler:]_block_invoke.cold.1
+ __61-[AAControllerSharedXPCManager _handleConnectionInterruption]_block_invoke.48
+ __62-[AA3PDeviceRoutingControl setInEarState:inEarStateSecondary:]_block_invoke.cold.1
+ __62-[AAController _requestAllAADeviceInfosWithCompletionHandler:]_block_invoke.cold.1
+ __62-[AAController _requestAllAADeviceInfosWithCompletionHandler:]_block_invoke.cold.2
+ __62-[AAController _requestAllAADeviceInfosWithCompletionHandler:]_block_invoke.cold.3
+ __62-[AAControllerSharedXPCManager registerController:completion:]_block_invoke.cold.1
+ __62-[AAControllerSharedXPCManager registerController:completion:]_block_invoke.cold.2
+ __62-[AASystemStateMonitor _connectedDeviceDiscoveryEnsureStarted]_block_invoke.157
+ __62-[AASystemStateMonitor _connectedDeviceDiscoveryEnsureStarted]_block_invoke_2.158
+ __62-[AASystemStateMonitor _connectedDeviceDiscoveryEnsureStarted]_block_invoke_2.158.cold.1
+ __62-[AASystemStateMonitor _connectedDeviceDiscoveryEnsureStarted]_block_invoke_2.158.cold.2
+ __64-[AASystemStateMonitor fetchHealthKitDataWriteAllowedForDevice:]_block_invoke.134
+ __64-[AASystemStateMonitor fetchHealthKitDataWriteAllowedForDevice:]_block_invoke.134.cold.1
+ __68-[AADeviceManager fetchAccessoryFeatureFlagConfigurationsWithError:]_block_invoke.193
+ __68-[AADeviceManager fetchAccessoryFeatureFlagConfigurationsWithError:]_block_invoke.193.cold.1
+ __68-[AADeviceManager fetchAccessoryFeatureFlagConfigurationsWithError:]_block_invoke.cold.1
+ __72-[AAHeadphoneActivityProvider getSleepStateForDeviceAddress:completion:]_block_invoke.cold.1
+ __72-[AAHeadphoneActivityProvider getSleepStateForDeviceAddress:completion:]_block_invoke_2.cold.1
+ __74-[AAControllerSharedXPCManager sendMessage:controller:queue:replyHandler:]_block_invoke.12
+ __74-[AAControllerSharedXPCManager sendMessage:controller:queue:replyHandler:]_block_invoke.cold.1
+ __75-[AAController sendPTEventMessage:destinationIdentifier:completionHandler:]_block_invoke.cold.1
+ __75-[AAControllerSharedXPCManager _sendMessage:controller:queue:replyHandler:]_block_invoke_2.cold.1
+ __79-[AAController sendFeatureFlagMessage:destinationIdentifier:completionHandler:]_block_invoke.cold.1
+ __88-[AAHeadphoneActivityProvider getConversationAwarenessStateForDeviceAddress:completion:]_block_invoke.cold.1
+ __88-[AAHeadphoneActivityProvider getConversationAwarenessStateForDeviceAddress:completion:]_block_invoke_2.cold.1
+ __88-[AAHeadphoneActivityProvider getConversationAwarenessStateForDeviceAddress:completion:]_block_invoke_3.cold.1
+ __OBJC_$_CLASS_METHODS_AA3PDeviceRoutingControl
+ __OBJC_$_CLASS_METHODS_AAAccessoryFeatureFlagConfiguration
+ __OBJC_$_CLASS_METHODS_AAAccessoryFeatureFlagEntry
+ __OBJC_$_CLASS_METHODS_AAAccessoryFeatureFlagRules
+ __OBJC_$_CLASS_METHODS_AAControllerSharedXPCManager
+ __OBJC_$_CLASS_METHODS_AAHeadphoneActivityProvider
+ __OBJC_$_CLASS_PROP_LIST_AA3PDeviceRoutingControl
+ __OBJC_$_CLASS_PROP_LIST_AAAccessoryFeatureFlagConfiguration
+ __OBJC_$_CLASS_PROP_LIST_AAAccessoryFeatureFlagEntry
+ __OBJC_$_CLASS_PROP_LIST_AAHeadphoneActivityProvider
+ __OBJC_$_INSTANCE_METHODS_AA3PDeviceRoutingControl
+ __OBJC_$_INSTANCE_METHODS_AAAccessoryFeatureFlagConfiguration
+ __OBJC_$_INSTANCE_METHODS_AAAccessoryFeatureFlagEntry
+ __OBJC_$_INSTANCE_METHODS_AAAccessoryFeatureFlagRules
+ __OBJC_$_INSTANCE_METHODS_AAControllerSharedXPCManager
+ __OBJC_$_INSTANCE_METHODS_AAHeadphoneActivityProvider
+ __OBJC_$_INSTANCE_METHODS__FeatureFlagRule
+ __OBJC_$_INSTANCE_VARIABLES_AA3PDeviceRoutingControl
+ __OBJC_$_INSTANCE_VARIABLES_AAAccessoryFeatureFlagConfiguration
+ __OBJC_$_INSTANCE_VARIABLES_AAAccessoryFeatureFlagEntry
+ __OBJC_$_INSTANCE_VARIABLES_AAAccessoryFeatureFlagRules
+ __OBJC_$_INSTANCE_VARIABLES_AAControllerSharedXPCManager
+ __OBJC_$_INSTANCE_VARIABLES_AAHeadphoneActivityProvider
+ __OBJC_$_INSTANCE_VARIABLES__FeatureFlagRule
+ __OBJC_$_PROP_LIST_AA3PDeviceRoutingControl
+ __OBJC_$_PROP_LIST_AAAccessoryFeatureFlagConfiguration
+ __OBJC_$_PROP_LIST_AAAccessoryFeatureFlagEntry
+ __OBJC_$_PROP_LIST_AAControllerSharedXPCManager
+ __OBJC_$_PROP_LIST_AAHeadphoneActivityProvider
+ __OBJC_$_PROP_LIST__FeatureFlagRule
+ __OBJC_CLASS_PROTOCOLS_$_AA3PDeviceRoutingControl
+ __OBJC_CLASS_PROTOCOLS_$_AAAccessoryFeatureFlagConfiguration
+ __OBJC_CLASS_PROTOCOLS_$_AAAccessoryFeatureFlagEntry
+ __OBJC_CLASS_PROTOCOLS_$_AAHeadphoneActivityProvider
+ __OBJC_CLASS_RO_$_AA3PDeviceRoutingControl
+ __OBJC_CLASS_RO_$_AAAccessoryFeatureFlagConfiguration
+ __OBJC_CLASS_RO_$_AAAccessoryFeatureFlagEntry
+ __OBJC_CLASS_RO_$_AAAccessoryFeatureFlagRules
+ __OBJC_CLASS_RO_$_AAControllerSharedXPCManager
+ __OBJC_CLASS_RO_$_AAHeadphoneActivityProvider
+ __OBJC_CLASS_RO_$__FeatureFlagRule
+ __OBJC_METACLASS_RO_$_AA3PDeviceRoutingControl
+ __OBJC_METACLASS_RO_$_AAAccessoryFeatureFlagConfiguration
+ __OBJC_METACLASS_RO_$_AAAccessoryFeatureFlagEntry
+ __OBJC_METACLASS_RO_$_AAAccessoryFeatureFlagRules
+ __OBJC_METACLASS_RO_$_AAControllerSharedXPCManager
+ __OBJC_METACLASS_RO_$_AAHeadphoneActivityProvider
+ __OBJC_METACLASS_RO_$__FeatureFlagRule
+ ___38-[AA3PDeviceRoutingControl invalidate]_block_invoke
+ ___41-[AAHeadphoneActivityProvider _activate:]_block_invoke
+ ___41-[AAHeadphoneActivityProvider invalidate]_block_invoke
+ ___42-[AAControllerSharedXPCManager invalidate]_block_invoke
+ ___43+[AAAccessoryFeatureFlagRules defaultRules]_block_invoke
+ ___43-[AA3PDeviceRoutingControl isSystemContext]_block_invoke
+ ___43-[AAController _registerWithSharedManager:]_block_invoke
+ ___45+[AAControllerSharedXPCManager sharedManager]_block_invoke
+ ___45-[AA3PDeviceRoutingControl _ensureXPCStarted]_block_invoke
+ ___45-[AA3PDeviceRoutingControl _handleServerDied]_block_invoke
+ ___46-[AA3PDeviceRoutingControl setProperty:value:]_block_invoke
+ ___46-[AAHeadphoneActivityProvider isSystemContext]_block_invoke
+ ___47-[AAHeadphoneActivityProvider _activateDirect:]_block_invoke
+ ___47-[AAHeadphoneActivityProvider _activateDirect:]_block_invoke_2
+ ___48-[AAHeadphoneActivityProvider _ensureXPCStarted]_block_invoke
+ ___48-[AAHeadphoneActivityProvider _invalidateDirect]_block_invoke
+ ___48-[AAHeadphoneActivityProvider _invalidateDirect]_block_invoke_2
+ ___53-[AAControllerSharedXPCManager unregisterController:]_block_invoke
+ ___54-[AAControllerSharedXPCManager _distributeXPCMessage:]_block_invoke
+ ___54-[AAHeadphoneActivityProvider activateWithCompletion:]_block_invoke
+ ___55-[AAHeadphoneActivityProvider _activateXPC:reactivate:]_block_invoke
+ ___57+[AAAccessoryFeatureFlagConfiguration createQueryMessage]_block_invoke
+ ___57-[AAControllerSharedXPCManager _activateSharedConnection]_block_invoke
+ ___58-[AAController _setFeatureFlagMessageReceived:fromDevice:]_block_invoke
+ ___58-[AADeviceManager fetchAudioAccessoryDeviceForIdentifier:]_block_invoke
+ ___58-[AADeviceManager fetchAudioAccessoryDeviceForIdentifier:]_block_invoke_2
+ ___59-[AASensorService sendPTEventToAccessory:value:completion:]_block_invoke
+ ___60-[AASensorService _sendPTEventToAccessory:value:completion:]_block_invoke
+ ___60-[AASensorService _sendPTEventToAccessory:value:completion:]_block_invoke_2
+ ___61-[AAController requestAllAADeviceInfosWithCompletionHandler:]_block_invoke
+ ___61-[AAControllerSharedXPCManager _handleConnectionInterruption]_block_invoke
+ ___61-[AAControllerSharedXPCManager _handleConnectionInvalidation]_block_invoke
+ ___62-[AA3PDeviceRoutingControl setInEarState:inEarStateSecondary:]_block_invoke
+ ___62-[AAController _requestAllAADeviceInfosWithCompletionHandler:]_block_invoke
+ ___62-[AAController _requestAllAADeviceInfosWithCompletionHandler:]_block_invoke_2
+ ___62-[AAControllerSharedXPCManager registerController:completion:]_block_invoke
+ ___68-[AADeviceManager fetchAccessoryFeatureFlagConfigurationsWithError:]_block_invoke
+ ___70-[AAControllerSharedXPCManager _ensureSharedConnectionWithCompletion:]_block_invoke
+ ___72-[AAHeadphoneActivityProvider getSleepStateForDeviceAddress:completion:]_block_invoke
+ ___72-[AAHeadphoneActivityProvider getSleepStateForDeviceAddress:completion:]_block_invoke_2
+ ___72-[AAHeadphoneActivityProvider getSleepStateForDeviceAddress:completion:]_block_invoke_3
+ ___74-[AAControllerSharedXPCManager sendMessage:controller:queue:replyHandler:]_block_invoke
+ ___74-[AAControllerSharedXPCManager sendMessage:controller:queue:replyHandler:]_block_invoke_2
+ ___75-[AAController sendPTEventMessage:destinationIdentifier:completionHandler:]_block_invoke
+ ___75-[AAControllerSharedXPCManager _sendMessage:controller:queue:replyHandler:]_block_invoke
+ ___75-[AAControllerSharedXPCManager _sendMessage:controller:queue:replyHandler:]_block_invoke_2
+ ___79-[AAController sendFeatureFlagMessage:destinationIdentifier:completionHandler:]_block_invoke
+ ___88-[AAHeadphoneActivityProvider getConversationAwarenessStateForDeviceAddress:completion:]_block_invoke
+ ___88-[AAHeadphoneActivityProvider getConversationAwarenessStateForDeviceAddress:completion:]_block_invoke_2
+ ___88-[AAHeadphoneActivityProvider getConversationAwarenessStateForDeviceAddress:completion:]_block_invoke_3
+ ____addDefaultRules_block_invoke
+ ___block_descriptor_32_e5_B8?0l
+ ___block_descriptor_40_e8_32bs_e20_v20?0C8"NSError"12l
+ ___block_descriptor_40_e8_32bs_e31_v28?0C8"NSDate"12"NSError"20l
+ ___block_descriptor_40_e8_32bs_e36_B24?0Q8"NSObject<OS_xpc_object>"16l
+ ___block_descriptor_40_e8_32bs_e5_v8?0l
+ ___block_descriptor_40_e8_32r_e17_v16?0"NSError"8l
+ ___block_descriptor_40_e8_32w_e33_v16?0"NSObject<OS_xpc_object>"8l
+ ___block_descriptor_48_e8_32r40r_e34_v24?0"NSDictionary"8"NSError"16l
+ ___block_descriptor_48_e8_32s40bs_e33_v16?0"NSObject<OS_xpc_object>"8l
+ ___block_descriptor_56_e8_32s40s48bs_e33_v16?0"NSObject<OS_xpc_object>"8l
+ ___block_descriptor_72_e8_32s40s48s56s64bs_e5_v8?0l
+ ___copy_helper_block_e8_32r40r
+ ___copy_helper_block_e8_32s40s48s56s64b
+ ___copy_helper_block_e8_32w
+ ___destroy_helper_block_e8_32r40r
+ ___destroy_helper_block_e8_32s40s48s56s64s
+ ___destroy_helper_block_e8_32w
+ __block_literal_global.114
+ __block_literal_global.115
+ __block_literal_global.121
+ __block_literal_global.132
+ __block_literal_global.149
+ __block_literal_global.152
+ __block_literal_global.174
+ __block_literal_global.177
+ __block_literal_global.185
+ __block_literal_global.42
+ _dispatch_after
+ _dispatch_time
+ _gLogCategory_AA3PDeviceRoutingControl
+ _gLogCategory_AAAccessoryFeatureFlagConfiguration
+ _gLogCategory_AAAccessoryFeatureFlagRules
+ _gLogCategory_AAControllerSharedXPCManager
+ _gLogCategory_AAHeadphoneActivityProvider
+ _objc_copyWeak
+ _objc_destroyWeak
+ _objc_initWeak
+ _objc_loadWeakRetained
+ _objc_msgSend$_activateSharedConnection
+ _objc_msgSend$_applyConfigurationUpdate:
+ _objc_msgSend$_distributeXPCMessage:
+ _objc_msgSend$_ensureSharedConnectionWithCompletion:
+ _objc_msgSend$_handleActivationReply:
+ _objc_msgSend$_handleConnectionInterruption
+ _objc_msgSend$_handleConnectionInvalidation
+ _objc_msgSend$_handleXPCEvent:
+ _objc_msgSend$_invalidateConnection
+ _objc_msgSend$_isConfigurationUpdateMessageValid:
+ _objc_msgSend$_processPendingMessages
+ _objc_msgSend$_registerWithSharedManager:
+ _objc_msgSend$_requestAllAADeviceInfosWithCompletionHandler:
+ _objc_msgSend$_sendMessage:controller:queue:replyHandler:
+ _objc_msgSend$_sendPTEventToAccessory:value:completion:
+ _objc_msgSend$_setFeatureFlagMessageReceived:fromDevice:
+ _objc_msgSend$activateHeadphoneActivityProvider:completion:
+ _objc_msgSend$addRuleForFeatureID:stateDeterminer:
+ _objc_msgSend$appendBytes:length:
+ _objc_msgSend$appendData:
+ _objc_msgSend$appendMessageToBuffer:
+ _objc_msgSend$colorCodeBest
+ _objc_msgSend$colorFlags
+ _objc_msgSend$connectedServices
+ _objc_msgSend$containsObject:
+ _objc_msgSend$coreID
+ _objc_msgSend$date
+ _objc_msgSend$decodeObjectOfClasses:forKey:
+ _objc_msgSend$deviceInfoChangeHandler
+ _objc_msgSend$deviceManagerFetchAccessoryFeatureFlagConfiguration:
+ _objc_msgSend$deviceManagerFetchAudioAccessoryDeviceForIdentifier:deviceHandler:
+ _objc_msgSend$featureFlags
+ _objc_msgSend$featureID
+ _objc_msgSend$getConversationAwarenessStateForDeviceAddress:btAddress:completion:
+ _objc_msgSend$getSleepStateForDeviceAddress:btAddress:completion:
+ _objc_msgSend$headphoneActivityProviderActivate:completion:
+ _objc_msgSend$initWithCapacity:
+ _objc_msgSend$initWithFeatureID:coreID:state:payload:
+ _objc_msgSend$interruptionHandler
+ _objc_msgSend$invalidateHeadphoneActivityProvider:completion:
+ _objc_msgSend$invalidationHandler
+ _objc_msgSend$messageSize
+ _objc_msgSend$numberWithUnsignedChar:
+ _objc_msgSend$objectForKey:
+ _objc_msgSend$payloadGenerator
+ _objc_msgSend$productColorAssetExists:withColor:
+ _objc_msgSend$productHasColors:isCase:
+ _objc_msgSend$registerController:completion:
+ _objc_msgSend$reportLowBatteryFromMain
+ _objc_msgSend$sendMessage:controller:queue:replyHandler:
+ _objc_msgSend$sensorServiceSendPTEvent:value:completion:
+ _objc_msgSend$set3PDeviceInEarState:inEarStatePrimary:inEarStateSecondary:
+ _objc_msgSend$set3PDeviceProperty:property:value:
+ _objc_msgSend$setLastSeenConnectedOnHeadTime:
+ _objc_msgSend$setPayloadGenerator:
+ _objc_msgSend$setSmartRoutingVersion:
+ _objc_msgSend$setStateDeterminer:
+ _objc_msgSend$setWiredLosslessAudioCapability:
+ _objc_msgSend$setWithArray:
+ _objc_msgSend$sharedManager
+ _objc_msgSend$smartRoutingVersion
+ _objc_msgSend$stateDeterminer
+ _objc_msgSend$unregisterController:
+ _objc_msgSend$unsignedCharValue
+ _objc_msgSend$wiredLosslessAudioCapability
+ _xpc_array_get_count
+ _xpc_copy
+ createQueryMessage.onceToken
+ createQueryMessage.result
+ defaultRules.onceToken
+ defaultRules.rules
+ sharedManager.sOnceToken
+ sharedManager.sSharedManager
- +[AAAssetHelper _productColorAssetExists:withColor:]
- -[AAController _activateXPC:]
- -[AAController _activateXPC:].cold.1
- -[AAController _activateXPCCompleted:]
- -[AAController _activateXPCCompleted:].cold.1
- -[AAController _activateXPCCompleted:].cold.2
- -[AAController _activate]
- -[AAController _ensureXPCStarted]
- -[AAController coreBluetoothInternalFlag]
- -[AAController setCoreBluetoothInternalFlag:]
- -[AAController xpcReceivedMessage:].cold.2
- -[AAController xpcReceivedMessage:].cold.3
- GCC_except_table11
- GCC_except_table17
- GCC_except_table21
- GCC_except_table24
- GCC_except_table44
- GCC_except_table52
- GCC_except_table56
- GCC_except_table60
- GCC_except_table64
- OBJC_IVAR_$_AAController._activateCompletion
- OBJC_IVAR_$_AAController._coreBluetoothInternalFlag
- OBJC_IVAR_$_AAController._xpcCnx
- __36-[AADeviceManager _ensureXPCStarted]_block_invoke.51
- __36-[AASensorService _ensureXPCStarted]_block_invoke.47
- __41-[AASystemStateMonitor _ensureXPCStarted]_block_invoke.93
- __42-[AAAudioSessionControl _ensureXPCStarted]_block_invoke.56
- __48-[AAUSBSupportedDeviceManager _ensureXPCStarted]_block_invoke.29
- __62-[AASystemStateMonitor _connectedDeviceDiscoveryEnsureStarted]_block_invoke.133
- __62-[AASystemStateMonitor _connectedDeviceDiscoveryEnsureStarted]_block_invoke_2.134
- __62-[AASystemStateMonitor _connectedDeviceDiscoveryEnsureStarted]_block_invoke_2.134.cold.1
- __62-[AASystemStateMonitor _connectedDeviceDiscoveryEnsureStarted]_block_invoke_2.134.cold.2
- __64-[AASystemStateMonitor fetchHealthKitDataWriteAllowedForDevice:]_block_invoke.110
- __64-[AASystemStateMonitor fetchHealthKitDataWriteAllowedForDevice:]_block_invoke.110.cold.1
- ___29-[AAController _activateXPC:]_block_invoke
- ___33-[AAController _ensureXPCStarted]_block_invoke
- ___38-[AAController _activateXPCCompleted:]_block_invoke
- ___block_descriptor_40_e8_32s_e36_B24?0Q8"NSObject<OS_xpc_object>"16l
- ___block_descriptor_48_e8_32s40s_e33_v16?0"NSObject<OS_xpc_object>"8l
- __block_literal_global.108
- __block_literal_global.125
- __block_literal_global.128
- __block_literal_global.150
- __block_literal_global.153
- __block_literal_global.157
- __block_literal_global.90
- _objc_msgSend$_activateXPCCompleted:
- _objc_msgSend$_productColorAssetExists:withColor:
- _objc_retainAutoreleaseReturnValue
- _xpc_connection_copy_invalidation_reason
- _xpc_dictionary_get_array

```

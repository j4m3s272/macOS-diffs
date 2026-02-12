## CoreBluetooth

> `/System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth`

```diff

-192.7.0.0.0
-  __TEXT.__text: 0xbf888
-  __TEXT.__auth_stubs: 0x1200
-  __TEXT.__objc_methlist: 0xa08c
-  __TEXT.__const: 0x276b
-  __TEXT.__oslogstring: 0x2b01
-  __TEXT.__cstring: 0x155f4
-  __TEXT.__gcc_except_tab: 0x2fdc
+193.9.0.2.0
+  __TEXT.__text: 0xb8124
+  __TEXT.__auth_stubs: 0x11c0
+  __TEXT.__objc_methlist: 0x987c
+  __TEXT.__const: 0x2763
+  __TEXT.__oslogstring: 0x265e
+  __TEXT.__cstring: 0x1475b
+  __TEXT.__gcc_except_tab: 0x2d3c
   __TEXT.__ustring: 0x82
-  __TEXT.__unwind_info: 0x2388
+  __TEXT.__unwind_info: 0x21e8
   __TEXT.__eh_frame: 0x98
-  __TEXT.__objc_classname: 0x7ed
-  __TEXT.__objc_methname: 0x16c15
-  __TEXT.__objc_methtype: 0x252e
-  __TEXT.__objc_stubs: 0xb7a0
-  __DATA_CONST.__got: 0x3a8
-  __DATA_CONST.__const: 0x49d8
-  __DATA_CONST.__objc_classlist: 0x230
+  __TEXT.__objc_classname: 0x710
+  __TEXT.__objc_methname: 0x15799
+  __TEXT.__objc_methtype: 0x23df
+  __TEXT.__objc_stubs: 0xb140
+  __DATA_CONST.__got: 0x378
+  __DATA_CONST.__const: 0x45c0
+  __DATA_CONST.__objc_classlist: 0x1e8
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0xe8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5018
+  __DATA_CONST.__objc_selrefs: 0x4be8
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x158
+  __DATA_CONST.__objc_superrefs: 0x128
   __DATA_CONST.__objc_arraydata: 0x130
-  __AUTH_CONST.__auth_got: 0x910
+  __AUTH_CONST.__auth_got: 0x8f0
   __AUTH_CONST.__auth_ptr: 0x18
-  __AUTH_CONST.__const: 0x1390
-  __AUTH_CONST.__cfstring: 0xe040
-  __AUTH_CONST.__objc_const: 0x11da8
+  __AUTH_CONST.__const: 0x1340
+  __AUTH_CONST.__cfstring: 0xcae0
+  __AUTH_CONST.__objc_const: 0x10f08
   __AUTH_CONST.__objc_intobj: 0x918
   __AUTH_CONST.__objc_dictobj: 0xf0
   __AUTH_CONST.__objc_arrayobj: 0x30
-  __DATA.__objc_ivar: 0xf70
+  __DATA.__objc_ivar: 0xeac
   __DATA.__data: 0xe68
   __DATA.__common: 0x8
-  __DATA_DIRTY.__objc_data: 0x15e0
+  __DATA_DIRTY.__objc_data: 0x1310
   __DATA_DIRTY.__data: 0x190
   __DATA_DIRTY.__common: 0x10
   __DATA_DIRTY.__bss: 0x138

   - /System/Library/PrivateFrameworks/TCC.framework/Versions/A/TCC
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 55A87FCA-E6C1-35A4-8F4A-7A8456C5A7C5
-  Functions: 4296
-  Symbols:   9273
+  UUID: 6849218A-4E40-3AF7-A01D-69845F91410F
+  Functions: 4118
+  Symbols:   8801
   CStrings:  0
 
Symbols:
+ -[CBPeripheral isConnectedToSystem].295
+ GCC_except_table38
+ GCC_except_table55
+ __66-[CBCentralManager retrievePeripheralsWithIdentifiers:completion:]_block_invoke.117
+ __block_literal_global.792
- -[CBCentralManager _handleLEAudioXpcEvents:]
- -[CBCentralManager _handleLEAudioXpcEvents:].cold.1
- -[CBCentralManager _handleLEAudioXpcEvents:].cold.2
- -[CBCentralManager _handleLEAudioXpcEvents:].cold.3
- -[CBCentralManager _handleLEAudioXpcEvents:].cold.4
- -[CBCentralManager audioSessions]
- -[CBCentralManager changeMicrophoneGainSettingForSession:forAudioInputType:withMicGain:withResponse:]
- -[CBCentralManager changeVolumeForSession:withVolume:withResponse:]
- -[CBCentralManager changeVolumeMuteStateForSession:withVolumeMuteState:withResponse:]
- -[CBCentralManager changeVolumeOffsetForSession:toLocation:withVolumeOffSet:withResponse:]
- -[CBCentralManager cisConnectEvent]
- -[CBCentralManager cisDisconnectEvent]
- -[CBCentralManager connectCIS:]
- -[CBCentralManager createSessionEvent:withMsg:]
- -[CBCentralManager createSessionEvent:withMsg:].cold.1
- -[CBCentralManager createXPCForLEAudio]
- -[CBCentralManager createXPCForLEAudio].cold.1
- -[CBCentralManager createXPCForLEAudio].cold.2
- -[CBCentralManager createXPCForLEAudio].cold.3
- -[CBCentralManager disconnectCIS:]
- -[CBCentralManager handleActivePresetUpdated:]
- -[CBCentralManager handleConnectCISComplete:]
- -[CBCentralManager handleConnectLEAudioComplete:]
- -[CBCentralManager handleDisconnectCISComplete:]
- -[CBCentralManager handleFeaturesUpdated:]
- -[CBCentralManager handleLEAudioMsg:]
- -[CBCentralManager handleLEAudioMsg:].cold.1
- -[CBCentralManager handleLEAudioMsg:].cold.2
- -[CBCentralManager handleLEAudioMsg:].cold.3
- -[CBCentralManager handleLEAudioMsg:].cold.4
- -[CBCentralManager handleLEAudioSessionEvents:]
- -[CBCentralManager handleLEAudioSessionEvents:].cold.1
- -[CBCentralManager handleLEAudioXpcInterrupted]
- -[CBCentralManager handleLEAudioXpcInterrupted].cold.1
- -[CBCentralManager handleLEAudioXpcInvalid]
- -[CBCentralManager handleLEAudioXpcInvalid].cold.1
- -[CBCentralManager handleMicrophoneGainUpdated:]
- -[CBCentralManager handleMicrophoneMuteUpdated:]
- -[CBCentralManager handlePresetNameUpdated:]
- -[CBCentralManager handlePresetsUpdated:]
- -[CBCentralManager handleRemoveCIGComplete:]
- -[CBCentralManager handleSessionCompleted:]
- -[CBCentralManager handleSessionCompleted:].cold.1
- -[CBCentralManager handleSessionMicrophoneGainUpdated:]
- -[CBCentralManager handleSessionMicrophoneGainUpdated:].cold.1
- -[CBCentralManager handleSessionMicrophoneMuteUpdated:]
- -[CBCentralManager handleSessionMicrophoneMuteUpdated:].cold.1
- -[CBCentralManager handleSessionVolumeMuteUpdated:]
- -[CBCentralManager handleSessionVolumeMuteUpdated:].cold.1
- -[CBCentralManager handleSessionVolumeOffsetUpdated:]
- -[CBCentralManager handleSessionVolumeOffsetUpdated:].cold.1
- -[CBCentralManager handleSessionVolumeUpdated:]
- -[CBCentralManager handleSessionVolumeUpdated:].cold.1
- -[CBCentralManager handleSetupCIGComplete:]
- -[CBCentralManager handleSetupCIGComplete:].cold.1
- -[CBCentralManager handleSetupCIGComplete:].cold.2
- -[CBCentralManager handleVolumeInputGainUpdated:]
- -[CBCentralManager handleVolumeMuteUpdated:]
- -[CBCentralManager handleVolumeOffsetUpdated:]
- -[CBCentralManager handleVolumeUpdated:]
- -[CBCentralManager initCISCentral]
- -[CBCentralManager leAudioEventHandler]
- -[CBCentralManager registerLEAudioClient]
- -[CBCentralManager removeCIG:completion:]
- -[CBCentralManager removeCIGCompletion]
- -[CBCentralManager sendLEAudioMsg:args:completion:]
- -[CBCentralManager sendLEAudioMsg:args:completion:].cold.1
- -[CBCentralManager setCisConnectEvent:]
- -[CBCentralManager setCisDisconnectEvent:]
- -[CBCentralManager setLeAudioEventHandler:]
- -[CBCentralManager setMicrophoneMuteStateForSession:withMicMuteState:withResponse:]
- -[CBCentralManager setRemoveCIGCompletion:]
- -[CBCentralManager setSetupCIGCompletion:]
- -[CBCentralManager setupCIG:completion:]
- -[CBCentralManager setupCIGCompletion]
- -[CBCentralManager startLEAudioXPC]
- -[CBCoordinatedMemberInfo memberRank]
- -[CBCoordinatedMemberInfo setMemberRank:]
- -[CBCoordinatedSetInfo .cxx_destruct]
- -[CBCoordinatedSetInfo connectedIdentifiers]
- -[CBCoordinatedSetInfo copyWithZone:]
- -[CBCoordinatedSetInfo initWithInfo:withSize:]
- -[CBCoordinatedSetInfo setConnectedIdentifiers:]
- -[CBCoordinatedSetInfo setName]
- -[CBCoordinatedSetInfo setSetName:]
- -[CBCoordinatedSetInfo setSetSize:]
- -[CBCoordinatedSetInfo setSize]
- -[CBISOReadRequest .cxx_destruct]
- -[CBISOReadRequest completionHandler]
- -[CBISOReadRequest data]
- -[CBISOReadRequest error]
- -[CBISOReadRequest missedReads]
- -[CBISOReadRequest setCompletionHandler:]
- -[CBISOReadRequest setData:]
- -[CBISOReadRequest setError:]
- -[CBISOReadRequest setMissedReads:]
- -[CBISOWriteRequest .cxx_destruct]
- -[CBISOWriteRequest completionHandler]
- -[CBISOWriteRequest data]
- -[CBISOWriteRequest error]
- -[CBISOWriteRequest setCompletionHandler:]
- -[CBISOWriteRequest setData:]
- -[CBISOWriteRequest setError:]
- -[CBISOWriteRequest setStream:]
- -[CBISOWriteRequest stream]
- -[CBLEAudioHearingAidPreset .cxx_destruct]
- -[CBLEAudioHearingAidPreset initWithValues:withProperty:withName:]
- -[CBLEAudioHearingAidPreset isAvailable]
- -[CBLEAudioHearingAidPreset isWritable]
- -[CBLEAudioHearingAidPreset presetIndex]
- -[CBLEAudioHearingAidPreset presetName]
- -[CBLEAudioHearingAidUpdateEvent .cxx_destruct]
- -[CBLEAudioHearingAidUpdateEvent activePreset]
- -[CBLEAudioHearingAidUpdateEvent initWithEventType:]
- -[CBLEAudioHearingAidUpdateEvent initWithValue:withValue:]
- -[CBLEAudioHearingAidUpdateEvent presetResults]
- -[CBLEAudioHearingAidUpdateEvent setActivePreset:]
- -[CBLEAudioHearingAidUpdateEvent setPresetResults:]
- -[CBLEAudioPeripheralUpdateEvent .cxx_destruct]
- -[CBLEAudioPeripheralUpdateEvent error]
- -[CBLEAudioPeripheralUpdateEvent eventType]
- -[CBLEAudioPeripheralUpdateEvent initWithError:withError:]
- -[CBLEAudioPeripheralUpdateEvent initWithEventType:]
- -[CBLEAudioPeripheralUpdateEvent initWithValue:withValue:]
- -[CBLEAudioPeripheralUpdateEvent updatedValue]
- -[CBLEAudioSessionEvent .cxx_destruct]
- -[CBLEAudioSessionEvent error]
- -[CBLEAudioSessionEvent eventType]
- -[CBLEAudioSessionEvent initWithEventType:withError:]
- -[CBLEAudioSessionEvent sessionInfo]
- -[CBLEAudioSessionEvent setError:]
- -[CBLEAudioSessionEvent setSessionInfo:]
- -[CBLEAudioSessionEvent setUpdatedValue:]
- -[CBLEAudioSessionEvent updatedValue]
- -[CBLEAudioSessionInfo .cxx_destruct]
- -[CBLEAudioSessionInfo audioSessionIdentifier]
- -[CBLEAudioSessionInfo connectedIdentifiers]
- -[CBLEAudioSessionInfo coordinatedSetInfo]
- -[CBLEAudioSessionInfo copyWithZone:]
- -[CBLEAudioSessionInfo initWithInfo:withSessionId:withState:withCoordIds:withLocation:]
- -[CBLEAudioSessionInfo initWithSession:]
- -[CBLEAudioSessionInfo locations]
- -[CBLEAudioSessionInfo retrieveConnectedLEAudioPeripheralIdentifiers]
- -[CBLEAudioSessionInfo sessionState]
- -[CBPeripheral deviceType]
- -[CBPeripheral dynamicPresets]
- -[CBPeripheral handleLEAudioActivePresetUpdated:]
- -[CBPeripheral handleLEAudioActivePresetUpdated:].cold.1
- -[CBPeripheral handleLEAudioConnected:]
- -[CBPeripheral handleLEAudioConnected:].cold.1
- -[CBPeripheral handleLEAudioEvents:]
- -[CBPeripheral handleLEAudioEvents:].cold.1
- -[CBPeripheral handleLEAudioEvents:].cold.2
- -[CBPeripheral handleLEAudioEvents:].cold.3
- -[CBPeripheral handleLEAudioHearingAidFeaturesUpdated:]
- -[CBPeripheral handleLEAudioHearingAidFeaturesUpdated:].cold.1
- -[CBPeripheral handleLEAudioMicrophoneGainUpdated:]
- -[CBPeripheral handleLEAudioMicrophoneGainUpdated:].cold.1
- -[CBPeripheral handleLEAudioMicrophoneMuteUpdated:]
- -[CBPeripheral handleLEAudioMicrophoneMuteUpdated:].cold.1
- -[CBPeripheral handleLEAudioMsg:args:]
- -[CBPeripheral handleLEAudioMsg:args:].cold.1
- -[CBPeripheral handleLEAudioMsg:args:].cold.2
- -[CBPeripheral handleLEAudioPresetNameUpdated:]
- -[CBPeripheral handleLEAudioPresetNameUpdated:].cold.1
- -[CBPeripheral handleLEAudioPresetUpdated:]
- -[CBPeripheral handleLEAudioPresetUpdated:].cold.1
- -[CBPeripheral handleLEAudioVolumeGainUpdated:]
- -[CBPeripheral handleLEAudioVolumeGainUpdated:].cold.1
- -[CBPeripheral handleLEAudioVolumeMuteUpdated:]
- -[CBPeripheral handleLEAudioVolumeMuteUpdated:].cold.1
- -[CBPeripheral handleLEAudioVolumeOffsetUpdated:]
- -[CBPeripheral handleLEAudioVolumeOffsetUpdated:].cold.1
- -[CBPeripheral handleLEAudioVolumeUpdated:]
- -[CBPeripheral handleLEAudioVolumeUpdated:].cold.1
- -[CBPeripheral hearingAidType]
- -[CBPeripheral independentPresets]
- -[CBPeripheral isConnectedToSystem].408
- -[CBPeripheral location]
- -[CBPeripheral presetSyncSupported]
- -[CBPeripheral readPresets:]
- -[CBPeripheral sendLEAudioMsg:args:completion:]
- -[CBPeripheral setActivePreset:OptionalPresetIndex:withResponse:]
- -[CBPeripheral setLEAudioDeviceType:]
- -[CBPeripheral setLEAudioLocation:]
- -[CBPeripheral setMicrophoneMute:withResponse:]
- -[CBPeripheral setUpdateHandler:]
- -[CBPeripheral setVolume:withResponse:]
- -[CBPeripheral setVolumeMute:withResponse:]
- -[CBPeripheral setVolumeOffSet:withOffSetValue:withResponse:]
- -[CBPeripheral updateHandler]
- -[CBPeripheral writablePresets]
- -[CBPeripheral writeMicrophoneAudioInput:forAudioInputType:withOptionalGain:withResponse:]
- -[CBPeripheral writePresetName:withName:withResponse:]
- -[CBPeripheral writeVolumeAudioInput:forAudioInputType:withOptionalGain:withResponse:]
- -[CBPeripheralManager cisPeripheralConnectEvent]
- -[CBPeripheralManager cisPeripheralDisconnectEvent]
- -[CBPeripheralManager disconnectCISPeripheral:]
- -[CBPeripheralManager handleConnectCISPeripheralComplete:]
- -[CBPeripheralManager handleDisconnectCISPeripheralComplete:]
- -[CBPeripheralManager handleIncomingCISConnectionRequest:]
- -[CBPeripheralManager handleIncomingCISConnectionRequest:].cold.1
- -[CBPeripheralManager handleIncomingCISConnectionRequest:].cold.2
- -[CBPeripheralManager initCISPeripheral:completion:]
- -[CBPeripheralManager respondToCISConnectionRequest:]
- -[CBPeripheralManager setCisPeripheralConnectEvent:]
- -[CBPeripheralManager setCisPeripheralDisconnectEvent:]
- GCC_except_table185
- GCC_except_table187
- GCC_except_table189
- GCC_except_table190
- GCC_except_table191
- GCC_except_table192
- GCC_except_table193
- GCC_except_table44
- GCC_except_table62
- GCC_except_table63
- GCC_except_table64
- GCC_except_table67
- GCC_except_table68
- GCC_except_table71
- OBJC_IVAR_$_CBCentralManager._audioSessions
- OBJC_IVAR_$_CBCentralManager._cisConnectEvent
- OBJC_IVAR_$_CBCentralManager._cisDisconnectEvent
- OBJC_IVAR_$_CBCentralManager._leAudioDevice
- OBJC_IVAR_$_CBCentralManager._leAudioEventHandler
- OBJC_IVAR_$_CBCentralManager._leAudioXpcConnection
- OBJC_IVAR_$_CBCentralManager._removeCIGCompletion
- OBJC_IVAR_$_CBCentralManager._setupCIGCompletion
- OBJC_IVAR_$_CBCentralManager._validLeAudioXpcCalled
- OBJC_IVAR_$_CBCoordinatedMemberInfo._memberRank
- OBJC_IVAR_$_CBCoordinatedSetInfo._connectedIdentifiers
- OBJC_IVAR_$_CBCoordinatedSetInfo._setName
- OBJC_IVAR_$_CBCoordinatedSetInfo._setSize
- OBJC_IVAR_$_CBISOReadRequest._completionHandler
- OBJC_IVAR_$_CBISOReadRequest._data
- OBJC_IVAR_$_CBISOReadRequest._error
- OBJC_IVAR_$_CBISOReadRequest._missedReads
- OBJC_IVAR_$_CBISOWriteRequest._completionHandler
- OBJC_IVAR_$_CBISOWriteRequest._data
- OBJC_IVAR_$_CBISOWriteRequest._error
- OBJC_IVAR_$_CBISOWriteRequest._stream
- OBJC_IVAR_$_CBLEAudioHearingAidPreset._isAvailable
- OBJC_IVAR_$_CBLEAudioHearingAidPreset._isWritable
- OBJC_IVAR_$_CBLEAudioHearingAidPreset._presetIndex
- OBJC_IVAR_$_CBLEAudioHearingAidPreset._presetName
- OBJC_IVAR_$_CBLEAudioHearingAidUpdateEvent._activePreset
- OBJC_IVAR_$_CBLEAudioHearingAidUpdateEvent._presetResults
- OBJC_IVAR_$_CBLEAudioPeripheralUpdateEvent._error
- OBJC_IVAR_$_CBLEAudioPeripheralUpdateEvent._eventType
- OBJC_IVAR_$_CBLEAudioPeripheralUpdateEvent._updatedValue
- OBJC_IVAR_$_CBLEAudioSessionEvent._error
- OBJC_IVAR_$_CBLEAudioSessionEvent._eventType
- OBJC_IVAR_$_CBLEAudioSessionEvent._sessionInfo
- OBJC_IVAR_$_CBLEAudioSessionEvent._updatedValue
- OBJC_IVAR_$_CBLEAudioSessionInfo._audioSessionIdentifier
- OBJC_IVAR_$_CBLEAudioSessionInfo._connectedIdentifiers
- OBJC_IVAR_$_CBLEAudioSessionInfo._coordinatedSetInfo
- OBJC_IVAR_$_CBLEAudioSessionInfo._locations
- OBJC_IVAR_$_CBLEAudioSessionInfo._sessionState
- OBJC_IVAR_$_CBPeripheral._deviceType
- OBJC_IVAR_$_CBPeripheral._dynamicPresets
- OBJC_IVAR_$_CBPeripheral._hearingAidType
- OBJC_IVAR_$_CBPeripheral._independentPresets
- OBJC_IVAR_$_CBPeripheral._location
- OBJC_IVAR_$_CBPeripheral._presetSyncSupported
- OBJC_IVAR_$_CBPeripheral._updateHandler
- OBJC_IVAR_$_CBPeripheral._writablePresets
- OBJC_IVAR_$_CBPeripheralManager._cisPeripheralConnectEvent
- OBJC_IVAR_$_CBPeripheralManager._cisPeripheralDisconnectEvent
- _CBUUIDActivePresetIndexCharacteristicString
- _CBUUIDAudioInputControlPointCharacteristicString
- _CBUUIDAudioInputControlServiceString
- _CBUUIDAudioInputDescriptionCharacteristicString
- _CBUUIDAudioInputStateCharacteristicString
- _CBUUIDAudioInputStatusCharacteristicString
- _CBUUIDAudioInputTypeCharacteristicString
- _CBUUIDAudioLocationCharacteristicString
- _CBUUIDAudioOutputDescriptionCharacteristicString
- _CBUUIDBearerListCurrentCallsCharacteristicString
- _CBUUIDBearerProviderNameCharacteristicString
- _CBUUIDBearerSignalStrengthCharacteristicString
- _CBUUIDBearerSignalStrengthReportingIntervalCharacteristicString
- _CBUUIDBearerTechnologyCharacteristicString
- _CBUUIDBearerUciCharacteristicString
- _CBUUIDBearerUriSchemesSupportedListCharacteristicString
- _CBUUIDCallControlPointCharacteristicString
- _CBUUIDCallControlPointOptionalOpcodesCharacteristicString
- _CBUUIDCallFriendlyNameCharacteristicString
- _CBUUIDCallStateCharacteristicString
- _CBUUIDContentControlIdCharacteristicString
- _CBUUIDCoordinatedSetIdServiceString
- _CBUUIDCoordinatedSetSizeCharacteristicString
- _CBUUIDCurrentGroupObjectIDCharacteristicString
- _CBUUIDCurrentTrackObjectIDCharacteristicString
- _CBUUIDCurrentTrackSegmentsObjectIDCharacteristicString
- _CBUUIDGainSettingPropertiesCharacteristicString
- _CBUUIDGenericMediaControlServiceString
- _CBUUIDGenericTelephoneBearerServiceString
- _CBUUIDHearingAccessServiceString
- _CBUUIDHearingAidFeaturesCharacteristicString
- _CBUUIDHearingAidPresetControlPointCharacteristicString
- _CBUUIDIncomingCallCharacteristicString
- _CBUUIDIncomingCallTargetBearerUriCharacteristicString
- _CBUUIDMediaControlPointCharacteristicString
- _CBUUIDMediaControlPointOpcodesSupportedCharacteristicString
- _CBUUIDMediaControlServiceString
- _CBUUIDMediaPlayerIconObjectIDCharacteristicString
- _CBUUIDMediaPlayerIconURLCharacteristicString
- _CBUUIDMediaPlayerNameCharacteristicString
- _CBUUIDMediaStateCharacteristicString
- _CBUUIDMicrophoneControlServiceString
- _CBUUIDMuteCharacteristicString
- _CBUUIDNextTrackObjectIDCharacteristicString
- _CBUUIDParentGroupObjectIDCharacteristicString
- _CBUUIDPlaybackSpeedCharacteristicString
- _CBUUIDPlayingOrderCharacteristicString
- _CBUUIDPlayingOrdersSupportedCharacteristicString
- _CBUUIDSearchControlPointCharacteristicString
- _CBUUIDSearchResultsObjectIDCharacteristicString
- _CBUUIDSeekingSpeedCharacteristicString
- _CBUUIDSetIdResolvingKeyCharacteristicString
- _CBUUIDSetMemberLockCharacteristicString
- _CBUUIDSetMemberRankCharacteristicString
- _CBUUIDStatusFlagsCharacteristicString
- _CBUUIDTMAPRoleCharacteristicString
- _CBUUIDTelephoneBearerServiceString
- _CBUUIDTelephonyMediaAudioServiceString
- _CBUUIDTerminationReasonCharacteristicString
- _CBUUIDTrackChangedCharacteristicString
- _CBUUIDTrackDurationCharacteristicString
- _CBUUIDTrackPositionCharacteristicString
- _CBUUIDTrackTitleCharacteristicString
- _CBUUIDVolumeControlPointCharacteristicString
- _CBUUIDVolumeControlServiceString
- _CBUUIDVolumeFlagsCharacteristicString
- _CBUUIDVolumeOffsetControlPointCharacteristicString
- _CBUUIDVolumeOffsetControlServiceString
- _CBUUIDVolumeOffsetStateCharacteristicString
- _CBUUIDVolumeStateCharacteristicString
- _OBJC_CLASS_$_CBCoordinatedMemberInfo
- _OBJC_CLASS_$_CBCoordinatedSetInfo
- _OBJC_CLASS_$_CBISOReadRequest
- _OBJC_CLASS_$_CBISOWriteRequest
- _OBJC_CLASS_$_CBLEAudioHearingAidPreset
- _OBJC_CLASS_$_CBLEAudioHearingAidUpdateEvent
- _OBJC_CLASS_$_CBLEAudioPeripheralUpdateEvent
- _OBJC_CLASS_$_CBLEAudioSessionEvent
- _OBJC_CLASS_$_CBLEAudioSessionInfo
- _OBJC_METACLASS_$_CBCoordinatedMemberInfo
- _OBJC_METACLASS_$_CBCoordinatedSetInfo
- _OBJC_METACLASS_$_CBISOReadRequest
- _OBJC_METACLASS_$_CBISOWriteRequest
- _OBJC_METACLASS_$_CBLEAudioHearingAidPreset
- _OBJC_METACLASS_$_CBLEAudioHearingAidUpdateEvent
- _OBJC_METACLASS_$_CBLEAudioPeripheralUpdateEvent
- _OBJC_METACLASS_$_CBLEAudioSessionEvent
- _OBJC_METACLASS_$_CBLEAudioSessionInfo
- __41-[CBCentralManager registerLEAudioClient]_block_invoke.cold.1
- __41-[CBCentralManager registerLEAudioClient]_block_invoke.cold.2
- __66-[CBCentralManager retrievePeripheralsWithIdentifiers:completion:]_block_invoke.120
- __OBJC_$_INSTANCE_METHODS_CBCoordinatedMemberInfo
- __OBJC_$_INSTANCE_METHODS_CBCoordinatedSetInfo
- __OBJC_$_INSTANCE_METHODS_CBISOReadRequest
- __OBJC_$_INSTANCE_METHODS_CBISOWriteRequest
- __OBJC_$_INSTANCE_METHODS_CBLEAudioHearingAidPreset
- __OBJC_$_INSTANCE_METHODS_CBLEAudioHearingAidUpdateEvent
- __OBJC_$_INSTANCE_METHODS_CBLEAudioPeripheralUpdateEvent
- __OBJC_$_INSTANCE_METHODS_CBLEAudioSessionEvent
- __OBJC_$_INSTANCE_METHODS_CBLEAudioSessionInfo
- __OBJC_$_INSTANCE_VARIABLES_CBCoordinatedMemberInfo
- __OBJC_$_INSTANCE_VARIABLES_CBCoordinatedSetInfo
- __OBJC_$_INSTANCE_VARIABLES_CBISOReadRequest
- __OBJC_$_INSTANCE_VARIABLES_CBISOWriteRequest
- __OBJC_$_INSTANCE_VARIABLES_CBLEAudioHearingAidPreset
- __OBJC_$_INSTANCE_VARIABLES_CBLEAudioHearingAidUpdateEvent
- __OBJC_$_INSTANCE_VARIABLES_CBLEAudioPeripheralUpdateEvent
- __OBJC_$_INSTANCE_VARIABLES_CBLEAudioSessionEvent
- __OBJC_$_INSTANCE_VARIABLES_CBLEAudioSessionInfo
- __OBJC_$_PROP_LIST_CBCoordinatedMemberInfo
- __OBJC_$_PROP_LIST_CBCoordinatedSetInfo
- __OBJC_$_PROP_LIST_CBISOReadRequest
- __OBJC_$_PROP_LIST_CBISOWriteRequest
- __OBJC_$_PROP_LIST_CBLEAudioHearingAidPreset
- __OBJC_$_PROP_LIST_CBLEAudioHearingAidUpdateEvent
- __OBJC_$_PROP_LIST_CBLEAudioPeripheralUpdateEvent
- __OBJC_$_PROP_LIST_CBLEAudioSessionEvent
- __OBJC_$_PROP_LIST_CBLEAudioSessionInfo
- __OBJC_CLASS_RO_$_CBCoordinatedMemberInfo
- __OBJC_CLASS_RO_$_CBCoordinatedSetInfo
- __OBJC_CLASS_RO_$_CBISOReadRequest
- __OBJC_CLASS_RO_$_CBISOWriteRequest
- __OBJC_CLASS_RO_$_CBLEAudioHearingAidPreset
- __OBJC_CLASS_RO_$_CBLEAudioHearingAidUpdateEvent
- __OBJC_CLASS_RO_$_CBLEAudioPeripheralUpdateEvent
- __OBJC_CLASS_RO_$_CBLEAudioSessionEvent
- __OBJC_CLASS_RO_$_CBLEAudioSessionInfo
- __OBJC_METACLASS_RO_$_CBCoordinatedMemberInfo
- __OBJC_METACLASS_RO_$_CBCoordinatedSetInfo
- __OBJC_METACLASS_RO_$_CBISOReadRequest
- __OBJC_METACLASS_RO_$_CBISOWriteRequest
- __OBJC_METACLASS_RO_$_CBLEAudioHearingAidPreset
- __OBJC_METACLASS_RO_$_CBLEAudioHearingAidUpdateEvent
- __OBJC_METACLASS_RO_$_CBLEAudioPeripheralUpdateEvent
- __OBJC_METACLASS_RO_$_CBLEAudioSessionEvent
- __OBJC_METACLASS_RO_$_CBLEAudioSessionInfo
- ___35-[CBCentralManager startLEAudioXPC]_block_invoke
- ___39-[CBCentralManager createXPCForLEAudio]_block_invoke
- ___41-[CBCentralManager handlePresetsUpdated:]_block_invoke
- ___41-[CBCentralManager handlePresetsUpdated:]_block_invoke_2
- ___41-[CBCentralManager handlePresetsUpdated:]_block_invoke_3
- ___41-[CBCentralManager registerLEAudioClient]_block_invoke
- ___47-[CBCentralManager createSessionEvent:withMsg:]_block_invoke
- ___51-[CBCentralManager sendLEAudioMsg:args:completion:]_block_invoke
- ___block_descriptor_32_e17_v16?0"NSError"8l
- ___block_descriptor_40_e8_32s_e36_B24?0Q8"NSObject<OS_xpc_object>"16l
- __block_literal_global.400
- __block_literal_global.832
- _dispatch_after
- _objc_msgSend$_handleLEAudioXpcEvents:
- _objc_msgSend$audioSessionIdentifier
- _objc_msgSend$createSessionEvent:withMsg:
- _objc_msgSend$createXPCForLEAudio
- _objc_msgSend$handleActivePresetUpdated:
- _objc_msgSend$handleConnectCISComplete:
- _objc_msgSend$handleConnectCISPeripheralComplete:
- _objc_msgSend$handleConnectLEAudioComplete:
- _objc_msgSend$handleDisconnectCISComplete:
- _objc_msgSend$handleDisconnectCISPeripheralComplete:
- _objc_msgSend$handleFeaturesUpdated:
- _objc_msgSend$handleIncomingCISConnectionRequest:
- _objc_msgSend$handleLEAudioEvents:
- _objc_msgSend$handleLEAudioMsg:
- _objc_msgSend$handleLEAudioMsg:args:
- _objc_msgSend$handleLEAudioSessionEvents:
- _objc_msgSend$handleLEAudioXpcInterrupted
- _objc_msgSend$handleLEAudioXpcInvalid
- _objc_msgSend$handleMicrophoneGainUpdated:
- _objc_msgSend$handleMicrophoneMuteUpdated:
- _objc_msgSend$handlePresetNameUpdated:
- _objc_msgSend$handlePresetsUpdated:
- _objc_msgSend$handleRemoveCIGComplete:
- _objc_msgSend$handleSessionCompleted:
- _objc_msgSend$handleSessionMicrophoneGainUpdated:
- _objc_msgSend$handleSessionMicrophoneMuteUpdated:
- _objc_msgSend$handleSessionVolumeMuteUpdated:
- _objc_msgSend$handleSessionVolumeOffsetUpdated:
- _objc_msgSend$handleSessionVolumeUpdated:
- _objc_msgSend$handleSetupCIGComplete:
- _objc_msgSend$handleVolumeInputGainUpdated:
- _objc_msgSend$handleVolumeMuteUpdated:
- _objc_msgSend$handleVolumeOffsetUpdated:
- _objc_msgSend$handleVolumeUpdated:
- _objc_msgSend$initWithEventType:
- _objc_msgSend$initWithEventType:withError:
- _objc_msgSend$initWithInfo:withSessionId:withState:withCoordIds:withLocation:
- _objc_msgSend$initWithInfo:withSize:
- _objc_msgSend$initWithSession:
- _objc_msgSend$initWithValue:withValue:
- _objc_msgSend$initWithValues:withProperty:withName:
- _objc_msgSend$leAudioEventHandler
- _objc_msgSend$registerLEAudioClient
- _objc_msgSend$sendLEAudioMsg:args:completion:
- _objc_msgSend$setLEAudioDeviceType:
- _objc_msgSend$setPresetResults:
- _objc_msgSend$setSessionInfo:
- _objc_msgSend$setUpdatedValue:
- _objc_msgSend$startLEAudioXPC
- _objc_msgSend$updateHandler
- _objc_msgSend$updatedValue
- _xpc_copy_entitlement_for_self
- _xpc_dictionary_get_uuid
- _xpc_uint64_create

```

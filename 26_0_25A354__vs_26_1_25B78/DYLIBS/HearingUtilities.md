## HearingUtilities

> `/System/Library/PrivateFrameworks/HearingUtilities.framework/Versions/A/HearingUtilities`

```diff

-495.0.0.0.0
-  __TEXT.__text: 0x86394
-  __TEXT.__auth_stubs: 0x990
-  __TEXT.__objc_methlist: 0x5d6c
-  __TEXT.__const: 0x2d2
-  __TEXT.__gcc_except_tab: 0x2284
-  __TEXT.__cstring: 0x9d37
-  __TEXT.__oslogstring: 0x2dc9
+496.4.4.0.0
+  __TEXT.__text: 0x7a9f0
+  __TEXT.__auth_stubs: 0x9b0
+  __TEXT.__objc_methlist: 0x5d9c
+  __TEXT.__const: 0x2f2
+  __TEXT.__gcc_except_tab: 0x1db4
+  __TEXT.__oslogstring: 0x7fcb
+  __TEXT.__cstring: 0x393b
   __TEXT.__dlopen_cstrs: 0x2e6
-  __TEXT.__unwind_info: 0x1bf8
+  __TEXT.__unwind_info: 0x1c38
   __TEXT.__objc_classname: 0x5e1
-  __TEXT.__objc_methname: 0xe782
-  __TEXT.__objc_methtype: 0x1aaf
-  __TEXT.__objc_stubs: 0xadc0
-  __DATA_CONST.__got: 0x428
+  __TEXT.__objc_methname: 0xe7f4
+  __TEXT.__objc_methtype: 0x1b06
+  __TEXT.__objc_stubs: 0xae00
+  __DATA_CONST.__got: 0x400
   __DATA_CONST.__const: 0x8e8
   __DATA_CONST.__objc_classlist: 0x140
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0xa8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3630
+  __DATA_CONST.__objc_selrefs: 0x3648
   __DATA_CONST.__objc_superrefs: 0x118
   __DATA_CONST.__objc_arraydata: 0x2d0
-  __AUTH_CONST.__auth_got: 0x4d8
-  __AUTH_CONST.__const: 0x31a0
-  __AUTH_CONST.__cfstring: 0x6960
-  __AUTH_CONST.__objc_const: 0x7ae0
+  __AUTH_CONST.__auth_got: 0x4e8
+  __AUTH_CONST.__const: 0x3200
+  __AUTH_CONST.__cfstring: 0x3e60
+  __AUTH_CONST.__objc_const: 0x7ae8
   __AUTH_CONST.__objc_intobj: 0x660
   __AUTH_CONST.__objc_arrayobj: 0x138
   __AUTH_CONST.__objc_dictobj: 0x280

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: CFD74EE3-C39B-36D5-B627-311CC2F2442F
-  Functions: 2606
-  Symbols:   5826
+  UUID: 1F285E0D-19D8-3D44-92A1-CB3284B7966B
+  Functions: 2639
+  Symbols:   5871
   CStrings:  0
 
Symbols:
+ -[AXHAServer handleMessageWithPayload:forIdentifier:].cold.1
+ -[AXHeardController isTransparencyUpdatePending]
+ -[AXHearingAidDevice peripheral:didDiscoverCharacteristicsForService:error:].cold.1
+ -[AXHearingAidDevice peripheral:didWriteValueForCharacteristic:error:].cold.1
+ -[AXHearingAidDevice setValue:forProperty:].cold.1
+ -[AXHearingAidDevice updateBatteryServiceForPeripheral:].cold.1
+ -[AXHearingAidDevice updateBatteryServiceForPeripheral:].cold.2
+ -[AXHearingAidDevice writeValueForProperty:].cold.1
+ -[AXHearingAidDevice writeValueForProperty:].cold.2
+ -[AXHearingAidDeviceController addFakeHearingAidsWithType:]
+ -[AXHearingAidDeviceController centralManager:didFailToConnectPeripheral:error:].cold.1
+ -[AXHearingAidLEAudioDevice updateName].cold.1
+ -[HUComfortSound nextFilePath].cold.2
+ -[HUComfortSoundsAssetManager assetController:didFinishRefreshingAssets:wasSuccessful:error:].cold.1
+ -[HUComfortSoundsController assetDownloadDidUpdate].cold.1
+ -[HUComfortSoundsController availableAssetsDidUpdate].cold.1
+ -[HUComfortSoundsController mediaServerDied].cold.1
+ -[HUComfortSoundsController nextFileToPlay].cold.1
+ -[HUComfortSoundsController nextFileToPlay].cold.2
+ -[HUComfortSoundsController playOnQueue].cold.1
+ -[HUComfortSoundsController playOnQueue].cold.2
+ -[HUComfortSoundsController scheduleFile].cold.1
+ -[HUComfortSoundsController scheduleFile].cold.2
+ -[HUComfortSoundsController setupTimerIfEnabled].cold.1
+ -[HUComfortSoundsController setupTimerIfNeeded].cold.1
+ -[HUComfortSoundsSettings selectedComfortSound].cold.1
+ -[HUComfortSoundsSettings setSelectedComfortSound:].cold.1
+ -[HUComfortSoundsSettings setTimerInHoursAndMinutes:minutes:].cold.1
+ -[HUComfortSoundsSettings setTinnitusFilterPoint:].cold.1
+ -[HUComfortSoundsSettings tinnitusFilterPoint].cold.1
+ -[HUHearingAidSettings shouldUseiCloud].cold.1
+ -[HUNearbyHearingAidController mediaServerDied].cold.1
+ -[HUUtilities deviceIsCounterfeit:]
+ -[HUUtilities deviceIsCounterfeit:].cold.1
+ GCC_except_table105
+ GCC_except_table109
+ GCC_except_table114
+ GCC_except_table135
+ GCC_except_table139
+ GCC_except_table144
+ GCC_except_table149
+ GCC_except_table158
+ GCC_except_table159
+ GCC_except_table164
+ GCC_except_table169
+ GCC_except_table174
+ GCC_except_table180
+ GCC_except_table189
+ GCC_except_table193
+ GCC_except_table199
+ GCC_except_table201
+ GCC_except_table46
+ GCC_except_table87
+ GCC_except_table90
+ OBJC_IVAR_$_AXHearingAidDevice._leftPowerSourceDictionary
+ OBJC_IVAR_$_AXHearingAidDevice._leftPowerSourceID
+ _HCLogAudioAccommodations
+ _HCLogComfortSounds
+ _HCLogHearing
+ _HCLogHearingAids
+ _HCLogHearingProtection
+ _OUTLINED_FUNCTION_4
+ __22-[AXHAController init]_block_invoke.21
+ __32-[AXHeardController startServer]_block_invoke.171
+ __32-[AXHeardController startServer]_block_invoke.174
+ __32-[AXHeardController startServer]_block_invoke_15.cold.1
+ __32-[AXHeardController startServer]_block_invoke_2.175
+ __32-[AXHeardController startServer]_block_invoke_3.178
+ __32-[AXHeardController startServer]_block_invoke_4.181
+ __32-[AXHeardController startServer]_block_invoke_5.184
+ __32-[AXHeardController startServer]_block_invoke_6.185
+ __32-[AXHeardController startServer]_block_invoke_7.186
+ __32-[AXHeardController startServer]_block_invoke_8.187
+ __32-[AXHeardController startServer]_block_invoke_9.188
+ __33-[HUComfortSoundsController init]_block_invoke.10
+ __33-[HUComfortSoundsController init]_block_invoke.14
+ __33-[HUComfortSoundsController init]_block_invoke.15
+ __33-[HUComfortSoundsController init]_block_invoke.19
+ __33-[HUComfortSoundsController init]_block_invoke.23
+ __33-[HUComfortSoundsController init]_block_invoke.27
+ __33-[HUComfortSoundsController init]_block_invoke.6
+ __33-[HUComfortSoundsController init]_block_invoke_2.11
+ __33-[HUComfortSoundsController init]_block_invoke_2.18
+ __33-[HUComfortSoundsController init]_block_invoke_2.26
+ __33-[HUComfortSoundsController init]_block_invoke_2.30
+ __34-[AXHeardController continueSetup]_block_invoke.107
+ __34-[AXHeardController continueSetup]_block_invoke.75
+ __34-[AXHeardController continueSetup]_block_invoke.76
+ __34-[AXHeardController continueSetup]_block_invoke.80
+ __34-[HURoutesManager mediaServerDied]_block_invoke.cold.1
+ __35+[HUUtilities XDCObjectFromObject:]_block_invoke.50
+ __35+[HUUtilities objectFromXDCObject:]_block_invoke.58
+ __36-[AXHeardController updateAnalytics]_block_invoke.143
+ __36-[AXHeardController updateAnalytics]_block_invoke.165
+ __37-[HUNearbyHearingAidController start]_block_invoke.100
+ __37-[HUNearbyHearingAidController start]_block_invoke.104
+ __37-[HUNearbyHearingAidController start]_block_invoke.109
+ __37-[HUNearbyHearingAidController start]_block_invoke.114
+ __37-[HUNearbyHearingAidController start]_block_invoke.118
+ __37-[HUNearbyHearingAidController start]_block_invoke.88
+ __37-[HUNearbyHearingAidController start]_block_invoke_2.101
+ __37-[HUNearbyHearingAidController start]_block_invoke_2.105
+ __37-[HUNearbyHearingAidController start]_block_invoke_2.110
+ __37-[HUNearbyHearingAidController start]_block_invoke_2.115
+ __38-[AXHAController writeDeviceProperty:]_block_invoke.75
+ __38-[AXHAServer deviceDidUpdateProperty:]_block_invoke.39
+ __40-[AXHAController setPairedHearingAidID:]_block_invoke.45
+ __40-[AXHAController setPairedHearingAidID:]_block_invoke.49
+ __40-[AXHAServer availableDevicesDidUpdate:]_block_invoke.51
+ __40-[AXHAServer availableDevicesDidUpdate:]_block_invoke.53
+ __40-[AXHAServer availableDevicesDidUpdate:]_block_invoke_2.54
+ __40-[AXHeardController _shutdownIfPossible]_block_invoke.114
+ __41-[AXHeardController handleNewConnection:]_block_invoke.198
+ __41-[AXHeardController handleNewConnection:]_block_invoke.204
+ __41-[AXHeardController handleNewConnection:]_block_invoke.208
+ __41-[AXHeardController handleNewConnection:]_block_invoke_2.199
+ __41-[AXHeardController handleNewConnection:]_block_invoke_2.cold.1
+ __41-[AXHeardController handleNewConnection:]_block_invoke_2.cold.2
+ __41-[AXHearingAidDevice connectionDidChange]_block_invoke.152
+ __41-[AXHearingAidDevice connectionDidChange]_block_invoke.156
+ __41-[AXHearingAidDevice connectionDidChange]_block_invoke.159
+ __42-[HUAccessoryManager setupAADeviceManager]_block_invoke.233
+ __42-[HUAccessoryManager setupAADeviceManager]_block_invoke_2.237
+ __42-[HUAccessoryManager setupAADeviceManager]_block_invoke_3.238
+ __43-[AXHAServer comfortSoundsAssetsDidUpdate:]_block_invoke.113
+ __43-[AXHAServer comfortSoundsAssetsDidUpdate:]_block_invoke.cold.1
+ __43-[AXHeardController sendMessage:withError:]_block_invoke.cold.1
+ __43-[AXHearingAidDevice selectProgram:forEar:]_block_invoke.273
+ __43-[AXHearingAidDevice setValue:forProperty:]_block_invoke.280
+ __44-[AXHearingAidDevice loadRequiredProperties]_block_invoke.190
+ __46-[AXHearingAidDevice updateInputTagsAndReset:]_block_invoke.264
+ __46-[HUAccessoryManager setupBluetoothController]_block_invoke.188
+ __46-[HUAccessoryManager setupBluetoothController]_block_invoke.191
+ __46-[HUAccessoryManager setupBluetoothController]_block_invoke.197
+ __46-[HUAccessoryManager setupBluetoothController]_block_invoke.211
+ __46-[HUAccessoryManager setupBluetoothController]_block_invoke_2.201
+ __47-[HUDeviceController device:didUpdateProperty:]_block_invoke.11
+ __47-[HUDeviceController device:didUpdateProperty:]_block_invoke.18
+ __49-[AXRemoteHearingAidDevice setValue:forProperty:]_block_invoke.80
+ __49-[AXRemoteHearingAidDevice setValue:forProperty:]_block_invoke.83
+ __49-[AXRemoteHearingAidDevice setValue:forProperty:]_block_invoke.87
+ __49-[AXRemoteHearingAidDevice setValue:forProperty:]_block_invoke_2.84
+ __49-[AXRemoteHearingAidDevice setValue:forProperty:]_block_invoke_3.85
+ __52-[AXHearingAidDeviceController connectToPeripheral:]_block_invoke.41
+ __52-[HUComfortSoundsController listenForChangesInTimer]_block_invoke.31
+ __52-[HUComfortSoundsController listenForChangesInTimer]_block_invoke.34
+ __52-[HUComfortSoundsController listenForChangesInTimer]_block_invoke.35
+ __52-[HUComfortSoundsController listenForChangesInTimer]_block_invoke.38
+ __52-[HUComfortSoundsController listenForChangesInTimer]_block_invoke.41
+ __52-[HUComfortSoundsController listenForChangesInTimer]_block_invoke_2.42
+ __53-[AXHAController registerForAvailableDevicesUpdates:]_block_invoke.61
+ __53-[AXHeardController sendUpdateMessage:forIdentifier:]_block_invoke_2.cold.1
+ __54-[HUAccessoryHearingSyncManager sendUpdateToAccessory]_block_invoke.100
+ __55-[HUUtilities pauseNowPlaying:withQueue:andCompletion:]_block_invoke.32
+ __55-[HUUtilities pauseNowPlaying:withQueue:andCompletion:]_block_invoke_2.33
+ __56-[AXHearingAidDeviceController cancelPendingConnections]_block_invoke.46
+ __56-[HUAccessoryHearingSyncManager listeningModeDidChange:]_block_invoke.98
+ __56-[HUComfortSoundsController listenForChangesInEqualizer]_block_invoke.45
+ __56-[HUComfortSoundsController listenForChangesInEqualizer]_block_invoke.52
+ __56-[HUNearbyHearingAidController checkHandoffAfterTimeout]_block_invoke.79
+ __57-[AXHeardController connection:hasEntitlementForMessage:]_block_invoke.cold.1
+ __57-[AXHearingAidDevice peripheral:didUpdateCharacteristic:]_block_invoke.321
+ __57-[AXHearingAidDevice peripheral:didUpdateCharacteristic:]_block_invoke.324
+ __57-[AXHearingAidDevice peripheral:didUpdateCharacteristic:]_block_invoke.330
+ __57-[AXHearingAidDevice peripheral:didUpdateCharacteristic:]_block_invoke.333
+ __57-[AXHearingAidDevice peripheral:didUpdateCharacteristic:]_block_invoke.336
+ __57-[AXHearingAidDevice peripheral:didUpdateCharacteristic:]_block_invoke.338
+ __57-[AXHearingAidDevice peripheral:didUpdateCharacteristic:]_block_invoke.339
+ __57-[AXHearingAidDevice peripheral:didUpdateCharacteristic:]_block_invoke.345
+ __57-[HUNearbyHearingAidController requestConnectionForMedia]_block_invoke.24
+ __58-[AXHearingAidDeviceController pairedHearingAidsDidChange]_block_invoke.129
+ __58-[AXHearingAidDeviceController pairedHearingAidsDidChange]_block_invoke.132
+ __58-[AXHearingAidDeviceController pairedHearingAidsDidChange]_block_invoke.133
+ __59-[HUAccessoryHearingSyncManager readHearingProtectionState]_block_invoke.30
+ __61-[AXHeardController sendClientsMessageWithPayload:excluding:]_block_invoke_2.cold.1
+ __61-[AXHearingAidDeviceController setupCentralManagerForLEAudio]_block_invoke.cold.1
+ __61-[AXRemoteHearingAidDevice _updateSelectedProgramsProperties]_block_invoke.70
+ __62-[AXHearingAidLEAudioDevice delayWriteProperty:forPeripheral:]_block_invoke.52
+ __62-[AXHearingAidLEAudioDevice delayWriteProperty:forPeripheral:]_block_invoke.52.cold.1
+ __63-[HUAccessoryManager getCBDeviceForCurrentRouteWithCompletion:]_block_invoke.125
+ __63-[HUAccessoryManager getCBDeviceForCurrentRouteWithCompletion:]_block_invoke.125.cold.1
+ __63-[HUAccessoryManager getCBDeviceForCurrentRouteWithCompletion:]_block_invoke.127
+ __63-[HUAccessoryManager getCBDeviceForCurrentRouteWithCompletion:]_block_invoke.cold.1
+ __63-[HUAccessoryManager getPairedDeviceSupportsHearingProtection:]_block_invoke.92
+ __66-[HUAccessoryManager getSSLSupportStateForAddress:withCompletion:]_block_invoke.101
+ __67-[AXHearingAidDevice loadProperties:forPeripheral:withRetryPeriod:]_block_invoke.184
+ __67-[HUAccessoryHearingSyncManager _registerForAccessoryManagerUpdate]_block_invoke.41
+ __67-[HUAccessoryHearingSyncManager _registerForAccessoryManagerUpdate]_block_invoke.42
+ __67-[HUAccessoryHearingSyncManager _registerForAccessoryManagerUpdate]_block_invoke.46
+ __67-[HUAccessoryHearingSyncManager _registerForAccessoryManagerUpdate]_block_invoke.50
+ __67-[HUAccessoryHearingSyncManager _registerForAccessoryManagerUpdate]_block_invoke.55
+ __67-[HUAccessoryHearingSyncManager _registerForAccessoryManagerUpdate]_block_invoke.59
+ __67-[HUAccessoryHearingSyncManager _registerForNearbyControllerUpdate]_block_invoke.65
+ __67-[HUAccessoryHearingSyncManager _registerForNearbyControllerUpdate]_block_invoke.77
+ __67-[HUAccessoryHearingSyncManager _registerForNearbyControllerUpdate]_block_invoke.78
+ __67-[HUAccessoryHearingSyncManager _registerForNearbyControllerUpdate]_block_invoke.85
+ __67-[HUAccessoryHearingSyncManager _registerForNearbyControllerUpdate]_block_invoke_2.82
+ __67-[HUAccessoryManager centralManager:didDisconnectPeripheral:error:]_block_invoke.268
+ __69-[HUAccessoryHearingSyncManager sendListeningModesIDSMessageIfNeeded]_block_invoke.110
+ __69-[HUNearbyHearingAidController scIDSServiceDevice:didReceiveMessage:]_block_invoke.180
+ __69-[HUNearbyHearingAidController sendMessagesPriorityDefaultForClient:]_block_invoke.158
+ __69-[HUNearbyHearingAidController sendMessagesPriorityDefaultForClient:]_block_invoke.158.cold.1
+ __70-[AXHearingAidDeviceController centralManager:didRetrievePeripherals:]_block_invoke.93
+ __71-[HUAccessoryHearingSyncManager shouldUpdateWatchesWithListeningModes:]_block_invoke.109
+ __76-[HUNearbyHearingAidController checkConnectionRequestedForMediaAfterTimeout]_block_invoke.41
+ __77-[NSArray(_AX_HA_PROGRAMS_ARRAY_) setProgram:withOtherSidePrograms:selected:]_block_invoke.126
+ __93-[HUComfortSoundsAssetManager assetController:didFinishRefreshingAssets:wasSuccessful:error:]_block_invoke.12
+ ___block_descriptor_56_e8_32s40bs48r_e11_v16?0B8B12l
+ ___block_descriptor_56_e8_32s40bs48r_e25_v32?0"CBDevice"8Q16^B24l
+ ___block_descriptor_56_e8_32s40s48r_e25_v32?0"CBDevice"8Q16^B24l
+ __block_literal_global.101
+ __block_literal_global.116
+ __block_literal_global.123
+ __block_literal_global.133
+ __block_literal_global.144
+ __block_literal_global.146
+ __block_literal_global.15
+ __block_literal_global.167
+ __block_literal_global.177
+ __block_literal_global.183
+ __block_literal_global.191
+ __block_literal_global.195
+ __block_literal_global.198
+ __block_literal_global.214
+ __block_literal_global.216
+ __block_literal_global.221
+ __block_literal_global.238
+ __block_literal_global.24
+ __block_literal_global.257
+ __block_literal_global.266
+ __block_literal_global.276
+ __block_literal_global.335
+ __block_literal_global.397
+ __block_literal_global.51
+ __block_literal_global.53
+ __block_literal_global.54
+ __block_literal_global.55
+ __block_literal_global.61
+ __block_literal_global.67
+ __block_literal_global.72
+ __block_literal_global.75
+ __block_literal_global.79
+ __block_literal_global.81
+ __block_literal_global.87
+ __block_literal_global.94
+ __block_literal_global.99
+ __os_signpost_emit_with_name_impl
+ _objc_msgSend$addFakeHearingAidsWithType:
+ _objc_msgSend$deviceIsCounterfeit:
+ _os_signpost_enabled
+ sharedInstance.Settings.332
+ sharedInstance.onceToken.333
- -[AXHearingAidDevice peripheral:didDiscoverServices:].cold.1
- -[AXHearingAidDevice valueForProperty:].cold.2
- -[AXHearingAidDevice valueForProperty:].cold.3
- -[AXHearingAidDeviceController centralManager:didConnectPeripheral:].cold.1
- GCC_except_table102
- GCC_except_table110
- GCC_except_table115
- GCC_except_table133
- GCC_except_table137
- GCC_except_table142
- GCC_except_table147
- GCC_except_table154
- GCC_except_table157
- GCC_except_table162
- GCC_except_table167
- GCC_except_table172
- GCC_except_table173
- GCC_except_table178
- GCC_except_table188
- GCC_except_table192
- GCC_except_table198
- GCC_except_table200
- GCC_except_table50
- GCC_except_table66
- GCC_except_table77
- OBJC_IVAR_$_AXHearingAidDevice._leftPowerSouceDictionary
- OBJC_IVAR_$_AXHearingAidDevice._leftPowerSouceID
- _CSEngineeringLog
- _CSInitializeLogging
- _HAEngineeringLog
- _HAInitializeLogging
- _HCHPEngineeringLog
- _HCHPInitializeLogging
- _HearingEngineeringLog
- _HearingInitializeLogging
- _PAEngineeringLog
- _PAInitializeLogging
- __22-[AXHAController init]_block_invoke.28
- __32-[AXHeardController startServer]_block_invoke.214
- __32-[AXHeardController startServer]_block_invoke.217
- __32-[AXHeardController startServer]_block_invoke_2.218
- __32-[AXHeardController startServer]_block_invoke_3.221
- __32-[AXHeardController startServer]_block_invoke_4.224
- __32-[AXHeardController startServer]_block_invoke_5.227
- __32-[AXHeardController startServer]_block_invoke_6.228
- __32-[AXHeardController startServer]_block_invoke_7.229
- __32-[AXHeardController startServer]_block_invoke_8.230
- __32-[AXHeardController startServer]_block_invoke_9.231
- __33-[HUComfortSoundsController init]_block_invoke.17
- __33-[HUComfortSoundsController init]_block_invoke.21
- __33-[HUComfortSoundsController init]_block_invoke.31
- __33-[HUComfortSoundsController init]_block_invoke.35
- __33-[HUComfortSoundsController init]_block_invoke.42
- __33-[HUComfortSoundsController init]_block_invoke.49
- __33-[HUComfortSoundsController init]_block_invoke.56
- __33-[HUComfortSoundsController init]_block_invoke_2.38
- __33-[HUComfortSoundsController init]_block_invoke_2.45
- __33-[HUComfortSoundsController init]_block_invoke_2.52
- __33-[HUComfortSoundsController init]_block_invoke_2.59
- __34-[AXHeardController continueSetup]_block_invoke.124
- __34-[AXHeardController continueSetup]_block_invoke.85
- __34-[AXHeardController continueSetup]_block_invoke.89
- __34-[AXHeardController continueSetup]_block_invoke.93
- __35+[HUUtilities XDCObjectFromObject:]_block_invoke.74
- __35+[HUUtilities objectFromXDCObject:]_block_invoke.82
- __36-[AXHeardController updateAnalytics]_block_invoke.177
- __36-[AXHeardController updateAnalytics]_block_invoke.202
- __37-[HUNearbyHearingAidController start]_block_invoke.101
- __37-[HUNearbyHearingAidController start]_block_invoke.115
- __37-[HUNearbyHearingAidController start]_block_invoke.119
- __37-[HUNearbyHearingAidController start]_block_invoke.124
- __37-[HUNearbyHearingAidController start]_block_invoke.129
- __37-[HUNearbyHearingAidController start]_block_invoke.133
- __37-[HUNearbyHearingAidController start]_block_invoke_2.116
- __37-[HUNearbyHearingAidController start]_block_invoke_2.120
- __37-[HUNearbyHearingAidController start]_block_invoke_2.125
- __37-[HUNearbyHearingAidController start]_block_invoke_2.130
- __38-[AXHAController writeDeviceProperty:]_block_invoke.134
- __38-[AXHAServer deviceDidUpdateProperty:]_block_invoke.51
- __40-[AXHAController setPairedHearingAidID:]_block_invoke.86
- __40-[AXHAController setPairedHearingAidID:]_block_invoke.90
- __40-[AXHAServer availableDevicesDidUpdate:]_block_invoke.63
- __40-[AXHAServer availableDevicesDidUpdate:]_block_invoke.65
- __40-[AXHAServer availableDevicesDidUpdate:]_block_invoke_2.66
- __40-[AXHeardController _shutdownIfPossible]_block_invoke.143
- __41-[AXHeardController handleNewConnection:]_block_invoke.250
- __41-[AXHeardController handleNewConnection:]_block_invoke.256
- __41-[AXHeardController handleNewConnection:]_block_invoke.260
- __41-[AXHeardController handleNewConnection:]_block_invoke_2.251
- __41-[AXHearingAidDevice connectionDidChange]_block_invoke.164
- __41-[AXHearingAidDevice connectionDidChange]_block_invoke.171
- __41-[AXHearingAidDevice connectionDidChange]_block_invoke.174
- __42-[HUAccessoryManager setupAADeviceManager]_block_invoke.243
- __42-[HUAccessoryManager setupAADeviceManager]_block_invoke_2.247
- __42-[HUAccessoryManager setupAADeviceManager]_block_invoke_3.248
- __43-[AXHAServer comfortSoundsAssetsDidUpdate:]_block_invoke.146
- __43-[AXHearingAidDevice selectProgram:forEar:]_block_invoke.384
- __43-[AXHearingAidDevice setValue:forProperty:]_block_invoke.391
- __44-[AXHearingAidDevice loadRequiredProperties]_block_invoke.244
- __46-[AXHearingAidDevice updateInputTagsAndReset:]_block_invoke.339
- __46-[HUAccessoryManager setupBluetoothController]_block_invoke.198
- __46-[HUAccessoryManager setupBluetoothController]_block_invoke.201
- __46-[HUAccessoryManager setupBluetoothController]_block_invoke.207
- __46-[HUAccessoryManager setupBluetoothController]_block_invoke.221
- __46-[HUAccessoryManager setupBluetoothController]_block_invoke_2.211
- __47-[HUDeviceController device:didUpdateProperty:]_block_invoke.19
- __47-[HUDeviceController device:didUpdateProperty:]_block_invoke.26
- __49-[AXRemoteHearingAidDevice setValue:forProperty:]_block_invoke.107
- __49-[AXRemoteHearingAidDevice setValue:forProperty:]_block_invoke.110
- __49-[AXRemoteHearingAidDevice setValue:forProperty:]_block_invoke.117
- __49-[AXRemoteHearingAidDevice setValue:forProperty:]_block_invoke_2.111
- __49-[AXRemoteHearingAidDevice setValue:forProperty:]_block_invoke_3.112
- __52-[AXHearingAidDeviceController connectToPeripheral:]_block_invoke.90
- __52-[HUComfortSoundsController listenForChangesInTimer]_block_invoke.66
- __52-[HUComfortSoundsController listenForChangesInTimer]_block_invoke.75
- __52-[HUComfortSoundsController listenForChangesInTimer]_block_invoke.79
- __52-[HUComfortSoundsController listenForChangesInTimer]_block_invoke.82
- __52-[HUComfortSoundsController listenForChangesInTimer]_block_invoke.85
- __52-[HUComfortSoundsController listenForChangesInTimer]_block_invoke_2.86
- __53-[AXHAController registerForAvailableDevicesUpdates:]_block_invoke.114
- __54-[HUAccessoryHearingSyncManager sendUpdateToAccessory]_block_invoke.155
- __55-[HUUtilities pauseNowPlaying:withQueue:andCompletion:]_block_invoke.51
- __55-[HUUtilities pauseNowPlaying:withQueue:andCompletion:]_block_invoke_2.52
- __56-[AXHearingAidDeviceController cancelPendingConnections]_block_invoke.101
- __56-[HUAccessoryHearingSyncManager listeningModeDidChange:]_block_invoke.147
- __56-[HUComfortSoundsController listenForChangesInEqualizer]_block_invoke.102
- __56-[HUComfortSoundsController listenForChangesInEqualizer]_block_invoke.92
- __56-[HUNearbyHearingAidController checkHandoffAfterTimeout]_block_invoke.89
- __57-[AXHearingAidDevice peripheral:didUpdateCharacteristic:]_block_invoke.498
- __57-[AXHearingAidDevice peripheral:didUpdateCharacteristic:]_block_invoke.501
- __57-[AXHearingAidDevice peripheral:didUpdateCharacteristic:]_block_invoke.510
- __57-[AXHearingAidDevice peripheral:didUpdateCharacteristic:]_block_invoke.513
- __57-[AXHearingAidDevice peripheral:didUpdateCharacteristic:]_block_invoke.516
- __57-[AXHearingAidDevice peripheral:didUpdateCharacteristic:]_block_invoke.521
- __57-[AXHearingAidDevice peripheral:didUpdateCharacteristic:]_block_invoke.522
- __57-[AXHearingAidDevice peripheral:didUpdateCharacteristic:]_block_invoke.534
- __57-[HUNearbyHearingAidController requestConnectionForMedia]_block_invoke.34
- __58-[AXHearingAidDeviceController pairedHearingAidsDidChange]_block_invoke.283
- __58-[AXHearingAidDeviceController pairedHearingAidsDidChange]_block_invoke.286
- __58-[AXHearingAidDeviceController pairedHearingAidsDidChange]_block_invoke.290
- __59-[HUAccessoryHearingSyncManager readHearingProtectionState]_block_invoke.43
- __61-[AXRemoteHearingAidDevice _updateSelectedProgramsProperties]_block_invoke.85
- __62-[AXHearingAidLEAudioDevice delayWriteProperty:forPeripheral:]_block_invoke.48
- __62-[AXHearingAidLEAudioDevice delayWriteProperty:forPeripheral:]_block_invoke.48.cold.1
- __63-[HUAccessoryManager getCBDeviceForCurrentRouteWithCompletion:]_block_invoke.137
- __63-[HUAccessoryManager getPairedDeviceSupportsHearingProtection:]_block_invoke.97
- __67-[AXHearingAidDevice loadProperties:forPeripheral:withRetryPeriod:]_block_invoke.235
- __67-[HUAccessoryHearingSyncManager _registerForAccessoryManagerUpdate]_block_invoke.60
- __67-[HUAccessoryHearingSyncManager _registerForAccessoryManagerUpdate]_block_invoke.61
- __67-[HUAccessoryHearingSyncManager _registerForAccessoryManagerUpdate]_block_invoke.65
- __67-[HUAccessoryHearingSyncManager _registerForAccessoryManagerUpdate]_block_invoke.69
- __67-[HUAccessoryHearingSyncManager _registerForAccessoryManagerUpdate]_block_invoke.77
- __67-[HUAccessoryHearingSyncManager _registerForAccessoryManagerUpdate]_block_invoke.81
- __67-[HUAccessoryHearingSyncManager _registerForNearbyControllerUpdate]_block_invoke.110
- __67-[HUAccessoryHearingSyncManager _registerForNearbyControllerUpdate]_block_invoke.118
- __67-[HUAccessoryHearingSyncManager _registerForNearbyControllerUpdate]_block_invoke.128
- __67-[HUAccessoryHearingSyncManager _registerForNearbyControllerUpdate]_block_invoke_2.111
- __67-[HUAccessoryHearingSyncManager _registerForNearbyControllerUpdate]_block_invoke_2.122
- __67-[HUAccessoryManager centralManager:didDisconnectPeripheral:error:]_block_invoke.278
- __69-[HUAccessoryHearingSyncManager sendListeningModesIDSMessageIfNeeded]_block_invoke.180
- __69-[HUNearbyHearingAidController scIDSServiceDevice:didReceiveMessage:]_block_invoke.240
- __69-[HUNearbyHearingAidController sendMessagesPriorityDefaultForClient:]_block_invoke.188
- __69-[HUNearbyHearingAidController sendMessagesPriorityDefaultForClient:]_block_invoke.188.cold.1
- __70-[AXHearingAidDeviceController centralManager:didRetrievePeripherals:]_block_invoke.183
- __71-[HUAccessoryHearingSyncManager shouldUpdateWatchesWithListeningModes:]_block_invoke.173
- __76-[HUNearbyHearingAidController checkConnectionRequestedForMediaAfterTimeout]_block_invoke.51
- __77-[NSArray(_AX_HA_PROGRAMS_ARRAY_) setProgram:withOtherSidePrograms:selected:]_block_invoke.152
- __93-[HUComfortSoundsAssetManager assetController:didFinishRefreshingAssets:wasSuccessful:error:]_block_invoke.28
- ___56-[HUComfortSoundsController audioSessionWasInterrupted:]_block_invoke
- ___63-[HUAccessoryManager getCBDeviceForCurrentRouteWithCompletion:]_block_invoke_2
- ___block_descriptor_64_e8_32s40s48bs56r_e11_v16?0B8B12l
- ___copy_helper_block_e8_32s40s48b56r
- __block_literal_global.108
- __block_literal_global.111
- __block_literal_global.119
- __block_literal_global.121
- __block_literal_global.130
- __block_literal_global.153
- __block_literal_global.159
- __block_literal_global.163
- __block_literal_global.184
- __block_literal_global.201
- __block_literal_global.204
- __block_literal_global.207
- __block_literal_global.223
- __block_literal_global.226
- __block_literal_global.227
- __block_literal_global.234
- __block_literal_global.244
- __block_literal_global.246
- __block_literal_global.273
- __block_literal_global.278
- __block_literal_global.282
- __block_literal_global.292
- __block_literal_global.31
- __block_literal_global.329
- __block_literal_global.341
- __block_literal_global.386
- __block_literal_global.387
- __block_literal_global.47
- __block_literal_global.601
- __block_literal_global.83
- __block_literal_global.90
- __block_literal_global.91
- __block_literal_global.93
- __block_literal_global.97
- sharedInstance.Settings.383
- sharedInstance.onceToken.384

```

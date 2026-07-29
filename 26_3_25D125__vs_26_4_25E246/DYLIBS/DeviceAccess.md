## DeviceAccess

> `/System/Library/PrivateFrameworks/DeviceAccess.framework/Versions/A/DeviceAccess`

```diff

-323.7.0.0.0
-  __TEXT.__text: 0x3ee14
-  __TEXT.__auth_stubs: 0x1320
-  __TEXT.__objc_methlist: 0x30e4
-  __TEXT.__cstring: 0x6492
-  __TEXT.__gcc_except_tab: 0x8c4
-  __TEXT.__const: 0x5c8
-  __TEXT.__swift5_typeref: 0x258
+324.25.0.0.0
+  __TEXT.__text: 0x4e7ac
+  __TEXT.__auth_stubs: 0x1340
+  __TEXT.__objc_methlist: 0x3c34
+  __TEXT.__const: 0x608
+  __TEXT.__cstring: 0x8483
+  __TEXT.__gcc_except_tab: 0xd2c
   __TEXT.__constg_swiftt: 0x3d0
+  __TEXT.__swift5_typeref: 0x258
   __TEXT.__swift5_builtin: 0x28
   __TEXT.__swift5_types: 0x1c
   __TEXT.__swift5_mpenum: 0x14
   __TEXT.__swift5_reflstr: 0x128
   __TEXT.__swift5_fieldmd: 0x164
-  __TEXT.__oslogstring: 0x30d
+  __TEXT.__oslogstring: 0x32d
   __TEXT.__swift5_proto: 0x14
   __TEXT.__swift5_protos: 0x8
   __TEXT.__swift5_capture: 0x1c
-  __TEXT.__unwind_info: 0xdc8
-  __TEXT.__eh_frame: 0x5b8
-  __TEXT.__objc_classname: 0x49d
-  __TEXT.__objc_methname: 0x603c
-  __TEXT.__objc_methtype: 0x977
-  __TEXT.__objc_stubs: 0x3040
-  __DATA_CONST.__got: 0x418
-  __DATA_CONST.__const: 0x218
-  __DATA_CONST.__objc_classlist: 0x170
+  __TEXT.__unwind_info: 0x1298
+  __TEXT.__eh_frame: 0x570
+  __TEXT.__objc_classname: 0x5c4
+  __TEXT.__objc_methname: 0x79fe
+  __TEXT.__objc_methtype: 0xaf6
+  __TEXT.__objc_stubs: 0x3e80
+  __DATA_CONST.__got: 0x4a8
+  __DATA_CONST.__const: 0x2c0
+  __DATA_CONST.__objc_classlist: 0x1a8
+  __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x15f8
+  __DATA_CONST.__objc_selrefs: 0x1ba8
   __DATA_CONST.__objc_protorefs: 0x38
-  __DATA_CONST.__objc_superrefs: 0x118
-  __AUTH_CONST.__auth_got: 0x9a0
-  __AUTH_CONST.__auth_ptr: 0xd0
-  __AUTH_CONST.__const: 0xe00
-  __AUTH_CONST.__cfstring: 0x2780
-  __AUTH_CONST.__objc_const: 0x5840
+  __DATA_CONST.__objc_superrefs: 0x150
+  __AUTH_CONST.__auth_got: 0x9b0
+  __AUTH_CONST.__auth_ptr: 0xd8
+  __AUTH_CONST.__const: 0x11b0
+  __AUTH_CONST.__cfstring: 0x3080
+  __AUTH_CONST.__objc_const: 0x6c70
   __AUTH_CONST.__objc_intobj: 0x90
-  __AUTH.__objc_data: 0x6b0
+  __AUTH.__objc_data: 0x8e0
   __AUTH.__data: 0x288
-  __DATA.__objc_ivar: 0x4b4
-  __DATA.__data: 0xb50
-  __DATA.__bss: 0x2c0
+  __DATA.__objc_ivar: 0x5fc
+  __DATA.__data: 0xc30
+  __DATA.__bss: 0x2d0
   __DATA.__common: 0x8
   __DATA_DIRTY.__objc_data: 0x780
   __DATA_DIRTY.__data: 0x78

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: E67BFF5C-2DBA-38B1-A44D-B21DEC62DC7F
-  Functions: 1588
-  Symbols:   3021
+  UUID: D0B8310B-FF15-345D-A7B6-08683389604C
+  Functions: 2045
+  Symbols:   3825
   CStrings:  0
 
Symbols:
+ +[DAAppAsset supportsSecureCoding]
+ +[DAAppAssetManager sharedManager]
+ +[DAAppAssetManager sharedManager].cold.1
+ +[DADeviceRegistry supportsSecureCoding]
+ +[DAExtensionSession bluetoothRestorationIDForBundleID:error:]
+ +[DAExtensionSession launchExtensionWithBundle:extensionType:]
+ +[DAExtensionSession resumeExtensionWithBundle:extensionType:]
+ +[DAExtensionSession suspendExtensionWithBundle:extensionType:]
+ +[DAExtensionSession suspendExtensionWithBundle:extensionType:extensionCapabilityFlags:]
+ +[DAIncomingMessage supportsSecureCoding]
+ +[DAOutgoingMessage supportsSecureCoding]
+ +[DASession fetchAppAssetForBundleID:error:]
+ +[DASession preflightMigrationWithConfigurations:session:error:]
+ +[DASession preflightMigrationWithConfigurations:session:error:].cold.1
+ +[DASession preflightMigrationWithConfigurations:session:error:].cold.2
+ +[DASession testProxFlow:manufacturerID:modelID:]
+ -[DAAppAsset .cxx_destruct]
+ -[DAAppAsset adamID]
+ -[DAAppAsset appName]
+ -[DAAppAsset bundleID]
+ -[DAAppAsset cachedDate]
+ -[DAAppAsset description]
+ -[DAAppAsset developerName]
+ -[DAAppAsset encodeWithCoder:]
+ -[DAAppAsset iconData]
+ -[DAAppAsset initWithBundleID:adamID:appName:developerName:iconData:]
+ -[DAAppAsset initWithCoder:]
+ -[DAAppAsset isExpired]
+ -[DAAppAssetManager .cxx_destruct]
+ -[DAAppAssetManager _cacheAsset:]
+ -[DAAppAssetManager _createCacheFileURL]
+ -[DAAppAssetManager _loadCache]
+ -[DAAppAssetManager _loadCache].cold.1
+ -[DAAppAssetManager _loadCache].cold.2
+ -[DAAppAssetManager _loadCache].cold.3
+ -[DAAppAssetManager _loadCachedAssetForBundleID:]
+ -[DAAppAssetManager _pruneCache:]
+ -[DAAppAssetManager _writeCache:]
+ -[DAAppAssetManager _writeCache:].cold.1
+ -[DAAppAssetManager _writeCache:].cold.2
+ -[DAAppAssetManager clearAllCache]
+ -[DAAppAssetManager clearAllCache].cold.1
+ -[DAAppAssetManager getAppAssetForBundleID:completion:]
+ -[DAAppAssetManager getAppAssetForBundleID:completion:].cold.1
+ -[DAAppAssetManager initInternal]
+ -[DAAppAssetManager initInternal].cold.1
+ -[DAAppAssetManager removeCacheForBundleID:]
+ -[DADevice deviceRegistry]
+ -[DADevice setDeviceRegistry:]
+ -[DADeviceAppAccessInfo devicePushToken]
+ -[DADeviceAppAccessInfo devicePushTopic]
+ -[DADeviceAppAccessInfo setDevicePushToken:]
+ -[DADeviceAppAccessInfo setDevicePushTopic:]
+ -[DADeviceRegistry .cxx_destruct]
+ -[DADeviceRegistry companionAppBundleID]
+ -[DADeviceRegistry companionAppIsOptional]
+ -[DADeviceRegistry copyWithZone:]
+ -[DADeviceRegistry description]
+ -[DADeviceRegistry encodeWithCoder:]
+ -[DADeviceRegistry encodeWithXPCObject:]
+ -[DADeviceRegistry friendlyName]
+ -[DADeviceRegistry hash]
+ -[DADeviceRegistry image2xData]
+ -[DADeviceRegistry image3xData]
+ -[DADeviceRegistry initWithCoder:]
+ -[DADeviceRegistry initWithManufacturerID:modelID:]
+ -[DADeviceRegistry initWithManufacturerID:modelID:friendlyName:image2xData:image3xData:videoData:companionAppBundleID:companionAppIsOptional:]
+ -[DADeviceRegistry initWithManufacturerID:modelID:info:]
+ -[DADeviceRegistry initWithXPCObject:error:]
+ -[DADeviceRegistry isEqual:]
+ -[DADeviceRegistry manufacturerID]
+ -[DADeviceRegistry modelID]
+ -[DADeviceRegistry videoData]
+ -[DADeviceRegistryInfo .cxx_destruct]
+ -[DADeviceRegistryInfo companionAppBundleID]
+ -[DADeviceRegistryInfo companionAppIsOptional]
+ -[DADeviceRegistryInfo copyWithZone:]
+ -[DADeviceRegistryInfo description]
+ -[DADeviceRegistryInfo friendlyName]
+ -[DADeviceRegistryInfo image2xData]
+ -[DADeviceRegistryInfo image3xData]
+ -[DADeviceRegistryInfo init]
+ -[DADeviceRegistryInfo setCompanionAppBundleID:]
+ -[DADeviceRegistryInfo setCompanionAppIsOptional:]
+ -[DADeviceRegistryInfo setFriendlyName:]
+ -[DADeviceRegistryInfo setImage2xData:]
+ -[DADeviceRegistryInfo setImage3xData:]
+ -[DADeviceRegistryInfo setVideoData:]
+ -[DADeviceRegistryInfo videoData]
+ -[DAEventExtension capabilityFlag]
+ -[DAEventExtension sessionID]
+ -[DAEventExtension setCapabilityFlag:]
+ -[DAEventExtension setSessionID:]
+ -[DAExtension _capabilitiesEnsureStartedWithFlags:error:]
+ -[DAExtension _capabilitiesEnsureStoppedWithFlags:error:]
+ -[DAExtension _extensionEnsureStartedWithError:]
+ -[DAExtension _handleCapabilityInterrupted:]
+ -[DAExtension _handleCapabilityInvalidated:]
+ -[DAExtension _handleProcessStateUpdate:process:]
+ -[DAExtension _invalidateCapabilities]
+ -[DAExtension _invalidated:]
+ -[DAExtension _invalidated:].cold.1
+ -[DAExtension _invalidated:].cold.2
+ -[DAExtension _removeCapabilityWithFlag:]
+ -[DAExtension _reportEvent:]
+ -[DAExtension _reportEvent:].cold.1
+ -[DAExtension _reportEvent:].cold.2
+ -[DAExtension _sandboxExtensionIssueMach]
+ -[DAExtension _sandboxExtensionIssueMach].cold.1
+ -[DAExtension _sandboxExtensionIssueMach].cold.2
+ -[DAExtension _sandboxExtensionIssueMach].cold.3
+ -[DAExtension _sandboxExtensionIssueMach].cold.4
+ -[DAExtension _sandboxExtensionIssueMach].cold.5
+ -[DAExtension _sandboxExtensionIssueMach].cold.6
+ -[DAExtension _sandboxExtensionIssueMach].cold.7
+ -[DAExtension _sandboxExtensionIssueMach].cold.8
+ -[DAExtension _sandboxExtensionIssueMach].cold.9
+ -[DAExtension _startExtension:]
+ -[DAExtension _startExtension:].cold.1
+ -[DAExtension _startExtension:].cold.2
+ -[DAExtension _startProcessMonitor:]
+ -[DAExtension _suspend]
+ -[DAExtension _suspend].cold.1
+ -[DAExtension _updateWithError:]
+ -[DAExtension bluetoothRestorationID]
+ -[DAExtension capabilitiesForFlags:]
+ -[DAExtension capabilityWithSessionID:]
+ -[DAExtension enrolledFlags]
+ -[DAExtension invalidateDone]
+ -[DAExtension launchCapabilitiesWithFlags:]
+ -[DAExtension launch]
+ -[DAExtension processState]
+ -[DAExtension resumeCapabilitiesWithFlags:]
+ -[DAExtension resume]
+ -[DAExtension setBluetoothRestorationID:]
+ -[DAExtension setEnrolledFlags:]
+ -[DAExtension setInvalidateDone:]
+ -[DAExtension setProcessState:]
+ -[DAExtension suspendCapabilitiesWithFlags:]
+ -[DAExtension suspend]
+ -[DAExtensionCapability .cxx_destruct]
+ -[DAExtensionCapability _activateDirect]
+ -[DAExtensionCapability _activated]
+ -[DAExtensionCapability _activated].cold.1
+ -[DAExtensionCapability _interrupted]
+ -[DAExtensionCapability _interrupted].cold.1
+ -[DAExtensionCapability _invalidate]
+ -[DAExtensionCapability _invalidate].cold.1
+ -[DAExtensionCapability _invalidated]
+ -[DAExtensionCapability _reportEvent:]
+ -[DAExtensionCapability _reportEvent:].cold.1
+ -[DAExtensionCapability _reportEvent:].cold.2
+ -[DAExtensionCapability _sandboxExtensionIssueMach:]
+ -[DAExtensionCapability _sandboxExtensionIssueMach:].cold.1
+ -[DAExtensionCapability _sandboxExtensionIssueMach:].cold.2
+ -[DAExtensionCapability _sandboxExtensionIssueMach:].cold.3
+ -[DAExtensionCapability _sandboxExtensionIssueMach:].cold.4
+ -[DAExtensionCapability _sandboxExtensionIssueMach:].cold.5
+ -[DAExtensionCapability _sandboxExtensionIssueMach:].cold.6
+ -[DAExtensionCapability _sandboxExtensionIssueMach:].cold.7
+ -[DAExtensionCapability _startCapability:]
+ -[DAExtensionCapability _startCapability:].cold.1
+ -[DAExtensionCapability _startCapability:].cold.2
+ -[DAExtensionCapability activate]
+ -[DAExtensionCapability capabilityFlag]
+ -[DAExtensionCapability capabilityID]
+ -[DAExtensionCapability descriptionWithLevel:]
+ -[DAExtensionCapability description]
+ -[DAExtensionCapability encodeWithXPCObject:]
+ -[DAExtensionCapability endpoint]
+ -[DAExtensionCapability eventHandler]
+ -[DAExtensionCapability identifier]
+ -[DAExtensionCapability initWithIdentity:device:capabilityID:]
+ -[DAExtensionCapability initWithIdentity:device:capabilityID:].cold.1
+ -[DAExtensionCapability initWithIdentity:device:capabilityID:].cold.2
+ -[DAExtensionCapability initWithIdentity:device:capabilityID:].cold.3
+ -[DAExtensionCapability initWithIdentity:device:capabilityID:].cold.4
+ -[DAExtensionCapability initWithIdentity:device:capabilityID:].cold.5
+ -[DAExtensionCapability initWithXPCObject:error:]
+ -[DAExtensionCapability invalidateWithReason:]
+ -[DAExtensionCapability invalidate]
+ -[DAExtensionCapability invalidationHandler]
+ -[DAExtensionCapability pid]
+ -[DAExtensionCapability reportEvent:]
+ -[DAExtensionCapability reportEventToExtension:]
+ -[DAExtensionCapability reportEventToExtension:].cold.1
+ -[DAExtensionCapability setEndpoint:]
+ -[DAExtensionCapability setEventHandler:]
+ -[DAExtensionCapability setInvalidationHandler:]
+ -[DAExtensionCapability setPid:]
+ -[DAExtensionEventData initWithDevice:data:]
+ -[DAExtensionEventData initWithDevice:data:sessionID:]
+ -[DAExtensionEventLifecycle .cxx_destruct]
+ -[DAExtensionEventLifecycle extensionCapability]
+ -[DAExtensionEventLifecycle previousState]
+ -[DAExtensionEventLifecycle processState]
+ -[DAExtensionEventLifecycle setExtensionCapability:]
+ -[DAExtensionEventLifecycle setPreviousState:]
+ -[DAExtensionEventLifecycle setProcessState:]
+ -[DAExtensionSession _updateIfNeededWithBlock:]
+ -[DAExtensionSession _update]
+ -[DAExtensionSession _update].cold.1
+ -[DAExtensionSession _update].cold.2
+ -[DAExtensionSession getEndpointsForCapabilityFlags:completionHandler:]
+ -[DAExtensionSession hash]
+ -[DAExtensionSession isEqual:]
+ -[DAExtensionSession launch]
+ -[DAExtensionSession resume]
+ -[DAExtensionSession suspend]
+ -[DAExtensionSession terminate]
+ -[DAExtensionSession updateWithConfiguration:]
+ -[DAExtensionSession updateWithDAExtensionSession:]
+ -[DAExtensionSessionConfiguration bluetoothRestorationID]
+ -[DAExtensionSessionConfiguration capabilityFlags]
+ -[DAExtensionSessionConfiguration eventFlags]
+ -[DAExtensionSessionConfiguration initWithBluetoothRestorationID:]
+ -[DAExtensionSessionConfiguration initWithBluetoothRestorationID:].cold.1
+ -[DAExtensionSessionConfiguration pid]
+ -[DAExtensionSessionConfiguration setBluetoothRestorationID:]
+ -[DAExtensionSessionConfiguration setCapabilityFlags:]
+ -[DAExtensionSessionConfiguration setEventFlags:]
+ -[DAExtensionSessionConfiguration setPid:]
+ -[DAExtensionSessionConfiguration updateWithDAExtensionSessionConfiguration:]
+ -[DAIncomingMessage .cxx_destruct]
+ -[DAIncomingMessage copyWithZone:]
+ -[DAIncomingMessage description]
+ -[DAIncomingMessage encodeWithCoder:]
+ -[DAIncomingMessage encryptedPayloadData]
+ -[DAIncomingMessage expiresAt]
+ -[DAIncomingMessage featureID]
+ -[DAIncomingMessage initWithCoder:]
+ -[DAIncomingMessage initWithCoder:].cold.1
+ -[DAIncomingMessage initWithMessageID:encryptedPayloadData:]
+ -[DAIncomingMessage messageID]
+ -[DAIncomingMessage payloadVersion]
+ -[DAIncomingMessage receivedAt]
+ -[DAIncomingMessage setEncryptedPayloadData:]
+ -[DAIncomingMessage setExpiresAt:]
+ -[DAIncomingMessage setFeatureID:]
+ -[DAIncomingMessage setMessageID:]
+ -[DAIncomingMessage setPayloadVersion:]
+ -[DAIncomingMessage setReceivedAt:]
+ -[DAIncomingMessage setSourceDeviceID:]
+ -[DAIncomingMessage sourceDeviceID]
+ -[DAOutgoingMessage .cxx_destruct]
+ -[DAOutgoingMessage bundleID]
+ -[DAOutgoingMessage cbRestorationID]
+ -[DAOutgoingMessage copyWithZone:]
+ -[DAOutgoingMessage description]
+ -[DAOutgoingMessage destinationDeviceID]
+ -[DAOutgoingMessage encodeWithCoder:]
+ -[DAOutgoingMessage expiresAt]
+ -[DAOutgoingMessage featureID]
+ -[DAOutgoingMessage initWithCoder:]
+ -[DAOutgoingMessage initWithCoder:].cold.1
+ -[DAOutgoingMessage initWithMessageID:payloadData:]
+ -[DAOutgoingMessage initWithMessageID:payloadFilePath:]
+ -[DAOutgoingMessage lastAttemptedAt]
+ -[DAOutgoingMessage messageID]
+ -[DAOutgoingMessage originatedAt]
+ -[DAOutgoingMessage payloadData]
+ -[DAOutgoingMessage payloadFilePath]
+ -[DAOutgoingMessage payloadSize]
+ -[DAOutgoingMessage payloadVersion]
+ -[DAOutgoingMessage queueOneIdentifier]
+ -[DAOutgoingMessage retryCount]
+ -[DAOutgoingMessage setBundleID:]
+ -[DAOutgoingMessage setCbRestorationID:]
+ -[DAOutgoingMessage setDestinationDeviceID:]
+ -[DAOutgoingMessage setExpiresAt:]
+ -[DAOutgoingMessage setFeatureID:]
+ -[DAOutgoingMessage setLastAttemptedAt:]
+ -[DAOutgoingMessage setMessageID:]
+ -[DAOutgoingMessage setOriginatedAt:]
+ -[DAOutgoingMessage setPayloadData:]
+ -[DAOutgoingMessage setPayloadFilePath:]
+ -[DAOutgoingMessage setPayloadVersion:]
+ -[DAOutgoingMessage setQueueOneIdentifier:]
+ -[DAOutgoingMessage setRetryCount:]
+ -[DAOutgoingMessage setTransportPriority:]
+ -[DAOutgoingMessage transportPriority]
+ -[DASession diagnosticControl:completion:]
+ -[DASession preflightMigrationWithConfigurations:completionHandler:]
+ -[_EXCapabilityEndpoint(CUXPCCodable) encodeWithXPCObject:]
+ -[_EXCapabilityEndpoint(CUXPCCodable) initWithXPCObject:error:]
+ GCC_except_table20
+ GCC_except_table33
+ GCC_except_table34
+ GCC_except_table37
+ GCC_except_table38
+ GCC_except_table40
+ GCC_except_table43
+ GCC_except_table46
+ GCC_except_table53
+ GCC_except_table55
+ GCC_except_table58
+ GCC_except_table59
+ GCC_except_table65
+ GCC_except_table68
+ GCC_except_table69
+ GCC_except_table7
+ GCC_except_table73
+ GCC_except_table8
+ GCC_except_table9
+ GCC_except_table90
+ OBJC_IVAR_$_DAAppAsset._adamID
+ OBJC_IVAR_$_DAAppAsset._appName
+ OBJC_IVAR_$_DAAppAsset._bundleID
+ OBJC_IVAR_$_DAAppAsset._cachedDate
+ OBJC_IVAR_$_DAAppAsset._developerName
+ OBJC_IVAR_$_DAAppAsset._iconData
+ OBJC_IVAR_$_DAAppAssetManager._cacheFileURL
+ OBJC_IVAR_$_DAAppAssetManager._queue
+ OBJC_IVAR_$_DADevice._deviceRegistry
+ OBJC_IVAR_$_DADeviceAppAccessInfo._devicePushToken
+ OBJC_IVAR_$_DADeviceAppAccessInfo._devicePushTopic
+ OBJC_IVAR_$_DADeviceRegistry._companionAppBundleID
+ OBJC_IVAR_$_DADeviceRegistry._companionAppIsOptional
+ OBJC_IVAR_$_DADeviceRegistry._friendlyName
+ OBJC_IVAR_$_DADeviceRegistry._image2xData
+ OBJC_IVAR_$_DADeviceRegistry._image3xData
+ OBJC_IVAR_$_DADeviceRegistry._manufacturerID
+ OBJC_IVAR_$_DADeviceRegistry._modelID
+ OBJC_IVAR_$_DADeviceRegistry._videoData
+ OBJC_IVAR_$_DADeviceRegistryInfo._companionAppBundleID
+ OBJC_IVAR_$_DADeviceRegistryInfo._companionAppIsOptional
+ OBJC_IVAR_$_DADeviceRegistryInfo._friendlyName
+ OBJC_IVAR_$_DADeviceRegistryInfo._image2xData
+ OBJC_IVAR_$_DADeviceRegistryInfo._image3xData
+ OBJC_IVAR_$_DADeviceRegistryInfo._videoData
+ OBJC_IVAR_$_DAEventExtension._capabilityFlag
+ OBJC_IVAR_$_DAEventExtension._sessionID
+ OBJC_IVAR_$_DAExtension._bluetoothRestorationID
+ OBJC_IVAR_$_DAExtension._capabilitesMap
+ OBJC_IVAR_$_DAExtension._capabilityFlags
+ OBJC_IVAR_$_DAExtension._enrolledFlags
+ OBJC_IVAR_$_DAExtension._extensionFlags
+ OBJC_IVAR_$_DAExtension._processMonitor
+ OBJC_IVAR_$_DAExtension._processState
+ OBJC_IVAR_$_DAExtensionCapability._activateCalled
+ OBJC_IVAR_$_DAExtensionCapability._bundleID
+ OBJC_IVAR_$_DAExtensionCapability._capabilityFlag
+ OBJC_IVAR_$_DAExtensionCapability._capabilityID
+ OBJC_IVAR_$_DAExtensionCapability._clientInvalidated
+ OBJC_IVAR_$_DAExtensionCapability._device
+ OBJC_IVAR_$_DAExtensionCapability._dispatchQueue
+ OBJC_IVAR_$_DAExtensionCapability._endpoint
+ OBJC_IVAR_$_DAExtensionCapability._eventHandler
+ OBJC_IVAR_$_DAExtensionCapability._extensionIdentity
+ OBJC_IVAR_$_DAExtensionCapability._extensionSession
+ OBJC_IVAR_$_DAExtensionCapability._identifier
+ OBJC_IVAR_$_DAExtensionCapability._invalidateCalled
+ OBJC_IVAR_$_DAExtensionCapability._invalidateDone
+ OBJC_IVAR_$_DAExtensionCapability._invalidateReason
+ OBJC_IVAR_$_DAExtensionCapability._invalidationHandler
+ OBJC_IVAR_$_DAExtensionCapability._pid
+ OBJC_IVAR_$_DAExtensionCapability._sessionUUID
+ OBJC_IVAR_$_DAExtensionCapability._xpcConnection
+ OBJC_IVAR_$_DAExtensionEventLifecycle._extensionCapability
+ OBJC_IVAR_$_DAExtensionEventLifecycle._previousState
+ OBJC_IVAR_$_DAExtensionEventLifecycle._processState
+ OBJC_IVAR_$_DAExtensionSession._changesPending
+ OBJC_IVAR_$_DAExtensionSession._extensionCapabilityMap
+ OBJC_IVAR_$_DAExtensionSessionConfiguration._bluetoothRestorationID
+ OBJC_IVAR_$_DAExtensionSessionConfiguration._capabilityFlags
+ OBJC_IVAR_$_DAExtensionSessionConfiguration._eventFlags
+ OBJC_IVAR_$_DAExtensionSessionConfiguration._pid
+ OBJC_IVAR_$_DAIncomingMessage._encryptedPayloadData
+ OBJC_IVAR_$_DAIncomingMessage._expiresAt
+ OBJC_IVAR_$_DAIncomingMessage._featureID
+ OBJC_IVAR_$_DAIncomingMessage._messageID
+ OBJC_IVAR_$_DAIncomingMessage._payloadVersion
+ OBJC_IVAR_$_DAIncomingMessage._receivedAt
+ OBJC_IVAR_$_DAIncomingMessage._sourceDeviceID
+ OBJC_IVAR_$_DAOutgoingMessage._bundleID
+ OBJC_IVAR_$_DAOutgoingMessage._cbRestorationID
+ OBJC_IVAR_$_DAOutgoingMessage._destinationDeviceID
+ OBJC_IVAR_$_DAOutgoingMessage._expiresAt
+ OBJC_IVAR_$_DAOutgoingMessage._featureID
+ OBJC_IVAR_$_DAOutgoingMessage._lastAttemptedAt
+ OBJC_IVAR_$_DAOutgoingMessage._messageID
+ OBJC_IVAR_$_DAOutgoingMessage._originatedAt
+ OBJC_IVAR_$_DAOutgoingMessage._payloadData
+ OBJC_IVAR_$_DAOutgoingMessage._payloadFilePath
+ OBJC_IVAR_$_DAOutgoingMessage._payloadVersion
+ OBJC_IVAR_$_DAOutgoingMessage._queueOneIdentifier
+ OBJC_IVAR_$_DAOutgoingMessage._retryCount
+ OBJC_IVAR_$_DAOutgoingMessage._transportPriority
+ _DAExtensionCapabilityFlagsFromString
+ _DAExtensionCapabilityFlagsToString
+ _DAExtensionCapabilityFlagsToTCCStrings
+ _DAExtensionPointEntitlementAccessoryDataProvider
+ _DAExtensionPointEntitlementAccessoryTransportSecurity
+ _DAExtensionPointIdentifierAccessoryDataProvider
+ _DAExtensionPointIdentifierAccessoryTransportSecurity
+ _DAExtensionProcessStateToString
+ _DAMessageDefaultIncomingExpirationInterval
+ _DAMessageDefaultOutgoingExpirationInterval
+ _IsAppleInternalBuild
+ _NSKeyedArchiveRootObjectKey
+ _NSStringFromClass
+ _OBJC_CLASS_$_DAAppAsset
+ _OBJC_CLASS_$_DAAppAssetManager
+ _OBJC_CLASS_$_DADeviceRegistry
+ _OBJC_CLASS_$_DADeviceRegistryInfo
+ _OBJC_CLASS_$_DAExtensionCapability
+ _OBJC_CLASS_$_DAIncomingMessage
+ _OBJC_CLASS_$_DAOutgoingMessage
+ _OBJC_CLASS_$_NSDate
+ _OBJC_CLASS_$_NSFileManager
+ _OBJC_CLASS_$_NSXPCDecoder
+ _OBJC_CLASS_$_NSXPCEncoder
+ _OBJC_CLASS_$_RBSProcessMonitor
+ _OBJC_CLASS_$_RBSProcessStateDescriptor
+ _OBJC_CLASS_$__EXCapabilityEndpoint
+ _OBJC_CLASS_$__EXCapabilityHostSession
+ _OBJC_CLASS_$__EXCapabilityHostSessionConfiguration
+ _OBJC_CLASS_$__EXCapabilitySessionIdentity
+ _OBJC_METACLASS_$_DAAppAsset
+ _OBJC_METACLASS_$_DAAppAssetManager
+ _OBJC_METACLASS_$_DADeviceRegistry
+ _OBJC_METACLASS_$_DADeviceRegistryInfo
+ _OBJC_METACLASS_$_DAExtensionCapability
+ _OBJC_METACLASS_$_DAIncomingMessage
+ _OBJC_METACLASS_$_DAOutgoingMessage
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ _OUTLINED_FUNCTION_18
+ _OUTLINED_FUNCTION_19
+ _OUTLINED_FUNCTION_20
+ _OUTLINED_FUNCTION_21
+ __30-[DAExtension _activateDirect]_block_invoke.cold.1
+ __31-[DAExtension _startExtension:]_block_invoke.cold.1
+ __32-[DAExtension _updateWithError:]_block_invoke.cold.1
+ __32-[DAExtension setEnrolledFlags:]_block_invoke.cold.1
+ __33-[DADevice descriptionWithLevel:]_block_invoke.464
+ __33-[DADevice descriptionWithLevel:]_block_invoke.469
+ __34-[DAAppAssetManager clearAllCache]_block_invoke.cold.1
+ __34-[DAAppAssetManager clearAllCache]_block_invoke.cold.2
+ __35-[DASession _activateXPCCompleted:]_block_invoke.101
+ __36-[DAExtension _startProcessMonitor:]_block_invoke.280
+ __40-[DAExtensionCapability _activateDirect]_block_invoke.109
+ __40-[DAExtensionCapability _activateDirect]_block_invoke.109.cold.1
+ __40-[DAExtensionCapability _activateDirect]_block_invoke.114
+ __40-[DAExtensionCapability _activateDirect]_block_invoke.114.cold.1
+ __40-[DAExtensionCapability _activateDirect]_block_invoke.114.cold.2
+ __40-[DAExtensionCapability _activateDirect]_block_invoke.114.cold.3
+ __40-[DAExtensionCapability _activateDirect]_block_invoke.114.cold.4
+ __41-[DAExtension _sandboxExtensionIssueMach]_block_invoke.248
+ __41-[DAExtension _sandboxExtensionIssueMach]_block_invoke.248.cold.1
+ __41-[DAExtension _sandboxExtensionIssueMach]_block_invoke.cold.1
+ __41-[DAExtension _sandboxExtensionIssueMach]_block_invoke_2.cold.1
+ __41-[DAExtension _sandboxExtensionIssueMach]_block_invoke_3.cold.1
+ __42-[DAExtensionCapability _startCapability:]_block_invoke.cold.1
+ __42-[DASession diagnosticControl:completion:]_block_invoke.cold.1
+ __42-[DASession diagnosticControl:completion:]_block_invoke_2.cold.1
+ __43-[DAExtension launchCapabilitiesWithFlags:]_block_invoke_2.cold.1
+ __43-[DAExtension resumeCapabilitiesWithFlags:]_block_invoke_2.cold.1
+ __48-[DAExtension _extensionEnsureStartedWithError:]_block_invoke.188
+ __48-[DAExtensionCapability reportEventToExtension:]_block_invoke_2.cold.1
+ __51-[DASimulatedDeviceDiscovery _bonjourEnsureStarted]_block_invoke.109
+ __52-[DAExtensionCapability _sandboxExtensionIssueMach:]_block_invoke.152
+ __52-[DAExtensionCapability _sandboxExtensionIssueMach:]_block_invoke.152.cold.1
+ __52-[DAExtensionCapability _sandboxExtensionIssueMach:]_block_invoke.cold.1
+ __52-[DAExtensionCapability _sandboxExtensionIssueMach:]_block_invoke_2.cold.1
+ __53-[DASimulatedDeviceDiscovery _bluetoothEnsureStarted]_block_invoke.86
+ __55-[DAAppAssetManager getAppAssetForBundleID:completion:]_block_invoke.cold.1
+ __55-[DAAppAssetManager getAppAssetForBundleID:completion:]_block_invoke.cold.2
+ __55-[DAAppAssetManager getAppAssetForBundleID:completion:]_block_invoke_2.157
+ __57-[DAExtension _capabilitiesEnsureStartedWithFlags:error:]_block_invoke.225
+ __57-[DAExtension _capabilitiesEnsureStartedWithFlags:error:]_block_invoke.225.cold.1
+ __57-[DAExtension _capabilitiesEnsureStoppedWithFlags:error:]_block_invoke.cold.1
+ __63-[_EXCapabilityEndpoint(CUXPCCodable) initWithXPCObject:error:]_block_invoke.cold.1
+ __68-[DASession preflightMigrationWithConfigurations:completionHandler:]_block_invoke.cold.1
+ __68-[DASession preflightMigrationWithConfigurations:completionHandler:]_block_invoke_2.cold.1
+ __68-[DASession preflightMigrationWithConfigurations:completionHandler:]_block_invoke_2.cold.2
+ __71-[DAExtensionSession getEndpointsForCapabilityFlags:completionHandler:]_block_invoke.204
+ __71-[DAExtensionSession getEndpointsForCapabilityFlags:completionHandler:]_block_invoke.208
+ __OBJC_$_CATEGORY_INSTANCE_METHODS__EXCapabilityEndpoint_$_CUXPCCodable
+ __OBJC_$_CATEGORY__EXCapabilityEndpoint_$_CUXPCCodable
+ __OBJC_$_CLASS_METHODS_DAAppAsset
+ __OBJC_$_CLASS_METHODS_DAAppAssetManager
+ __OBJC_$_CLASS_METHODS_DADeviceRegistry
+ __OBJC_$_CLASS_METHODS_DAExtensionSession
+ __OBJC_$_CLASS_METHODS_DAIncomingMessage
+ __OBJC_$_CLASS_METHODS_DAOutgoingMessage
+ __OBJC_$_CLASS_PROP_LIST_DAAppAsset
+ __OBJC_$_CLASS_PROP_LIST_DAAppAssetManager
+ __OBJC_$_CLASS_PROP_LIST_DADeviceRegistry
+ __OBJC_$_CLASS_PROP_LIST_DAIncomingMessage
+ __OBJC_$_CLASS_PROP_LIST_DAOutgoingMessage
+ __OBJC_$_INSTANCE_METHODS_DAAppAsset
+ __OBJC_$_INSTANCE_METHODS_DAAppAssetManager
+ __OBJC_$_INSTANCE_METHODS_DADeviceRegistry(DeviceAccess)
+ __OBJC_$_INSTANCE_METHODS_DADeviceRegistryInfo
+ __OBJC_$_INSTANCE_METHODS_DAExtensionCapability
+ __OBJC_$_INSTANCE_METHODS_DAIncomingMessage
+ __OBJC_$_INSTANCE_METHODS_DAOutgoingMessage
+ __OBJC_$_INSTANCE_VARIABLES_DAAppAsset
+ __OBJC_$_INSTANCE_VARIABLES_DAAppAssetManager
+ __OBJC_$_INSTANCE_VARIABLES_DADeviceRegistry
+ __OBJC_$_INSTANCE_VARIABLES_DADeviceRegistryInfo
+ __OBJC_$_INSTANCE_VARIABLES_DAExtensionCapability
+ __OBJC_$_INSTANCE_VARIABLES_DAExtensionEventLifecycle
+ __OBJC_$_INSTANCE_VARIABLES_DAIncomingMessage
+ __OBJC_$_INSTANCE_VARIABLES_DAOutgoingMessage
+ __OBJC_$_PROP_LIST_DAAppAsset
+ __OBJC_$_PROP_LIST_DADeviceRegistry
+ __OBJC_$_PROP_LIST_DADeviceRegistryInfo
+ __OBJC_$_PROP_LIST_DAExtensionCapability
+ __OBJC_$_PROP_LIST_DAExtensionEventLifecycle
+ __OBJC_$_PROP_LIST_DAIncomingMessage
+ __OBJC_$_PROP_LIST_DAOutgoingMessage
+ __OBJC_CATEGORY_PROTOCOLS_$__EXCapabilityEndpoint_$_CUXPCCodable
+ __OBJC_CLASS_PROTOCOLS_$_DAAppAsset
+ __OBJC_CLASS_PROTOCOLS_$_DADeviceRegistry
+ __OBJC_CLASS_PROTOCOLS_$_DADeviceRegistryInfo
+ __OBJC_CLASS_PROTOCOLS_$_DAExtensionCapability
+ __OBJC_CLASS_PROTOCOLS_$_DAIncomingMessage
+ __OBJC_CLASS_PROTOCOLS_$_DAOutgoingMessage
+ __OBJC_CLASS_RO_$_DAAppAsset
+ __OBJC_CLASS_RO_$_DAAppAssetManager
+ __OBJC_CLASS_RO_$_DADeviceRegistry
+ __OBJC_CLASS_RO_$_DADeviceRegistryInfo
+ __OBJC_CLASS_RO_$_DAExtensionCapability
+ __OBJC_CLASS_RO_$_DAIncomingMessage
+ __OBJC_CLASS_RO_$_DAOutgoingMessage
+ __OBJC_METACLASS_RO_$_DAAppAsset
+ __OBJC_METACLASS_RO_$_DAAppAssetManager
+ __OBJC_METACLASS_RO_$_DADeviceRegistry
+ __OBJC_METACLASS_RO_$_DADeviceRegistryInfo
+ __OBJC_METACLASS_RO_$_DAExtensionCapability
+ __OBJC_METACLASS_RO_$_DAIncomingMessage
+ __OBJC_METACLASS_RO_$_DAOutgoingMessage
+ ___21-[DAExtension launch]_block_invoke
+ ___21-[DAExtension launch]_block_invoke_2
+ ___21-[DAExtension resume]_block_invoke
+ ___21-[DAExtension resume]_block_invoke_2
+ ___22-[DAExtension suspend]_block_invoke
+ ___28-[DAExtensionSession launch]_block_invoke
+ ___28-[DAExtensionSession resume]_block_invoke
+ ___29-[DAExtensionSession suspend]_block_invoke
+ ___31-[DAExtension _startExtension:]_block_invoke
+ ___31-[DAExtensionSession terminate]_block_invoke
+ ___32-[DAExtension _updateWithError:]_block_invoke
+ ___32-[DAExtension setEnrolledFlags:]_block_invoke
+ ___33-[DAAppAssetManager _cacheAsset:]_block_invoke
+ ___33-[DAAppAssetManager _pruneCache:]_block_invoke
+ ___33-[DAExtensionCapability activate]_block_invoke
+ ___34+[DAAppAssetManager sharedManager]_block_invoke
+ ___34-[DAAppAssetManager clearAllCache]_block_invoke
+ ___35-[DAExtensionCapability invalidate]_block_invoke
+ ___36-[DAExtension _startProcessMonitor:]_block_invoke
+ ___36-[DAExtension _startProcessMonitor:]_block_invoke_2
+ ___36-[DAExtension _startProcessMonitor:]_block_invoke_3
+ ___37-[DAExtensionCapability reportEvent:]_block_invoke
+ ___40-[DAExtensionCapability _activateDirect]_block_invoke
+ ___40-[DAExtensionCapability _activateDirect]_block_invoke_2
+ ___40-[DAExtensionCapability _activateDirect]_block_invoke_3
+ ___41-[DAExtension _sandboxExtensionIssueMach]_block_invoke
+ ___41-[DAExtension _sandboxExtensionIssueMach]_block_invoke_2
+ ___41-[DAExtension _sandboxExtensionIssueMach]_block_invoke_3
+ ___42-[DAExtensionCapability _startCapability:]_block_invoke
+ ___42-[DASession diagnosticControl:completion:]_block_invoke
+ ___42-[DASession diagnosticControl:completion:]_block_invoke_2
+ ___43-[DAExtension launchCapabilitiesWithFlags:]_block_invoke
+ ___43-[DAExtension launchCapabilitiesWithFlags:]_block_invoke_2
+ ___43-[DAExtension resumeCapabilitiesWithFlags:]_block_invoke
+ ___43-[DAExtension resumeCapabilitiesWithFlags:]_block_invoke_2
+ ___44+[DASession fetchAppAssetForBundleID:error:]_block_invoke
+ ___44-[DAAppAssetManager removeCacheForBundleID:]_block_invoke
+ ___44-[DAExtension _handleCapabilityInterrupted:]_block_invoke
+ ___44-[DAExtension _handleCapabilityInterrupted:]_block_invoke_2
+ ___44-[DAExtension _handleCapabilityInvalidated:]_block_invoke
+ ___44-[DAExtension suspendCapabilitiesWithFlags:]_block_invoke
+ ___46-[DAExtensionCapability invalidateWithReason:]_block_invoke
+ ___46-[DAExtensionSession updateWithConfiguration:]_block_invoke
+ ___47-[DAExtensionSession _updateIfNeededWithBlock:]_block_invoke
+ ___48-[DAExtension _extensionEnsureStartedWithError:]_block_invoke
+ ___48-[DAExtension _extensionEnsureStartedWithError:]_block_invoke_2
+ ___48-[DAExtension _extensionEnsureStartedWithError:]_block_invoke_3
+ ___48-[DAExtensionCapability reportEventToExtension:]_block_invoke
+ ___48-[DAExtensionCapability reportEventToExtension:]_block_invoke_2
+ ___49+[DASession testProxFlow:manufacturerID:modelID:]_block_invoke
+ ___52-[DAExtensionCapability _sandboxExtensionIssueMach:]_block_invoke
+ ___52-[DAExtensionCapability _sandboxExtensionIssueMach:]_block_invoke_2
+ ___55-[DAAppAssetManager getAppAssetForBundleID:completion:]_block_invoke
+ ___55-[DAAppAssetManager getAppAssetForBundleID:completion:]_block_invoke_2
+ ___55-[DAAppAssetManager getAppAssetForBundleID:completion:]_block_invoke_3
+ ___57-[DAExtension _capabilitiesEnsureStartedWithFlags:error:]_block_invoke
+ ___57-[DAExtension _capabilitiesEnsureStartedWithFlags:error:]_block_invoke_2
+ ___57-[DAExtension _capabilitiesEnsureStoppedWithFlags:error:]_block_invoke
+ ___59-[_EXCapabilityEndpoint(CUXPCCodable) encodeWithXPCObject:]_block_invoke
+ ___62+[DAExtensionSession bluetoothRestorationIDForBundleID:error:]_block_invoke
+ ___62+[DAExtensionSession launchExtensionWithBundle:extensionType:]_block_invoke
+ ___62+[DAExtensionSession resumeExtensionWithBundle:extensionType:]_block_invoke
+ ___63+[DAExtensionSession suspendExtensionWithBundle:extensionType:]_block_invoke
+ ___63-[_EXCapabilityEndpoint(CUXPCCodable) initWithXPCObject:error:]_block_invoke
+ ___64+[DASession preflightMigrationWithConfigurations:session:error:]_block_invoke
+ ___68-[DASession preflightMigrationWithConfigurations:completionHandler:]_block_invoke
+ ___68-[DASession preflightMigrationWithConfigurations:completionHandler:]_block_invoke_2
+ ___71-[DAExtensionSession getEndpointsForCapabilityFlags:completionHandler:]_block_invoke
+ ___71-[DAExtensionSession getEndpointsForCapabilityFlags:completionHandler:]_block_invoke_2
+ ___88+[DAExtensionSession suspendExtensionWithBundle:extensionType:extensionCapabilityFlags:]_block_invoke
+ ___NSDictionary0__struct
+ ___block_descriptor_32_e35_q24?0"DAAppAsset"8"DAAppAsset"16l
+ ___block_descriptor_40_e8_32s_e26_v16?0"DAEventExtension"8l
+ ___block_descriptor_40_e8_32s_e37_B24?0r*8"NSObject<OS_xpc_object>"16l
+ ___block_descriptor_40_e8_32s_e74_v32?0"RBSProcessMonitor"8"RBSProcessHandle"16"RBSProcessStateUpdate"24l
+ ___block_descriptor_44_e8_32bs_e40_v16?0"<RBSProcessMonitorConfiguring>"8l
+ ___block_descriptor_48_e8_32r_e5_v8?0l
+ ___block_descriptor_48_e8_32s40r_e46_v24?0"_EXCapabilityHostSession"8"NSError"16l
+ ___block_descriptor_48_e8_32s40s_e5_B8?0l
+ ___block_descriptor_48_e8_32s40w_e5_v8?0l
+ ___block_descriptor_56_e8_32bs40r48r_e33_v16?0"NSObject<OS_xpc_object>"8l
+ ___block_descriptor_56_e8_32r40r_e48_v32?0"NSNumber"8"DAExtensionCapability"16^B24l
+ ___block_descriptor_56_e8_32r_e5_v8?0l
+ ___block_descriptor_56_e8_32s40bs48w_e5_v8?0l
+ ___block_descriptor_56_e8_32s40s_e5_v8?0l
+ ___copy_helper_block_e8_32b40r48r
+ ___copy_helper_block_e8_32s40b48w
+ ___copy_helper_block_e8_32s40w
+ ___destroy_helper_block_e8_32s40s48w
+ ___destroy_helper_block_e8_32s40w
+ __block_literal_global.157
+ __block_literal_global.184
+ __block_literal_global.191
+ __block_literal_global.197
+ __block_literal_global.204
+ __block_literal_global.213
+ __block_literal_global.230
+ __block_literal_global.232
+ __block_literal_global.233
+ __block_literal_global.236
+ __block_literal_global.241
+ __block_literal_global.243
+ __block_literal_global.250
+ __dispatch_queue_attr_concurrent
+ _container_system_group_path_for_identifier
+ _dispatch_after
+ _dispatch_barrier_async
+ _dispatch_barrier_sync
+ _dispatch_time
+ _gLogCategory_DAAppAssetManager
+ _gLogCategory_DAExtensionCapability
+ _objc_copyWeak
+ _objc_initWeak
+ _objc_msgSend$URLByAppendingPathComponent:isDirectory:
+ _objc_msgSend$_cacheAsset:
+ _objc_msgSend$_capabilitiesEnsureStartedWithFlags:error:
+ _objc_msgSend$_capabilitiesEnsureStoppedWithFlags:error:
+ _objc_msgSend$_createCacheFileURL
+ _objc_msgSend$_extensionEnsureStartedWithError:
+ _objc_msgSend$_getPartialIPsCompleted:completionHandler:
+ _objc_msgSend$_handleCapabilityInterrupted:
+ _objc_msgSend$_handleCapabilityInvalidated:
+ _objc_msgSend$_handleProcessStateUpdate:process:
+ _objc_msgSend$_invalidateCapabilities
+ _objc_msgSend$_loadCache
+ _objc_msgSend$_loadCachedAssetForBundleID:
+ _objc_msgSend$_pruneCache:
+ _objc_msgSend$_removeCapabilityWithFlag:
+ _objc_msgSend$_sandboxExtensionIssueMach
+ _objc_msgSend$_sandboxExtensionIssueMach:
+ _objc_msgSend$_startCapability:
+ _objc_msgSend$_startExtension:
+ _objc_msgSend$_startProcessMonitor:
+ _objc_msgSend$_suspend
+ _objc_msgSend$_update
+ _objc_msgSend$_updateIfNeededWithBlock:
+ _objc_msgSend$_updateWithError:
+ _objc_msgSend$_writeCache:
+ _objc_msgSend$attributes
+ _objc_msgSend$base64EncodedStringWithOptions:
+ _objc_msgSend$beginEncoding
+ _objc_msgSend$beginReadingFromXPCObject:
+ _objc_msgSend$bluetoothRestorationID
+ _objc_msgSend$bundle
+ _objc_msgSend$cachedDate
+ _objc_msgSend$capabilitiesForFlags:
+ _objc_msgSend$capabilityEndpoint
+ _objc_msgSend$capabilityFlag
+ _objc_msgSend$capabilityFlags
+ _objc_msgSend$capabilityID
+ _objc_msgSend$companionAppBundleID
+ _objc_msgSend$companionAppIsOptional
+ _objc_msgSend$compare:
+ _objc_msgSend$componentsSeparatedByString:
+ _objc_msgSend$containsString:
+ _objc_msgSend$createDirectoryAtURL:withIntermediateDirectories:attributes:error:
+ _objc_msgSend$dataWithContentsOfURL:options:error:
+ _objc_msgSend$date
+ _objc_msgSend$decodeObjectOfClass:forKey:
+ _objc_msgSend$defaultManager
+ _objc_msgSend$descriptor
+ _objc_msgSend$dictionaryWithCapacity:
+ _objc_msgSend$domain
+ _objc_msgSend$extensionCapability
+ _objc_msgSend$fetchAppAssetForBundleID:error:
+ _objc_msgSend$fileURLWithFileSystemRepresentation:isDirectory:relativeToURL:
+ _objc_msgSend$fileURLWithPath:
+ _objc_msgSend$finishEncoding
+ _objc_msgSend$friendlyName
+ _objc_msgSend$image2xData
+ _objc_msgSend$image3xData
+ _objc_msgSend$initInternal
+ _objc_msgSend$initWithBundleID:adamID:appName:developerName:iconData:
+ _objc_msgSend$initWithCapabilityID:sessionUUID:
+ _objc_msgSend$initWithDevice:eventType:extensionType:
+ _objc_msgSend$initWithExtensionIdentity:sessionIdentity:invalidationHandler:
+ _objc_msgSend$initWithIdentity:device:capabilityID:
+ _objc_msgSend$initWithManufacturerID:modelID:friendlyName:image2xData:image3xData:videoData:companionAppBundleID:companionAppIsOptional:
+ _objc_msgSend$initWithManufacturerID:modelID:info:
+ _objc_msgSend$initWithMessageID:encryptedPayloadData:
+ _objc_msgSend$initWithMessageID:payloadData:
+ _objc_msgSend$invalidateDone
+ _objc_msgSend$isExpired
+ _objc_msgSend$lastObject
+ _objc_msgSend$mainBundle
+ _objc_msgSend$manufacturerID
+ _objc_msgSend$modelID
+ _objc_msgSend$monitorWithConfiguration:
+ _objc_msgSend$networkEndpoint
+ _objc_msgSend$objectAtIndexedSubscript:
+ _objc_msgSend$path
+ _objc_msgSend$remoteObjectProxy
+ _objc_msgSend$removeItemAtURL:error:
+ _objc_msgSend$sessionWithConfiguration:completion:
+ _objc_msgSend$setBluetoothRestorationID:
+ _objc_msgSend$setCapabilityFlag:
+ _objc_msgSend$setCompanionAppBundleID:
+ _objc_msgSend$setCompanionAppIsOptional:
+ _objc_msgSend$setEventHandler:
+ _objc_msgSend$setEvents:
+ _objc_msgSend$setExtensionCapability:
+ _objc_msgSend$setFriendlyName:
+ _objc_msgSend$setImage2xData:
+ _objc_msgSend$setImage3xData:
+ _objc_msgSend$setInvalidateDone:
+ _objc_msgSend$setPid:
+ _objc_msgSend$setPredicates:
+ _objc_msgSend$setPreviousState:
+ _objc_msgSend$setProcessState:
+ _objc_msgSend$setSessionID:
+ _objc_msgSend$setStateDescriptor:
+ _objc_msgSend$setUpdateHandler:
+ _objc_msgSend$setValues:
+ _objc_msgSend$setVideoData:
+ _objc_msgSend$setWithObjects:
+ _objc_msgSend$sortedArrayUsingComparator:
+ _objc_msgSend$startDiscoveryWithSession:
+ _objc_msgSend$startExtension:bundleID:type:
+ _objc_msgSend$stopDiscoveryWithSession:
+ _objc_msgSend$substringFromIndex:
+ _objc_msgSend$substringToIndex:
+ _objc_msgSend$taskState
+ _objc_msgSend$timeIntervalSinceDate:
+ _objc_msgSend$txtRecordData
+ _objc_msgSend$unsignedLongValue
+ _objc_msgSend$updateWithDAExtensionSessionConfiguration:
+ _objc_msgSend$videoData
+ _objc_msgSend$writeToURL:options:error:
+ _strlen
+ _xpc_connection_send_message
+ _xpc_dictionary_apply
+ sharedManager.onceToken
+ sharedManager.sSharedManager
- -[DAExtension dispatchQueue]
- -[DAExtension reportEvent:].cold.1
- -[DAExtension setDispatchQueue:]
- -[DAExtensionEventData capabilityFlags]
- -[DAExtensionEventData initWithDevice:data:capabilityFlag:]
- GCC_except_table18
- GCC_except_table26
- GCC_except_table5
- GCC_except_table54
- GCC_except_table60
- GCC_except_table85
- OBJC_IVAR_$_DAExtensionEventData._capabilityFlags
- _NSAppendPrintF_safe
- __30-[DAExtension _activateDirect]_block_invoke.57
- __30-[DAExtension _activateDirect]_block_invoke.80
- __30-[DAExtension _activateDirect]_block_invoke.80.cold.1
- __30-[DAExtension _activateDirect]_block_invoke_2.82
- __30-[DAExtension _activateDirect]_block_invoke_2.82.cold.1
- __30-[DAExtension _activateDirect]_block_invoke_4.cold.1
- __33-[DADevice descriptionWithLevel:]_block_invoke.380
- __33-[DADevice descriptionWithLevel:]_block_invoke.385
- __35-[DASession _activateXPCCompleted:]_block_invoke.26
- __38-[DAExtension reportEventToExtension:]_block_invoke.cold.1
- __38-[DAExtension reportEventToExtension:]_block_invoke.cold.2
- __51-[DASimulatedDeviceDiscovery _bonjourEnsureStarted]_block_invoke.34
- __53-[DASimulatedDeviceDiscovery _bluetoothEnsureStarted]_block_invoke.11
- ___30-[DAExtension _activateDirect]_block_invoke_2
- ___30-[DAExtension _activateDirect]_block_invoke_3
- ___30-[DAExtension _activateDirect]_block_invoke_4
- __block_literal_global.109
- __block_literal_global.118
- __block_literal_global.143
- __block_literal_global.89
- __block_literal_global.93
- __block_literal_global.96
- _objc_msgSend$startExtension:bundleID:
- _objc_retainAutoreleaseReturnValue

```

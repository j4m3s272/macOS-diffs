## CascadeEngine

> `/System/Library/PrivateFrameworks/CascadeEngine.framework/Versions/A/CascadeEngine`

```diff

-200.1.0.0.0
-  __TEXT.__text: 0x2406c
+200.5.0.0.0
+  __TEXT.__text: 0x24534
   __TEXT.__auth_stubs: 0x550
-  __TEXT.__objc_methlist: 0x186c
+  __TEXT.__objc_methlist: 0x189c
   __TEXT.__const: 0x128
-  __TEXT.__gcc_except_tab: 0x7ac
-  __TEXT.__cstring: 0x131b
-  __TEXT.__oslogstring: 0x37bc
+  __TEXT.__gcc_except_tab: 0x7e0
+  __TEXT.__cstring: 0x13e6
+  __TEXT.__oslogstring: 0x37f9
   __TEXT.__dlopen_cstrs: 0x47
-  __TEXT.__unwind_info: 0x8d8
-  __TEXT.__objc_classname: 0x46f
-  __TEXT.__objc_methname: 0x5526
-  __TEXT.__objc_methtype: 0x1066
-  __TEXT.__objc_stubs: 0x46a0
+  __TEXT.__unwind_info: 0x8d0
+  __TEXT.__objc_classname: 0x465
+  __TEXT.__objc_methname: 0x5683
+  __TEXT.__objc_methtype: 0x109c
+  __TEXT.__objc_stubs: 0x4760
   __DATA_CONST.__got: 0x278
-  __DATA_CONST.__const: 0x1d8
+  __DATA_CONST.__const: 0x1f0
   __DATA_CONST.__objc_classlist: 0xd8
   __DATA_CONST.__objc_catlist: 0x10
-  __DATA_CONST.__objc_protolist: 0x98
+  __DATA_CONST.__objc_protolist: 0x90
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x13f0
+  __DATA_CONST.__objc_selrefs: 0x1420
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0xd0
   __DATA_CONST.__objc_arraydata: 0xb8
   __AUTH_CONST.__auth_got: 0x2c0
-  __AUTH_CONST.__const: 0xc00
-  __AUTH_CONST.__cfstring: 0x12e0
-  __AUTH_CONST.__objc_const: 0x3330
+  __AUTH_CONST.__const: 0xc30
+  __AUTH_CONST.__cfstring: 0x13e0
+  __AUTH_CONST.__objc_const: 0x3350
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_intobj: 0xf0
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0x410
-  __DATA.__objc_ivar: 0x298
-  __DATA.__data: 0x720
+  __AUTH.__objc_data: 0x3c0
+  __DATA.__objc_ivar: 0x29c
+  __DATA.__data: 0x6c0
   __DATA.__bss: 0x30
-  __DATA_DIRTY.__objc_data: 0x460
+  __DATA_DIRTY.__objc_data: 0x4b0
   __DATA_DIRTY.__bss: 0x38
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 378C44E2-9D81-309D-AF25-930AA88E3BF2
-  Functions: 762
-  Symbols:   2108
+  UUID: 6EEC9CD6-5D98-3057-8A32-16EC84ABD0BB
+  Functions: 764
+  Symbols:   2112
   CStrings:  0
 
Symbols:
+ -[CCRapportManager discoveryControlFlagsForDevicePlatform:]
+ -[CCRapportManager discoveryControlFlagsForDevicePlatform:].cold.1
+ -[CCRapportManager fileTransferSessionCacheKeyWithServerDevice:clientTargetDeviceID:]
+ -[CCRapportManager fulfillFileTransferSessionFromClientDevice:withTargetDeviceID:peerPublicKey:error:]
+ -[CCRapportManager initiateFileTransferSessionWithServerDevice:error:]
+ -[CCRapportManager isNoAWDLDiscoverySupportedForDevicePlatform:]
+ -[CCRapportSyncEngine didRemoteDeviceInitiateSyncWithMessage:beforeLocalInteraction:]
+ -[CCRapportSyncEngine validateInRequest:inOptions:inResponseHandler:isInitiatingRequest:outPlatform:]
+ -[CCRapportSyncEngine validateInRequest:inOptions:inResponseHandler:isInitiatingRequest:outPlatform:].cold.1
+ -[CCRapportSyncEngine validateInRequest:inOptions:inResponseHandler:isInitiatingRequest:outPlatform:].cold.2
+ -[CCRapportSyncEngine validateInRequest:inOptions:inResponseHandler:isInitiatingRequest:outPlatform:].cold.3
+ -[CCRapportSyncEngine validateInRequest:inOptions:inResponseHandler:isInitiatingRequest:outPlatform:].cold.4
+ -[CCRapportSyncInteraction initiatingRequestSentWalltime]
+ -[CCRapportSyncInteraction setInitiatingRequestSentWalltime:]
+ -[CCRapportSyncSession _setNextInteractionTimeout:]
+ -[CCRapportSyncSession cancelInteractionType:withDevice:dueToError:]
+ -[CCRapportSyncSession cancelInteractionType:withDevice:dueToError:].cold.1
+ GCC_except_table117
+ GCC_except_table120
+ GCC_except_table121
+ GCC_except_table126
+ GCC_except_table129
+ GCC_except_table18
+ GCC_except_table32
+ GCC_except_table38
+ GCC_except_table43
+ GCC_except_table53
+ GCC_except_table63
+ OBJC_IVAR_$_CCRapportSyncInteraction._initiatingRequestSentWalltime
+ __102-[CCRapportManager fulfillFileTransferSessionFromClientDevice:withTargetDeviceID:peerPublicKey:error:]_block_invoke.cold.1
+ __49-[CCRapportSyncEngine setDiscoveryRequestHandler]_block_invoke.77
+ __57-[CCRapportSyncEngine fetchMergeableDeltasRequestHandler]_block_invoke.92
+ ___102-[CCRapportManager fulfillFileTransferSessionFromClientDevice:withTargetDeviceID:peerPublicKey:error:]_block_invoke
+ ___51-[CCRapportSyncSession _setNextInteractionTimeout:]_block_invoke
+ ___block_descriptor_48_e8_32w_e5_v8?0l
+ __block_literal_global.100
+ __block_literal_global.102
+ __block_literal_global.98
+ _objc_msgSend$_setNextInteractionTimeout:
+ _objc_msgSend$cancelInteractionType:withDevice:dueToError:
+ _objc_msgSend$didRemoteDeviceInitiateSyncWithMessage:beforeLocalInteraction:
+ _objc_msgSend$discoveryControlFlagsForDevicePlatform:
+ _objc_msgSend$fileTransferSessionCacheKeyWithServerDevice:clientTargetDeviceID:
+ _objc_msgSend$fulfillFileTransferSessionFromClientDevice:withTargetDeviceID:peerPublicKey:error:
+ _objc_msgSend$initiateFileTransferSessionWithServerDevice:error:
+ _objc_msgSend$initiatingRequestSentWalltime
+ _objc_msgSend$isNoAWDLDiscoverySupportedForDevicePlatform:
+ _objc_msgSend$setInitiatingRequestSentWalltime:
+ _objc_msgSend$validateInRequest:inOptions:inResponseHandler:isInitiatingRequest:outPlatform:
- -[CCRapportDevice copyWithZone:]
- -[CCRapportManager buildFileTransferSessionWithTargetDeviceIdentifier:]
- -[CCRapportManager buildFileTransferSessionWithTargetDeviceIdentifier:].cold.1
- -[CCRapportManager buildFileTransferSessionWithTargetDeviceIdentifier:].cold.2
- -[CCRapportManager createDiscoveryClientIfNotExists].cold.1
- -[CCRapportManager initiateFileTransferSesionBackToTargetDeviceWithIdentifier:withExchangedPeerPublicKey:]
- -[CCRapportManager initiateFileTransferSesionBackToTargetDeviceWithIdentifier:withExchangedPeerPublicKey:].cold.1
- -[CCRapportManager initiateFileTransferSesionBackToTargetDeviceWithIdentifier:withExchangedPeerPublicKey:].cold.2
- -[CCRapportSyncEngine validateInRequest:inOptions:inResponseHandler:createInteraction:outPlatform:]
- -[CCRapportSyncEngine validateInRequest:inOptions:inResponseHandler:createInteraction:outPlatform:].cold.1
- -[CCRapportSyncEngine validateInRequest:inOptions:inResponseHandler:createInteraction:outPlatform:].cold.2
- -[CCRapportSyncEngine validateInRequest:inOptions:inResponseHandler:createInteraction:outPlatform:].cold.3
- -[CCRapportSyncSession _setNextInteractionTimeout]
- -[CCRapportSyncSession cancelInteractionType:withDevice:error:]
- -[CCRapportSyncSession cancelInteractionType:withDevice:error:].cold.1
- GCC_except_table115
- GCC_except_table118
- GCC_except_table119
- GCC_except_table124
- GCC_except_table127
- GCC_except_table16
- GCC_except_table36
- GCC_except_table41
- GCC_except_table51
- GCC_except_table62
- GCC_except_table94
- __106-[CCRapportManager initiateFileTransferSesionBackToTargetDeviceWithIdentifier:withExchangedPeerPublicKey:]_block_invoke.cold.1
- __49-[CCRapportSyncEngine setDiscoveryRequestHandler]_block_invoke.71
- __49-[CCRapportSyncEngine setDiscoveryRequestHandler]_block_invoke.cold.2
- __57-[CCRapportSyncEngine fetchMergeableDeltasRequestHandler]_block_invoke.89
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSCopying
- __OBJC_$_PROTOCOL_METHOD_TYPES_NSCopying
- __OBJC_LABEL_PROTOCOL_$_NSCopying
- __OBJC_PROTOCOL_$_NSCopying
- ___106-[CCRapportManager initiateFileTransferSesionBackToTargetDeviceWithIdentifier:withExchangedPeerPublicKey:]_block_invoke
- ___50-[CCRapportSyncSession _setNextInteractionTimeout]_block_invoke
- __block_literal_global.95
- __block_literal_global.97
- __block_literal_global.99
- _objc_msgSend$_setNextInteractionTimeout
- _objc_msgSend$buildFileTransferSessionWithTargetDeviceIdentifier:
- _objc_msgSend$cancelInteractionType:withDevice:error:
- _objc_msgSend$initiateFileTransferSesionBackToTargetDeviceWithIdentifier:withExchangedPeerPublicKey:
- _objc_msgSend$validateInRequest:inOptions:inResponseHandler:createInteraction:outPlatform:

```

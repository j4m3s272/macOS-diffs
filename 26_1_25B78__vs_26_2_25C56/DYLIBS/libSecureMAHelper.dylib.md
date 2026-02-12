## libSecureMAHelper.dylib

> `/usr/lib/libSecureMAHelper.dylib`

```diff

-1837.41.1.0.0
-  __TEXT.__text: 0x24514
-  __TEXT.__auth_stubs: 0xbb0
-  __TEXT.__objc_methlist: 0x8cc
+1837.60.34.0.0
+  __TEXT.__text: 0x21a4c
+  __TEXT.__auth_stubs: 0xba0
+  __TEXT.__objc_methlist: 0x6c4
   __TEXT.__const: 0x520
-  __TEXT.__cstring: 0x788a
-  __TEXT.__oslogstring: 0x2f98
-  __TEXT.__gcc_except_tab: 0xc44
-  __TEXT.__unwind_info: 0x600
-  __TEXT.__objc_classname: 0x13e
-  __TEXT.__objc_methname: 0x201d
-  __TEXT.__objc_methtype: 0x571
-  __TEXT.__objc_stubs: 0x2200
-  __DATA_CONST.__got: 0x2b0
+  __TEXT.__cstring: 0x757a
+  __TEXT.__oslogstring: 0x2aef
+  __TEXT.__gcc_except_tab: 0xa5c
+  __TEXT.__unwind_info: 0x5c8
+  __TEXT.__objc_classname: 0xb8
+  __TEXT.__objc_methname: 0x1bf4
+  __TEXT.__objc_methtype: 0x2be
+  __TEXT.__objc_stubs: 0x1fa0
+  __DATA_CONST.__got: 0x2a8
   __DATA_CONST.__const: 0xd98
   __DATA_CONST.__objc_classlist: 0x38
-  __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xa00
-  __DATA_CONST.__objc_protorefs: 0x18
+  __DATA_CONST.__objc_selrefs: 0x8e0
   __DATA_CONST.__objc_superrefs: 0x38
   __DATA_CONST.__objc_arraydata: 0x2e8
-  __AUTH_CONST.__auth_got: 0x5e8
+  __AUTH_CONST.__auth_got: 0x5e0
   __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x750
-  __AUTH_CONST.__cfstring: 0x81c0
-  __AUTH_CONST.__objc_const: 0xb00
+  __AUTH_CONST.__const: 0x710
+  __AUTH_CONST.__cfstring: 0x7fa0
+  __AUTH_CONST.__objc_const: 0x978
   __AUTH_CONST.__objc_intobj: 0x8d0
   __AUTH_CONST.__objc_arrayobj: 0xd8
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0x230
   __DATA.__objc_ivar: 0x50
-  __DATA.__data: 0x238
-  __DATA.__bss: 0x268
+  __DATA.__data: 0xb8
+  __DATA.__bss: 0x248
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/DiskArbitration.framework/Versions/A/DiskArbitration
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libauthinstall.dylib
   - /usr/lib/libimage4.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 83043396-2904-3A07-BED1-C5F35732130B
-  Functions: 504
-  Symbols:   1419
+  UUID: 7B116FA2-6B45-3760-852D-D6C6E68E2756
+  Functions: 493
+  Symbols:   1354
   CStrings:  0
 
Symbols:
+ GCC_except_table115
+ GCC_except_table12
+ GCC_except_table14
+ GCC_except_table37
+ GCC_except_table42
+ GCC_except_table46
+ GCC_except_table51
+ GCC_except_table52
+ GCC_except_table56
+ GCC_except_table57
+ GCC_except_table61
+ GCC_except_table78
+ GCC_except_table93
+ GCC_except_table94
+ GCC_except_table95
+ __66-[SecureMobileAssetBundle personalize:completionQueue:completion:]_block_invoke.1182
+ __MABrainUtilityScheduleDeviceUnlockAction_block_invoke.416
+ __block_literal_global.1128
+ __block_literal_global.1134
+ __block_literal_global.1153
+ __block_literal_global.1172
+ __block_literal_global.1178
+ __block_literal_global.1183
+ __block_literal_global.1188
+ __block_literal_global.1193
+ __block_literal_global.1198
+ __block_literal_global.1217
+ __block_literal_global.1310
+ __block_literal_global.1384
+ __block_literal_global.1386
+ __block_literal_global.1435
+ __block_literal_global.1437
+ __block_literal_global.1442
+ __block_literal_global.1453
+ __block_literal_global.1458
+ __block_literal_global.1480
+ __block_literal_global.1618
+ __block_literal_global.2173
+ __block_literal_global.2821
+ __block_literal_global.2823
+ __block_literal_global.2825
+ __block_literal_global.2827
+ __block_literal_global.2829
+ __block_literal_global.2868
- +[SecureMobileAssetBundle _requiresLiveExclaveNonce]
- +[SecureMobileAssetBundle _requiresLiveExclaveNonce].cold.1
- +[SecureMobileAssetBundle _shouldUseConclave:]
- +[SecureMobileAssetBundle commitStagedManifestsToExclavesForSelectors:darwinOnly:error:]
- +[SecureMobileAssetBundle getExclaveManager:]
- -[SecureMobileAssetBundle _activateManifestInExclaves:error:]
- -[SecureMobileAssetBundle _storeManifestToExclaves:infoPlist:stage:error:]
- -[SecureMobileAssetBundle isPersonalizedForExclaves:staged:]
- GCC_except_table101
- GCC_except_table102
- GCC_except_table103
- GCC_except_table124
- GCC_except_table13
- GCC_except_table19
- GCC_except_table39
- GCC_except_table44
- GCC_except_table49
- GCC_except_table59
- GCC_except_table60
- GCC_except_table64
- GCC_except_table65
- GCC_except_table68
- GCC_except_table70
- GCC_except_table83
- GCC_except_table86
- MABrainUtilityConclaveEnabled.answer
- MABrainUtilityConclaveEnabled.cold.1
- MABrainUtilityConclaveEnabled.onceToken
- _OBJC_CLASS_$_SecureMobileAssetExclaveManager
- __66-[SecureMobileAssetBundle personalize:completionQueue:completion:]_block_invoke.1264
- __MABrainUtilityConclaveEnabled_block_invoke.cold.1
- __MABrainUtilityScheduleDeviceUnlockAction_block_invoke.407
- __OBJC_$_PROP_LIST_NSObject
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_MAExclaveManifestStorageServiceBaseProtocol
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_MAExclaveManifestStorageServiceProtocol
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_MAExclaveManifestStorageServiceProtocol2
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSObject
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_NSObject
- __OBJC_$_PROTOCOL_METHOD_TYPES_MAExclaveManifestStorageServiceBaseProtocol
- __OBJC_$_PROTOCOL_METHOD_TYPES_MAExclaveManifestStorageServiceProtocol
- __OBJC_$_PROTOCOL_METHOD_TYPES_MAExclaveManifestStorageServiceProtocol2
- __OBJC_$_PROTOCOL_METHOD_TYPES_NSObject
- __OBJC_$_PROTOCOL_REFS_MAExclaveManifestStorageServiceBaseProtocol
- __OBJC_$_PROTOCOL_REFS_MAExclaveManifestStorageServiceProtocol
- __OBJC_$_PROTOCOL_REFS_MAExclaveManifestStorageServiceProtocol2
- __OBJC_LABEL_PROTOCOL_$_MAExclaveManifestStorageServiceBaseProtocol
- __OBJC_LABEL_PROTOCOL_$_MAExclaveManifestStorageServiceProtocol
- __OBJC_LABEL_PROTOCOL_$_MAExclaveManifestStorageServiceProtocol2
- __OBJC_LABEL_PROTOCOL_$_NSObject
- __OBJC_PROTOCOL_$_MAExclaveManifestStorageServiceBaseProtocol
- __OBJC_PROTOCOL_$_MAExclaveManifestStorageServiceProtocol
- __OBJC_PROTOCOL_$_MAExclaveManifestStorageServiceProtocol2
- __OBJC_PROTOCOL_$_NSObject
- __OBJC_PROTOCOL_REFERENCE_$_MAExclaveManifestStorageServiceBaseProtocol
- __OBJC_PROTOCOL_REFERENCE_$_MAExclaveManifestStorageServiceProtocol
- __OBJC_PROTOCOL_REFERENCE_$_MAExclaveManifestStorageServiceProtocol2
- ___52+[SecureMobileAssetBundle _requiresLiveExclaveNonce]_block_invoke
- ___MABrainUtilityConclaveEnabled_block_invoke
- __block_literal_global.1119
- __block_literal_global.1125
- __block_literal_global.1144
- __block_literal_global.1163
- __block_literal_global.1169
- __block_literal_global.1179
- __block_literal_global.1184
- __block_literal_global.1189
- __block_literal_global.1208
- __block_literal_global.1249
- __block_literal_global.1259
- __block_literal_global.1301
- __block_literal_global.1375
- __block_literal_global.1377
- __block_literal_global.1426
- __block_literal_global.1428
- __block_literal_global.1433
- __block_literal_global.1444
- __block_literal_global.1449
- __block_literal_global.1471
- __block_literal_global.1727
- __block_literal_global.2304
- __block_literal_global.2812
- __block_literal_global.2814
- __block_literal_global.2816
- __block_literal_global.2818
- __block_literal_global.2820
- __block_literal_global.2859
- __block_literal_global.419
- __os_feature_enabled_impl
- _objc_msgSend$_activateManifestInExclaves:error:
- _objc_msgSend$_requiresLiveExclaveNonce
- _objc_msgSend$_shouldUseConclave:
- _objc_msgSend$_storeManifestToExclaves:infoPlist:stage:error:
- _objc_msgSend$activateCommittedManifestForFSTag:specifier:error:
- _objc_msgSend$checkManifestForFSTag:specifier:state:manifest:infoPlist:catalog:isValid:error:
- _objc_msgSend$checkManifestForFSTag:staged:manifest:infoPlist:catalog:isValid:error:
- _objc_msgSend$commitStagedManifestForFSTags:error:
- _objc_msgSend$commitStagedManifestForFSTags:specifiers:error:
- _objc_msgSend$commitStagedManifestsToExclavesForSelectors:darwinOnly:error:
- _objc_msgSend$conformsToProtocol:
- _objc_msgSend$darwinOnly
- _objc_msgSend$getExclaveManager:
- _objc_msgSend$integrityCatalogPath
- _objc_msgSend$isPersonalizedForExclaves:staged:
- _objc_msgSend$proposeNonce:
- _objc_msgSend$stageManifest:infoPlist:catalog:error:
- _objc_msgSend$stageManifestForFSTag:specifier:manifest:infoPlist:catalog:error:
- _objc_msgSend$storeManifest:infoPlist:catalog:error:
- _requiresLiveExclaveNonce.onceToken
- _requiresLiveExclaveNonce.required

```

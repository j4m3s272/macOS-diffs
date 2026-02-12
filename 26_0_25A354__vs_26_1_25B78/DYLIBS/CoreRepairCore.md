## CoreRepairCore

> `/System/Library/PrivateFrameworks/CoreRepairCore.framework/Versions/A/CoreRepairCore`

```diff

-921.1.1.0.0
-  __TEXT.__text: 0x6d648
+921.40.62.0.0
+  __TEXT.__text: 0x71320
   __TEXT.__auth_stubs: 0x1350
-  __TEXT.__objc_methlist: 0x3374
-  __TEXT.__const: 0x7fe
-  __TEXT.__gcc_except_tab: 0x1048
-  __TEXT.__cstring: 0x413f
-  __TEXT.__oslogstring: 0x7d65
-  __TEXT.__unwind_info: 0xe80
-  __TEXT.__objc_classname: 0x606
-  __TEXT.__objc_methname: 0x8199
-  __TEXT.__objc_methtype: 0x1587
-  __TEXT.__objc_stubs: 0x61e0
+  __TEXT.__objc_methlist: 0x34fc
+  __TEXT.__const: 0x826
+  __TEXT.__gcc_except_tab: 0x107c
+  __TEXT.__cstring: 0x42bc
+  __TEXT.__oslogstring: 0x80ea
+  __TEXT.__unwind_info: 0xed8
+  __TEXT.__objc_classname: 0x64b
+  __TEXT.__objc_methname: 0x83f4
+  __TEXT.__objc_methtype: 0x15ac
+  __TEXT.__objc_stubs: 0x6440
   __DATA_CONST.__got: 0x480
   __DATA_CONST.__const: 0x1e0
-  __DATA_CONST.__objc_classlist: 0x1f8
+  __DATA_CONST.__objc_classlist: 0x218
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x20d0
+  __DATA_CONST.__objc_selrefs: 0x2160
   __DATA_CONST.__objc_protorefs: 0x28
-  __DATA_CONST.__objc_superrefs: 0x148
-  __DATA_CONST.__objc_arraydata: 0x368
+  __DATA_CONST.__objc_superrefs: 0x160
+  __DATA_CONST.__objc_arraydata: 0x420
   __AUTH_CONST.__auth_got: 0x9b8
   __AUTH_CONST.__auth_ptr: 0x10
   __AUTH_CONST.__const: 0xa60
-  __AUTH_CONST.__cfstring: 0x5500
-  __AUTH_CONST.__objc_const: 0x4da8
-  __AUTH_CONST.__objc_arrayobj: 0x2b8
+  __AUTH_CONST.__cfstring: 0x56a0
+  __AUTH_CONST.__objc_const: 0x5050
+  __AUTH_CONST.__objc_arrayobj: 0x348
   __AUTH_CONST.__objc_intobj: 0x318
-  __AUTH_CONST.__objc_dictobj: 0xf0
-  __AUTH.__objc_data: 0xc80
-  __DATA.__objc_ivar: 0x31c
+  __AUTH_CONST.__objc_dictobj: 0x190
+  __AUTH.__objc_data: 0xd70
+  __DATA.__objc_ivar: 0x324
   __DATA.__data: 0x5e0
   __DATA.__common: 0x20
   __DATA.__bss: 0x58
-  __DATA_DIRTY.__objc_data: 0x730
-  __DATA_DIRTY.__bss: 0x110
+  __DATA_DIRTY.__objc_data: 0x780
+  __DATA_DIRTY.__bss: 0x128
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit

   - /usr/lib/libauthinstall.dylib
   - /usr/lib/libimage4.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: E69245F1-428B-34DF-837A-D6FD02015B09
-  Functions: 1974
-  Symbols:   4270
+  UUID: 0D5477AE-859A-3626-ADF7-C8435A317A6D
+  Functions: 2025
+  Symbols:   4373
   CStrings:  0
 
Symbols:
+ +[CRComponentBase sharedSingleton]
+ +[CRComponentLAS sharedSingleton]
+ +[CRFDRUtils _getPropertiesFromSealingMap].cold.1
+ +[CRFDRUtils _getPropertiesFromSealingMap].cold.2
+ +[CRFDRUtils getSealedInstancesWithClass:error:]
+ +[CRFDRUtils getSealedInstancesWithClass:error:].cold.1
+ +[CRLocalization localizedStringWithKey:].cold.2
+ +[CRLocalization localizedStringWithKey:].cold.3
+ +[CRRepairStateSnapshot _deserializeRepairData:]
+ +[CRRepairStateSnapshot _determineHWChangeWithOldData:newRepairData:unsealedData:]
+ +[CRRepairStateSnapshot _getChangedDataFromRCHL]
+ +[CRRepairStateSnapshot _getCurrentUnsealedData]
+ +[CRRepairStateSnapshot _getMergedRepairDataWithRCHL:unsealedData:]
+ +[CRRepairStateSnapshot _serializeRepairData:]
+ +[CRRepairStateSnapshot _serializeRepairData:].cold.1
+ +[CRRepairStateSnapshot isHardwareChangedFromOldState:newState:options:error:]
+ -[CRBatteryStatus copyComponentStatus]
+ -[CRBatteryStatus init]
+ -[CRBatteryStatus isComponentFailed]
+ -[CRCCertificate dealloc]
+ -[CRComponentBase .cxx_destruct]
+ -[CRComponentBase CRCreateECDSADerData:responseDer:]
+ -[CRComponentBase CRCreateECDSADerData:responseDer:].cold.1
+ -[CRComponentBase CRCreateECDSADerData:responseDer:].cold.10
+ -[CRComponentBase CRCreateECDSADerData:responseDer:].cold.2
+ -[CRComponentBase CRCreateECDSADerData:responseDer:].cold.3
+ -[CRComponentBase CRCreateECDSADerData:responseDer:].cold.4
+ -[CRComponentBase CRCreateECDSADerData:responseDer:].cold.5
+ -[CRComponentBase CRCreateECDSADerData:responseDer:].cold.6
+ -[CRComponentBase CRCreateECDSADerData:responseDer:].cold.7
+ -[CRComponentBase CRCreateECDSADerData:responseDer:].cold.8
+ -[CRComponentBase CRCreateECDSADerData:responseDer:].cold.9
+ -[CRComponentBase challengeComponentWith:withReply:]
+ -[CRComponentBase identifierBase64]
+ -[CRComponentBase init]
+ -[CRComponentBase setIdentifierBase64:]
+ -[CRComponentBase sha256:]
+ -[CRComponentLAS .cxx_destruct]
+ -[CRComponentLAS _init]
+ -[CRComponentLAS _init].cold.1
+ -[CRComponentLAS challengeComponentWith:withReply:]
+ -[CRComponentLAS challengeComponentWith:withReply:].cold.1
+ -[CRComponentLAS identifierBase64]
+ -[CRComponentLAS init]
+ -[CRComponentLAS setIdentifierBase64:]
+ -[CRComponentSigning wcrtSign:outSignature:outDeviceNonce:outError:]
+ -[CRFDRMac3DeviceHandler getMakeDataClassesAndInstancesWithPartSPC:fdrRemote:makeClasses:makeInstances:makePropertiesDict:fdrError:].cold.2
+ -[CRFDRMac5DeviceHandler getClaimDataClassesAndInstancesWithPartSPC:withError:].cold.1
+ -[CRFDRMac5DeviceHandler getMakeDataClassesAndInstancesWithPartSPC:fdrRemote:makeClasses:makeInstances:makePropertiesDict:fdrError:].cold.2
+ -[CRFDRMac5DeviceHandler init]
+ -[CRUtils getPathForBagdemagusFirmwareWithError:]
+ GCC_except_table7
+ OBJC_IVAR_$_CRComponentBase.identifierBase64
+ OBJC_IVAR_$_CRComponentLAS.identifierBase64
+ _AMFDRSealingMapCopyPropertyTagsAndIdentifiers
+ _CoreRepairFDRSignLAS
+ _MGIsDeviceOneOfType
+ _OBJC_CLASS_$_CRBatteryStatus
+ _OBJC_CLASS_$_CRComponentBase
+ _OBJC_CLASS_$_CRComponentLAS
+ _OBJC_CLASS_$_CRRepairStateSnapshot
+ _OBJC_METACLASS_$_CRBatteryStatus
+ _OBJC_METACLASS_$_CRComponentBase
+ _OBJC_METACLASS_$_CRComponentLAS
+ _OBJC_METACLASS_$_CRRepairStateSnapshot
+ __38-[CRPreflightController sign:keyBlob:]_block_invoke.173
+ __45-[CRPreflightController preflight:withReply:]_block_invoke.156
+ __48-[CRPreflightController queryRepairDelta:error:]_block_invoke.221
+ __50-[CRPreflightController verify:signature:keyBlob:]_block_invoke.177
+ __51-[CRPreflightController sendRequest:keyBlob:error:]_block_invoke.303
+ __55-[CRPreflight _sendBAARequest:proxySettings:withError:]_block_invoke.139
+ __55-[CRPreflightController issueRepairCert:keyBlob:error:]_block_invoke.223
+ __60-[CRFDRBaseDeviceHandler challengeComponentsWith:withReply:]_block_invoke.255
+ __67-[CRPreflightController challengeStrongComponents:responses:error:]_block_invoke.229
+ __OBJC_$_CLASS_METHODS_CRComponentBase
+ __OBJC_$_CLASS_METHODS_CRComponentLAS
+ __OBJC_$_CLASS_METHODS_CRRepairStateSnapshot
+ __OBJC_$_INSTANCE_METHODS_CRBatteryStatus
+ __OBJC_$_INSTANCE_METHODS_CRComponentBase
+ __OBJC_$_INSTANCE_METHODS_CRComponentLAS
+ __OBJC_$_INSTANCE_VARIABLES_CRComponentBase
+ __OBJC_$_INSTANCE_VARIABLES_CRComponentLAS
+ __OBJC_$_PROP_LIST_CRComponentBase
+ __OBJC_CLASS_RO_$_CRBatteryStatus
+ __OBJC_CLASS_RO_$_CRComponentBase
+ __OBJC_CLASS_RO_$_CRComponentLAS
+ __OBJC_CLASS_RO_$_CRRepairStateSnapshot
+ __OBJC_METACLASS_RO_$_CRBatteryStatus
+ __OBJC_METACLASS_RO_$_CRComponentBase
+ __OBJC_METACLASS_RO_$_CRComponentLAS
+ __OBJC_METACLASS_RO_$_CRRepairStateSnapshot
+ ___33+[CRComponentLAS sharedSingleton]_block_invoke
+ ___34+[CRComponentBase sharedSingleton]_block_invoke
+ ___generateRepairReportXPC_block_invoke.9
+ ___getComponentStateXPC_block_invoke.20
+ ___signChallenge_block_invoke_2
+ __block_literal_global.176
+ __signChallenge_block_invoke.11
+ _objc_msgSend$_addDataClassAndInstancesToMutableArray:dataClasses:dataInstances:withError:
+ _objc_msgSend$_deserializeRepairData:
+ _objc_msgSend$_determineHWChangeWithOldData:newRepairData:unsealedData:
+ _objc_msgSend$_getChangedDataFromRCHL
+ _objc_msgSend$_getCurrentUnsealedData
+ _objc_msgSend$_getMergedRepairDataWithRCHL:unsealedData:
+ _objc_msgSend$_serializeRepairData:
+ _objc_msgSend$allowSelfService
+ _objc_msgSend$allowUsedPart
+ _objc_msgSend$arrayWithCapacity:
+ _objc_msgSend$authenticateLASWithChallenge:completionHandler:updateRegistry:
+ _objc_msgSend$componentsJoinedByString:
+ _objc_msgSend$extractRepairCentersWithRCHLHistory:
+ _objc_msgSend$firstObject
+ _objc_msgSend$getSealedInstancesWithClass:error:
+ _objc_msgSend$isEqualToArray:
+ _objc_msgSend$isEqualToDictionary:
+ _objc_msgSend$isStrongComponent:
+ _objc_msgSend$nonce
+ _objc_msgSend$sortUsingSelector:
+ _objc_msgSend$sortedArrayUsingSelector:
+ _objc_msgSend$transformStrongWithError:blockComponents:resultobtained:
+ _objc_msgSend$wcrtSign:outSignature:outDeviceNonce:outError:
- +[CRFDRBaseDeviceHandler _populateSealingMapProperties]
- +[CRFDRBaseDeviceHandler getSealingMap]
- +[CRFDRUtils _getPropertyArrayFrom:]
- +[CRFDRUtils _getPropertyArrayFrom:].cold.1
- +[CRFDRUtils _getPropertyArrayFrom:].cold.2
- +[CRFDRUtils _getUnsealedLASDataWithLiveClasses:liveInstances:].cold.6
- GCC_except_table6
- _AMFDRGetSealingMap
- _AMFDRSealingMapCallMGCopyAnswer
- __38-[CRPreflightController sign:keyBlob:]_block_invoke.170
- __45-[CRPreflightController preflight:withReply:]_block_invoke.153
- __48-[CRPreflightController queryRepairDelta:error:]_block_invoke.218
- __50-[CRPreflightController verify:signature:keyBlob:]_block_invoke.174
- __51-[CRPreflightController sendRequest:keyBlob:error:]_block_invoke.300
- __55-[CRPreflight _sendBAARequest:proxySettings:withError:]_block_invoke.136
- __55-[CRPreflightController issueRepairCert:keyBlob:error:]_block_invoke.220
- __60-[CRFDRBaseDeviceHandler challengeComponentsWith:withReply:]_block_invoke.256
- __67-[CRPreflightController challengeStrongComponents:responses:error:]_block_invoke.226
- ___generateRepairReportXPC_block_invoke.7
- ___getComponentStateXPC_block_invoke.19
- __block_literal_global.173
- __signChallenge_block_invoke.10
- _gSealingMapPropertyDict
- _objc_msgSend$_getPropertyArrayFrom:
- _objc_msgSend$_populateSealingMapProperties
- _objc_msgSend$getPropertyArrayFrom:
- _objc_msgSend$getSealingMap

```

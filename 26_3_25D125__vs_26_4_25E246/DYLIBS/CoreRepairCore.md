## CoreRepairCore

> `/System/Library/PrivateFrameworks/CoreRepairCore.framework/Versions/A/CoreRepairCore`

```diff

-921.80.171.0.1
-  __TEXT.__text: 0x76ae8
-  __TEXT.__auth_stubs: 0x13e0
-  __TEXT.__objc_methlist: 0x3704
-  __TEXT.__const: 0x82e
-  __TEXT.__gcc_except_tab: 0x12f0
-  __TEXT.__cstring: 0x45e9
-  __TEXT.__oslogstring: 0x86fb
-  __TEXT.__unwind_info: 0x1008
-  __TEXT.__objc_classname: 0x690
-  __TEXT.__objc_methname: 0x85e4
-  __TEXT.__objc_methtype: 0x15c5
-  __TEXT.__objc_stubs: 0x6700
-  __DATA_CONST.__got: 0x490
+921.101.1.0.0
+  __TEXT.__text: 0x783b4
+  __TEXT.__auth_stubs: 0x13d0
+  __TEXT.__objc_methlist: 0x3804
+  __TEXT.__const: 0x856
+  __TEXT.__gcc_except_tab: 0x1354
+  __TEXT.__cstring: 0x48fe
+  __TEXT.__oslogstring: 0x89a6
+  __TEXT.__unwind_info: 0x1378
+  __TEXT.__objc_classname: 0x6dc
+  __TEXT.__objc_methname: 0x8824
+  __TEXT.__objc_methtype: 0x1640
+  __TEXT.__objc_stubs: 0x6920
+  __DATA_CONST.__got: 0x4c0
   __DATA_CONST.__const: 0x1e0
-  __DATA_CONST.__objc_classlist: 0x230
+  __DATA_CONST.__objc_classlist: 0x250
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x21f8
+  __DATA_CONST.__objc_selrefs: 0x2278
   __DATA_CONST.__objc_protorefs: 0x28
-  __DATA_CONST.__objc_superrefs: 0x178
-  __DATA_CONST.__objc_arraydata: 0x4e0
-  __AUTH_CONST.__auth_got: 0xa00
-  __AUTH_CONST.__auth_ptr: 0x30
-  __AUTH_CONST.__const: 0xba0
-  __AUTH_CONST.__cfstring: 0x5a00
-  __AUTH_CONST.__objc_const: 0x5258
-  __AUTH_CONST.__objc_arrayobj: 0x378
-  __AUTH_CONST.__objc_intobj: 0x318
+  __DATA_CONST.__objc_superrefs: 0x188
+  __DATA_CONST.__objc_arraydata: 0x500
+  __AUTH_CONST.__auth_got: 0x9f8
+  __AUTH_CONST.__auth_ptr: 0x38
+  __AUTH_CONST.__const: 0xb80
+  __AUTH_CONST.__cfstring: 0x5d80
+  __AUTH_CONST.__objc_const: 0x54d8
+  __AUTH_CONST.__objc_arrayobj: 0x390
+  __AUTH_CONST.__objc_intobj: 0x378
   __AUTH_CONST.__objc_dictobj: 0x190
-  __AUTH.__objc_data: 0xe60
-  __DATA.__objc_ivar: 0x32c
+  __AUTH.__objc_data: 0xfa0
+  __DATA.__objc_ivar: 0x330
   __DATA.__data: 0x5f0
   __DATA.__common: 0x20
   __DATA.__bss: 0x78

   - /System/Library/PrivateFrameworks/DeviceIdentity.framework/Versions/A/DeviceIdentity
   - /System/Library/PrivateFrameworks/HID.framework/Versions/A/HID
   - /System/Library/PrivateFrameworks/MSUDataAccessor.framework/Versions/A/MSUDataAccessor
+  - /System/Library/PrivateFrameworks/MobileActivationMacOS.framework/Versions/A/MobileActivationMacOS
   - /usr/lib/libFDR.dylib
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib

   - /usr/lib/libimage4.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/updaters/libT200Updater.dylib
-  UUID: 1D29E4F8-E0A6-3D33-9900-72C63A4F92D9
-  Functions: 2121
-  Symbols:   4575
+  UUID: D66D7544-0AE8-3160-B2D7-2A901D7203BF
+  Functions: 2166
+  Symbols:   4776
   CStrings:  0
 
Symbols:
+ +[CRCCertificateCrypto copyCertificateValidityDate:queryNotValidAfter:error:]
+ +[CRCCertificateCrypto queryCertificateProperties:oid:error:]
+ +[CRCCertificateUtils createPEMFromCertificates:]
+ +[CRCCertificateUtils decodePEM:]
+ +[CRCCertificateUtils pemFormattedStringFromData:]
+ +[CRLASController isLAS2:]
+ +[CRLASController isLAS2]
+ +[CRSalvageStatus isDateAfterEffectiveDate:]
+ +[CRSalvageStatus isSalvagedKBBFromBAA:]
+ +[CRSalvageStatus isSalvagedKBBFromBAA:].cold.1
+ +[CRSalvageStatus isSalvagedKBBFromBAA:].cold.2
+ +[CRSalvageStatus isSalvagedKBBFromBAA:].cold.3
+ +[CRSalvageStatus isSalvagedKBBFromUCRT]
+ +[CRSalvageStatus isSalvagedKBBFromUCRT].cold.1
+ -[CRAttestationHelper .cxx_destruct]
+ -[CRAttestationHelper handler]
+ -[CRAttestationHelper init]
+ -[CRAttestationHelper setHandler:]
+ -[CRCAttestationManager sendCertIssueRequestWith:requestID:serverCertResponse:error:]
+ -[CRCAttestationManager sendChallengeRequestWith:requestID:serverResponse:error:]
+ -[CRCCertificate extractSalvageState:error:]
+ -[CRFDRBaseDeviceHandler initComponentsMapping]
+ -[CRFDRBaseDeviceHandler performPostSealingStage:patchClasses:patchInstances:patchValues:mergedDataClasses:mergedDataInstances:error:]
+ -[CRFDRMac5DeviceHandler initComponentsMapping]
+ -[CRFDRMac5DeviceHandler performPostSealingStage:patchClasses:patchInstances:patchValues:mergedDataClasses:mergedDataInstances:error:]
+ -[CRFDRMac5DeviceHandler performPostSealingStage:patchClasses:patchInstances:patchValues:mergedDataClasses:mergedDataInstances:error:].cold.1
+ -[CRFDRMac6DeviceHandler getClaimDataClassesAndInstancesWithPartSPC:withError:].cold.1
+ -[CRFDRMac6DeviceHandler getClaimDataClassesAndInstancesWithPartSPC:withError:].cold.2
+ -[CRFDRMac6DeviceHandler initComponentsMapping]
+ -[CRFDRSeal sealWithDataClass:fdrError:registerOnly:].cold.17
+ -[CRLogicBoardStatus copyComponentStatus]
+ -[CRLogicBoardStatus init]
+ OBJC_IVAR_$_CRAttestationHelper._handler
+ _DERDecodeSeqInit
+ _MAEGetUCRTSalvageStateMacOSWithError
+ _OBJC_CLASS_$_CRCCertificateCrypto
+ _OBJC_CLASS_$_CRCCertificateUtils
+ _OBJC_CLASS_$_CRLogicBoardStatus
+ _OBJC_CLASS_$_CRSalvageStatus
+ _OBJC_CLASS_$_NSScanner
+ _OBJC_METACLASS_$_CRCCertificateCrypto
+ _OBJC_METACLASS_$_CRCCertificateUtils
+ _OBJC_METACLASS_$_CRLogicBoardStatus
+ _OBJC_METACLASS_$_CRSalvageStatus
+ _OUTLINED_FUNCTION_20
+ _OUTLINED_FUNCTION_36
+ _OUTLINED_FUNCTION_37
+ _OUTLINED_FUNCTION_38
+ _OUTLINED_FUNCTION_39
+ _OUTLINED_FUNCTION_41
+ _OUTLINED_FUNCTION_48
+ _OUTLINED_FUNCTION_62
+ _OUTLINED_FUNCTION_68
+ __38-[CRPreflightController sign:keyBlob:]_block_invoke.178
+ __45-[CRPreflightController preflight:withReply:]_block_invoke.161
+ __48-[CRPreflightController queryRepairDelta:error:]_block_invoke.225
+ __50-[CRPreflightController verify:signature:keyBlob:]_block_invoke.182
+ __51-[CRPreflightController sendRequest:keyBlob:error:]_block_invoke.307
+ __55-[CRPreflight _sendBAARequest:proxySettings:withError:]_block_invoke.140
+ __55-[CRPreflightController issueRepairCert:keyBlob:error:]_block_invoke.227
+ __60-[CRFDRBaseDeviceHandler challengeComponentsWith:withReply:]_block_invoke.261
+ __67-[CRPreflightController challengeStrongComponents:responses:error:]_block_invoke.233
+ __81-[CRCAttestationManager sendChallengeRequestWith:requestID:serverResponse:error:]_block_invoke.227
+ __81-[CRCAttestationManager sendChallengeRequestWith:requestID:serverResponse:error:]_block_invoke.cold.1
+ __81-[CRCAttestationManager sendChallengeRequestWith:requestID:serverResponse:error:]_block_invoke.cold.2
+ __81-[CRCAttestationManager sendChallengeRequestWith:requestID:serverResponse:error:]_block_invoke.cold.3
+ __85-[CRCAttestationManager sendCertIssueRequestWith:requestID:serverCertResponse:error:]_block_invoke.246
+ __85-[CRCAttestationManager sendCertIssueRequestWith:requestID:serverCertResponse:error:]_block_invoke.cold.1
+ __85-[CRCAttestationManager sendCertIssueRequestWith:requestID:serverCertResponse:error:]_block_invoke.cold.2
+ __85-[CRCAttestationManager sendCertIssueRequestWith:requestID:serverCertResponse:error:]_block_invoke.cold.3
+ __OBJC_$_CLASS_METHODS_CRCCertificateCrypto
+ __OBJC_$_CLASS_METHODS_CRCCertificateUtils
+ __OBJC_$_CLASS_METHODS_CRLASController
+ __OBJC_$_CLASS_METHODS_CRSalvageStatus
+ __OBJC_$_INSTANCE_METHODS_CRLogicBoardStatus
+ __OBJC_$_INSTANCE_VARIABLES_CRAttestationHelper
+ __OBJC_$_PROP_LIST_CRAttestationHelper
+ __OBJC_CLASS_RO_$_CRCCertificateCrypto
+ __OBJC_CLASS_RO_$_CRCCertificateUtils
+ __OBJC_CLASS_RO_$_CRLogicBoardStatus
+ __OBJC_CLASS_RO_$_CRSalvageStatus
+ __OBJC_METACLASS_RO_$_CRCCertificateCrypto
+ __OBJC_METACLASS_RO_$_CRCCertificateUtils
+ __OBJC_METACLASS_RO_$_CRLogicBoardStatus
+ __OBJC_METACLASS_RO_$_CRSalvageStatus
+ ___81-[CRCAttestationManager sendChallengeRequestWith:requestID:serverResponse:error:]_block_invoke
+ ___85-[CRCAttestationManager sendCertIssueRequestWith:requestID:serverCertResponse:error:]_block_invoke
+ __block_descriptor_tmp.170
+ __block_literal_global.172
+ __block_literal_global.181
+ __verboseLogHandler
+ _kMAUCRTSLVGStateKBBSharedSerial
+ _kMAUCRTSLVGStateKBBUniqueSerial
+ _objc_msgSend$clearForceEnableInputDevice
+ _objc_msgSend$copyCertificateValidityDate:queryNotValidAfter:error:
+ _objc_msgSend$decodePEM:
+ _objc_msgSend$extractSalvageState:error:
+ _objc_msgSend$hasMesa
+ _objc_msgSend$initComponentsMapping
+ _objc_msgSend$initWithBytes:length:encoding:
+ _objc_msgSend$isAtEnd
+ _objc_msgSend$isDateAfterEffectiveDate:
+ _objc_msgSend$isSalvagedKBBFromBAA:
+ _objc_msgSend$isSalvagedKBBFromUCRT
+ _objc_msgSend$localeWithLocaleIdentifier:
+ _objc_msgSend$pemFormattedStringFromData:
+ _objc_msgSend$performPostSealingStage:patchClasses:patchInstances:patchValues:mergedDataClasses:mergedDataInstances:error:
+ _objc_msgSend$queryCertificateProperties:oid:error:
+ _objc_msgSend$replaceObjectsAtIndexes:withObjects:
+ _objc_msgSend$scanString:intoString:
+ _objc_msgSend$scanUpToString:intoString:
+ _objc_msgSend$scannerWithString:
+ _objc_msgSend$sendCertIssueRequestWith:requestID:serverCertResponse:error:
+ _objc_msgSend$sendChallengeRequestWith:requestID:serverResponse:error:
+ _objc_msgSend$setHasStrongIdentity:
+ _verboseLogHandler.cold.1
- +[CRDeviceMap currentDevice].cold.1
- -[CRCAttestationManager sendCertIssueRequestWith:serverCertResponse:error:]
- -[CRCAttestationManager sendChallengeRequestWith:serverResponse:error:]
- -[CRFDRBaseDeviceHandler performPostSealingStage:]
- -[CRFDRMac5DeviceHandler init]
- -[CRFDRMac6DeviceHandler init]
- -[CRFDRSeal(RealSealing) performRealToRealRepair:fdrLocal:fdrRemote:].cold.9
- -[CRFDRSeal(RealSealing) performStagedToRealRepair:fdrLocal:fdrRemote:].cold.12
- -[CRFDRSeal(StagedSealing) performRealToStagedRepair:fdrLocal:fdrRemote:].cold.10
- -[CRFDRSeal(StagedSealing) performStagedToStagedRepair:fdrLocal:fdrRemote:].cold.6
- -[CRLASController getLiveIdentifier].cold.2
- -[CRLASController hardLockLAS].cold.5
- -[CRLASController isLAS2:]
- -[CRLASController isLAS2]
- _CFDictionaryCreateMutableCopy
- _OUTLINED_FUNCTION_45
- _OUTLINED_FUNCTION_49
- __38-[CRPreflightController sign:keyBlob:]_block_invoke.173
- __45-[CRPreflightController preflight:withReply:]_block_invoke.156
- __48-[CRPreflightController queryRepairDelta:error:]_block_invoke.221
- __50-[CRPreflightController verify:signature:keyBlob:]_block_invoke.177
- __51-[CRPreflightController sendRequest:keyBlob:error:]_block_invoke.303
- __55-[CRPreflight _sendBAARequest:proxySettings:withError:]_block_invoke.139
- __55-[CRPreflightController issueRepairCert:keyBlob:error:]_block_invoke.223
- __60-[CRFDRBaseDeviceHandler challengeComponentsWith:withReply:]_block_invoke.258
- __67-[CRPreflightController challengeStrongComponents:responses:error:]_block_invoke.229
- __71-[CRCAttestationManager sendChallengeRequestWith:serverResponse:error:]_block_invoke.227
- __71-[CRCAttestationManager sendChallengeRequestWith:serverResponse:error:]_block_invoke.cold.1
- __71-[CRCAttestationManager sendChallengeRequestWith:serverResponse:error:]_block_invoke.cold.2
- __71-[CRCAttestationManager sendChallengeRequestWith:serverResponse:error:]_block_invoke.cold.3
- __75-[CRCAttestationManager sendCertIssueRequestWith:serverCertResponse:error:]_block_invoke.246
- __75-[CRCAttestationManager sendCertIssueRequestWith:serverCertResponse:error:]_block_invoke.cold.1
- __75-[CRCAttestationManager sendCertIssueRequestWith:serverCertResponse:error:]_block_invoke.cold.2
- __75-[CRCAttestationManager sendCertIssueRequestWith:serverCertResponse:error:]_block_invoke.cold.3
- ___71-[CRCAttestationManager sendChallengeRequestWith:serverResponse:error:]_block_invoke
- ___75-[CRCAttestationManager sendCertIssueRequestWith:serverCertResponse:error:]_block_invoke
- __block_descriptor_tmp.159
- __block_literal_global.161
- __block_literal_global.176
- _copyCertificateValidityDate
- _createError
- _objc_msgSend$componentsWithRepairable:
- _objc_msgSend$initWithFormat:arguments:
- _objc_msgSend$performPostSealingStage:
- _objc_msgSend$sendCertIssueRequestWith:serverCertResponse:error:
- _objc_msgSend$sendChallengeRequestWith:serverResponse:error:
- _objc_retainAutoreleaseReturnValue

```

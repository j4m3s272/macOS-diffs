## CoreRepairCore

> `/System/Library/PrivateFrameworks/CoreRepairCore.framework/Versions/A/CoreRepairCore`

```diff

-921.40.62.0.0
-  __TEXT.__text: 0x71320
-  __TEXT.__auth_stubs: 0x1350
-  __TEXT.__objc_methlist: 0x34fc
-  __TEXT.__const: 0x826
-  __TEXT.__gcc_except_tab: 0x107c
-  __TEXT.__cstring: 0x42bc
-  __TEXT.__oslogstring: 0x80ea
-  __TEXT.__unwind_info: 0xed8
-  __TEXT.__objc_classname: 0x64b
-  __TEXT.__objc_methname: 0x83f4
-  __TEXT.__objc_methtype: 0x15ac
-  __TEXT.__objc_stubs: 0x6440
-  __DATA_CONST.__got: 0x480
+921.60.26.0.0
+  __TEXT.__text: 0x75408
+  __TEXT.__auth_stubs: 0x13e0
+  __TEXT.__objc_methlist: 0x368c
+  __TEXT.__const: 0x82e
+  __TEXT.__gcc_except_tab: 0x10d4
+  __TEXT.__cstring: 0x4576
+  __TEXT.__oslogstring: 0x8667
+  __TEXT.__unwind_info: 0xf98
+  __TEXT.__objc_classname: 0x690
+  __TEXT.__objc_methname: 0x8594
+  __TEXT.__objc_methtype: 0x15c5
+  __TEXT.__objc_stubs: 0x6660
+  __DATA_CONST.__got: 0x490
   __DATA_CONST.__const: 0x1e0
-  __DATA_CONST.__objc_classlist: 0x218
+  __DATA_CONST.__objc_classlist: 0x230
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2160
+  __DATA_CONST.__objc_selrefs: 0x21e0
   __DATA_CONST.__objc_protorefs: 0x28
-  __DATA_CONST.__objc_superrefs: 0x160
-  __DATA_CONST.__objc_arraydata: 0x420
-  __AUTH_CONST.__auth_got: 0x9b8
-  __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0xa60
-  __AUTH_CONST.__cfstring: 0x56a0
-  __AUTH_CONST.__objc_const: 0x5050
+  __DATA_CONST.__objc_superrefs: 0x178
+  __DATA_CONST.__objc_arraydata: 0x430
+  __AUTH_CONST.__auth_got: 0xa00
+  __AUTH_CONST.__auth_ptr: 0x30
+  __AUTH_CONST.__const: 0xb40
+  __AUTH_CONST.__cfstring: 0x59a0
+  __AUTH_CONST.__objc_const: 0x5258
   __AUTH_CONST.__objc_arrayobj: 0x348
   __AUTH_CONST.__objc_intobj: 0x318
   __AUTH_CONST.__objc_dictobj: 0x190
-  __AUTH.__objc_data: 0xd70
-  __DATA.__objc_ivar: 0x324
-  __DATA.__data: 0x5e0
+  __AUTH.__objc_data: 0xe60
+  __DATA.__objc_ivar: 0x32c
+  __DATA.__data: 0x5f0
   __DATA.__common: 0x20
-  __DATA.__bss: 0x58
+  __DATA.__bss: 0x78
   __DATA_DIRTY.__objc_data: 0x780
-  __DATA_DIRTY.__bss: 0x128
+  __DATA_DIRTY.__bss: 0x148
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit

   - /usr/lib/libauthinstall.dylib
   - /usr/lib/libimage4.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 0D5477AE-859A-3626-ADF7-C8435A317A6D
-  Functions: 2025
-  Symbols:   4373
+  - /usr/lib/updaters/libT200Updater.dylib
+  UUID: 5F5489B7-28E2-3780-8AE6-FD9AC5A553E2
+  Functions: 2099
+  Symbols:   4534
   CStrings:  0
 
Symbols:
+ +[CRBatteryController getBMUType]
+ +[CRBatteryController psimPresent]
+ +[CRBatteryController psimPresent].cold.1
+ +[CRBatteryController setBatteryDateOfFirstUse:error:]
+ +[CRBatteryController supportMultiBatteryTypes]
+ +[CRBatteryController supportMultiBatteryTypes].cold.1
+ +[CRComponentDisplayRoswell sharedSingleton]
+ +[CRComponentVeridian sharedSingleton]
+ +[CRFDRMac6DeviceHandler getDeviceHandlerForProductType:]
+ +[CRRepairStatusLite isVeridianFWUpdateRequiredLite].cold.1
+ +[CRRepairStatusLite isVeridianFWUpdateRequired].cold.1
+ -[CRBatteryController _psimPresent]
+ -[CRBatteryController _psimPresent].cold.1
+ -[CRBatteryController _supportMultiBatteryTypes]
+ -[CRBatteryController _supportMultiBatteryTypes].cold.1
+ -[CRComponentDisplayRoswell .cxx_destruct]
+ -[CRComponentDisplayRoswell _init]
+ -[CRComponentDisplayRoswell _init].cold.1
+ -[CRComponentDisplayRoswell identifierBase64]
+ -[CRComponentDisplayRoswell init]
+ -[CRComponentDisplayRoswell setIdentifierBase64:]
+ -[CRComponentSigning vcrtSign:outSignature:outDeviceNonce:outError:].cold.1
+ -[CRComponentSigning vcrtSign:outSignature:outDeviceNonce:outError:].cold.2
+ -[CRComponentSigning vcrtSign:outSignature:outDeviceNonce:outError:].cold.3
+ -[CRComponentSigning vcrtSign:outSignature:outDeviceNonce:outError:].cold.4
+ -[CRComponentSigning vcrtSign:outSignature:outDeviceNonce:outError:].cold.5
+ -[CRComponentSigning vcrtSign:outSignature:outDeviceNonce:outError:].cold.6
+ -[CRComponentSigning vcrtSign:outSignature:outDeviceNonce:outError:].cold.7
+ -[CRComponentSigning vcrtSign:outSignature:outDeviceNonce:outError:].cold.8
+ -[CRComponentSigning vcrtSign:outSignature:outDeviceNonce:outError:].cold.9
+ -[CRComponentVeridian .cxx_destruct]
+ -[CRComponentVeridian _init]
+ -[CRComponentVeridian _init].cold.1
+ -[CRComponentVeridian identifierBase64]
+ -[CRComponentVeridian init]
+ -[CRComponentVeridian setIdentifierBase64:]
+ -[CRFDRMac6DeviceHandler copyWithZone:]
+ -[CRFDRMac6DeviceHandler getClaimDataClassesAndInstancesWithPartSPC:withError:]
+ -[CRFDRMac6DeviceHandler init]
+ -[CRFDRMac6DeviceHandler spcWithComponent:withIdentifier:]
+ -[CRFDRSeal _writeBatteryDateOfFirstUse:error:]
+ -[CRFDRSeal _writeBatteryDateOfFirstUse:error:].cold.1
+ -[CRFDRSeal _writeBatteryDateOfFirstUse:error:].cold.2
+ -[CRPersonalizationManager _init:].cold.3
+ -[CRPreflight componentsWithPrimary:]
+ -[CRPreflight componentsWithRepairable:]
+ -[CoreRepairHelper ensurePrebootPathIsWritable:]
+ -[CoreRepairHelper ensurePrebootPathIsWritable:].cold.1
+ -[CoreRepairHelper ensurePrebootPathIsWritable:].cold.2
+ -[CoreRepairHelper ensurePrebootPathIsWritable:].cold.3
+ -[CoreRepairHelper ensurePrebootPathIsWritable:].cold.4
+ -[CoreRepairHelper ensurePrebootPathIsWritable:].cold.5
+ -[CoreRepairHelper ensurePrebootPathIsWritable:].cold.6
+ GCC_except_table25
+ GCC_except_table9
+ OBJC_IVAR_$_CRComponentDisplayRoswell.identifierBase64
+ OBJC_IVAR_$_CRComponentVeridian.identifierBase64
+ _AMFDRGetCert
+ _IOPSSetBatteryDateOfFirstUse
+ _NSPOSIXErrorDomain
+ _OBJC_CLASS_$_CRComponentDisplayRoswell
+ _OBJC_CLASS_$_CRComponentVeridian
+ _OBJC_CLASS_$_CRFDRMac6DeviceHandler
+ _OBJC_METACLASS_$_CRComponentDisplayRoswell
+ _OBJC_METACLASS_$_CRComponentVeridian
+ _OBJC_METACLASS_$_CRFDRMac6DeviceHandler
+ _OUTLINED_FUNCTION_54
+ _OUTLINED_FUNCTION_60
+ _SecCertificateNotValidAfter
+ _SecCertificateNotValidBefore
+ _T200UpdaterCopyFirmwareWithLogging
+ _T200UpdaterCreateRequestWithLogging
+ __OBJC_$_CLASS_METHODS_CRComponentDisplayRoswell
+ __OBJC_$_CLASS_METHODS_CRComponentVeridian
+ __OBJC_$_CLASS_METHODS_CRFDRMac6DeviceHandler
+ __OBJC_$_INSTANCE_METHODS_CRBatteryController
+ __OBJC_$_INSTANCE_METHODS_CRComponentDisplayRoswell
+ __OBJC_$_INSTANCE_METHODS_CRComponentVeridian
+ __OBJC_$_INSTANCE_METHODS_CRFDRMac6DeviceHandler
+ __OBJC_$_INSTANCE_VARIABLES_CRComponentDisplayRoswell
+ __OBJC_$_INSTANCE_VARIABLES_CRComponentVeridian
+ __OBJC_CLASS_RO_$_CRComponentDisplayRoswell
+ __OBJC_CLASS_RO_$_CRComponentVeridian
+ __OBJC_CLASS_RO_$_CRFDRMac6DeviceHandler
+ __OBJC_METACLASS_RO_$_CRComponentDisplayRoswell
+ __OBJC_METACLASS_RO_$_CRComponentVeridian
+ __OBJC_METACLASS_RO_$_CRFDRMac6DeviceHandler
+ ___34+[CRBatteryController psimPresent]_block_invoke
+ ___38+[CRComponentVeridian sharedSingleton]_block_invoke
+ ___44+[CRComponentDisplayRoswell sharedSingleton]_block_invoke
+ ___47+[CRBatteryController supportMultiBatteryTypes]_block_invoke
+ ___54+[CRBatteryController setBatteryDateOfFirstUse:error:]_block_invoke
+ ___block_descriptor_56_e8_32r40r48r_e22_v20?0i8^{__CFDate=}12l
+ ___block_descriptor_64_e8_32r40r48r56r_e30_v28?0"NSData"8"NSData"16i24l
+ ___signVeridian_block_invoke
+ __block_literal_global.13
+ __block_literal_global.17
+ __block_literal_global.23
+ __block_literal_global.26
+ __block_literal_global.32
+ __block_literal_global.48
+ __block_literal_global.65
+ __block_literal_global.68
+ __block_literal_global.82
+ __block_literal_global.84
+ __block_literal_global.95
+ __signVeridian_block_invoke.cold.1
+ __signVeridian_block_invoke.cold.2
+ _access
+ _copyCertificateValidityDate
+ _createECDSADerData
+ _createError
+ _generateSeaCookiePairingRequestWithOptions_block_invoke_9
+ _generateVeridianFWRequestWithOptions
+ _generateVeridianFWRequestWithOptions_block_invoke_7
+ _isVeridianUpdateRequired
+ _logMsg
+ _objc_msgSend$_mount:withFlag:
+ _objc_msgSend$_psimPresent
+ _objc_msgSend$_supportMultiBatteryTypes
+ _objc_msgSend$_writeBatteryDateOfFirstUse:error:
+ _objc_msgSend$componentsWithPrimary:
+ _objc_msgSend$componentsWithRepairable:
+ _objc_msgSend$dateByAddingTimeInterval:
+ _objc_msgSend$dateWithTimeIntervalSinceReferenceDate:
+ _objc_msgSend$fileSystemRepresentation
+ _objc_msgSend$getBMUType
+ _objc_msgSend$initWithFormat:arguments:
+ _objc_msgSend$isFirstAuthComplete
+ _objc_msgSend$psimPresent
+ _objc_msgSend$removeObjectsInArray:
+ _objc_msgSend$setBatteryDateOfFirstUse:error:
+ _objc_msgSend$signVeridianChallenge:completionHandler:
+ _objc_msgSend$supportMultiBatteryTypes
+ _objc_msgSend$timeIntervalSinceReferenceDate
+ _parsePersonalizationResponseForSeaCookiePairing_block_invoke_10
+ _parsePersonalizationResponseForVeridianFW
+ _parsePersonalizationResponseForVeridianFW_block_invoke_8
+ _statfs
+ createECDSADerData.cold.1
+ createECDSADerData.cold.2
+ createECDSADerData.cold.3
+ createECDSADerData.cold.4
+ createECDSADerData.cold.5
+ createECDSADerData.cold.6
+ createECDSADerData.cold.7
+ createECDSADerData.cold.8
+ createECDSADerData.cold.9
+ generateSeaCookiePairingRequestWithOptions_block_invoke_9.cold.1
+ generateSeaCookiePairingRequestWithOptions_block_invoke_9.cold.2
+ generateSeaCookiePairingRequestWithOptions_block_invoke_9.cold.3
+ generateVeridianFWRequestWithOptions_block_invoke_7.cold.1
+ generateVeridianFWRequestWithOptions_block_invoke_7.cold.2
+ generateVeridianFWRequestWithOptions_block_invoke_7.cold.3
+ generateVeridianFWRequestWithOptions_block_invoke_7.cold.4
+ parsePersonalizationResponseForSeaCookiePairing_block_invoke_10.cold.1
+ parsePersonalizationResponseForSeaCookiePairing_block_invoke_10.cold.2
+ parsePersonalizationResponseForVeridianFW_block_invoke_8.cold.1
+ parsePersonalizationResponseForVeridianFW_block_invoke_8.cold.2
+ psimPresent.onceToken
+ psimPresent.psimPresent
+ supportMultiBatteryTypes.hasMultiBatteryTypes
+ supportMultiBatteryTypes.onceToken
- -[CRPreflight componentsWithPrimaryKeys:]
- GCC_except_table8
- _OUTLINED_FUNCTION_59
- __block_literal_global.11
- __block_literal_global.14
- __block_literal_global.3
- __block_literal_global.36
- __block_literal_global.53
- __block_literal_global.56
- __block_literal_global.67
- _generateSeaCookiePairingRequestWithOptions_block_invoke_7
- _objc_msgSend$componentsWithPrimaryKeys:
- _parsePersonalizationResponseForSeaCookiePairing_block_invoke_8
- generateSeaCookiePairingRequestWithOptions_block_invoke_7.cold.1
- generateSeaCookiePairingRequestWithOptions_block_invoke_7.cold.2
- generateSeaCookiePairingRequestWithOptions_block_invoke_7.cold.3
- parsePersonalizationResponseForSeaCookiePairing_block_invoke_8.cold.1
- parsePersonalizationResponseForSeaCookiePairing_block_invoke_8.cold.2
- signChallenge.cold.11
- signChallenge.cold.12
- signChallenge.cold.13
- signChallenge.cold.14
- signChallenge.cold.15
- signChallenge.cold.16
- signChallenge.cold.17
- signChallenge.cold.18
- signChallenge.cold.19

```

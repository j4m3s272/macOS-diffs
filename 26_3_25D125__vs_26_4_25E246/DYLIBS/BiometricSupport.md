## BiometricSupport

> `/System/Library/PrivateFrameworks/BiometricSupport.framework/Versions/A/BiometricSupport`

```diff

-545.40.2.0.0
-  __TEXT.__text: 0x40198
-  __TEXT.__auth_stubs: 0xe40
-  __TEXT.__objc_methlist: 0x27bc
-  __TEXT.__const: 0x1294
-  __TEXT.__gcc_except_tab: 0x1370
-  __TEXT.__cstring: 0x4f87
-  __TEXT.__oslogstring: 0x347e
-  __TEXT.__unwind_info: 0xdb0
-  __TEXT.__objc_classname: 0x310
-  __TEXT.__objc_methname: 0x68b3
+545.100.10.0.0
+  __TEXT.__text: 0x3f488
+  __TEXT.__auth_stubs: 0xe30
+  __TEXT.__objc_methlist: 0x283c
+  __TEXT.__const: 0x130c
+  __TEXT.__gcc_except_tab: 0x1324
+  __TEXT.__cstring: 0x541e
+  __TEXT.__oslogstring: 0x34fe
+  __TEXT.__unwind_info: 0xef8
+  __TEXT.__objc_classname: 0x330
+  __TEXT.__objc_methname: 0x69c5
   __TEXT.__objc_methtype: 0x140e
-  __TEXT.__objc_stubs: 0x4ac0
-  __DATA_CONST.__got: 0x2d0
-  __DATA_CONST.__const: 0x16c0
-  __DATA_CONST.__objc_classlist: 0xe0
+  __TEXT.__objc_stubs: 0x4ba0
+  __DATA_CONST.__got: 0x2e8
+  __DATA_CONST.__const: 0x16c8
+  __DATA_CONST.__objc_classlist: 0xe8
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1a78
+  __DATA_CONST.__objc_selrefs: 0x1ac0
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0xb0
+  __DATA_CONST.__objc_superrefs: 0xb8
   __DATA_CONST.__objc_arraydata: 0x8
-  __AUTH_CONST.__auth_got: 0x730
+  __AUTH_CONST.__auth_got: 0x728
   __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x530
-  __AUTH_CONST.__cfstring: 0x1da0
-  __AUTH_CONST.__objc_const: 0x3cf8
+  __AUTH_CONST.__const: 0x560
+  __AUTH_CONST.__cfstring: 0x1e00
+  __AUTH_CONST.__objc_const: 0x3df0
   __AUTH_CONST.__objc_intobj: 0xcd8
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH.__objc_data: 0x190
-  __DATA.__objc_ivar: 0x268
-  __DATA.__data: 0xb08
+  __DATA.__objc_ivar: 0x26c
+  __DATA.__data: 0xb10
   __DATA.__common: 0x28
   __DATA.__bss: 0x61
-  __DATA_DIRTY.__objc_data: 0x730
+  __DATA_DIRTY.__objc_data: 0x780
   __DATA_DIRTY.__common: 0x30
-  __DATA_DIRTY.__bss: 0x68
+  __DATA_DIRTY.__bss: 0x78
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: A34858C2-9EDF-3301-80D6-59311972BE52
-  Functions: 1495
-  Symbols:   3456
+  UUID: C9F79082-E374-3488-8B44-5B76CE62B95E
+  Functions: 1545
+  Symbols:   3539
   CStrings:  0
 
Symbols:
+ +[BiometricKitCoreAnalyticsLogger sharedInstance]
+ -[BiometricAutoBugCapture initWithDomain:process:dispatchQueue:].cold.1
+ -[BiometricKitCoreAnalyticsLogger analyticsOSLogNSDictionary:forEvent:toLogPath:withPrefix:]
+ -[BiometricKitCoreAnalyticsLogger analyticsSaveToFile]
+ -[BiometricKitCoreAnalyticsLogger init]
+ -[BiometricKitCoreAnalyticsLogger setAnalyticsSaveToFile:]
+ -[BiometricKitCoreAnalyticsLogger updateDefaults]
+ -[BiometricKitXPCExportedObject removeAllPreferencesWithClient:replyBlock:]
+ -[BiometricKitXPCServer removeAllPreferencesWithClient:]
+ GCC_except_table241
+ GCC_except_table248
+ GCC_except_table379
+ GCC_except_table382
+ OBJC_IVAR_$_BiometricKitCoreAnalyticsLogger._analyticsSaveToFile
+ _NSFileOwnerAccountName
+ _NSFileProtectionKey
+ _NSFileProtectionNone
+ _OBJC_CLASS_$_BiometricKitCoreAnalyticsLogger
+ _OBJC_METACLASS_$_BiometricKitCoreAnalyticsLogger
+ _OUTLINED_FUNCTION_76
+ _OUTLINED_FUNCTION_77
+ _OUTLINED_FUNCTION_78
+ _OUTLINED_FUNCTION_79
+ _OUTLINED_FUNCTION_80
+ _OUTLINED_FUNCTION_81
+ _OUTLINED_FUNCTION_82
+ _OUTLINED_FUNCTION_83
+ _OUTLINED_FUNCTION_84
+ _OUTLINED_FUNCTION_85
+ _OUTLINED_FUNCTION_86
+ _OUTLINED_FUNCTION_87
+ _OUTLINED_FUNCTION_88
+ _OUTLINED_FUNCTION_89
+ __OBJC_$_CLASS_METHODS_BiometricKitCoreAnalyticsLogger
+ __OBJC_$_INSTANCE_METHODS_BiometricKitCoreAnalyticsLogger
+ __OBJC_$_INSTANCE_VARIABLES_BiometricKitCoreAnalyticsLogger
+ __OBJC_$_PROP_LIST_BiometricKitCoreAnalyticsLogger
+ __OBJC_CLASS_RO_$_BiometricKitCoreAnalyticsLogger
+ __OBJC_METACLASS_RO_$_BiometricKitCoreAnalyticsLogger
+ ___39-[BiometricKitCoreAnalyticsLogger init]_block_invoke
+ ___49+[BiometricKitCoreAnalyticsLogger sharedInstance]_block_invoke
+ ___92-[BiometricKitCoreAnalyticsLogger analyticsOSLogNSDictionary:forEvent:toLogPath:withPrefix:]_block_invoke
+ ___block_descriptor_80_e8_32s40s48s56s64s72r_e5_v8?0l
+ ___copy_helper_block_e8_32s40s48s56s64s72r
+ ___der_key_keybag_type
+ __block_descriptor_tmp.170
+ __block_literal_global.172
+ _der_key_keybag_type
+ _kBiometricKitCASaveToFile
+ _objc_msgSend$appendString:
+ _objc_msgSend$description
+ _objc_msgSend$getParagraphStart:end:contentsEnd:forRange:
+ _objc_msgSend$registerUpdateNotification:
+ _objc_msgSend$removeAllPreferences
+ _objc_msgSend$removeAllPreferencesWithClient:
+ _objc_msgSend$removeLegacyPreferences
+ _objc_msgSend$updateDefaults
+ akstest_new_ekwk.cold.1
+ akstest_new_key.cold.1
+ akstest_unwrap_ek.cold.1
+ akstest_unwrap_key.cold.1
+ sharedInstance.logger
+ sharedInstance.onceToken
- GCC_except_table240
- GCC_except_table247
- GCC_except_table378
- GCC_except_table381
- _OBJC_CLASS_$_BiometricSupportTools
- __block_descriptor_tmp.159
- __block_literal_global.161
- _copy_raw_secret
- _fv_init_cred_from_secret
- _objc_msgSend$analyticsOSLogNSDictionary:forEvent:
- _objc_retainAutoreleaseReturnValue

```

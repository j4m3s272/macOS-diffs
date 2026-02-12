## AppleAccount

> `/System/Library/PrivateFrameworks/AppleAccount.framework/Versions/A/AppleAccount`

```diff

-1034.0.0.0.0
-  __TEXT.__text: 0x1f5264
+1037.125.6.0.0
+  __TEXT.__text: 0x1f5784
   __TEXT.__auth_stubs: 0x1030
-  __TEXT.__objc_methlist: 0xab24
-  __TEXT.__cstring: 0xe68b
-  __TEXT.__const: 0x3b2d8
+  __TEXT.__objc_methlist: 0xab7c
+  __TEXT.__cstring: 0xe64b
+  __TEXT.__const: 0x3b338
   __TEXT.__gcc_except_tab: 0x2358
-  __TEXT.__oslogstring: 0xf22b
+  __TEXT.__oslogstring: 0xf2bb
   __TEXT.__dlopen_cstrs: 0x2d3
   __TEXT.__constg_swiftt: 0x2d8
   __TEXT.__swift5_typeref: 0x2ed

   __TEXT.__swift5_capture: 0x90
   __TEXT.__swift_as_entry: 0x14
   __TEXT.__swift_as_ret: 0x14
-  __TEXT.__unwind_info: 0x2f20
+  __TEXT.__unwind_info: 0x2f40
   __TEXT.__eh_frame: 0x470
-  __TEXT.__objc_classname: 0x1f42
-  __TEXT.__objc_methname: 0x150fa
-  __TEXT.__objc_methtype: 0x2f0e
-  __TEXT.__objc_stubs: 0xb9c0
-  __DATA_CONST.__got: 0xc88
-  __DATA_CONST.__const: 0x21c0
+  __TEXT.__objc_classname: 0x1f44
+  __TEXT.__objc_methname: 0x1524d
+  __TEXT.__objc_methtype: 0x2f77
+  __TEXT.__objc_stubs: 0xba40
+  __DATA_CONST.__got: 0xc90
+  __DATA_CONST.__const: 0x21a0
   __DATA_CONST.__objc_classlist: 0x7e8
   __DATA_CONST.__objc_catlist: 0x98
   __DATA_CONST.__objc_protolist: 0x1d0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4c28
+  __DATA_CONST.__objc_selrefs: 0x4c70
   __DATA_CONST.__objc_protorefs: 0x78
   __DATA_CONST.__objc_superrefs: 0x568
   __DATA_CONST.__objc_arraydata: 0xe0
   __AUTH_CONST.__auth_got: 0x828
   __AUTH_CONST.__auth_ptr: 0x250
   __AUTH_CONST.__const: 0xbfc0
-  __AUTH_CONST.__cfstring: 0xc660
-  __AUTH_CONST.__objc_const: 0x23120
+  __AUTH_CONST.__cfstring: 0xc600
+  __AUTH_CONST.__objc_const: 0x23178
   __AUTH_CONST.__objc_intobj: 0x120
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_arrayobj: 0x108
   __AUTH.__objc_data: 0x9f8
   __AUTH.__data: 0x1d8
-  __DATA.__objc_ivar: 0xb70
+  __DATA.__objc_ivar: 0xb78
   __DATA.__data: 0x1b10
   __DATA.__bss: 0xf80
   __DATA.__common: 0xa20

   - /System/Library/PrivateFrameworks/ApplePushService.framework/Versions/A/ApplePushService
   - /System/Library/PrivateFrameworks/AuthKit.framework/Versions/A/AuthKit
   - /System/Library/PrivateFrameworks/IDS.framework/Versions/A/IDS
+  - /System/Library/PrivateFrameworks/InternationalSupport.framework/Versions/A/InternationalSupport
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /System/Library/PrivateFrameworks/UserManagement.framework/Versions/A/UserManagement
   - /usr/lib/libMobileGestalt.dylib

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 95149F78-4B5C-38AC-84BF-A63890C27D85
-  Functions: 4912
-  Symbols:   11283
+  UUID: 493330C0-98DB-35AD-9B74-E73ED65AD203
+  Functions: 4921
+  Symbols:   11297
   CStrings:  0
 
Symbols:
+ -[AADataclassManager setUserDefaults:]
+ -[AADataclassManager userDefaultsDisabledDataclasses]
+ -[AADataclassManager userDefaultsDisabledDataclasses].cold.1
+ -[AADataclassManager userDefaults]
+ -[AASignInFlowController dataclassManager]
+ -[AASignInFlowController initWithAccountStore:dataclassManager:]
+ -[ACAccount(AppleAccount_Internal) aa_isSubscribedToTrustedContactContainers]
+ -[ACAccount(AppleAccount_Internal) aa_setSubscribedToTrustedContactContainers:]
+ GCC_except_table71
+ GCC_except_table74
+ GCC_except_table77
+ OBJC_IVAR_$_AADataclassManager._userDefaults
+ OBJC_IVAR_$_AASignInFlowController._dataclassManager
+ _AAUserDefaultsDisabledDataclassesKey
+ _OBJC_CLASS_$_NSUserDefaults
+ __103-[AASignInFlowController _delegate_presentGenericTermsUIforAccount:authResults:serverError:completion:]_block_invoke.191
+ __109-[AADataclassManager enableDataclassesWithoutLocalDataDataclassActionsForDataclasses:fromAccount:completion:]_block_invoke.128
+ __109-[AADataclassManager enableDataclassesWithoutLocalDataDataclassActionsForDataclasses:fromAccount:completion:]_block_invoke.128.cold.1
+ __131-[AASignInFlowController _onqueue_saveAccount:withAuthResults:withCDPEnablement:withAllDataclassesEnabledIfPossibleWithCompletion:]_block_invoke.175
+ __49-[ACAccount(AppleAccount) aa_hasDuplicateAccount]_block_invoke.212
+ __58-[AASignInFlowController prewarmOperationsWithCompletion:]_block_invoke.254
+ __75-[AADataclassManager filterDataclassesForPossibleAutoEnablementForAccount:]_block_invoke.cold.1
+ ___block_descriptor_48_e8_32s40s_e21_B24?0"NSString"8Q16l
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.105
+ __block_literal_global.114
+ _kAAAccountSubscribedToTrustedContactContainersKey
+ _kAAAnalyticsEventCustodianSetupSuccess
+ _objc_msgSend$dataclassManager
+ _objc_msgSend$initWithSuiteName:
+ _objc_msgSend$userDefaults
+ _objc_msgSend$userDefaultsDisabledDataclasses
- GCC_except_table27
- GCC_except_table70
- GCC_except_table73
- __103-[AASignInFlowController _delegate_presentGenericTermsUIforAccount:authResults:serverError:completion:]_block_invoke.190
- __109-[AADataclassManager enableDataclassesWithoutLocalDataDataclassActionsForDataclasses:fromAccount:completion:]_block_invoke.121
- __109-[AADataclassManager enableDataclassesWithoutLocalDataDataclassActionsForDataclasses:fromAccount:completion:]_block_invoke.121.cold.1
- __131-[AASignInFlowController _onqueue_saveAccount:withAuthResults:withCDPEnablement:withAllDataclassesEnabledIfPossibleWithCompletion:]_block_invoke.174
- __49-[ACAccount(AppleAccount) aa_hasDuplicateAccount]_block_invoke.209
- __58-[AASignInFlowController prewarmOperationsWithCompletion:]_block_invoke.253
- ___block_descriptor_40_e8_32s_e21_B24?0"NSString"8Q16l
- ___swift_instantiateConcreteTypeFromMangledName
- __block_literal_global.102
- __block_literal_global.107
- _kAAAnalyticsEDPPasswordVersionDoesMatch
- _kAAAnalyticsEdpHealth
- _kAAAnalyticsEdpPrimaryRecordHealth
- _kAAAnalyticsEdpRecoveryRecordHealth
- _kAAAnalyticsEdpRemainingPrimaryRecordAttempts
- _kAAAnalyticsEdpRemainingRecoveryRecordAttempts

```

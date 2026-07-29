## Seeding

> `/System/Library/PrivateFrameworks/Seeding.framework/Versions/A/Seeding`

```diff

-120.1.0.0.0
-  __TEXT.__text: 0x2610c
-  __TEXT.__auth_stubs: 0x5b0
-  __TEXT.__objc_methlist: 0x1934
+123.3.0.0.0
+  __TEXT.__text: 0x260ec
+  __TEXT.__auth_stubs: 0x5a0
+  __TEXT.__objc_methlist: 0x197c
   __TEXT.__const: 0x120
-  __TEXT.__gcc_except_tab: 0x70c
-  __TEXT.__cstring: 0x260a
+  __TEXT.__gcc_except_tab: 0x718
+  __TEXT.__cstring: 0x26ac
   __TEXT.__oslogstring: 0x352b
-  __TEXT.__unwind_info: 0x988
+  __TEXT.__unwind_info: 0xa00
   __TEXT.__objc_classname: 0x290
-  __TEXT.__objc_methname: 0x4125
+  __TEXT.__objc_methname: 0x415a
   __TEXT.__objc_methtype: 0x8fe
-  __TEXT.__objc_stubs: 0x3e80
+  __TEXT.__objc_stubs: 0x3ec0
   __DATA_CONST.__got: 0x2c0
   __DATA_CONST.__const: 0x270
   __DATA_CONST.__objc_classlist: 0xc8
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x11d8
+  __DATA_CONST.__objc_selrefs: 0x11e8
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x48
   __DATA_CONST.__objc_arraydata: 0x30
-  __AUTH_CONST.__auth_got: 0x2e8
+  __AUTH_CONST.__auth_got: 0x2e0
   __AUTH_CONST.__const: 0x10a0
-  __AUTH_CONST.__cfstring: 0x1a40
-  __AUTH_CONST.__objc_const: 0x36d0
+  __AUTH_CONST.__cfstring: 0x1a60
+  __AUTH_CONST.__objc_const: 0x36f8
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_dictobj: 0x78
-  __AUTH.__objc_data: 0xf0
+  __AUTH.__objc_data: 0xa0
   __DATA.__objc_ivar: 0xc8
   __DATA.__data: 0x300
   __DATA.__bss: 0x90
-  __DATA_DIRTY.__objc_data: 0x6e0
+  __DATA_DIRTY.__objc_data: 0x730
   __DATA_DIRTY.__bss: 0xf8
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/PrivateFrameworks/InternationalSupport.framework/Versions/A/InternationalSupport
   - /System/Library/PrivateFrameworks/MobileAsset.framework/Versions/A/MobileAsset
   - /usr/lib/libMobileGestalt.dylib
+  - /usr/lib/libSMC.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 097BC6C3-A149-3F49-B558-69CF9439CE30
-  Functions: 811
-  Symbols:   2052
+  UUID: FE168919-60F9-310A-8D3B-DD63458BF962
+  Functions: 829
+  Symbols:   2087
   CStrings:  0
 
Symbols:
+ -[SDBetaEnrollmentDaemon privilegedUnenrollWithCompletion:]
+ -[SDBetaEnrollmentDaemonProxy privilegedUnenrollWithCompletion:]
+ -[SDBetaEnrollmentDaemonProxy privilegedUnenroll]
+ -[SDBetaManager privilegedUnenrollWithCompletion:]
+ -[SDBetaManager privilegedUnenroll]
+ GCC_except_table100
+ GCC_except_table105
+ GCC_except_table124
+ GCC_except_table175
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ __109-[SDBetaManager _queryProgramsForSystemAccountsWithPlatforms:disableBuildPrefixMatching:language:completion:]_block_invoke.407
+ __109-[SDBetaManager _queryProgramsForSystemAccountsWithPlatforms:disableBuildPrefixMatching:language:completion:]_block_invoke.407.cold.1
+ __45+[SDBetaManager canFileFeedbackOnThisDevice:]_block_invoke.532
+ __46-[SDBetaEnrollmentDaemonProxy connectToDaemon]_block_invoke.76
+ __46-[SDBetaEnrollmentDaemonProxy connectToDaemon]_block_invoke.76.cold.1
+ __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.712
+ __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.715
+ __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.715.cold.1
+ __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.715.cold.2
+ __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.716
+ __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.716.cold.1
+ __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.716.cold.2
+ __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.716.cold.3
+ __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.717
+ __59+[SDBetaManager canFileFeedbackOnThisDeviceWithCompletion:]_block_invoke.538
+ __64-[SDBetaManager enrollDevice:withEnrollmentMetadata:completion:]_block_invoke.466
+ __73-[SDBetaManager _saveAppleAccountIdentifierWithAlternateDSID:completion:]_block_invoke.559
+ ___49-[SDBetaEnrollmentDaemonProxy privilegedUnenroll]_block_invoke
+ ___50-[SDBetaManager privilegedUnenrollWithCompletion:]_block_invoke
+ ___64-[SDBetaEnrollmentDaemonProxy privilegedUnenrollWithCompletion:]_block_invoke
+ __block_literal_global.130
+ __block_literal_global.480
+ __block_literal_global.482
+ __block_literal_global.513
+ __block_literal_global.516
+ __block_literal_global.79
+ __block_literal_global.84
+ __block_literal_global.97
+ _objc_msgSend$privilegedUnenroll
+ _objc_msgSend$privilegedUnenrollWithCompletion:
- GCC_except_table102
- GCC_except_table121
- GCC_except_table172
- GCC_except_table97
- __109-[SDBetaManager _queryProgramsForSystemAccountsWithPlatforms:disableBuildPrefixMatching:language:completion:]_block_invoke.359
- __109-[SDBetaManager _queryProgramsForSystemAccountsWithPlatforms:disableBuildPrefixMatching:language:completion:]_block_invoke.359.cold.1
- __45+[SDBetaManager canFileFeedbackOnThisDevice:]_block_invoke.481
- __46-[SDBetaEnrollmentDaemonProxy connectToDaemon]_block_invoke.74
- __46-[SDBetaEnrollmentDaemonProxy connectToDaemon]_block_invoke.74.cold.1
- __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.659
- __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.662
- __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.662.cold.1
- __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.662.cold.2
- __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.663
- __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.663.cold.1
- __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.663.cold.2
- __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.663.cold.3
- __57-[ACAccount(Seeding) fetchCredentialTokenWithCompletion:]_block_invoke.664
- __59+[SDBetaManager canFileFeedbackOnThisDeviceWithCompletion:]_block_invoke.487
- __64-[SDBetaManager enrollDevice:withEnrollmentMetadata:completion:]_block_invoke.415
- __73-[SDBetaManager _saveAppleAccountIdentifierWithAlternateDSID:completion:]_block_invoke.508
- __block_literal_global.127
- __block_literal_global.429
- __block_literal_global.431
- __block_literal_global.462
- __block_literal_global.465
- __block_literal_global.77
- __block_literal_global.82
- __block_literal_global.95
- _objc_retainAutoreleaseReturnValue

```

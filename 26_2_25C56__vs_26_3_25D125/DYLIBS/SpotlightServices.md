## SpotlightServices

> `/System/Library/PrivateFrameworks/SpotlightServices.framework/Versions/A/SpotlightServices`

```diff

-2400.18.405.0.0
-  __TEXT.__text: 0x18d760
-  __TEXT.__auth_stubs: 0x1be0
-  __TEXT.__delay_helper: 0xc8
+2400.22.400.0.0
+  __TEXT.__text: 0x18d870
+  __TEXT.__auth_stubs: 0x1c20
+  __TEXT.__delay_helper: 0xdc
   __TEXT.__objc_methlist: 0x10560
-  __TEXT.__const: 0x2be4
-  __TEXT.__cstring: 0x32bec
+  __TEXT.__const: 0x2c04
+  __TEXT.__cstring: 0x32c1c
   __TEXT.__oslogstring: 0x926b
   __TEXT.__gcc_except_tab: 0x4cd4
   __TEXT.__ustring: 0x8ca
   __TEXT.__dlopen_cstrs: 0xd1
   __TEXT.__swift5_typeref: 0x284
-  __TEXT.__swift5_reflstr: 0xc9
+  __TEXT.__swift5_reflstr: 0xcc
   __TEXT.__swift5_assocty: 0x48
   __TEXT.__constg_swiftt: 0x200
   __TEXT.__swift5_fieldmd: 0xe0

   __TEXT.__swift5_types: 0x20
   __TEXT.__swift5_capture: 0x94
   __TEXT.__swift5_builtin: 0x14
-  __TEXT.__unwind_info: 0x3648
+  __TEXT.__unwind_info: 0x3638
   __TEXT.__objc_classname: 0x15e2
   __TEXT.__objc_methname: 0x2feb8
   __TEXT.__objc_methtype: 0x3712

   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x590
   __DATA_CONST.__objc_arraydata: 0xe78
-  __AUTH_CONST.__auth_got: 0xe00
+  __AUTH_CONST.__auth_got: 0xe20
   __AUTH_CONST.__auth_ptr: 0x1b0
-  __AUTH_CONST.__const: 0x4558
-  __AUTH_CONST.__cfstring: 0x2cfe0
+  __AUTH_CONST.__const: 0x4578
+  __AUTH_CONST.__cfstring: 0x2d000
   __AUTH_CONST.__objc_const: 0x1a978
   __AUTH_CONST.__objc_intobj: 0x34f8
-  __AUTH_CONST.__objc_doubleobj: 0x3c0
-  __AUTH_CONST.__objc_floatobj: 0x20
   __AUTH_CONST.__objc_arrayobj: 0x6c0
+  __AUTH_CONST.__objc_doubleobj: 0x3c0
   __AUTH_CONST.__objc_dictobj: 0x230
+  __AUTH_CONST.__objc_floatobj: 0x20
   __AUTH.__objc_data: 0x13c8
   __AUTH.__data: 0x138
   __DATA.__objc_ivar: 0x1780
   __DATA.__data: 0x1310
-  __DATA.__bss: 0xcd0
+  __DATA.__bss: 0xce0
   __DATA.__common: 0x8
   __DATA_DIRTY.__objc_data: 0x3480
   __DATA_DIRTY.__data: 0x438
-  __DATA_DIRTY.__bss: 0x4fa8
+  __DATA_DIRTY.__bss: 0x4f98
   __DATA_DIRTY.__common: 0x68
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork

   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Intents.framework/Versions/A/Intents
   - /System/Library/Frameworks/NaturalLanguage.framework/Versions/A/NaturalLanguage
+  - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/Frameworks/UniformTypeIdentifiers.framework/Versions/A/UniformTypeIdentifiers
   - /System/Library/PrivateFrameworks/AppPredictionClient.framework/Versions/A/AppPredictionClient
   - /System/Library/PrivateFrameworks/AppSupport.framework/Versions/A/AppSupport

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 71CBE00A-54CB-3863-9609-5286E03A01D4
-  Functions: 6933
-  Symbols:   17302
+  UUID: 15D2DD1B-C3D3-36D4-866E-BE39E79CE390
+  Functions: 6935
+  Symbols:   17312
   CStrings:  0
 
Symbols:
+ +[SSLocalCEP getCEPValuesForCurrentLocale].cold.2
+ _CFBooleanGetTypeID
+ _CFBooleanGetValue
+ _SecTaskCopyValueForEntitlement
+ _SecTaskCreateFromSelf
+ __OBJC_$_CATEGORY_NSArray_$_Tokenize
+ __OBJC_$_CATEGORY_NSString_$_TokenMatch
+ __OBJC_$_INSTANCE_METHODS_NSArray(Tokenize|PRSRankingItemAdditions|QueryUtils)
+ __OBJC_$_INSTANCE_METHODS_NSString(TokenMatch|MatchScore|ParsecExtras|QueryParser|SSQueryUtils)
+ ___42+[SSLocalCEP getCEPValuesForCurrentLocale]_block_invoke_3
+ __block_literal_global.11
+ getCEPValuesForCurrentLocale.sEntitlementCheckToken
+ getCEPValuesForCurrentLocale.sHasEngagementDataEntitlement
- __OBJC_$_CATEGORY_NSArray_$_QueryUtils
- __OBJC_$_CATEGORY_NSString_$_QueryParser
- __OBJC_$_INSTANCE_METHODS_NSArray(QueryUtils|Tokenize|PRSRankingItemAdditions)
- __OBJC_$_INSTANCE_METHODS_NSString(QueryParser|MatchScore|SSQueryUtils|TokenMatch|ParsecExtras)
- __block_literal_global.14

```

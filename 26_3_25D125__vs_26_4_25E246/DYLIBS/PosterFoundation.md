## PosterFoundation

> `/System/Library/PrivateFrameworks/PosterFoundation.framework/Versions/A/PosterFoundation`

```diff

-304.3.7.0.0
-  __TEXT.__text: 0x4bc90
-  __TEXT.__auth_stubs: 0xed0
-  __TEXT.__objc_methlist: 0x3330
+304.4.14.0.0
+  __TEXT.__text: 0x497ec
+  __TEXT.__auth_stubs: 0xf10
+  __TEXT.__objc_methlist: 0x3360
   __TEXT.__const: 0x1a6
-  __TEXT.__cstring: 0x3f78
+  __TEXT.__cstring: 0x4129
   __TEXT.__oslogstring: 0x3336
-  __TEXT.__gcc_except_tab: 0xeb8
-  __TEXT.__unwind_info: 0x12d0
+  __TEXT.__gcc_except_tab: 0xe88
+  __TEXT.__unwind_info: 0x13a8
   __TEXT.__objc_classname: 0x757
-  __TEXT.__objc_methname: 0x7796
-  __TEXT.__objc_methtype: 0x1337
-  __TEXT.__objc_stubs: 0x5940
-  __DATA_CONST.__got: 0x518
+  __TEXT.__objc_methname: 0x77ea
+  __TEXT.__objc_methtype: 0x1324
+  __TEXT.__objc_stubs: 0x5980
+  __DATA_CONST.__got: 0x530
   __DATA_CONST.__const: 0x670
   __DATA_CONST.__objc_classlist: 0x1b0
   __DATA_CONST.__objc_catlist: 0x80
   __DATA_CONST.__objc_protolist: 0xb0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1e48
+  __DATA_CONST.__objc_selrefs: 0x1e68
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x188
-  __DATA_CONST.__objc_arraydata: 0x180
-  __AUTH_CONST.__auth_got: 0x778
+  __DATA_CONST.__objc_arraydata: 0x218
+  __AUTH_CONST.__auth_got: 0x798
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x1850
-  __AUTH_CONST.__cfstring: 0x3f80
-  __AUTH_CONST.__objc_const: 0x8480
-  __AUTH_CONST.__objc_arrayobj: 0x78
+  __AUTH_CONST.__const: 0x18a0
+  __AUTH_CONST.__cfstring: 0x4080
+  __AUTH_CONST.__objc_const: 0x8460
+  __AUTH_CONST.__objc_arrayobj: 0x108
   __AUTH_CONST.__objc_intobj: 0x60
+  __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0x550
-  __DATA.__objc_ivar: 0x2f4
+  __DATA.__objc_ivar: 0x2f0
   __DATA.__data: 0x850
-  __DATA.__bss: 0xa0
+  __DATA.__bss: 0xb0
   __DATA_DIRTY.__objc_data: 0xb90
   __DATA_DIRTY.__bss: 0x1f0
   __DATA_DIRTY.__common: 0xc

   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/ExtensionFoundation.framework/Versions/A/ExtensionFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
+  - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/PrivateFrameworks/BaseBoard.framework/Versions/A/BaseBoard
   - /System/Library/PrivateFrameworks/PosterFuturesKit.framework/Versions/A/PosterFuturesKit
   - /System/Library/PrivateFrameworks/RunningBoardServices.framework/Versions/A/RunningBoardServices

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: E59E0703-09AD-315F-A221-95F2611A76CA
-  Functions: 1672
-  Symbols:   4112
+  UUID: 9777D3D3-6022-355F-AD96-5BFC990E0440
+  Functions: 1744
+  Symbols:   4237
   CStrings:  0
 
Symbols:
+ +[PFPosterExtension extensionForProvider:error:]
+ +[PFPosterExtensionProvider knownBundleIDMigrations]
+ +[PFPosterExtensionProvider knownBundleIDMigrations].cold.1
+ -[PFPosterArchiver abortWithMessage:]
+ -[PFPosterArchiver processDisallowsAppleArchive]
+ GCC_except_table36
+ GCC_except_table37
+ GCC_except_table47
+ GCC_except_table62
+ GCC_except_table72
+ GCC_except_table77
+ GCC_except_table96
+ _CFBooleanGetTypeID
+ _CFEqual
+ _CFGetTypeID
+ _CFRelease
+ _OBJC_CLASS_$_NSConstantDictionary
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ _OUTLINED_FUNCTION_18
+ _OUTLINED_FUNCTION_19
+ _OUTLINED_FUNCTION_20
+ _OUTLINED_FUNCTION_21
+ _OUTLINED_FUNCTION_22
+ _OUTLINED_FUNCTION_23
+ _OUTLINED_FUNCTION_24
+ _OUTLINED_FUNCTION_25
+ _OUTLINED_FUNCTION_26
+ _OUTLINED_FUNCTION_27
+ _OUTLINED_FUNCTION_28
+ _OUTLINED_FUNCTION_29
+ _OUTLINED_FUNCTION_30
+ _SecTaskCopyValueForEntitlement
+ _SecTaskCreateFromSelf
+ __57-[PFPosterArchiver _unarchiveWithHandler:manifest:error:]_block_invoke.80
+ __71+[PFPosterExtensionProvider newBundleIdentifierForOldBundleIdentifier:]_block_invoke.58
+ ___48+[PFPosterExtension extensionForProvider:error:]_block_invoke
+ ___52+[PFPosterExtensionProvider knownBundleIDMigrations]_block_invoke
+ ___block_descriptor_48_e8_32s40r_e34_v32?0"NSString"8"NSArray"16^B24l
+ __block_literal_global.137
+ __block_literal_global.147
+ __block_literal_global.171
+ __block_literal_global.75
+ __block_literal_global.92
+ _kCFAllocatorDefault
+ _kCFBooleanFalse
+ _kCFBooleanTrue
+ _objc_msgSend$abortWithMessage:
+ _objc_msgSend$knownBundleIDMigrations
+ _objc_msgSend$processDisallowsAppleArchive
+ knownBundleIDMigrations.knownMigrations
+ knownBundleIDMigrations.onceToken
- GCC_except_table42
- GCC_except_table48
- GCC_except_table57
- GCC_except_table74
- GCC_except_table92
- OBJC_IVAR_$_PFPosterArchiver._processHandle
- __57-[PFPosterArchiver _unarchiveWithHandler:manifest:error:]_block_invoke.65
- __block_literal_global.134
- __block_literal_global.144
- __block_literal_global.168
- _objc_msgSend$initWithFileManager:processHandle:unarchivingContainerURL:
- _objc_retainAutoreleaseReturnValue

```

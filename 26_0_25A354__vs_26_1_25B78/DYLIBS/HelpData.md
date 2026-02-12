## HelpData

> `/System/Library/PrivateFrameworks/HelpData.framework/Versions/A/HelpData`

```diff

-239.0.0.0.0
-  __TEXT.__text: 0x1e920
+239.1.3.0.0
+  __TEXT.__text: 0x1f1e0
   __TEXT.__auth_stubs: 0x730
-  __TEXT.__objc_methlist: 0x1fac
-  __TEXT.__cstring: 0x3562
+  __TEXT.__objc_methlist: 0x202c
+  __TEXT.__cstring: 0x35d0
   __TEXT.__const: 0x48
-  __TEXT.__gcc_except_tab: 0x3e0
+  __TEXT.__gcc_except_tab: 0x404
   __TEXT.__dlopen_cstrs: 0xb4
   __TEXT.__oslogstring: 0x250
-  __TEXT.__unwind_info: 0x730
-  __TEXT.__objc_classname: 0x31d
-  __TEXT.__objc_methname: 0x5668
-  __TEXT.__objc_methtype: 0xc12
-  __TEXT.__objc_stubs: 0x4aa0
-  __DATA_CONST.__got: 0x2d0
+  __TEXT.__unwind_info: 0x778
+  __TEXT.__objc_classname: 0x32b
+  __TEXT.__objc_methname: 0x576d
+  __TEXT.__objc_methtype: 0xc1d
+  __TEXT.__objc_stubs: 0x4b80
+  __DATA_CONST.__got: 0x2d8
   __DATA_CONST.__const: 0x5d0
-  __DATA_CONST.__objc_classlist: 0xf0
+  __DATA_CONST.__objc_classlist: 0xf8
   __DATA_CONST.__objc_catlist: 0x40
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1778
-  __DATA_CONST.__objc_superrefs: 0xa0
+  __DATA_CONST.__objc_selrefs: 0x17b8
+  __DATA_CONST.__objc_superrefs: 0xa8
   __DATA_CONST.__objc_arraydata: 0x10
   __AUTH_CONST.__auth_got: 0x3a8
   __AUTH_CONST.__const: 0x6f0
-  __AUTH_CONST.__cfstring: 0x3560
-  __AUTH_CONST.__objc_const: 0x4550
+  __AUTH_CONST.__cfstring: 0x35c0
+  __AUTH_CONST.__objc_const: 0x46b0
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH.__objc_data: 0x6b8
-  __DATA.__objc_ivar: 0x28c
+  __AUTH.__objc_data: 0x708
+  __DATA.__objc_ivar: 0x29c
   __DATA.__data: 0x480
   __DATA.__ddm_mapping: 0x5fa
   __DATA.__ddm_config: 0x15fb
-  __DATA.__bss: 0xa8
+  __DATA.__bss: 0xb0
   __DATA_DIRTY.__objc_data: 0x2a8
   __DATA_DIRTY.__data: 0x4
   __DATA_DIRTY.__bss: 0x90

   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 7CF7A025-6995-33AE-A71F-6E9BC9042826
-  Functions: 741
-  Symbols:   2338
+  UUID: F285DBE4-25FA-3386-8DC5-EDF4E67E7435
+  Functions: 757
+  Symbols:   2377
   CStrings:  0
 
Symbols:
+ +[HPDAuthResult resultWithError:]
+ +[HPDAuthResult resultWithValues:error:]
+ -[HPDAuthResult .cxx_destruct]
+ -[HPDAuthResult _initWithValues:error:]
+ -[HPDAuthResult _initWithValues:error:].cold.1
+ -[HPDAuthResult _initWithValues:error:].cold.2
+ -[HPDAuthResult _initWithValues:error:].cold.3
+ -[HPDAuthResult acSSOToken]
+ -[HPDAuthResult additionalHeaders]
+ -[HPDAuthResult error]
+ -[HPDAuthResult oidcToken]
+ -[HPDAuthResult username]
+ GCC_except_table42
+ GCC_except_table44
+ OBJC_IVAR_$_HPDAuthResult._acSSOToken
+ OBJC_IVAR_$_HPDAuthResult._error
+ OBJC_IVAR_$_HPDAuthResult._oidcToken
+ OBJC_IVAR_$_HPDAuthResult._username
+ _OBJC_CLASS_$_HPDAuthResult
+ _OBJC_METACLASS_$_HPDAuthResult
+ __61-[HPDAuthChallengeHandler authenticateWithCompletionHandler:]_block_invoke.34
+ __OBJC_$_CLASS_METHODS_HPDAuthResult
+ __OBJC_$_INSTANCE_METHODS_HPDAuthResult
+ __OBJC_$_INSTANCE_VARIABLES_HPDAuthResult
+ __OBJC_$_PROP_LIST_HPDAuthResult
+ __OBJC_CLASS_RO_$_HPDAuthResult
+ __OBJC_METACLASS_RO_$_HPDAuthResult
+ ___72-[DDMObjectManager _executeURLRequest:retryCount:withCompletionHandler:]_block_invoke_3
+ ___95-[DDMAssetURLProtocol(Private) handleURLSession:dataTask:didReceiveResponse:completionHandler:]_block_invoke_3
+ ___block_descriptor_40_e8_32s_e35_v32?0"NSString"8"NSString"16^B24l
+ ___block_descriptor_64_e8_32s40s48bs56w_e23_v16?0"HPDAuthResult"8l
+ ___block_descriptor_72_e8_32s40s48s56bs_e23_v16?0"HPDAuthResult"8l
+ ___copy_helper_block_e8_32s40s48b56w
+ ___destroy_helper_block_e8_32s40s48s56w
+ ___getkExtensibleOIDCTokenKeySymbolLoc_block_invoke
+ _getkExtensibleOIDCTokenKeySymbolLoc
+ _getkExtensibleSSOTokenKeySymbolLoc
+ _getkExtensibleSSOUsernameKeySymbolLoc
+ _objc_msgSend$_initWithValues:error:
+ _objc_msgSend$acSSOToken
+ _objc_msgSend$additionalHeaders
+ _objc_msgSend$error
+ _objc_msgSend$resultWithError:
+ _objc_msgSend$resultWithValues:error:
+ _objc_msgSend$username
+ getkExtensibleOIDCTokenKeySymbolLoc.ptr
- __61-[HPDAuthChallengeHandler authenticateWithCompletionHandler:]_block_invoke.27
- __61-[HPDAuthChallengeHandler authenticateWithCompletionHandler:]_block_invoke.27.cold.1
- __61-[HPDAuthChallengeHandler authenticateWithCompletionHandler:]_block_invoke.27.cold.2
- ___block_descriptor_64_e8_32s40s48s56bs_e43_v32?0"NSString"8"NSString"16"NSError"24l
- ___block_descriptor_72_e8_32s40s48s56bs_e43_v32?0"NSString"8"NSString"16"NSError"24l
- ___block_descriptor_80_e8_32s40s48s56s64s72bs_e5_v8?0l
- ___copy_helper_block_e8_32s40s48s56s64s72b
- ___destroy_helper_block_e8_32s40s48s56s64s72s

```

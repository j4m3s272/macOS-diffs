## BulkSymbolication

> `/System/Library/PrivateFrameworks/BulkSymbolication.framework/Versions/A/BulkSymbolication`

```diff

-413.0.0.0.0
-  __TEXT.__text: 0xb0dc
-  __TEXT.__auth_stubs: 0x290
-  __TEXT.__objc_methlist: 0x88c
+414.0.0.0.0
+  __TEXT.__text: 0xb66c
+  __TEXT.__auth_stubs: 0x2a0
+  __TEXT.__objc_methlist: 0x90c
   __TEXT.__const: 0x90
-  __TEXT.__cstring: 0x801
-  __TEXT.__gcc_except_tab: 0x1fc
-  __TEXT.__oslogstring: 0x4e2
-  __TEXT.__unwind_info: 0x298
-  __TEXT.__objc_classname: 0xf5
-  __TEXT.__objc_methname: 0x24fa
-  __TEXT.__objc_methtype: 0x30c
-  __TEXT.__objc_stubs: 0x17c0
+  __TEXT.__cstring: 0x82a
+  __TEXT.__gcc_except_tab: 0x230
+  __TEXT.__oslogstring: 0x61a
+  __TEXT.__unwind_info: 0x2a8
+  __TEXT.__objc_classname: 0x10d
+  __TEXT.__objc_methname: 0x26d2
+  __TEXT.__objc_methtype: 0x320
+  __TEXT.__objc_stubs: 0x1860
   __DATA_CONST.__got: 0x110
   __DATA_CONST.__const: 0x58
-  __DATA_CONST.__objc_classlist: 0x50
+  __DATA_CONST.__objc_classlist: 0x58
   __DATA_CONST.__objc_protolist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6e8
-  __DATA_CONST.__objc_superrefs: 0x50
-  __AUTH_CONST.__auth_got: 0x158
+  __DATA_CONST.__objc_selrefs: 0x728
+  __DATA_CONST.__objc_superrefs: 0x58
+  __AUTH_CONST.__auth_got: 0x160
   __AUTH_CONST.__const: 0x320
-  __AUTH_CONST.__cfstring: 0x9e0
-  __AUTH_CONST.__objc_const: 0x1590
-  __AUTH.__objc_data: 0x320
-  __DATA.__objc_ivar: 0x13c
+  __AUTH_CONST.__cfstring: 0xa20
+  __AUTH_CONST.__objc_const: 0x1750
+  __AUTH.__objc_data: 0x370
+  __DATA.__objc_ivar: 0x154
   __DATA.__data: 0x60
   __DATA.__bss: 0x30
   __DATA.__common: 0x8

   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: EEB41FD6-6C71-3BB6-951D-D3E2607021CF
-  Functions: 236
-  Symbols:   695
+  UUID: C90908B3-C1FA-35D3-9779-FB675D0A083A
+  Functions: 252
+  Symbols:   730
   CStrings:  0
 
Symbols:
+ -[BKSACOAuthCredentials .cxx_destruct]
+ -[BKSACOAuthCredentials initWithUserName:serviceClientID:oauthIDToken:oauthAccessToken:]
+ -[BKSACOAuthCredentials oauthAccessToken]
+ -[BKSACOAuthCredentials oauthIDToken]
+ -[BKSACOAuthCredentials serviceClientID]
+ -[BKSACOAuthCredentials userName]
+ -[BKSJob _mutableRequestWithJSONData:withTimeout:].cold.1
+ -[BKSJob _mutableRequestWithJSONData:withTimeout:].cold.2
+ -[BKSJob _mutableRequestWithJSONData:withTimeout:].cold.3
+ -[BKSJob _setUpCredentialsHandling].cold.1
+ -[BKSJob acOAuthCredentialBlock]
+ -[BKSJob oAuthCredentials]
+ -[BKSJob setAcOAuthCredentialBlock:]
+ -[BKSJob setOAuthCredentials:]
+ OBJC_IVAR_$_BKSACOAuthCredentials._oauthAccessToken
+ OBJC_IVAR_$_BKSACOAuthCredentials._oauthIDToken
+ OBJC_IVAR_$_BKSACOAuthCredentials._serviceClientID
+ OBJC_IVAR_$_BKSACOAuthCredentials._userName
+ OBJC_IVAR_$_BKSJob._acOAuthCredentialBlock
+ OBJC_IVAR_$_BKSJob._oAuthCredentials
+ _OBJC_CLASS_$_BKSACOAuthCredentials
+ _OBJC_METACLASS_$_BKSACOAuthCredentials
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ __16-[BKSJob resume]_block_invoke.565
+ __16-[BKSJob resume]_block_invoke.566
+ __16-[BKSJob resume]_block_invoke.568
+ __16-[BKSJob resume]_block_invoke.569
+ __16-[BKSJob resume]_block_invoke.570
+ __43-[BKSJob _generateJSONPayloadsForRequests:]_block_invoke.476
+ __43-[BKSJob _generateJSONPayloadsForRequests:]_block_invoke.476.cold.1
+ __OBJC_$_INSTANCE_METHODS_BKSACOAuthCredentials
+ __OBJC_$_INSTANCE_VARIABLES_BKSACOAuthCredentials
+ __OBJC_$_PROP_LIST_BKSACOAuthCredentials
+ __OBJC_CLASS_RO_$_BKSACOAuthCredentials
+ __OBJC_METACLASS_RO_$_BKSACOAuthCredentials
+ __block_literal_global.424
+ __block_literal_global.546
+ __block_literal_global.796
+ _objc_msgSend$acOAuthCredentialBlock
+ _objc_msgSend$oAuthCredentials
+ _objc_msgSend$oauthAccessToken
+ _objc_msgSend$serviceClientID
+ _objc_msgSend$setOAuthCredentials:
+ _objc_opt_new
- __16-[BKSJob resume]_block_invoke.559
- __16-[BKSJob resume]_block_invoke.560
- __16-[BKSJob resume]_block_invoke.562
- __16-[BKSJob resume]_block_invoke.563
- __16-[BKSJob resume]_block_invoke.564
- __43-[BKSJob _generateJSONPayloadsForRequests:]_block_invoke.473
- __43-[BKSJob _generateJSONPayloadsForRequests:]_block_invoke.473.cold.1
- __block_literal_global.421
- __block_literal_global.540
- __block_literal_global.760

```

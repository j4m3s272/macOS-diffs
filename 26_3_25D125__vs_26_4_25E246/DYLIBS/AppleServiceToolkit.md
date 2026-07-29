## AppleServiceToolkit

> `/System/Library/PrivateFrameworks/AppleServiceToolkit.framework/Versions/A/AppleServiceToolkit`

```diff

-212.60.2.0.0
-  __TEXT.__text: 0x319f4
-  __TEXT.__auth_stubs: 0x550
-  __TEXT.__objc_methlist: 0x37bc
+212.100.2.0.0
+  __TEXT.__text: 0x332ec
+  __TEXT.__auth_stubs: 0x540
+  __TEXT.__objc_methlist: 0x37f4
   __TEXT.__const: 0x170
-  __TEXT.__cstring: 0x2a08
+  __TEXT.__cstring: 0x2a15
   __TEXT.__oslogstring: 0x2104
-  __TEXT.__gcc_except_tab: 0x1408
-  __TEXT.__unwind_info: 0xc88
+  __TEXT.__gcc_except_tab: 0x1398
+  __TEXT.__unwind_info: 0xf68
   __TEXT.__objc_classname: 0x739
-  __TEXT.__objc_methname: 0x767c
-  __TEXT.__objc_methtype: 0x1aa1
-  __TEXT.__objc_stubs: 0x58e0
+  __TEXT.__objc_methname: 0x7741
+  __TEXT.__objc_methtype: 0x1ab1
+  __TEXT.__objc_stubs: 0x5940
   __DATA_CONST.__got: 0x330
-  __DATA_CONST.__const: 0x3d0
+  __DATA_CONST.__const: 0x3d8
   __DATA_CONST.__objc_classlist: 0x1f8
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0xa8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1c00
+  __DATA_CONST.__objc_selrefs: 0x1c18
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x1a8
   __DATA_CONST.__objc_arraydata: 0x110
-  __AUTH_CONST.__auth_got: 0x2b8
+  __AUTH_CONST.__auth_got: 0x2b0
   __AUTH_CONST.__const: 0xb30
-  __AUTH_CONST.__cfstring: 0x29a0
-  __AUTH_CONST.__objc_const: 0x6200
+  __AUTH_CONST.__cfstring: 0x29c0
+  __AUTH_CONST.__objc_const: 0x6230
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH_CONST.__objc_intobj: 0x210
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH.__objc_data: 0x11f8
-  __DATA.__objc_ivar: 0x394
+  __DATA.__objc_ivar: 0x398
   __DATA.__data: 0x800
   __DATA.__bss: 0x138
   __DATA_DIRTY.__objc_data: 0x1b8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 9F552041-C3E8-38BF-9F43-0055592CE059
-  Functions: 1254
-  Symbols:   3215
+  UUID: BE18E731-5EB8-3A83-800A-7876FBA6B7B4
+  Functions: 1267
+  Symbols:   3250
   CStrings:  0
 
Symbols:
+ +[ASTLocalization prepareLocalizedStringsForCountryCode:withCompletionHandler:]
+ +[ASTRemoteServerSession downloadAsset:serverURL:endpoint:countryCode:fileHandle:completionHandler:]
+ +[ASTSession requestAsset:serverURL:endpoint:countryCode:completionHandler:]
+ -[ASTConnectionAsset countryCode]
+ -[ASTConnectionAsset initWithServerURL:endpoint:countryCode:assetName:destinationFileHandle:]
+ -[ASTMaterializedConnection countryCode]
+ -[ASTMaterializedConnectionManager downloadAsset:serverURL:endpoint:countryCode:destinationFileHandle:allowsCellularAccess:completion:]
+ -[ASTSession fetchAsset:sessionClass:serverURL:endpoint:countryCode:completionHandler:]
+ -[ASTSession fetchAsset:sessionClass:serverURL:endpoint:countryCode:completionHandler:].cold.1
+ -[ASTSession fetchAsset:sessionClass:serverURL:endpoint:countryCode:completionHandler:].cold.2
+ -[ASTSession fetchAsset:sessionClass:serverURL:endpoint:countryCode:completionHandler:].cold.3
+ -[ASTSession requestAsset:serverURL:endpoint:countryCode:completionHandler:]
+ GCC_except_table65
+ OBJC_IVAR_$_ASTConnectionAsset._countryCode
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ __135-[ASTMaterializedConnectionManager downloadAsset:serverURL:endpoint:countryCode:destinationFileHandle:allowsCellularAccess:completion:]_block_invoke.cold.1
+ __79+[ASTLocalization prepareLocalizedStringsForCountryCode:withCompletionHandler:]_block_invoke.cold.1
+ __79+[ASTLocalization prepareLocalizedStringsForCountryCode:withCompletionHandler:]_block_invoke.cold.2
+ __87-[ASTSession fetchAsset:sessionClass:serverURL:endpoint:countryCode:completionHandler:]_block_invoke.cold.1
+ ___135-[ASTMaterializedConnectionManager downloadAsset:serverURL:endpoint:countryCode:destinationFileHandle:allowsCellularAccess:completion:]_block_invoke
+ ___79+[ASTLocalization prepareLocalizedStringsForCountryCode:withCompletionHandler:]_block_invoke
+ ___87-[ASTSession fetchAsset:sessionClass:serverURL:endpoint:countryCode:completionHandler:]_block_invoke
+ _kASTHTTPHeaderCountryCode
+ _objc_msgSend$countryCode
+ _objc_msgSend$downloadAsset:serverURL:endpoint:countryCode:destinationFileHandle:allowsCellularAccess:completion:
+ _objc_msgSend$downloadAsset:serverURL:endpoint:countryCode:fileHandle:completionHandler:
+ _objc_msgSend$fetchAsset:sessionClass:serverURL:endpoint:countryCode:completionHandler:
+ _objc_msgSend$initWithServerURL:endpoint:countryCode:assetName:destinationFileHandle:
+ _objc_msgSend$prepareLocalizedStringsForCountryCode:withCompletionHandler:
+ _objc_msgSend$requestAsset:serverURL:endpoint:countryCode:completionHandler:
- +[ASTRemoteServerSession downloadAsset:serverURL:endpoint:fileHandle:completionHandler:]
- -[ASTConnectionAsset initWithServerURL:endpoint:assetName:destinationFileHandle:]
- -[ASTMaterializedConnectionManager downloadAsset:serverURL:endpoint:destinationFileHandle:allowsCellularAccess:completion:]
- -[ASTSession fetchAsset:sessionClass:serverURL:endpoint:completionHandler:]
- -[ASTSession fetchAsset:sessionClass:serverURL:endpoint:completionHandler:].cold.1
- -[ASTSession fetchAsset:sessionClass:serverURL:endpoint:completionHandler:].cold.2
- -[ASTSession fetchAsset:sessionClass:serverURL:endpoint:completionHandler:].cold.3
- GCC_except_table63
- GCC_except_table69
- __123-[ASTMaterializedConnectionManager downloadAsset:serverURL:endpoint:destinationFileHandle:allowsCellularAccess:completion:]_block_invoke.cold.1
- __64+[ASTLocalization prepareLocalizedStringsWithCompletionHandler:]_block_invoke.cold.1
- __64+[ASTLocalization prepareLocalizedStringsWithCompletionHandler:]_block_invoke.cold.2
- __75-[ASTSession fetchAsset:sessionClass:serverURL:endpoint:completionHandler:]_block_invoke.cold.1
- ___123-[ASTMaterializedConnectionManager downloadAsset:serverURL:endpoint:destinationFileHandle:allowsCellularAccess:completion:]_block_invoke
- ___64+[ASTLocalization prepareLocalizedStringsWithCompletionHandler:]_block_invoke
- ___75-[ASTSession fetchAsset:sessionClass:serverURL:endpoint:completionHandler:]_block_invoke
- _objc_msgSend$downloadAsset:serverURL:endpoint:destinationFileHandle:allowsCellularAccess:completion:
- _objc_msgSend$downloadAsset:serverURL:endpoint:fileHandle:completionHandler:
- _objc_msgSend$fetchAsset:sessionClass:serverURL:endpoint:completionHandler:
- _objc_msgSend$initWithServerURL:endpoint:assetName:destinationFileHandle:
- _objc_retainAutoreleaseReturnValue

```

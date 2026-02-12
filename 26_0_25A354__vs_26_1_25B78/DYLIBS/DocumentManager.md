## DocumentManager

> `/System/iOSSupport/System/Library/PrivateFrameworks/DocumentManager.framework/Versions/A/DocumentManager`

```diff

-367.0.0.0.0
-  __TEXT.__text: 0x3425c
+367.1.9.0.0
+  __TEXT.__text: 0x34b54
   __TEXT.__auth_stubs: 0x8d0
-  __TEXT.__objc_methlist: 0x2f24
+  __TEXT.__objc_methlist: 0x2f54
   __TEXT.__const: 0x180
-  __TEXT.__cstring: 0x4d6b
+  __TEXT.__cstring: 0x4e44
   __TEXT.__ustring: 0x68c
-  __TEXT.__oslogstring: 0x2e70
-  __TEXT.__gcc_except_tab: 0x918
-  __TEXT.__unwind_info: 0xd30
-  __TEXT.__objc_classname: 0x7bf
-  __TEXT.__objc_methname: 0xb03a
-  __TEXT.__objc_methtype: 0x1713
-  __TEXT.__objc_stubs: 0x7e00
+  __TEXT.__oslogstring: 0x2f36
+  __TEXT.__gcc_except_tab: 0x958
+  __TEXT.__unwind_info: 0xd60
+  __TEXT.__objc_classname: 0x7bd
+  __TEXT.__objc_methname: 0xb0eb
+  __TEXT.__objc_methtype: 0x171e
+  __TEXT.__objc_stubs: 0x7ea0
   __DATA_CONST.__got: 0x620
-  __DATA_CONST.__const: 0x1558
+  __DATA_CONST.__const: 0x15f8
   __DATA_CONST.__objc_classlist: 0x130
   __DATA_CONST.__objc_catlist: 0x60
   __DATA_CONST.__objc_protolist: 0xc8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2af0
+  __DATA_CONST.__objc_selrefs: 0x2b18
   __DATA_CONST.__objc_protorefs: 0x60
   __DATA_CONST.__objc_superrefs: 0xc8
   __DATA_CONST.__objc_arraydata: 0x10
   __AUTH_CONST.__auth_got: 0x478
   __AUTH_CONST.__const: 0x440
-  __AUTH_CONST.__cfstring: 0x41a0
-  __AUTH_CONST.__objc_const: 0x46b8
+  __AUTH_CONST.__cfstring: 0x41c0
+  __AUTH_CONST.__objc_const: 0x46e8
   __AUTH_CONST.__objc_intobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH.__objc_data: 0xbe0
-  __DATA.__objc_ivar: 0x29c
+  __DATA.__objc_ivar: 0x2a0
   __DATA.__data: 0x9b0
   __DATA.__bss: 0x178
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libprequelite.dylib
   - /usr/lib/libsqlite3.dylib
-  UUID: 69FAA0F4-576F-3534-9958-7F6B2C10A178
-  Functions: 1233
-  Symbols:   3548
+  UUID: A92644D2-AE35-3590-8C30-467166FBB4D7
+  Functions: 1245
+  Symbols:   3572
   CStrings:  0
 
Symbols:
+ -[DOCSmartFolderDatabase _acquireBackgroundAssertionWithReason:]
+ -[DOCSmartFolderDatabase _acquireBackgroundAssertionWithReason:].cold.1
+ -[DOCSmartFolderDatabase _relinquishBackgroundAssertionWithReason:]
+ -[DOCSmartFolderDatabase batchingAssertion]
+ -[DOCSmartFolderDatabase openAssertion]
+ -[DOCSmartFolderDatabase setBatchingAssertion:]
+ -[DOCSmartFolderDatabase setOpenAssertion:]
+ GCC_except_table105
+ GCC_except_table106
+ GCC_except_table115
+ GCC_except_table117
+ GCC_except_table135
+ GCC_except_table147
+ GCC_except_table156
+ GCC_except_table163
+ GCC_except_table164
+ GCC_except_table165
+ GCC_except_table172
+ GCC_except_table197
+ GCC_except_table210
+ GCC_except_table213
+ GCC_except_table310
+ GCC_except_table37
+ GCC_except_table63
+ GCC_except_table64
+ GCC_except_table76
+ GCC_except_table78
+ GCC_except_table92
+ OBJC_IVAR_$_DOCSmartFolderDatabase._batchingAssertion
+ OBJC_IVAR_$_DOCSmartFolderDatabase._openAssertion
+ __48-[DOCSmartFolderDatabase _setUpDatabaseWatcher:]_block_invoke.184
+ __48-[DOCSmartFolderDatabase _setUpDatabaseWatcher:]_block_invoke.184.cold.1
+ __48-[DOCSmartFolderDatabase _setUpDatabaseWatcher:]_block_invoke.185
+ __48-[DOCSmartFolderDatabase _setUpDatabaseWatcher:]_block_invoke.185.cold.1
+ __48-[DOCSmartFolderDatabase _setUpDatabaseWatcher:]_block_invoke.186
+ __57-[DOCSmartFolderDatabase _openConnectionToDatabaseAtURL:]_block_invoke.171
+ __57-[DOCSmartFolderDatabase _openConnectionToDatabaseAtURL:]_block_invoke.171.cold.1
+ __61-[DOCSmartFolderDatabase _createDatabaseIfNeededAtURL:error:]_block_invoke.179
+ __79-[UIDocumentBrowserViewController _core_didRequestDocumentCreationWithHandler:]_block_invoke.245
+ __79-[UIDocumentBrowserViewController _core_didRequestDocumentCreationWithHandler:]_block_invoke.246
+ __79-[UIDocumentBrowserViewController _doc_performRemoteUpdateAppearanceForReason:]_block_invoke.111
+ __79-[UIDocumentBrowserViewController _doc_performRemoteUpdateAppearanceForReason:]_block_invoke_2.112
+ __81-[UIDocumentBrowserViewController dismissAllPresentedViewControllers:completion:]_block_invoke.123
+ __84-[UIDocumentBrowserViewController _requestAnimationInfoForDocumentAtURL:completion:]_block_invoke.82
+ __84-[UIDocumentBrowserViewController _requestAnimationInfoForDocumentAtURL:completion:]_block_invoke_7.cold.1
+ __86-[UIDocumentBrowserViewController viewWillTransitionToSize:withTransitionCoordinator:]_block_invoke.145
+ __86-[UIDocumentBrowserViewController viewWillTransitionToSize:withTransitionCoordinator:]_block_invoke_2.146
+ __88-[UIDocumentBrowserViewController remoteViewControllerDidTerminateViewServiceWithError:]_block_invoke.150
+ __89-[UIDocumentBrowserViewController _iOS_didImportDocumentAtURL:toDestinationItemBookmark:]_block_invoke.247
+ __92-[UIDocumentBrowserViewController _importDocumentAtURL:neighbourURL:mode:completionHandler:]_block_invoke.127
+ __92-[UIDocumentBrowserViewController _importDocumentAtURL:neighbourURL:mode:completionHandler:]_block_invoke.131
+ __92-[UIDocumentBrowserViewController _importDocumentAtURL:neighbourURL:mode:completionHandler:]_block_invoke_2.130.cold.1
+ __92-[UIDocumentBrowserViewController _importDocumentAtURL:neighbourURL:mode:completionHandler:]_block_invoke_2.132
+ __92-[UIDocumentBrowserViewController _importDocumentAtURL:neighbourURL:mode:completionHandler:]_block_invoke_3.133
+ ___81-[UIDocumentBrowserViewController dismissAllPresentedViewControllers:completion:]_block_invoke_3
+ ___81-[UIDocumentBrowserViewController dismissAllPresentedViewControllers:completion:]_block_invoke_4
+ ___84-[UIDocumentBrowserViewController _requestAnimationInfoForDocumentAtURL:completion:]_block_invoke_6
+ ___84-[UIDocumentBrowserViewController _requestAnimationInfoForDocumentAtURL:completion:]_block_invoke_7
+ ___block_descriptor_48_e8_32bs40r_e17_v16?0"NSError"8lr40l8s32l8
+ ___block_descriptor_48_e8_32bs40r_e27_v16?0"DOCAnimatableInfo"8lr40l8s32l8
+ ___block_descriptor_48_e8_32bs40r_e5_v8?0lr40l8s32l8
+ ___block_descriptor_56_e8_32s40bs48r_e5_v8?0lr48l8s40l8s32l8
+ __block_literal_global.126
+ __block_literal_global.157
+ __block_literal_global.188
+ __block_literal_global.263
+ __block_literal_global.268
+ __block_literal_global.761
+ _objc_msgSend$_acquireBackgroundAssertionWithReason:
+ _objc_msgSend$_relinquishBackgroundAssertionWithReason:
+ _objc_msgSend$batchingAssertion
+ _objc_msgSend$isValid
+ _objc_msgSend$openAssertion
+ _objc_msgSend$setBatchingAssertion:
+ _objc_msgSend$setOpenAssertion:
- -[DOCSmartFolderDatabase processAssertion]
- -[DOCSmartFolderDatabase setProcessAssertion:]
- GCC_except_table100
- GCC_except_table109
- GCC_except_table111
- GCC_except_table129
- GCC_except_table141
- GCC_except_table150
- GCC_except_table157
- GCC_except_table158
- GCC_except_table159
- GCC_except_table166
- GCC_except_table191
- GCC_except_table204
- GCC_except_table207
- GCC_except_table304
- GCC_except_table57
- GCC_except_table61
- GCC_except_table73
- GCC_except_table86
- GCC_except_table99
- OBJC_IVAR_$_DOCSmartFolderDatabase._processAssertion
- __48-[DOCSmartFolderDatabase _setUpDatabaseWatcher:]_block_invoke.180
- __48-[DOCSmartFolderDatabase _setUpDatabaseWatcher:]_block_invoke.180.cold.1
- __48-[DOCSmartFolderDatabase _setUpDatabaseWatcher:]_block_invoke.181
- __48-[DOCSmartFolderDatabase _setUpDatabaseWatcher:]_block_invoke.181.cold.1
- __48-[DOCSmartFolderDatabase _setUpDatabaseWatcher:]_block_invoke.182
- __48-[DOCSmartFolderDatabase _setUpDatabaseWatcher:]_block_invoke.cold.3
- __57-[DOCSmartFolderDatabase _openConnectionToDatabaseAtURL:]_block_invoke.cold.1
- __61-[DOCSmartFolderDatabase _createDatabaseIfNeededAtURL:error:]_block_invoke.162
- __79-[UIDocumentBrowserViewController _core_didRequestDocumentCreationWithHandler:]_block_invoke.243
- __79-[UIDocumentBrowserViewController _core_didRequestDocumentCreationWithHandler:]_block_invoke.244
- __79-[UIDocumentBrowserViewController _doc_performRemoteUpdateAppearanceForReason:]_block_invoke.109
- __79-[UIDocumentBrowserViewController _doc_performRemoteUpdateAppearanceForReason:]_block_invoke_2.110
- __86-[UIDocumentBrowserViewController viewWillTransitionToSize:withTransitionCoordinator:]_block_invoke.143
- __86-[UIDocumentBrowserViewController viewWillTransitionToSize:withTransitionCoordinator:]_block_invoke_2.144
- __88-[UIDocumentBrowserViewController remoteViewControllerDidTerminateViewServiceWithError:]_block_invoke.148
- __89-[UIDocumentBrowserViewController _iOS_didImportDocumentAtURL:toDestinationItemBookmark:]_block_invoke.245
- __92-[UIDocumentBrowserViewController _importDocumentAtURL:neighbourURL:mode:completionHandler:]_block_invoke.124
- __92-[UIDocumentBrowserViewController _importDocumentAtURL:neighbourURL:mode:completionHandler:]_block_invoke.128
- __92-[UIDocumentBrowserViewController _importDocumentAtURL:neighbourURL:mode:completionHandler:]_block_invoke_2.127
- __92-[UIDocumentBrowserViewController _importDocumentAtURL:neighbourURL:mode:completionHandler:]_block_invoke_2.127.cold.1
- __92-[UIDocumentBrowserViewController _importDocumentAtURL:neighbourURL:mode:completionHandler:]_block_invoke_3.131
- __block_literal_global.123
- __block_literal_global.155
- __block_literal_global.186
- __block_literal_global.261
- __block_literal_global.266
- __block_literal_global.759
- _objc_msgSend$processAssertion
- _objc_msgSend$setProcessAssertion:

```

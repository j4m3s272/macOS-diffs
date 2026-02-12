## Synapse

> `/System/Library/PrivateFrameworks/Synapse.framework/Versions/A/Synapse`

```diff

-144.0.0.0.0
-  __TEXT.__text: 0x3dea8
+147.0.0.0.0
+  __TEXT.__text: 0x3de2c
   __TEXT.__auth_stubs: 0x590
   __TEXT.__objc_methlist: 0x3154
-  __TEXT.__const: 0x168
-  __TEXT.__gcc_except_tab: 0xb90
-  __TEXT.__cstring: 0x2c5e
-  __TEXT.__oslogstring: 0x44df
+  __TEXT.__const: 0x160
+  __TEXT.__gcc_except_tab: 0xba0
+  __TEXT.__cstring: 0x2d17
+  __TEXT.__oslogstring: 0x44c3
   __TEXT.__ustring: 0x16e
-  __TEXT.__dlopen_cstrs: 0x3bc
-  __TEXT.__unwind_info: 0x1198
+  __TEXT.__dlopen_cstrs: 0x412
+  __TEXT.__unwind_info: 0x1190
   __TEXT.__objc_classname: 0xac2
   __TEXT.__objc_methname: 0x81eb
   __TEXT.__objc_methtype: 0x130c
   __TEXT.__objc_stubs: 0x5ca0
   __DATA_CONST.__got: 0x350
-  __DATA_CONST.__const: 0x450
+  __DATA_CONST.__const: 0x468
   __DATA_CONST.__objc_classlist: 0x218
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0xe8

   __DATA_CONST.__objc_superrefs: 0x168
   __DATA_CONST.__objc_arraydata: 0x40
   __AUTH_CONST.__auth_got: 0x2d8
-  __AUTH_CONST.__const: 0x1650
-  __AUTH_CONST.__cfstring: 0x23c0
+  __AUTH_CONST.__const: 0x1670
+  __AUTH_CONST.__cfstring: 0x2400
   __AUTH_CONST.__objc_const: 0xc4a8
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH.__objc_data: 0x1e0
   __DATA.__objc_ivar: 0x2b0
   __DATA.__data: 0xaf0
-  __DATA.__bss: 0xe9
+  __DATA.__bss: 0x109
   __DATA_DIRTY.__objc_data: 0x1310
   __DATA_DIRTY.__data: 0x1
   __DATA_DIRTY.__bss: 0x150

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 313EEE26-E230-372E-AC01-FFF102F25A49
-  Functions: 1489
-  Symbols:   3876
+  UUID: A57EB87F-0E0B-3D9B-94D6-60AFD194984A
+  Functions: 1471
+  Symbols:   3858
   CStrings:  0
 
Symbols:
+ +[SYFileExtendedAttributes fetchPrivateAttributesForFileURL:completion:].cold.1
+ MobileKeyBagLibraryCore.frameworkLibrary
+ SYIsDeviceLocked.cold.1
+ SYIsReturnToSenderAllowed.cold.1
+ SYIsReturnToSenderAllowed.disabledBundleIds
+ SYIsReturnToSenderAllowed.onceToken
+ _SYIsDeviceLocked
+ _SYIsReturnToSenderAllowed
+ _SYPathIsInUserLibrarySubdirectory
+ __54-[SYActivityObserver registerForAppStateNotifications]_block_invoke.35
+ __71+[SYFileExtendedAttributes setPrivateAttributes:forFileURL:completion:]_block_invoke.cold.1
+ __78-[SYActivityObserver q_processActiveUserActivity:identifier:linkable:context:]_block_invoke.29
+ ___MobileKeyBagLibraryCore_block_invoke
+ ___SYIsReturnToSenderAllowed_block_invoke
+ ___getMKBGetDeviceLockStateSymbolLoc_block_invoke
+ __block_literal_global.78
+ __block_literal_global.80
+ __block_literal_global.85
+ __getMKBGetDeviceLockStateSymbolLoc_block_invoke.cold.1
+ _audit_stringMobileKeyBag
+ getMKBGetDeviceLockStateSymbolLoc.ptr
- +[SYDocumentAttributes(Writing) _removeDocumentAttributesForFileAtURL:keepDocumentRelatedUniqueIdentifierKey:error:].cold.1
- +[SYDocumentAttributesFetchRequest _buildResultWithMatches:].cold.1
- +[SYDocumentWorkflowsContentType isImageContentType:].cold.1
- +[SYFormFillingDocumentAttributes formFillingDocumentAttributesForFileAtURL:completion:].cold.2
- +[SYFormFillingDocumentAttributes formFillingDocumentAttributesForFileAtURL:error:].cold.1
- +[SYFormFillingDocumentAttributes removeFormFillingDocumentAttributesForFileAtURL:error:].cold.1
- -[SYDocumentSender formattedNameWithStyle:].cold.1
- -[SYDocumentSender formattedNameWithStyle:].cold.2
- -[SYDocumentSenderAvatar _renderAvatarImageForContact:renderer:renderingScope:].cold.1
- -[SYDocumentSenderAvatar _renderAvatarImageForContact:renderer:renderingScope:].cold.2
- -[SYDocumentSenderAvatar _renderAvatarImageWithRenderer:renderingScope:].cold.1
- -[SYDocumentWorkflowsClient canPerformRequest:completion:].cold.1
- -[SYDocumentWorkflowsClient canPerformRequest:completion:].cold.2
- -[SYDocumentWorkflowsClient canPerformRequest:completion:].cold.3
- -[SYDocumentWorkflowsClient fetchAttributesForDocumentsWithIndexKeys:completion:].cold.1
- -[SYDocumentWorkflowsClient fetchAttributesForDocumentsWithIndexKeys:completion:].cold.2
- -[SYDocumentWorkflowsCoreDataStore fetchUserActivityWithRelatedUniqueIdentifier:error:].cold.1
- -[SYReturnToDocumentRequest verifyParameters].cold.1
- _SYPathIsInMailDownloadsDir
- __54-[SYActivityObserver registerForAppStateNotifications]_block_invoke.34
- __60-[SYDocumentWorkflowsClient _dispatchRequestWithCompletion:]_block_invoke.cold.1
- __78-[SYActivityObserver q_processActiveUserActivity:identifier:linkable:context:]_block_invoke.28
- __80+[SYDocumentAttributes(Reading) fetchDocumentAttributesForFileAtURL:completion:]_block_invoke.3.cold.1
- __80+[SYDocumentAttributes(Reading) fetchDocumentAttributesForFileAtURL:completion:]_block_invoke.3.cold.2
- __80+[SYDocumentAttributes(Reading) fetchDocumentAttributesForFileAtURL:completion:]_block_invoke.3.cold.3
- __80+[SYDocumentAttributes(Reading) fetchDocumentAttributesForFileAtURL:completion:]_block_invoke.3.cold.4
- __80+[SYDocumentAttributes(Reading) fetchDocumentAttributesForFileAtURL:completion:]_block_invoke.3.cold.5
- __block_literal_global.74
- __block_literal_global.79

```

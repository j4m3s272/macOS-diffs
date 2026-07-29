## CoreFoundation

> `/System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation`

```diff

-4302.0.0.0.0
-  __TEXT.__text: 0x1fe3bc
-  __TEXT.__auth_stubs: 0x33c0
+4424.1.402.0.0
+  __TEXT.__text: 0x1f95e4
+  __TEXT.__auth_stubs: 0x33a0
   __TEXT.__init_offsets: 0x4
-  __TEXT.__objc_methlist: 0x836c
-  __TEXT.__const: 0x1a1a84
-  __TEXT.__oslogstring: 0xac71
-  __TEXT.__cstring: 0xbccb5
-  __TEXT.__gcc_except_tab: 0x5118
+  __TEXT.__objc_methlist: 0x838c
+  __TEXT.__const: 0x1a8414
+  __TEXT.__oslogstring: 0xae7a
+  __TEXT.__cstring: 0xbcd72
+  __TEXT.__gcc_except_tab: 0x50a0
   __TEXT.__ustring: 0x1440
   __TEXT.__dlopen_cstrs: 0xcc
   __TEXT.__dof_NSAppNap: 0x4cf
   __TEXT.__dof_CFRunLoop: 0x964
   __TEXT.__dof_Cocoa_Aut: 0x486
-  __TEXT.__unwind_info: 0x67b8
+  __TEXT.__unwind_info: 0x6920
   __TEXT.__eh_frame: 0x560
   __TEXT.__objc_classname: 0xc18
-  __TEXT.__objc_methname: 0x9efc
-  __TEXT.__objc_methtype: 0xb4263
-  __TEXT.__objc_stubs: 0x79c0
+  __TEXT.__objc_methname: 0x9f33
+  __TEXT.__objc_methtype: 0xc6c13
+  __TEXT.__objc_stubs: 0x7a00
   __DATA_CONST.__got: 0x518
-  __DATA_CONST.__const: 0x360fd8
+  __DATA_CONST.__const: 0x3ac9b0
   __DATA_CONST.__objc_classlist: 0x4c0
   __DATA_CONST.__objc_nlclslist: 0x58
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_nlcatlist: 0x8
   __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2d78
+  __DATA_CONST.__objc_selrefs: 0x2d88
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x330
   __DATA_CONST.__objc_arraydata: 0x5730
-  __AUTH_CONST.__auth_got: 0x19f8
-  __AUTH_CONST.__auth_ptr: 0x268
+  __AUTH_CONST.__auth_got: 0x19e8
+  __AUTH_CONST.__auth_ptr: 0x260
   __AUTH_CONST.__const: 0x92e8
-  __AUTH_CONST.__cfstring: 0xd9f00
+  __AUTH_CONST.__cfstring: 0xd9f60
   __AUTH_CONST.__objc_const: 0xb0b8
   __AUTH_CONST.__const_cfobj2: 0x40
   __AUTH_CONST.__objc_dictobj: 0x2620

   __DATA.__cf_except_bt: 0x2000
   __DATA.__cf_except_pack: 0x410
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0xdb0
+  __DATA.__bss: 0xdb8
   __DATA.__common: 0xc0
   __DATA_DIRTY.__objc_data: 0x22b0
   __DATA_DIRTY.__data: 0x190
-  __DATA_DIRTY.__bss: 0x1020
+  __DATA_DIRTY.__bss: 0xfe8
   __DATA_DIRTY.__common: 0x3d8
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/PrivateFrameworks/CoreServicesInternal.framework/Versions/A/CoreServicesInternal

   - /usr/lib/libicucore.A.dylib
   - /usr/lib/liboah.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 02762698-9950-3C66-8116-A3A565972A49
-  Functions: 9132
-  Symbols:   16380
+  UUID: 04941709-2330-3BF8-9213-6D33964DB448
+  Functions: 9351
+  Symbols:   16580
   CStrings:  0
 
Symbols:
+ -[NSConstantData _bridgingCopy:length:]
+ -[NSIndirectTaggedPointerString _fastUTF8StringContents:utf8Length:]
+ -[_CFPasteboardStore handleGetPasteSource:]
+ -[__NSCFData _bridgingCopy:length:]
+ -[__NSCFString _fastUTF8StringContents:utf8Length:]
+ CFAbsoluteTimeGetDayOfYear.cold.1
+ CFAbsoluteTimeGetWeekOfYear.cold.1
+ CFRelease.cold.2
+ CFRetain.cold.2
+ CFURLCopyParameterString.onceToken.35
+ GCC_except_table140
+ GCC_except_table163
+ GCC_except_table168
+ GCC_except_table169
+ GCC_except_table178
+ GCC_except_table184
+ GCC_except_table187
+ GCC_except_table203
+ GCC_except_table221
+ GCC_except_table223
+ GCC_except_table230
+ GCC_except_table248
+ GCC_except_table277
+ GCC_except_table306
+ GCC_except_table317
+ _CFBundleCreate.cold.11
+ _CFBundleInitPlugIn.cold.3
+ _CFBundleInitPlugIn.cold.4
+ _CFBundleInitPlugIn.cold.5
+ _CFBundleInitPlugIn.cold.6
+ _CFPasteboardCopySourceSigningIdentifier
+ _CFPlugInHandleDynamicRegistration.cold.1
+ _CFStrIsUnicode
+ _CFURLCreateWithFileSystemPath.cold.6
+ _CFURLCreateWithFileSystemRepresentation.cold.4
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
+ __107-[_CFPasteboardStore requestDataForGeneration:itemIdentifier:flavor:inResponseToMessage:completionHandler:]_block_invoke.125
+ __107-[_CFPasteboardStore requestDataForGeneration:itemIdentifier:flavor:inResponseToMessage:completionHandler:]_block_invoke.126
+ __118-[_CFPasteboardStore _onqueue_handleNewRegularEntries:forMessage:withSourceAuditToken:shouldInvalidateClientMetadata:]_block_invoke.111
+ __28-[CFPDSource acceptMessage:]_block_invoke.139
+ __28-[CFPDSource acceptMessage:]_block_invoke.cold.1
+ __40-[_CFPasteboardStore handleRequestData:]_block_invoke.136
+ __41-[_CFPasteboardStore handleSetDataFlags:]_block_invoke.118
+ __43-[_CFPasteboardStore handleGetPasteSource:]_block_invoke.cold.1
+ __44-[CFPDObserverOnlyTombstone notifyObservers]_block_invoke.325
+ __44-[CFPDObserverOnlyTombstone notifyObservers]_block_invoke.328
+ __44-[_CFPasteboardStore handleResolvePromises:]_block_invoke.137
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.458
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.458.cold.1
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.458.cold.2
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.458.cold.3
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.458.cold.4
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.458.cold.5
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.458.cold.6
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.458.cold.7
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.458.cold.8
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.458.cold.9
+ __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.407
+ __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.407.cold.1
+ __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.407.cold.2
+ __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.407.cold.3
+ __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.407.cold.4
+ __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.407.cold.5
+ __56-[_CFGeneralPasteboardStore _notifyBiomeOfChangeOnQueue]_block_invoke.310
+ __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke.100
+ __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke.100.cold.1
+ __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke.100.cold.2
+ __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke.100.cold.3
+ __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke.81
+ __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke.83
+ __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke.90
+ __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke_2.104
+ __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke_2.91
+ __59-[_CFGeneralPasteboardStore handleVerificationTokenCreate:]_block_invoke.319
+ __62-[CFPDObserverOnlyTombstone removeObservingConnection:daemon:]_block_invoke.292
+ __64-[_CFRemotePasteboardCache prepareDataForItemIdentifier:flavor:]_block_invoke.482
+ __65-[_CFGeneralPasteboardStore validatePasteRequest:withCompletion:]_block_invoke.326
+ __66-[CFPDObserverOnlyTombstone transferObservingConnectionsToSource:]_block_invoke.300
+ __66-[CFPDObserverOnlyTombstone transferObservingConnectionsToSource:]_block_invoke.301
+ __66-[_CFGeneralPasteboardStore getUserApproval:inApp:withCompletion:]_block_invoke.394
+ __66-[_CFGeneralPasteboardStore getUserApproval:inApp:withCompletion:]_block_invoke_2.395
+ __67-[_CFGeneralPasteboardStore notifyRemoteGenerationBecameAvailable:]_block_invoke.342
+ __69-[_CFGeneralPasteboardStore _onqueue_validateToken:forRequestingApp:]_block_invoke.332
+ __70-[_CFGeneralPasteboardStore _showCurrentApprovalDialogAndWaitForReply]_block_invoke.398
+ __79-[_CFPasteboardEntry(CFRemotePasteboardSupport) promiseDataWithFetchOperation:]_block_invoke.502
+ __88-[_CFPasteboardStore flushOwnerChangesIfNecessaryInResponseToMessage:completionHandler:]_block_invoke.157
+ __94-[_CFPasteboardEntry resolvePromisedDataWithCompletionQueue:isLocalPromise:completionHandler:]_block_invoke.333
+ __94-[_CFPasteboardEntry resolvePromisedDataWithCompletionQueue:isLocalPromise:completionHandler:]_block_invoke_2.335
+ __Block_byref_object_copy_.389
+ __Block_byref_object_copy_.666
+ __Block_byref_object_dispose_.390
+ __Block_byref_object_dispose_.667
+ __CFBundlesHaveEquivalentURL
+ __CFGetConverter.cold.1
+ __CFRunLoopCreate.cold.1
+ __CFStringCreateWithNullTerminatedBytesNoCopy
+ __CFStringEncodingGetExternalConverter.mappingTable
+ __CFStringEncodingGetExternalConverter.mappingTableLock
+ __CFStringGetUTF8PtrWithOptions
+ __CFURLCopyParameterString_block_invoke.34
+ __CFURLCopyParameterString_block_invoke.34.cold.1
+ __CFURLCopyParameterString_block_invoke.36
+ __CFURLCopyParameterString_block_invoke.36.cold.1
+ __CF_IS_OBJC.cold.1
+ ___43-[_CFPasteboardStore handleGetPasteSource:]_block_invoke
+ ___CFPasteboardCopySourceSigningIdentifier_block_invoke
+ ___CFPasteboardDetect_block_invoke.600
+ ___CFPasteboardDetect_block_invoke.600.cold.1
+ ___CFPasteboardHandleFlushMessage_block_invoke.649
+ ___CFPasteboardHandleFlushMessage_block_invoke.649.cold.1
+ ___CFPasteboardHandleFlushMessage_block_invoke.650
+ ___CFPasteboardHandleFlushMessage_block_invoke.650.cold.1
+ ___CFPasteboardHandleFulfillMessage_block_invoke.668
+ ___CFPasteboardHandleInvalidatedDaemonConnection_block_invoke.638
+ ___CFURLCreateStringByReplacingPercentEscapes_block_invoke
+ ___CF_IS_OBJC
+ ____CFPasteboardHandleShowApprovalDialogMessage_block_invoke.685
+ ____CFPasteboardHandleShowApprovalDialogMessage_block_invoke.686
+ ____CFPasteboardHandleShowApprovalDialogMessage_block_invoke.686.cold.1
+ ____CFPasteboardHandleShowApprovalDialogMessage_block_invoke.686.cold.2
+ ___block_descriptor_64_e8_32o40o48o_e5_v8?0l
+ ___extractCFPDBits_block_invoke.407
+ ___onqueue_CFPasteboardFlushLocalEntriesIfNecessary_block_invoke.584
+ ___onqueue_CFPasteboardMarkLocalChange_block_invoke.588
+ ___onqueue_CFPasteboardRequestDataFromDaemon_block_invoke.715
+ ___onqueue_CFPasteboardRequestDataFromDaemon_block_invoke.715.cold.1
+ ___onqueue_CFPasteboardRequestDataFromDaemon_block_invoke.715.cold.2
+ ___rootLength
+ __block_descriptor_tmp.10
+ __block_descriptor_tmp.266
+ __block_descriptor_tmp.268
+ __block_literal_global.12
+ __block_literal_global.16
+ __block_literal_global.171
+ __block_literal_global.176
+ __block_literal_global.192
+ __block_literal_global.201
+ __block_literal_global.204
+ __block_literal_global.211
+ __block_literal_global.215
+ __block_literal_global.233
+ __block_literal_global.234
+ __block_literal_global.237
+ __block_literal_global.24
+ __block_literal_global.249
+ __block_literal_global.282
+ __block_literal_global.286
+ __block_literal_global.289
+ __block_literal_global.300
+ __block_literal_global.302
+ __block_literal_global.334
+ __block_literal_global.398
+ __block_literal_global.421
+ __block_literal_global.428
+ __block_literal_global.437
+ __block_literal_global.443
+ __block_literal_global.449
+ __block_literal_global.452
+ __block_literal_global.538
+ __block_literal_global.551
+ __block_literal_global.553
+ __block_literal_global.564
+ __block_literal_global.567
+ __block_literal_global.583
+ __block_literal_global.606
+ __block_literal_global.620
+ __block_literal_global.643
+ __block_literal_global.653
+ __block_literal_global.657
+ __block_literal_global.677
+ __block_literal_global.682
+ __block_literal_global.693
+ __block_literal_global.695
+ __block_literal_global.701
+ __block_literal_global.712
+ __block_literal_global.716
+ __block_literal_global.735
+ __block_literal_global.739
+ __block_literal_global.8
+ __notifyFunc_block_invoke.424
+ _handle_get_paste_source
+ _objc_msgSend$_fastUTF8StringContents:utf8Length:
+ _objc_msgSend$handleGetPasteSource:
- -[CFPDSource acceptMessage:].cold.8
- -[NSConstantData _providesConcreteBacking]
- -[__NSCFAttributedString addAttribute:value:range:].cold.1
- -[__NSCFData _providesConcreteBacking]
- CFURLCopyParameterString.onceToken.34
- CF_IS_OBJC.cold.1
- GCC_except_table146
- GCC_except_table149
- GCC_except_table165
- GCC_except_table170
- GCC_except_table180
- GCC_except_table182
- GCC_except_table185
- GCC_except_table201
- GCC_except_table219
- GCC_except_table226
- GCC_except_table246
- GCC_except_table273
- GCC_except_table274
- GCC_except_table303
- GCC_except_table304
- GCC_except_table308
- GCC_except_table315
- GCC_except_table61
- _CFStringEncodingRegisterFallbackProcedures
- _CF_IS_OBJC
- __107-[_CFPasteboardStore requestDataForGeneration:itemIdentifier:flavor:inResponseToMessage:completionHandler:]_block_invoke.122
- __107-[_CFPasteboardStore requestDataForGeneration:itemIdentifier:flavor:inResponseToMessage:completionHandler:]_block_invoke.123
- __118-[_CFPasteboardStore _onqueue_handleNewRegularEntries:forMessage:withSourceAuditToken:shouldInvalidateClientMetadata:]_block_invoke.108
- __28-[CFPDSource acceptMessage:]_block_invoke.148
- __28-[CFPDSource acceptMessage:]_block_invoke.148.cold.1
- __28-[CFPDSource acceptMessage:]_block_invoke.151
- __40-[_CFPasteboardStore handleRequestData:]_block_invoke.130
- __41-[_CFPasteboardStore handleSetDataFlags:]_block_invoke.115
- __44-[CFPDObserverOnlyTombstone notifyObservers]_block_invoke.337
- __44-[CFPDObserverOnlyTombstone notifyObservers]_block_invoke.340
- __44-[_CFPasteboardStore handleResolvePromises:]_block_invoke.134
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.1
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.2
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.3
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.4
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.5
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.6
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.7
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.8
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.9
- __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.403
- __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.403.cold.1
- __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.403.cold.2
- __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.403.cold.3
- __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.403.cold.4
- __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.403.cold.5
- __56-[_CFGeneralPasteboardStore _notifyBiomeOfChangeOnQueue]_block_invoke.306
- __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke.77
- __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke.78
- __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke.87
- __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke.97
- __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke.97.cold.1
- __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke.97.cold.2
- __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke.97.cold.3
- __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke_2.101
- __57-[_CFPasteboardStore _handleDetectionOfType:withMessage:]_block_invoke_2.88
- __59-[_CFGeneralPasteboardStore handleVerificationTokenCreate:]_block_invoke.315
- __62-[CFPDObserverOnlyTombstone removeObservingConnection:daemon:]_block_invoke.304
- __64-[_CFRemotePasteboardCache prepareDataForItemIdentifier:flavor:]_block_invoke.478
- __65-[_CFGeneralPasteboardStore validatePasteRequest:withCompletion:]_block_invoke.322
- __66-[CFPDObserverOnlyTombstone transferObservingConnectionsToSource:]_block_invoke.312
- __66-[CFPDObserverOnlyTombstone transferObservingConnectionsToSource:]_block_invoke.313
- __66-[_CFGeneralPasteboardStore getUserApproval:inApp:withCompletion:]_block_invoke.390
- __66-[_CFGeneralPasteboardStore getUserApproval:inApp:withCompletion:]_block_invoke_2.391
- __67-[_CFGeneralPasteboardStore notifyRemoteGenerationBecameAvailable:]_block_invoke.338
- __69-[_CFGeneralPasteboardStore _onqueue_validateToken:forRequestingApp:]_block_invoke.328
- __70-[_CFGeneralPasteboardStore _showCurrentApprovalDialogAndWaitForReply]_block_invoke.394
- __79-[_CFPasteboardEntry(CFRemotePasteboardSupport) promiseDataWithFetchOperation:]_block_invoke.498
- __88-[_CFPasteboardStore flushOwnerChangesIfNecessaryInResponseToMessage:completionHandler:]_block_invoke.151
- __94-[_CFPasteboardEntry resolvePromisedDataWithCompletionQueue:isLocalPromise:completionHandler:]_block_invoke.329
- __94-[_CFPasteboardEntry resolvePromisedDataWithCompletionQueue:isLocalPromise:completionHandler:]_block_invoke_2.331
- __Block_byref_object_copy_.401
- __Block_byref_object_copy_.662
- __Block_byref_object_dispose_.402
- __Block_byref_object_dispose_.663
- __CFEncodingConverterFromDefinition._allocatedEntries
- __CFEncodingConverterFromDefinition._currentIndex
- __CFGetConverter.commonConverters
- __CFGetConverter.lock
- __CFGetConverter.mappingTable
- __CFHyphenationRangeOfCharactersExcludingContraction.singleCharacterPrefixes
- __CFURLCopyParameterString_block_invoke.33
- __CFURLCopyParameterString_block_invoke.33.cold.1
- __CFURLCopyParameterString_block_invoke.35
- __CFURLCopyParameterString_block_invoke.35.cold.1
- ___CFPasteboardDetect_block_invoke.592
- ___CFPasteboardDetect_block_invoke.592.cold.1
- ___CFPasteboardHandleFlushMessage_block_invoke.642
- ___CFPasteboardHandleFlushMessage_block_invoke.645
- ___CFPasteboardHandleFlushMessage_block_invoke.645.cold.1
- ___CFPasteboardHandleFlushMessage_block_invoke.646.cold.1
- ___CFPasteboardHandleFulfillMessage_block_invoke.664
- ___CFPasteboardHandleInvalidatedDaemonConnection_block_invoke.634
- ____CFPasteboardHandleShowApprovalDialogMessage_block_invoke.681
- ____CFPasteboardHandleShowApprovalDialogMessage_block_invoke.682
- ____CFPasteboardHandleShowApprovalDialogMessage_block_invoke.682.cold.1
- ____CFPasteboardHandleShowApprovalDialogMessage_block_invoke.682.cold.2
- ___block_descriptor_48_e8_32o40r_e29_v64?0i8*12*20*28*36*44*52B60l
- ___extractCFPDBits_block_invoke.444
- ___onqueue_CFPasteboardFlushLocalEntriesIfNecessary_block_invoke.580
- ___onqueue_CFPasteboardMarkLocalChange_block_invoke.584
- ___onqueue_CFPasteboardRequestDataFromDaemon_block_invoke.711
- ___onqueue_CFPasteboardRequestDataFromDaemon_block_invoke.711.cold.1
- ___onqueue_CFPasteboardRequestDataFromDaemon_block_invoke.711.cold.2
- __block_descriptor_tmp.263
- __block_descriptor_tmp.265
- __block_literal_global.10
- __block_literal_global.168
- __block_literal_global.181
- __block_literal_global.197
- __block_literal_global.203
- __block_literal_global.213
- __block_literal_global.238
- __block_literal_global.241
- __block_literal_global.254
- __block_literal_global.285
- __block_literal_global.298
- __block_literal_global.301
- __block_literal_global.330
- __block_literal_global.410
- __block_literal_global.419
- __block_literal_global.426
- __block_literal_global.435
- __block_literal_global.453
- __block_literal_global.459
- __block_literal_global.472
- __block_literal_global.534
- __block_literal_global.543
- __block_literal_global.549
- __block_literal_global.560
- __block_literal_global.563
- __block_literal_global.579
- __block_literal_global.602
- __block_literal_global.616
- __block_literal_global.631
- __block_literal_global.637
- __block_literal_global.639
- __block_literal_global.649
- __block_literal_global.669
- __block_literal_global.674
- __block_literal_global.685
- __block_literal_global.687
- __block_literal_global.689
- __block_literal_global.704
- __block_literal_global.708
- __block_literal_global.727
- __block_literal_global.731
- __cbRead.cold.3
- __cbWrite.cold.3
- __notifyFunc_block_invoke.422
- _readdir_r
- _sandboxNoteLock
- _sandbox_note
- _traverseFromMapCursorMappedLevel

```

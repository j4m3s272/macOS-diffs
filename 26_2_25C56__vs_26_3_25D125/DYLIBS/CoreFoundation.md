## CoreFoundation

> `/System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation`

```diff

-4201.0.0.0.0
-  __TEXT.__text: 0x1fdf34
-  __TEXT.__auth_stubs: 0x33b0
+4302.0.0.0.0
+  __TEXT.__text: 0x1fe3bc
+  __TEXT.__auth_stubs: 0x33c0
   __TEXT.__init_offsets: 0x4
-  __TEXT.__objc_methlist: 0x833c
+  __TEXT.__objc_methlist: 0x836c
   __TEXT.__const: 0x1a1a84
   __TEXT.__oslogstring: 0xac71
-  __TEXT.__cstring: 0xbcc57
-  __TEXT.__gcc_except_tab: 0x5114
+  __TEXT.__cstring: 0xbccb5
+  __TEXT.__gcc_except_tab: 0x5118
   __TEXT.__ustring: 0x1440
   __TEXT.__dlopen_cstrs: 0xcc
   __TEXT.__dof_NSAppNap: 0x4cf
   __TEXT.__dof_CFRunLoop: 0x964
   __TEXT.__dof_Cocoa_Aut: 0x486
-  __TEXT.__unwind_info: 0x67a8
+  __TEXT.__unwind_info: 0x67b8
   __TEXT.__eh_frame: 0x560
   __TEXT.__objc_classname: 0xc18
-  __TEXT.__objc_methname: 0x9e49
-  __TEXT.__objc_methtype: 0xb423c
-  __TEXT.__objc_stubs: 0x7940
+  __TEXT.__objc_methname: 0x9efc
+  __TEXT.__objc_methtype: 0xb4263
+  __TEXT.__objc_stubs: 0x79c0
   __DATA_CONST.__got: 0x518
   __DATA_CONST.__const: 0x360fd8
   __DATA_CONST.__objc_classlist: 0x4c0

   __DATA_CONST.__objc_nlcatlist: 0x8
   __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2d58
+  __DATA_CONST.__objc_selrefs: 0x2d78
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x330
   __DATA_CONST.__objc_arraydata: 0x5730
-  __AUTH_CONST.__auth_got: 0x19f0
+  __AUTH_CONST.__auth_got: 0x19f8
   __AUTH_CONST.__auth_ptr: 0x268
-  __AUTH_CONST.__const: 0x92c8
+  __AUTH_CONST.__const: 0x92e8
   __AUTH_CONST.__cfstring: 0xd9f00
-  __AUTH_CONST.__objc_const: 0xb058
+  __AUTH_CONST.__objc_const: 0xb0b8
   __AUTH_CONST.__const_cfobj2: 0x40
   __AUTH_CONST.__objc_dictobj: 0x2620
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH_CONST.__objc_intobj: 0x90
   __AUTH.__objc_data: 0xcd0
-  __AUTH.__data: 0x140
-  __DATA.__objc_ivar: 0x640
+  __AUTH.__data: 0x148
+  __DATA.__objc_ivar: 0x648
   __DATA.__data: 0x945
   __DATA.__cf_except_bt: 0x2000
   __DATA.__cf_except_pack: 0x410
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0xd98
+  __DATA.__bss: 0xdb0
   __DATA.__common: 0xc0
   __DATA_DIRTY.__objc_data: 0x22b0
   __DATA_DIRTY.__data: 0x190

   - /usr/lib/libicucore.A.dylib
   - /usr/lib/liboah.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 649000A2-3EB4-3CF5-970A-D3CB37B5780C
-  Functions: 9124
-  Symbols:   16359
+  UUID: 02762698-9950-3C66-8116-A3A565972A49
+  Functions: 9132
+  Symbols:   16380
   CStrings:  0
 
Symbols:
+ -[_CFPasteboardEntry setSourceInformation:]
+ -[_CFPasteboardEntry sourceAuditToken]
+ -[_CFPasteboardEntry sourceCodeSigningIdentity]
+ -[_CFPasteboardStore onqueue_checkEndpointSecurityWithEntry:destination:]
+ -[_CFPasteboardStore onqueue_checkEndpointSecurityWithEntry:destination:].cold.1
+ EndpointSecurityEventsEnabled.featureEnabled
+ EndpointSecurityEventsEnabled.haveESFunctions
+ EndpointSecurityEventsEnabled.onceToken
+ EndpointSecuritySystemLibrary.frameworkLibrary
+ GCC_except_table104
+ GCC_except_table121
+ GCC_except_table125
+ GCC_except_table146
+ GCC_except_table150
+ GCC_except_table152
+ GCC_except_table182
+ GCC_except_table185
+ GCC_except_table190
+ GCC_except_table201
+ GCC_except_table219
+ GCC_except_table226
+ GCC_except_table246
+ GCC_except_table273
+ GCC_except_table274
+ GCC_except_table275
+ GCC_except_table303
+ GCC_except_table304
+ GCC_except_table315
+ GCC_except_table93
+ OBJC_IVAR_$__CFPasteboardEntry._sourceAuditToken
+ OBJC_IVAR_$__CFPasteboardEntry._sourceCodeSigningIdentity
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.1
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.2
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.3
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.4
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.5
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.6
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.7
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.8
+ __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.454.cold.9
+ __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.403
+ __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.403.cold.1
+ __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.403.cold.2
+ __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.403.cold.3
+ __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.403.cold.4
+ __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.403.cold.5
+ __56-[_CFGeneralPasteboardStore _notifyBiomeOfChangeOnQueue]_block_invoke.306
+ __59-[_CFGeneralPasteboardStore handleVerificationTokenCreate:]_block_invoke.315
+ __64-[_CFRemotePasteboardCache prepareDataForItemIdentifier:flavor:]_block_invoke.478
+ __65-[_CFGeneralPasteboardStore validatePasteRequest:withCompletion:]_block_invoke.322
+ __66-[_CFGeneralPasteboardStore getUserApproval:inApp:withCompletion:]_block_invoke.390
+ __66-[_CFGeneralPasteboardStore getUserApproval:inApp:withCompletion:]_block_invoke_2.391
+ __67-[_CFGeneralPasteboardStore notifyRemoteGenerationBecameAvailable:]_block_invoke.338
+ __69-[_CFGeneralPasteboardStore _onqueue_validateToken:forRequestingApp:]_block_invoke.328
+ __70-[_CFGeneralPasteboardStore _showCurrentApprovalDialogAndWaitForReply]_block_invoke.394
+ __79-[_CFPasteboardEntry(CFRemotePasteboardSupport) promiseDataWithFetchOperation:]_block_invoke.498
+ __94-[_CFPasteboardEntry resolvePromisedDataWithCompletionQueue:isLocalPromise:completionHandler:]_block_invoke.329
+ __94-[_CFPasteboardEntry resolvePromisedDataWithCompletionQueue:isLocalPromise:completionHandler:]_block_invoke_2.331
+ __Block_byref_object_copy_.662
+ __Block_byref_object_dispose_.663
+ __CFPasteboardGeneratePasteVerificationToken_block_invoke.259
+ __CFPasteboardGeneratePasteVerificationToken_block_invoke.259.cold.1
+ __CFPasteboardGeneratePasteVerificationToken_block_invoke.261
+ __CFPasteboardGeneratePasteVerificationToken_block_invoke.266
+ __CFPasteboardIsUTF16StringFlavor
+ __CFPasteboardPromiseDataUsingAsyncBlock_block_invoke.224
+ __CFPasteboardPromiseDataUsingAsyncBlock_block_invoke.226
+ __CFPasteboardResolvePromisedData_block_invoke.230
+ ___CFPasteboardDetect_block_invoke.592
+ ___CFPasteboardDetect_block_invoke.592.cold.1
+ ___CFPasteboardDetect_block_invoke.596
+ ___CFPasteboardDetect_block_invoke.596.cold.1
+ ___CFPasteboardHandleFlushMessage_block_invoke.642
+ ___CFPasteboardHandleFlushMessage_block_invoke.645
+ ___CFPasteboardHandleFlushMessage_block_invoke.645.cold.1
+ ___CFPasteboardHandleFlushMessage_block_invoke.646
+ ___CFPasteboardHandleFlushMessage_block_invoke.646.cold.1
+ ___CFPasteboardHandleFulfillMessage_block_invoke.664
+ ___CFPasteboardHandleInvalidatedDaemonConnection_block_invoke.634
+ ___EndpointSecurityEventsEnabled_block_invoke
+ ____CFPasteboardHandleShowApprovalDialogMessage_block_invoke.681
+ ____CFPasteboardHandleShowApprovalDialogMessage_block_invoke.682
+ ____CFPasteboardHandleShowApprovalDialogMessage_block_invoke.682.cold.1
+ ____CFPasteboardHandleShowApprovalDialogMessage_block_invoke.682.cold.2
+ ___block_descriptor_88_e8_32o40o48o_e31_v20?0"_CFPasteboardEntry"8i16l
+ ___onqueue_CFPasteboardFlushLocalEntriesIfNecessary_block_invoke.580
+ ___onqueue_CFPasteboardMarkLocalChange_block_invoke.584
+ ___onqueue_CFPasteboardRequestDataFromDaemon_block_invoke.711
+ ___onqueue_CFPasteboardRequestDataFromDaemon_block_invoke.711.cold.1
+ ___onqueue_CFPasteboardRequestDataFromDaemon_block_invoke.711.cold.2
+ __block_literal_global.240
+ __block_literal_global.246
+ __block_literal_global.330
+ __block_literal_global.534
+ __block_literal_global.543
+ __block_literal_global.547
+ __block_literal_global.549
+ __block_literal_global.560
+ __block_literal_global.563
+ __block_literal_global.579
+ __block_literal_global.602
+ __block_literal_global.616
+ __block_literal_global.631
+ __block_literal_global.636
+ __block_literal_global.637
+ __block_literal_global.639
+ __block_literal_global.641
+ __block_literal_global.645
+ __block_literal_global.649
+ __block_literal_global.669
+ __block_literal_global.674
+ __block_literal_global.685
+ __block_literal_global.687
+ __block_literal_global.689
+ __block_literal_global.704
+ __block_literal_global.708
+ __block_literal_global.727
+ __block_literal_global.731
+ _initess_authorize_pboard_request_bytes
+ _objc_msgSend$onqueue_checkEndpointSecurityWithEntry:destination:
+ _objc_msgSend$setSourceInformation:
+ _objc_msgSend$sourceAuditToken
+ _objc_msgSend$sourceCodeSigningIdentity
+ _softLinkess_authorize_pboard_request_bytes
+ _xpc_copy_code_signing_identity_for_token
- GCC_except_table101
- GCC_except_table103
- GCC_except_table124
- GCC_except_table145
- GCC_except_table147
- GCC_except_table151
- GCC_except_table178
- GCC_except_table181
- GCC_except_table184
- GCC_except_table188
- GCC_except_table189
- GCC_except_table197
- GCC_except_table218
- GCC_except_table225
- GCC_except_table245
- GCC_except_table269
- GCC_except_table270
- GCC_except_table271
- GCC_except_table299
- GCC_except_table300
- GCC_except_table311
- GCC_except_table84
- GCC_except_table92
- GCC_except_table99
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.452
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.452.cold.1
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.452.cold.2
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.452.cold.3
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.452.cold.4
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.452.cold.5
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.452.cold.6
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.452.cold.7
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.452.cold.8
- __50-[_CFDragPasteboardStore handleUniquePromiseFile:]_block_invoke.452.cold.9
- __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.401
- __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.401.cold.1
- __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.401.cold.2
- __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.401.cold.3
- __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.401.cold.4
- __50-[_CFGeneralPasteboardStore _ensureCSUIAIsRunning]_block_invoke.401.cold.5
- __56-[_CFGeneralPasteboardStore _notifyBiomeOfChangeOnQueue]_block_invoke.304
- __59-[_CFGeneralPasteboardStore handleVerificationTokenCreate:]_block_invoke.313
- __64-[_CFRemotePasteboardCache prepareDataForItemIdentifier:flavor:]_block_invoke.476
- __65-[_CFGeneralPasteboardStore validatePasteRequest:withCompletion:]_block_invoke.320
- __66-[_CFGeneralPasteboardStore getUserApproval:inApp:withCompletion:]_block_invoke.388
- __66-[_CFGeneralPasteboardStore getUserApproval:inApp:withCompletion:]_block_invoke_2.389
- __67-[_CFGeneralPasteboardStore notifyRemoteGenerationBecameAvailable:]_block_invoke.336
- __69-[_CFGeneralPasteboardStore _onqueue_validateToken:forRequestingApp:]_block_invoke.326
- __70-[_CFGeneralPasteboardStore _showCurrentApprovalDialogAndWaitForReply]_block_invoke.392
- __79-[_CFPasteboardEntry(CFRemotePasteboardSupport) promiseDataWithFetchOperation:]_block_invoke.496
- __94-[_CFPasteboardEntry resolvePromisedDataWithCompletionQueue:isLocalPromise:completionHandler:]_block_invoke.325
- __94-[_CFPasteboardEntry resolvePromisedDataWithCompletionQueue:isLocalPromise:completionHandler:]_block_invoke_2.327
- __Block_byref_object_copy_.644
- __Block_byref_object_dispose_.645
- __CFPasteboardGeneratePasteVerificationToken_block_invoke.256
- __CFPasteboardGeneratePasteVerificationToken_block_invoke.256.cold.1
- __CFPasteboardGeneratePasteVerificationToken_block_invoke.258
- __CFPasteboardGeneratePasteVerificationToken_block_invoke.263
- __CFPasteboardPromiseDataUsingAsyncBlock_block_invoke.221
- __CFPasteboardPromiseDataUsingAsyncBlock_block_invoke.223
- __CFPasteboardResolvePromisedData_block_invoke.227
- ___CFPasteboardDetect_block_invoke.574
- ___CFPasteboardDetect_block_invoke.574.cold.1
- ___CFPasteboardDetect_block_invoke.578
- ___CFPasteboardDetect_block_invoke.578.cold.1
- ___CFPasteboardHandleFlushMessage_block_invoke.624
- ___CFPasteboardHandleFlushMessage_block_invoke.627
- ___CFPasteboardHandleFlushMessage_block_invoke.627.cold.1
- ___CFPasteboardHandleFlushMessage_block_invoke.628
- ___CFPasteboardHandleFlushMessage_block_invoke.628.cold.1
- ___CFPasteboardHandleFulfillMessage_block_invoke.646
- ___CFPasteboardHandleInvalidatedDaemonConnection_block_invoke.616
- ____CFPasteboardHandleShowApprovalDialogMessage_block_invoke.663
- ____CFPasteboardHandleShowApprovalDialogMessage_block_invoke.664
- ____CFPasteboardHandleShowApprovalDialogMessage_block_invoke.664.cold.1
- ____CFPasteboardHandleShowApprovalDialogMessage_block_invoke.664.cold.2
- ___block_descriptor_56_e8_32o40o48o_e31_v20?0"_CFPasteboardEntry"8i16l
- ___onqueue_CFPasteboardFlushLocalEntriesIfNecessary_block_invoke.562
- ___onqueue_CFPasteboardMarkLocalChange_block_invoke.566
- ___onqueue_CFPasteboardRequestDataFromDaemon_block_invoke.693
- ___onqueue_CFPasteboardRequestDataFromDaemon_block_invoke.693.cold.1
- ___onqueue_CFPasteboardRequestDataFromDaemon_block_invoke.693.cold.2
- __block_literal_global.237
- __block_literal_global.243
- __block_literal_global.296
- __block_literal_global.328
- __block_literal_global.516
- __block_literal_global.529
- __block_literal_global.531
- __block_literal_global.541
- __block_literal_global.542
- __block_literal_global.545
- __block_literal_global.561
- __block_literal_global.584
- __block_literal_global.598
- __block_literal_global.619
- __block_literal_global.621
- __block_literal_global.623
- __block_literal_global.629
- __block_literal_global.638
- __block_literal_global.642
- __block_literal_global.662
- __block_literal_global.667
- __block_literal_global.678
- __block_literal_global.679
- __block_literal_global.680
- __block_literal_global.682
- __block_literal_global.701
- __block_literal_global.720
- __block_literal_global.724

```

## FrontBoardServices

> `/System/Library/PrivateFrameworks/FrontBoardServices.framework/Versions/A/FrontBoardServices`

```diff

-1000.3.4.0.0
-  __TEXT.__text: 0xa306c
-  __TEXT.__auth_stubs: 0xec0
-  __TEXT.__objc_methlist: 0x8490
+1000.4.11.0.0
+  __TEXT.__text: 0x9d544
+  __TEXT.__auth_stubs: 0xeb0
+  __TEXT.__objc_methlist: 0x8498
   __TEXT.__const: 0x240
-  __TEXT.__cstring: 0xa96c
+  __TEXT.__cstring: 0xa980
   __TEXT.__oslogstring: 0x3767
-  __TEXT.__gcc_except_tab: 0x1f18
-  __TEXT.__unwind_info: 0x28b0
+  __TEXT.__gcc_except_tab: 0x1db0
+  __TEXT.__unwind_info: 0x2988
   __TEXT.__objc_classname: 0x13ff
-  __TEXT.__objc_methname: 0xfd5a
+  __TEXT.__objc_methname: 0xfd87
   __TEXT.__objc_methtype: 0x358e
-  __TEXT.__objc_stubs: 0xa660
+  __TEXT.__objc_stubs: 0xa680
   __DATA_CONST.__got: 0x6e8
-  __DATA_CONST.__const: 0xc60
+  __DATA_CONST.__const: 0xcf0
   __DATA_CONST.__objc_classlist: 0x488
   __DATA_CONST.__objc_catlist: 0x40
   __DATA_CONST.__objc_protolist: 0x220
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3b80
+  __DATA_CONST.__objc_selrefs: 0x3b90
   __DATA_CONST.__objc_protorefs: 0x70
   __DATA_CONST.__objc_superrefs: 0x318
-  __AUTH_CONST.__auth_got: 0x770
+  __AUTH_CONST.__auth_got: 0x768
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x2ec0
-  __AUTH_CONST.__cfstring: 0x9b00
+  __AUTH_CONST.__const: 0x2eb0
+  __AUTH_CONST.__cfstring: 0x9b20
   __AUTH_CONST.__objc_const: 0xfec0
   __AUTH_CONST.__objc_intobj: 0x30
   __AUTH.__objc_data: 0xd20
   __DATA.__objc_ivar: 0xa58
   __DATA.__data: 0x19b0
-  __DATA.__bss: 0x240
+  __DATA.__bss: 0x250
   __DATA_DIRTY.__objc_data: 0x2030
-  __DATA_DIRTY.__bss: 0x1cc
+  __DATA_DIRTY.__bss: 0x1d0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices

   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 01E4652D-2000-323B-8C14-80F70A95CB21
-  Functions: 4104
-  Symbols:   8839
+  UUID: E3110730-AF5C-37E8-ACA3-B74D7A7BDA4F
+  Functions: 4246
+  Symbols:   9053
   CStrings:  0
 
Symbols:
+ -[_FBSScenesClientHostEvent _addCompletions:]
+ -[_FBSScenesClientHostEvent addCompletion:]
+ -[_FBSScenesClientHostEvent addCompletion:].cold.1
+ -[_FBSScenesClientHostEvent addCompletion:].cold.2
+ FBLogShutdown.__logObj
+ FBLogShutdown.cold.1
+ FBLogShutdown.onceToken
+ GCC_except_table60
+ GCC_except_table74
+ OBJC_IVAR_$__FBSScenesClientHostEvent._completions
+ _FBLogShutdown
+ _OUTLINED_FUNCTION_33
+ _OUTLINED_FUNCTION_34
+ _OUTLINED_FUNCTION_35
+ _OUTLINED_FUNCTION_36
+ _OUTLINED_FUNCTION_37
+ _OUTLINED_FUNCTION_38
+ _OUTLINED_FUNCTION_39
+ _OUTLINED_FUNCTION_40
+ _OUTLINED_FUNCTION_41
+ _OUTLINED_FUNCTION_42
+ _OUTLINED_FUNCTION_43
+ _OUTLINED_FUNCTION_44
+ __51-[FBSScene updater:didReceiveActions:forExtension:]_block_invoke.154
+ __51-[FBSScene updater:didReceiveActions:forExtension:]_block_invoke.161
+ __51-[FBSScene updater:didReceiveActions:forExtension:]_block_invoke.164
+ __59-[FBSWorkspaceScenesClient scene:sendMessage:withResponse:]_block_invoke.308
+ __59-[FBSWorkspaceScenesClient scene:sendMessage:withResponse:]_block_invoke.316
+ __59-[FBSWorkspaceScenesClient scene:sendMessage:withResponse:]_block_invoke_2.312
+ __60-[FBSWorkspaceScenesClient createSceneFutureWithDefinition:]_block_invoke.237
+ __63-[FBSWorkspaceScenesClient requestSceneWithOptions:completion:]_block_invoke.252
+ __63-[FBSWorkspaceScenesClient requestSceneWithOptions:completion:]_block_invoke.264
+ __63-[FBSWorkspaceScenesClient requestSceneWithOptions:completion:]_block_invoke.269
+ __63-[FBSWorkspaceScenesClient requestSceneWithOptions:completion:]_block_invoke.269.cold.1
+ __63-[FBSWorkspaceScenesClient requestSceneWithOptions:completion:]_block_invoke.269.cold.2
+ __63-[FBSWorkspaceScenesClient requestSceneWithOptions:completion:]_block_invoke.269.cold.3
+ __63-[FBSWorkspaceScenesClient requestSceneWithOptions:completion:]_block_invoke_2.270
+ __65-[FBSWorkspaceScenesClient sendActions:toWorkspaceID:completion:]_block_invoke.227
+ __76-[FBSScene updater:didUpdateSettings:withDiff:transitionContext:completion:]_block_invoke.142
+ __84-[FBSWorkspaceScenesClient _queue_invalidateScene:withTransitionContext:completion:]_block_invoke.428
+ __84-[FBSWorkspaceScenesClient _queue_invalidateScene:withTransitionContext:completion:]_block_invoke_2.429
+ __88-[FBSWorkspaceScenesClient _initWithIdentifier:connection:queue:calloutQueue:workspace:]_block_invoke.184
+ __88-[FBSWorkspaceScenesClient _initWithIdentifier:connection:queue:calloutQueue:workspace:]_block_invoke.203
+ __88-[FBSWorkspaceScenesClient _initWithIdentifier:connection:queue:calloutQueue:workspace:]_block_invoke.203.cold.1
+ __88-[FBSWorkspaceScenesClient _initWithIdentifier:connection:queue:calloutQueue:workspace:]_block_invoke.204
+ __88-[FBSWorkspaceScenesClient _initWithIdentifier:connection:queue:calloutQueue:workspace:]_block_invoke.208
+ __88-[FBSWorkspaceScenesClient _initWithIdentifier:connection:queue:calloutQueue:workspace:]_block_invoke_2.189
+ __92-[FBSWorkspaceScenesClient createSceneWithIdentity:parameters:transitionContext:completion:]_block_invoke.323
+ __92-[FBSWorkspaceScenesClient createSceneWithIdentity:parameters:transitionContext:completion:]_block_invoke.329
+ __93-[FBSWorkspaceScenesClient _callOutQueue_sendDidCreateForScene:transitionContext:completion:]_block_invoke.397
+ __93-[FBSWorkspaceScenesClient _callOutQueue_sendDidCreateForScene:transitionContext:completion:]_block_invoke.397.cold.1
+ __93-[FBSWorkspaceScenesClient _callOutQueue_sendDidCreateForScene:transitionContext:completion:]_block_invoke.403
+ __93-[FBSWorkspaceScenesClient _callOutQueue_sendDidCreateForScene:transitionContext:completion:]_block_invoke.409
+ __95-[FBSWorkspaceScenesClient reconnectSceneWithIdentity:parameters:transitionContext:completion:]_block_invoke.348
+ ___76-[FBSScene updater:didUpdateSettings:withDiff:transitionContext:completion:]_block_invoke_3
+ ___FBLogShutdown_block_invoke
+ __block_literal_global.147
+ __block_literal_global.157
+ __block_literal_global.163
+ __block_literal_global.166
+ __block_literal_global.25
+ _objc_msgSend$_addCompletions:
- -[FBSSettings mutableCopyWithZone:].cold.1
- GCC_except_table62
- OBJC_IVAR_$__FBSScenesClientHostEvent._completion
- __51-[FBSScene updater:didReceiveActions:forExtension:]_block_invoke.155
- __51-[FBSScene updater:didReceiveActions:forExtension:]_block_invoke.162
- __51-[FBSScene updater:didReceiveActions:forExtension:]_block_invoke.165
- __59-[FBSWorkspaceScenesClient scene:sendMessage:withResponse:]_block_invoke.301
- __59-[FBSWorkspaceScenesClient scene:sendMessage:withResponse:]_block_invoke.309
- __59-[FBSWorkspaceScenesClient scene:sendMessage:withResponse:]_block_invoke_2.305
- __60-[FBSWorkspaceScenesClient createSceneFutureWithDefinition:]_block_invoke.230
- __63-[FBSWorkspaceScenesClient requestSceneWithOptions:completion:]_block_invoke.245
- __63-[FBSWorkspaceScenesClient requestSceneWithOptions:completion:]_block_invoke.257
- __63-[FBSWorkspaceScenesClient requestSceneWithOptions:completion:]_block_invoke.262
- __63-[FBSWorkspaceScenesClient requestSceneWithOptions:completion:]_block_invoke.262.cold.1
- __63-[FBSWorkspaceScenesClient requestSceneWithOptions:completion:]_block_invoke.262.cold.2
- __63-[FBSWorkspaceScenesClient requestSceneWithOptions:completion:]_block_invoke.262.cold.3
- __63-[FBSWorkspaceScenesClient requestSceneWithOptions:completion:]_block_invoke_2.263
- __65-[FBSWorkspaceScenesClient sendActions:toWorkspaceID:completion:]_block_invoke.220
- __76-[FBSScene updater:didUpdateSettings:withDiff:transitionContext:completion:]_block_invoke.139
- __76-[FBSScene updater:didUpdateSettings:withDiff:transitionContext:completion:]_block_invoke.143
- __84-[FBSWorkspaceScenesClient _queue_invalidateScene:withTransitionContext:completion:]_block_invoke.421
- __84-[FBSWorkspaceScenesClient _queue_invalidateScene:withTransitionContext:completion:]_block_invoke_2.422
- __88-[FBSWorkspaceScenesClient _initWithIdentifier:connection:queue:calloutQueue:workspace:]_block_invoke.177
- __88-[FBSWorkspaceScenesClient _initWithIdentifier:connection:queue:calloutQueue:workspace:]_block_invoke.188
- __88-[FBSWorkspaceScenesClient _initWithIdentifier:connection:queue:calloutQueue:workspace:]_block_invoke.195
- __88-[FBSWorkspaceScenesClient _initWithIdentifier:connection:queue:calloutQueue:workspace:]_block_invoke.195.cold.1
- __88-[FBSWorkspaceScenesClient _initWithIdentifier:connection:queue:calloutQueue:workspace:]_block_invoke.200
- __88-[FBSWorkspaceScenesClient _initWithIdentifier:connection:queue:calloutQueue:workspace:]_block_invoke_2.182
- __92-[FBSWorkspaceScenesClient createSceneWithIdentity:parameters:transitionContext:completion:]_block_invoke.316
- __92-[FBSWorkspaceScenesClient createSceneWithIdentity:parameters:transitionContext:completion:]_block_invoke.322
- __93-[FBSWorkspaceScenesClient _callOutQueue_sendDidCreateForScene:transitionContext:completion:]_block_invoke.390
- __93-[FBSWorkspaceScenesClient _callOutQueue_sendDidCreateForScene:transitionContext:completion:]_block_invoke.390.cold.1
- __93-[FBSWorkspaceScenesClient _callOutQueue_sendDidCreateForScene:transitionContext:completion:]_block_invoke.396
- __93-[FBSWorkspaceScenesClient _callOutQueue_sendDidCreateForScene:transitionContext:completion:]_block_invoke.402
- __95-[FBSWorkspaceScenesClient reconnectSceneWithIdentity:parameters:transitionContext:completion:]_block_invoke.341
- ___51-[_FBSScenesClientHostEvent coalesceEvent:skipped:]_block_invoke
- ___block_descriptor_48_e8_32bs40bs_e5_v8?0l
- ___copy_helper_block_e8_32b40b
- __block_literal_global.148
- __block_literal_global.158
- __block_literal_global.164
- __block_literal_global.167
- _objc_retainAutoreleaseReturnValue

```

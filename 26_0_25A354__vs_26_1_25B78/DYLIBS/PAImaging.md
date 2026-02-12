## PAImaging

> `/System/Library/PrivateFrameworks/PAImaging.framework/Versions/A/PAImaging`

```diff

-801.43.240.0.0
-  __TEXT.__text: 0x7a080
+811.0.106.0.0
+  __TEXT.__text: 0x7a11c
   __TEXT.__auth_stubs: 0x15f0
-  __TEXT.__objc_methlist: 0x7b8c
+  __TEXT.__objc_methlist: 0x7b9c
   __TEXT.__const: 0x310
   __TEXT.__gcc_except_tab: 0xbac
-  __TEXT.__cstring: 0xf1d2
+  __TEXT.__cstring: 0xf1f2
   __TEXT.__oslogstring: 0x1ea5
   __TEXT.__ustring: 0xae
-  __TEXT.__unwind_info: 0x22a8
+  __TEXT.__unwind_info: 0x22b0
   __TEXT.__objc_classname: 0xc73
-  __TEXT.__objc_methname: 0x128c0
-  __TEXT.__objc_methtype: 0x36ab
-  __TEXT.__objc_stubs: 0x10c60
+  __TEXT.__objc_methname: 0x1291c
+  __TEXT.__objc_methtype: 0x36c0
+  __TEXT.__objc_stubs: 0x10c80
   __DATA_CONST.__got: 0xd38
   __DATA_CONST.__const: 0x3e0
   __DATA_CONST.__objc_classlist: 0x3b0
   __DATA_CONST.__objc_catlist: 0x70
   __DATA_CONST.__objc_protolist: 0xb0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5068
+  __DATA_CONST.__objc_selrefs: 0x5070
   __DATA_CONST.__objc_superrefs: 0x2f0
   __DATA_CONST.__objc_arraydata: 0x20
   __AUTH_CONST.__auth_got: 0xb10
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x2d08
-  __AUTH_CONST.__cfstring: 0x6c60
+  __AUTH_CONST.__cfstring: 0x6c80
   __AUTH_CONST.__objc_const: 0xbe20
   __AUTH_CONST.__objc_doubleobj: 0x40
   __AUTH_CONST.__objc_intobj: 0x228

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 7E60AEF8-1321-3404-8D9D-2216F8F177EC
-  Functions: 3037
-  Symbols:   7928
+  UUID: FA948918-0B62-38D9-9E02-3EE2F2EB77DC
+  Functions: 3038
+  Symbols:   7930
   CStrings:  0
 
Symbols:
+ -[PAItemController _saveEditsOnAsset:contentEditingInput:compositionController:onlyChangingOriginalChoice:forceSynchronous:queue:completion:]
+ -[PAItemController commitEditingToAsset:contentEditingInput:saveTrimAsNewVideo:forceSynchronous:queue:completion:]
+ -[PAItemController flushEditing:forceSynchronous:]
+ -[PAItemController flushEditing:forceSynchronous:completion:]
+ -[PAItemController nonDGAdjustmentsEnabled]
+ GCC_except_table2442
+ GCC_except_table2453
+ GCC_except_table2456
+ GCC_except_table2469
+ GCC_except_table2500
+ GCC_except_table2512
+ GCC_except_table2888
+ GCC_except_table2927
+ GCC_except_table2943
+ GCC_except_table2975
+ __110-[PAItemController ensureEditingResourcesWithHostViewController:shouldAllowRevert:canShowUI:completion:queue:]_block_invoke.193
+ __110-[PAItemController ensureEditingResourcesWithHostViewController:shouldAllowRevert:canShowUI:completion:queue:]_block_invoke.199
+ __110-[PAItemController ensureEditingResourcesWithHostViewController:shouldAllowRevert:canShowUI:completion:queue:]_block_invoke.210
+ __110-[PAItemController ensureEditingResourcesWithHostViewController:shouldAllowRevert:canShowUI:completion:queue:]_block_invoke.211
+ __110-[PAItemController ensureEditingResourcesWithHostViewController:shouldAllowRevert:canShowUI:completion:queue:]_block_invoke_2.200
+ __110-[PAItemController ensureEditingResourcesWithHostViewController:shouldAllowRevert:canShowUI:completion:queue:]_block_invoke_2.212
+ __114-[PAItemController commitEditingToAsset:contentEditingInput:saveTrimAsNewVideo:forceSynchronous:queue:completion:]_block_invoke.232
+ __141-[PAItemController _saveEditsOnAsset:contentEditingInput:compositionController:onlyChangingOriginalChoice:forceSynchronous:queue:completion:]_block_invoke.332
+ __141-[PAItemController _saveEditsOnAsset:contentEditingInput:compositionController:onlyChangingOriginalChoice:forceSynchronous:queue:completion:]_block_invoke_2.333
+ __44-[PAItemController beginEditing:completion:]_block_invoke.104
+ __44-[PAItemController beginEditing:completion:]_block_invoke.109
+ __44-[PAItemController beginEditing:completion:]_block_invoke.99
+ __44-[PAItemController beginEditing:completion:]_block_invoke_2.110
+ __45-[PAItemController _beginEditing:completion:]_block_invoke.123
+ __45-[PAItemController _beginEditing:completion:]_block_invoke.134
+ __45-[PAItemController _beginEditing:completion:]_block_invoke.152
+ __45-[PAItemController _beginEditing:completion:]_block_invoke.153
+ __59-[PAItemController originalContentEditingInput:completion:]_block_invoke.81
+ __59-[PAItemController originalContentEditingInput:completion:]_block_invoke_2.92
+ __61-[PAItemController flushEditing:forceSynchronous:completion:]_block_invoke.182
+ __61-[PAItemController flushEditing:forceSynchronous:completion:]_block_invoke_2.183
+ __63-[PAItemController unadjustedCompositionController:completion:]_block_invoke.292
+ __63-[PAItemController unadjustedCompositionController:completion:]_block_invoke_2.293
+ __64-[PAItemController commitEditing:saveTrimAsNewVideo:completion:]_block_invoke.162
+ __64-[PAItemController commitEditing:saveTrimAsNewVideo:completion:]_block_invoke.167
+ __64-[PAItemController commitEditing:saveTrimAsNewVideo:completion:]_block_invoke_2.163
+ __82-[PAItemController requestOriginalContentEditingInputWithChoice:queue:completion:]_block_invoke.255
+ __82-[PAItemController requestOriginalContentEditingInputWithChoice:queue:completion:]_block_invoke.257
+ __99-[PAItemController _revertEditsOnAsset:contentEditingInput:compositionController:queue:completion:]_block_invoke.334
+ __Block_byref_object_copy_.5382
+ __Block_byref_object_copy_.5824
+ __Block_byref_object_copy_.5864
+ __Block_byref_object_copy_.6063
+ __Block_byref_object_copy_.6283
+ __Block_byref_object_copy_.6437
+ __Block_byref_object_copy_.7210
+ __Block_byref_object_copy_.8131
+ __Block_byref_object_copy_.8256
+ __Block_byref_object_dispose_.5383
+ __Block_byref_object_dispose_.5825
+ __Block_byref_object_dispose_.5865
+ __Block_byref_object_dispose_.6064
+ __Block_byref_object_dispose_.6284
+ __Block_byref_object_dispose_.6438
+ __Block_byref_object_dispose_.7211
+ __Block_byref_object_dispose_.8132
+ __Block_byref_object_dispose_.8257
+ ___114-[PAItemController commitEditingToAsset:contentEditingInput:saveTrimAsNewVideo:forceSynchronous:queue:completion:]_block_invoke
+ ___141-[PAItemController _saveEditsOnAsset:contentEditingInput:compositionController:onlyChangingOriginalChoice:forceSynchronous:queue:completion:]_block_invoke
+ ___141-[PAItemController _saveEditsOnAsset:contentEditingInput:compositionController:onlyChangingOriginalChoice:forceSynchronous:queue:completion:]_block_invoke_2
+ ___50-[PAItemController flushEditing:forceSynchronous:]_block_invoke
+ ___61-[PAItemController flushEditing:forceSynchronous:completion:]_block_invoke
+ ___61-[PAItemController flushEditing:forceSynchronous:completion:]_block_invoke_2
+ __block_literal_global.204
+ __block_literal_global.234.5561
+ __block_literal_global.301
+ __block_literal_global.303
+ __block_literal_global.5529
+ __block_literal_global.6263
+ __block_literal_global.6756
+ __block_literal_global.6954
+ __block_literal_global.7656
+ __block_literal_global.8191
+ __block_literal_global.8335
+ __block_literal_global.8475
+ _objc_msgSend$_saveEditsOnAsset:contentEditingInput:compositionController:onlyChangingOriginalChoice:forceSynchronous:queue:completion:
+ _objc_msgSend$commitEditingToAsset:contentEditingInput:saveTrimAsNewVideo:forceSynchronous:queue:completion:
+ _objc_msgSend$flushEditing:forceSynchronous:completion:
+ _objc_msgSend$nonDGAdjustmentsEnabled
- -[PAItemController _saveEditsOnAsset:contentEditingInput:compositionController:onlyChangingOriginalChoice:queue:completion:]
- -[PAItemController commitEditingToAsset:contentEditingInput:saveTrimAsNewVideo:queue:completion:]
- -[PAItemController flushEditing:]
- -[PAItemController flushEditing:completion:]
- GCC_except_table2441
- GCC_except_table2452
- GCC_except_table2455
- GCC_except_table2468
- GCC_except_table2499
- GCC_except_table2511
- GCC_except_table2887
- GCC_except_table2926
- GCC_except_table2942
- GCC_except_table2974
- __110-[PAItemController ensureEditingResourcesWithHostViewController:shouldAllowRevert:canShowUI:completion:queue:]_block_invoke.190
- __110-[PAItemController ensureEditingResourcesWithHostViewController:shouldAllowRevert:canShowUI:completion:queue:]_block_invoke.196
- __110-[PAItemController ensureEditingResourcesWithHostViewController:shouldAllowRevert:canShowUI:completion:queue:]_block_invoke.202
- __110-[PAItemController ensureEditingResourcesWithHostViewController:shouldAllowRevert:canShowUI:completion:queue:]_block_invoke.204
- __110-[PAItemController ensureEditingResourcesWithHostViewController:shouldAllowRevert:canShowUI:completion:queue:]_block_invoke_2.197
- __110-[PAItemController ensureEditingResourcesWithHostViewController:shouldAllowRevert:canShowUI:completion:queue:]_block_invoke_2.206
- __124-[PAItemController _saveEditsOnAsset:contentEditingInput:compositionController:onlyChangingOriginalChoice:queue:completion:]_block_invoke.329
- __124-[PAItemController _saveEditsOnAsset:contentEditingInput:compositionController:onlyChangingOriginalChoice:queue:completion:]_block_invoke_2.330
- __44-[PAItemController beginEditing:completion:]_block_invoke.101
- __44-[PAItemController beginEditing:completion:]_block_invoke.106
- __44-[PAItemController beginEditing:completion:]_block_invoke.96
- __44-[PAItemController beginEditing:completion:]_block_invoke_2.107
- __44-[PAItemController flushEditing:completion:]_block_invoke.179
- __44-[PAItemController flushEditing:completion:]_block_invoke_2.180
- __45-[PAItemController _beginEditing:completion:]_block_invoke.117
- __45-[PAItemController _beginEditing:completion:]_block_invoke.131
- __45-[PAItemController _beginEditing:completion:]_block_invoke.149
- __45-[PAItemController _beginEditing:completion:]_block_invoke.150
- __59-[PAItemController originalContentEditingInput:completion:]_block_invoke.78
- __59-[PAItemController originalContentEditingInput:completion:]_block_invoke_2.89
- __63-[PAItemController unadjustedCompositionController:completion:]_block_invoke.289
- __63-[PAItemController unadjustedCompositionController:completion:]_block_invoke_2.290
- __64-[PAItemController commitEditing:saveTrimAsNewVideo:completion:]_block_invoke.159
- __64-[PAItemController commitEditing:saveTrimAsNewVideo:completion:]_block_invoke.164
- __64-[PAItemController commitEditing:saveTrimAsNewVideo:completion:]_block_invoke_2.160
- __82-[PAItemController requestOriginalContentEditingInputWithChoice:queue:completion:]_block_invoke.252
- __82-[PAItemController requestOriginalContentEditingInputWithChoice:queue:completion:]_block_invoke.254
- __97-[PAItemController commitEditingToAsset:contentEditingInput:saveTrimAsNewVideo:queue:completion:]_block_invoke.229
- __99-[PAItemController _revertEditsOnAsset:contentEditingInput:compositionController:queue:completion:]_block_invoke.331
- __Block_byref_object_copy_.5381
- __Block_byref_object_copy_.5830
- __Block_byref_object_copy_.5870
- __Block_byref_object_copy_.6069
- __Block_byref_object_copy_.6289
- __Block_byref_object_copy_.6446
- __Block_byref_object_copy_.7220
- __Block_byref_object_copy_.8143
- __Block_byref_object_copy_.8269
- __Block_byref_object_dispose_.5382
- __Block_byref_object_dispose_.5831
- __Block_byref_object_dispose_.5871
- __Block_byref_object_dispose_.6070
- __Block_byref_object_dispose_.6290
- __Block_byref_object_dispose_.6447
- __Block_byref_object_dispose_.7221
- __Block_byref_object_dispose_.8144
- __Block_byref_object_dispose_.8270
- ___124-[PAItemController _saveEditsOnAsset:contentEditingInput:compositionController:onlyChangingOriginalChoice:queue:completion:]_block_invoke
- ___124-[PAItemController _saveEditsOnAsset:contentEditingInput:compositionController:onlyChangingOriginalChoice:queue:completion:]_block_invoke_2
- ___33-[PAItemController flushEditing:]_block_invoke
- ___44-[PAItemController flushEditing:completion:]_block_invoke
- ___44-[PAItemController flushEditing:completion:]_block_invoke_2
- ___97-[PAItemController commitEditingToAsset:contentEditingInput:saveTrimAsNewVideo:queue:completion:]_block_invoke
- __block_literal_global.201
- __block_literal_global.231
- __block_literal_global.298
- __block_literal_global.300
- __block_literal_global.5533
- __block_literal_global.6269
- __block_literal_global.6765
- __block_literal_global.6963
- __block_literal_global.7668
- __block_literal_global.8203
- __block_literal_global.8348
- __block_literal_global.8488
- _objc_msgSend$_saveEditsOnAsset:contentEditingInput:compositionController:onlyChangingOriginalChoice:queue:completion:
- _objc_msgSend$commitEditingToAsset:contentEditingInput:saveTrimAsNewVideo:queue:completion:
- _objc_msgSend$flushEditing:completion:

```

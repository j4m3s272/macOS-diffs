## LinkServices

> `/System/Library/PrivateFrameworks/LinkServices.framework/Versions/A/LinkServices`

```diff

-300.2.3.1.0
-  __TEXT.__text: 0x11a918
+300.3.3.1.0
+  __TEXT.__text: 0x11abc8
   __TEXT.__auth_stubs: 0x2320
-  __TEXT.__objc_methlist: 0x8e58
+  __TEXT.__objc_methlist: 0x8e70
   __TEXT.__const: 0x5e30
   __TEXT.__dlopen_cstrs: 0x519
-  __TEXT.__cstring: 0xa924
+  __TEXT.__cstring: 0xa94f
   __TEXT.__constg_swiftt: 0x1304
   __TEXT.__swift5_typeref: 0x1a54
   __TEXT.__swift5_builtin: 0x140

   __TEXT.__swift5_types: 0x138
   __TEXT.__swift_as_entry: 0x50
   __TEXT.__swift_as_ret: 0x70
-  __TEXT.__swift5_capture: 0x870
+  __TEXT.__swift5_capture: 0x888
   __TEXT.__swift5_protos: 0x2c
   __TEXT.__swift5_types2: 0x4
   __TEXT.__swift5_mpenum: 0x40
   __TEXT.__oslogstring: 0x580e
   __TEXT.__gcc_except_tab: 0x1e64
-  __TEXT.__unwind_info: 0x4b50
+  __TEXT.__unwind_info: 0x4b58
   __TEXT.__eh_frame: 0x4f40
   __TEXT.__objc_classname: 0x1ac6
-  __TEXT.__objc_methname: 0x13ab1
+  __TEXT.__objc_methname: 0x13af9
   __TEXT.__objc_methtype: 0x37c2
-  __TEXT.__objc_stubs: 0xa000
+  __TEXT.__objc_stubs: 0xa020
   __DATA_CONST.__got: 0x13b8
   __DATA_CONST.__const: 0xc08
   __DATA_CONST.__objc_classlist: 0x6d8
   __DATA_CONST.__objc_catlist: 0xf8
   __DATA_CONST.__objc_protolist: 0x180
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4008
+  __DATA_CONST.__objc_selrefs: 0x4018
   __DATA_CONST.__objc_protorefs: 0xd0
   __DATA_CONST.__objc_superrefs: 0x550
   __DATA_CONST.__objc_arraydata: 0x30
   __AUTH_CONST.__auth_got: 0x11a0
   __AUTH_CONST.__auth_ptr: 0x868
-  __AUTH_CONST.__const: 0x5d18
-  __AUTH_CONST.__cfstring: 0x7ba0
-  __AUTH_CONST.__objc_const: 0x12888
+  __AUTH_CONST.__const: 0x5d68
+  __AUTH_CONST.__cfstring: 0x7bc0
+  __AUTH_CONST.__objc_const: 0x12898
   __AUTH_CONST.__objc_intobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_doubleobj: 0x10

   __AUTH.__data: 0xa48
   __DATA.__objc_ivar: 0x940
   __DATA.__data: 0x2578
-  __DATA.__bss: 0x28c9
+  __DATA.__bss: 0x28ca
   __DATA.__common: 0x628
   __DATA_DIRTY.__objc_data: 0x1e88
   __DATA_DIRTY.__data: 0x318

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: A7857637-7C7F-3C69-98A3-C76325CF191D
-  Functions: 7483
-  Symbols:   10000
+  UUID: 43BE7361-172D-3BD1-B40A-B8E39B8CBFDF
+  Functions: 7494
+  Symbols:   10011
   CStrings:  0
 
Symbols:
+ +[LNFeatureFlags isConstraintEvaluationEnabled]
+ +[LNFeatureFlags setIsConstraintEvaluationOverrideEnabled:]
+ AppKitLibraryCore.frameworkLibrary.12654
+ DialogEngineLibraryCore.frameworkLibrary.12553
+ GCC_except_table2900
+ GCC_except_table2913
+ GCC_except_table2926
+ GCC_except_table2931
+ GCC_except_table2951
+ __44-[LNActionExecutor performWithoutValidation]_block_invoke.109
+ __44-[LNActionExecutor performWithoutValidation]_block_invoke.123
+ __44-[LNActionExecutor performWithoutValidation]_block_invoke.132
+ __44-[LNActionExecutor performWithoutValidation]_block_invoke.135
+ __44-[LNActionExecutor performWithoutValidation]_block_invoke.138
+ __59-[LNActionExecutor requestContinueInApp:completionHandler:]_block_invoke.227
+ __59-[LNActionExecutor requestContinueInApp:completionHandler:]_block_invoke.230
+ __59-[LNActionExecutor requestContinueInApp:completionHandler:]_block_invoke.237
+ __69-[LNActionExecutor runShowOutputActionIfNecessary:completionHandler:]_block_invoke.174
+ __AppKitLibraryCore_block_invoke.12655
+ __Block_byref_object_copy_.10403
+ __Block_byref_object_copy_.12635
+ __Block_byref_object_copy_.14061
+ __Block_byref_object_copy_.14765
+ __Block_byref_object_dispose_.10404
+ __Block_byref_object_dispose_.12636
+ __Block_byref_object_dispose_.14062
+ __Block_byref_object_dispose_.14766
+ __DialogEngineLibraryCore_block_invoke.12554
+ __block_literal_global.10348
+ __block_literal_global.10846
+ __block_literal_global.10929
+ __block_literal_global.11950
+ __block_literal_global.12073
+ __block_literal_global.12144
+ __block_literal_global.12200
+ __block_literal_global.12629
+ __block_literal_global.12682
+ __block_literal_global.13197
+ __block_literal_global.13548
+ __block_literal_global.14032
+ __block_literal_global.14320
+ __block_literal_global.14658
+ __block_literal_global.14873
+ __block_literal_global.239
+ __getNSWorkspaceClass_block_invoke.12628
+ _isConstraintEvaluationOverrideEnabled
+ _objc_msgSend$isConstraintEvaluationEnabled
+ audit_stringAppKit.12669
+ audit_stringDialogEngine.12558
+ getNSWorkspaceClass.softClass.12627
- AppKitLibraryCore.frameworkLibrary.12658
- DialogEngineLibraryCore.frameworkLibrary.12557
- GCC_except_table2898
- GCC_except_table2911
- GCC_except_table2924
- GCC_except_table2929
- GCC_except_table2949
- __44-[LNActionExecutor performWithoutValidation]_block_invoke.108
- __44-[LNActionExecutor performWithoutValidation]_block_invoke.122
- __44-[LNActionExecutor performWithoutValidation]_block_invoke.130
- __44-[LNActionExecutor performWithoutValidation]_block_invoke.134
- __44-[LNActionExecutor performWithoutValidation]_block_invoke.136
- __59-[LNActionExecutor requestContinueInApp:completionHandler:]_block_invoke.226
- __59-[LNActionExecutor requestContinueInApp:completionHandler:]_block_invoke.229
- __59-[LNActionExecutor requestContinueInApp:completionHandler:]_block_invoke.236
- __69-[LNActionExecutor runShowOutputActionIfNecessary:completionHandler:]_block_invoke.173
- __AppKitLibraryCore_block_invoke.12659
- __Block_byref_object_copy_.10414
- __Block_byref_object_copy_.12639
- __Block_byref_object_copy_.14067
- __Block_byref_object_copy_.14764
- __Block_byref_object_dispose_.10415
- __Block_byref_object_dispose_.12640
- __Block_byref_object_dispose_.14068
- __Block_byref_object_dispose_.14765
- __DialogEngineLibraryCore_block_invoke.12558
- __block_literal_global.10352
- __block_literal_global.10858
- __block_literal_global.10941
- __block_literal_global.11954
- __block_literal_global.12077
- __block_literal_global.12148
- __block_literal_global.12204
- __block_literal_global.12633
- __block_literal_global.12686
- __block_literal_global.13202
- __block_literal_global.13554
- __block_literal_global.14038
- __block_literal_global.14326
- __block_literal_global.14657
- __block_literal_global.14872
- __block_literal_global.238
- __getNSWorkspaceClass_block_invoke.12632
- audit_stringAppKit.12673
- audit_stringDialogEngine.12562
- getNSWorkspaceClass.softClass.12631

```

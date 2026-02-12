## MatterSupport

> `/System/Library/Frameworks/MatterSupport.framework/Versions/A/MatterSupport`

```diff

-1349.1.3.4.1
-  __TEXT.__text: 0x32e78
-  __TEXT.__auth_stubs: 0xef0
-  __TEXT.__objc_methlist: 0x1ea0
-  __TEXT.__const: 0x2fa0
-  __TEXT.__cstring: 0x17b5
+1371.2.9.0.0
+  __TEXT.__text: 0x3399c
+  __TEXT.__auth_stubs: 0xf10
+  __TEXT.__objc_methlist: 0x1eb8
+  __TEXT.__const: 0x31f0
+  __TEXT.__cstring: 0x181e
   __TEXT.__swift5_typeref: 0x979
   __TEXT.__constg_swiftt: 0x74c
   __TEXT.__swift5_reflstr: 0x2ea

   __TEXT.__swift5_proto: 0x2b8
   __TEXT.__swift5_types: 0xb8
   __TEXT.__swift5_capture: 0x254
-  __TEXT.__oslogstring: 0x2173
+  __TEXT.__oslogstring: 0x22b5
   __TEXT.__swift_as_entry: 0x68
   __TEXT.__swift_as_ret: 0x48
   __TEXT.__gcc_except_tab: 0x170
-  __TEXT.__unwind_info: 0x1078
+  __TEXT.__unwind_info: 0x1088
   __TEXT.__eh_frame: 0x1120
   __TEXT.__objc_classname: 0x694
-  __TEXT.__objc_methname: 0x2fbb
-  __TEXT.__objc_methtype: 0xeee
-  __TEXT.__objc_stubs: 0x1ec0
+  __TEXT.__objc_methname: 0x3056
+  __TEXT.__objc_methtype: 0xeec
+  __TEXT.__objc_stubs: 0x1f00
   __DATA_CONST.__got: 0x370
-  __DATA_CONST.__const: 0x158
+  __DATA_CONST.__const: 0x150
   __DATA_CONST.__objc_classlist: 0x120
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0x140
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x9b0
+  __DATA_CONST.__objc_selrefs: 0x9c0
   __DATA_CONST.__objc_protorefs: 0x40
   __DATA_CONST.__objc_superrefs: 0xe8
-  __AUTH_CONST.__auth_got: 0x788
+  __AUTH_CONST.__auth_got: 0x798
   __AUTH_CONST.__auth_ptr: 0x1e0
-  __AUTH_CONST.__const: 0x1c60
-  __AUTH_CONST.__cfstring: 0x1380
-  __AUTH_CONST.__objc_const: 0x3a78
+  __AUTH_CONST.__const: 0x1c90
+  __AUTH_CONST.__cfstring: 0x13e0
+  __AUTH_CONST.__objc_const: 0x3aa8
   __AUTH_CONST.__objc_intobj: 0x78
   __AUTH.__objc_data: 0x9d8
   __AUTH.__data: 0x358
-  __DATA.__objc_ivar: 0x154
+  __DATA.__objc_ivar: 0x158
   __DATA.__data: 0x14e8
   __DATA.__bss: 0x5770
   __DATA.__common: 0x18

   - /usr/lib/swift/libswiftAccelerate.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftMetal.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: EA578341-8CB4-3BF0-9C7E-0A5A3B75611A
-  Functions: 1426
-  Symbols:   1885
+  UUID: 7C049C9A-CEA6-36AE-8D79-89642A073A9E
+  Functions: 1431
+  Symbols:   1894
   CStrings:  0
 
Symbols:
+ -[MTSNetworkCredentialManager retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:]
+ -[MTSThreadNetworkCredential borderAgentID]
+ -[MTSThreadNetworkCredential initWithDataset:borderAgentEUI:borderAgentID:]
+ -[MTSXPCClientProxy retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:]
+ -[MTSXPCServer clientProxy:retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:]
+ -[MTSXPCServerProxy retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:]
+ GCC_except_table376
+ GCC_except_table452
+ GCC_except_table453
+ GCC_except_table491
+ GCC_except_table493
+ GCC_except_table494
+ GCC_except_table495
+ OBJC_IVAR_$_MTSThreadNetworkCredential._borderAgentID
+ ___103-[MTSNetworkCredentialManager retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:]_block_invoke
+ ___87-[MTSNetworkCredentialManager retrievePreferredThreadCredentialsWithCompletionHandler:]_block_invoke
+ ___93-[MTSXPCServerProxy retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:]_block_invoke
+ ___block_descriptor_40_e8_32bs_e5_v8?0l
+ ___copy_helper_block_e8_32b
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.1433
+ __block_literal_global.1960
+ __block_literal_global.2404
+ __block_literal_global.2539
+ __block_literal_global.408
+ __block_literal_global.475
+ __block_literal_global.565
+ __block_literal_global.818
+ _dispatch_async
+ _dispatch_get_global_queue
+ _objc_msgSend$borderAgentID
+ _objc_msgSend$clientProxy:retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:
+ _objc_msgSend$retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:
+ _objc_msgSend$retrievePreferredThreadCredentialsWithCompletionHandler:
+ logCategory._hmf_once_t15.2410
+ logCategory._hmf_once_t9
+ logCategory._hmf_once_v10
+ logCategory._hmf_once_v16.2411
- -[MTSThreadNetworkCredential initWithDataset:borderAgentEUI:]
- -[MTSXPCClientProxy retrievePreferredThreadCredentialsWithOptions:completionHandler:]
- -[MTSXPCServer clientProxy:retrievePreferredThreadCredentialsWithOptions:completionHandler:]
- -[MTSXPCServerProxy retrievePreferredThreadCredentialsWithOptions:completionHandler:]
- GCC_except_table371
- GCC_except_table447
- GCC_except_table448
- GCC_except_table486
- GCC_except_table488
- GCC_except_table489
- GCC_except_table490
- ___85-[MTSXPCServerProxy retrievePreferredThreadCredentialsWithOptions:completionHandler:]_block_invoke
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.1408
- __block_literal_global.1936
- __block_literal_global.2380
- __block_literal_global.2519
- __block_literal_global.403
- __block_literal_global.472
- __block_literal_global.561
- __block_literal_global.815
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_MatterSupport
- _objc_msgSend$clientProxy:retrievePreferredThreadCredentialsWithOptions:completionHandler:
- _objc_msgSend$retrievePreferredThreadCredentialsWithOptions:completionHandler:
- logCategory._hmf_once_t15.2386
- logCategory._hmf_once_t6.1407
- logCategory._hmf_once_v16.2387
- logCategory._hmf_once_v7.1409

```

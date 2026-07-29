## BackBoardServices

> `/System/Library/PrivateFrameworks/BackBoardServices.framework/Versions/A/BackBoardServices`

```diff

-735.1.10.0.0
-  __TEXT.__text: 0x532fc
-  __TEXT.__auth_stubs: 0x740
-  __TEXT.__objc_methlist: 0x4e2c
+735.4.9.0.0
+  __TEXT.__text: 0x54650
+  __TEXT.__auth_stubs: 0x730
+  __TEXT.__objc_methlist: 0x4e44
   __TEXT.__const: 0xb4
-  __TEXT.__gcc_except_tab: 0x1cc
+  __TEXT.__gcc_except_tab: 0x1b8
   __TEXT.__cstring: 0x74d5
   __TEXT.__oslogstring: 0xc9f
   __TEXT.__ustring: 0x14
   __TEXT.__dlopen_cstrs: 0x96
-  __TEXT.__unwind_info: 0x12b0
+  __TEXT.__unwind_info: 0x1318
   __TEXT.__objc_classname: 0x105b
-  __TEXT.__objc_methname: 0x7c87
+  __TEXT.__objc_methname: 0x7ca0
   __TEXT.__objc_methtype: 0x1382
   __TEXT.__objc_stubs: 0x3e00
   __DATA_CONST.__got: 0x4d0

   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x240
   __DATA_CONST.__objc_arraydata: 0x70
-  __AUTH_CONST.__auth_got: 0x3b0
+  __AUTH_CONST.__auth_got: 0x3a8
   __AUTH_CONST.__auth_ptr: 0x10
   __AUTH_CONST.__const: 0x1490
   __AUTH_CONST.__cfstring: 0x6a60
-  __AUTH_CONST.__objc_const: 0xa368
+  __AUTH_CONST.__objc_const: 0xa3a8
   __AUTH_CONST.__objc_intobj: 0x150
   __AUTH_CONST.__objc_dictobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_floatobj: 0x10
   __AUTH.__objc_data: 0xd98
-  __DATA.__objc_ivar: 0x4d8
+  __DATA.__objc_ivar: 0x4dc
   __DATA.__data: 0x960
-  __DATA.__bss: 0x308
+  __DATA.__bss: 0x358
   __DATA_DIRTY.__objc_data: 0x1428
-  __DATA_DIRTY.__bss: 0x1d0
+  __DATA_DIRTY.__bss: 0x180
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: E974F144-2ECC-34B6-AF3C-60CCA887F86B
-  Functions: 1849
-  Symbols:   4191
+  UUID: 1BFBA7A9-B789-3FCB-9C5D-987DE4D1DEE8
+  Functions: 1852
+  Symbols:   4193
   CStrings:  0
 
Symbols:
+ -[BKSHIDEventAuthenticationMessage touchIdentifier]
+ -[BKSMutableHIDEventAuthenticationMessage setTouchIdentifier:]
+ GCC_except_table1001
+ GCC_except_table1730
+ GCC_except_table1739
+ GCC_except_table1797
+ GCC_except_table994
+ OBJC_IVAR_$_BKSHIDEventAuthenticationMessage._touchIdentifier
+ QuartzCoreLibraryCore.frameworkLibrary.7753
+ __QuartzCoreLibraryCore_block_invoke.7754
+ __block_literal_global.16.5366
+ __block_literal_global.1689
+ __block_literal_global.18.7302
+ __block_literal_global.22.5873
+ __block_literal_global.2278
+ __block_literal_global.2598
+ __block_literal_global.2809
+ __block_literal_global.31.7285
+ __block_literal_global.3194
+ __block_literal_global.3373
+ __block_literal_global.3550
+ __block_literal_global.37.8186
+ __block_literal_global.43.8188
+ __block_literal_global.4610
+ __block_literal_global.4948
+ __block_literal_global.5236
+ __block_literal_global.5357
+ __block_literal_global.5542
+ __block_literal_global.5692
+ __block_literal_global.5892
+ __block_literal_global.6065
+ __block_literal_global.6417
+ __block_literal_global.6451
+ __block_literal_global.7117
+ __block_literal_global.7304
+ __block_literal_global.7446
+ __block_literal_global.8046
+ __block_literal_global.8220
+ __block_literal_global.8421
+ audit_stringQuartzCore.7769
+ protobufSchema.onceToken.1687
+ protobufSchema.onceToken.2596
+ protobufSchema.onceToken.4945
+ protobufSchema.onceToken.7282
+ protobufSchema.onceToken.7444
+ protobufSchema.onceToken.8037
+ protobufSchema.schema.1688
+ protobufSchema.schema.2597
+ protobufSchema.schema.4946
+ protobufSchema.schema.7283
+ protobufSchema.schema.7445
+ protobufSchema.schema.8038
+ sharedInstance.__sharedInstance.8221
+ sharedInstance.onceToken.2277
+ sharedInstance.onceToken.8219
+ sharedInstance.onceToken.8408
- GCC_except_table1728
- GCC_except_table1737
- GCC_except_table1795
- GCC_except_table992
- GCC_except_table999
- QuartzCoreLibraryCore.frameworkLibrary.7752
- __QuartzCoreLibraryCore_block_invoke.7753
- __block_literal_global.16.5364
- __block_literal_global.1684
- __block_literal_global.18.7301
- __block_literal_global.22.5876
- __block_literal_global.2271
- __block_literal_global.2594
- __block_literal_global.2800
- __block_literal_global.31.7284
- __block_literal_global.3184
- __block_literal_global.3363
- __block_literal_global.3543
- __block_literal_global.37.8188
- __block_literal_global.43.8190
- __block_literal_global.4603
- __block_literal_global.4940
- __block_literal_global.5234
- __block_literal_global.5355
- __block_literal_global.5544
- __block_literal_global.5694
- __block_literal_global.5895
- __block_literal_global.6068
- __block_literal_global.6420
- __block_literal_global.6454
- __block_literal_global.7116
- __block_literal_global.7303
- __block_literal_global.7445
- __block_literal_global.8049
- __block_literal_global.8222
- __block_literal_global.8423
- _objc_retainAutoreleaseReturnValue
- audit_stringQuartzCore.7768
- protobufSchema.onceToken.1682
- protobufSchema.onceToken.2592
- protobufSchema.onceToken.4937
- protobufSchema.onceToken.7281
- protobufSchema.onceToken.7443
- protobufSchema.onceToken.8040
- protobufSchema.schema.1683
- protobufSchema.schema.2593
- protobufSchema.schema.4938
- protobufSchema.schema.7282
- protobufSchema.schema.7444
- protobufSchema.schema.8041
- sharedInstance.__sharedInstance.8223
- sharedInstance.onceToken.2270
- sharedInstance.onceToken.8221
- sharedInstance.onceToken.8410

```

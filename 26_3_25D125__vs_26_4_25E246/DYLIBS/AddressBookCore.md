## AddressBookCore

> `/System/Library/PrivateFrameworks/AddressBookCore.framework/Versions/A/AddressBookCore`

```diff

-2732.400.1.0.0
-  __TEXT.__text: 0xf00cc
-  __TEXT.__auth_stubs: 0x1060
-  __TEXT.__objc_methlist: 0x12b4c
-  __TEXT.__const: 0x1d4
-  __TEXT.__cstring: 0xc936
-  __TEXT.__gcc_except_tab: 0x414c
-  __TEXT.__oslogstring: 0x5987
+2732.500.131.1.1
+  __TEXT.__text: 0xf008c
+  __TEXT.__auth_stubs: 0x1050
+  __TEXT.__objc_methlist: 0x12b6c
+  __TEXT.__const: 0x1f4
+  __TEXT.__cstring: 0xcc22
+  __TEXT.__gcc_except_tab: 0x3f98
+  __TEXT.__oslogstring: 0x59ba
   __TEXT.__dlopen_cstrs: 0x239
-  __TEXT.__unwind_info: 0x5550
+  __TEXT.__unwind_info: 0x5880
   __TEXT.__objc_classname: 0x2d0e
-  __TEXT.__objc_methname: 0x23732
+  __TEXT.__objc_methname: 0x2374c
   __TEXT.__objc_methtype: 0x3644
   __TEXT.__objc_stubs: 0x1e280
-  __DATA_CONST.__got: 0x1820
+  __DATA_CONST.__got: 0x1818
   __DATA_CONST.__const: 0x2310
   __DATA_CONST.__objc_classlist: 0xb28
   __DATA_CONST.__objc_catlist: 0xe8
   __DATA_CONST.__objc_protolist: 0x1f0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x92b0
+  __DATA_CONST.__objc_selrefs: 0x92b8
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x698
   __DATA_CONST.__objc_arraydata: 0x148
-  __AUTH_CONST.__auth_got: 0x840
+  __AUTH_CONST.__auth_got: 0x838
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x5b20
-  __AUTH_CONST.__cfstring: 0xe340
-  __AUTH_CONST.__objc_const: 0x19f18
+  __AUTH_CONST.__cfstring: 0xe3a0
+  __AUTH_CONST.__objc_const: 0x19f90
   __AUTH_CONST.__objc_arrayobj: 0xc0
   __AUTH_CONST.__objc_intobj: 0x210
   __AUTH_CONST.__objc_dictobj: 0x78

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: A159B16D-D940-3870-A5BB-A93066040FCC
-  Functions: 7299
-  Symbols:   17929
+  UUID: 2D77E516-F457-3D75-ACDF-3C2240EC2ABF
+  Functions: 7317
+  Symbols:   17984
   CStrings:  0
 
Symbols:
+ -[ABMetadataOperationController currentChecksumForDirectory:].cold.1
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ __37-[ABAddressBook allAccountContainers]_block_invoke.549
+ __37-[ABAddressBook resetDatabaseAtPath:]_block_invoke.490
+ __37-[ABAddressBook resetDatabaseAtPath:]_block_invoke.490.cold.1
+ __37-[ABAddressBook resetDatabaseAtPath:]_block_invoke.490.cold.2
+ __37-[ABAddressBook resetDatabaseAtPath:]_block_invoke.490.cold.3
+ __37-[ABAddressBook resetDatabaseAtPath:]_block_invoke.491
+ __40+[ABAddressBook addressBookWithOptions:]_block_invoke.134
+ __42-[ABAddressBook peopleForWritableAccounts]_block_invoke.312
+ __45-[ABAddressBook refreshRecordsWithUniqueIds:]_block_invoke.481
+ __49-[ABAddressBook commonDatabaseChangedExternally:]_block_invoke.487
+ __block_literal_global.1021
+ __block_literal_global.1031
+ __block_literal_global.1074
+ __block_literal_global.1090
+ __block_literal_global.1094
+ __block_literal_global.196
+ __block_literal_global.232
+ __block_literal_global.240
+ __block_literal_global.249
+ __block_literal_global.274
+ __block_literal_global.293
+ __block_literal_global.320
+ __block_literal_global.348
+ __block_literal_global.350
+ __block_literal_global.362
+ __block_literal_global.365
+ __block_literal_global.367
+ __block_literal_global.484
+ __block_literal_global.49
+ __block_literal_global.493
+ __block_literal_global.495
+ __block_literal_global.551
+ __block_literal_global.59
+ __block_literal_global.62
+ builtInProperties.cn_once_object_8
+ builtInProperties.cn_once_token_8
+ checksumMode.cn_once_object_8
+ checksumMode.cn_once_token_8
+ operationQueue.cn_once_object_11
+ operationQueue.cn_once_token_11
+ os_log.cn_once_object_7
+ os_log.cn_once_token_7
+ valueSanitizer.cn_once_object_9
+ valueSanitizer.cn_once_token_9
- _NSFileReferenceCount
- __37-[ABAddressBook allAccountContainers]_block_invoke.543
- __37-[ABAddressBook resetDatabaseAtPath:]_block_invoke.484
- __37-[ABAddressBook resetDatabaseAtPath:]_block_invoke.484.cold.1
- __37-[ABAddressBook resetDatabaseAtPath:]_block_invoke.484.cold.2
- __37-[ABAddressBook resetDatabaseAtPath:]_block_invoke.484.cold.3
- __37-[ABAddressBook resetDatabaseAtPath:]_block_invoke.485
- __40+[ABAddressBook addressBookWithOptions:]_block_invoke.128
- __42-[ABAddressBook peopleForWritableAccounts]_block_invoke.306
- __45-[ABAddressBook refreshRecordsWithUniqueIds:]_block_invoke.475
- __49-[ABAddressBook commonDatabaseChangedExternally:]_block_invoke.481
- __block_literal_global.1015
- __block_literal_global.1025
- __block_literal_global.1068
- __block_literal_global.1084
- __block_literal_global.1088
- __block_literal_global.192
- __block_literal_global.220
- __block_literal_global.228
- __block_literal_global.243
- __block_literal_global.268
- __block_literal_global.287
- __block_literal_global.301
- __block_literal_global.314
- __block_literal_global.342
- __block_literal_global.344
- __block_literal_global.356
- __block_literal_global.359
- __block_literal_global.361
- __block_literal_global.41
- __block_literal_global.478
- __block_literal_global.487
- __block_literal_global.489
- __block_literal_global.50
- __block_literal_global.545
- __block_literal_global.60
- _objc_retainAutoreleaseReturnValue
- builtInProperties.cn_once_object_7
- builtInProperties.cn_once_token_7
- checksumMode.cn_once_object_7
- checksumMode.cn_once_token_7
- operationQueue.cn_once_object_10
- operationQueue.cn_once_token_10
- valueSanitizer.cn_once_object_8
- valueSanitizer.cn_once_token_8

```

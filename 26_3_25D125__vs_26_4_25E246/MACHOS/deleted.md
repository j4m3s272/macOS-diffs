## deleted

> `/System/Library/PrivateFrameworks/CacheDelete.framework/deleted`

```diff

-815.80.2.0.0
-  __TEXT.__text: 0x4949c
-  __TEXT.__auth_stubs: 0xdf0
-  __TEXT.__objc_stubs: 0x50c0
-  __TEXT.__objc_methlist: 0x242c
+819.100.8.0.0
+  __TEXT.__text: 0x4a630
+  __TEXT.__auth_stubs: 0xdd0
+  __TEXT.__objc_stubs: 0x5120
+  __TEXT.__objc_methlist: 0x2464
   __TEXT.__const: 0x170
-  __TEXT.__gcc_except_tab: 0x1f94
-  __TEXT.__objc_methname: 0x59a7
-  __TEXT.__cstring: 0x320d
-  __TEXT.__oslogstring: 0x614e
+  __TEXT.__gcc_except_tab: 0x1f18
+  __TEXT.__objc_methname: 0x59f3
+  __TEXT.__cstring: 0x3228
+  __TEXT.__oslogstring: 0x60fd
   __TEXT.__objc_classname: 0x387
   __TEXT.__objc_methtype: 0xcef
-  __TEXT.__unwind_info: 0xb60
-  __DATA_CONST.__auth_got: 0x708
-  __DATA_CONST.__got: 0x260
+  __TEXT.__unwind_info: 0xd00
+  __DATA_CONST.__auth_got: 0x6f8
+  __DATA_CONST.__got: 0x268
   __DATA_CONST.__auth_ptr: 0x8
   __DATA_CONST.__const: 0x1ae8
-  __DATA_CONST.__cfstring: 0x3000
+  __DATA_CONST.__cfstring: 0x3020
   __DATA_CONST.__objc_classlist: 0xe8
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x68

   __DATA_CONST.__objc_dictobj: 0x2a8
   __DATA_CONST.__objc_arrayobj: 0x198
   __DATA_CONST.__objc_doubleobj: 0x20
-  __DATA.__objc_const: 0x3708
-  __DATA.__objc_selrefs: 0x1820
+  __DATA.__objc_const: 0x3710
+  __DATA.__objc_selrefs: 0x1840
   __DATA.__objc_ivar: 0x270
   __DATA.__objc_data: 0x910
   __DATA.__data: 0x4e8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 30CADA52-8CC6-30F0-9ED5-C0F6A0A2F8EB
-  Functions: 1022
-  Symbols:   2611
+  UUID: 00531A49-616F-35A9-9514-FFB810E28E5A
+  Functions: 1024
+  Symbols:   2617
   CStrings:  0
 
Symbols:
+ -[AppContainerCaches cachesForInstalledApps]
+ -[CacheDelete queryAppContainers:replyBlock:]
+ GCC_except_table168
+ GCC_except_table171
+ GCC_except_table182
+ GCC_except_table21
+ GCC_except_table263
+ _OBJC_CLASS_$_NSNull
+ __33-[CacheDelete clientCancelPurge:]_block_invoke.542
+ __34-[CacheDelete clientSetState:key:]_block_invoke.656
+ __38-[CacheDelete clientPurge:replyBlock:]_block_invoke.532
+ __49-[CacheDelete clientPerformOperation:replyBlock:]_block_invoke.620
+ __57-[CacheDelete clientPerformPeriodicsWithInfo:completion:]_block_invoke.553
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CacheDeletePrivateClientProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CacheDeletePrivateClientProtocol
+ ___DADiskDisappearedCallback_block_invoke.1060
+ ___DADiskDisappearedCallback_block_invoke.1061
+ __block_literal_global.1004
+ __block_literal_global.1010
+ __block_literal_global.1013
+ __block_literal_global.1030
+ __block_literal_global.1033
+ __block_literal_global.1036
+ __block_literal_global.1039
+ __block_literal_global.1042
+ __block_literal_global.1046
+ __block_literal_global.1058
+ __block_literal_global.1066
+ __block_literal_global.1070
+ __block_literal_global.1074
+ __block_literal_global.953
+ __block_literal_global.959
+ __block_literal_global.963
+ __block_literal_global.966
+ __main_block_invoke.1002
+ __main_block_invoke.1028
+ __main_block_invoke.1044
+ __main_block_invoke.956
+ __main_block_invoke.964
+ __main_block_invoke_2.1006
+ __main_block_invoke_2.1031
+ __main_block_invoke_2.1048
+ __main_block_invoke_3.1007
+ __main_block_invoke_3.1034
+ __main_block_invoke_4.1037
+ __main_block_invoke_5.1040
+ __siginfo_handler_block_invoke.1067
+ __siginfo_handler_block_invoke.1071
+ _objc_msgSend$cachesForInstalledApps
+ _objc_msgSend$lastKnownTmpSize
+ _objc_msgSend$null
- GCC_except_table167
- GCC_except_table170
- GCC_except_table181
- GCC_except_table20
- GCC_except_table262
- __33-[CacheDelete clientCancelPurge:]_block_invoke.538
- __34-[CacheDelete clientSetState:key:]_block_invoke.652
- __38-[CacheDelete clientPurge:replyBlock:]_block_invoke.528
- __49-[CacheDelete clientPerformOperation:replyBlock:]_block_invoke.616
- __57-[CacheDelete clientPerformPeriodicsWithInfo:completion:]_block_invoke.549
- ___DADiskDisappearedCallback_block_invoke.1055
- ___DADiskDisappearedCallback_block_invoke.1056
- __block_literal_global.1005
- __block_literal_global.1008
- __block_literal_global.1025
- __block_literal_global.1028
- __block_literal_global.1031
- __block_literal_global.1034
- __block_literal_global.1037
- __block_literal_global.1041
- __block_literal_global.1053
- __block_literal_global.1061
- __block_literal_global.1065
- __block_literal_global.1069
- __block_literal_global.948
- __block_literal_global.954
- __block_literal_global.958
- __block_literal_global.961
- __block_literal_global.999
- __main_block_invoke.1023
- __main_block_invoke.1039
- __main_block_invoke.951
- __main_block_invoke.959
- __main_block_invoke.997
- __main_block_invoke_2.1001
- __main_block_invoke_2.1026
- __main_block_invoke_2.1043
- __main_block_invoke_3.1002
- __main_block_invoke_3.1029
- __main_block_invoke_4.1032
- __main_block_invoke_5.1035
- __siginfo_handler_block_invoke.1062
- __siginfo_handler_block_invoke.1066
- _nan
- _objc_retainAutoreleaseReturnValue

```

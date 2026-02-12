## ProactiveSupport

> `/System/Library/PrivateFrameworks/ProactiveSupport.framework/Versions/A/ProactiveSupport`

```diff

-414.0.0.0.0
-  __TEXT.__text: 0x66a28
+415.1.0.0.0
+  __TEXT.__text: 0x66cb8
   __TEXT.__auth_stubs: 0x1e90
-  __TEXT.__objc_methlist: 0x3d24
-  __TEXT.__const: 0xc6b
+  __TEXT.__objc_methlist: 0x3d74
+  __TEXT.__const: 0xcd3
   __TEXT.__objc_databytes: 0x1
   __TEXT.__swift5_typeref: 0x225
   __TEXT.__swift5_capture: 0xac

   __TEXT.__gcc_except_tab: 0x1b08
   __TEXT.__oslogstring: 0x4225
   __TEXT.__ustring: 0x13c
-  __TEXT.__unwind_info: 0x1928
+  __TEXT.__unwind_info: 0x1938
   __TEXT.__eh_frame: 0x4a8
   __TEXT.__objc_classname: 0x98b
-  __TEXT.__objc_methname: 0x8cfc
-  __TEXT.__objc_methtype: 0x1a2c
-  __TEXT.__objc_stubs: 0x5fc0
+  __TEXT.__objc_methname: 0x8daa
+  __TEXT.__objc_methtype: 0x1a71
+  __TEXT.__objc_stubs: 0x6060
   __DATA_CONST.__got: 0x630
   __DATA_CONST.__const: 0x520
   __DATA_CONST.__objc_classlist: 0x348
   __DATA_CONST.__objc_catlist: 0x48
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2288
+  __DATA_CONST.__objc_selrefs: 0x22b8
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x228
   __DATA_CONST.__objc_arraydata: 0x18

   __AUTH_CONST.__auth_ptr: 0x118
   __AUTH_CONST.__const: 0x24a8
   __AUTH_CONST.__cfstring: 0x4860
-  __AUTH_CONST.__objc_const: 0x6cd0
+  __AUTH_CONST.__objc_const: 0x6d50
   __AUTH_CONST.__objc_intobj: 0x348
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH.__objc_data: 0xfa0
   __AUTH.__data: 0x220
   __AUTH.__objc_dataobj: 0x18
-  __DATA.__objc_ivar: 0x418
+  __DATA.__objc_ivar: 0x428
   __DATA.__data: 0x9e8
   __DATA.__bss: 0x1708
   __DATA_DIRTY.__objc_data: 0x1130

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 44BCD4F7-B58A-3E30-89A9-5539FBFF1922
-  Functions: 1957
-  Symbols:   4565
+  UUID: C6705C04-A120-3B4E-A77C-50AADF61FF79
+  Functions: 1963
+  Symbols:   4580
   CStrings:  0
 
Symbols:
+ -[_PASSQLTelemetryApi sqlTelemetryContext]
+ -[_PASSQLTelemetryContext bloomHashArray]
+ -[_PASSQLTelemetryContext bloomfilter]
+ -[_PASSQLTelemetryContext filterLog:]
+ -[_PASSQLTelemetryContext initWithConnection:sqlQuery:filterPii:bloomFilter:bloomHashes:]
+ -[_PASSQLTelemetryContext initWithConnectionAndSettings:sqlQuery:filterPii:bloomFilter:bloomHashes:targetProcess:]
+ -[_PASSQLTelemetryContext sqlEventLogRaw]
+ -[_PASSqliteDatabase sqlTelemetryApi]
+ GCC_except_table1419
+ GCC_except_table1420
+ GCC_except_table1428
+ GCC_except_table1431
+ GCC_except_table1435
+ GCC_except_table1474
+ GCC_except_table1482
+ GCC_except_table1589
+ GCC_except_table1590
+ GCC_except_table1616
+ GCC_except_table1618
+ GCC_except_table1626
+ GCC_except_table1637
+ GCC_except_table1644
+ GCC_except_table1651
+ GCC_except_table1652
+ GCC_except_table1663
+ GCC_except_table1671
+ GCC_except_table1676
+ GCC_except_table1683
+ GCC_except_table1701
+ GCC_except_table1702
+ OBJC_IVAR_$__PASSQLTelemetryContext._bloomFilter
+ OBJC_IVAR_$__PASSQLTelemetryContext._bloomHashes
+ OBJC_IVAR_$__PASSqliteDatabase._bloomFilter
+ OBJC_IVAR_$__PASSqliteDatabase._hashArray
+ __33-[_PASSqliteDatabase userVersion]_block_invoke.261
+ __36-[_PASSqliteDatabase hasTableNamed:]_block_invoke.274
+ __41-[_PASSqliteDatabase valueForPragmaName:]_block_invoke.117
+ __42-[_PASSqliteDatabase languageForFTSTable:]_block_invoke.307
+ __58-[_PASSqliteDatabase vacuumWithShouldContinueBlock:error:]_block_invoke.138
+ __58-[_PASSqliteDatabase vacuumWithShouldContinueBlock:error:]_block_invoke.142
+ __Block_byref_object_copy_.3469
+ __Block_byref_object_copy_.4126
+ __Block_byref_object_dispose_.3470
+ __Block_byref_object_dispose_.4127
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.263
+ __block_literal_global.309
+ __block_literal_global.3602
+ __block_literal_global.4036
+ __block_literal_global.4132
+ __block_literal_global.4211
+ __block_literal_global.49.4037
+ __block_literal_global.63.4038
+ __block_literal_global.94
+ _objc_msgSend$bloomFilterInMemoryWithNumberOfValuesN:errorRateP:
+ _objc_msgSend$computeHashesForString:reuse:
+ _objc_msgSend$filterLog:
+ _objc_msgSend$getWithHashes:
+ _objc_msgSend$initWithConnection:sqlQuery:filterPii:bloomFilter:bloomHashes:
+ _objc_msgSend$initWithConnectionAndSettings:sqlQuery:filterPii:bloomFilter:bloomHashes:targetProcess:
+ _objc_msgSend$setWithHashes:
- -[_PASSQLTelemetryContext initWithConnection:sqlQuery:filterPii:]
- -[_PASSQLTelemetryContext initWithConnectionAndSettings:sqlQuery:filterPii:targetProcess:]
- GCC_except_table1414
- GCC_except_table1415
- GCC_except_table1418
- GCC_except_table1426
- GCC_except_table1430
- GCC_except_table1462
- GCC_except_table1476
- GCC_except_table1583
- GCC_except_table1584
- GCC_except_table1610
- GCC_except_table1612
- GCC_except_table1620
- GCC_except_table1631
- GCC_except_table1634
- GCC_except_table1638
- GCC_except_table1645
- GCC_except_table1657
- GCC_except_table1665
- GCC_except_table1670
- GCC_except_table1677
- GCC_except_table1695
- GCC_except_table1696
- __33-[_PASSqliteDatabase userVersion]_block_invoke.260
- __36-[_PASSqliteDatabase hasTableNamed:]_block_invoke.273
- __41-[_PASSqliteDatabase valueForPragmaName:]_block_invoke.116
- __42-[_PASSqliteDatabase languageForFTSTable:]_block_invoke.306
- __58-[_PASSqliteDatabase vacuumWithShouldContinueBlock:error:]_block_invoke.137
- __58-[_PASSqliteDatabase vacuumWithShouldContinueBlock:error:]_block_invoke.141
- __Block_byref_object_copy_.3470
- __Block_byref_object_copy_.4143
- __Block_byref_object_dispose_.3471
- __Block_byref_object_dispose_.4144
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.262
- __block_literal_global.308
- __block_literal_global.3635
- __block_literal_global.4054
- __block_literal_global.4149
- __block_literal_global.4221
- __block_literal_global.49.4055
- __block_literal_global.63.4056
- __block_literal_global.93.4000
- _objc_msgSend$initWithConnection:sqlQuery:filterPii:
- _objc_msgSend$initWithConnectionAndSettings:sqlQuery:filterPii:targetProcess:

```

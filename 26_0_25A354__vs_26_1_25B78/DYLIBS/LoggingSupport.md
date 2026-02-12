## LoggingSupport

> `/System/Library/PrivateFrameworks/LoggingSupport.framework/Versions/A/LoggingSupport`

```diff

-1815.0.16.0.0
-  __TEXT.__text: 0x67554
+1815.40.20.0.0
+  __TEXT.__text: 0x67f9c
   __TEXT.__auth_stubs: 0x1500
-  __TEXT.__objc_methlist: 0x3ad8
-  __TEXT.__const: 0x49f
+  __TEXT.__objc_methlist: 0x3b78
+  __TEXT.__const: 0x4a3
   __TEXT.__gcc_except_tab: 0x1260
-  __TEXT.__cstring: 0x707a
+  __TEXT.__cstring: 0x71c5
   __TEXT.__oslogstring: 0x14a0
-  __TEXT.__unwind_info: 0x12a8
-  __TEXT.__objc_classname: 0x7ce
-  __TEXT.__objc_methname: 0x7b54
-  __TEXT.__objc_methtype: 0x56a4
-  __TEXT.__objc_stubs: 0x5e20
-  __DATA_CONST.__got: 0x2d0
-  __DATA_CONST.__const: 0x1140
-  __DATA_CONST.__objc_classlist: 0x268
+  __TEXT.__unwind_info: 0x12d8
+  __TEXT.__objc_classname: 0x7e6
+  __TEXT.__objc_methname: 0x7c28
+  __TEXT.__objc_methtype: 0x56b0
+  __TEXT.__objc_stubs: 0x5f00
+  __DATA_CONST.__got: 0x308
+  __DATA_CONST.__const: 0x1160
+  __DATA_CONST.__objc_classlist: 0x270
   __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1e48
+  __DATA_CONST.__objc_selrefs: 0x1e70
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x1e8
+  __DATA_CONST.__objc_superrefs: 0x1f0
   __DATA_CONST.__objc_arraydata: 0x450
   __AUTH_CONST.__auth_got: 0xa90
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x1a88
-  __AUTH_CONST.__cfstring: 0x3760
-  __AUTH_CONST.__objc_const: 0x84a8
+  __AUTH_CONST.__const: 0x1bf8
+  __AUTH_CONST.__cfstring: 0x37c0
+  __AUTH_CONST.__objc_const: 0x85e0
   __AUTH_CONST.__objc_intobj: 0x390
   __AUTH_CONST.__objc_arrayobj: 0xa8
   __AUTH_CONST.__objc_dictobj: 0xf0
+  __AUTH.__objc_data: 0x28
   __AUTH.__os_assumes_log: 0x8
-  __DATA.__objc_ivar: 0x660
+  __DATA.__objc_ivar: 0x66c
   __DATA.__data: 0x4fc
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0x630
+  __DATA.__bss: 0x638
   __DATA.__common: 0x4
-  __DATA_DIRTY.__objc_data: 0x1810
+  __DATA_DIRTY.__objc_data: 0x1838
   __DATA_DIRTY.__bss: 0xf0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 86EBD34C-49D4-37DE-A29A-59400AF5A16D
-  Functions: 1810
-  Symbols:   4394
+  UUID: 2CEDB51B-862A-3C9C-8FD0-530CDDEFC4F5
+  Functions: 1833
+  Symbols:   4449
   CStrings:  0
 
Symbols:
+ +[_OSLogPredicateCompiler expressionForOSLogEventProxyBlock:]
+ -[OSLogEventStreamBase compiledPredicate]
+ -[OSLogEventStreamBase setCompiledPredicate:]
+ -[_OSLogPredicateCompiler .cxx_destruct]
+ -[_OSLogPredicateCompiler compileComparisonPredicate:]
+ -[_OSLogPredicateCompiler compileExpression:]
+ -[_OSLogPredicateCompiler compileKeyPathExpression:]
+ -[_OSLogPredicateCompiler compiledPredicate]
+ -[_OSLogPredicateCompiler initWithPredicate:]
+ -[_OSLogPredicateCompiler processCompoundPredicate:]
+ -[_OSLogPredicateCompiler visitPredicate:]
+ -[_OSLogPredicateCompiler visitPredicateExpression:]
+ -[_OSLogPredicateCompiler visitPredicateOperator:]
+ -[_OSLogPredicateMapper compiledPredicate]
+ GCC_except_table1007
+ GCC_except_table1010
+ GCC_except_table1016
+ GCC_except_table1026
+ GCC_except_table1029
+ GCC_except_table1114
+ GCC_except_table1123
+ GCC_except_table1131
+ GCC_except_table1148
+ GCC_except_table1162
+ GCC_except_table1165
+ GCC_except_table1166
+ GCC_except_table1167
+ GCC_except_table1168
+ GCC_except_table1178
+ GCC_except_table1334
+ GCC_except_table1396
+ GCC_except_table1436
+ GCC_except_table1557
+ GCC_except_table1577
+ GCC_except_table1582
+ GCC_except_table1584
+ GCC_except_table1655
+ GCC_except_table1656
+ GCC_except_table1664
+ GCC_except_table1667
+ GCC_except_table371
+ GCC_except_table376
+ GCC_except_table422
+ GCC_except_table494
+ GCC_except_table518
+ GCC_except_table535
+ GCC_except_table564
+ GCC_except_table700
+ GCC_except_table708
+ GCC_except_table714
+ GCC_except_table716
+ GCC_except_table717
+ GCC_except_table767
+ GCC_except_table770
+ GCC_except_table886
+ GCC_except_table937
+ GCC_except_table938
+ OBJC_IVAR_$_OSLogEventStreamBase._compiledPredicate
+ OBJC_IVAR_$__OSLogPredicateCompiler._compiledPredicate
+ OBJC_IVAR_$__OSLogPredicateCompiler._stack
+ OBJC_IVAR_$__OSLogPredicateMapper._compiledPredicate
+ _OBJC_CLASS_$__OSLogPredicateCompiler
+ _OBJC_METACLASS_$__OSLogPredicateCompiler
+ _OSLogEventUnpackChunk.4040
+ _OSLogEventUnpackChunk.4462
+ __Block_byref_object_copy_.1019
+ __Block_byref_object_copy_.2782
+ __Block_byref_object_copy_.3036
+ __Block_byref_object_copy_.4074
+ __Block_byref_object_copy_.4467
+ __Block_byref_object_dispose_.1020
+ __Block_byref_object_dispose_.2783
+ __Block_byref_object_dispose_.3037
+ __Block_byref_object_dispose_.4075
+ __Block_byref_object_dispose_.4468
+ __OBJC_$_CLASS_METHODS__OSLogPredicateCompiler
+ __OBJC_$_INSTANCE_METHODS__OSLogPredicateCompiler
+ __OBJC_$_INSTANCE_VARIABLES__OSLogPredicateCompiler
+ __OBJC_$_PROP_LIST__OSLogPredicateCompiler
+ __OBJC_CLASS_PROTOCOLS_$__OSLogPredicateCompiler
+ __OBJC_CLASS_RO_$__OSLogPredicateCompiler
+ __OBJC_METACLASS_RO_$__OSLogPredicateCompiler
+ ___52-[_OSLogPredicateCompiler compileKeyPathExpression:]_block_invoke
+ ___52-[_OSLogPredicateCompiler compileKeyPathExpression:]_block_invoke_10
+ ___52-[_OSLogPredicateCompiler compileKeyPathExpression:]_block_invoke_2
+ ___52-[_OSLogPredicateCompiler compileKeyPathExpression:]_block_invoke_3
+ ___52-[_OSLogPredicateCompiler compileKeyPathExpression:]_block_invoke_4
+ ___52-[_OSLogPredicateCompiler compileKeyPathExpression:]_block_invoke_5
+ ___52-[_OSLogPredicateCompiler compileKeyPathExpression:]_block_invoke_6
+ ___52-[_OSLogPredicateCompiler compileKeyPathExpression:]_block_invoke_7
+ ___52-[_OSLogPredicateCompiler compileKeyPathExpression:]_block_invoke_8
+ ___52-[_OSLogPredicateCompiler compileKeyPathExpression:]_block_invoke_9
+ ___61+[_OSLogPredicateCompiler expressionForOSLogEventProxyBlock:]_block_invoke
+ ___block_descriptor_32_e25_16?0"OSLogEventProxy"8l
+ ___block_descriptor_56_e8_32bs_e44_32?08"NSArray"16"NSMutableDictionary"24l
+ __block_descriptor_tmp.1098
+ __block_descriptor_tmp.1274
+ __block_descriptor_tmp.20.1096
+ __block_descriptor_tmp.20.3222
+ __block_descriptor_tmp.2570
+ __block_descriptor_tmp.29.3405
+ __block_descriptor_tmp.3153
+ __block_descriptor_tmp.3430
+ __block_descriptor_tmp.4.3437
+ __block_descriptor_tmp.78.3449
+ __block_descriptor_tmp.86.3438
+ __block_literal_global.1071
+ __block_literal_global.1079
+ __block_literal_global.1272
+ __block_literal_global.1645
+ __block_literal_global.189
+ __block_literal_global.2182
+ __block_literal_global.223
+ __block_literal_global.2289
+ __block_literal_global.244
+ __block_literal_global.259
+ __block_literal_global.2684
+ __block_literal_global.2931
+ __block_literal_global.3391
+ __block_literal_global.3397
+ __block_literal_global.341
+ __block_literal_global.416
+ __block_literal_global.4320
+ __block_literal_global.4496
+ __block_literal_global.461
+ __block_literal_global.466
+ __block_literal_global.471
+ __block_literal_global.473
+ __block_literal_global.475
+ __block_literal_global.477
+ __block_literal_global.479
+ __block_literal_global.484
+ __block_literal_global.489
+ __block_literal_global.494
+ __block_literal_global.509
+ __block_literal_global.524
+ __block_literal_global.605
+ __block_literal_global.781
+ __block_literal_global.9.1646
+ __enumerateAndDecompressSubchunk_block_invoke.3577
+ __knownSimulatorsLock
+ _objc_msgSend$compileComparisonPredicate:
+ _objc_msgSend$compileExpression:
+ _objc_msgSend$compileKeyPathExpression:
+ _objc_msgSend$compiledPredicate
+ _objc_msgSend$conformsToProtocol:
+ _objc_msgSend$expressionForBlock:arguments:
+ _objc_msgSend$expressionForOSLogEventProxyBlock:
+ enumerateAndDecompressSubchunk.3576
+ mapLeftExpression:andRightExpression:.keypathMaps.521
+ mapLeftExpression:andRightExpression:.once.522
+ validKeyPaths.once.507
- -[OSLogEventProxy _tracepoint_id]
- -[OSLogEventProxy set_tracepoint_id:]
- GCC_except_table1003
- GCC_except_table1006
- GCC_except_table1091
- GCC_except_table1100
- GCC_except_table1108
- GCC_except_table1125
- GCC_except_table1139
- GCC_except_table1142
- GCC_except_table1143
- GCC_except_table1144
- GCC_except_table1145
- GCC_except_table1155
- GCC_except_table1311
- GCC_except_table1350
- GCC_except_table1413
- GCC_except_table1534
- GCC_except_table1554
- GCC_except_table1559
- GCC_except_table1561
- GCC_except_table1632
- GCC_except_table1633
- GCC_except_table1641
- GCC_except_table1644
- GCC_except_table373
- GCC_except_table378
- GCC_except_table424
- GCC_except_table496
- GCC_except_table520
- GCC_except_table537
- GCC_except_table566
- GCC_except_table678
- GCC_except_table686
- GCC_except_table692
- GCC_except_table694
- GCC_except_table695
- GCC_except_table745
- GCC_except_table748
- GCC_except_table862
- GCC_except_table914
- GCC_except_table915
- GCC_except_table984
- GCC_except_table987
- GCC_except_table993
- OBJC_IVAR_$_OSLogEventProxy._tracepoint_id
- _OSLogEventUnpackChunk.4010
- _OSLogEventUnpackChunk.4426
- __Block_byref_object_copy_.2723
- __Block_byref_object_copy_.3009
- __Block_byref_object_copy_.4044
- __Block_byref_object_copy_.4431
- __Block_byref_object_copy_.963
- __Block_byref_object_dispose_.2724
- __Block_byref_object_dispose_.3010
- __Block_byref_object_dispose_.4045
- __Block_byref_object_dispose_.4432
- __Block_byref_object_dispose_.964
- __block_descriptor_tmp.1044
- __block_descriptor_tmp.1222
- __block_descriptor_tmp.20.1042
- __block_descriptor_tmp.20.3200
- __block_descriptor_tmp.2509
- __block_descriptor_tmp.29.3380
- __block_descriptor_tmp.3131
- __block_descriptor_tmp.3405
- __block_descriptor_tmp.4.3412
- __block_descriptor_tmp.78.3424
- __block_descriptor_tmp.86.3413
- __block_literal_global.1017
- __block_literal_global.1025
- __block_literal_global.1220
- __block_literal_global.1586
- __block_literal_global.188
- __block_literal_global.2124
- __block_literal_global.222
- __block_literal_global.2233
- __block_literal_global.243
- __block_literal_global.258
- __block_literal_global.2625
- __block_literal_global.2871
- __block_literal_global.3366
- __block_literal_global.337
- __block_literal_global.3372
- __block_literal_global.403
- __block_literal_global.4284
- __block_literal_global.443
- __block_literal_global.4460
- __block_literal_global.458
- __block_literal_global.594
- __block_literal_global.731
- __block_literal_global.9.1587
- __enumerateAndDecompressSubchunk_block_invoke.3552
- enumerateAndDecompressSubchunk.3551
- mapLeftExpression:andRightExpression:.keypathMaps.455
- mapLeftExpression:andRightExpression:.once.456
- validKeyPaths.once.441

```

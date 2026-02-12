## SpeakerRecognition

> `/System/Library/PrivateFrameworks/SpeakerRecognition.framework/Versions/A/SpeakerRecognition`

```diff

-3510.3.1.0.0
-  __TEXT.__text: 0x94a44
+3515.11.1.0.0
+  __TEXT.__text: 0x9508c
   __TEXT.__auth_stubs: 0x1120
-  __TEXT.__objc_methlist: 0x6598
+  __TEXT.__objc_methlist: 0x65c0
   __TEXT.__const: 0x528
   __TEXT.__cstring: 0xfb94
   __TEXT.__swift5_typeref: 0xea

   __TEXT.__swift5_fieldmd: 0x128
   __TEXT.__swift5_reflstr: 0x18a
   __TEXT.__swift5_types: 0x10
-  __TEXT.__gcc_except_tab: 0x27b4
+  __TEXT.__gcc_except_tab: 0x280c
   __TEXT.__oslogstring: 0xc29c
-  __TEXT.__unwind_info: 0x18a0
+  __TEXT.__unwind_info: 0x18c0
   __TEXT.__objc_classname: 0xe32
-  __TEXT.__objc_methname: 0x112dd
-  __TEXT.__objc_methtype: 0x2436
-  __TEXT.__objc_stubs: 0x9f60
+  __TEXT.__objc_methname: 0x11338
+  __TEXT.__objc_methtype: 0x2460
+  __TEXT.__objc_stubs: 0x9fc0
   __DATA_CONST.__got: 0x9b8
   __DATA_CONST.__const: 0x790
   __DATA_CONST.__objc_classlist: 0x2e8
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x138
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x39b8
+  __DATA_CONST.__objc_selrefs: 0x39c8
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x218
   __DATA_CONST.__objc_arraydata: 0x3c0
   __AUTH_CONST.__auth_got: 0x8a8
   __AUTH_CONST.__auth_ptr: 0x50
-  __AUTH_CONST.__const: 0x1cf0
+  __AUTH_CONST.__const: 0x1d80
   __AUTH_CONST.__cfstring: 0x53a0
-  __AUTH_CONST.__objc_const: 0xad18
+  __AUTH_CONST.__objc_const: 0xad20
   __AUTH_CONST.__objc_dictobj: 0x960
   __AUTH_CONST.__objc_intobj: 0x150
   __AUTH_CONST.__objc_floatobj: 0x20

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: B2C4417F-66F0-335D-A727-2C6C9BC04EC9
-  Functions: 2446
-  Symbols:   5934
+  UUID: CC2C9FAA-5564-3F89-B3B0-D4BB2FB4C006
+  Functions: 2452
+  Symbols:   5948
   CStrings:  0
 
Symbols:
+ -[SSRVTUITrainingMessageHandler updateTrainingManagerViaXPCForDevice:trainingDeviceUUIDList:withCompletion:]
+ -[SSRVTUITrainingServiceClient updateTrainingManagerViaXPCForDevice:trainingDeviceUUIDList:withCompletion:]
+ GCC_except_table1059
+ GCC_except_table1083
+ GCC_except_table1137
+ GCC_except_table1141
+ GCC_except_table1159
+ GCC_except_table1249
+ GCC_except_table1250
+ GCC_except_table1252
+ GCC_except_table1271
+ GCC_except_table1275
+ GCC_except_table1284
+ GCC_except_table1300
+ GCC_except_table1361
+ GCC_except_table1368
+ GCC_except_table1399
+ GCC_except_table1412
+ GCC_except_table1457
+ GCC_except_table1472
+ GCC_except_table1488
+ GCC_except_table1495
+ GCC_except_table1567
+ GCC_except_table1678
+ GCC_except_table1693
+ GCC_except_table1705
+ GCC_except_table1715
+ GCC_except_table1720
+ GCC_except_table1737
+ GCC_except_table1741
+ GCC_except_table1750
+ GCC_except_table1765
+ GCC_except_table1838
+ GCC_except_table1842
+ GCC_except_table1883
+ GCC_except_table1918
+ GCC_except_table1983
+ GCC_except_table1994
+ GCC_except_table2003
+ GCC_except_table2014
+ GCC_except_table2024
+ GCC_except_table2043
+ GCC_except_table361
+ GCC_except_table373
+ GCC_except_table378
+ GCC_except_table455
+ GCC_except_table509
+ GCC_except_table513
+ GCC_except_table528
+ GCC_except_table541
+ GCC_except_table614
+ GCC_except_table624
+ GCC_except_table628
+ GCC_except_table717
+ GCC_except_table746
+ GCC_except_table798
+ GCC_except_table840
+ GCC_except_table847
+ GCC_except_table877
+ GCC_except_table880
+ GCC_except_table967
+ GCC_except_table970
+ GCC_except_table972
+ GCC_except_table973
+ GCC_except_table976
+ GCC_except_table977
+ GCC_except_table979
+ GCC_except_table982
+ __37-[SSRVTUITrainingManager audioSource]_block_invoke.99
+ __43-[SSRVTUITrainingServiceClient _connection]_block_invoke.28
+ __46-[SSRVTUITrainingManager cancelTrainingForID:]_block_invoke.92
+ __48-[SSRVTUITrainingManager cleanupWithCompletion:]_block_invoke.42
+ __48-[SSRVTUITrainingManager cleanupWithCompletion:]_block_invoke.48
+ __48-[SSRVTUITrainingManager cleanupWithCompletion:]_block_invoke.49
+ __48-[SSRVTUITrainingManager cleanupWithCompletion:]_block_invoke_2.41
+ __48-[SSRVTUITrainingManager prepareWithCompletion:]_block_invoke.31
+ __48-[SSRVTUITrainingManager prepareWithCompletion:]_block_invoke_2.32
+ __55-[SSRVTUITrainingManager playSoundEffectWithAudioTone:]_block_invoke.89
+ __80-[SSRVTUITrainingManager updateTrainingManagerForDevice:trainingDeviceUUIDList:]_block_invoke.16
+ __82-[SSRVTUITrainingManager trainUtterance:shouldUseASR:mhUUID:completionWithResult:]_block_invoke.55
+ __82-[SSRVTUITrainingManager trainUtterance:shouldUseASR:mhUUID:completionWithResult:]_block_invoke_2.56
+ __Block_byref_object_copy_.1069
+ __Block_byref_object_copy_.1214
+ __Block_byref_object_copy_.1846
+ __Block_byref_object_copy_.2082
+ __Block_byref_object_copy_.2945
+ __Block_byref_object_copy_.3516
+ __Block_byref_object_copy_.3666
+ __Block_byref_object_copy_.3837
+ __Block_byref_object_copy_.4628
+ __Block_byref_object_copy_.4956
+ __Block_byref_object_copy_.5156
+ __Block_byref_object_copy_.5245
+ __Block_byref_object_copy_.5457
+ __Block_byref_object_copy_.5662
+ __Block_byref_object_copy_.6509
+ __Block_byref_object_copy_.6946
+ __Block_byref_object_copy_.7063
+ __Block_byref_object_copy_.7287
+ __Block_byref_object_copy_.7646
+ __Block_byref_object_copy_.831
+ __Block_byref_object_copy_.8480
+ __Block_byref_object_dispose_.1070
+ __Block_byref_object_dispose_.1215
+ __Block_byref_object_dispose_.1847
+ __Block_byref_object_dispose_.2083
+ __Block_byref_object_dispose_.2946
+ __Block_byref_object_dispose_.3517
+ __Block_byref_object_dispose_.3667
+ __Block_byref_object_dispose_.3838
+ __Block_byref_object_dispose_.4629
+ __Block_byref_object_dispose_.4957
+ __Block_byref_object_dispose_.5157
+ __Block_byref_object_dispose_.5246
+ __Block_byref_object_dispose_.5458
+ __Block_byref_object_dispose_.5663
+ __Block_byref_object_dispose_.6510
+ __Block_byref_object_dispose_.6947
+ __Block_byref_object_dispose_.7064
+ __Block_byref_object_dispose_.7288
+ __Block_byref_object_dispose_.7647
+ __Block_byref_object_dispose_.832
+ __Block_byref_object_dispose_.8481
+ ___107-[SSRVTUITrainingServiceClient updateTrainingManagerViaXPCForDevice:trainingDeviceUUIDList:withCompletion:]_block_invoke
+ ___107-[SSRVTUITrainingServiceClient updateTrainingManagerViaXPCForDevice:trainingDeviceUUIDList:withCompletion:]_block_invoke_2
+ ___80-[SSRVTUITrainingManager updateTrainingManagerForDevice:trainingDeviceUUIDList:]_block_invoke_2
+ ___block_descriptor_40_e8_32r_e17_v16?0"NSError"8l
+ ___block_descriptor_48_e8_32s40r_e17_v16?0"NSError"8l
+ ___block_descriptor_72_e8_32s40s48s56r_e5_v8?0l
+ __block_literal_global.1578
+ __block_literal_global.1869
+ __block_literal_global.2829
+ __block_literal_global.3689
+ __block_literal_global.3750
+ __block_literal_global.4296
+ __block_literal_global.4676
+ __block_literal_global.47
+ __block_literal_global.5751
+ __block_literal_global.5958
+ __block_literal_global.6565
+ __block_literal_global.7072
+ __block_literal_global.7321
+ __block_literal_global.7526
+ __block_literal_global.7844
+ __block_literal_global.8088
+ __block_literal_global.8785
+ __block_literal_global.9143
+ _objc_msgSend$setWithObject:
+ _objc_msgSend$updateTrainingManagerForDevice:trainingDeviceUUIDList:
+ _objc_msgSend$updateTrainingManagerViaXPCForDevice:trainingDeviceUUIDList:withCompletion:
+ sharedInstance.onceToken.1577
+ sharedInstance.onceToken.3749
+ sharedInstance.onceToken.7843
+ sharedManager.onceToken.7320
- GCC_except_table1051
- GCC_except_table1075
- GCC_except_table1131
- GCC_except_table1135
- GCC_except_table1153
- GCC_except_table1243
- GCC_except_table1244
- GCC_except_table1246
- GCC_except_table1265
- GCC_except_table1269
- GCC_except_table1278
- GCC_except_table1288
- GCC_except_table1349
- GCC_except_table1362
- GCC_except_table1393
- GCC_except_table1406
- GCC_except_table1451
- GCC_except_table1466
- GCC_except_table1482
- GCC_except_table1489
- GCC_except_table1561
- GCC_except_table1666
- GCC_except_table1687
- GCC_except_table1699
- GCC_except_table1709
- GCC_except_table1714
- GCC_except_table1731
- GCC_except_table1735
- GCC_except_table1744
- GCC_except_table1759
- GCC_except_table1832
- GCC_except_table1836
- GCC_except_table1877
- GCC_except_table1912
- GCC_except_table1977
- GCC_except_table1988
- GCC_except_table1997
- GCC_except_table2008
- GCC_except_table2018
- GCC_except_table2037
- GCC_except_table366
- GCC_except_table371
- GCC_except_table450
- GCC_except_table504
- GCC_except_table508
- GCC_except_table523
- GCC_except_table536
- GCC_except_table608
- GCC_except_table616
- GCC_except_table618
- GCC_except_table711
- GCC_except_table790
- GCC_except_table832
- GCC_except_table839
- GCC_except_table869
- GCC_except_table872
- GCC_except_table951
- GCC_except_table952
- GCC_except_table955
- GCC_except_table958
- GCC_except_table961
- GCC_except_table962
- GCC_except_table964
- GCC_except_table965
- __37-[SSRVTUITrainingManager audioSource]_block_invoke.95
- __43-[SSRVTUITrainingServiceClient _connection]_block_invoke.25
- __46-[SSRVTUITrainingManager cancelTrainingForID:]_block_invoke.88
- __48-[SSRVTUITrainingManager cleanupWithCompletion:]_block_invoke.36
- __48-[SSRVTUITrainingManager cleanupWithCompletion:]_block_invoke.38
- __48-[SSRVTUITrainingManager cleanupWithCompletion:]_block_invoke.41
- __48-[SSRVTUITrainingManager cleanupWithCompletion:]_block_invoke_2.37
- __48-[SSRVTUITrainingManager prepareWithCompletion:]_block_invoke.27
- __48-[SSRVTUITrainingManager prepareWithCompletion:]_block_invoke_2.28
- __55-[SSRVTUITrainingManager playSoundEffectWithAudioTone:]_block_invoke.85
- __82-[SSRVTUITrainingManager trainUtterance:shouldUseASR:mhUUID:completionWithResult:]_block_invoke.51
- __82-[SSRVTUITrainingManager trainUtterance:shouldUseASR:mhUUID:completionWithResult:]_block_invoke_2.52
- __Block_byref_object_copy_.1056
- __Block_byref_object_copy_.1202
- __Block_byref_object_copy_.1857
- __Block_byref_object_copy_.2079
- __Block_byref_object_copy_.2941
- __Block_byref_object_copy_.3513
- __Block_byref_object_copy_.3663
- __Block_byref_object_copy_.3832
- __Block_byref_object_copy_.4619
- __Block_byref_object_copy_.4942
- __Block_byref_object_copy_.5139
- __Block_byref_object_copy_.5228
- __Block_byref_object_copy_.5440
- __Block_byref_object_copy_.5645
- __Block_byref_object_copy_.6489
- __Block_byref_object_copy_.6927
- __Block_byref_object_copy_.7044
- __Block_byref_object_copy_.7268
- __Block_byref_object_copy_.7637
- __Block_byref_object_copy_.838
- __Block_byref_object_copy_.8471
- __Block_byref_object_dispose_.1057
- __Block_byref_object_dispose_.1203
- __Block_byref_object_dispose_.1858
- __Block_byref_object_dispose_.2080
- __Block_byref_object_dispose_.2942
- __Block_byref_object_dispose_.3514
- __Block_byref_object_dispose_.3664
- __Block_byref_object_dispose_.3833
- __Block_byref_object_dispose_.4620
- __Block_byref_object_dispose_.4943
- __Block_byref_object_dispose_.5140
- __Block_byref_object_dispose_.5229
- __Block_byref_object_dispose_.5441
- __Block_byref_object_dispose_.5646
- __Block_byref_object_dispose_.6490
- __Block_byref_object_dispose_.6928
- __Block_byref_object_dispose_.7045
- __Block_byref_object_dispose_.7269
- __Block_byref_object_dispose_.7638
- __Block_byref_object_dispose_.839
- __Block_byref_object_dispose_.8472
- __block_literal_global.1567
- __block_literal_global.1865
- __block_literal_global.2831
- __block_literal_global.3686
- __block_literal_global.3747
- __block_literal_global.4292
- __block_literal_global.43
- __block_literal_global.4667
- __block_literal_global.5734
- __block_literal_global.5938
- __block_literal_global.6546
- __block_literal_global.7053
- __block_literal_global.7302
- __block_literal_global.7517
- __block_literal_global.7836
- __block_literal_global.8078
- __block_literal_global.8776
- __block_literal_global.9137
- sharedInstance.onceToken.1566
- sharedInstance.onceToken.3746
- sharedInstance.onceToken.7835
- sharedManager.onceToken.7301

```

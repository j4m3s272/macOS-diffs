## HomeKitBackingStore

> `/System/Library/PrivateFrameworks/HomeKitBackingStore.framework/Versions/A/HomeKitBackingStore`

```diff

-1349.1.3.4.1
-  __TEXT.__text: 0x9ac5c
+1371.2.9.0.0
+  __TEXT.__text: 0x9acd8
   __TEXT.__auth_stubs: 0x6d0
   __TEXT.__objc_methlist: 0x54bc
   __TEXT.__const: 0xd8
-  __TEXT.__gcc_except_tab: 0x52b4
-  __TEXT.__cstring: 0x7423
-  __TEXT.__oslogstring: 0xd2c9
-  __TEXT.__unwind_info: 0x1eb0
+  __TEXT.__gcc_except_tab: 0x52e8
+  __TEXT.__cstring: 0x7437
+  __TEXT.__oslogstring: 0xd3c8
+  __TEXT.__unwind_info: 0x1e98
   __TEXT.__objc_classname: 0xedc
-  __TEXT.__objc_methname: 0xd0c5
-  __TEXT.__objc_methtype: 0x197d
-  __TEXT.__objc_stubs: 0x9ae0
+  __TEXT.__objc_methname: 0xd0f2
+  __TEXT.__objc_methtype: 0x19a0
+  __TEXT.__objc_stubs: 0x9b00
   __DATA_CONST.__got: 0x580
   __DATA_CONST.__const: 0x820
   __DATA_CONST.__objc_classlist: 0x380

   __DATA_CONST.__objc_superrefs: 0x2d0
   __DATA_CONST.__objc_arraydata: 0xa8
   __AUTH_CONST.__auth_got: 0x378
-  __AUTH_CONST.__const: 0x3130
-  __AUTH_CONST.__cfstring: 0x45a0
+  __AUTH_CONST.__const: 0x30d0
+  __AUTH_CONST.__cfstring: 0x45c0
   __AUTH_CONST.__objc_const: 0xae28
   __AUTH_CONST.__objc_intobj: 0x1e0
   __AUTH_CONST.__objc_arrayobj: 0x60

   __AUTH.__objc_data: 0x5f0
   __DATA.__objc_ivar: 0x5c4
   __DATA.__data: 0x910
-  __DATA.__bss: 0x90
+  __DATA.__bss: 0xb0
   __DATA_DIRTY.__objc_data: 0x1d10
-  __DATA_DIRTY.__bss: 0x1d0
+  __DATA_DIRTY.__bss: 0x1b0
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreLocation.framework/Versions/A/CoreLocation

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 9A879DA6-F346-3796-8423-B9A1B30442AD
-  Functions: 2208
-  Symbols:   5818
+  UUID: 394662A8-7F52-3134-9D47-56EBCBBA9491
+  Functions: 2203
+  Symbols:   5813
   CStrings:  0
 
Symbols:
+ -[HMBCloudZone _startUpWithLocalZone:]
+ -[HMBCloudZone retryStartupWithCloudDatabase:afterError:retryBlock:]
+ -[HMBLocalZone(Process) triggerProcessForBlockRow:]
+ -[HMBModelCloudReference referencedModelOfType:fromCloudZone:allowExternalFetch:]
+ -[HMBModelReference referencedModelOfType:fromLocalZone:error:]
+ GCC_except_table1004
+ GCC_except_table1010
+ GCC_except_table1011
+ GCC_except_table1018
+ GCC_except_table1021
+ GCC_except_table1031
+ GCC_except_table1032
+ GCC_except_table1043
+ GCC_except_table1053
+ GCC_except_table1054
+ GCC_except_table1060
+ GCC_except_table1063
+ GCC_except_table1092
+ GCC_except_table1100
+ GCC_except_table1108
+ GCC_except_table1118
+ GCC_except_table1212
+ GCC_except_table1236
+ GCC_except_table1243
+ GCC_except_table1244
+ GCC_except_table1245
+ GCC_except_table1326
+ GCC_except_table1328
+ GCC_except_table1358
+ GCC_except_table1366
+ GCC_except_table1368
+ GCC_except_table1370
+ GCC_except_table1372
+ GCC_except_table1400
+ GCC_except_table1404
+ GCC_except_table1406
+ GCC_except_table1407
+ GCC_except_table1408
+ GCC_except_table1424
+ GCC_except_table1426
+ GCC_except_table1433
+ GCC_except_table1434
+ GCC_except_table1437
+ GCC_except_table1446
+ GCC_except_table1465
+ GCC_except_table1477
+ GCC_except_table1483
+ GCC_except_table1546
+ GCC_except_table1547
+ GCC_except_table1557
+ GCC_except_table1558
+ GCC_except_table1559
+ GCC_except_table1574
+ GCC_except_table1609
+ GCC_except_table1611
+ GCC_except_table1635
+ GCC_except_table1645
+ GCC_except_table1651
+ GCC_except_table1657
+ GCC_except_table1677
+ GCC_except_table1681
+ GCC_except_table1685
+ GCC_except_table1687
+ GCC_except_table1689
+ GCC_except_table1691
+ GCC_except_table1693
+ GCC_except_table1695
+ GCC_except_table1767
+ GCC_except_table1768
+ GCC_except_table1769
+ GCC_except_table1771
+ GCC_except_table1797
+ GCC_except_table1801
+ GCC_except_table1803
+ GCC_except_table1813
+ GCC_except_table1834
+ GCC_except_table1844
+ GCC_except_table1846
+ GCC_except_table1848
+ GCC_except_table1850
+ GCC_except_table1852
+ GCC_except_table1859
+ GCC_except_table1878
+ GCC_except_table1881
+ GCC_except_table1890
+ GCC_except_table1892
+ GCC_except_table1894
+ GCC_except_table1900
+ GCC_except_table1904
+ GCC_except_table1906
+ GCC_except_table1908
+ GCC_except_table1910
+ GCC_except_table1917
+ GCC_except_table1919
+ GCC_except_table1930
+ GCC_except_table1934
+ GCC_except_table1936
+ GCC_except_table1938
+ GCC_except_table1940
+ GCC_except_table1946
+ GCC_except_table1985
+ GCC_except_table1988
+ GCC_except_table1996
+ GCC_except_table2000
+ GCC_except_table2003
+ GCC_except_table2006
+ GCC_except_table2009
+ GCC_except_table2012
+ GCC_except_table2015
+ GCC_except_table2018
+ GCC_except_table2025
+ GCC_except_table2027
+ GCC_except_table2034
+ GCC_except_table2036
+ GCC_except_table2038
+ GCC_except_table2040
+ GCC_except_table2042
+ GCC_except_table2044
+ GCC_except_table2046
+ GCC_except_table2048
+ GCC_except_table2168
+ GCC_except_table2169
+ GCC_except_table2172
+ GCC_except_table2178
+ GCC_except_table2181
+ GCC_except_table2199
+ GCC_except_table2201
+ GCC_except_table246
+ GCC_except_table259
+ GCC_except_table277
+ GCC_except_table377
+ GCC_except_table379
+ GCC_except_table386
+ GCC_except_table447
+ GCC_except_table481
+ GCC_except_table499
+ GCC_except_table508
+ GCC_except_table509
+ GCC_except_table510
+ GCC_except_table537
+ GCC_except_table549
+ GCC_except_table616
+ GCC_except_table626
+ GCC_except_table644
+ GCC_except_table655
+ GCC_except_table707
+ GCC_except_table753
+ GCC_except_table773
+ GCC_except_table774
+ GCC_except_table778
+ GCC_except_table780
+ GCC_except_table798
+ GCC_except_table805
+ GCC_except_table807
+ GCC_except_table811
+ GCC_except_table813
+ GCC_except_table863
+ GCC_except_table865
+ GCC_except_table913
+ GCC_except_table915
+ GCC_except_table930
+ GCC_except_table931
+ GCC_except_table953
+ GCC_except_table954
+ GCC_except_table991
+ __38-[HMBCloudZone _startUpWithLocalZone:]_block_invoke.58
+ __38-[HMBCloudZone _startUpWithLocalZone:]_block_invoke.59
+ __38-[HMBCloudZone _startUpWithLocalZone:]_block_invoke.62
+ __44-[HMBCloudZone _startUpWithPublicLocalZone:]_block_invoke.70
+ __49-[HMBLocalZone(Process) queueIncompleteProcesses]_block_invoke.84
+ __56-[HMBLocalZone(Process) _processItemsForBlockRow:error:]_block_invoke.103
+ __Block_byref_object_copy_.1735
+ __Block_byref_object_copy_.1810
+ __Block_byref_object_copy_.1992
+ __Block_byref_object_copy_.2238
+ __Block_byref_object_copy_.2635
+ __Block_byref_object_copy_.3449
+ __Block_byref_object_copy_.4067
+ __Block_byref_object_copy_.4630
+ __Block_byref_object_copy_.5305
+ __Block_byref_object_copy_.5522
+ __Block_byref_object_copy_.6511
+ __Block_byref_object_copy_.6646
+ __Block_byref_object_copy_.6736
+ __Block_byref_object_copy_.686
+ __Block_byref_object_copy_.6947
+ __Block_byref_object_copy_.7589
+ __Block_byref_object_copy_.7770
+ __Block_byref_object_copy_.8038
+ __Block_byref_object_dispose_.1736
+ __Block_byref_object_dispose_.1811
+ __Block_byref_object_dispose_.1993
+ __Block_byref_object_dispose_.2239
+ __Block_byref_object_dispose_.2636
+ __Block_byref_object_dispose_.3450
+ __Block_byref_object_dispose_.4068
+ __Block_byref_object_dispose_.4631
+ __Block_byref_object_dispose_.5306
+ __Block_byref_object_dispose_.5523
+ __Block_byref_object_dispose_.6512
+ __Block_byref_object_dispose_.6647
+ __Block_byref_object_dispose_.6737
+ __Block_byref_object_dispose_.687
+ __Block_byref_object_dispose_.6948
+ __Block_byref_object_dispose_.7590
+ __Block_byref_object_dispose_.7771
+ __Block_byref_object_dispose_.8039
+ ___38-[HMBCloudZone _startUpWithLocalZone:]_block_invoke
+ ___38-[HMBCloudZone _startUpWithLocalZone:]_block_invoke_2
+ ___51-[HMBLocalZone(Process) triggerProcessForBlockRow:]_block_invoke
+ ____fetchNextBatch_block_invoke.5308
+ ____fetchNextBatch_block_invoke_2.5311
+ ____finishEnqueueForOutput_block_invoke.148
+ ___block_descriptor_48_e8_32s_e5_v8?0l
+ ___block_descriptor_56_e8_32s40w_e5_v8?0l
+ __block_literal_global.12.3040
+ __block_literal_global.12.6447
+ __block_literal_global.1278
+ __block_literal_global.2068
+ __block_literal_global.2138
+ __block_literal_global.2230
+ __block_literal_global.2367
+ __block_literal_global.2746
+ __block_literal_global.2923
+ __block_literal_global.3047
+ __block_literal_global.3127
+ __block_literal_global.3288
+ __block_literal_global.3467
+ __block_literal_global.3841
+ __block_literal_global.39.5249
+ __block_literal_global.3953
+ __block_literal_global.4180
+ __block_literal_global.4259
+ __block_literal_global.5204
+ __block_literal_global.6455
+ __block_literal_global.6545
+ __block_literal_global.6648
+ __block_literal_global.6869
+ __block_literal_global.6951
+ __block_literal_global.7162
+ __block_literal_global.7507
+ __block_literal_global.7594
+ __block_literal_global.7797
+ __block_literal_global.807
+ __block_literal_global.8462
+ __block_literal_global.8606
+ __block_literal_global.965
+ _objc_msgSend$_startUpWithLocalZone:
+ _objc_msgSend$referencedModelOfType:fromLocalZone:error:
+ _objc_msgSend$retryStartupWithCloudDatabase:afterError:retryBlock:
+ _objc_msgSend$triggerProcessForBlockRow:
+ hmbProperties._properties.3048
+ hmbProperties._properties.3289
+ hmbProperties._properties.6546
+ hmbProperties._properties.8060
+ hmbProperties.onceToken.3046
+ hmbProperties.onceToken.3287
+ hmbProperties.onceToken.6544
+ hmbProperties.onceToken.8059
+ logCategory._hmf_once_t0.4179
+ logCategory._hmf_once_t20.3484
+ logCategory._hmf_once_t29
+ logCategory._hmf_once_t7.6868
+ logCategory._hmf_once_v1.4181
+ logCategory._hmf_once_v21.3485
+ logCategory._hmf_once_v30
+ logCategory._hmf_once_v8.6870
- -[HMBCloudZone _startUpWithPrivateLocalZone:]
- -[HMBCloudZone setCloudDatabase:]
- -[HMBLocalZone(Process) processItemsUsingBlock:]
- -[HMBModelCloudReference referencedModelFromCloudZone:allowExternalFetch:]
- -[HMBModelReference referencedModelFromLocalZone:error:]
- GCC_except_table1015
- GCC_except_table1016
- GCC_except_table1024
- GCC_except_table1026
- GCC_except_table1028
- GCC_except_table1037
- GCC_except_table1041
- GCC_except_table1048
- GCC_except_table1058
- GCC_except_table1059
- GCC_except_table1065
- GCC_except_table1068
- GCC_except_table1097
- GCC_except_table1105
- GCC_except_table1113
- GCC_except_table1123
- GCC_except_table1217
- GCC_except_table1246
- GCC_except_table1248
- GCC_except_table1249
- GCC_except_table1250
- GCC_except_table1331
- GCC_except_table1338
- GCC_except_table1363
- GCC_except_table1373
- GCC_except_table1375
- GCC_except_table1377
- GCC_except_table1381
- GCC_except_table1410
- GCC_except_table1411
- GCC_except_table1412
- GCC_except_table1413
- GCC_except_table1414
- GCC_except_table1429
- GCC_except_table1436
- GCC_except_table1438
- GCC_except_table1439
- GCC_except_table1442
- GCC_except_table1451
- GCC_except_table1470
- GCC_except_table1488
- GCC_except_table1492
- GCC_except_table1550
- GCC_except_table1555
- GCC_except_table1561
- GCC_except_table1562
- GCC_except_table1563
- GCC_except_table1578
- GCC_except_table1613
- GCC_except_table1615
- GCC_except_table1639
- GCC_except_table1649
- GCC_except_table1655
- GCC_except_table1661
- GCC_except_table1682
- GCC_except_table1686
- GCC_except_table1690
- GCC_except_table1692
- GCC_except_table1694
- GCC_except_table1696
- GCC_except_table1698
- GCC_except_table1700
- GCC_except_table1773
- GCC_except_table1774
- GCC_except_table1776
- GCC_except_table1777
- GCC_except_table1806
- GCC_except_table1807
- GCC_except_table1808
- GCC_except_table1818
- GCC_except_table1839
- GCC_except_table1849
- GCC_except_table1851
- GCC_except_table1853
- GCC_except_table1860
- GCC_except_table1862
- GCC_except_table1864
- GCC_except_table1886
- GCC_except_table1893
- GCC_except_table1895
- GCC_except_table1899
- GCC_except_table1905
- GCC_except_table1907
- GCC_except_table1909
- GCC_except_table1911
- GCC_except_table1918
- GCC_except_table1920
- GCC_except_table1929
- GCC_except_table1935
- GCC_except_table1937
- GCC_except_table1939
- GCC_except_table1941
- GCC_except_table1945
- GCC_except_table1951
- GCC_except_table1953
- GCC_except_table1990
- GCC_except_table1998
- GCC_except_table2001
- GCC_except_table2005
- GCC_except_table2008
- GCC_except_table2011
- GCC_except_table2014
- GCC_except_table2017
- GCC_except_table2020
- GCC_except_table2028
- GCC_except_table2035
- GCC_except_table2037
- GCC_except_table2039
- GCC_except_table2041
- GCC_except_table2043
- GCC_except_table2045
- GCC_except_table2047
- GCC_except_table2049
- GCC_except_table2051
- GCC_except_table2053
- GCC_except_table2173
- GCC_except_table2177
- GCC_except_table2186
- GCC_except_table2189
- GCC_except_table2193
- GCC_except_table2204
- GCC_except_table2206
- GCC_except_table255
- GCC_except_table276
- GCC_except_table376
- GCC_except_table378
- GCC_except_table385
- GCC_except_table446
- GCC_except_table480
- GCC_except_table502
- GCC_except_table512
- GCC_except_table513
- GCC_except_table514
- GCC_except_table540
- GCC_except_table552
- GCC_except_table619
- GCC_except_table632
- GCC_except_table647
- GCC_except_table658
- GCC_except_table710
- GCC_except_table756
- GCC_except_table777
- GCC_except_table779
- GCC_except_table783
- GCC_except_table787
- GCC_except_table808
- GCC_except_table810
- GCC_except_table816
- GCC_except_table817
- GCC_except_table818
- GCC_except_table868
- GCC_except_table870
- GCC_except_table918
- GCC_except_table920
- GCC_except_table935
- GCC_except_table946
- GCC_except_table958
- GCC_except_table959
- GCC_except_table996
- __44-[HMBCloudZone _startUpWithPublicLocalZone:]_block_invoke.72
- __45-[HMBCloudZone _startUpWithPrivateLocalZone:]_block_invoke.58
- __45-[HMBCloudZone _startUpWithPrivateLocalZone:]_block_invoke.59
- __45-[HMBCloudZone _startUpWithPrivateLocalZone:]_block_invoke.62
- __45-[HMBCloudZone _startUpWithPrivateLocalZone:]_block_invoke.63
- __47-[HMBLocalZone removeAllModelsOfTypes:options:]_block_invoke.29
- __49-[HMBLocalZone(Process) queueIncompleteProcesses]_block_invoke.83
- __56-[HMBLocalZone(Process) _processItemsForBlockRow:error:]_block_invoke.104
- __Block_byref_object_copy_.1733
- __Block_byref_object_copy_.1808
- __Block_byref_object_copy_.1990
- __Block_byref_object_copy_.2254
- __Block_byref_object_copy_.2649
- __Block_byref_object_copy_.3464
- __Block_byref_object_copy_.4071
- __Block_byref_object_copy_.4636
- __Block_byref_object_copy_.5301
- __Block_byref_object_copy_.5519
- __Block_byref_object_copy_.6512
- __Block_byref_object_copy_.6648
- __Block_byref_object_copy_.6741
- __Block_byref_object_copy_.694
- __Block_byref_object_copy_.6953
- __Block_byref_object_copy_.7597
- __Block_byref_object_copy_.7774
- __Block_byref_object_copy_.8042
- __Block_byref_object_dispose_.1734
- __Block_byref_object_dispose_.1809
- __Block_byref_object_dispose_.1991
- __Block_byref_object_dispose_.2255
- __Block_byref_object_dispose_.2650
- __Block_byref_object_dispose_.3465
- __Block_byref_object_dispose_.4072
- __Block_byref_object_dispose_.4637
- __Block_byref_object_dispose_.5302
- __Block_byref_object_dispose_.5520
- __Block_byref_object_dispose_.6513
- __Block_byref_object_dispose_.6649
- __Block_byref_object_dispose_.6742
- __Block_byref_object_dispose_.695
- __Block_byref_object_dispose_.6954
- __Block_byref_object_dispose_.7598
- __Block_byref_object_dispose_.7775
- __Block_byref_object_dispose_.8043
- ___45-[HMBCloudZone _startUpWithPrivateLocalZone:]_block_invoke
- ___45-[HMBLocalZoneInput commitWithOptions:error:]_block_invoke
- ___48-[HMBLocalZone(Process) processItemsUsingBlock:]_block_invoke
- ___52-[HMBLocalZone addModels:andRemoveModelIDs:options:]_block_invoke
- ___54-[HMBLocalZone removeModelsWithParentModelID:options:]_block_invoke
- ___69-[HMBLocalZone removeModelsAndDescendantModelsWithIDs:depth:options:]_block_invoke
- ____fetchNextBatch_block_invoke.5304
- ____fetchNextBatch_block_invoke_2.5307
- ____finishEnqueueForOutput_block_invoke.146
- ___block_descriptor_48_e8_32s40s_e9_Q16?0^8l
- ___block_descriptor_56_e8_32s40s48bs_e5_v8?0l
- ___block_descriptor_64_e8_32s40s48s56s_e9_Q16?0^8l
- ___block_descriptor_72_e8_32s40s48s56s_e9_Q16?0^8l
- __block_literal_global.12.3055
- __block_literal_global.12.6448
- __block_literal_global.1282
- __block_literal_global.2077
- __block_literal_global.2154
- __block_literal_global.2246
- __block_literal_global.2383
- __block_literal_global.2757
- __block_literal_global.2936
- __block_literal_global.3062
- __block_literal_global.3143
- __block_literal_global.3304
- __block_literal_global.3482
- __block_literal_global.3846
- __block_literal_global.39.5245
- __block_literal_global.3957
- __block_literal_global.4185
- __block_literal_global.4264
- __block_literal_global.5206
- __block_literal_global.6456
- __block_literal_global.6549
- __block_literal_global.6650
- __block_literal_global.6876
- __block_literal_global.6957
- __block_literal_global.7168
- __block_literal_global.7516
- __block_literal_global.7602
- __block_literal_global.7801
- __block_literal_global.815
- __block_literal_global.8460
- __block_literal_global.8604
- __block_literal_global.973
- _objc_msgSend$_startUpWithPrivateLocalZone:
- _objc_msgSend$processItemsUsingBlock:
- _objc_msgSend$referencedModelFromLocalZone:error:
- hmbProperties._properties.3063
- hmbProperties._properties.3305
- hmbProperties._properties.6550
- hmbProperties._properties.8064
- hmbProperties.onceToken.3061
- hmbProperties.onceToken.3303
- hmbProperties.onceToken.6548
- hmbProperties.onceToken.8063
- logCategory._hmf_once_t0.4184
- logCategory._hmf_once_t20.3499
- logCategory._hmf_once_t26
- logCategory._hmf_once_t8
- logCategory._hmf_once_v1.4186
- logCategory._hmf_once_v21.3500
- logCategory._hmf_once_v27
- logCategory._hmf_once_v9

```

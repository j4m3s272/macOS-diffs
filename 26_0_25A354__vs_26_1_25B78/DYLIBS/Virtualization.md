## Virtualization

> `/System/Library/Frameworks/Virtualization.framework/Versions/A/Virtualization`

```diff

-259.1.3.0.0
-  __TEXT.__text: 0x1fb848
+259.2.10.0.0
+  __TEXT.__text: 0x207864
   __TEXT.__auth_stubs: 0x29b0
-  __TEXT.__objc_methlist: 0x636c
-  __TEXT.__const: 0xf92d
-  __TEXT.__cstring: 0xa2d0
+  __TEXT.__objc_methlist: 0x64ec
+  __TEXT.__const: 0xfaad
+  __TEXT.__cstring: 0xa67f
   __TEXT.__constg_swiftt: 0x240
   __TEXT.__swift5_typeref: 0x2d1
   __TEXT.__swift5_reflstr: 0x42

   __TEXT.__swift5_capture: 0x70
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__gcc_except_tab: 0x2df38
+  __TEXT.__gcc_except_tab: 0x2f714
   __TEXT.__ustring: 0x1d7c
   __TEXT.__oslogstring: 0xa0e
   __TEXT.__dlopen_cstrs: 0x63
-  __TEXT.__unwind_info: 0xaef8
+  __TEXT.__unwind_info: 0xb2c0
   __TEXT.__eh_frame: 0xc0
-  __TEXT.__objc_classname: 0x1e14
-  __TEXT.__objc_methname: 0x15ce7
-  __TEXT.__objc_methtype: 0x15b81
-  __TEXT.__objc_stubs: 0x6800
-  __DATA_CONST.__got: 0xcb8
+  __TEXT.__objc_classname: 0x1e19
+  __TEXT.__objc_methname: 0x16346
+  __TEXT.__objc_methtype: 0x168a1
+  __TEXT.__objc_stubs: 0x69a0
+  __DATA_CONST.__got: 0xcc0
   __DATA_CONST.__const: 0x258
   __DATA_CONST.__objc_classlist: 0x7e8
   __DATA_CONST.__objc_protolist: 0xb8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2558
+  __DATA_CONST.__objc_selrefs: 0x25e0
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x778
-  __DATA_CONST.__objc_arraydata: 0x190
+  __DATA_CONST.__objc_arraydata: 0x170
   __AUTH_CONST.__auth_got: 0x14e8
   __AUTH_CONST.__auth_ptr: 0x160
-  __AUTH_CONST.__const: 0x88b8
-  __AUTH_CONST.__cfstring: 0x6780
-  __AUTH_CONST.__objc_const: 0x12520
-  __AUTH_CONST.__objc_dictobj: 0x3c0
+  __AUTH_CONST.__const: 0x8ba0
+  __AUTH_CONST.__cfstring: 0x6a60
+  __AUTH_CONST.__objc_const: 0x12828
+  __AUTH_CONST.__objc_dictobj: 0x370
   __AUTH_CONST.__objc_intobj: 0xd8
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH.__objc_data: 0x4e88
   __AUTH.__data: 0x2a8
-  __DATA.__objc_ivar: 0xa74
+  __DATA.__objc_ivar: 0xabc
   __DATA.__data: 0xa38
   __DATA.__bss: 0x6d8
   __DATA.__common: 0x9

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 13188EB5-DF68-35C8-A74B-3D9BB2CA9B1C
-  Functions: 6222
-  Symbols:   14962
+  UUID: 4A90BEBD-E364-35B3-9400-5EECDE5C21A0
+  Functions: 6330
+  Symbols:   15201
   CStrings:  0
 
Symbols:
+ +[VZVirtioGraphicsDeviceConfiguration(VZPrivate) _maximumAllowedDisplayCount]
+ +[_VZCustomMMIODeviceConfiguration validateConfigurations:error:]
+ -[VZGraphicsDevice .cxx_construct]
+ -[VZGraphicsDevice _initWithVirtualMachine:graphicsDeviceIndex:displayPortCount:displays:]
+ -[VZGraphicsDevice _validateDisplayForHotPlug:error:]
+ -[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]
+ -[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]
+ -[VZGraphicsDevice(VZPrivate) _displayPortCount]
+ -[VZGraphicsDisplay _initDetached]
+ -[VZGraphicsDisplay _setGraphicsDevice:]
+ -[VZGraphicsDisplay _uuid]
+ -[VZGraphicsDisplay initWithVirtualMachine:graphicsDeviceIndex:framebufferIndex:uuid:]
+ -[VZGraphicsDisplayConfiguration .cxx_destruct]
+ -[VZGraphicsDisplayConfiguration(VZPrivate) _setUUID:]
+ -[VZGraphicsDisplayConfiguration(VZPrivate) _uuid]
+ -[VZMacGraphicsDevice _validateDisplayForHotPlug:error:]
+ -[VZMacGraphicsDeviceConfiguration(VZPrivate) _displayPortCount]
+ -[VZMacGraphicsDeviceConfiguration(VZPrivate) _setDisplayPortCount:]
+ -[VZMacGraphicsDisplay _displayIdentifier]
+ -[VZMacGraphicsDisplay _setGraphicsDevice:]
+ -[VZMacGraphicsDisplay initWithConfiguration:error:]
+ -[VZMacGraphicsDisplayConfiguration .cxx_destruct]
+ -[VZMacGraphicsDisplayConfiguration(VZPrivate) _displayIdentifier]
+ -[VZMacGraphicsDisplayConfiguration(VZPrivate) _setDisplayIdentifier:]
+ -[VZUSBController _capturePassthroughDevicesWithCompletionHandler:]
+ -[VZVirtioGraphicsDevice _initWithVirtualMachine:graphicsDeviceIndex:displayPortCount:displays:]
+ -[VZVirtioGraphicsScanout _setGraphicsDevice:]
+ -[VZVirtioGraphicsScanout initWithConfiguration:error:]
+ -[VZVirtualMachine processOrientationUpdate:multiTouchDeviceIndex:]
+ -[VZVirtualMachineView _convertEventToTouchLocation:]
+ -[VZVirtualMachineView _swipeAim:]
+ -[VZVirtualMachineView disconnectFromInputDevices]
+ -[VZXHCIController _authorizeIOUSBHostPassthroughDevice:completionHandler:]
+ -[VZXHCIController _capturePassthroughDevicesWithCompletionHandler:]
+ -[_VZAppleTouchScreenConfiguration .cxx_destruct]
+ -[_VZAppleTouchScreenConfiguration _registryProperties]
+ -[_VZAppleTouchScreenConfiguration _setRegistryProperties:]
+ -[_VZFramebuffer _initWithVirtualMachine:display:graphicsDeviceIndex:framebufferIndex:]
+ -[_VZLinearFramebufferGraphicsDevice _initWithVirtualMachine:graphicsDeviceIndex:displayPortCount:displays:]
+ -[_VZLinearFramebufferGraphicsDisplay _setGraphicsDevice:]
+ -[_VZMultiTouchDevice associationIdentifier]
+ -[_VZMultiTouchDevice initWithVirtualMachine:multiTouchDeviceIndex:associationIdentifier:]
+ -[_VZMultiTouchDeviceConfiguration .cxx_destruct]
+ -[_VZMultiTouchDeviceConfiguration associationIdentifier]
+ -[_VZMultiTouchDeviceConfiguration setAssociationIdentifier:]
+ -[_VZVNCServer graphicsDisplay]
+ -[_VZVNCServer setGraphicsDisplay:]
+ GCC_except_table1001
+ GCC_except_table1013
+ GCC_except_table1015
+ GCC_except_table1017
+ GCC_except_table1022
+ GCC_except_table1027
+ GCC_except_table1028
+ GCC_except_table1033
+ GCC_except_table1034
+ GCC_except_table1035
+ GCC_except_table1040
+ GCC_except_table1041
+ GCC_except_table1045
+ GCC_except_table1047
+ GCC_except_table1048
+ GCC_except_table1049
+ GCC_except_table1056
+ GCC_except_table1057
+ GCC_except_table1066
+ GCC_except_table1067
+ GCC_except_table1068
+ GCC_except_table1075
+ GCC_except_table1077
+ GCC_except_table1088
+ GCC_except_table1094
+ GCC_except_table1097
+ GCC_except_table1098
+ GCC_except_table1102
+ GCC_except_table1104
+ GCC_except_table1110
+ GCC_except_table1117
+ GCC_except_table1127
+ GCC_except_table1128
+ GCC_except_table1129
+ GCC_except_table1131
+ GCC_except_table1133
+ GCC_except_table1138
+ GCC_except_table1145
+ GCC_except_table1148
+ GCC_except_table1149
+ GCC_except_table1152
+ GCC_except_table1153
+ GCC_except_table1155
+ GCC_except_table1157
+ GCC_except_table1159
+ GCC_except_table1161
+ GCC_except_table1191
+ GCC_except_table1194
+ GCC_except_table1195
+ GCC_except_table1196
+ GCC_except_table1198
+ GCC_except_table1207
+ GCC_except_table1215
+ GCC_except_table1219
+ GCC_except_table1221
+ GCC_except_table1227
+ GCC_except_table1228
+ GCC_except_table1231
+ GCC_except_table1235
+ GCC_except_table1237
+ GCC_except_table1239
+ GCC_except_table1241
+ GCC_except_table1242
+ GCC_except_table1244
+ GCC_except_table1245
+ GCC_except_table1247
+ GCC_except_table1248
+ GCC_except_table1249
+ GCC_except_table1250
+ GCC_except_table1251
+ GCC_except_table1252
+ GCC_except_table1256
+ GCC_except_table1257
+ GCC_except_table1258
+ GCC_except_table1259
+ GCC_except_table1260
+ GCC_except_table1262
+ GCC_except_table1263
+ GCC_except_table1265
+ GCC_except_table1266
+ GCC_except_table1270
+ GCC_except_table1274
+ GCC_except_table1278
+ GCC_except_table1286
+ GCC_except_table1301
+ GCC_except_table1302
+ GCC_except_table1310
+ GCC_except_table1313
+ GCC_except_table1331
+ GCC_except_table1341
+ GCC_except_table1344
+ GCC_except_table1345
+ GCC_except_table1346
+ GCC_except_table1348
+ GCC_except_table1350
+ GCC_except_table1359
+ GCC_except_table1360
+ GCC_except_table1361
+ GCC_except_table1362
+ GCC_except_table1364
+ GCC_except_table1366
+ GCC_except_table1368
+ GCC_except_table1369
+ GCC_except_table1371
+ GCC_except_table1373
+ GCC_except_table1386
+ GCC_except_table1393
+ GCC_except_table1397
+ GCC_except_table1399
+ GCC_except_table1400
+ GCC_except_table1406
+ GCC_except_table1407
+ GCC_except_table1409
+ GCC_except_table1411
+ GCC_except_table1412
+ GCC_except_table1414
+ GCC_except_table1415
+ GCC_except_table1424
+ GCC_except_table1426
+ GCC_except_table1430
+ GCC_except_table1431
+ GCC_except_table1433
+ GCC_except_table1434
+ GCC_except_table1447
+ GCC_except_table1449
+ GCC_except_table1452
+ GCC_except_table1453
+ GCC_except_table1454
+ GCC_except_table1456
+ GCC_except_table1460
+ GCC_except_table1461
+ GCC_except_table1464
+ GCC_except_table1466
+ GCC_except_table1467
+ GCC_except_table1468
+ GCC_except_table1469
+ GCC_except_table1471
+ GCC_except_table1472
+ GCC_except_table1478
+ GCC_except_table1480
+ GCC_except_table1494
+ GCC_except_table1502
+ GCC_except_table1505
+ GCC_except_table1518
+ GCC_except_table1527
+ GCC_except_table1528
+ GCC_except_table1534
+ GCC_except_table1539
+ GCC_except_table1547
+ GCC_except_table1551
+ GCC_except_table1552
+ GCC_except_table1554
+ GCC_except_table1563
+ GCC_except_table1573
+ GCC_except_table1585
+ GCC_except_table1586
+ GCC_except_table1587
+ GCC_except_table1589
+ GCC_except_table1590
+ GCC_except_table1599
+ GCC_except_table1601
+ GCC_except_table1608
+ GCC_except_table1609
+ GCC_except_table1612
+ GCC_except_table1613
+ GCC_except_table1619
+ GCC_except_table1620
+ GCC_except_table1627
+ GCC_except_table1634
+ GCC_except_table1636
+ GCC_except_table1641
+ GCC_except_table1647
+ GCC_except_table1653
+ GCC_except_table1654
+ GCC_except_table1655
+ GCC_except_table1656
+ GCC_except_table1672
+ GCC_except_table1673
+ GCC_except_table1674
+ GCC_except_table1679
+ GCC_except_table1680
+ GCC_except_table1681
+ GCC_except_table1683
+ GCC_except_table1691
+ GCC_except_table1692
+ GCC_except_table1693
+ GCC_except_table1694
+ GCC_except_table1698
+ GCC_except_table1699
+ GCC_except_table1700
+ GCC_except_table1701
+ GCC_except_table1703
+ GCC_except_table1705
+ GCC_except_table1706
+ GCC_except_table1707
+ GCC_except_table1708
+ GCC_except_table1709
+ GCC_except_table1714
+ GCC_except_table1715
+ GCC_except_table1717
+ GCC_except_table1729
+ GCC_except_table1734
+ GCC_except_table1735
+ GCC_except_table1736
+ GCC_except_table1737
+ GCC_except_table1738
+ GCC_except_table1742
+ GCC_except_table1751
+ GCC_except_table1752
+ GCC_except_table1759
+ GCC_except_table1760
+ GCC_except_table1761
+ GCC_except_table1793
+ GCC_except_table1794
+ GCC_except_table1795
+ GCC_except_table1796
+ GCC_except_table1801
+ GCC_except_table1803
+ GCC_except_table1804
+ GCC_except_table1805
+ GCC_except_table1809
+ GCC_except_table1814
+ GCC_except_table1816
+ GCC_except_table1823
+ GCC_except_table1827
+ GCC_except_table1836
+ GCC_except_table1837
+ GCC_except_table1840
+ GCC_except_table1841
+ GCC_except_table1847
+ GCC_except_table1848
+ GCC_except_table1854
+ GCC_except_table1869
+ GCC_except_table1871
+ GCC_except_table1881
+ GCC_except_table1885
+ GCC_except_table1891
+ GCC_except_table1893
+ GCC_except_table1894
+ GCC_except_table1898
+ GCC_except_table1901
+ GCC_except_table1905
+ GCC_except_table1907
+ GCC_except_table1911
+ GCC_except_table1912
+ GCC_except_table1913
+ GCC_except_table1914
+ GCC_except_table1915
+ GCC_except_table1916
+ GCC_except_table1917
+ GCC_except_table1918
+ GCC_except_table1921
+ GCC_except_table1927
+ GCC_except_table1928
+ GCC_except_table1929
+ GCC_except_table1933
+ GCC_except_table1934
+ GCC_except_table1938
+ GCC_except_table1939
+ GCC_except_table1941
+ GCC_except_table1944
+ GCC_except_table1945
+ GCC_except_table1946
+ GCC_except_table1948
+ GCC_except_table1949
+ GCC_except_table1957
+ GCC_except_table1958
+ GCC_except_table1959
+ GCC_except_table1960
+ GCC_except_table1965
+ GCC_except_table1969
+ GCC_except_table1974
+ GCC_except_table1975
+ GCC_except_table1982
+ GCC_except_table1985
+ GCC_except_table1988
+ GCC_except_table1990
+ GCC_except_table2013
+ GCC_except_table2014
+ GCC_except_table2016
+ GCC_except_table2018
+ GCC_except_table2024
+ GCC_except_table2028
+ GCC_except_table2029
+ GCC_except_table2030
+ GCC_except_table2033
+ GCC_except_table2035
+ GCC_except_table2036
+ GCC_except_table2045
+ GCC_except_table2046
+ GCC_except_table2049
+ GCC_except_table2054
+ GCC_except_table2055
+ GCC_except_table2056
+ GCC_except_table2059
+ GCC_except_table2071
+ GCC_except_table2072
+ GCC_except_table2074
+ GCC_except_table2086
+ GCC_except_table2087
+ GCC_except_table2091
+ GCC_except_table2092
+ GCC_except_table2100
+ GCC_except_table2105
+ GCC_except_table2106
+ GCC_except_table2115
+ GCC_except_table2144
+ GCC_except_table2151
+ GCC_except_table2153
+ GCC_except_table2160
+ GCC_except_table2161
+ GCC_except_table2162
+ GCC_except_table2166
+ GCC_except_table2176
+ GCC_except_table2177
+ GCC_except_table2183
+ GCC_except_table2185
+ GCC_except_table2190
+ GCC_except_table2194
+ GCC_except_table2195
+ GCC_except_table2198
+ GCC_except_table2199
+ GCC_except_table2201
+ GCC_except_table2202
+ GCC_except_table2210
+ GCC_except_table2220
+ GCC_except_table2226
+ GCC_except_table2227
+ GCC_except_table2228
+ GCC_except_table2229
+ GCC_except_table2237
+ GCC_except_table2238
+ GCC_except_table2239
+ GCC_except_table2241
+ GCC_except_table2242
+ GCC_except_table2252
+ GCC_except_table2263
+ GCC_except_table2265
+ GCC_except_table2270
+ GCC_except_table2271
+ GCC_except_table2281
+ GCC_except_table2282
+ GCC_except_table2307
+ GCC_except_table2308
+ GCC_except_table2309
+ GCC_except_table2316
+ GCC_except_table2318
+ GCC_except_table2324
+ GCC_except_table2330
+ GCC_except_table2331
+ GCC_except_table2334
+ GCC_except_table2335
+ GCC_except_table2340
+ GCC_except_table2345
+ GCC_except_table2346
+ GCC_except_table2354
+ GCC_except_table2356
+ GCC_except_table2357
+ GCC_except_table2358
+ GCC_except_table2359
+ GCC_except_table2360
+ GCC_except_table2368
+ GCC_except_table2369
+ GCC_except_table2372
+ GCC_except_table2374
+ GCC_except_table2375
+ GCC_except_table2376
+ GCC_except_table2378
+ GCC_except_table2379
+ GCC_except_table2380
+ GCC_except_table2385
+ GCC_except_table2388
+ GCC_except_table2389
+ GCC_except_table2398
+ GCC_except_table2401
+ GCC_except_table2405
+ GCC_except_table2413
+ GCC_except_table2414
+ GCC_except_table2423
+ GCC_except_table2425
+ GCC_except_table2426
+ GCC_except_table2432
+ GCC_except_table2436
+ GCC_except_table2437
+ GCC_except_table2439
+ GCC_except_table2449
+ GCC_except_table2455
+ GCC_except_table2486
+ GCC_except_table2497
+ GCC_except_table2506
+ GCC_except_table2512
+ GCC_except_table2516
+ GCC_except_table2530
+ GCC_except_table2538
+ GCC_except_table2558
+ GCC_except_table2559
+ GCC_except_table2560
+ GCC_except_table2564
+ GCC_except_table2565
+ GCC_except_table2566
+ GCC_except_table2567
+ GCC_except_table2568
+ GCC_except_table2569
+ GCC_except_table2571
+ GCC_except_table2572
+ GCC_except_table2573
+ GCC_except_table2574
+ GCC_except_table2575
+ GCC_except_table2603
+ GCC_except_table2624
+ GCC_except_table2640
+ GCC_except_table2644
+ GCC_except_table2648
+ GCC_except_table2650
+ GCC_except_table2676
+ GCC_except_table2679
+ GCC_except_table2698
+ GCC_except_table2705
+ GCC_except_table2706
+ GCC_except_table2707
+ GCC_except_table2729
+ GCC_except_table2732
+ GCC_except_table2735
+ GCC_except_table2738
+ GCC_except_table2743
+ GCC_except_table2749
+ GCC_except_table2751
+ GCC_except_table2755
+ GCC_except_table2758
+ GCC_except_table2766
+ GCC_except_table2769
+ GCC_except_table2772
+ GCC_except_table2775
+ GCC_except_table2780
+ GCC_except_table2783
+ GCC_except_table2804
+ GCC_except_table2808
+ GCC_except_table2811
+ GCC_except_table2814
+ GCC_except_table2817
+ GCC_except_table2820
+ GCC_except_table2822
+ GCC_except_table2825
+ GCC_except_table2828
+ GCC_except_table2839
+ GCC_except_table2848
+ GCC_except_table2860
+ GCC_except_table2863
+ GCC_except_table2876
+ GCC_except_table2877
+ GCC_except_table2878
+ GCC_except_table2881
+ GCC_except_table2884
+ GCC_except_table2887
+ GCC_except_table2891
+ GCC_except_table2895
+ GCC_except_table2896
+ GCC_except_table2899
+ GCC_except_table2902
+ GCC_except_table2913
+ GCC_except_table2923
+ GCC_except_table2929
+ GCC_except_table2930
+ GCC_except_table2941
+ GCC_except_table2943
+ GCC_except_table2944
+ GCC_except_table2945
+ GCC_except_table2946
+ GCC_except_table2947
+ GCC_except_table2948
+ GCC_except_table2949
+ GCC_except_table2950
+ GCC_except_table2951
+ GCC_except_table2953
+ GCC_except_table2958
+ GCC_except_table2961
+ GCC_except_table2962
+ GCC_except_table2964
+ GCC_except_table2966
+ GCC_except_table2972
+ GCC_except_table2974
+ GCC_except_table2975
+ GCC_except_table2976
+ GCC_except_table2977
+ GCC_except_table2978
+ GCC_except_table2979
+ GCC_except_table2984
+ GCC_except_table2985
+ GCC_except_table2988
+ GCC_except_table3013
+ GCC_except_table3015
+ GCC_except_table3017
+ GCC_except_table3019
+ GCC_except_table3021
+ GCC_except_table3025
+ GCC_except_table3027
+ GCC_except_table3029
+ GCC_except_table3031
+ GCC_except_table3035
+ GCC_except_table3037
+ GCC_except_table3039
+ GCC_except_table3041
+ GCC_except_table3057
+ GCC_except_table3058
+ GCC_except_table3059
+ GCC_except_table3061
+ GCC_except_table3069
+ GCC_except_table3071
+ GCC_except_table3073
+ GCC_except_table3075
+ GCC_except_table3084
+ GCC_except_table3085
+ GCC_except_table3089
+ GCC_except_table3091
+ GCC_except_table3094
+ GCC_except_table3095
+ GCC_except_table3096
+ GCC_except_table3099
+ GCC_except_table3100
+ GCC_except_table3104
+ GCC_except_table3106
+ GCC_except_table3109
+ GCC_except_table3110
+ GCC_except_table3111
+ GCC_except_table3112
+ GCC_except_table3113
+ GCC_except_table3114
+ GCC_except_table3116
+ GCC_except_table3118
+ GCC_except_table3126
+ GCC_except_table3128
+ GCC_except_table3130
+ GCC_except_table3132
+ GCC_except_table3138
+ GCC_except_table3140
+ GCC_except_table3162
+ GCC_except_table3164
+ GCC_except_table3166
+ GCC_except_table3168
+ GCC_except_table3170
+ GCC_except_table3174
+ GCC_except_table3194
+ GCC_except_table3203
+ GCC_except_table3204
+ GCC_except_table3211
+ GCC_except_table3217
+ GCC_except_table3232
+ GCC_except_table3235
+ GCC_except_table3240
+ GCC_except_table3243
+ GCC_except_table3244
+ GCC_except_table3248
+ GCC_except_table3250
+ GCC_except_table3251
+ GCC_except_table3254
+ GCC_except_table3261
+ GCC_except_table3269
+ GCC_except_table3271
+ GCC_except_table3274
+ GCC_except_table3279
+ GCC_except_table3296
+ GCC_except_table3304
+ GCC_except_table3305
+ GCC_except_table3306
+ GCC_except_table3308
+ GCC_except_table3309
+ GCC_except_table3314
+ GCC_except_table3319
+ GCC_except_table3322
+ GCC_except_table3326
+ GCC_except_table3327
+ GCC_except_table3329
+ GCC_except_table3332
+ GCC_except_table3333
+ GCC_except_table3334
+ GCC_except_table3338
+ GCC_except_table3345
+ GCC_except_table3352
+ GCC_except_table3353
+ GCC_except_table3354
+ GCC_except_table3356
+ GCC_except_table3359
+ GCC_except_table3363
+ GCC_except_table3365
+ GCC_except_table3366
+ GCC_except_table3367
+ GCC_except_table3369
+ GCC_except_table3377
+ GCC_except_table3382
+ GCC_except_table3385
+ GCC_except_table3389
+ GCC_except_table3390
+ GCC_except_table3391
+ GCC_except_table3393
+ GCC_except_table3394
+ GCC_except_table3395
+ GCC_except_table3396
+ GCC_except_table3397
+ GCC_except_table3398
+ GCC_except_table3404
+ GCC_except_table3405
+ GCC_except_table3406
+ GCC_except_table3407
+ GCC_except_table3419
+ GCC_except_table3420
+ GCC_except_table3422
+ GCC_except_table3423
+ GCC_except_table3424
+ GCC_except_table3425
+ GCC_except_table3428
+ GCC_except_table3430
+ GCC_except_table3431
+ GCC_except_table3432
+ GCC_except_table3437
+ GCC_except_table3446
+ GCC_except_table3454
+ GCC_except_table3456
+ GCC_except_table3478
+ GCC_except_table3481
+ GCC_except_table3482
+ GCC_except_table3484
+ GCC_except_table3486
+ GCC_except_table3489
+ GCC_except_table3494
+ GCC_except_table3497
+ GCC_except_table3498
+ GCC_except_table3510
+ GCC_except_table3511
+ GCC_except_table3512
+ GCC_except_table3524
+ GCC_except_table3537
+ GCC_except_table3545
+ GCC_except_table3546
+ GCC_except_table3551
+ GCC_except_table3553
+ GCC_except_table3554
+ GCC_except_table3555
+ GCC_except_table3557
+ GCC_except_table3558
+ GCC_except_table3559
+ GCC_except_table3560
+ GCC_except_table3566
+ GCC_except_table3572
+ GCC_except_table3579
+ GCC_except_table3583
+ GCC_except_table3584
+ GCC_except_table3586
+ GCC_except_table3588
+ GCC_except_table3592
+ GCC_except_table3599
+ GCC_except_table3601
+ GCC_except_table3603
+ GCC_except_table3605
+ GCC_except_table3607
+ GCC_except_table3635
+ GCC_except_table3636
+ GCC_except_table3639
+ GCC_except_table3640
+ GCC_except_table3641
+ GCC_except_table3642
+ GCC_except_table3643
+ GCC_except_table3645
+ GCC_except_table3649
+ GCC_except_table3651
+ GCC_except_table3652
+ GCC_except_table3653
+ GCC_except_table3654
+ GCC_except_table3655
+ GCC_except_table3656
+ GCC_except_table3657
+ GCC_except_table3661
+ GCC_except_table3663
+ GCC_except_table3665
+ GCC_except_table3674
+ GCC_except_table3675
+ GCC_except_table3676
+ GCC_except_table3677
+ GCC_except_table3678
+ GCC_except_table3681
+ GCC_except_table3682
+ GCC_except_table3691
+ GCC_except_table3693
+ GCC_except_table3695
+ GCC_except_table3704
+ GCC_except_table3706
+ GCC_except_table3708
+ GCC_except_table3719
+ GCC_except_table3723
+ GCC_except_table3725
+ GCC_except_table3727
+ GCC_except_table3730
+ GCC_except_table3732
+ GCC_except_table3738
+ GCC_except_table3793
+ GCC_except_table3801
+ GCC_except_table3803
+ GCC_except_table3805
+ GCC_except_table3807
+ GCC_except_table3815
+ GCC_except_table3820
+ GCC_except_table3822
+ GCC_except_table3824
+ GCC_except_table3826
+ GCC_except_table3828
+ GCC_except_table3829
+ GCC_except_table3834
+ GCC_except_table3835
+ GCC_except_table3839
+ GCC_except_table3844
+ GCC_except_table3847
+ GCC_except_table3848
+ GCC_except_table3849
+ GCC_except_table3850
+ GCC_except_table3852
+ GCC_except_table3853
+ GCC_except_table3856
+ GCC_except_table3858
+ GCC_except_table3859
+ GCC_except_table3860
+ GCC_except_table3862
+ GCC_except_table3864
+ GCC_except_table3870
+ GCC_except_table3871
+ GCC_except_table3872
+ GCC_except_table3874
+ GCC_except_table3875
+ GCC_except_table3876
+ GCC_except_table3877
+ GCC_except_table3878
+ GCC_except_table3879
+ GCC_except_table3882
+ GCC_except_table3884
+ GCC_except_table3892
+ GCC_except_table3894
+ GCC_except_table3896
+ GCC_except_table3897
+ GCC_except_table3899
+ GCC_except_table3901
+ GCC_except_table3903
+ GCC_except_table3905
+ GCC_except_table3908
+ GCC_except_table3909
+ GCC_except_table3910
+ GCC_except_table3911
+ GCC_except_table3912
+ GCC_except_table3913
+ GCC_except_table3917
+ GCC_except_table3922
+ GCC_except_table3923
+ GCC_except_table3924
+ GCC_except_table3925
+ GCC_except_table3929
+ GCC_except_table3930
+ GCC_except_table3934
+ GCC_except_table3955
+ GCC_except_table3967
+ GCC_except_table3970
+ GCC_except_table3974
+ GCC_except_table3993
+ GCC_except_table3994
+ GCC_except_table4000
+ GCC_except_table4002
+ GCC_except_table4003
+ GCC_except_table4004
+ GCC_except_table4011
+ GCC_except_table4015
+ GCC_except_table4017
+ GCC_except_table4020
+ GCC_except_table4027
+ GCC_except_table4028
+ GCC_except_table4032
+ GCC_except_table4039
+ GCC_except_table4040
+ GCC_except_table4044
+ GCC_except_table4052
+ GCC_except_table4056
+ GCC_except_table4063
+ GCC_except_table4067
+ GCC_except_table4072
+ GCC_except_table4073
+ GCC_except_table4082
+ GCC_except_table4086
+ GCC_except_table4093
+ GCC_except_table4094
+ GCC_except_table4095
+ GCC_except_table4102
+ GCC_except_table4110
+ GCC_except_table4112
+ GCC_except_table4113
+ GCC_except_table4115
+ GCC_except_table4120
+ GCC_except_table4127
+ GCC_except_table4128
+ GCC_except_table4139
+ GCC_except_table4152
+ GCC_except_table4163
+ GCC_except_table4165
+ GCC_except_table4173
+ GCC_except_table4174
+ GCC_except_table4178
+ GCC_except_table4179
+ GCC_except_table4183
+ GCC_except_table4189
+ GCC_except_table4203
+ GCC_except_table4210
+ GCC_except_table4211
+ GCC_except_table4212
+ GCC_except_table4213
+ GCC_except_table4218
+ GCC_except_table4228
+ GCC_except_table4232
+ GCC_except_table4236
+ GCC_except_table4238
+ GCC_except_table4243
+ GCC_except_table4244
+ GCC_except_table4250
+ GCC_except_table4251
+ GCC_except_table4262
+ GCC_except_table4265
+ GCC_except_table4271
+ GCC_except_table4278
+ GCC_except_table4286
+ GCC_except_table4289
+ GCC_except_table4318
+ GCC_except_table4321
+ GCC_except_table4328
+ GCC_except_table4330
+ GCC_except_table4331
+ GCC_except_table4333
+ GCC_except_table4334
+ GCC_except_table4335
+ GCC_except_table4336
+ GCC_except_table4337
+ GCC_except_table4338
+ GCC_except_table4353
+ GCC_except_table4362
+ GCC_except_table4369
+ GCC_except_table4370
+ GCC_except_table4371
+ GCC_except_table4374
+ GCC_except_table4375
+ GCC_except_table4376
+ GCC_except_table4377
+ GCC_except_table4379
+ GCC_except_table4383
+ GCC_except_table4390
+ GCC_except_table4395
+ GCC_except_table4399
+ GCC_except_table4403
+ GCC_except_table4408
+ GCC_except_table4417
+ GCC_except_table4421
+ GCC_except_table4424
+ GCC_except_table4426
+ GCC_except_table4427
+ GCC_except_table4431
+ GCC_except_table4432
+ GCC_except_table4433
+ GCC_except_table4438
+ GCC_except_table4439
+ GCC_except_table4456
+ GCC_except_table4458
+ GCC_except_table4461
+ GCC_except_table4462
+ GCC_except_table4465
+ GCC_except_table4474
+ GCC_except_table4475
+ GCC_except_table4476
+ GCC_except_table4479
+ GCC_except_table4480
+ GCC_except_table4481
+ GCC_except_table4483
+ GCC_except_table4488
+ GCC_except_table4489
+ GCC_except_table4496
+ GCC_except_table4497
+ GCC_except_table4498
+ GCC_except_table4500
+ GCC_except_table4504
+ GCC_except_table4508
+ GCC_except_table4509
+ GCC_except_table4513
+ GCC_except_table4517
+ GCC_except_table4518
+ GCC_except_table4522
+ GCC_except_table4527
+ GCC_except_table4528
+ GCC_except_table4529
+ GCC_except_table4530
+ GCC_except_table4531
+ GCC_except_table4539
+ GCC_except_table4541
+ GCC_except_table4544
+ GCC_except_table4545
+ GCC_except_table4546
+ GCC_except_table4552
+ GCC_except_table4556
+ GCC_except_table4557
+ GCC_except_table4558
+ GCC_except_table4559
+ GCC_except_table4561
+ GCC_except_table4562
+ GCC_except_table4563
+ GCC_except_table4565
+ GCC_except_table4569
+ GCC_except_table4571
+ GCC_except_table4576
+ GCC_except_table4579
+ GCC_except_table4601
+ GCC_except_table4602
+ GCC_except_table4617
+ GCC_except_table4619
+ GCC_except_table4621
+ GCC_except_table4622
+ GCC_except_table4627
+ GCC_except_table4628
+ GCC_except_table4648
+ GCC_except_table4666
+ GCC_except_table4669
+ GCC_except_table4689
+ GCC_except_table4690
+ GCC_except_table4691
+ GCC_except_table4696
+ GCC_except_table4697
+ GCC_except_table4698
+ GCC_except_table4703
+ GCC_except_table4705
+ GCC_except_table4711
+ GCC_except_table4712
+ GCC_except_table4722
+ GCC_except_table4739
+ GCC_except_table4765
+ GCC_except_table4766
+ GCC_except_table4786
+ GCC_except_table4796
+ GCC_except_table4801
+ GCC_except_table4815
+ GCC_except_table4817
+ GCC_except_table4820
+ GCC_except_table4823
+ GCC_except_table4824
+ GCC_except_table4825
+ GCC_except_table4826
+ GCC_except_table4829
+ GCC_except_table4831
+ GCC_except_table4835
+ GCC_except_table4837
+ GCC_except_table4838
+ GCC_except_table4839
+ GCC_except_table4843
+ GCC_except_table4846
+ GCC_except_table4851
+ GCC_except_table4860
+ GCC_except_table4863
+ GCC_except_table4864
+ GCC_except_table4870
+ GCC_except_table4873
+ GCC_except_table4874
+ GCC_except_table4876
+ GCC_except_table4878
+ GCC_except_table4887
+ GCC_except_table4893
+ GCC_except_table4911
+ GCC_except_table4923
+ GCC_except_table4935
+ GCC_except_table4970
+ GCC_except_table4975
+ GCC_except_table4996
+ GCC_except_table5000
+ GCC_except_table5002
+ GCC_except_table5004
+ GCC_except_table5005
+ GCC_except_table5007
+ GCC_except_table5008
+ GCC_except_table5010
+ GCC_except_table5011
+ GCC_except_table5017
+ GCC_except_table5022
+ GCC_except_table5027
+ GCC_except_table5029
+ GCC_except_table5031
+ GCC_except_table5033
+ GCC_except_table5037
+ GCC_except_table5039
+ GCC_except_table5041
+ GCC_except_table5042
+ GCC_except_table5044
+ GCC_except_table5045
+ GCC_except_table5046
+ GCC_except_table5054
+ GCC_except_table5059
+ GCC_except_table5064
+ GCC_except_table5066
+ GCC_except_table5070
+ GCC_except_table5071
+ GCC_except_table5074
+ GCC_except_table5075
+ GCC_except_table5076
+ GCC_except_table5077
+ GCC_except_table5098
+ GCC_except_table5107
+ GCC_except_table5109
+ GCC_except_table5118
+ GCC_except_table5119
+ GCC_except_table5120
+ GCC_except_table5140
+ GCC_except_table5148
+ GCC_except_table5151
+ GCC_except_table5155
+ GCC_except_table5157
+ GCC_except_table5159
+ GCC_except_table5163
+ GCC_except_table5165
+ GCC_except_table5174
+ GCC_except_table5175
+ GCC_except_table5176
+ GCC_except_table5177
+ GCC_except_table5178
+ GCC_except_table5180
+ GCC_except_table5187
+ GCC_except_table5203
+ GCC_except_table5204
+ GCC_except_table5206
+ GCC_except_table5207
+ GCC_except_table5212
+ GCC_except_table5213
+ GCC_except_table5214
+ GCC_except_table5217
+ GCC_except_table5218
+ GCC_except_table5224
+ GCC_except_table5226
+ GCC_except_table5228
+ GCC_except_table5229
+ GCC_except_table5233
+ GCC_except_table5235
+ GCC_except_table5236
+ GCC_except_table5237
+ GCC_except_table5238
+ GCC_except_table5239
+ GCC_except_table5240
+ GCC_except_table5248
+ GCC_except_table5249
+ GCC_except_table5251
+ GCC_except_table5253
+ GCC_except_table5256
+ GCC_except_table5257
+ GCC_except_table5259
+ GCC_except_table5261
+ GCC_except_table5269
+ GCC_except_table5270
+ GCC_except_table5271
+ GCC_except_table5272
+ GCC_except_table5274
+ GCC_except_table5275
+ GCC_except_table5278
+ GCC_except_table5279
+ GCC_except_table5310
+ GCC_except_table5311
+ GCC_except_table5314
+ GCC_except_table5319
+ GCC_except_table5322
+ GCC_except_table5323
+ GCC_except_table5324
+ GCC_except_table5325
+ GCC_except_table5335
+ GCC_except_table5348
+ GCC_except_table5356
+ GCC_except_table5419
+ GCC_except_table5434
+ GCC_except_table5435
+ GCC_except_table5441
+ GCC_except_table5442
+ GCC_except_table5460
+ GCC_except_table5462
+ GCC_except_table5465
+ GCC_except_table5472
+ GCC_except_table5473
+ GCC_except_table5476
+ GCC_except_table5480
+ GCC_except_table5481
+ GCC_except_table5483
+ GCC_except_table5484
+ GCC_except_table5485
+ GCC_except_table5486
+ GCC_except_table5487
+ GCC_except_table5488
+ GCC_except_table5489
+ GCC_except_table5490
+ GCC_except_table5491
+ GCC_except_table5492
+ GCC_except_table5495
+ GCC_except_table5497
+ GCC_except_table5498
+ GCC_except_table5499
+ GCC_except_table5500
+ GCC_except_table5501
+ GCC_except_table5502
+ GCC_except_table5504
+ GCC_except_table5505
+ GCC_except_table5506
+ GCC_except_table5507
+ GCC_except_table5508
+ GCC_except_table5509
+ GCC_except_table5510
+ GCC_except_table5513
+ GCC_except_table5514
+ GCC_except_table5515
+ GCC_except_table5517
+ GCC_except_table5519
+ GCC_except_table5520
+ GCC_except_table5521
+ GCC_except_table5524
+ GCC_except_table5525
+ GCC_except_table5527
+ GCC_except_table5528
+ GCC_except_table5529
+ GCC_except_table5530
+ GCC_except_table5532
+ GCC_except_table5534
+ GCC_except_table5538
+ GCC_except_table5539
+ GCC_except_table5540
+ GCC_except_table5541
+ GCC_except_table5542
+ GCC_except_table5543
+ GCC_except_table5545
+ GCC_except_table5557
+ GCC_except_table5558
+ GCC_except_table5564
+ GCC_except_table5569
+ GCC_except_table5570
+ GCC_except_table5572
+ GCC_except_table5573
+ GCC_except_table5574
+ GCC_except_table5575
+ GCC_except_table5577
+ GCC_except_table5579
+ GCC_except_table5580
+ GCC_except_table5581
+ GCC_except_table5582
+ GCC_except_table5588
+ GCC_except_table5589
+ GCC_except_table5592
+ GCC_except_table5593
+ GCC_except_table5595
+ GCC_except_table5600
+ GCC_except_table5602
+ GCC_except_table5604
+ GCC_except_table5619
+ GCC_except_table5628
+ GCC_except_table5641
+ GCC_except_table5647
+ GCC_except_table5648
+ GCC_except_table5651
+ GCC_except_table5656
+ GCC_except_table5660
+ GCC_except_table5661
+ GCC_except_table5662
+ GCC_except_table5669
+ GCC_except_table5671
+ GCC_except_table5673
+ GCC_except_table5674
+ GCC_except_table5677
+ GCC_except_table5679
+ GCC_except_table5680
+ GCC_except_table5688
+ GCC_except_table5692
+ GCC_except_table5693
+ GCC_except_table5696
+ GCC_except_table5708
+ GCC_except_table5723
+ GCC_except_table5726
+ GCC_except_table5728
+ GCC_except_table5734
+ GCC_except_table5742
+ GCC_except_table5754
+ GCC_except_table5755
+ GCC_except_table5761
+ GCC_except_table5762
+ GCC_except_table5768
+ GCC_except_table5769
+ GCC_except_table5770
+ GCC_except_table5771
+ GCC_except_table5777
+ GCC_except_table5783
+ GCC_except_table5784
+ GCC_except_table5790
+ GCC_except_table5793
+ GCC_except_table5795
+ GCC_except_table5797
+ GCC_except_table5801
+ GCC_except_table5806
+ GCC_except_table5807
+ GCC_except_table5808
+ GCC_except_table5815
+ GCC_except_table5822
+ GCC_except_table5824
+ GCC_except_table5826
+ GCC_except_table5829
+ GCC_except_table5831
+ GCC_except_table5832
+ GCC_except_table5834
+ GCC_except_table5835
+ GCC_except_table5837
+ GCC_except_table5840
+ GCC_except_table5844
+ GCC_except_table5847
+ GCC_except_table5849
+ GCC_except_table5852
+ GCC_except_table5854
+ GCC_except_table5858
+ GCC_except_table5863
+ GCC_except_table5864
+ GCC_except_table5870
+ GCC_except_table5871
+ GCC_except_table5873
+ GCC_except_table5877
+ GCC_except_table5905
+ GCC_except_table5911
+ GCC_except_table5913
+ GCC_except_table5914
+ GCC_except_table5919
+ GCC_except_table5921
+ GCC_except_table5928
+ GCC_except_table5930
+ GCC_except_table5937
+ GCC_except_table5941
+ GCC_except_table5950
+ GCC_except_table5953
+ GCC_except_table5963
+ GCC_except_table5966
+ GCC_except_table5973
+ GCC_except_table5976
+ GCC_except_table5982
+ GCC_except_table5986
+ GCC_except_table5987
+ GCC_except_table5990
+ GCC_except_table5992
+ GCC_except_table6004
+ GCC_except_table6006
+ GCC_except_table6009
+ GCC_except_table6014
+ GCC_except_table6015
+ GCC_except_table6019
+ GCC_except_table6022
+ GCC_except_table6023
+ GCC_except_table6024
+ GCC_except_table6031
+ GCC_except_table6045
+ GCC_except_table6048
+ GCC_except_table6049
+ GCC_except_table6050
+ GCC_except_table6060
+ GCC_except_table6063
+ GCC_except_table6067
+ GCC_except_table6071
+ GCC_except_table6076
+ GCC_except_table6080
+ GCC_except_table6083
+ GCC_except_table6085
+ GCC_except_table6089
+ GCC_except_table6093
+ GCC_except_table6096
+ GCC_except_table6100
+ GCC_except_table6104
+ GCC_except_table6123
+ GCC_except_table6125
+ GCC_except_table6126
+ GCC_except_table6154
+ GCC_except_table6166
+ GCC_except_table6167
+ GCC_except_table6172
+ GCC_except_table6177
+ GCC_except_table6181
+ GCC_except_table6182
+ GCC_except_table6187
+ GCC_except_table6191
+ GCC_except_table6199
+ GCC_except_table6202
+ GCC_except_table6216
+ GCC_except_table6233
+ GCC_except_table6234
+ GCC_except_table6235
+ GCC_except_table6238
+ GCC_except_table6239
+ GCC_except_table6243
+ GCC_except_table6245
+ GCC_except_table6255
+ GCC_except_table6290
+ GCC_except_table6293
+ GCC_except_table6294
+ GCC_except_table6295
+ GCC_except_table6296
+ GCC_except_table6301
+ GCC_except_table6310
+ GCC_except_table6311
+ GCC_except_table6322
+ GCC_except_table6326
+ GCC_except_table6328
+ GCC_except_table6331
+ GCC_except_table6336
+ GCC_except_table635
+ GCC_except_table6353
+ GCC_except_table6365
+ GCC_except_table6366
+ GCC_except_table6367
+ GCC_except_table6375
+ GCC_except_table6386
+ GCC_except_table6395
+ GCC_except_table6398
+ GCC_except_table6399
+ GCC_except_table6400
+ GCC_except_table6401
+ GCC_except_table6403
+ GCC_except_table6406
+ GCC_except_table6407
+ GCC_except_table6408
+ GCC_except_table6414
+ GCC_except_table6429
+ GCC_except_table643
+ GCC_except_table6430
+ GCC_except_table6431
+ GCC_except_table6442
+ GCC_except_table6448
+ GCC_except_table6462
+ GCC_except_table6463
+ GCC_except_table6464
+ GCC_except_table6467
+ GCC_except_table6468
+ GCC_except_table6471
+ GCC_except_table6479
+ GCC_except_table648
+ GCC_except_table6480
+ GCC_except_table6493
+ GCC_except_table6494
+ GCC_except_table6501
+ GCC_except_table6503
+ GCC_except_table6504
+ GCC_except_table6506
+ GCC_except_table6507
+ GCC_except_table6508
+ GCC_except_table651
+ GCC_except_table6521
+ GCC_except_table6522
+ GCC_except_table6529
+ GCC_except_table6530
+ GCC_except_table6536
+ GCC_except_table6538
+ GCC_except_table654
+ GCC_except_table6543
+ GCC_except_table6544
+ GCC_except_table6549
+ GCC_except_table6552
+ GCC_except_table6557
+ GCC_except_table6558
+ GCC_except_table6559
+ GCC_except_table6560
+ GCC_except_table6561
+ GCC_except_table6563
+ GCC_except_table6564
+ GCC_except_table6565
+ GCC_except_table6569
+ GCC_except_table6580
+ GCC_except_table6582
+ GCC_except_table6583
+ GCC_except_table6584
+ GCC_except_table6585
+ GCC_except_table6591
+ GCC_except_table6594
+ GCC_except_table6597
+ GCC_except_table6598
+ GCC_except_table6606
+ GCC_except_table6607
+ GCC_except_table6608
+ GCC_except_table6610
+ GCC_except_table6611
+ GCC_except_table6612
+ GCC_except_table6613
+ GCC_except_table6615
+ GCC_except_table6617
+ GCC_except_table6620
+ GCC_except_table6621
+ GCC_except_table6622
+ GCC_except_table6623
+ GCC_except_table6624
+ GCC_except_table6625
+ GCC_except_table663
+ GCC_except_table6635
+ GCC_except_table6636
+ GCC_except_table6641
+ GCC_except_table6642
+ GCC_except_table6643
+ GCC_except_table6645
+ GCC_except_table6648
+ GCC_except_table6650
+ GCC_except_table6653
+ GCC_except_table6660
+ GCC_except_table667
+ GCC_except_table6671
+ GCC_except_table6672
+ GCC_except_table6676
+ GCC_except_table6678
+ GCC_except_table6679
+ GCC_except_table6680
+ GCC_except_table6687
+ GCC_except_table6691
+ GCC_except_table6692
+ GCC_except_table6693
+ GCC_except_table6695
+ GCC_except_table6696
+ GCC_except_table6697
+ GCC_except_table6698
+ GCC_except_table6699
+ GCC_except_table670
+ GCC_except_table6700
+ GCC_except_table6701
+ GCC_except_table6702
+ GCC_except_table6703
+ GCC_except_table681
+ GCC_except_table685
+ GCC_except_table693
+ GCC_except_table704
+ GCC_except_table716
+ GCC_except_table725
+ GCC_except_table728
+ GCC_except_table735
+ GCC_except_table738
+ GCC_except_table745
+ GCC_except_table748
+ GCC_except_table755
+ GCC_except_table758
+ GCC_except_table765
+ GCC_except_table768
+ GCC_except_table775
+ GCC_except_table778
+ GCC_except_table787
+ GCC_except_table794
+ GCC_except_table797
+ GCC_except_table806
+ GCC_except_table813
+ GCC_except_table816
+ GCC_except_table820
+ GCC_except_table825
+ GCC_except_table832
+ GCC_except_table842
+ GCC_except_table851
+ GCC_except_table853
+ GCC_except_table868
+ GCC_except_table870
+ GCC_except_table878
+ GCC_except_table895
+ GCC_except_table896
+ GCC_except_table901
+ GCC_except_table902
+ GCC_except_table905
+ GCC_except_table906
+ GCC_except_table912
+ GCC_except_table913
+ GCC_except_table918
+ GCC_except_table919
+ GCC_except_table922
+ GCC_except_table930
+ GCC_except_table931
+ GCC_except_table934
+ GCC_except_table938
+ GCC_except_table942
+ GCC_except_table943
+ GCC_except_table957
+ GCC_except_table962
+ GCC_except_table964
+ GCC_except_table969
+ GCC_except_table970
+ GCC_except_table974
+ GCC_except_table976
+ GCC_except_table983
+ GCC_except_table996
+ OBJC_IVAR_$_VZGraphicsDevice._displayPortCount
+ OBJC_IVAR_$_VZGraphicsDevice._graphicsDeviceIndex
+ OBJC_IVAR_$_VZGraphicsDevice._queue
+ OBJC_IVAR_$_VZGraphicsDevice._virtualMachine
+ OBJC_IVAR_$_VZGraphicsDisplay._uuid
+ OBJC_IVAR_$_VZGraphicsDisplayConfiguration._uuid
+ OBJC_IVAR_$_VZMacGraphicsDeviceConfiguration._displayPortCount
+ OBJC_IVAR_$_VZMacGraphicsDisplayConfiguration._displayIdentifier
+ OBJC_IVAR_$_VZVirtualMachineView._currentTouchSwipeAim
+ OBJC_IVAR_$_VZVirtualMachineView._multiTouchDevice
+ OBJC_IVAR_$__VZAppleTouchScreenConfiguration._registryProperties
+ OBJC_IVAR_$__VZMultiTouchDevice._associationIdentifier
+ OBJC_IVAR_$__VZMultiTouchDeviceConfiguration._associationIdentifier
+ OBJC_IVAR_$__VZVNCServer._graphicsDisplay
+ OBJC_IVAR_$__VZVNCServer._multiTouchDevice
+ OBJC_IVAR_$__VZVirtualMachineAccessor._graphicsDevices
+ OBJC_IVAR_$__VZVirtualMachineAccessorManager._graphicsConfiguration
+ OBJC_IVAR_$__VZVirtualMachineAccessorManager._graphicsDisplayProperties
+ _ZL16kObserverContext.11971
+ _ZN2VzL27localized_string_with_valueEP8NSStringS1_.10745
+ _ZN2VzL27localized_string_with_valueEP8NSStringS1_.11546
+ _ZN2VzL27localized_string_with_valueEP8NSStringS1_.2237
+ _ZN2VzL27localized_string_with_valueEP8NSStringS1_.2428
+ _ZN2VzL27localized_string_with_valueEP8NSStringS1_.3815
+ _ZN2VzL27localized_string_with_valueEP8NSStringS1_.4829
+ _ZN2VzL27localized_string_with_valueEP8NSStringS1_.7080
+ __OBJC_$_CLASS_METHODS_VZVirtioGraphicsDeviceConfiguration(VZPrivate)
+ __OBJC_$_INSTANCE_METHODS_VZGraphicsDevice(VZPrivate)
+ __OBJC_$_INSTANCE_METHODS_VZGraphicsDisplayConfiguration(VZPrivate)
+ __OBJC_$_INSTANCE_VARIABLES_VZGraphicsDisplayConfiguration
+ __OBJC_$_INSTANCE_VARIABLES__VZAppleTouchScreenConfiguration
+ __OBJC_$_INSTANCE_VARIABLES__VZMultiTouchDeviceConfiguration
+ __OBJC_$_PROP_LIST__VZAppleTouchScreenConfiguration
+ __OBJC_$_PROP_LIST__VZMultiTouchDevice
+ __ZL26display_for_framebuffer_idP16VZGraphicsDevicej
+ __ZL31display_configuration_with_uuidI33VZMacGraphicsDisplayConfigurationEPT_P7NSArrayIS2_EP6NSUUID
+ __ZL31display_configuration_with_uuidI36VZVirtioGraphicsScanoutConfigurationEPT_P7NSArrayIS2_EP6NSUUID
+ __ZN27ConfigurationParserDelegate27make_virtio_graphics_deviceENSt3__16vectorIU8__strongP36VZVirtioGraphicsScanoutConfigurationNS0_9allocatorIS4_EEEEN6VzCore27VirtualMachineConfiguration15GraphicsDevices6Virtio12RendererTypeEb
+ __ZN27ConfigurationParserDelegate28make_virtio_graphics_scanoutEN8Graphics4RectIjEENSt3__18optionalINS3_12basic_stringIcNS3_11char_traitsIcEENS3_9allocatorIcEEEEEE
+ __ZN27ConfigurationParserDelegate36make_paravirtualized_graphics_deviceEbbbNSt3__18optionalIjEENS0_6vectorIU8__strongP33VZMacGraphicsDisplayConfigurationNS0_9allocatorIS6_EEEEN6VzCore27VirtualMachineConfiguration15GraphicsDevices23ParavirtualizedGraphics18DeviceFeatureLevelE
+ __ZN4Base13DispatchQueue5asyncIZZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]EN4$_63clENSt3__18expectedIbNS_3Xpc5ErrorEEEEUlvE_EEvOT_
+ __ZN4Base13DispatchQueue5asyncIZZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]EN4$_28clENSt3__18expectedINS4_INS3_6vectorINS3_4pairINS3_12basic_stringIcNS3_11char_traitsIcEENS3_9allocatorIcEEEENS_3Xpc5ShmemEEENSA_ISF_EEEENS3_4errcEEENSD_5ErrorEEEEUlvE1_EEvOT_
+ __ZN4Base13DispatchQueue5asyncIZZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]EN4$_61clENSt3__18expectedINS3_8optionalIjEENS_3Xpc5ErrorEEEEUlvE_EEvOT_
+ __ZN4Base13Serialization9EncodableINSt3__17variantIJN6VzCore27VirtualMachineConfiguration15GraphicsDevices23ParavirtualizedGraphics7DisplayENS6_6Virtio7ScanoutEEEEE6encodeERNS0_7EncoderERKSB_
+ __ZN4Base13Serialization9EncodableINSt3__18optionalINS_5CfPtrIPK14__CFDictionaryEEEEE6encodeERNS0_7EncoderERKS9_
+ __ZN4Base9Messenger17decode_xpc_objectINSt3__18expectedIvN6VzCore19VirtualMachineErrorEEEEENS3_IT_NS_3Xpc5ErrorEEEPU24objcproto13OS_xpc_object8NSObject
+ __ZN4Base9Messenger25message_string_for_methodIN10VzMessages14VirtualMachine3UsbEJjNSt3__17variantIJN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageENSA_20IoUsbHostPassthroughENSA_14UsbPassthroughEEEEENS5_8expectedIvNS7_19VirtualMachineErrorEEEEENS5_12basic_stringIcNS5_11char_traitsIcEENS5_9allocatorIcEEEEMT_PFT1_DpT0_E
+ __ZN6VzCore33VirtualMachineConfigurationParserI27ConfigurationParserDelegateE39parse_paravirtualized_graphics_displaysERKNS_43VirtualMachineConfigurationDictionaryParser5ValueIPK9__CFArrayEE
+ __ZNSt3__110shared_ptrIU8__strongP7NSErrorED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ102-[VZVirtualMachineConfiguration _configurationForVirtualMachine:startOptions:queue:completionHandler:]E3$_3EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ35-[_VZVNCServer setGraphicsDisplay:]E3$_3EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ64-[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]E3$_0EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ64-[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]E3$_1EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ64-[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]E3$_2EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ64-[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]E3$_3EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]E3$_5EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]E3$_6EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]E3$_7EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]E3$_8EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]E3$_9EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]E4$_62EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ67-[VZVirtualMachine _handleStartOrRestoreSuccess:completionHandler:]E4$_25EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ68-[VZXHCIController _capturePassthroughDevicesWithCompletionHandler:]E4$_20EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ71-[VZVirtualMachine _captureUSBPassthroughDevicesWithCompletionHandler:]E4$_23EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]E4$_64EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]E4$_65EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]E4$_27EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ75-[VZXHCIController _authorizeIOUSBHostPassthroughDevice:completionHandler:]E3$_9EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ76-[VZVirtualMachine _handleStartOrRestoreError:errorState:completionHandler:]E4$_26EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]E4$_60EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ81-[VZVirtualMachineConfiguration _dispatchCompletionHandlerWithError:error:queue:]E3$_0EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]E4$_14EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E4$_11EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]E4$_18EENS_14default_deleteIS5_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ102-[VZVirtualMachine _startOrRestoreVirtualMachineWithParameters:endState:errorState:completionHandler:]EN4$_24clENS_8expectedINS5_IN8VzShared25VirtualMachineStartResultEN6VzCore19VirtualMachineErrorEEENS1_3Xpc5ErrorEEEEUlvE_EENS_14default_deleteISF_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ64-[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]EN3$_4clENS_8expectedINS5_IjN6VzCore19VirtualMachineErrorEEENS1_3Xpc5ErrorEEEEUlvE_EENS_14default_deleteISD_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]EN4$_10clENS_8expectedINS5_IvN6VzCore19VirtualMachineErrorEEENS1_3Xpc5ErrorEEEEUlvE_EENS_14default_deleteISD_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]EN4$_63clENS_8expectedIbNS1_3Xpc5ErrorEEEEUlvE0_EENS_14default_deleteISA_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]EN4$_63clENS_8expectedIbNS1_3Xpc5ErrorEEEEUlvE1_EENS_14default_deleteISA_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]EN4$_63clENS_8expectedIbNS1_3Xpc5ErrorEEEEUlvE_EENS_14default_deleteISA_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]EN4$_66clENS_8expectedIbNS1_3Xpc5ErrorEEEEUlvE0_EENS_14default_deleteISA_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]EN4$_66clENS_8expectedIbNS1_3Xpc5ErrorEEEEUlvE_EENS_14default_deleteISA_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]EN4$_28clENS_8expectedINS5_INS_6vectorINS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEENS1_3Xpc5ShmemEEENSB_ISG_EEEENS_4errcEEENSE_5ErrorEEEEUlvE1_EENS_14default_deleteISO_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]EN4$_28clENS_8expectedINS5_INS_6vectorINS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEENS1_3Xpc5ShmemEEENSB_ISG_EEEENS_4errcEEENSE_5ErrorEEEEUlvE_EENS_14default_deleteISO_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ75-[VZXHCIController _authorizeIOUSBHostPassthroughDevice:completionHandler:]EN3$_9clEvEUlvE_EENS_14default_deleteIS6_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]EN4$_61clENS_8expectedINS_8optionalIjEENS1_3Xpc5ErrorEEEEUlvE0_EENS_14default_deleteISC_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]EN4$_61clENS_8expectedINS_8optionalIjEENS1_3Xpc5ErrorEEEEUlvE_EENS_14default_deleteISC_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]EN4$_15clENS_8expectedINS5_IvN6VzCore19VirtualMachineErrorEEENS1_3Xpc5ErrorEEEEUlvE_EENS_14default_deleteISD_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]EN4$_12clENS_8expectedINS5_IvN6VzCore19VirtualMachineErrorEEENS1_3Xpc5ErrorEEEEUlvE_EENS_14default_deleteISD_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]EN4$_16clENS_8expectedINS5_IvN6VzCore19VirtualMachineErrorEEENS1_3Xpc5ErrorEEEEUlvE_EENS_14default_deleteISD_EEED1B8fe200100Ev
+ __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENS_8expectedIN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageEU8__strongP7NSErrorEEENUlNS5_INS5_IvNS6_19VirtualMachineErrorEEENS1_3Xpc5ErrorEEEE_clESJ_EUlvE_EENS_14default_deleteISM_EEED1B8fe200100Ev
+ __ZNSt3__111__introsortINS_17_ClassicAlgPolicyERZ65+[_VZCustomMMIODeviceConfiguration validateConfigurations:error:]E3$_0PN4Base5RangeIyEELb0EEEvT1_S8_T0_NS_15iterator_traitsIS8_E15difference_typeEb
+ __ZNSt3__114__split_bufferINS_7variantIJN6VzCore27VirtualMachineConfiguration17MultiTouchDevices14AvpTouchScreenENS4_14UsbTouchScreenEEEERNS_9allocatorIS7_EEED2Ev
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIN4Base10OverloadedIJZZN2Vz10make_errorERKN6VzCore19VirtualMachineErrorEENK3$_0clEvEUlRKT_E_ZZNSA_10make_errorESE_ENKSF_clEvEUlRKNS_4errcEE_ZZNSA_10make_errorESE_ENKSF_clEvEUlRKNS8_5CfPtrIP9__CFErrorEEE_EEEEEJRKNS0_6__baseILNS0_6_TraitE1EJNS_9monostateESK_SR_NSB_8Hardware12HotPlugErrorEEEEEEEDcSG_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIN4Base10OverloadedIJZZZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]ENK4$_14clEP32_VZVirtualMachineAccessorManagerENKUlR18AccessorPropertiesE_clESE_EUlP25_VZVirtualMachineAccessorE_ZZZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]ENKSA_clESC_ENKSF_clESE_EUlRNS8_3Xpc10ConnectionEE_EEEEEJRNS0_6__baseILNS0_6_TraitE1EJU6__weakSH_SK_EEEEEEDcT_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIN4Base10OverloadedIJZZZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]ENK4$_15clEP32_VZVirtualMachineAccessorManagerENKUlR18AccessorPropertiesE_clESE_EUlP25_VZVirtualMachineAccessorE_ZZZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]ENKSA_clESC_ENKSF_clESE_EUlRNS8_3Xpc10ConnectionEE_EEEEEJRNS0_6__baseILNS0_6_TraitE1EJU6__weakSH_SK_EEEEEEDcT_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIZN4Base13Serialization9EncodableINS_7variantIJN6VzCore27VirtualMachineConfiguration15GraphicsDevices23ParavirtualizedGraphics7DisplayENSE_6Virtio7ScanoutEEEEE6encodeERNS9_7EncoderERKSJ_EUlRT_E_EEJRKNS0_6__baseILNS0_6_TraitE1EJSG_SI_EEEEEEDcSP_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIZN4Base13Serialization9EncodableINS_7variantIJN6VzCore27VirtualMachineConfiguration17MultiTouchDevices14AvpTouchScreenENSE_14UsbTouchScreenEEEEE6encodeERNS9_7EncoderERKSH_EUlRT_E_EEJRKNS0_6__baseILNS0_6_TraitE1EJSF_SG_EEEEEEDcSN_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJN6VzCore27VirtualMachineConfiguration17MultiTouchDevices14AvpTouchScreenENSA_14UsbTouchScreenEEEEE19__generic_constructB8fe200100INS0_18__move_constructorISD_LNS0_6_TraitE1EEEEEvRSE_OT_EUlSL_E_JONS0_6__baseILSH_1EJSB_SC_EEEEEEDcSK_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJN6VzCore27VirtualMachineConfiguration17MultiTouchDevices14AvpTouchScreenENSA_14UsbTouchScreenEEEEE19__generic_constructB8fe200100IRKNS0_18__copy_constructorISD_LNS0_6_TraitE1EEEEEvRSE_OT_EUlSN_E_JRKNS0_6__baseILSH_1EJSB_SC_EEEEEEDcSM_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEN6VzCore8Hardware12HotPlugErrorEEEEE19__generic_constructB8fe200100INS0_18__move_constructorISI_LNS0_6_TraitE1EEEEEvRSJ_OT_EUlSQ_E_JONS0_6__baseILSM_1EJS8_S9_SE_SH_EEEEEEDcSP_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEN6VzCore8Hardware12HotPlugErrorEEEEE19__generic_constructB8fe200100IRKNS0_18__copy_constructorISI_LNS0_6_TraitE1EEEEEvRSJ_OT_EUlSS_E_JRKNS0_6__baseILSM_1EJS8_S9_SE_SH_EEEEEEDcSR_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IOZNS0_6__dtorINS0_8__traitsIJN6VzCore27VirtualMachineConfiguration15GraphicsDevices23ParavirtualizedGraphics7DisplayENSA_6Virtio7ScanoutEEEELNS0_6_TraitE1EE9__destroyB8fe200100EvEUlRT_E_JRNS0_6__baseILSG_1EJSC_SE_EEEEEEDcSI_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IOZNS0_6__dtorINS0_8__traitsIJN6VzCore27VirtualMachineConfiguration17MultiTouchDevices14AvpTouchScreenENSA_14UsbTouchScreenEEEELNS0_6_TraitE1EE9__destroyB8fe200100EvEUlRT_E_JRNS0_6__baseILSE_1EJSB_SC_EEEEEEDcSG_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IOZNS0_6__dtorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEN6VzCore8Hardware12HotPlugErrorEEEELNS0_6_TraitE1EE9__destroyB8fe200100EvEUlRT_E_JRNS0_6__baseILSJ_1EJS8_S9_SE_SH_EEEEEEDcSL_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIN4Base10OverloadedIJZZN2Vz10make_errorERKN6VzCore19VirtualMachineErrorEENK3$_0clEvEUlRKT_E_ZZNSA_10make_errorESE_ENKSF_clEvEUlRKNS_4errcEE_ZZNSA_10make_errorESE_ENKSF_clEvEUlRKNS8_5CfPtrIP9__CFErrorEEE_EEEEEJRKNS0_6__baseILNS0_6_TraitE1EJNS_9monostateESK_SR_NSB_8Hardware12HotPlugErrorEEEEEEEDcSG_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIN4Base10OverloadedIJZZZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]ENK4$_14clEP32_VZVirtualMachineAccessorManagerENKUlR18AccessorPropertiesE_clESE_EUlP25_VZVirtualMachineAccessorE_ZZZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]ENKSA_clESC_ENKSF_clESE_EUlRNS8_3Xpc10ConnectionEE_EEEEEJRNS0_6__baseILNS0_6_TraitE1EJU6__weakSH_SK_EEEEEEDcT_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIN4Base10OverloadedIJZZZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]ENK4$_15clEP32_VZVirtualMachineAccessorManagerENKUlR18AccessorPropertiesE_clESE_EUlP25_VZVirtualMachineAccessorE_ZZZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]ENKSA_clESC_ENKSF_clESE_EUlRNS8_3Xpc10ConnectionEE_EEEEEJRNS0_6__baseILNS0_6_TraitE1EJU6__weakSH_SK_EEEEEEDcT_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIZN4Base13Serialization9EncodableINS_7variantIJN6VzCore27VirtualMachineConfiguration15GraphicsDevices23ParavirtualizedGraphics7DisplayENSE_6Virtio7ScanoutEEEEE6encodeERNS9_7EncoderERKSJ_EUlRT_E_EEJRKNS0_6__baseILNS0_6_TraitE1EJSG_SI_EEEEEEDcSP_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIZN4Base13Serialization9EncodableINS_7variantIJN6VzCore27VirtualMachineConfiguration17MultiTouchDevices14AvpTouchScreenENSE_14UsbTouchScreenEEEEE6encodeERNS9_7EncoderERKSH_EUlRT_E_EEJRKNS0_6__baseILNS0_6_TraitE1EJSF_SG_EEEEEEDcSN_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJN6VzCore27VirtualMachineConfiguration17MultiTouchDevices14AvpTouchScreenENSA_14UsbTouchScreenEEEEE19__generic_constructB8fe200100INS0_18__move_constructorISD_LNS0_6_TraitE1EEEEEvRSE_OT_EUlSL_E_JONS0_6__baseILSH_1EJSB_SC_EEEEEEDcSK_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJN6VzCore27VirtualMachineConfiguration17MultiTouchDevices14AvpTouchScreenENSA_14UsbTouchScreenEEEEE19__generic_constructB8fe200100IRKNS0_18__copy_constructorISD_LNS0_6_TraitE1EEEEEvRSE_OT_EUlSN_E_JRKNS0_6__baseILSH_1EJSB_SC_EEEEEEDcSM_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEN6VzCore8Hardware12HotPlugErrorEEEEE19__generic_constructB8fe200100INS0_18__move_constructorISI_LNS0_6_TraitE1EEEEEvRSJ_OT_EUlSQ_E_JONS0_6__baseILSM_1EJS8_S9_SE_SH_EEEEEEDcSP_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEN6VzCore8Hardware12HotPlugErrorEEEEE19__generic_constructB8fe200100IRKNS0_18__copy_constructorISI_LNS0_6_TraitE1EEEEEvRSJ_OT_EUlSS_E_JRKNS0_6__baseILSM_1EJS8_S9_SE_SH_EEEEEEDcSR_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IOZNS0_6__dtorINS0_8__traitsIJN6VzCore27VirtualMachineConfiguration15GraphicsDevices23ParavirtualizedGraphics7DisplayENSA_6Virtio7ScanoutEEEELNS0_6_TraitE1EE9__destroyB8fe200100EvEUlRT_E_JRNS0_6__baseILSG_1EJSC_SE_EEEEEEDcSI_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IOZNS0_6__dtorINS0_8__traitsIJN6VzCore27VirtualMachineConfiguration17MultiTouchDevices14AvpTouchScreenENSA_14UsbTouchScreenEEEELNS0_6_TraitE1EE9__destroyB8fe200100EvEUlRT_E_JRNS0_6__baseILSE_1EJSB_SC_EEEEEEDcSG_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IOZNS0_6__dtorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEN6VzCore8Hardware12HotPlugErrorEEEELNS0_6_TraitE1EE9__destroyB8fe200100EvEUlRT_E_JRNS0_6__baseILSJ_1EJS8_S9_SE_SH_EEEEEEDcSL_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm2EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIN4Base10OverloadedIJZZN2Vz10make_errorERKN6VzCore19VirtualMachineErrorEENK3$_0clEvEUlRKT_E_ZZNSA_10make_errorESE_ENKSF_clEvEUlRKNS_4errcEE_ZZNSA_10make_errorESE_ENKSF_clEvEUlRKNS8_5CfPtrIP9__CFErrorEEE_EEEEEJRKNS0_6__baseILNS0_6_TraitE1EJNS_9monostateESK_SR_NSB_8Hardware12HotPlugErrorEEEEEEEDcSG_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm2EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEN6VzCore8Hardware12HotPlugErrorEEEEE19__generic_constructB8fe200100INS0_18__move_constructorISI_LNS0_6_TraitE1EEEEEvRSJ_OT_EUlSQ_E_JONS0_6__baseILSM_1EJS8_S9_SE_SH_EEEEEEDcSP_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm2EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEN6VzCore8Hardware12HotPlugErrorEEEEE19__generic_constructB8fe200100IRKNS0_18__copy_constructorISI_LNS0_6_TraitE1EEEEEvRSJ_OT_EUlSS_E_JRKNS0_6__baseILSM_1EJS8_S9_SE_SH_EEEEEEDcSR_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm2EEE10__dispatchB8fe200100IOZNS0_6__dtorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEN6VzCore8Hardware12HotPlugErrorEEEELNS0_6_TraitE1EE9__destroyB8fe200100EvEUlRT_E_JRNS0_6__baseILSJ_1EJS8_S9_SE_SH_EEEEEEDcSL_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm3EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIN4Base10OverloadedIJZZN2Vz10make_errorERKN6VzCore19VirtualMachineErrorEENK3$_0clEvEUlRKT_E_ZZNSA_10make_errorESE_ENKSF_clEvEUlRKNS_4errcEE_ZZNSA_10make_errorESE_ENKSF_clEvEUlRKNS8_5CfPtrIP9__CFErrorEEE_EEEEEJRKNS0_6__baseILNS0_6_TraitE1EJNS_9monostateESK_SR_NSB_8Hardware12HotPlugErrorEEEEEEEDcSG_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm3EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEN6VzCore8Hardware12HotPlugErrorEEEEE19__generic_constructB8fe200100INS0_18__move_constructorISI_LNS0_6_TraitE1EEEEEvRSJ_OT_EUlSQ_E_JONS0_6__baseILSM_1EJS8_S9_SE_SH_EEEEEEDcSP_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm3EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEN6VzCore8Hardware12HotPlugErrorEEEEE19__generic_constructB8fe200100IRKNS0_18__copy_constructorISI_LNS0_6_TraitE1EEEEEvRSJ_OT_EUlSS_E_JRKNS0_6__baseILSM_1EJS8_S9_SE_SH_EEEEEEDcSR_DpT0_
+ __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm3EEE10__dispatchB8fe200100IOZNS0_6__dtorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEN6VzCore8Hardware12HotPlugErrorEEEELNS0_6_TraitE1EE9__destroyB8fe200100EvEUlRT_E_JRNS0_6__baseILSJ_1EJS8_S9_SE_SH_EEEEEEDcSL_DpT0_
+ __ZNSt3__116__variant_detail6__ctorINS0_8__traitsIJN6VzCore27VirtualMachineConfiguration17MultiTouchDevices14AvpTouchScreenENS5_14UsbTouchScreenEEEEED2Ev
+ __ZNSt3__116__variant_detail6__ctorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEN6VzCore8Hardware12HotPlugErrorEEEEED2Ev
+ __ZNSt3__117__call_once_proxyB8fe200100INS_5tupleIJOZ55+[VZVirtualMachineConfiguration maximumAllowedCPUCount]E3$_4EEEEEvPv
+ __ZNSt3__120__shared_ptr_emplaceIU8__strongP7NSErrorNS_9allocatorIS3_EEE16__on_zero_sharedEv
+ __ZNSt3__120__shared_ptr_emplaceIU8__strongP7NSErrorNS_9allocatorIS3_EEE21__on_zero_shared_weakEv
+ __ZNSt3__120__shared_ptr_emplaceIU8__strongP7NSErrorNS_9allocatorIS3_EEED0Ev
+ __ZNSt3__120__shared_ptr_emplaceIU8__strongP7NSErrorNS_9allocatorIS3_EEED1Ev
+ __ZNSt3__127__insertion_sort_incompleteB8fe200100INS_17_ClassicAlgPolicyERZ65+[_VZCustomMMIODeviceConfiguration validateConfigurations:error:]E3$_0PN4Base5RangeIyEEEEbT1_S8_T0_
+ __ZNSt3__128__exception_guard_exceptionsINS_29_AllocatorDestroyRangeReverseINS_9allocatorINS_7variantIJN6VzCore27VirtualMachineConfiguration17MultiTouchDevices14AvpTouchScreenENS6_14UsbTouchScreenEEEEEEPS9_EEED2B8fe200100Ev
+ __ZNSt3__15tupleIJN4Base3Xpc6ObjectEZ102-[VZVirtualMachine _startOrRestoreVirtualMachineWithParameters:endState:errorState:completionHandler:]E4$_24EED1Ev
+ __ZNSt3__15tupleIJN4Base3Xpc6ObjectEZ64-[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]E3$_4EED1Ev
+ __ZNSt3__15tupleIJN4Base3Xpc6ObjectEZ64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]E4$_10EED1Ev
+ __ZNSt3__15tupleIJN4Base3Xpc6ObjectEZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]E4$_63EED1Ev
+ __ZNSt3__15tupleIJN4Base3Xpc6ObjectEZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]E4$_61EED1Ev
+ __ZNSt3__15tupleIJN4Base3Xpc6ObjectEZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]E4$_15EED1Ev
+ __ZNSt3__15tupleIJN4Base3Xpc6ObjectEZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E4$_12EED1Ev
+ __ZNSt3__15tupleIJN4Base3Xpc6ObjectEZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]E4$_16EED1Ev
+ __ZNSt3__15tupleIJN4Base3Xpc6ObjectEZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENS_8expectedIN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageEU8__strongP7NSErrorEEEUlNS5_INS5_IvNS6_19VirtualMachineErrorEEENS2_5ErrorEEEE_EED1Ev
+ __ZNSt3__16vectorIN6VzCore27VirtualMachineConfiguration15GraphicsDevices23ParavirtualizedGraphics7DisplayENS_9allocatorIS5_EEED1B8fe200100Ev
+ __ZNSt3__16vectorINS_7variantIJN6VzCore27VirtualMachineConfiguration17MultiTouchDevices14AvpTouchScreenENS4_14UsbTouchScreenEEEENS_9allocatorIS7_EEE20__throw_length_errorB8fe200100Ev
+ __ZNSt3__16vectorINS_7variantIJN6VzCore27VirtualMachineConfiguration17MultiTouchDevices14AvpTouchScreenENS4_14UsbTouchScreenEEEENS_9allocatorIS7_EEED1B8fe200100Ev
+ __ZNSt3__17__sort5B8fe200100INS_17_ClassicAlgPolicyERZ65+[_VZCustomMMIODeviceConfiguration validateConfigurations:error:]E3$_0PN4Base5RangeIyEELi0EEEvT1_S8_S8_S8_S8_T0_
+ __ZNSt3__17variantIJN6VzCore27VirtualMachineConfiguration15GraphicsDevices23ParavirtualizedGraphics7DisplayENS3_6Virtio7ScanoutEEED1B8fe200100Ev
+ __ZNSt3__17variantIJN6VzCore27VirtualMachineConfiguration15GraphicsDevices23ParavirtualizedGraphics7DisplayENS3_6Virtio7ScanoutEEED2B8fe200100Ev
+ __ZNSt3__17variantIJN6VzCore27VirtualMachineConfiguration17MultiTouchDevices14AvpTouchScreenENS3_14UsbTouchScreenEEED2B8fe200100Ev
+ __ZNSt3__17variantIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEN6VzCore8Hardware12HotPlugErrorEEED1B8fe200100Ev
+ __ZNSt3__18expectedIN8VzShared29VirtualMachineStartParametersEU8__strongP7NSErrorED1B8fe200100Ev
+ __ZNSt3__18expectedINS0_IjN6VzCore19VirtualMachineErrorEEEN4Base3Xpc5ErrorEED1B8fe200100Ev
+ __ZNSt3__18expectedINS0_IvN6VzCore19VirtualMachineErrorEEEN4Base3Xpc5ErrorEED1B8fe200100Ev
+ __ZNSt3__18expectedINS_6vectorIU8__strongP33VZMacGraphicsDisplayConfigurationNS_9allocatorIS4_EEEENS_7variantIJN6VzCore20ConfigurationParsing5Error2CfENSB_7GenericENSB_9EmptyPathENSB_8EmptyKeyENSB_10MissingKeyENSB_16InvalidKeyLengthENSB_14InvalidKeyTypeENSB_15InvalidKeyValueENSB_18InvalidNumberValueENSB_16InvalidEnumValueENSB_19InvalidArchitectureENSB_16IncompatibleKeysENSB_14UnsupportedKeyEEEEED1B8fe200100Ev
+ __ZNSt3__18expectedIU8__strongP36VZVirtioGraphicsScanoutConfigurationNS_7variantIJN6VzCore20ConfigurationParsing5Error2CfENS7_7GenericENS7_9EmptyPathENS7_8EmptyKeyENS7_10MissingKeyENS7_16InvalidKeyLengthENS7_14InvalidKeyTypeENS7_15InvalidKeyValueENS7_18InvalidNumberValueENS7_16InvalidEnumValueENS7_19InvalidArchitectureENS7_16IncompatibleKeysENS7_14UnsupportedKeyEEEEED1B8fe200100Ev
+ __ZNSt3__18expectedIZN6VzCore33VirtualMachineConfigurationParserI27ConfigurationParserDelegateE24parse_multi_touch_deviceERKNS1_43VirtualMachineConfigurationDictionaryParser5ValueIPK14__CFDictionaryEEE4TypeNS_7variantIJNS1_20ConfigurationParsing5Error2CfENSG_7GenericENSG_9EmptyPathENSG_8EmptyKeyENSG_10MissingKeyENSG_16InvalidKeyLengthENSG_14InvalidKeyTypeENSG_15InvalidKeyValueENSG_18InvalidNumberValueENSG_16InvalidEnumValueENSG_19InvalidArchitectureENSG_16IncompatibleKeysENSG_14UnsupportedKeyEEEEED2B8fe200100Ev
+ __ZNSt3__18optionalINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEEC1B8fe200100ERKS7_
+ __ZNSt3__18optionalINS_7variantIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEN6VzCore8Hardware12HotPlugErrorEEEEED1Ev
+ __ZNSt3__18optionalINS_8expectedIjN6VzCore19VirtualMachineErrorEEEED2Ev
+ __ZTINSt3__120__shared_ptr_emplaceIU8__strongP7NSErrorNS_9allocatorIS3_EEEE
+ __ZTSNSt3__120__shared_ptr_emplaceIU8__strongP7NSErrorNS_9allocatorIS3_EEEE
+ __ZTVNSt3__120__shared_ptr_emplaceIU8__strongP7NSErrorNS_9allocatorIS3_EEEE
+ __ZZ102-[VZVirtualMachineConfiguration _configurationForVirtualMachine:startOptions:queue:completionHandler:]EN3$_3D1Ev
+ __ZZ107-[VZVirtualMachineConfiguration _getUSBMassStorageDevice:session:usbControllerIndex:usbDeviceIndex:result:]EN3$_2D1Ev
+ __ZZ43-[VZVirtualMachine _invalidateConnections:]EN4$_55D1Ev
+ __ZZ64-[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]EN3$_4D1Ev
+ __ZZ64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]EN4$_10D1Ev
+ __ZZ68-[VZXHCIController _capturePassthroughDevicesWithCompletionHandler:]EN4$_19D1Ev
+ __ZZ68-[VZXHCIController _capturePassthroughDevicesWithCompletionHandler:]EN4$_20D1Ev
+ __ZZ71-[VZVirtualMachine _captureUSBPassthroughDevicesWithCompletionHandler:]EN4$_22D1Ev
+ __ZZ71-[VZVirtualMachine _captureUSBPassthroughDevicesWithCompletionHandler:]EN4$_23D1Ev
+ __ZZ75-[VZXHCIController _authorizeIOUSBHostPassthroughDevice:completionHandler:]EN3$_9D1Ev
+ __ZZ76-[VZVirtualMachine _handleStartOrRestoreError:errorState:completionHandler:]EN4$_26D1Ev
+ __ZZ84-[VZVirtualMachineConfiguration getStorageDevice:session:storageDeviceIndex:result:]EN3$_1D1Ev
+ __ZZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]EN4$_15D1Ev
+ __ZZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]EN4$_12D1Ev
+ __ZZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]EN4$_17D1Ev
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ102-[VZVirtualMachineConfiguration _configurationForVirtualMachine:startOptions:queue:completionHandler:]E3$_3EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ35-[_VZVNCServer setGraphicsDisplay:]E3$_3EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ64-[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]E3$_0EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ64-[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]E3$_1EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ64-[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]E3$_2EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ64-[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]E3$_3EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]E3$_5EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]E3$_6EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]E3$_7EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]E3$_8EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]E3$_9EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]E4$_62EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ67-[VZVirtualMachine _handleStartOrRestoreSuccess:completionHandler:]E4$_25EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ68-[VZXHCIController _capturePassthroughDevicesWithCompletionHandler:]E4$_20EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ71-[VZVirtualMachine _captureUSBPassthroughDevicesWithCompletionHandler:]E4$_23EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]E4$_64EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]E4$_65EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]E4$_27EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ75-[VZXHCIController _authorizeIOUSBHostPassthroughDevice:completionHandler:]E3$_9EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ76-[VZVirtualMachine _handleStartOrRestoreError:errorState:completionHandler:]E4$_26EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]E4$_60EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ81-[VZVirtualMachineConfiguration _dispatchCompletionHandlerWithError:error:queue:]E3$_0EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]E4$_14EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E4$_11EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]E4$_18EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ102-[VZVirtualMachine _startOrRestoreVirtualMachineWithParameters:endState:errorState:completionHandler:]EN4$_24clENS2_8expectedINS9_IN8VzShared25VirtualMachineStartResultEN6VzCore19VirtualMachineErrorEEENS_3Xpc5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSJ_EEEvSP_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ64-[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]EN3$_4clENS2_8expectedINS9_IjN6VzCore19VirtualMachineErrorEEENS_3Xpc5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSH_EEEvSN_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]EN4$_10clENS2_8expectedINS9_IvN6VzCore19VirtualMachineErrorEEENS_3Xpc5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSH_EEEvSN_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]EN4$_63clENS2_8expectedIbNS_3Xpc5ErrorEEEEUlvE0_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSE_EEEvSK_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]EN4$_63clENS2_8expectedIbNS_3Xpc5ErrorEEEEUlvE1_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSE_EEEvSK_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]EN4$_63clENS2_8expectedIbNS_3Xpc5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSE_EEEvSK_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]EN4$_66clENS2_8expectedIbNS_3Xpc5ErrorEEEEUlvE0_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSE_EEEvSK_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]EN4$_66clENS2_8expectedIbNS_3Xpc5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSE_EEEvSK_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]EN4$_28clENS2_8expectedINS9_INS2_6vectorINS2_4pairINS2_12basic_stringIcNS2_11char_traitsIcEENS2_9allocatorIcEEEENS_3Xpc5ShmemEEENSF_ISK_EEEENS2_4errcEEENSI_5ErrorEEEEUlvE1_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSS_EEEvSY_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]EN4$_28clENS2_8expectedINS9_INS2_6vectorINS2_4pairINS2_12basic_stringIcNS2_11char_traitsIcEENS2_9allocatorIcEEEENS_3Xpc5ShmemEEENSF_ISK_EEEENS2_4errcEEENSI_5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSS_EEEvSY_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ75-[VZXHCIController _authorizeIOUSBHostPassthroughDevice:completionHandler:]EN3$_9clEvEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSA_EEEvSG_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]EN4$_61clENS2_8expectedINS2_8optionalIjEENS_3Xpc5ErrorEEEEUlvE0_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSG_EEEvSM_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]EN4$_61clENS2_8expectedINS2_8optionalIjEENS_3Xpc5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSG_EEEvSM_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]EN4$_15clENS2_8expectedINS9_IvN6VzCore19VirtualMachineErrorEEENS_3Xpc5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSH_EEEvSN_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]EN4$_12clENS2_8expectedINS9_IvN6VzCore19VirtualMachineErrorEEENS_3Xpc5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSH_EEEvSN_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]EN4$_16clENS2_8expectedINS9_IvN6VzCore19VirtualMachineErrorEEENS_3Xpc5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSH_EEEvSN_
+ __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENS2_8expectedIN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageEU8__strongP7NSErrorEEENUlNS9_INS9_IvNSA_19VirtualMachineErrorEEENS_3Xpc5ErrorEEEE_clESN_EUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSQ_EEEvSW_
+ __ZZN4Base8BlockPtrIFvNSt3__18expectedIN6VzCore27VirtualMachineConfiguration13StorageDeviceEU8__strongP7NSErrorEEEE13from_callableIZ84-[VZVirtualMachineConfiguration getStorageDevice:session:storageDeviceIndex:result:]E3$_1EESB_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvNSt3__18expectedIN6VzCore27VirtualMachineConfiguration13StorageDeviceEU8__strongP7NSErrorEEEE13from_callableIZ84-[VZVirtualMachineConfiguration getStorageDevice:session:storageDeviceIndex:result:]E3$_1EESB_OT_ENUlPKvE_8__invokeESH_
+ __ZZN4Base8BlockPtrIFvNSt3__18expectedIN6VzCore27VirtualMachineConfiguration13StorageDeviceEU8__strongP7NSErrorEEEE13from_callableIZ84-[VZVirtualMachineConfiguration getStorageDevice:session:storageDeviceIndex:result:]E3$_1EESB_OT_ENUlPvS9_E_8__invokeESG_S9_
+ __ZZN4Base8BlockPtrIFvNSt3__18expectedIN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageEU8__strongP7NSErrorEEEE13from_callableIZ107-[VZVirtualMachineConfiguration _getUSBMassStorageDevice:session:usbControllerIndex:usbDeviceIndex:result:]E3$_2EESD_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvNSt3__18expectedIN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageEU8__strongP7NSErrorEEEE13from_callableIZ107-[VZVirtualMachineConfiguration _getUSBMassStorageDevice:session:usbControllerIndex:usbDeviceIndex:result:]E3$_2EESD_OT_ENUlPKvE_8__invokeESJ_
+ __ZZN4Base8BlockPtrIFvNSt3__18expectedIN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageEU8__strongP7NSErrorEEEE13from_callableIZ107-[VZVirtualMachineConfiguration _getUSBMassStorageDevice:session:usbControllerIndex:usbDeviceIndex:result:]E3$_2EESD_OT_ENUlPvSB_E_8__invokeESI_SB_
+ __ZZN4Base8BlockPtrIFvNSt3__18expectedINS1_6vectorINS1_4pairINS1_12basic_stringIcNS1_11char_traitsIcEENS1_9allocatorIcEEEENS_3Xpc5ShmemEEENS8_ISD_EEEEU8__strongP7NSErrorEEEE13from_callableIZ64-[VZVirtualMachine(VZPrivate) _createCoreWithCompletionHandler:]E4$_58EESL_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvNSt3__18expectedINS1_6vectorINS1_4pairINS1_12basic_stringIcNS1_11char_traitsIcEENS1_9allocatorIcEEEENS_3Xpc5ShmemEEENS8_ISD_EEEEU8__strongP7NSErrorEEEE13from_callableIZ64-[VZVirtualMachine(VZPrivate) _createCoreWithCompletionHandler:]E4$_58EESL_OT_ENUlPKvE_8__invokeESR_
+ __ZZN4Base8BlockPtrIFvNSt3__18expectedINS1_6vectorINS1_4pairINS1_12basic_stringIcNS1_11char_traitsIcEENS1_9allocatorIcEEEENS_3Xpc5ShmemEEENS8_ISD_EEEEU8__strongP7NSErrorEEEE13from_callableIZ64-[VZVirtualMachine(VZPrivate) _createCoreWithCompletionHandler:]E4$_58EESL_OT_ENUlPvSJ_E_8__invokeESQ_SJ_
+ __ZZN4Base8BlockPtrIFvNSt3__18expectedINS1_6vectorINS1_4pairINS1_12basic_stringIcNS1_11char_traitsIcEENS1_9allocatorIcEEEENS_3Xpc5ShmemEEENS8_ISD_EEEEU8__strongP7NSErrorEEEE13from_callableIZ65-[VZVirtualMachine(VZPrivate) _createCoresWithCompletionHandler:]E4$_59EESL_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvNSt3__18expectedINS1_6vectorINS1_4pairINS1_12basic_stringIcNS1_11char_traitsIcEENS1_9allocatorIcEEEENS_3Xpc5ShmemEEENS8_ISD_EEEEU8__strongP7NSErrorEEEE13from_callableIZ65-[VZVirtualMachine(VZPrivate) _createCoresWithCompletionHandler:]E4$_59EESL_OT_ENUlPKvE_8__invokeESR_
+ __ZZN4Base8BlockPtrIFvNSt3__18expectedINS1_6vectorINS1_4pairINS1_12basic_stringIcNS1_11char_traitsIcEENS1_9allocatorIcEEEENS_3Xpc5ShmemEEENS8_ISD_EEEEU8__strongP7NSErrorEEEE13from_callableIZ65-[VZVirtualMachine(VZPrivate) _createCoresWithCompletionHandler:]E4$_59EESL_OT_ENUlPvSJ_E_8__invokeESQ_SJ_
+ __ZZN4Base8BlockPtrIFvP7NSErrorEE13from_callableIZ101-[VZXHCIController _authorizeAndAttachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E3$_8EES4_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvP7NSErrorEE13from_callableIZ101-[VZXHCIController _authorizeAndAttachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E3$_8EES4_OT_ENUlPKvE_8__invokeESA_
+ __ZZN4Base8BlockPtrIFvP7NSErrorEE13from_callableIZ101-[VZXHCIController _authorizeAndAttachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E3$_8EES4_OT_ENUlPvS2_E_8__invokeES9_S2_
+ __ZZN4Base8BlockPtrIFvP7NSErrorEE13from_callableIZ68-[VZXHCIController _capturePassthroughDevicesWithCompletionHandler:]E4$_19EES4_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvP7NSErrorEE13from_callableIZ68-[VZXHCIController _capturePassthroughDevicesWithCompletionHandler:]E4$_19EES4_OT_ENUlPKvE_8__invokeESA_
+ __ZZN4Base8BlockPtrIFvP7NSErrorEE13from_callableIZ68-[VZXHCIController _capturePassthroughDevicesWithCompletionHandler:]E4$_19EES4_OT_ENUlPvS2_E_8__invokeES9_S2_
+ __ZZN4Base8BlockPtrIFvP7NSErrorEE13from_callableIZ71-[VZVirtualMachine _captureUSBPassthroughDevicesWithCompletionHandler:]E4$_22EES4_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvP7NSErrorEE13from_callableIZ71-[VZVirtualMachine _captureUSBPassthroughDevicesWithCompletionHandler:]E4$_22EES4_OT_ENUlPKvE_8__invokeESA_
+ __ZZN4Base8BlockPtrIFvP7NSErrorEE13from_callableIZ71-[VZVirtualMachine _captureUSBPassthroughDevicesWithCompletionHandler:]E4$_22EES4_OT_ENUlPvS2_E_8__invokeES9_S2_
+ __ZZN4Base8BlockPtrIFvP7NSErrorEE13from_callableIZZ120-[VZVirtualMachine _configureAndStartOrRestoreWithOptions:saveFileURL:endState:errorState:connection:completionHandler:]EN4$_21clENSt3__18expectedIN6VzCore27VirtualMachineConfigurationEU8__strongS2_EEEUlS2_E_EES4_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvP7NSErrorEE13from_callableIZZ120-[VZVirtualMachine _configureAndStartOrRestoreWithOptions:saveFileURL:endState:errorState:connection:completionHandler:]EN4$_21clENSt3__18expectedIN6VzCore27VirtualMachineConfigurationEU8__strongS2_EEEUlS2_E_EES4_OT_ENUlPKvE_8__invokeESH_
+ __ZZN4Base8BlockPtrIFvP7NSErrorEE13from_callableIZZ120-[VZVirtualMachine _configureAndStartOrRestoreWithOptions:saveFileURL:endState:errorState:connection:completionHandler:]EN4$_21clENSt3__18expectedIN6VzCore27VirtualMachineConfigurationEU8__strongS2_EEEUlS2_E_EES4_OT_ENUlPvS2_E_8__invokeESG_S2_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyINSt3__18expectedINS9_6vectorINS9_4pairINS9_12basic_stringIcNS9_11char_traitsIcEENS9_9allocatorIcEEEENS_3Xpc5ShmemEEENSG_ISL_EEEENS9_4errcEEEZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]E4$_28JbEEEvS3_PKcONS9_5tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyINSt3__18expectedINS9_6vectorINS9_4pairINS9_12basic_stringIcNS9_11char_traitsIcEENS9_9allocatorIcEEEENS_3Xpc5ShmemEEENSG_ISL_EEEENS9_4errcEEEZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]E4$_28JbEEEvS3_PKcONS9_5tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeES14_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyINSt3__18expectedINS9_6vectorINS9_4pairINS9_12basic_stringIcNS9_11char_traitsIcEENS9_9allocatorIcEEEENS_3Xpc5ShmemEEENSG_ISL_EEEENS9_4errcEEEZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]E4$_28JbEEEvS3_PKcONS9_5tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeES13_S3_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices14UsbPassthroughEZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]E4$_15EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices14UsbPassthroughEZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]E4$_15EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeESR_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices14UsbPassthroughEZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]E4$_15EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESQ_S3_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices20IoUsbHostPassthroughEZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E4$_12EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices20IoUsbHostPassthroughEZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E4$_12EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeESR_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices20IoUsbHostPassthroughEZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E4$_12EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESQ_S3_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmNSt3__17variantIJN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageENSI_20IoUsbHostPassthroughENSI_14UsbPassthroughEEEEZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENSD_8expectedISJ_U8__strongP7NSErrorEEEUlNSO_INSO_IvNSF_19VirtualMachineErrorEEENS_3Xpc5ErrorEEEE_EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmNSt3__17variantIJN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageENSI_20IoUsbHostPassthroughENSI_14UsbPassthroughEEEEZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENSD_8expectedISJ_U8__strongP7NSErrorEEEUlNSO_INSO_IvNSF_19VirtualMachineErrorEEENS_3Xpc5ErrorEEEE_EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeES17_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmNSt3__17variantIJN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageENSI_20IoUsbHostPassthroughENSI_14UsbPassthroughEEEEZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENSD_8expectedISJ_U8__strongP7NSErrorEEEUlNSO_INSO_IvNSF_19VirtualMachineErrorEEENS_3Xpc5ErrorEEEE_EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeES16_S3_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17detach_usb_deviceEEEJRmNS_4UuidEZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]E4$_16EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17detach_usb_deviceEEEJRmNS_4UuidEZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]E4$_16EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeESN_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17detach_usb_deviceEEEJRmNS_4UuidEZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]E4$_16EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESM_S3_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb30get_usb_controller_location_idEEEJZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]E4$_61EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb30get_usb_controller_location_idEEEJZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]E4$_61EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeESL_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb30get_usb_controller_location_idEEEJZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]E4$_61EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESK_S3_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine7Display14attach_displayEEEJRmNSt3__17variantIJN6VzCore27VirtualMachineConfiguration15GraphicsDevices23ParavirtualizedGraphics7DisplayENSH_6Virtio7ScanoutEEEEZ64-[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]E3$_4EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine7Display14attach_displayEEEJRmNSt3__17variantIJN6VzCore27VirtualMachineConfiguration15GraphicsDevices23ParavirtualizedGraphics7DisplayENSH_6Virtio7ScanoutEEEEZ64-[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]E3$_4EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeESW_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine7Display14attach_displayEEEJRmNSt3__17variantIJN6VzCore27VirtualMachineConfiguration15GraphicsDevices23ParavirtualizedGraphics7DisplayENSH_6Virtio7ScanoutEEEEZ64-[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]E3$_4EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESV_S3_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine7Display14detach_displayEEEJRmSC_Z64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]E4$_10EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine7Display14detach_displayEEEJRmSC_Z64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]E4$_10EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeESM_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine7Display14detach_displayEEEJRmSC_Z64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]E4$_10EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESL_S3_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine9LifeCycle16start_or_restoreEEEJN8VzShared29VirtualMachineStartParametersEZ102-[VZVirtualMachine _startOrRestoreVirtualMachineWithParameters:endState:errorState:completionHandler:]E4$_24EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine9LifeCycle16start_or_restoreEEEJN8VzShared29VirtualMachineStartParametersEZ102-[VZVirtualMachine _startOrRestoreVirtualMachineWithParameters:endState:errorState:completionHandler:]E4$_24EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeESN_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine9LifeCycle16start_or_restoreEEEJN8VzShared29VirtualMachineStartParametersEZ102-[VZVirtualMachine _startOrRestoreVirtualMachineWithParameters:endState:errorState:completionHandler:]E4$_24EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESM_S3_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine9LifeCycle5resetEEEJRN6VzCore9ResetTypeEZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]E4$_63EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine9LifeCycle5resetEEEJRN6VzCore9ResetTypeEZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]E4$_63EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeESO_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine9LifeCycle5resetEEEJRN6VzCore9ResetTypeEZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]E4$_63EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESN_S3_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIbZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]E4$_66JEEEvS3_PKcONSt3__15tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIbZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]E4$_66JEEEvS3_PKcONSt3__15tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeESO_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIbZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]E4$_66JEEEvS3_PKcONSt3__15tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESN_S3_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIbZ98-[VZVirtualMachine networkBlockDeviceDidAttemptToReconnectForStorageDeviceAtIndex:withAttachment:]E4$_54JjNSt3__18optionalINSA_7variantIJN6VzCore27VirtualMachineConfiguration13StorageDevice11Attachments9DiskImageENSG_15HostBlockDeviceENSG_18NetworkBlockDeviceENSG_12TemporaryRamEEEEEEEEEvS3_PKcONSA_5tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_E10descriptor
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIbZ98-[VZVirtualMachine networkBlockDeviceDidAttemptToReconnectForStorageDeviceAtIndex:withAttachment:]E4$_54JjNSt3__18optionalINSA_7variantIJN6VzCore27VirtualMachineConfiguration13StorageDevice11Attachments9DiskImageENSG_15HostBlockDeviceENSG_18NetworkBlockDeviceENSG_12TemporaryRamEEEEEEEEEvS3_PKcONSA_5tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeES10_
+ __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIbZ98-[VZVirtualMachine networkBlockDeviceDidAttemptToReconnectForStorageDeviceAtIndex:withAttachment:]E4$_54JjNSt3__18optionalINSA_7variantIJN6VzCore27VirtualMachineConfiguration13StorageDevice11Attachments9DiskImageENSG_15HostBlockDeviceENSG_18NetworkBlockDeviceENSG_12TemporaryRamEEEEEEEEEvS3_PKcONSA_5tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESZ_S3_
+ __ZZN4Base9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices14UsbPassthroughEZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]E4$_15EEEvPU24objcproto13OS_xpc_object8NSObjectNS_13DispatchQueueEDpOT0_ENUlSE_E_D1Ev
+ __ZZN4Base9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices20IoUsbHostPassthroughEZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E4$_12EEEvPU24objcproto13OS_xpc_object8NSObjectNS_13DispatchQueueEDpOT0_ENUlSE_E_D1Ev
+ __ZZN4Base9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmNSt3__17variantIJN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageENSB_20IoUsbHostPassthroughENSB_14UsbPassthroughEEEEZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENS6_8expectedISC_U8__strongP7NSErrorEEEUlNSH_INSH_IvNS8_19VirtualMachineErrorEEENS_3Xpc5ErrorEEEE_EEEvPU24objcproto13OS_xpc_object8NSObjectNS_13DispatchQueueEDpOT0_ENUlSU_E_D1Ev
+ __ZZN4Base9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17detach_usb_deviceEEEJRmNS_4UuidEZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]E4$_16EEEvPU24objcproto13OS_xpc_object8NSObjectNS_13DispatchQueueEDpOT0_ENUlSA_E_D1Ev
+ __ZZN4Base9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine7Display14attach_displayEEEJRmNSt3__17variantIJN6VzCore27VirtualMachineConfiguration15GraphicsDevices23ParavirtualizedGraphics7DisplayENSA_6Virtio7ScanoutEEEEZ64-[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]E3$_4EEEvPU24objcproto13OS_xpc_object8NSObjectNS_13DispatchQueueEDpOT0_ENUlSJ_E_D1Ev
+ __ZZN4Base9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine7Display14detach_displayEEEJRmS5_Z64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]E4$_10EEEvPU24objcproto13OS_xpc_object8NSObjectNS_13DispatchQueueEDpOT0_ENUlS9_E_D1Ev
+ __ZZZ102-[VZVirtualMachine _startOrRestoreVirtualMachineWithParameters:endState:errorState:completionHandler:]EN4$_24clENSt3__18expectedINS1_IN8VzShared25VirtualMachineStartResultEN6VzCore19VirtualMachineErrorEEEN4Base3Xpc5ErrorEEEENUlvE_D1Ev
+ __ZZZ120-[VZVirtualMachine _configureAndStartOrRestoreWithOptions:saveFileURL:endState:errorState:connection:completionHandler:]EN4$_21clENSt3__18expectedIN6VzCore27VirtualMachineConfigurationEU8__strongP7NSErrorEEENUlS5_E_D1Ev
+ __ZZZ64-[VZGraphicsDevice(VZPrivate) _attachDisplay:completionHandler:]EN3$_4clENSt3__18expectedINS1_IjN6VzCore19VirtualMachineErrorEEEN4Base3Xpc5ErrorEEEENUlvE_D1Ev
+ __ZZZ64-[VZGraphicsDevice(VZPrivate) _detachDisplay:completionHandler:]EN4$_10clENSt3__18expectedINS1_IvN6VzCore19VirtualMachineErrorEEEN4Base3Xpc5ErrorEEEENUlvE_D1Ev
+ __ZZZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]EN4$_28clENSt3__18expectedINS1_INS0_6vectorINS0_4pairINS0_12basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEEN4Base3Xpc5ShmemEEENS7_ISD_EEEENS0_4errcEEENSB_5ErrorEEEENKUlvE0_clEv
+ __ZZZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]EN4$_28clENSt3__18expectedINS1_INS0_6vectorINS0_4pairINS0_12basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEEN4Base3Xpc5ShmemEEENS7_ISD_EEEENS0_4errcEEENSB_5ErrorEEEENUlvE_D1Ev
+ __ZZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENSt3__18expectedIN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageEU8__strongP7NSErrorEEENUlNS1_INS1_IvNS2_19VirtualMachineErrorEEEN4Base3Xpc5ErrorEEEE_D1Ev
+ __ZZZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]EN4$_15clENSt3__18expectedINS1_IvN6VzCore19VirtualMachineErrorEEEN4Base3Xpc5ErrorEEEENUlvE_D1Ev
+ __ZZZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]EN4$_12clENSt3__18expectedINS1_IvN6VzCore19VirtualMachineErrorEEEN4Base3Xpc5ErrorEEEENUlvE_D1Ev
+ __ZZZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]EN4$_16clENSt3__18expectedINS1_IvN6VzCore19VirtualMachineErrorEEEN4Base3Xpc5ErrorEEEENUlvE_D1Ev
+ __ZZZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENSt3__18expectedIN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageEU8__strongP7NSErrorEEENUlNS1_INS1_IvNS2_19VirtualMachineErrorEEEN4Base3Xpc5ErrorEEEE_clESG_ENUlvE_D1Ev
+ ____ZZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]ENK4$_14clEP32_VZVirtualMachineAccessorManager_block_invoke
+ ____ZZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]ENK4$_15clEP32_VZVirtualMachineAccessorManager_block_invoke
+ ___block_descriptor_40_ea8_32c104_ZTSKZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]E4$_15_e42_v16?0"_VZVirtualMachineAccessorManager"8l
+ ___block_descriptor_40_ea8_32c143_ZTSKZZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]ENK4$_14clEP32_VZVirtualMachineAccessorManagerEUlR18AccessorPropertiesE__e9_v16?0^v8l
+ ___block_descriptor_40_ea8_32c171_ZTSKZZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]ENK4$_15clEP32_VZVirtualMachineAccessorManagerEUlR18AccessorPropertiesE__e9_v16?0^v8l
+ ___block_descriptor_40_ea8_32c61_ZTSKZ47-[VZVirtualMachine _configureCustomMMIODevices]E4$_51_e49_v32?0"_VZCustomMMIODeviceConfiguration"8Q16^B24l
+ ___block_descriptor_40_ea8_32c76_ZTSKZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]E4$_14_e42_v16?0"_VZVirtualMachineAccessorManager"8l
+ ___block_descriptor_48_ea8_32c53_ZTSKZ39-[VZVirtualMachine _initUSBControllers]E4$_52_e45_v32?0"VZUSBControllerConfiguration"8Q16^B24l
+ ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_39_e54_v32?0"VZDirectorySharingDeviceConfiguration"8Q16^B24l
+ ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_40_e51_v32?0"VZMemoryBalloonDeviceConfiguration"8Q16^B24l
+ ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_41_e45_v32?0"VZNetworkDeviceConfiguration"8Q16^B24l
+ ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_42_e44_v32?0"VZSocketDeviceConfiguration"8Q16^B24l
+ ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_44_e46_v32?0"VZGraphicsDeviceConfiguration"8Q16^B24l
+ ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_45_e43_v32?0"VZAudioDeviceConfiguration"8Q16^B24l
+ ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_46_e49_v32?0"_VZMultiTouchDeviceConfiguration"8Q16^B24l
+ ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_47_e50_v32?0"_VZPowerSourceDeviceConfiguration"8Q16^B24l
+ ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_48_e42_v32?0"VZSerialPortConfiguration"8Q16^B24l
+ ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_50_e44_v32?0"_VZCoprocessorConfiguration"8Q16^B24l
+ ___block_descriptor_48_ea8_32c97_ZTSKZ83-[_VZVirtualMachineAccessorManager observeValueForKeyPath:ofObject:change:context:]E4$_16_e26_v16?0"VZVirtualMachine"8l
+ ___block_descriptor_56_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_43_e45_v32?0"VZStorageDeviceConfiguration"8Q16^B24l
+ ___block_descriptor_56_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_49_e45_v32?0"VZConsoleDeviceConfiguration"8Q16^B24l
+ ___copy_helper_block_ea8_32c104_ZTSKZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]E4$_15
+ ___copy_helper_block_ea8_32c143_ZTSKZZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]ENK4$_14clEP32_VZVirtualMachineAccessorManagerEUlR18AccessorPropertiesE_
+ ___copy_helper_block_ea8_32c171_ZTSKZZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]ENK4$_15clEP32_VZVirtualMachineAccessorManagerEUlR18AccessorPropertiesE_
+ ___copy_helper_block_ea8_32c53_ZTSKZ39-[VZVirtualMachine _initUSBControllers]E4$_52
+ ___copy_helper_block_ea8_32c61_ZTSKZ47-[VZVirtualMachine _configureCustomMMIODevices]E4$_51
+ ___copy_helper_block_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_49
+ ___copy_helper_block_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_50
+ ___copy_helper_block_ea8_32c76_ZTSKZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]E4$_14
+ ___copy_helper_block_ea8_32c97_ZTSKZ83-[_VZVirtualMachineAccessorManager observeValueForKeyPath:ofObject:change:context:]E4$_16
+ ___destroy_helper_block_ea8_32c61_ZTSKZ47-[VZVirtualMachine _configureCustomMMIODevices]E4$_51
+ ___destroy_helper_block_ea8_32c97_ZTSKZ83-[_VZVirtualMachineAccessorManager observeValueForKeyPath:ofObject:change:context:]E4$_16
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_descriptor_tmp.16790
+ __block_literal_global.11813
+ __block_literal_global.14544
+ __block_literal_global.16788
+ __copy_helper_atomic_property_.15865
+ __copy_helper_atomic_property_.3719
+ __destroy_helper_block_ea8_32.11100
+ __destroy_helper_block_ea8_32.11264
+ __destroy_helper_block_ea8_32.11635
+ _objc_msgSend$_capturePassthroughDevicesWithCompletionHandler:
+ _objc_msgSend$_displayIdentifier
+ _objc_msgSend$_initDetached
+ _objc_msgSend$_initWithVirtualMachine:graphicsDeviceIndex:displayPortCount:displays:
+ _objc_msgSend$_setDisplayIdentifier:
+ _objc_msgSend$_setDisplayPortCount:
+ _objc_msgSend$_setGraphicsDevice:
+ _objc_msgSend$_setRegistryProperties:
+ _objc_msgSend$_setUUID:
+ _objc_msgSend$_uuid
+ _objc_msgSend$_validateDisplayForHotPlug:error:
+ _objc_msgSend$associationIdentifier
+ _objc_msgSend$sendMultiTouchEvents:
+ _objc_msgSend$setAssociationIdentifier:
+ _objc_msgSend$setGraphicsDisplay:
+ _objc_msgSend$setWithArray:
- -[VZGraphicsDevice _initWithDisplays:]
- -[VZGraphicsDisplay initWithVirtualMachine:graphicsDeviceIndex:framebufferIndex:]
- -[VZUSBController _capturePassthroughDevicesWithError:]
- -[VZVirtioGraphicsDevice _initWithDisplays:]
- -[VZVirtualMachine _captureUSBPassthroughDevices]
- -[VZVirtualMachine processOrientationUpdate:]
- -[VZVirtualMachineConfiguration _validateMMIODevicesWithError:]
- -[VZVirtualMachineView disconnectFromMouseAndKeyboard]
- -[VZXHCIController _capturePassthroughDevicesWithError:]
- -[_VZLinearFramebufferGraphicsDevice _initWithDisplays:]
- GCC_except_table1002
- GCC_except_table1004
- GCC_except_table1019
- GCC_except_table1024
- GCC_except_table1025
- GCC_except_table1026
- GCC_except_table1030
- GCC_except_table1031
- GCC_except_table1037
- GCC_except_table1042
- GCC_except_table1044
- GCC_except_table1046
- GCC_except_table1050
- GCC_except_table1055
- GCC_except_table1061
- GCC_except_table1062
- GCC_except_table1063
- GCC_except_table1064
- GCC_except_table1069
- GCC_except_table1078
- GCC_except_table1080
- GCC_except_table1082
- GCC_except_table1091
- GCC_except_table1095
- GCC_except_table1101
- GCC_except_table1103
- GCC_except_table1105
- GCC_except_table1107
- GCC_except_table1108
- GCC_except_table1109
- GCC_except_table1118
- GCC_except_table1120
- GCC_except_table1123
- GCC_except_table1135
- GCC_except_table1142
- GCC_except_table1144
- GCC_except_table1158
- GCC_except_table1160
- GCC_except_table1162
- GCC_except_table1169
- GCC_except_table1172
- GCC_except_table1173
- GCC_except_table1177
- GCC_except_table1179
- GCC_except_table1185
- GCC_except_table1186
- GCC_except_table1188
- GCC_except_table1189
- GCC_except_table1190
- GCC_except_table1209
- GCC_except_table1212
- GCC_except_table1223
- GCC_except_table1224
- GCC_except_table1225
- GCC_except_table1232
- GCC_except_table1236
- GCC_except_table1268
- GCC_except_table1269
- GCC_except_table1271
- GCC_except_table1273
- GCC_except_table1279
- GCC_except_table1282
- GCC_except_table1283
- GCC_except_table1284
- GCC_except_table1285
- GCC_except_table1291
- GCC_except_table1292
- GCC_except_table1293
- GCC_except_table1294
- GCC_except_table1296
- GCC_except_table1298
- GCC_except_table1303
- GCC_except_table1315
- GCC_except_table1316
- GCC_except_table1317
- GCC_except_table1322
- GCC_except_table1324
- GCC_except_table1329
- GCC_except_table1334
- GCC_except_table1335
- GCC_except_table1337
- GCC_except_table1340
- GCC_except_table1347
- GCC_except_table1349
- GCC_except_table1353
- GCC_except_table1354
- GCC_except_table1357
- GCC_except_table1376
- GCC_except_table1379
- GCC_except_table1383
- GCC_except_table1384
- GCC_except_table1385
- GCC_except_table1387
- GCC_except_table1389
- GCC_except_table1390
- GCC_except_table1391
- GCC_except_table1395
- GCC_except_table1398
- GCC_except_table1403
- GCC_except_table1418
- GCC_except_table1425
- GCC_except_table1428
- GCC_except_table1437
- GCC_except_table1438
- GCC_except_table1441
- GCC_except_table1443
- GCC_except_table1445
- GCC_except_table1450
- GCC_except_table1458
- GCC_except_table1470
- GCC_except_table1473
- GCC_except_table1474
- GCC_except_table1476
- GCC_except_table1477
- GCC_except_table1486
- GCC_except_table1487
- GCC_except_table1496
- GCC_except_table1503
- GCC_except_table1508
- GCC_except_table1509
- GCC_except_table1510
- GCC_except_table1512
- GCC_except_table1513
- GCC_except_table1516
- GCC_except_table1517
- GCC_except_table1521
- GCC_except_table1524
- GCC_except_table1531
- GCC_except_table1532
- GCC_except_table1536
- GCC_except_table1537
- GCC_except_table1538
- GCC_except_table1542
- GCC_except_table1543
- GCC_except_table1544
- GCC_except_table1545
- GCC_except_table1549
- GCC_except_table1556
- GCC_except_table1557
- GCC_except_table1559
- GCC_except_table1560
- GCC_except_table1562
- GCC_except_table1570
- GCC_except_table1575
- GCC_except_table1576
- GCC_except_table1577
- GCC_except_table1578
- GCC_except_table1579
- GCC_except_table1581
- GCC_except_table1595
- GCC_except_table1596
- GCC_except_table1602
- GCC_except_table1603
- GCC_except_table1604
- GCC_except_table1606
- GCC_except_table1616
- GCC_except_table1617
- GCC_except_table1623
- GCC_except_table1624
- GCC_except_table1628
- GCC_except_table1629
- GCC_except_table1631
- GCC_except_table1632
- GCC_except_table1638
- GCC_except_table1640
- GCC_except_table1648
- GCC_except_table1650
- GCC_except_table1659
- GCC_except_table1660
- GCC_except_table1661
- GCC_except_table1662
- GCC_except_table1676
- GCC_except_table1677
- GCC_except_table1678
- GCC_except_table1684
- GCC_except_table1711
- GCC_except_table1712
- GCC_except_table1713
- GCC_except_table1718
- GCC_except_table1719
- GCC_except_table1720
- GCC_except_table1721
- GCC_except_table1722
- GCC_except_table1724
- GCC_except_table1730
- GCC_except_table1731
- GCC_except_table1732
- GCC_except_table1733
- GCC_except_table1740
- GCC_except_table1744
- GCC_except_table1745
- GCC_except_table1755
- GCC_except_table1757
- GCC_except_table1762
- GCC_except_table1764
- GCC_except_table1765
- GCC_except_table1771
- GCC_except_table1775
- GCC_except_table1780
- GCC_except_table1786
- GCC_except_table1788
- GCC_except_table1790
- GCC_except_table1792
- GCC_except_table1798
- GCC_except_table1811
- GCC_except_table1818
- GCC_except_table1824
- GCC_except_table1829
- GCC_except_table1830
- GCC_except_table1831
- GCC_except_table1832
- GCC_except_table1833
- GCC_except_table1834
- GCC_except_table1835
- GCC_except_table1844
- GCC_except_table1846
- GCC_except_table1851
- GCC_except_table1855
- GCC_except_table1856
- GCC_except_table1857
- GCC_except_table1859
- GCC_except_table1860
- GCC_except_table1861
- GCC_except_table1862
- GCC_except_table1865
- GCC_except_table1866
- GCC_except_table1872
- GCC_except_table1874
- GCC_except_table1876
- GCC_except_table1877
- GCC_except_table1883
- GCC_except_table1886
- GCC_except_table1895
- GCC_except_table1899
- GCC_except_table1900
- GCC_except_table1902
- GCC_except_table1903
- GCC_except_table1925
- GCC_except_table1931
- GCC_except_table1935
- GCC_except_table1936
- GCC_except_table1937
- GCC_except_table1961
- GCC_except_table1962
- GCC_except_table1971
- GCC_except_table1976
- GCC_except_table1987
- GCC_except_table1992
- GCC_except_table2000
- GCC_except_table2005
- GCC_except_table2006
- GCC_except_table2010
- GCC_except_table2020
- GCC_except_table2021
- GCC_except_table2026
- GCC_except_table2041
- GCC_except_table2042
- GCC_except_table2044
- GCC_except_table2052
- GCC_except_table2060
- GCC_except_table2063
- GCC_except_table2069
- GCC_except_table2070
- GCC_except_table2077
- GCC_except_table2083
- GCC_except_table2085
- GCC_except_table2090
- GCC_except_table2094
- GCC_except_table2095
- GCC_except_table2098
- GCC_except_table2099
- GCC_except_table2101
- GCC_except_table2102
- GCC_except_table2104
- GCC_except_table2112
- GCC_except_table2123
- GCC_except_table2124
- GCC_except_table2125
- GCC_except_table2127
- GCC_except_table2128
- GCC_except_table2129
- GCC_except_table2130
- GCC_except_table2137
- GCC_except_table2138
- GCC_except_table2139
- GCC_except_table2140
- GCC_except_table2145
- GCC_except_table2157
- GCC_except_table2158
- GCC_except_table2165
- GCC_except_table2168
- GCC_except_table2171
- GCC_except_table2178
- GCC_except_table2179
- GCC_except_table2180
- GCC_except_table2182
- GCC_except_table2188
- GCC_except_table2206
- GCC_except_table2207
- GCC_except_table2208
- GCC_except_table2209
- GCC_except_table2213
- GCC_except_table2214
- GCC_except_table2215
- GCC_except_table2216
- GCC_except_table2218
- GCC_except_table2231
- GCC_except_table2234
- GCC_except_table2235
- GCC_except_table2246
- GCC_except_table2253
- GCC_except_table2254
- GCC_except_table2255
- GCC_except_table2256
- GCC_except_table2259
- GCC_except_table2260
- GCC_except_table2272
- GCC_except_table2274
- GCC_except_table2275
- GCC_except_table2276
- GCC_except_table2277
- GCC_except_table2285
- GCC_except_table2286
- GCC_except_table2287
- GCC_except_table2289
- GCC_except_table2298
- GCC_except_table2301
- GCC_except_table2302
- GCC_except_table2305
- GCC_except_table2311
- GCC_except_table2326
- GCC_except_table2332
- GCC_except_table2336
- GCC_except_table2337
- GCC_except_table2339
- GCC_except_table2349
- GCC_except_table2352
- GCC_except_table2361
- GCC_except_table2362
- GCC_except_table2363
- GCC_except_table2366
- GCC_except_table2371
- GCC_except_table2373
- GCC_except_table2390
- GCC_except_table2391
- GCC_except_table2395
- GCC_except_table2397
- GCC_except_table2399
- GCC_except_table2403
- GCC_except_table2416
- GCC_except_table2417
- GCC_except_table2420
- GCC_except_table2428
- GCC_except_table2430
- GCC_except_table2434
- GCC_except_table2435
- GCC_except_table2438
- GCC_except_table2440
- GCC_except_table2443
- GCC_except_table2447
- GCC_except_table2448
- GCC_except_table2454
- GCC_except_table2458
- GCC_except_table2459
- GCC_except_table2460
- GCC_except_table2464
- GCC_except_table2465
- GCC_except_table2467
- GCC_except_table2468
- GCC_except_table2469
- GCC_except_table2472
- GCC_except_table2474
- GCC_except_table2475
- GCC_except_table2476
- GCC_except_table2478
- GCC_except_table2479
- GCC_except_table2480
- GCC_except_table2488
- GCC_except_table2489
- GCC_except_table2494
- GCC_except_table2496
- GCC_except_table2498
- GCC_except_table2500
- GCC_except_table2505
- GCC_except_table2507
- GCC_except_table2513
- GCC_except_table2514
- GCC_except_table2518
- GCC_except_table2519
- GCC_except_table2522
- GCC_except_table2523
- GCC_except_table2524
- GCC_except_table2525
- GCC_except_table2526
- GCC_except_table2527
- GCC_except_table2536
- GCC_except_table2537
- GCC_except_table2539
- GCC_except_table2542
- GCC_except_table2544
- GCC_except_table2546
- GCC_except_table2550
- GCC_except_table2551
- GCC_except_table2556
- GCC_except_table2583
- GCC_except_table2584
- GCC_except_table2585
- GCC_except_table2586
- GCC_except_table2592
- GCC_except_table2593
- GCC_except_table2597
- GCC_except_table2601
- GCC_except_table2606
- GCC_except_table2608
- GCC_except_table2609
- GCC_except_table2610
- GCC_except_table2612
- GCC_except_table2616
- GCC_except_table2629
- GCC_except_table2630
- GCC_except_table2631
- GCC_except_table2632
- GCC_except_table2633
- GCC_except_table2638
- GCC_except_table2641
- GCC_except_table2649
- GCC_except_table2655
- GCC_except_table2657
- GCC_except_table2658
- GCC_except_table2659
- GCC_except_table2660
- GCC_except_table2664
- GCC_except_table2665
- GCC_except_table2666
- GCC_except_table2667
- GCC_except_table2668
- GCC_except_table2669
- GCC_except_table2670
- GCC_except_table2671
- GCC_except_table2672
- GCC_except_table2673
- GCC_except_table2674
- GCC_except_table2675
- GCC_except_table2681
- GCC_except_table2703
- GCC_except_table2724
- GCC_except_table2744
- GCC_except_table2745
- GCC_except_table2748
- GCC_except_table2776
- GCC_except_table2779
- GCC_except_table2782
- GCC_except_table2798
- GCC_except_table2806
- GCC_except_table2807
- GCC_except_table2829
- GCC_except_table2835
- GCC_except_table2840
- GCC_except_table2843
- GCC_except_table2866
- GCC_except_table2869
- GCC_except_table2872
- GCC_except_table2880
- GCC_except_table2883
- GCC_except_table2904
- GCC_except_table2908
- GCC_except_table2914
- GCC_except_table2917
- GCC_except_table2922
- GCC_except_table2925
- GCC_except_table2928
- GCC_except_table2932
- GCC_except_table2940
- GCC_except_table2957
- GCC_except_table2982
- GCC_except_table2983
- GCC_except_table2989
- GCC_except_table2992
- GCC_except_table2995
- GCC_except_table2998
- GCC_except_table2999
- GCC_except_table3002
- GCC_except_table3005
- GCC_except_table3008
- GCC_except_table3026
- GCC_except_table3032
- GCC_except_table3044
- GCC_except_table3046
- GCC_except_table3050
- GCC_except_table3060
- GCC_except_table3062
- GCC_except_table3064
- GCC_except_table3066
- GCC_except_table3068
- GCC_except_table3070
- GCC_except_table3074
- GCC_except_table3076
- GCC_except_table3078
- GCC_except_table3115
- GCC_except_table3119
- GCC_except_table3121
- GCC_except_table3133
- GCC_except_table3137
- GCC_except_table3143
- GCC_except_table3145
- GCC_except_table3148
- GCC_except_table3149
- GCC_except_table3150
- GCC_except_table3152
- GCC_except_table3153
- GCC_except_table3154
- GCC_except_table3157
- GCC_except_table3161
- GCC_except_table3163
- GCC_except_table3177
- GCC_except_table3179
- GCC_except_table3181
- GCC_except_table3182
- GCC_except_table3184
- GCC_except_table3192
- GCC_except_table3202
- GCC_except_table3205
- GCC_except_table3206
- GCC_except_table3207
- GCC_except_table3208
- GCC_except_table3210
- GCC_except_table3212
- GCC_except_table3215
- GCC_except_table3225
- GCC_except_table3226
- GCC_except_table3227
- GCC_except_table3238
- GCC_except_table3242
- GCC_except_table3245
- GCC_except_table3249
- GCC_except_table3260
- GCC_except_table3262
- GCC_except_table3265
- GCC_except_table3267
- GCC_except_table3268
- GCC_except_table3275
- GCC_except_table3277
- GCC_except_table3278
- GCC_except_table3281
- GCC_except_table3282
- GCC_except_table3283
- GCC_except_table3285
- GCC_except_table3287
- GCC_except_table3290
- GCC_except_table3292
- GCC_except_table3293
- GCC_except_table3294
- GCC_except_table3297
- GCC_except_table3298
- GCC_except_table3316
- GCC_except_table3318
- GCC_except_table3320
- GCC_except_table3323
- GCC_except_table3324
- GCC_except_table3330
- GCC_except_table3335
- GCC_except_table3336
- GCC_except_table3337
- GCC_except_table3339
- GCC_except_table3340
- GCC_except_table3346
- GCC_except_table3347
- GCC_except_table3368
- GCC_except_table3370
- GCC_except_table3371
- GCC_except_table3373
- GCC_except_table3376
- GCC_except_table3379
- GCC_except_table3381
- GCC_except_table3386
- GCC_except_table3387
- GCC_except_table3403
- GCC_except_table3414
- GCC_except_table3426
- GCC_except_table3429
- GCC_except_table3434
- GCC_except_table3435
- GCC_except_table3436
- GCC_except_table3438
- GCC_except_table3439
- GCC_except_table3440
- GCC_except_table3441
- GCC_except_table3445
- GCC_except_table3449
- GCC_except_table3450
- GCC_except_table3451
- GCC_except_table3452
- GCC_except_table3460
- GCC_except_table3461
- GCC_except_table3463
- GCC_except_table3469
- GCC_except_table3470
- GCC_except_table3474
- GCC_except_table3475
- GCC_except_table3477
- GCC_except_table3479
- GCC_except_table3495
- GCC_except_table3500
- GCC_except_table3504
- GCC_except_table3505
- GCC_except_table3506
- GCC_except_table3508
- GCC_except_table3514
- GCC_except_table3517
- GCC_except_table3520
- GCC_except_table3522
- GCC_except_table3523
- GCC_except_table3526
- GCC_except_table3527
- GCC_except_table3528
- GCC_except_table3529
- GCC_except_table3530
- GCC_except_table3531
- GCC_except_table3532
- GCC_except_table3538
- GCC_except_table3540
- GCC_except_table3541
- GCC_except_table3542
- GCC_except_table3543
- GCC_except_table3564
- GCC_except_table3565
- GCC_except_table3573
- GCC_except_table3574
- GCC_except_table3576
- GCC_except_table3580
- GCC_except_table3582
- GCC_except_table3585
- GCC_except_table3587
- GCC_except_table3591
- GCC_except_table3593
- GCC_except_table3595
- GCC_except_table3598
- GCC_except_table3600
- GCC_except_table3602
- GCC_except_table3606
- GCC_except_table3609
- GCC_except_table3610
- GCC_except_table3611
- GCC_except_table3614
- GCC_except_table3617
- GCC_except_table3618
- GCC_except_table3621
- GCC_except_table3622
- GCC_except_table3623
- GCC_except_table3624
- GCC_except_table3625
- GCC_except_table3626
- GCC_except_table3628
- GCC_except_table3688
- GCC_except_table3690
- GCC_except_table3692
- GCC_except_table3696
- GCC_except_table3701
- GCC_except_table3705
- GCC_except_table3709
- GCC_except_table3716
- GCC_except_table3728
- GCC_except_table3743
- GCC_except_table3745
- GCC_except_table3746
- GCC_except_table3747
- GCC_except_table3748
- GCC_except_table3749
- GCC_except_table3751
- GCC_except_table3755
- GCC_except_table3758
- GCC_except_table3759
- GCC_except_table3760
- GCC_except_table3761
- GCC_except_table3762
- GCC_except_table3763
- GCC_except_table3764
- GCC_except_table3765
- GCC_except_table3766
- GCC_except_table3767
- GCC_except_table3768
- GCC_except_table3769
- GCC_except_table3771
- GCC_except_table3772
- GCC_except_table3773
- GCC_except_table3774
- GCC_except_table3776
- GCC_except_table3779
- GCC_except_table3781
- GCC_except_table3783
- GCC_except_table3784
- GCC_except_table3785
- GCC_except_table3786
- GCC_except_table3787
- GCC_except_table3788
- GCC_except_table3790
- GCC_except_table3792
- GCC_except_table3794
- GCC_except_table3795
- GCC_except_table3797
- GCC_except_table3798
- GCC_except_table3804
- GCC_except_table3806
- GCC_except_table3810
- GCC_except_table3812
- GCC_except_table3816
- GCC_except_table3817
- GCC_except_table3821
- GCC_except_table3838
- GCC_except_table3857
- GCC_except_table3869
- GCC_except_table3890
- GCC_except_table3891
- GCC_except_table3902
- GCC_except_table3904
- GCC_except_table3914
- GCC_except_table3938
- GCC_except_table3939
- GCC_except_table3953
- GCC_except_table3958
- GCC_except_table3966
- GCC_except_table3968
- GCC_except_table3972
- GCC_except_table3979
- GCC_except_table3980
- GCC_except_table3985
- GCC_except_table3987
- GCC_except_table3988
- GCC_except_table3995
- GCC_except_table3996
- GCC_except_table4006
- GCC_except_table4014
- GCC_except_table4018
- GCC_except_table4025
- GCC_except_table4026
- GCC_except_table4030
- GCC_except_table4037
- GCC_except_table4038
- GCC_except_table4042
- GCC_except_table4049
- GCC_except_table4050
- GCC_except_table4058
- GCC_except_table4059
- GCC_except_table4060
- GCC_except_table4061
- GCC_except_table4069
- GCC_except_table4070
- GCC_except_table4075
- GCC_except_table4089
- GCC_except_table4097
- GCC_except_table4098
- GCC_except_table4104
- GCC_except_table4106
- GCC_except_table4114
- GCC_except_table4118
- GCC_except_table4122
- GCC_except_table4123
- GCC_except_table4124
- GCC_except_table4126
- GCC_except_table4129
- GCC_except_table4130
- GCC_except_table4131
- GCC_except_table4134
- GCC_except_table4135
- GCC_except_table4136
- GCC_except_table4137
- GCC_except_table4138
- GCC_except_table4142
- GCC_except_table4143
- GCC_except_table4146
- GCC_except_table4148
- GCC_except_table4149
- GCC_except_table4150
- GCC_except_table4153
- GCC_except_table4157
- GCC_except_table4160
- GCC_except_table4171
- GCC_except_table4187
- GCC_except_table4197
- GCC_except_table4204
- GCC_except_table4207
- GCC_except_table4216
- GCC_except_table4217
- GCC_except_table4219
- GCC_except_table4221
- GCC_except_table4222
- GCC_except_table4224
- GCC_except_table4225
- GCC_except_table4226
- GCC_except_table4227
- GCC_except_table4229
- GCC_except_table4247
- GCC_except_table4253
- GCC_except_table4255
- GCC_except_table4259
- GCC_except_table4261
- GCC_except_table4273
- GCC_except_table4275
- GCC_except_table4277
- GCC_except_table4279
- GCC_except_table4281
- GCC_except_table4283
- GCC_except_table4287
- GCC_except_table4290
- GCC_except_table4292
- GCC_except_table4297
- GCC_except_table4305
- GCC_except_table4307
- GCC_except_table4309
- GCC_except_table4310
- GCC_except_table4312
- GCC_except_table4313
- GCC_except_table4315
- GCC_except_table4316
- GCC_except_table4317
- GCC_except_table4322
- GCC_except_table4323
- GCC_except_table4342
- GCC_except_table4344
- GCC_except_table4346
- GCC_except_table4347
- GCC_except_table4348
- GCC_except_table4349
- GCC_except_table4357
- GCC_except_table4358
- GCC_except_table4359
- GCC_except_table4360
- GCC_except_table4367
- GCC_except_table4381
- GCC_except_table4382
- GCC_except_table4384
- GCC_except_table4385
- GCC_except_table4388
- GCC_except_table4392
- GCC_except_table4402
- GCC_except_table4404
- GCC_except_table4411
- GCC_except_table4415
- GCC_except_table4416
- GCC_except_table4430
- GCC_except_table4434
- GCC_except_table4436
- GCC_except_table4440
- GCC_except_table4441
- GCC_except_table4442
- GCC_except_table4443
- GCC_except_table4446
- GCC_except_table4447
- GCC_except_table4449
- GCC_except_table4453
- GCC_except_table4471
- GCC_except_table4485
- GCC_except_table4486
- GCC_except_table4503
- GCC_except_table4506
- GCC_except_table4511
- GCC_except_table4512
- GCC_except_table4535
- GCC_except_table4537
- GCC_except_table4551
- GCC_except_table4553
- GCC_except_table4564
- GCC_except_table4566
- GCC_except_table4574
- GCC_except_table4581
- GCC_except_table4582
- GCC_except_table4583
- GCC_except_table4584
- GCC_except_table4585
- GCC_except_table4586
- GCC_except_table4591
- GCC_except_table4594
- GCC_except_table4595
- GCC_except_table4596
- GCC_except_table4597
- GCC_except_table4599
- GCC_except_table4605
- GCC_except_table4606
- GCC_except_table4607
- GCC_except_table4608
- GCC_except_table4616
- GCC_except_table4631
- GCC_except_table4632
- GCC_except_table4634
- GCC_except_table4640
- GCC_except_table4642
- GCC_except_table4643
- GCC_except_table4644
- GCC_except_table4645
- GCC_except_table4646
- GCC_except_table4649
- GCC_except_table4650
- GCC_except_table4652
- GCC_except_table4654
- GCC_except_table4656
- GCC_except_table4670
- GCC_except_table4681
- GCC_except_table4683
- GCC_except_table4684
- GCC_except_table4685
- GCC_except_table4686
- GCC_except_table4688
- GCC_except_table4708
- GCC_except_table4714
- GCC_except_table4718
- GCC_except_table4725
- GCC_except_table4728
- GCC_except_table4729
- GCC_except_table4730
- GCC_except_table4731
- GCC_except_table4736
- GCC_except_table4737
- GCC_except_table4738
- GCC_except_table4740
- GCC_except_table4743
- GCC_except_table4744
- GCC_except_table4745
- GCC_except_table4746
- GCC_except_table4749
- GCC_except_table4751
- GCC_except_table4754
- GCC_except_table4757
- GCC_except_table4764
- GCC_except_table4774
- GCC_except_table4776
- GCC_except_table4778
- GCC_except_table4779
- GCC_except_table4788
- GCC_except_table4792
- GCC_except_table4794
- GCC_except_table4806
- GCC_except_table4811
- GCC_except_table4812
- GCC_except_table4822
- GCC_except_table4834
- GCC_except_table4836
- GCC_except_table4841
- GCC_except_table4842
- GCC_except_table4850
- GCC_except_table4853
- GCC_except_table4857
- GCC_except_table4859
- GCC_except_table4861
- GCC_except_table4865
- GCC_except_table4868
- GCC_except_table4872
- GCC_except_table4879
- GCC_except_table4883
- GCC_except_table4886
- GCC_except_table4892
- GCC_except_table4896
- GCC_except_table4898
- GCC_except_table4900
- GCC_except_table4903
- GCC_except_table4904
- GCC_except_table4905
- GCC_except_table4907
- GCC_except_table4908
- GCC_except_table4912
- GCC_except_table4913
- GCC_except_table4914
- GCC_except_table4916
- GCC_except_table4919
- GCC_except_table4926
- GCC_except_table4928
- GCC_except_table4933
- GCC_except_table4940
- GCC_except_table4942
- GCC_except_table4943
- GCC_except_table4946
- GCC_except_table4948
- GCC_except_table4949
- GCC_except_table4950
- GCC_except_table4951
- GCC_except_table4952
- GCC_except_table4954
- GCC_except_table4956
- GCC_except_table4958
- GCC_except_table4961
- GCC_except_table4962
- GCC_except_table4966
- GCC_except_table4973
- GCC_except_table4985
- GCC_except_table4988
- GCC_except_table4989
- GCC_except_table4992
- GCC_except_table4995
- GCC_except_table4999
- GCC_except_table5001
- GCC_except_table5003
- GCC_except_table5009
- GCC_except_table5014
- GCC_except_table5019
- GCC_except_table5034
- GCC_except_table5036
- GCC_except_table5049
- GCC_except_table5055
- GCC_except_table5057
- GCC_except_table5060
- GCC_except_table5062
- GCC_except_table5069
- GCC_except_table5085
- GCC_except_table5093
- GCC_except_table5094
- GCC_except_table5095
- GCC_except_table5096
- GCC_except_table5100
- GCC_except_table5101
- GCC_except_table5104
- GCC_except_table5123
- GCC_except_table5125
- GCC_except_table5127
- GCC_except_table5129
- GCC_except_table5131
- GCC_except_table5132
- GCC_except_table5136
- GCC_except_table5138
- GCC_except_table5142
- GCC_except_table5147
- GCC_except_table5154
- GCC_except_table5158
- GCC_except_table5160
- GCC_except_table5162
- GCC_except_table5186
- GCC_except_table5189
- GCC_except_table5191
- GCC_except_table5197
- GCC_except_table5199
- GCC_except_table5200
- GCC_except_table5222
- GCC_except_table5223
- GCC_except_table5232
- GCC_except_table5243
- GCC_except_table5244
- GCC_except_table5255
- GCC_except_table5262
- GCC_except_table5265
- GCC_except_table5268
- GCC_except_table5280
- GCC_except_table5281
- GCC_except_table5282
- GCC_except_table5284
- GCC_except_table5288
- GCC_except_table5289
- GCC_except_table5290
- GCC_except_table5291
- GCC_except_table5292
- GCC_except_table5293
- GCC_except_table5294
- GCC_except_table5298
- GCC_except_table5299
- GCC_except_table5300
- GCC_except_table5301
- GCC_except_table5303
- GCC_except_table5304
- GCC_except_table5305
- GCC_except_table5306
- GCC_except_table5309
- GCC_except_table5313
- GCC_except_table5331
- GCC_except_table5332
- GCC_except_table5337
- GCC_except_table5338
- GCC_except_table5339
- GCC_except_table5342
- GCC_except_table5351
- GCC_except_table5353
- GCC_except_table5354
- GCC_except_table5358
- GCC_except_table5359
- GCC_except_table5360
- GCC_except_table5361
- GCC_except_table5362
- GCC_except_table5363
- GCC_except_table5364
- GCC_except_table5365
- GCC_except_table5370
- GCC_except_table5371
- GCC_except_table5373
- GCC_except_table5374
- GCC_except_table5376
- GCC_except_table5378
- GCC_except_table5381
- GCC_except_table5382
- GCC_except_table5383
- GCC_except_table5384
- GCC_except_table5385
- GCC_except_table5386
- GCC_except_table5395
- GCC_except_table5396
- GCC_except_table5397
- GCC_except_table5399
- GCC_except_table5400
- GCC_except_table5401
- GCC_except_table5402
- GCC_except_table5403
- GCC_except_table5404
- GCC_except_table5405
- GCC_except_table5421
- GCC_except_table5422
- GCC_except_table5423
- GCC_except_table5428
- GCC_except_table5445
- GCC_except_table5447
- GCC_except_table5448
- GCC_except_table5449
- GCC_except_table5450
- GCC_except_table5452
- GCC_except_table5454
- GCC_except_table5455
- GCC_except_table5474
- GCC_except_table5475
- GCC_except_table5523
- GCC_except_table5544
- GCC_except_table5562
- GCC_except_table5563
- GCC_except_table5567
- GCC_except_table5571
- GCC_except_table5585
- GCC_except_table5587
- GCC_except_table5594
- GCC_except_table5597
- GCC_except_table5598
- GCC_except_table5601
- GCC_except_table5609
- GCC_except_table5617
- GCC_except_table5622
- GCC_except_table5623
- GCC_except_table5629
- GCC_except_table5630
- GCC_except_table5644
- GCC_except_table5645
- GCC_except_table5646
- GCC_except_table5652
- GCC_except_table5659
- GCC_except_table5663
- GCC_except_table5665
- GCC_except_table5668
- GCC_except_table5670
- GCC_except_table5682
- GCC_except_table5683
- GCC_except_table5685
- GCC_except_table5690
- GCC_except_table5697
- GCC_except_table5699
- GCC_except_table5700
- GCC_except_table5701
- GCC_except_table5703
- GCC_except_table5704
- GCC_except_table5706
- GCC_except_table5707
- GCC_except_table5713
- GCC_except_table5715
- GCC_except_table5718
- GCC_except_table5725
- GCC_except_table5727
- GCC_except_table5729
- GCC_except_table5733
- GCC_except_table5737
- GCC_except_table5738
- GCC_except_table5739
- GCC_except_table5740
- GCC_except_table5745
- GCC_except_table5751
- GCC_except_table5752
- GCC_except_table5772
- GCC_except_table5780
- GCC_except_table5781
- GCC_except_table5786
- GCC_except_table5789
- GCC_except_table5792
- GCC_except_table5794
- GCC_except_table5796
- GCC_except_table5798
- GCC_except_table5802
- GCC_except_table5805
- GCC_except_table5816
- GCC_except_table5848
- GCC_except_table5851
- GCC_except_table5857
- GCC_except_table5861
- GCC_except_table5866
- GCC_except_table5867
- GCC_except_table5879
- GCC_except_table5881
- GCC_except_table5884
- GCC_except_table5889
- GCC_except_table5890
- GCC_except_table5894
- GCC_except_table5898
- GCC_except_table5899
- GCC_except_table5904
- GCC_except_table5920
- GCC_except_table5922
- GCC_except_table5924
- GCC_except_table5931
- GCC_except_table5938
- GCC_except_table5942
- GCC_except_table5946
- GCC_except_table5951
- GCC_except_table5955
- GCC_except_table5958
- GCC_except_table5960
- GCC_except_table5964
- GCC_except_table5979
- GCC_except_table5984
- GCC_except_table5988
- GCC_except_table5995
- GCC_except_table5998
- GCC_except_table6000
- GCC_except_table6028
- GCC_except_table6041
- GCC_except_table6057
- GCC_except_table6062
- GCC_except_table6066
- GCC_except_table6072
- GCC_except_table6074
- GCC_except_table6077
- GCC_except_table6091
- GCC_except_table6108
- GCC_except_table6110
- GCC_except_table6114
- GCC_except_table6115
- GCC_except_table6117
- GCC_except_table6130
- GCC_except_table6148
- GCC_except_table6149
- GCC_except_table6151
- GCC_except_table6156
- GCC_except_table6157
- GCC_except_table6165
- GCC_except_table6168
- GCC_except_table6169
- GCC_except_table6170
- GCC_except_table6171
- GCC_except_table6176
- GCC_except_table6180
- GCC_except_table6183
- GCC_except_table6184
- GCC_except_table6185
- GCC_except_table6186
- GCC_except_table6192
- GCC_except_table6198
- GCC_except_table6201
- GCC_except_table6203
- GCC_except_table6205
- GCC_except_table6206
- GCC_except_table6208
- GCC_except_table6209
- GCC_except_table6211
- GCC_except_table6212
- GCC_except_table6217
- GCC_except_table6218
- GCC_except_table6228
- GCC_except_table6230
- GCC_except_table6231
- GCC_except_table6244
- GCC_except_table6246
- GCC_except_table6249
- GCC_except_table6250
- GCC_except_table6253
- GCC_except_table6254
- GCC_except_table6256
- GCC_except_table6261
- GCC_except_table6270
- GCC_except_table6272
- GCC_except_table6275
- GCC_except_table6279
- GCC_except_table6280
- GCC_except_table6283
- GCC_except_table6286
- GCC_except_table6288
- GCC_except_table6289
- GCC_except_table6302
- GCC_except_table6304
- GCC_except_table6306
- GCC_except_table6312
- GCC_except_table6315
- GCC_except_table6316
- GCC_except_table6321
- GCC_except_table6338
- GCC_except_table6339
- GCC_except_table634
- GCC_except_table6346
- GCC_except_table6347
- GCC_except_table6348
- GCC_except_table6354
- GCC_except_table6360
- GCC_except_table6362
- GCC_except_table6368
- GCC_except_table6370
- GCC_except_table6376
- GCC_except_table6382
- GCC_except_table6383
- GCC_except_table6396
- GCC_except_table6418
- GCC_except_table6419
- GCC_except_table642
- GCC_except_table6424
- GCC_except_table6432
- GCC_except_table6435
- GCC_except_table6436
- GCC_except_table6438
- GCC_except_table6439
- GCC_except_table644
- GCC_except_table6444
- GCC_except_table6447
- GCC_except_table6449
- GCC_except_table6450
- GCC_except_table6452
- GCC_except_table6457
- GCC_except_table6460
- GCC_except_table6466
- GCC_except_table6469
- GCC_except_table6482
- GCC_except_table6483
- GCC_except_table6486
- GCC_except_table6488
- GCC_except_table6490
- GCC_except_table6492
- GCC_except_table6498
- GCC_except_table650
- GCC_except_table6500
- GCC_except_table6510
- GCC_except_table6511
- GCC_except_table6516
- GCC_except_table6517
- GCC_except_table6518
- GCC_except_table6520
- GCC_except_table6523
- GCC_except_table6525
- GCC_except_table6528
- GCC_except_table653
- GCC_except_table6535
- GCC_except_table6546
- GCC_except_table6547
- GCC_except_table6551
- GCC_except_table6553
- GCC_except_table6554
- GCC_except_table6555
- GCC_except_table6567
- GCC_except_table6568
- GCC_except_table6570
- GCC_except_table6573
- GCC_except_table6576
- GCC_except_table6578
- GCC_except_table661
- GCC_except_table666
- GCC_except_table669
- GCC_except_table678
- GCC_except_table684
- GCC_except_table692
- GCC_except_table700
- GCC_except_table712
- GCC_except_table718
- GCC_except_table727
- GCC_except_table734
- GCC_except_table737
- GCC_except_table744
- GCC_except_table747
- GCC_except_table754
- GCC_except_table757
- GCC_except_table764
- GCC_except_table767
- GCC_except_table774
- GCC_except_table777
- GCC_except_table786
- GCC_except_table793
- GCC_except_table796
- GCC_except_table805
- GCC_except_table812
- GCC_except_table815
- GCC_except_table818
- GCC_except_table824
- GCC_except_table831
- GCC_except_table841
- GCC_except_table850
- GCC_except_table852
- GCC_except_table857
- GCC_except_table869
- GCC_except_table871
- GCC_except_table884
- GCC_except_table898
- GCC_except_table899
- GCC_except_table903
- GCC_except_table904
- GCC_except_table907
- GCC_except_table908
- GCC_except_table914
- GCC_except_table915
- GCC_except_table920
- GCC_except_table924
- GCC_except_table927
- GCC_except_table932
- GCC_except_table935
- GCC_except_table936
- GCC_except_table940
- GCC_except_table944
- GCC_except_table945
- GCC_except_table961
- GCC_except_table967
- GCC_except_table971
- GCC_except_table973
- GCC_except_table980
- GCC_except_table988
- GCC_except_table989
- GCC_except_table990
- _ZL16kObserverContext.11686
- _ZN2VzL27localized_string_with_valueEP8NSStringS1_.10532
- _ZN2VzL27localized_string_with_valueEP8NSStringS1_.11285
- _ZN2VzL27localized_string_with_valueEP8NSStringS1_.2322
- _ZN2VzL27localized_string_with_valueEP8NSStringS1_.3701
- _ZN2VzL27localized_string_with_valueEP8NSStringS1_.4704
- _ZN2VzL27localized_string_with_valueEP8NSStringS1_.6881
- __OBJC_$_INSTANCE_METHODS_VZGraphicsDevice
- __OBJC_$_INSTANCE_METHODS_VZGraphicsDisplayConfiguration
- __OBJC_$_PROP_LIST_VZGraphicsDevice
- __ZN27ConfigurationParserDelegate28make_virtio_graphics_scanoutEN8Graphics4RectIjEE
- __ZN4Base13DispatchQueue5asyncIZZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]EN4$_61clENSt3__18expectedIbNS_3Xpc5ErrorEEEEUlvE_EEvOT_
- __ZN4Base13DispatchQueue5asyncIZZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]EN4$_26clENSt3__18expectedINS4_INS3_6vectorINS3_4pairINS3_12basic_stringIcNS3_11char_traitsIcEENS3_9allocatorIcEEEENS_3Xpc5ShmemEEENSA_ISF_EEEENS3_4errcEEENSD_5ErrorEEEEUlvE1_EEvOT_
- __ZN4Base13DispatchQueue5asyncIZZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]EN4$_59clENSt3__18expectedINS3_8optionalIjEENS_3Xpc5ErrorEEEEUlvE_EEvOT_
- __ZN4Base9Messenger17decode_xpc_objectINSt3__18expectedIvN6VzCore8Hardware18DeviceManagerErrorEEEEENS3_IT_NS_3Xpc5ErrorEEEPU24objcproto13OS_xpc_object8NSObject
- __ZN4Base9Messenger25message_string_for_methodIN10VzMessages14VirtualMachine3UsbEJjNSt3__17variantIJN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageENSA_20IoUsbHostPassthroughENSA_14UsbPassthroughEEEEENS5_8expectedIvNS7_8Hardware18DeviceManagerErrorEEEEENS5_12basic_stringIcNS5_11char_traitsIcEENS5_9allocatorIcEEEEMT_PFT1_DpT0_E
- __ZN6VzCore33VirtualMachineConfigurationParserI27ConfigurationParserDelegateE37parse_paravirtualized_graphics_deviceERKNS_43VirtualMachineConfigurationDictionaryParser5ValueIPK14__CFDictionaryEE
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ101-[VZXHCIController _authorizeAndAttachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E3$_8EENS_14default_deleteIS5_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ102-[VZVirtualMachineConfiguration _configurationForVirtualMachine:startOptions:queue:completionHandler:]E3$_4EENS_14default_deleteIS5_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ34-[_VZVNCServer setVirtualMachine:]E3$_3EENS_14default_deleteIS5_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]E4$_60EENS_14default_deleteIS5_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ67-[VZVirtualMachine _handleStartOrRestoreSuccess:completionHandler:]E4$_23EENS_14default_deleteIS5_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]E4$_62EENS_14default_deleteIS5_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]E4$_63EENS_14default_deleteIS5_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]E4$_25EENS_14default_deleteIS5_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ76-[VZVirtualMachine _handleStartOrRestoreError:errorState:completionHandler:]E4$_24EENS_14default_deleteIS5_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]E4$_58EENS_14default_deleteIS5_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ81-[VZVirtualMachineConfiguration _dispatchCompletionHandlerWithError:error:queue:]E3$_1EENS_14default_deleteIS5_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]E4$_12EENS_14default_deleteIS5_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E3$_9EENS_14default_deleteIS5_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]E4$_16EENS_14default_deleteIS5_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ101-[VZXHCIController _authorizeAndAttachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]EN3$_8clEvEUlvE_EENS_14default_deleteIS6_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ102-[VZVirtualMachine _startOrRestoreVirtualMachineWithParameters:endState:errorState:completionHandler:]EN4$_22clENS_8expectedINS5_IN8VzShared25VirtualMachineStartResultEN6VzCore19VirtualMachineErrorEEENS1_3Xpc5ErrorEEEEUlvE_EENS_14default_deleteISF_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]EN4$_61clENS_8expectedIbNS1_3Xpc5ErrorEEEEUlvE0_EENS_14default_deleteISA_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]EN4$_61clENS_8expectedIbNS1_3Xpc5ErrorEEEEUlvE1_EENS_14default_deleteISA_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]EN4$_61clENS_8expectedIbNS1_3Xpc5ErrorEEEEUlvE_EENS_14default_deleteISA_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]EN4$_64clENS_8expectedIbNS1_3Xpc5ErrorEEEEUlvE0_EENS_14default_deleteISA_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]EN4$_64clENS_8expectedIbNS1_3Xpc5ErrorEEEEUlvE_EENS_14default_deleteISA_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]EN4$_26clENS_8expectedINS5_INS_6vectorINS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEENS1_3Xpc5ShmemEEENSB_ISG_EEEENS_4errcEEENSE_5ErrorEEEEUlvE1_EENS_14default_deleteISO_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]EN4$_26clENS_8expectedINS5_INS_6vectorINS_4pairINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEENS1_3Xpc5ShmemEEENSB_ISG_EEEENS_4errcEEENSE_5ErrorEEEEUlvE_EENS_14default_deleteISO_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]EN4$_59clENS_8expectedINS_8optionalIjEENS1_3Xpc5ErrorEEEEUlvE0_EENS_14default_deleteISC_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]EN4$_59clENS_8expectedINS_8optionalIjEENS1_3Xpc5ErrorEEEEUlvE_EENS_14default_deleteISC_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]EN4$_14clENS_8expectedINS5_IvN6VzCore8Hardware18DeviceManagerErrorEEENS1_3Xpc5ErrorEEEEUlvE_EENS_14default_deleteISE_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]EN4$_11clENS_8expectedINS5_IvN6VzCore8Hardware18DeviceManagerErrorEEENS1_3Xpc5ErrorEEEEUlvE_EENS_14default_deleteISE_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]EN4$_15clENS_8expectedINS5_IvN6VzCore8Hardware18DeviceManagerErrorEEENS1_3Xpc5ErrorEEEEUlvE_EENS_14default_deleteISE_EEED1B8fe200100Ev
- __ZNSt3__110unique_ptrIN4Base15CallbackAdapter7ContextILb0EZZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENS_8expectedIN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageEU8__strongP7NSErrorEEENUlNS5_INS5_IvNS6_8Hardware18DeviceManagerErrorEEENS1_3Xpc5ErrorEEEE_clESK_EUlvE_EENS_14default_deleteISN_EEED1B8fe200100Ev
- __ZNSt3__111__introsortINS_17_ClassicAlgPolicyERZ63-[VZVirtualMachineConfiguration _validateMMIODevicesWithError:]E3$_0PN4Base5RangeIyEELb0EEEvT1_S8_T0_NS_15iterator_traitsIS8_E15difference_typeEb
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIN4Base10OverloadedIJZZN2Vz10make_errorERKN6VzCore19VirtualMachineErrorEENK3$_0clEvEUlRKNS_9monostateEE_ZZNSA_10make_errorESE_ENKSF_clEvEUlRKNS_4errcEE_ZZNSA_10make_errorESE_ENKSF_clEvEUlRKNS8_5CfPtrIP9__CFErrorEEE_EEEEEJRKNS0_6__baseILNS0_6_TraitE1EJSG_SK_SR_EEEEEEDcT_DpT0_
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIN4Base10OverloadedIJZZZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]ENK4$_12clEP32_VZVirtualMachineAccessorManagerENKUlR18AccessorPropertiesE_clESE_EUlP25_VZVirtualMachineAccessorE_ZZZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]ENKSA_clESC_ENKSF_clESE_EUlRNS8_3Xpc10ConnectionEE_EEEEEJRNS0_6__baseILNS0_6_TraitE1EJU6__weakSH_SK_EEEEEEDcT_DpT0_
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIN4Base10OverloadedIJZZZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]ENK4$_13clEP32_VZVirtualMachineAccessorManagerENKUlR18AccessorPropertiesE_clESE_EUlP25_VZVirtualMachineAccessorE_ZZZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]ENKSA_clESC_ENKSF_clESE_EUlRNS8_3Xpc10ConnectionEE_EEEEEJRNS0_6__baseILNS0_6_TraitE1EJU6__weakSH_SK_EEEEEEDcT_DpT0_
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIZN4Base13Serialization9EncodableINS_7variantIJN6VzCore27VirtualMachineConfiguration15GraphicsDevices23ParavirtualizedGraphics7DisplayENSE_6Virtio7ScanoutEEEEE6encodeERNS9_7EncoderERKSJ_EUlRT_E_EEJRKNS0_6__baseILNS0_6_TraitE0EJSG_SI_EEEEEEDcSP_DpT0_
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEEEEE19__generic_constructB8fe200100INS0_18__move_constructorISF_LNS0_6_TraitE1EEEEEvRSG_OT_EUlSN_E_JONS0_6__baseILSJ_1EJS8_S9_SE_EEEEEEDcSM_DpT0_
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEEEEE19__generic_constructB8fe200100IRKNS0_18__copy_constructorISF_LNS0_6_TraitE1EEEEEvRSG_OT_EUlSP_E_JRKNS0_6__baseILSJ_1EJS8_S9_SE_EEEEEEDcSO_DpT0_
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm0EEE10__dispatchB8fe200100IOZNS0_6__dtorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEEEELNS0_6_TraitE1EE9__destroyB8fe200100EvEUlRT_E_JRNS0_6__baseILSG_1EJS8_S9_SE_EEEEEEDcSI_DpT0_
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIN4Base10OverloadedIJZZN2Vz10make_errorERKN6VzCore19VirtualMachineErrorEENK3$_0clEvEUlRKNS_9monostateEE_ZZNSA_10make_errorESE_ENKSF_clEvEUlRKNS_4errcEE_ZZNSA_10make_errorESE_ENKSF_clEvEUlRKNS8_5CfPtrIP9__CFErrorEEE_EEEEEJRKNS0_6__baseILNS0_6_TraitE1EJSG_SK_SR_EEEEEEDcT_DpT0_
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIN4Base10OverloadedIJZZZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]ENK4$_12clEP32_VZVirtualMachineAccessorManagerENKUlR18AccessorPropertiesE_clESE_EUlP25_VZVirtualMachineAccessorE_ZZZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]ENKSA_clESC_ENKSF_clESE_EUlRNS8_3Xpc10ConnectionEE_EEEEEJRNS0_6__baseILNS0_6_TraitE1EJU6__weakSH_SK_EEEEEEDcT_DpT0_
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIN4Base10OverloadedIJZZZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]ENK4$_13clEP32_VZVirtualMachineAccessorManagerENKUlR18AccessorPropertiesE_clESE_EUlP25_VZVirtualMachineAccessorE_ZZZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]ENKSA_clESC_ENKSF_clESE_EUlRNS8_3Xpc10ConnectionEE_EEEEEJRNS0_6__baseILNS0_6_TraitE1EJU6__weakSH_SK_EEEEEEDcT_DpT0_
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIZN4Base13Serialization9EncodableINS_7variantIJN6VzCore27VirtualMachineConfiguration15GraphicsDevices23ParavirtualizedGraphics7DisplayENSE_6Virtio7ScanoutEEEEE6encodeERNS9_7EncoderERKSJ_EUlRT_E_EEJRKNS0_6__baseILNS0_6_TraitE0EJSG_SI_EEEEEEDcSP_DpT0_
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEEEEE19__generic_constructB8fe200100INS0_18__move_constructorISF_LNS0_6_TraitE1EEEEEvRSG_OT_EUlSN_E_JONS0_6__baseILSJ_1EJS8_S9_SE_EEEEEEDcSM_DpT0_
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEEEEE19__generic_constructB8fe200100IRKNS0_18__copy_constructorISF_LNS0_6_TraitE1EEEEEvRSG_OT_EUlSP_E_JRKNS0_6__baseILSJ_1EJS8_S9_SE_EEEEEEDcSO_DpT0_
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm1EEE10__dispatchB8fe200100IOZNS0_6__dtorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEEEELNS0_6_TraitE1EE9__destroyB8fe200100EvEUlRT_E_JRNS0_6__baseILSG_1EJS8_S9_SE_EEEEEEDcSI_DpT0_
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm2EEE10__dispatchB8fe200100IONS1_9__variant15__value_visitorIN4Base10OverloadedIJZZN2Vz10make_errorERKN6VzCore19VirtualMachineErrorEENK3$_0clEvEUlRKNS_9monostateEE_ZZNSA_10make_errorESE_ENKSF_clEvEUlRKNS_4errcEE_ZZNSA_10make_errorESE_ENKSF_clEvEUlRKNS8_5CfPtrIP9__CFErrorEEE_EEEEEJRKNS0_6__baseILNS0_6_TraitE1EJSG_SK_SR_EEEEEEDcT_DpT0_
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm2EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEEEEE19__generic_constructB8fe200100INS0_18__move_constructorISF_LNS0_6_TraitE1EEEEEvRSG_OT_EUlSN_E_JONS0_6__baseILSJ_1EJS8_S9_SE_EEEEEEDcSM_DpT0_
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm2EEE10__dispatchB8fe200100IOZNS0_6__ctorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEEEEE19__generic_constructB8fe200100IRKNS0_18__copy_constructorISF_LNS0_6_TraitE1EEEEEvRSG_OT_EUlSP_E_JRKNS0_6__baseILSJ_1EJS8_S9_SE_EEEEEEDcSO_DpT0_
- __ZNSt3__116__variant_detail12__visitation6__base12__dispatcherIJLm2EEE10__dispatchB8fe200100IOZNS0_6__dtorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEEEELNS0_6_TraitE1EE9__destroyB8fe200100EvEUlRT_E_JRNS0_6__baseILSG_1EJS8_S9_SE_EEEEEEDcSI_DpT0_
- __ZNSt3__116__variant_detail6__ctorINS0_8__traitsIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEEEEED2Ev
- __ZNSt3__117__call_once_proxyB8fe200100INS_5tupleIJOZ55+[VZVirtualMachineConfiguration maximumAllowedCPUCount]E3$_5EEEEEvPv
- __ZNSt3__127__insertion_sort_incompleteB8fe200100INS_17_ClassicAlgPolicyERZ63-[VZVirtualMachineConfiguration _validateMMIODevicesWithError:]E3$_0PN4Base5RangeIyEEEEbT1_S8_T0_
- __ZNSt3__15tupleIJN4Base3Xpc6ObjectEZ102-[VZVirtualMachine _startOrRestoreVirtualMachineWithParameters:endState:errorState:completionHandler:]E4$_22EED1Ev
- __ZNSt3__15tupleIJN4Base3Xpc6ObjectEZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]E4$_61EED1Ev
- __ZNSt3__15tupleIJN4Base3Xpc6ObjectEZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]E4$_59EED1Ev
- __ZNSt3__15tupleIJN4Base3Xpc6ObjectEZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]E4$_14EED1Ev
- __ZNSt3__15tupleIJN4Base3Xpc6ObjectEZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E4$_11EED1Ev
- __ZNSt3__15tupleIJN4Base3Xpc6ObjectEZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]E4$_15EED1Ev
- __ZNSt3__15tupleIJN4Base3Xpc6ObjectEZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENS_8expectedIN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageEU8__strongP7NSErrorEEEUlNS5_INS5_IvNS6_8Hardware18DeviceManagerErrorEEENS2_5ErrorEEEE_EED1Ev
- __ZNSt3__16vectorIN6VzCore27VirtualMachineConfiguration16MultiTouchDeviceENS_9allocatorIS3_EEE20__throw_length_errorB8fe200100Ev
- __ZNSt3__17__sort5B8fe200100INS_17_ClassicAlgPolicyERZ63-[VZVirtualMachineConfiguration _validateMMIODevicesWithError:]E3$_0PN4Base5RangeIyEELi0EEEvT1_S8_S8_S8_S8_T0_
- __ZNSt3__17variantIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEEED1B8fe200100Ev
- __ZNSt3__18expectedIN6VzCore27VirtualMachineConfiguration16MultiTouchDeviceENS_7variantIJNS1_20ConfigurationParsing5Error2CfENS6_7GenericENS6_9EmptyPathENS6_8EmptyKeyENS6_10MissingKeyENS6_16InvalidKeyLengthENS6_14InvalidKeyTypeENS6_15InvalidKeyValueENS6_18InvalidNumberValueENS6_16InvalidEnumValueENS6_19InvalidArchitectureENS6_16IncompatibleKeysENS6_14UnsupportedKeyEEEEED2B8fe200100Ev
- __ZNSt3__18expectedIN8VzShared29VirtualMachineStartParametersEU8__strongP7NSErrorED2B8fe200100Ev
- __ZNSt3__18expectedINS0_IvN6VzCore8Hardware18DeviceManagerErrorEEEN4Base3Xpc5ErrorEED1B8fe200100Ev
- __ZNSt3__18expectedINS_6vectorIU8__strongP33VZMacGraphicsDisplayConfigurationNS_9allocatorIS4_EEEENS_7variantIJN6VzCore20ConfigurationParsing5Error2CfENSB_7GenericENSB_9EmptyPathENSB_8EmptyKeyENSB_10MissingKeyENSB_16InvalidKeyLengthENSB_14InvalidKeyTypeENSB_15InvalidKeyValueENSB_18InvalidNumberValueENSB_16InvalidEnumValueENSB_19InvalidArchitectureENSB_16IncompatibleKeysENSB_14UnsupportedKeyEEEEED2B8fe200100Ev
- __ZNSt3__18expectedIU8__strongP36VZVirtioGraphicsScanoutConfigurationNS_7variantIJN6VzCore20ConfigurationParsing5Error2CfENS7_7GenericENS7_9EmptyPathENS7_8EmptyKeyENS7_10MissingKeyENS7_16InvalidKeyLengthENS7_14InvalidKeyTypeENS7_15InvalidKeyValueENS7_18InvalidNumberValueENS7_16InvalidEnumValueENS7_19InvalidArchitectureENS7_16IncompatibleKeysENS7_14UnsupportedKeyEEEEED2B8fe200100Ev
- __ZNSt3__18optionalINS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEEC2B8fe200100ERKS7_
- __ZNSt3__18optionalINS_7variantIJNS_9monostateENS_4errcEN4Base5CfPtrIP9__CFErrorEEEEEED1Ev
- __ZZ102-[VZVirtualMachineConfiguration _configurationForVirtualMachine:startOptions:queue:completionHandler:]EN3$_4D1Ev
- __ZZ107-[VZVirtualMachineConfiguration _getUSBMassStorageDevice:session:usbControllerIndex:usbDeviceIndex:result:]EN3$_3D1Ev
- __ZZ43-[VZVirtualMachine _invalidateConnections:]EN4$_53D1Ev
- __ZZ76-[VZVirtualMachine _handleStartOrRestoreError:errorState:completionHandler:]EN4$_24D1Ev
- __ZZ84-[VZVirtualMachineConfiguration getStorageDevice:session:storageDeviceIndex:result:]EN3$_2D1Ev
- __ZZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]EN4$_14D1Ev
- __ZZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]EN4$_11D1Ev
- __ZZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]EN4$_15D1Ev
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ101-[VZXHCIController _authorizeAndAttachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E3$_8EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ102-[VZVirtualMachineConfiguration _configurationForVirtualMachine:startOptions:queue:completionHandler:]E3$_4EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ34-[_VZVNCServer setVirtualMachine:]E3$_3EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]E4$_60EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ67-[VZVirtualMachine _handleStartOrRestoreSuccess:completionHandler:]E4$_23EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]E4$_62EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]E4$_63EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]E4$_25EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ76-[VZVirtualMachine _handleStartOrRestoreError:errorState:completionHandler:]E4$_24EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]E4$_58EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ81-[VZVirtualMachineConfiguration _dispatchCompletionHandlerWithError:error:queue:]E3$_1EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]E4$_12EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E3$_9EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]E4$_16EEPFvPvERT0_ENUlDpT_E_8__invokeIJS9_EEEvSF_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ101-[VZXHCIController _authorizeAndAttachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]EN3$_8clEvEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSA_EEEvSG_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ102-[VZVirtualMachine _startOrRestoreVirtualMachineWithParameters:endState:errorState:completionHandler:]EN4$_22clENS2_8expectedINS9_IN8VzShared25VirtualMachineStartResultEN6VzCore19VirtualMachineErrorEEENS_3Xpc5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSJ_EEEvSP_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]EN4$_61clENS2_8expectedIbNS_3Xpc5ErrorEEEEUlvE0_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSE_EEEvSK_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]EN4$_61clENS2_8expectedIbNS_3Xpc5ErrorEEEEUlvE1_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSE_EEEvSK_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]EN4$_61clENS2_8expectedIbNS_3Xpc5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSE_EEEvSK_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]EN4$_64clENS2_8expectedIbNS_3Xpc5ErrorEEEEUlvE0_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSE_EEEvSK_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]EN4$_64clENS2_8expectedIbNS_3Xpc5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSE_EEEvSK_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]EN4$_26clENS2_8expectedINS9_INS2_6vectorINS2_4pairINS2_12basic_stringIcNS2_11char_traitsIcEENS2_9allocatorIcEEEENS_3Xpc5ShmemEEENSF_ISK_EEEENS2_4errcEEENSI_5ErrorEEEEUlvE1_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSS_EEEvSY_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]EN4$_26clENS2_8expectedINS9_INS2_6vectorINS2_4pairINS2_12basic_stringIcNS2_11char_traitsIcEENS2_9allocatorIcEEEENS_3Xpc5ShmemEEENSF_ISK_EEEENS2_4errcEEENSI_5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSS_EEEvSY_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]EN4$_59clENS2_8expectedINS2_8optionalIjEENS_3Xpc5ErrorEEEEUlvE0_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSG_EEEvSM_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]EN4$_59clENS2_8expectedINS2_8optionalIjEENS_3Xpc5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSG_EEEvSM_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]EN4$_14clENS2_8expectedINS9_IvN6VzCore8Hardware18DeviceManagerErrorEEENS_3Xpc5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSI_EEEvSO_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]EN4$_11clENS2_8expectedINS9_IvN6VzCore8Hardware18DeviceManagerErrorEEENS_3Xpc5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSI_EEEvSO_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]EN4$_15clENS2_8expectedINS9_IvN6VzCore8Hardware18DeviceManagerErrorEEENS_3Xpc5ErrorEEEEUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSI_EEEvSO_
- __ZZN4Base15CallbackAdapter8CallbackILm0ENSt3__18functionIFvvEEEE4makeILb0EZZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENS2_8expectedIN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageEU8__strongP7NSErrorEEENUlNS9_INS9_IvNSA_8Hardware18DeviceManagerErrorEEENS_3Xpc5ErrorEEEE_clESO_EUlvE_EEPFvPvERT0_ENUlDpT_E_8__invokeIJSR_EEEvSX_
- __ZZN4Base8BlockPtrIFvNSt3__18expectedIN6VzCore27VirtualMachineConfiguration13StorageDeviceEU8__strongP7NSErrorEEEE13from_callableIZ84-[VZVirtualMachineConfiguration getStorageDevice:session:storageDeviceIndex:result:]E3$_2EESB_OT_E10descriptor
- __ZZN4Base8BlockPtrIFvNSt3__18expectedIN6VzCore27VirtualMachineConfiguration13StorageDeviceEU8__strongP7NSErrorEEEE13from_callableIZ84-[VZVirtualMachineConfiguration getStorageDevice:session:storageDeviceIndex:result:]E3$_2EESB_OT_ENUlPKvE_8__invokeESH_
- __ZZN4Base8BlockPtrIFvNSt3__18expectedIN6VzCore27VirtualMachineConfiguration13StorageDeviceEU8__strongP7NSErrorEEEE13from_callableIZ84-[VZVirtualMachineConfiguration getStorageDevice:session:storageDeviceIndex:result:]E3$_2EESB_OT_ENUlPvS9_E_8__invokeESG_S9_
- __ZZN4Base8BlockPtrIFvNSt3__18expectedIN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageEU8__strongP7NSErrorEEEE13from_callableIZ107-[VZVirtualMachineConfiguration _getUSBMassStorageDevice:session:usbControllerIndex:usbDeviceIndex:result:]E3$_3EESD_OT_E10descriptor
- __ZZN4Base8BlockPtrIFvNSt3__18expectedIN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageEU8__strongP7NSErrorEEEE13from_callableIZ107-[VZVirtualMachineConfiguration _getUSBMassStorageDevice:session:usbControllerIndex:usbDeviceIndex:result:]E3$_3EESD_OT_ENUlPKvE_8__invokeESJ_
- __ZZN4Base8BlockPtrIFvNSt3__18expectedIN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageEU8__strongP7NSErrorEEEE13from_callableIZ107-[VZVirtualMachineConfiguration _getUSBMassStorageDevice:session:usbControllerIndex:usbDeviceIndex:result:]E3$_3EESD_OT_ENUlPvSB_E_8__invokeESI_SB_
- __ZZN4Base8BlockPtrIFvNSt3__18expectedINS1_6vectorINS1_4pairINS1_12basic_stringIcNS1_11char_traitsIcEENS1_9allocatorIcEEEENS_3Xpc5ShmemEEENS8_ISD_EEEEU8__strongP7NSErrorEEEE13from_callableIZ64-[VZVirtualMachine(VZPrivate) _createCoreWithCompletionHandler:]E4$_56EESL_OT_E10descriptor
- __ZZN4Base8BlockPtrIFvNSt3__18expectedINS1_6vectorINS1_4pairINS1_12basic_stringIcNS1_11char_traitsIcEENS1_9allocatorIcEEEENS_3Xpc5ShmemEEENS8_ISD_EEEEU8__strongP7NSErrorEEEE13from_callableIZ64-[VZVirtualMachine(VZPrivate) _createCoreWithCompletionHandler:]E4$_56EESL_OT_ENUlPKvE_8__invokeESR_
- __ZZN4Base8BlockPtrIFvNSt3__18expectedINS1_6vectorINS1_4pairINS1_12basic_stringIcNS1_11char_traitsIcEENS1_9allocatorIcEEEENS_3Xpc5ShmemEEENS8_ISD_EEEEU8__strongP7NSErrorEEEE13from_callableIZ64-[VZVirtualMachine(VZPrivate) _createCoreWithCompletionHandler:]E4$_56EESL_OT_ENUlPvSJ_E_8__invokeESQ_SJ_
- __ZZN4Base8BlockPtrIFvNSt3__18expectedINS1_6vectorINS1_4pairINS1_12basic_stringIcNS1_11char_traitsIcEENS1_9allocatorIcEEEENS_3Xpc5ShmemEEENS8_ISD_EEEEU8__strongP7NSErrorEEEE13from_callableIZ65-[VZVirtualMachine(VZPrivate) _createCoresWithCompletionHandler:]E4$_57EESL_OT_E10descriptor
- __ZZN4Base8BlockPtrIFvNSt3__18expectedINS1_6vectorINS1_4pairINS1_12basic_stringIcNS1_11char_traitsIcEENS1_9allocatorIcEEEENS_3Xpc5ShmemEEENS8_ISD_EEEEU8__strongP7NSErrorEEEE13from_callableIZ65-[VZVirtualMachine(VZPrivate) _createCoresWithCompletionHandler:]E4$_57EESL_OT_ENUlPKvE_8__invokeESR_
- __ZZN4Base8BlockPtrIFvNSt3__18expectedINS1_6vectorINS1_4pairINS1_12basic_stringIcNS1_11char_traitsIcEENS1_9allocatorIcEEEENS_3Xpc5ShmemEEENS8_ISD_EEEEU8__strongP7NSErrorEEEE13from_callableIZ65-[VZVirtualMachine(VZPrivate) _createCoresWithCompletionHandler:]E4$_57EESL_OT_ENUlPvSJ_E_8__invokeESQ_SJ_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyINSt3__18expectedINS9_6vectorINS9_4pairINS9_12basic_stringIcNS9_11char_traitsIcEENS9_9allocatorIcEEEENS_3Xpc5ShmemEEENSG_ISL_EEEENS9_4errcEEEZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]E4$_26JbEEEvS3_PKcONS9_5tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_E10descriptor
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyINSt3__18expectedINS9_6vectorINS9_4pairINS9_12basic_stringIcNS9_11char_traitsIcEENS9_9allocatorIcEEEENS_3Xpc5ShmemEEENSG_ISL_EEEENS9_4errcEEEZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]E4$_26JbEEEvS3_PKcONS9_5tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeES14_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyINSt3__18expectedINS9_6vectorINS9_4pairINS9_12basic_stringIcNS9_11char_traitsIcEENS9_9allocatorIcEEEENS_3Xpc5ShmemEEENSG_ISL_EEEENS9_4errcEEEZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]E4$_26JbEEEvS3_PKcONS9_5tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeES13_S3_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices14UsbPassthroughEZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]E4$_14EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_E10descriptor
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices14UsbPassthroughEZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]E4$_14EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeESR_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices14UsbPassthroughEZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]E4$_14EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESQ_S3_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices20IoUsbHostPassthroughEZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E4$_11EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_E10descriptor
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices20IoUsbHostPassthroughEZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E4$_11EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeESR_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices20IoUsbHostPassthroughEZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E4$_11EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESQ_S3_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmNSt3__17variantIJN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageENSI_20IoUsbHostPassthroughENSI_14UsbPassthroughEEEEZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENSD_8expectedISJ_U8__strongP7NSErrorEEEUlNSO_INSO_IvNSF_8Hardware18DeviceManagerErrorEEENS_3Xpc5ErrorEEEE_EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_E10descriptor
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmNSt3__17variantIJN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageENSI_20IoUsbHostPassthroughENSI_14UsbPassthroughEEEEZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENSD_8expectedISJ_U8__strongP7NSErrorEEEUlNSO_INSO_IvNSF_8Hardware18DeviceManagerErrorEEENS_3Xpc5ErrorEEEE_EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeES18_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmNSt3__17variantIJN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageENSI_20IoUsbHostPassthroughENSI_14UsbPassthroughEEEEZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENSD_8expectedISJ_U8__strongP7NSErrorEEEUlNSO_INSO_IvNSF_8Hardware18DeviceManagerErrorEEENS_3Xpc5ErrorEEEE_EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeES17_S3_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17detach_usb_deviceEEEJRmNS_4UuidEZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]E4$_15EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_E10descriptor
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17detach_usb_deviceEEEJRmNS_4UuidEZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]E4$_15EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeESN_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17detach_usb_deviceEEEJRmNS_4UuidEZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]E4$_15EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESM_S3_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb30get_usb_controller_location_idEEEJZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]E4$_59EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_E10descriptor
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb30get_usb_controller_location_idEEEJZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]E4$_59EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeESL_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb30get_usb_controller_location_idEEEJZ80-[VZVirtualMachine(VZPrivate) _getUSBControllerLocationIDWithCompletionHandler:]E4$_59EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESK_S3_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine9LifeCycle16start_or_restoreEEEJN8VzShared29VirtualMachineStartParametersEZ102-[VZVirtualMachine _startOrRestoreVirtualMachineWithParameters:endState:errorState:completionHandler:]E4$_22EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_E10descriptor
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine9LifeCycle16start_or_restoreEEEJN8VzShared29VirtualMachineStartParametersEZ102-[VZVirtualMachine _startOrRestoreVirtualMachineWithParameters:endState:errorState:completionHandler:]E4$_22EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeESN_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine9LifeCycle16start_or_restoreEEEJN8VzShared29VirtualMachineStartParametersEZ102-[VZVirtualMachine _startOrRestoreVirtualMachineWithParameters:endState:errorState:completionHandler:]E4$_22EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESM_S3_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine9LifeCycle5resetEEEJRN6VzCore9ResetTypeEZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]E4$_61EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_E10descriptor
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine9LifeCycle5resetEEEJRN6VzCore9ResetTypeEZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]E4$_61EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeESO_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine9LifeCycle5resetEEEJRN6VzCore9ResetTypeEZ64-[VZVirtualMachine(VZPrivate) _resetWithType:completionHandler:]E4$_61EEEvS3_NS_13DispatchQueueEDpOT0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESN_S3_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIbZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]E4$_64JEEEvS3_PKcONSt3__15tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_E10descriptor
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIbZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]E4$_64JEEEvS3_PKcONSt3__15tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeESO_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIbZ73-[VZVirtualMachine(VZPrivate) _enterRestrictedModeWithCompletionHandler:]E4$_64JEEEvS3_PKcONSt3__15tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESN_S3_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIbZ98-[VZVirtualMachine networkBlockDeviceDidAttemptToReconnectForStorageDeviceAtIndex:withAttachment:]E4$_52JjNSt3__18optionalINSA_7variantIJN6VzCore27VirtualMachineConfiguration13StorageDevice11Attachments9DiskImageENSG_15HostBlockDeviceENSG_18NetworkBlockDeviceENSG_12TemporaryRamEEEEEEEEEvS3_PKcONSA_5tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_E10descriptor
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIbZ98-[VZVirtualMachine networkBlockDeviceDidAttemptToReconnectForStorageDeviceAtIndex:withAttachment:]E4$_52JjNSt3__18optionalINSA_7variantIJN6VzCore27VirtualMachineConfiguration13StorageDevice11Attachments9DiskImageENSG_15HostBlockDeviceENSG_18NetworkBlockDeviceENSG_12TemporaryRamEEEEEEEEEvS3_PKcONSA_5tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_ENUlPKvE_8__invokeES10_
- __ZZN4Base8BlockPtrIFvPU24objcproto13OS_xpc_object8NSObjectEE13from_callableIZNS_9Messenger15send_with_replyIbZ98-[VZVirtualMachine networkBlockDeviceDidAttemptToReconnectForStorageDeviceAtIndex:withAttachment:]E4$_52JjNSt3__18optionalINSA_7variantIJN6VzCore27VirtualMachineConfiguration13StorageDevice11Attachments9DiskImageENSG_15HostBlockDeviceENSG_18NetworkBlockDeviceENSG_12TemporaryRamEEEEEEEEEvS3_PKcONSA_5tupleIJDpT1_EEENS_13DispatchQueueET0_EUlS3_E_EES5_OT_ENUlPvS3_E_8__invokeESZ_S3_
- __ZZN4Base9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices14UsbPassthroughEZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]E4$_14EEEvPU24objcproto13OS_xpc_object8NSObjectNS_13DispatchQueueEDpOT0_ENUlSE_E_D1Ev
- __ZZN4Base9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices20IoUsbHostPassthroughEZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]E4$_11EEEvPU24objcproto13OS_xpc_object8NSObjectNS_13DispatchQueueEDpOT0_ENUlSE_E_D1Ev
- __ZZN4Base9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17attach_usb_deviceEEEJRmNSt3__17variantIJN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageENSB_20IoUsbHostPassthroughENSB_14UsbPassthroughEEEEZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENS6_8expectedISC_U8__strongP7NSErrorEEEUlNSH_INSH_IvNS8_8Hardware18DeviceManagerErrorEEENS_3Xpc5ErrorEEEE_EEEvPU24objcproto13OS_xpc_object8NSObjectNS_13DispatchQueueEDpOT0_ENUlSV_E_D1Ev
- __ZZN4Base9Messenger15send_with_replyIXadL_ZN10VzMessages14VirtualMachine3Usb17detach_usb_deviceEEEJRmNS_4UuidEZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]E4$_15EEEvPU24objcproto13OS_xpc_object8NSObjectNS_13DispatchQueueEDpOT0_ENUlSA_E_D1Ev
- __ZZZ101-[VZXHCIController _authorizeAndAttachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]EN3$_8clEvENUlvE_D1Ev
- __ZZZ102-[VZVirtualMachine _startOrRestoreVirtualMachineWithParameters:endState:errorState:completionHandler:]EN4$_22clENSt3__18expectedINS1_IN8VzShared25VirtualMachineStartResultEN6VzCore19VirtualMachineErrorEEEN4Base3Xpc5ErrorEEEENUlvE_D1Ev
- __ZZZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]EN4$_26clENSt3__18expectedINS1_INS0_6vectorINS0_4pairINS0_12basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEEN4Base3Xpc5ShmemEEENS7_ISD_EEEENS0_4errcEEENSB_5ErrorEEEENKUlvE0_clEv
- __ZZZ74-[VZVirtualMachine _createSharedMemoryCoresWithOptions:completionHandler:]EN4$_26clENSt3__18expectedINS1_INS0_6vectorINS0_4pairINS0_12basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEEN4Base3Xpc5ShmemEEENS7_ISD_EEEENS0_4errcEEENSB_5ErrorEEEENUlvE_D1Ev
- __ZZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENSt3__18expectedIN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageEU8__strongP7NSErrorEEENUlNS1_INS1_IvNS2_8Hardware18DeviceManagerErrorEEEN4Base3Xpc5ErrorEEEE_D1Ev
- __ZZZ85-[VZXHCIController _attachAAUSBPassthroughDevice:toVirtualMachine:completionHandler:]EN4$_14clENSt3__18expectedINS1_IvN6VzCore8Hardware18DeviceManagerErrorEEEN4Base3Xpc5ErrorEEEENUlvE_D1Ev
- __ZZZ89-[VZXHCIController _attachIOUSBHostPassthroughDevice:toVirtualMachine:completionHandler:]EN4$_11clENSt3__18expectedINS1_IvN6VzCore8Hardware18DeviceManagerErrorEEEN4Base3Xpc5ErrorEEEENUlvE_D1Ev
- __ZZZ92-[VZXHCIController _detachUSBDevice:withConfiguration:fromVirtualMachine:completionHandler:]EN4$_15clENSt3__18expectedINS1_IvN6VzCore8Hardware18DeviceManagerErrorEEEN4Base3Xpc5ErrorEEEENUlvE_D1Ev
- __ZZZZ83-[VZXHCIController _attachUSBMassStorageDevice:toVirtualMachine:completionHandler:]EN3$_4clENSt3__18expectedIN6VzCore27VirtualMachineConfiguration13UsbController10UsbDevices11MassStorageEU8__strongP7NSErrorEEENUlNS1_INS1_IvNS2_8Hardware18DeviceManagerErrorEEEN4Base3Xpc5ErrorEEEE_clESH_ENUlvE_D1Ev
- ____ZZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]ENK4$_12clEP32_VZVirtualMachineAccessorManager_block_invoke
- ____ZZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]ENK4$_13clEP32_VZVirtualMachineAccessorManager_block_invoke
- ___block_descriptor_40_ea8_32c104_ZTSKZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]E4$_13_e42_v16?0"_VZVirtualMachineAccessorManager"8l
- ___block_descriptor_40_ea8_32c143_ZTSKZZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]ENK4$_12clEP32_VZVirtualMachineAccessorManagerEUlR18AccessorPropertiesE__e9_v16?0^v8l
- ___block_descriptor_40_ea8_32c171_ZTSKZZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]ENK4$_13clEP32_VZVirtualMachineAccessorManagerEUlR18AccessorPropertiesE__e9_v16?0^v8l
- ___block_descriptor_40_ea8_32c61_ZTSKZ47-[VZVirtualMachine _configureCustomMMIODevices]E4$_49_e49_v32?0"_VZCustomMMIODeviceConfiguration"8Q16^B24l
- ___block_descriptor_40_ea8_32c76_ZTSKZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]E4$_12_e42_v16?0"_VZVirtualMachineAccessorManager"8l
- ___block_descriptor_48_ea8_32c53_ZTSKZ39-[VZVirtualMachine _initUSBControllers]E4$_50_e45_v32?0"VZUSBControllerConfiguration"8Q16^B24l
- ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_37_e54_v32?0"VZDirectorySharingDeviceConfiguration"8Q16^B24l
- ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_38_e51_v32?0"VZMemoryBalloonDeviceConfiguration"8Q16^B24l
- ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_39_e45_v32?0"VZNetworkDeviceConfiguration"8Q16^B24l
- ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_40_e44_v32?0"VZSocketDeviceConfiguration"8Q16^B24l
- ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_42_e46_v32?0"VZGraphicsDeviceConfiguration"8Q16^B24l
- ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_43_e43_v32?0"VZAudioDeviceConfiguration"8Q16^B24l
- ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_44_e49_v32?0"_VZMultiTouchDeviceConfiguration"8Q16^B24l
- ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_45_e50_v32?0"_VZPowerSourceDeviceConfiguration"8Q16^B24l
- ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_46_e42_v32?0"VZSerialPortConfiguration"8Q16^B24l
- ___block_descriptor_48_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_48_e44_v32?0"_VZCoprocessorConfiguration"8Q16^B24l
- ___block_descriptor_48_ea8_32c97_ZTSKZ83-[_VZVirtualMachineAccessorManager observeValueForKeyPath:ofObject:change:context:]E4$_14_e26_v16?0"VZVirtualMachine"8l
- ___block_descriptor_56_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_41_e45_v32?0"VZStorageDeviceConfiguration"8Q16^B24l
- ___block_descriptor_56_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_47_e45_v32?0"VZConsoleDeviceConfiguration"8Q16^B24l
- ___copy_helper_block_ea8_32c104_ZTSKZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]E4$_13
- ___copy_helper_block_ea8_32c143_ZTSKZZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]ENK4$_12clEP32_VZVirtualMachineAccessorManagerEUlR18AccessorPropertiesE_
- ___copy_helper_block_ea8_32c171_ZTSKZZ90-[_VZVirtualMachineAccessorManager _updateAccessorsWithUSBPassthroughPointingDeviceCount:]ENK4$_13clEP32_VZVirtualMachineAccessorManagerEUlR18AccessorPropertiesE_
- ___copy_helper_block_ea8_32c53_ZTSKZ39-[VZVirtualMachine _initUSBControllers]E4$_50
- ___copy_helper_block_ea8_32c61_ZTSKZ47-[VZVirtualMachine _configureCustomMMIODevices]E4$_49
- ___copy_helper_block_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_37
- ___copy_helper_block_ea8_32c62_ZTSKZ48-[VZVirtualMachine initWithConfiguration:queue:]E4$_38
- ___copy_helper_block_ea8_32c76_ZTSKZ62-[_VZVirtualMachineAccessorManager _updateAccessorsWithState:]E4$_12
- ___copy_helper_block_ea8_32c97_ZTSKZ83-[_VZVirtualMachineAccessorManager observeValueForKeyPath:ofObject:change:context:]E4$_14
- ___destroy_helper_block_ea8_32c61_ZTSKZ47-[VZVirtualMachine _configureCustomMMIODevices]E4$_49
- ___destroy_helper_block_ea8_32c97_ZTSKZ83-[_VZVirtualMachineAccessorManager observeValueForKeyPath:ofObject:change:context:]E4$_14
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_descriptor_tmp.16466
- __block_literal_global.11537
- __block_literal_global.14243
- __block_literal_global.16464
- __copy_helper_atomic_property_.15541
- __copy_helper_atomic_property_.3605
- __destroy_helper_block_ea8_32.10877
- __destroy_helper_block_ea8_32.11014
- __destroy_helper_block_ea8_32.11363
- _objc_msgSend$_capturePassthroughDevicesWithError:
- _objc_msgSend$_captureUSBPassthroughDevices
- _objc_msgSend$_initWithDisplays:

```

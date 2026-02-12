## CoreHAP

> `/System/Library/PrivateFrameworks/CoreHAP.framework/Versions/A/CoreHAP`

```diff

-1349.1.3.4.1
-  __TEXT.__text: 0x1c667c
+1371.2.9.0.0
+  __TEXT.__text: 0x1c90d0
   __TEXT.__auth_stubs: 0x11e0
-  __TEXT.__objc_methlist: 0x13418
-  __TEXT.__const: 0x6e0
-  __TEXT.__gcc_except_tab: 0x5cec
-  __TEXT.__cstring: 0x10d56
-  __TEXT.__oslogstring: 0x1e60e
-  __TEXT.__unwind_info: 0x5bf0
-  __TEXT.__objc_classname: 0x2db7
-  __TEXT.__objc_methname: 0x25b22
-  __TEXT.__objc_methtype: 0x8e69
-  __TEXT.__objc_stubs: 0x17a00
-  __DATA_CONST.__got: 0xa18
+  __TEXT.__objc_methlist: 0x135f0
+  __TEXT.__const: 0x6f0
+  __TEXT.__gcc_except_tab: 0x5d20
+  __TEXT.__cstring: 0x10f0b
+  __TEXT.__oslogstring: 0x1e7ea
+  __TEXT.__unwind_info: 0x5c58
+  __TEXT.__objc_classname: 0x2dd6
+  __TEXT.__objc_methname: 0x25f3d
+  __TEXT.__objc_methtype: 0x8e9c
+  __TEXT.__objc_stubs: 0x17d20
+  __DATA_CONST.__got: 0xa20
   __DATA_CONST.__const: 0x1d90
-  __DATA_CONST.__objc_classlist: 0x948
+  __DATA_CONST.__objc_classlist: 0x950
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x330
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6c80
+  __DATA_CONST.__objc_selrefs: 0x6d48
   __DATA_CONST.__objc_protorefs: 0xc0
-  __DATA_CONST.__objc_superrefs: 0x7c8
+  __DATA_CONST.__objc_superrefs: 0x7d0
   __DATA_CONST.__objc_arraydata: 0x208
   __AUTH_CONST.__auth_got: 0x900
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x4300
-  __AUTH_CONST.__cfstring: 0xd900
-  __AUTH_CONST.__objc_const: 0x219d0
+  __AUTH_CONST.__const: 0x43b0
+  __AUTH_CONST.__cfstring: 0xda20
+  __AUTH_CONST.__objc_const: 0x21b80
   __AUTH_CONST.__objc_intobj: 0x510
   __AUTH_CONST.__objc_floatobj: 0x20
   __AUTH_CONST.__objc_doubleobj: 0x40
   __AUTH_CONST.__objc_arrayobj: 0xd8
-  __AUTH.__objc_data: 0x4d80
-  __DATA.__objc_ivar: 0x1480
+  __AUTH.__objc_data: 0x4dd0
+  __DATA.__objc_ivar: 0x1494
   __DATA.__data: 0x2662
   __DATA.__bss: 0x359
   __DATA_DIRTY.__objc_data: 0xf50
   __DATA_DIRTY.__data: 0x8
-  __DATA_DIRTY.__bss: 0xa8
+  __DATA_DIRTY.__bss: 0xb8
   __DATA_DIRTY.__common: 0x20
   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 4EDC4600-B849-3E40-BEBF-DBE925718750
-  Functions: 7424
-  Symbols:   16611
+  UUID: DE788DEB-46A4-39A8-977D-ABECC7ED7835
+  Functions: 7472
+  Symbols:   16703
   CStrings:  0
 
Symbols:
+ +[HAPAccessoryServerIPCacheData logCategory]
+ -[HAPAccessoryServerBrowserIP _doStartDiscoveringAccessoryServers]
+ -[HAPAccessoryServerBrowserIP _prePopulateBrowserFromCacheWithCompletion:]
+ -[HAPAccessoryServerBrowserIP cache]
+ -[HAPAccessoryServerBrowserIP initWithQueue:cache:]
+ -[HAPAccessoryServerBrowserIP isInitialCacheRestored]
+ -[HAPAccessoryServerBrowserIP setIsInitialCacheRestored:]
+ -[HAPAccessoryServerBrowserIP updateCacheForDeviceID:ipData:]
+ -[HAPAccessoryServerIP _updateCacheForDevice:socketInfo:bonjour:]
+ -[HAPAccessoryServerIPCacheData .cxx_destruct]
+ -[HAPAccessoryServerIPCacheData bonjourDeviceInfo]
+ -[HAPAccessoryServerIPCacheData debugDescription]
+ -[HAPAccessoryServerIPCacheData dictionaryRepresentation]
+ -[HAPAccessoryServerIPCacheData initFromDictionary:]
+ -[HAPAccessoryServerIPCacheData initWithCachedIp:bonjourRecord:]
+ -[HAPAccessoryServerIPCacheData setBonjourDeviceInfo:]
+ -[HAPAccessoryServerIPCacheData setSocketInfo:]
+ -[HAPAccessoryServerIPCacheData socketInfo]
+ -[HAPHTTPClient clientRequestIdentifier]
+ -[HAPHTTPClient requestCounter]
+ -[HAPHTTPClient setRequestCounter:]
+ -[HAPHTTPClient setUniqueClientIdentifier:]
+ -[HAPHTTPClient uniqueClientIdentifier]
+ -[HAPMetadata hapCharacteristicMapOffset]
+ -[HAPMetadata hapCharacteristicShortUUIDToNameMapOffset]
+ -[HAPMetadata hapPropertyMapOffset]
+ -[HAPMetadata hapServiceBTLEShortUUIDToNameMapOffset]
+ -[HAPMetadata hapServiceMapOffset]
+ -[HAPMetadata hapServiceShortUUIDToNameMapOffset]
+ -[HAPMetadata hapSupportsAuthDataSetOffset]
+ -[HAPMetadata hapUnitMapOffset]
+ -[HAPMetadata indexDictionary:keyPath:]
+ -[HAPMetadata init]
+ -[HAPMetadata metadata]
+ -[HAPMetadata parseCharacteristicMetadata:withName:]
+ -[HAPMetadata parseCharacteristicServiceTupleMetadata:withCharacteristicName:]
+ -[HAPMetadata parsePropertyMetadata:withType:]
+ -[HAPMetadata parseServiceMetadata:withName:]
+ -[HAPMetadata parseUnitMetadata:withName:]
+ -[HAPMetadata setHapCharacteristicMapOffset:]
+ -[HAPMetadata setHapCharacteristicShortUUIDToNameMapOffset:]
+ -[HAPMetadata setHapPropertyMapOffset:]
+ -[HAPMetadata setHapServiceBTLEShortUUIDToNameMapOffset:]
+ -[HAPMetadata setHapServiceMapOffset:]
+ -[HAPMetadata setHapServiceShortUUIDToNameMapOffset:]
+ -[HAPMetadata setHapSupportsAuthDataSetOffset:]
+ -[HAPMetadata setHapUnitMapOffset:]
+ -[HAPMetadata setMetadata:]
+ -[HAPMetadataCharacteristic hash]
+ -[HAPMetadataCharacteristic isEqual:]
+ -[HAPMetadataCharacteristicValue hash]
+ -[HAPMetadataCharacteristicValue isEqual:]
+ -[HAPMetadataProperty hash]
+ -[HAPMetadataProperty isEqual:]
+ -[HAPMetadataService hash]
+ -[HAPMetadataService isEqual:]
+ -[HAPMetadataUnit hash]
+ -[HAPMetadataUnit isEqual:]
+ GCC_except_table1085
+ GCC_except_table1091
+ GCC_except_table1104
+ GCC_except_table1109
+ GCC_except_table1120
+ GCC_except_table1122
+ GCC_except_table1124
+ GCC_except_table1126
+ GCC_except_table1252
+ GCC_except_table1258
+ GCC_except_table1260
+ GCC_except_table1473
+ GCC_except_table1679
+ GCC_except_table1682
+ GCC_except_table1690
+ GCC_except_table1692
+ GCC_except_table1698
+ GCC_except_table1700
+ GCC_except_table1704
+ GCC_except_table1708
+ GCC_except_table1710
+ GCC_except_table1715
+ GCC_except_table1719
+ GCC_except_table1729
+ GCC_except_table1737
+ GCC_except_table1744
+ GCC_except_table1748
+ GCC_except_table1752
+ GCC_except_table1757
+ GCC_except_table1759
+ GCC_except_table1908
+ GCC_except_table1914
+ GCC_except_table1916
+ GCC_except_table1918
+ GCC_except_table1927
+ GCC_except_table1929
+ GCC_except_table1933
+ GCC_except_table1936
+ GCC_except_table1938
+ GCC_except_table1943
+ GCC_except_table1960
+ GCC_except_table1963
+ GCC_except_table1965
+ GCC_except_table1967
+ GCC_except_table1971
+ GCC_except_table1974
+ GCC_except_table1978
+ GCC_except_table1980
+ GCC_except_table1983
+ GCC_except_table1988
+ GCC_except_table1990
+ GCC_except_table1992
+ GCC_except_table1996
+ GCC_except_table2002
+ GCC_except_table2010
+ GCC_except_table2023
+ GCC_except_table2061
+ GCC_except_table2069
+ GCC_except_table2269
+ GCC_except_table2282
+ GCC_except_table2298
+ GCC_except_table2312
+ GCC_except_table2392
+ GCC_except_table2404
+ GCC_except_table2429
+ GCC_except_table2437
+ GCC_except_table2448
+ GCC_except_table2462
+ GCC_except_table2465
+ GCC_except_table2470
+ GCC_except_table2478
+ GCC_except_table2484
+ GCC_except_table2486
+ GCC_except_table2660
+ GCC_except_table2711
+ GCC_except_table2727
+ GCC_except_table2730
+ GCC_except_table2745
+ GCC_except_table2752
+ GCC_except_table2767
+ GCC_except_table2780
+ GCC_except_table2784
+ GCC_except_table2795
+ GCC_except_table2802
+ GCC_except_table2805
+ GCC_except_table2810
+ GCC_except_table2867
+ GCC_except_table2870
+ GCC_except_table2875
+ GCC_except_table2877
+ GCC_except_table2891
+ GCC_except_table2907
+ GCC_except_table2909
+ GCC_except_table2913
+ GCC_except_table2921
+ GCC_except_table2929
+ GCC_except_table2978
+ GCC_except_table2986
+ GCC_except_table2989
+ GCC_except_table3012
+ GCC_except_table3256
+ GCC_except_table3321
+ GCC_except_table3325
+ GCC_except_table3328
+ GCC_except_table3331
+ GCC_except_table3336
+ GCC_except_table3338
+ GCC_except_table3345
+ GCC_except_table3355
+ GCC_except_table3358
+ GCC_except_table3370
+ GCC_except_table3372
+ GCC_except_table3374
+ GCC_except_table3377
+ GCC_except_table3380
+ GCC_except_table3382
+ GCC_except_table3385
+ GCC_except_table3388
+ GCC_except_table3400
+ GCC_except_table3402
+ GCC_except_table3406
+ GCC_except_table3410
+ GCC_except_table3414
+ GCC_except_table3440
+ GCC_except_table3458
+ GCC_except_table3462
+ GCC_except_table3465
+ GCC_except_table3467
+ GCC_except_table3469
+ GCC_except_table3557
+ GCC_except_table3610
+ GCC_except_table3705
+ GCC_except_table3712
+ GCC_except_table3734
+ GCC_except_table3737
+ GCC_except_table3740
+ GCC_except_table3743
+ GCC_except_table3746
+ GCC_except_table3749
+ GCC_except_table3752
+ GCC_except_table3755
+ GCC_except_table3758
+ GCC_except_table3773
+ GCC_except_table3776
+ GCC_except_table3787
+ GCC_except_table3795
+ GCC_except_table3809
+ GCC_except_table3810
+ GCC_except_table3814
+ GCC_except_table3815
+ GCC_except_table3833
+ GCC_except_table3835
+ GCC_except_table3838
+ GCC_except_table3841
+ GCC_except_table3852
+ GCC_except_table3858
+ GCC_except_table3860
+ GCC_except_table3863
+ GCC_except_table3886
+ GCC_except_table3888
+ GCC_except_table3897
+ GCC_except_table3903
+ GCC_except_table4163
+ GCC_except_table4169
+ GCC_except_table4186
+ GCC_except_table4190
+ GCC_except_table4207
+ GCC_except_table4228
+ GCC_except_table4242
+ GCC_except_table4246
+ GCC_except_table4359
+ GCC_except_table4423
+ GCC_except_table4431
+ GCC_except_table4442
+ GCC_except_table4484
+ GCC_except_table4487
+ GCC_except_table4488
+ GCC_except_table4489
+ GCC_except_table4490
+ GCC_except_table4572
+ GCC_except_table4573
+ GCC_except_table4574
+ GCC_except_table4576
+ GCC_except_table4577
+ GCC_except_table4583
+ GCC_except_table4584
+ GCC_except_table4586
+ GCC_except_table4593
+ GCC_except_table4596
+ GCC_except_table4598
+ GCC_except_table4603
+ GCC_except_table4606
+ GCC_except_table4609
+ GCC_except_table4613
+ GCC_except_table4617
+ GCC_except_table4646
+ GCC_except_table4647
+ GCC_except_table4676
+ GCC_except_table4679
+ GCC_except_table4684
+ GCC_except_table4687
+ GCC_except_table4951
+ GCC_except_table4955
+ GCC_except_table5000
+ GCC_except_table5004
+ GCC_except_table5006
+ GCC_except_table5008
+ GCC_except_table5175
+ GCC_except_table5181
+ GCC_except_table5185
+ GCC_except_table5186
+ GCC_except_table5187
+ GCC_except_table5188
+ GCC_except_table5194
+ GCC_except_table5228
+ GCC_except_table5229
+ GCC_except_table5230
+ GCC_except_table5250
+ GCC_except_table5262
+ GCC_except_table5265
+ GCC_except_table5270
+ GCC_except_table5272
+ GCC_except_table5286
+ GCC_except_table5518
+ GCC_except_table5530
+ GCC_except_table5535
+ GCC_except_table5538
+ GCC_except_table5539
+ GCC_except_table5541
+ GCC_except_table5542
+ GCC_except_table5544
+ GCC_except_table5574
+ GCC_except_table5596
+ GCC_except_table5600
+ GCC_except_table5604
+ GCC_except_table5609
+ GCC_except_table5613
+ GCC_except_table5617
+ GCC_except_table5621
+ GCC_except_table5625
+ GCC_except_table5633
+ GCC_except_table5635
+ GCC_except_table5639
+ GCC_except_table5701
+ GCC_except_table5702
+ GCC_except_table5703
+ GCC_except_table5704
+ GCC_except_table5705
+ GCC_except_table5768
+ GCC_except_table5769
+ GCC_except_table5781
+ GCC_except_table5787
+ GCC_except_table5800
+ GCC_except_table5803
+ GCC_except_table5804
+ GCC_except_table5809
+ GCC_except_table5822
+ GCC_except_table5836
+ GCC_except_table5843
+ GCC_except_table5849
+ GCC_except_table5858
+ GCC_except_table5860
+ GCC_except_table5866
+ GCC_except_table5883
+ GCC_except_table5894
+ GCC_except_table5909
+ GCC_except_table5910
+ GCC_except_table5915
+ GCC_except_table5919
+ GCC_except_table5920
+ GCC_except_table5923
+ GCC_except_table5929
+ GCC_except_table5933
+ GCC_except_table5937
+ GCC_except_table5939
+ GCC_except_table5941
+ GCC_except_table5945
+ GCC_except_table6097
+ GCC_except_table6153
+ GCC_except_table6156
+ GCC_except_table6160
+ GCC_except_table6166
+ GCC_except_table6173
+ GCC_except_table6174
+ GCC_except_table6190
+ GCC_except_table6194
+ GCC_except_table6195
+ GCC_except_table6196
+ GCC_except_table6245
+ GCC_except_table6246
+ GCC_except_table6248
+ GCC_except_table6251
+ GCC_except_table6278
+ GCC_except_table6279
+ GCC_except_table6284
+ GCC_except_table6321
+ GCC_except_table6322
+ GCC_except_table6323
+ GCC_except_table6336
+ GCC_except_table6338
+ GCC_except_table6352
+ GCC_except_table6361
+ GCC_except_table6379
+ GCC_except_table6380
+ GCC_except_table6385
+ GCC_except_table6394
+ GCC_except_table6402
+ GCC_except_table6403
+ GCC_except_table6407
+ GCC_except_table6415
+ GCC_except_table6419
+ GCC_except_table6421
+ GCC_except_table6425
+ GCC_except_table6446
+ GCC_except_table6448
+ GCC_except_table6449
+ GCC_except_table6475
+ GCC_except_table6639
+ GCC_except_table6702
+ GCC_except_table6734
+ GCC_except_table6737
+ GCC_except_table6903
+ GCC_except_table6966
+ GCC_except_table7030
+ GCC_except_table7082
+ GCC_except_table7084
+ GCC_except_table7086
+ GCC_except_table7088
+ GCC_except_table7092
+ GCC_except_table7096
+ GCC_except_table7098
+ GCC_except_table7100
+ GCC_except_table7102
+ GCC_except_table7105
+ GCC_except_table7107
+ GCC_except_table7109
+ GCC_except_table7112
+ GCC_except_table7138
+ GCC_except_table7141
+ GCC_except_table7142
+ GCC_except_table7161
+ GCC_except_table7162
+ GCC_except_table7163
+ GCC_except_table7165
+ GCC_except_table7166
+ GCC_except_table7168
+ GCC_except_table7169
+ GCC_except_table7170
+ GCC_except_table7172
+ GCC_except_table7173
+ GCC_except_table7175
+ GCC_except_table7179
+ GCC_except_table7180
+ GCC_except_table7232
+ GCC_except_table7239
+ GCC_except_table7333
+ GCC_except_table7349
+ GCC_except_table7351
+ GCC_except_table7353
+ GCC_except_table7356
+ GCC_except_table7358
+ GCC_except_table7360
+ GCC_except_table7362
+ GCC_except_table7363
+ GCC_except_table7365
+ GCC_except_table7369
+ GCC_except_table7374
+ GCC_except_table757
+ GCC_except_table765
+ GCC_except_table784
+ GCC_except_table806
+ GCC_except_table825
+ GCC_except_table849
+ GCC_except_table853
+ GCC_except_table867
+ GCC_except_table872
+ GCC_except_table976
+ GCC_except_table978
+ OBJC_IVAR_$_HAPAccessoryServerBrowserIP._cache
+ OBJC_IVAR_$_HAPAccessoryServerBrowserIP._isInitialCacheRestored
+ OBJC_IVAR_$_HAPAccessoryServerIPCacheData._bonjourDeviceInfo
+ OBJC_IVAR_$_HAPAccessoryServerIPCacheData._socketInfo
+ OBJC_IVAR_$_HAPHTTPClient._requestCounter
+ OBJC_IVAR_$_HAPHTTPClient._uniqueClientIdentifier
+ OBJC_IVAR_$_HAPMetadata._hapCharacteristicMapOffset
+ OBJC_IVAR_$_HAPMetadata._hapCharacteristicShortUUIDToNameMapOffset
+ OBJC_IVAR_$_HAPMetadata._hapPropertyMapOffset
+ OBJC_IVAR_$_HAPMetadata._hapServiceBTLEShortUUIDToNameMapOffset
+ OBJC_IVAR_$_HAPMetadata._hapServiceMapOffset
+ OBJC_IVAR_$_HAPMetadata._hapServiceShortUUIDToNameMapOffset
+ OBJC_IVAR_$_HAPMetadata._hapSupportsAuthDataSetOffset
+ OBJC_IVAR_$_HAPMetadata._hapUnitMapOffset
+ OBJC_IVAR_$_HAPMetadata._metadata
+ _CopyPairingIdentityDelegateCallback_f.14696
+ _CopyPairingIdentityDelegateCallback_f.21594
+ _CopyPairingIdentityDelegateCallback_f.2712
+ _FindPairedPeerDelegateCallback_f.2711
+ _OBJC_CLASS_$_HAPAccessoryServerIPCacheData
+ _OBJC_METACLASS_$_HAPAccessoryServerIPCacheData
+ _PairSetupPromptForSetupCodeDelegateCallback_f.21596
+ _SavePairedPeerDelegateCallback_f.14688
+ _SavePairedPeerDelegateCallback_f.21591
+ __104-[_HAPAccessoryServerBTLE200 readCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.399
+ __105-[_HAPAccessoryServerBTLE200 writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.463
+ __105-[_HAPAccessoryServerBTLE200 writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.464
+ __106-[_HAPAccessoryServerBTLE200 removePairingForCurrentControllerOnQueue:completion:serverPairingCompletion:]_block_invoke.796
+ __106-[_HAPAccessoryServerBTLE200 removePairingForCurrentControllerOnQueue:completion:serverPairingCompletion:]_block_invoke.797
+ __108-[HAPAccessoryServerIP _performExecuteWriteValues:prepareIdentifier:timeout:expiry:queue:completionHandler:]_block_invoke.300
+ __108-[HAPAccessoryServerIP _performExecuteWriteValues:prepareIdentifier:timeout:expiry:queue:completionHandler:]_block_invoke.301
+ __115-[HAPAccessoryServerIP _handleWriteECONNResetError:writeRequests:responses:timeout:expiry:queue:completionHandler:]_block_invoke.281
+ __117-[HAPHTTPClient _sendHTTPRequestToURL:withMethod:requestObject:serializationType:timeout:activity:completionHandler:]_block_invoke.49
+ __120-[HAPAccessoryServerIP _handleReadECONNRESETError:readCharacteristics:responses:timeout:expiry:queue:completionHandler:]_block_invoke.213
+ __41-[HAPAccessoryServerIP getAccessoryInfo:]_block_invoke.562
+ __45-[HAPAccessoryServerIP stopPairingWithError:]_block_invoke.163
+ __47-[HAPAccessoryServerIP identifyWithCompletion:]_block_invoke.697
+ __48-[HAPAccessoryServerIP startPairingWithRequest:]_block_invoke.159
+ __49-[HAPAccessoryServerIP authSession:authComplete:]_block_invoke.605
+ __50-[HAPAccessoryServerIP networkMonitorIsReachable:]_block_invoke.557
+ __50-[_HAPAccessoryServerBTLE200 _checkForAuthPrompt:]_block_invoke.682
+ __50-[_HAPAccessoryServerBTLE200 _checkForAuthPrompt:]_block_invoke.689
+ __50-[_HAPAccessoryServerBTLE200 _checkForAuthPrompt:]_block_invoke.695
+ __50-[_HAPAccessoryServerBTLE200 isReadyForOperation:]_block_invoke.916
+ __53-[HAPAccessoryServerIP setPairVerifyCompletionBlock:]_block_invoke.446
+ __53-[_HAPAccessoryServerBTLE200 identifyWithCompletion:]_block_invoke.826
+ __53-[_HAPAccessoryServerBTLE200 identifyWithCompletion:]_block_invoke.833
+ __54-[_HAPAccessoryServerBTLE200 startPairingWithRequest:]_block_invoke.671
+ __55-[_HAPAccessoryServerBTLE200 authSession:authComplete:]_block_invoke.1092
+ __57-[HAPAccessoryServerIP authSession:sendAuthExchangeData:]_block_invoke.594
+ __57-[HAPAccessoryServerIP authSession:sendAuthExchangeData:]_block_invoke_2.598
+ __59-[HAPAccessoryServerIP _handlePairSetupCompletionWithData:]_block_invoke.510
+ __59-[HAPAccessoryServerIP _handlePairSetupCompletionWithData:]_block_invoke.516
+ __59-[HAPAccessoryServerIP _handlePairSetupCompletionWithData:]_block_invoke_2.517
+ __59-[HAPAccessoryServerIP _pairSetupStartWithConsentRequired:]_block_invoke.485
+ __59-[HAPAccessoryServerIP _pairSetupStartWithConsentRequired:]_block_invoke.490
+ __59-[HAPAccessoryServerIP _pairSetupStartWithConsentRequired:]_block_invoke.493
+ __59-[_HAPAccessoryServerBTLE200 peripheral:didModifyServices:]_block_invoke.1053
+ __60-[HAPAccessoryServerIP _validatePairingAuthMethod:activity:]_block_invoke.576
+ __60-[_HAPAccessoryServerBTLE200 continuePairingAfterAuthPrompt]_block_invoke.720
+ __63-[_HAPAccessoryServerBTLE200 authSession:sendAuthExchangeData:]_block_invoke.1083
+ __63-[_HAPAccessoryServerBTLE200 authSession:sendAuthExchangeData:]_block_invoke_2.1086
+ __64-[_HAPAccessoryServerBTLE200 securitySession:didCloseWithError:]_block_invoke.1110
+ __65-[HAPAccessoryServerIP _continuePairingAfterAuthPromptWithRetry:]_block_invoke.501
+ __65-[HAPAccessoryServerIP _httpClientDidCloseConnectionDueToServer:]_block_invoke.451
+ __66-[_HAPAccessoryServerBTLE200 _discoverWithType:completionHandler:]_block_invoke.222
+ __66-[_HAPAccessoryServerBTLE200 _discoverWithType:completionHandler:]_block_invoke.223
+ __66-[_HAPAccessoryServerBTLE200 _handlePairSetupSessionExchangeData:]_block_invoke.737
+ __67-[_HAPAccessoryServerBTLE200 _reallySendRequest:completionHandler:]_block_invoke.853
+ __69-[HAPAccessoryServerBrowserIP discoverAccessoryServerWithIdentifier:]_block_invoke.61
+ __71-[_HAPAccessoryServerBTLE200 _getPairingFeaturesWithCompletionHandler:]_block_invoke.710
+ __75-[_HAPAccessoryServerBTLE200 addPairing:completionQueue:completionHandler:]_block_invoke.759
+ __75-[_HAPAccessoryServerBTLE200 addPairing:completionQueue:completionHandler:]_block_invoke.766
+ __75-[_HAPAccessoryServerBTLE200 addPairing:completionQueue:completionHandler:]_block_invoke.770
+ __75-[_HAPAccessoryServerBTLE200 addPairing:completionQueue:completionHandler:]_block_invoke_2.774
+ __76-[HAPAccessoryServerIP removePairingForCurrentControllerOnQueue:completion:]_block_invoke.653
+ __76-[HAPAccessoryServerIP removePairingForCurrentControllerOnQueue:completion:]_block_invoke_2.654
+ __76-[_HAPAccessoryServerBTLE200 _sendRequest:shouldPrioritize:responseHandler:]_block_invoke.843
+ __76-[_HAPAccessoryServerBTLE200 _sendRequest:shouldPrioritize:responseHandler:]_block_invoke_2.842
+ __76-[_HAPAccessoryServerBTLE200 discoverAccessoriesAndReadCharacteristicTypes:]_block_invoke.203
+ __76-[_HAPAccessoryServerBTLE200 discoverAccessoriesAndReadCharacteristicTypes:]_block_invoke_2.207
+ __76-[_HAPAccessoryServerBTLE200 discoverAccessoriesAndReadCharacteristicTypes:]_block_invoke_3.208
+ __77-[_HAPAccessoryServerBTLE200 handleDisconnectionWithError:completionHandler:]_block_invoke.925
+ __77-[_HAPAccessoryServerBTLE200 handleDisconnectionWithError:completionHandler:]_block_invoke.930
+ __78-[_HAPAccessoryServerBTLE200 removePairing:completionQueue:completionHandler:]_block_invoke.780
+ __78-[_HAPAccessoryServerBTLE200 removePairing:completionQueue:completionHandler:]_block_invoke.787
+ __78-[_HAPAccessoryServerBTLE200 removePairing:completionQueue:completionHandler:]_block_invoke.791
+ __78-[_HAPAccessoryServerBTLE200 removePairing:completionQueue:completionHandler:]_block_invoke_2.795
+ __79-[HAPAccessoryServerIP _queueListPairingWithCompletionQueue:completionHandler:]_block_invoke.187
+ __79-[HAPAccessoryServerIP(HTTPActivity) _requestResource:queue:completionHandler:]_block_invoke.1327
+ __79-[HAPAccessoryServerIP(HTTPActivity) _requestResource:queue:completionHandler:]_block_invoke.1332
+ __79-[HAPAccessoryServerIP(HTTPActivity) _requestResource:queue:completionHandler:]_block_invoke_2.1328
+ __79-[_HAPAccessoryServerBTLE200 generateBroadcastKey:queue:withCompletionHandler:]_block_invoke.941
+ __80-[_HAPAccessoryServerBTLE200 _generateBroadcastKey:queue:withCompletionHandler:]_block_invoke.953
+ __80-[_HAPAccessoryServerBTLE200 _readCharacteristicValues:queue:completionHandler:]_block_invoke.413
+ __80-[_HAPAccessoryServerBTLE200 _readCharacteristicValues:queue:completionHandler:]_block_invoke.414
+ __80-[_HAPAccessoryServerBTLE200 _removePairingOfAccessoryServerCancelledMidPairing]_block_invoke.193
+ __80-[_HAPAccessoryServerBTLE200 listPairingsWithCompletionQueue:completionHandler:]_block_invoke.801
+ __80-[_HAPAccessoryServerBTLE200 listPairingsWithCompletionQueue:completionHandler:]_block_invoke.802
+ __80-[_HAPAccessoryServerBTLE200 listPairingsWithCompletionQueue:completionHandler:]_block_invoke.809
+ __81-[HAPAccessoryServerIP _establishSecureSessionAndRemovePairing:queue:completion:]_block_invoke.635
+ __83-[HAPAccessoryServerIP _performWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke.282
+ __83-[HAPAccessoryServerIP _performWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke.290
+ __83-[HAPAccessoryServerIP _performWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke_2.291
+ __84-[_HAPAccessoryServerBTLE200 _configureCharacteristics:queue:withCompletionHandler:]_block_invoke.650
+ __84-[_HAPAccessoryServerBTLE200 _configureCharacteristics:queue:withCompletionHandler:]_block_invoke.651
+ __85-[HAPAccessoryServerIP _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.357
+ __85-[HAPAccessoryServerIP _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.361
+ __86-[HAPAccessoryServerIP _establishSecureConnectionAndFetchAttributeDatabaseWithReason:]_block_invoke.157
+ __88-[HAPAccessoryServerIP _performTimedWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke.294
+ __88-[HAPAccessoryServerIP _performTimedWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke_2.295
+ __88-[HAPAccessoryServerIP _queueAddPairingWithIdentifier:publicKey:admin:queue:completion:]_block_invoke.184
+ __88-[HAPAccessoryServerIP _startAddPairingWithIdentifier:publicKey:admin:queue:completion:]_block_invoke.621
+ __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.216
+ __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.222
+ __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.228
+ __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.236
+ __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.246
+ __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke_2.247
+ __89-[_HAPAccessoryServerBTLE200 _enableEvent:forCharacteristic:withCompletionHandler:queue:]_block_invoke.602
+ __89-[_HAPAccessoryServerBTLE200 _enableEvent:forCharacteristic:withCompletionHandler:queue:]_block_invoke.603
+ __90-[HAPAccessoryServerIP _queueEnableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.189
+ __90-[HAPAccessoryServerIP _writeCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.270
+ __91-[_HAPAccessoryServerBTLE200 _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.578
+ __91-[_HAPAccessoryServerBTLE200 _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.581
+ __91-[_HAPAccessoryServerBTLE200 _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.584
+ __91-[_HAPAccessoryServerBTLE200 _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.585
+ __91-[_HAPAccessoryServerBTLE200 _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.588
+ __91-[_HAPAccessoryServerBTLE200 _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.595
+ __99-[HAPAccessoryServerIP writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.267
+ __Block_byref_object_copy_.10169
+ __Block_byref_object_copy_.10455
+ __Block_byref_object_copy_.11310
+ __Block_byref_object_copy_.11509
+ __Block_byref_object_copy_.12520
+ __Block_byref_object_copy_.13276
+ __Block_byref_object_copy_.13506
+ __Block_byref_object_copy_.14597
+ __Block_byref_object_copy_.16923
+ __Block_byref_object_copy_.17149
+ __Block_byref_object_copy_.18129
+ __Block_byref_object_copy_.18760
+ __Block_byref_object_copy_.19841
+ __Block_byref_object_copy_.1988
+ __Block_byref_object_copy_.20646
+ __Block_byref_object_copy_.24513
+ __Block_byref_object_copy_.24683
+ __Block_byref_object_copy_.2659
+ __Block_byref_object_copy_.382
+ __Block_byref_object_copy_.4229
+ __Block_byref_object_copy_.5107
+ __Block_byref_object_copy_.5378
+ __Block_byref_object_copy_.6150
+ __Block_byref_object_copy_.6327
+ __Block_byref_object_copy_.7101
+ __Block_byref_object_copy_.757
+ __Block_byref_object_copy_.8612
+ __Block_byref_object_copy_.8934
+ __Block_byref_object_copy_.9139
+ __Block_byref_object_dispose_.10170
+ __Block_byref_object_dispose_.10456
+ __Block_byref_object_dispose_.11311
+ __Block_byref_object_dispose_.11510
+ __Block_byref_object_dispose_.12521
+ __Block_byref_object_dispose_.13277
+ __Block_byref_object_dispose_.13507
+ __Block_byref_object_dispose_.14598
+ __Block_byref_object_dispose_.16924
+ __Block_byref_object_dispose_.17150
+ __Block_byref_object_dispose_.18130
+ __Block_byref_object_dispose_.18761
+ __Block_byref_object_dispose_.19842
+ __Block_byref_object_dispose_.1989
+ __Block_byref_object_dispose_.20647
+ __Block_byref_object_dispose_.24514
+ __Block_byref_object_dispose_.24684
+ __Block_byref_object_dispose_.2660
+ __Block_byref_object_dispose_.383
+ __Block_byref_object_dispose_.4230
+ __Block_byref_object_dispose_.5108
+ __Block_byref_object_dispose_.5379
+ __Block_byref_object_dispose_.6151
+ __Block_byref_object_dispose_.6328
+ __Block_byref_object_dispose_.7102
+ __Block_byref_object_dispose_.758
+ __Block_byref_object_dispose_.8613
+ __Block_byref_object_dispose_.8935
+ __Block_byref_object_dispose_.9140
+ __OBJC_$_CLASS_METHODS_HAPAccessoryServerIPCacheData
+ __OBJC_$_INSTANCE_METHODS_HAPAccessoryServerIPCacheData
+ __OBJC_$_INSTANCE_VARIABLES_HAPAccessoryServerIPCacheData
+ __OBJC_$_PROP_LIST_HAPAccessoryServerIPCacheData
+ __OBJC_CLASS_RO_$_HAPAccessoryServerIPCacheData
+ __OBJC_METACLASS_RO_$_HAPAccessoryServerIPCacheData
+ ___26-[HAPMetadata hapServices]_block_invoke
+ ___28-[HAPMetadata hapProperties]_block_invoke
+ ___28-[HAPMetadata hapValueUnits]_block_invoke
+ ___33-[HAPMetadata hapCharacteristics]_block_invoke
+ ___40-[HAPMetadata hapSupportsAuthDataTuples]_block_invoke
+ ___44+[HAPAccessoryServerIPCacheData logCategory]_block_invoke
+ ___63-[HAPAccessoryServerBrowserIP startDiscoveringAccessoryServers]_block_invoke_2
+ ___63-[HAPAccessoryServerBrowserIP startDiscoveringAccessoryServers]_block_invoke_3
+ ___66-[HAPAccessoryServerBrowserIP _doStartDiscoveringAccessoryServers]_block_invoke
+ ___74-[HAPAccessoryServerBrowserIP _prePopulateBrowserFromCacheWithCompletion:]_block_invoke
+ ___74-[HAPAccessoryServerBrowserIP _prePopulateBrowserFromCacheWithCompletion:]_block_invoke_2
+ ___74-[HAPAccessoryServerBrowserIP _prePopulateBrowserFromCacheWithCompletion:]_block_invoke_3
+ ___block_descriptor_40_e8_32s_e56_v32?0"NSString"8"HAPAccessoryServerIPCacheData"16^B24l
+ ___block_descriptor_48_e8_32s40s_e34_v32?0"NSString"8"NSArray"16^B24l
+ ___block_descriptor_48_e8_32s40s_e39_v32?0"NSString"8"NSDictionary"16^B24l
+ __block_literal_global.10536
+ __block_literal_global.1119
+ __block_literal_global.11306
+ __block_literal_global.11689
+ __block_literal_global.12817
+ __block_literal_global.1350
+ __block_literal_global.1387
+ __block_literal_global.14419
+ __block_literal_global.14720
+ __block_literal_global.15153
+ __block_literal_global.1611
+ __block_literal_global.16510
+ __block_literal_global.16939
+ __block_literal_global.18327
+ __block_literal_global.1905
+ __block_literal_global.19585
+ __block_literal_global.196
+ __block_literal_global.19863
+ __block_literal_global.20335
+ __block_literal_global.21268
+ __block_literal_global.22599
+ __block_literal_global.22935
+ __block_literal_global.24287
+ __block_literal_global.24903
+ __block_literal_global.2730
+ __block_literal_global.3685
+ __block_literal_global.402
+ __block_literal_global.5187
+ __block_literal_global.5372
+ __block_literal_global.6164
+ __block_literal_global.6303
+ __block_literal_global.7409
+ __block_literal_global.829
+ __block_literal_global.8310
+ __block_literal_global.8695
+ __block_literal_global.918
+ __block_literal_global.9253
+ __block_literal_global.9848
+ _objc_msgSend$_doStartDiscoveringAccessoryServers
+ _objc_msgSend$_prePopulateBrowserFromCacheWithCompletion:
+ _objc_msgSend$_updateCacheForDevice:socketInfo:bonjour:
+ _objc_msgSend$cache
+ _objc_msgSend$clientRequestIdentifier
+ _objc_msgSend$deleteDataForDevice:
+ _objc_msgSend$dictionaryRepresentation
+ _objc_msgSend$hapCharacteristicFromName:
+ _objc_msgSend$hapCharacteristicMapOffset
+ _objc_msgSend$hapCharacteristicShortUUIDToNameMapOffset
+ _objc_msgSend$hapPropertyMapOffset
+ _objc_msgSend$hapServiceBTLEShortUUIDToNameMapOffset
+ _objc_msgSend$hapServiceFromName:
+ _objc_msgSend$hapServiceMapOffset
+ _objc_msgSend$hapServiceShortUUIDToNameMapOffset
+ _objc_msgSend$hapSupportsAuthDataSetOffset
+ _objc_msgSend$hapSupportsAuthDataTuples
+ _objc_msgSend$hapUnitMapOffset
+ _objc_msgSend$hmf_appendObject:
+ _objc_msgSend$hmf_copyAsMemoryMappedData
+ _objc_msgSend$hmf_objectForKey:forDictionaryAtOffset:
+ _objc_msgSend$hmf_readObjectAtOffset:
+ _objc_msgSend$indexDictionary:keyPath:
+ _objc_msgSend$initWithCachedIp:bonjourRecord:
+ _objc_msgSend$initWithDictionary:
+ _objc_msgSend$isInitialCacheRestored
+ _objc_msgSend$parseCharacteristicMetadata:withName:
+ _objc_msgSend$parseCharacteristicServiceTupleMetadata:withCharacteristicName:
+ _objc_msgSend$parsePropertyMetadata:withType:
+ _objc_msgSend$parseServiceMetadata:withName:
+ _objc_msgSend$parseUnitMetadata:withName:
+ _objc_msgSend$requestCounter
+ _objc_msgSend$retrieveCachedData:
+ _objc_msgSend$saveData:forDevice:
+ _objc_msgSend$setHapCharacteristicMapOffset:
+ _objc_msgSend$setHapCharacteristicShortUUIDToNameMapOffset:
+ _objc_msgSend$setHapPropertyMapOffset:
+ _objc_msgSend$setHapServiceBTLEShortUUIDToNameMapOffset:
+ _objc_msgSend$setHapServiceMapOffset:
+ _objc_msgSend$setHapServiceShortUUIDToNameMapOffset:
+ _objc_msgSend$setHapSupportsAuthDataSetOffset:
+ _objc_msgSend$setHapUnitMapOffset:
+ _objc_msgSend$setIsInitialCacheRestored:
+ _objc_msgSend$setRequestCounter:
+ _objc_msgSend$setUniqueClientIdentifier:
+ _objc_msgSend$socketInfo
+ _objc_msgSend$uniqueClientIdentifier
+ _objc_msgSend$updateCacheForDeviceID:ipData:
+ _objc_msgSend$valueForKeyPath:
+ hkConfig.21252
+ logCategory._hmf_once_t2
+ logCategory._hmf_once_t25
+ logCategory._hmf_once_t35
+ logCategory._hmf_once_t38
+ logCategory._hmf_once_t410
+ logCategory._hmf_once_t42
+ logCategory._hmf_once_v26
+ logCategory._hmf_once_v3
+ logCategory._hmf_once_v36
+ logCategory._hmf_once_v39
+ logCategory._hmf_once_v411
+ logCategory._hmf_once_v43
+ sharedInstance.onceToken.15152
- -[HAPMetadata hapCharacteristicMap]
- -[HAPMetadata hapCharacteristicNameTypeMap]
- -[HAPMetadata hapPropertyMap]
- -[HAPMetadata hapServiceMap]
- -[HAPMetadata hapServiceNameTypeMap]
- -[HAPMetadata hapSupportsAuthDataSet]
- -[HAPMetadata hapUnitMap]
- -[HAPMetadata initWithServices:characteristics:units:properties:addAuthDataTuples:hapBaseUUIDSuffix:]
- -[HAPMetadata parseProperties:]
- -[HAPMetadata parseServices:]
- -[HAPMetadata parseUnits:]
- -[HAPMetadata parsedUUIDs]
- -[HAPMetadata setHapCharacteristicMap:]
- -[HAPMetadata setHapCharacteristicNameTypeMap:]
- -[HAPMetadata setHapPropertyMap:]
- -[HAPMetadata setHapServiceMap:]
- -[HAPMetadata setHapServiceNameTypeMap:]
- -[HAPMetadata setHapSupportsAuthDataSet:]
- -[HAPMetadata setHapUnitMap:]
- -[HAPMetadata setParsedUUIDs:]
- -[HAPMetadata updateRawPlist]
- GCC_except_table1084
- GCC_except_table1090
- GCC_except_table1103
- GCC_except_table1108
- GCC_except_table1119
- GCC_except_table1121
- GCC_except_table1123
- GCC_except_table1125
- GCC_except_table1251
- GCC_except_table1257
- GCC_except_table1259
- GCC_except_table1472
- GCC_except_table1678
- GCC_except_table1681
- GCC_except_table1689
- GCC_except_table1691
- GCC_except_table1697
- GCC_except_table1699
- GCC_except_table1703
- GCC_except_table1707
- GCC_except_table1709
- GCC_except_table1714
- GCC_except_table1718
- GCC_except_table1728
- GCC_except_table1736
- GCC_except_table1743
- GCC_except_table1747
- GCC_except_table1751
- GCC_except_table1756
- GCC_except_table1758
- GCC_except_table1907
- GCC_except_table1912
- GCC_except_table1915
- GCC_except_table1917
- GCC_except_table1926
- GCC_except_table1928
- GCC_except_table1932
- GCC_except_table1935
- GCC_except_table1937
- GCC_except_table1942
- GCC_except_table1959
- GCC_except_table1962
- GCC_except_table1964
- GCC_except_table1966
- GCC_except_table1970
- GCC_except_table1973
- GCC_except_table1977
- GCC_except_table1979
- GCC_except_table1982
- GCC_except_table1987
- GCC_except_table1989
- GCC_except_table1991
- GCC_except_table1995
- GCC_except_table2001
- GCC_except_table2009
- GCC_except_table2022
- GCC_except_table2060
- GCC_except_table2068
- GCC_except_table2268
- GCC_except_table2276
- GCC_except_table2297
- GCC_except_table2311
- GCC_except_table2391
- GCC_except_table2403
- GCC_except_table2428
- GCC_except_table2436
- GCC_except_table2447
- GCC_except_table2461
- GCC_except_table2464
- GCC_except_table2469
- GCC_except_table2477
- GCC_except_table2483
- GCC_except_table2485
- GCC_except_table2659
- GCC_except_table2710
- GCC_except_table2726
- GCC_except_table2729
- GCC_except_table2743
- GCC_except_table2751
- GCC_except_table2766
- GCC_except_table2778
- GCC_except_table2783
- GCC_except_table2794
- GCC_except_table2801
- GCC_except_table2804
- GCC_except_table2809
- GCC_except_table2866
- GCC_except_table2869
- GCC_except_table2874
- GCC_except_table2876
- GCC_except_table2890
- GCC_except_table2906
- GCC_except_table2908
- GCC_except_table2912
- GCC_except_table2920
- GCC_except_table2928
- GCC_except_table2977
- GCC_except_table2985
- GCC_except_table2987
- GCC_except_table3011
- GCC_except_table3255
- GCC_except_table3319
- GCC_except_table3324
- GCC_except_table3327
- GCC_except_table3329
- GCC_except_table3334
- GCC_except_table3337
- GCC_except_table3344
- GCC_except_table3354
- GCC_except_table3357
- GCC_except_table3368
- GCC_except_table3371
- GCC_except_table3373
- GCC_except_table3376
- GCC_except_table3379
- GCC_except_table3381
- GCC_except_table3384
- GCC_except_table3387
- GCC_except_table3399
- GCC_except_table3401
- GCC_except_table3405
- GCC_except_table3409
- GCC_except_table3413
- GCC_except_table3439
- GCC_except_table3457
- GCC_except_table3461
- GCC_except_table3464
- GCC_except_table3466
- GCC_except_table3468
- GCC_except_table3543
- GCC_except_table3606
- GCC_except_table3692
- GCC_except_table3699
- GCC_except_table3717
- GCC_except_table3721
- GCC_except_table3724
- GCC_except_table3727
- GCC_except_table3733
- GCC_except_table3736
- GCC_except_table3739
- GCC_except_table3742
- GCC_except_table3745
- GCC_except_table3750
- GCC_except_table3760
- GCC_except_table3774
- GCC_except_table3782
- GCC_except_table3789
- GCC_except_table3796
- GCC_except_table3797
- GCC_except_table3801
- GCC_except_table3820
- GCC_except_table3822
- GCC_except_table3824
- GCC_except_table3825
- GCC_except_table3828
- GCC_except_table3834
- GCC_except_table3839
- GCC_except_table3845
- GCC_except_table3862
- GCC_except_table3873
- GCC_except_table3884
- GCC_except_table3890
- GCC_except_table4150
- GCC_except_table4156
- GCC_except_table4173
- GCC_except_table4177
- GCC_except_table4194
- GCC_except_table4202
- GCC_except_table4229
- GCC_except_table4233
- GCC_except_table4346
- GCC_except_table4410
- GCC_except_table4418
- GCC_except_table4429
- GCC_except_table4466
- GCC_except_table4469
- GCC_except_table4470
- GCC_except_table4471
- GCC_except_table4472
- GCC_except_table4554
- GCC_except_table4555
- GCC_except_table4556
- GCC_except_table4557
- GCC_except_table4558
- GCC_except_table4559
- GCC_except_table4565
- GCC_except_table4566
- GCC_except_table4568
- GCC_except_table4578
- GCC_except_table4580
- GCC_except_table4585
- GCC_except_table4588
- GCC_except_table4591
- GCC_except_table4595
- GCC_except_table4599
- GCC_except_table4628
- GCC_except_table4629
- GCC_except_table4648
- GCC_except_table4658
- GCC_except_table4661
- GCC_except_table4669
- GCC_except_table4933
- GCC_except_table4937
- GCC_except_table4971
- GCC_except_table4975
- GCC_except_table4977
- GCC_except_table4979
- GCC_except_table5146
- GCC_except_table5152
- GCC_except_table5156
- GCC_except_table5157
- GCC_except_table5158
- GCC_except_table5159
- GCC_except_table5165
- GCC_except_table5199
- GCC_except_table5200
- GCC_except_table5201
- GCC_except_table5221
- GCC_except_table5233
- GCC_except_table5236
- GCC_except_table5241
- GCC_except_table5243
- GCC_except_table5257
- GCC_except_table5470
- GCC_except_table5482
- GCC_except_table5487
- GCC_except_table5490
- GCC_except_table5491
- GCC_except_table5493
- GCC_except_table5494
- GCC_except_table5496
- GCC_except_table5526
- GCC_except_table5548
- GCC_except_table5552
- GCC_except_table5556
- GCC_except_table5561
- GCC_except_table5565
- GCC_except_table5569
- GCC_except_table5573
- GCC_except_table5577
- GCC_except_table5585
- GCC_except_table5587
- GCC_except_table5591
- GCC_except_table5653
- GCC_except_table5654
- GCC_except_table5655
- GCC_except_table5656
- GCC_except_table5657
- GCC_except_table5716
- GCC_except_table5720
- GCC_except_table5721
- GCC_except_table5733
- GCC_except_table5739
- GCC_except_table5752
- GCC_except_table5755
- GCC_except_table5756
- GCC_except_table5761
- GCC_except_table5771
- GCC_except_table5774
- GCC_except_table5788
- GCC_except_table5795
- GCC_except_table5801
- GCC_except_table5810
- GCC_except_table5818
- GCC_except_table5835
- GCC_except_table5837
- GCC_except_table5846
- GCC_except_table5861
- GCC_except_table5862
- GCC_except_table5871
- GCC_except_table5872
- GCC_except_table5875
- GCC_except_table5881
- GCC_except_table5889
- GCC_except_table5891
- GCC_except_table5893
- GCC_except_table5897
- GCC_except_table6049
- GCC_except_table6105
- GCC_except_table6108
- GCC_except_table6112
- GCC_except_table6118
- GCC_except_table6125
- GCC_except_table6126
- GCC_except_table6142
- GCC_except_table6146
- GCC_except_table6147
- GCC_except_table6148
- GCC_except_table6197
- GCC_except_table6198
- GCC_except_table6200
- GCC_except_table6203
- GCC_except_table6230
- GCC_except_table6231
- GCC_except_table6236
- GCC_except_table6256
- GCC_except_table6273
- GCC_except_table6274
- GCC_except_table6275
- GCC_except_table6283
- GCC_except_table6288
- GCC_except_table6289
- GCC_except_table6290
- GCC_except_table6307
- GCC_except_table6313
- GCC_except_table6319
- GCC_except_table6332
- GCC_except_table6346
- GCC_except_table6354
- GCC_except_table6359
- GCC_except_table6371
- GCC_except_table6373
- GCC_except_table6377
- GCC_except_table6398
- GCC_except_table6400
- GCC_except_table6401
- GCC_except_table6427
- GCC_except_table6591
- GCC_except_table6654
- GCC_except_table6686
- GCC_except_table6689
- GCC_except_table6855
- GCC_except_table6918
- GCC_except_table6982
- GCC_except_table6988
- GCC_except_table7034
- GCC_except_table7038
- GCC_except_table7040
- GCC_except_table7042
- GCC_except_table7044
- GCC_except_table7046
- GCC_except_table7048
- GCC_except_table7050
- GCC_except_table7052
- GCC_except_table7054
- GCC_except_table7057
- GCC_except_table7059
- GCC_except_table7061
- GCC_except_table7064
- GCC_except_table7093
- GCC_except_table7113
- GCC_except_table7114
- GCC_except_table7115
- GCC_except_table7117
- GCC_except_table7118
- GCC_except_table7120
- GCC_except_table7121
- GCC_except_table7122
- GCC_except_table7124
- GCC_except_table7125
- GCC_except_table7127
- GCC_except_table7131
- GCC_except_table7132
- GCC_except_table7136
- GCC_except_table7191
- GCC_except_table7285
- GCC_except_table7301
- GCC_except_table7303
- GCC_except_table7305
- GCC_except_table7308
- GCC_except_table7310
- GCC_except_table7312
- GCC_except_table7314
- GCC_except_table7315
- GCC_except_table7317
- GCC_except_table7321
- GCC_except_table7326
- GCC_except_table756
- GCC_except_table763
- GCC_except_table783
- GCC_except_table805
- GCC_except_table824
- GCC_except_table848
- GCC_except_table852
- GCC_except_table866
- GCC_except_table871
- GCC_except_table975
- GCC_except_table977
- OBJC_IVAR_$_HAPMetadata._hapCharacteristicMap
- OBJC_IVAR_$_HAPMetadata._hapCharacteristicNameTypeMap
- OBJC_IVAR_$_HAPMetadata._hapPropertyMap
- OBJC_IVAR_$_HAPMetadata._hapServiceMap
- OBJC_IVAR_$_HAPMetadata._hapServiceNameTypeMap
- OBJC_IVAR_$_HAPMetadata._hapSupportsAuthDataSet
- OBJC_IVAR_$_HAPMetadata._hapUnitMap
- OBJC_IVAR_$_HAPMetadata._parsedUUIDs
- OBJC_IVAR_$_HAPMetadata._rawPlist
- OBJC_IVAR_$_HAPMetadataTuple._index
- _CopyPairingIdentityDelegateCallback_f.14702
- _CopyPairingIdentityDelegateCallback_f.21576
- _CopyPairingIdentityDelegateCallback_f.2842
- _FindPairedPeerDelegateCallback_f.2841
- _PairSetupPromptForSetupCodeDelegateCallback_f.21578
- _SavePairedPeerDelegateCallback_f.14701
- _SavePairedPeerDelegateCallback_f.21572
- __104-[_HAPAccessoryServerBTLE200 readCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.397
- __105-[_HAPAccessoryServerBTLE200 writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.460
- __105-[_HAPAccessoryServerBTLE200 writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.461
- __106-[_HAPAccessoryServerBTLE200 removePairingForCurrentControllerOnQueue:completion:serverPairingCompletion:]_block_invoke.794
- __106-[_HAPAccessoryServerBTLE200 removePairingForCurrentControllerOnQueue:completion:serverPairingCompletion:]_block_invoke.795
- __108-[HAPAccessoryServerIP _performExecuteWriteValues:prepareIdentifier:timeout:expiry:queue:completionHandler:]_block_invoke.299
- __115-[HAPAccessoryServerIP _handleWriteECONNResetError:writeRequests:responses:timeout:expiry:queue:completionHandler:]_block_invoke.280
- __117-[HAPHTTPClient _sendHTTPRequestToURL:withMethod:requestObject:serializationType:timeout:activity:completionHandler:]_block_invoke.46
- __120-[HAPAccessoryServerIP _handleReadECONNRESETError:readCharacteristics:responses:timeout:expiry:queue:completionHandler:]_block_invoke.212
- __41-[HAPAccessoryServerIP getAccessoryInfo:]_block_invoke.560
- __45-[HAPAccessoryServerIP stopPairingWithError:]_block_invoke.162
- __47-[HAPAccessoryServerIP identifyWithCompletion:]_block_invoke.695
- __48-[HAPAccessoryServerIP startPairingWithRequest:]_block_invoke.158
- __49-[HAPAccessoryServerIP authSession:authComplete:]_block_invoke.603
- __50-[HAPAccessoryServerIP networkMonitorIsReachable:]_block_invoke.555
- __50-[_HAPAccessoryServerBTLE200 _checkForAuthPrompt:]_block_invoke.680
- __50-[_HAPAccessoryServerBTLE200 _checkForAuthPrompt:]_block_invoke.687
- __50-[_HAPAccessoryServerBTLE200 _checkForAuthPrompt:]_block_invoke.693
- __50-[_HAPAccessoryServerBTLE200 isReadyForOperation:]_block_invoke.914
- __53-[HAPAccessoryServerIP setPairVerifyCompletionBlock:]_block_invoke.444
- __53-[_HAPAccessoryServerBTLE200 identifyWithCompletion:]_block_invoke.824
- __53-[_HAPAccessoryServerBTLE200 identifyWithCompletion:]_block_invoke.831
- __54-[_HAPAccessoryServerBTLE200 startPairingWithRequest:]_block_invoke.669
- __55-[_HAPAccessoryServerBTLE200 authSession:authComplete:]_block_invoke.1090
- __57-[HAPAccessoryServerIP authSession:sendAuthExchangeData:]_block_invoke.592
- __57-[HAPAccessoryServerIP authSession:sendAuthExchangeData:]_block_invoke_2.596
- __59-[HAPAccessoryServerIP _handlePairSetupCompletionWithData:]_block_invoke.508
- __59-[HAPAccessoryServerIP _handlePairSetupCompletionWithData:]_block_invoke.514
- __59-[HAPAccessoryServerIP _handlePairSetupCompletionWithData:]_block_invoke_2.515
- __59-[HAPAccessoryServerIP _pairSetupStartWithConsentRequired:]_block_invoke.483
- __59-[HAPAccessoryServerIP _pairSetupStartWithConsentRequired:]_block_invoke.488
- __59-[HAPAccessoryServerIP _pairSetupStartWithConsentRequired:]_block_invoke.491
- __59-[_HAPAccessoryServerBTLE200 peripheral:didModifyServices:]_block_invoke.1051
- __60-[HAPAccessoryServerIP _validatePairingAuthMethod:activity:]_block_invoke.574
- __60-[_HAPAccessoryServerBTLE200 continuePairingAfterAuthPrompt]_block_invoke.718
- __63-[HAPAccessoryServerBrowserIP startDiscoveringAccessoryServers]_block_invoke.46
- __63-[_HAPAccessoryServerBTLE200 authSession:sendAuthExchangeData:]_block_invoke.1081
- __63-[_HAPAccessoryServerBTLE200 authSession:sendAuthExchangeData:]_block_invoke_2.1084
- __64-[_HAPAccessoryServerBTLE200 securitySession:didCloseWithError:]_block_invoke.1108
- __65-[HAPAccessoryServerIP _continuePairingAfterAuthPromptWithRetry:]_block_invoke.499
- __65-[HAPAccessoryServerIP _httpClientDidCloseConnectionDueToServer:]_block_invoke.449
- __66-[_HAPAccessoryServerBTLE200 _discoverWithType:completionHandler:]_block_invoke.220
- __66-[_HAPAccessoryServerBTLE200 _discoverWithType:completionHandler:]_block_invoke.221
- __66-[_HAPAccessoryServerBTLE200 _handlePairSetupSessionExchangeData:]_block_invoke.735
- __67-[_HAPAccessoryServerBTLE200 _reallySendRequest:completionHandler:]_block_invoke.851
- __69-[HAPAccessoryServerBrowserIP discoverAccessoryServerWithIdentifier:]_block_invoke.55
- __71-[_HAPAccessoryServerBTLE200 _getPairingFeaturesWithCompletionHandler:]_block_invoke.708
- __75-[_HAPAccessoryServerBTLE200 addPairing:completionQueue:completionHandler:]_block_invoke.757
- __75-[_HAPAccessoryServerBTLE200 addPairing:completionQueue:completionHandler:]_block_invoke.764
- __75-[_HAPAccessoryServerBTLE200 addPairing:completionQueue:completionHandler:]_block_invoke.768
- __75-[_HAPAccessoryServerBTLE200 addPairing:completionQueue:completionHandler:]_block_invoke_2.772
- __76-[HAPAccessoryServerIP removePairingForCurrentControllerOnQueue:completion:]_block_invoke.649
- __76-[HAPAccessoryServerIP removePairingForCurrentControllerOnQueue:completion:]_block_invoke_2.650
- __76-[_HAPAccessoryServerBTLE200 _sendRequest:shouldPrioritize:responseHandler:]_block_invoke.839
- __76-[_HAPAccessoryServerBTLE200 _sendRequest:shouldPrioritize:responseHandler:]_block_invoke_2.840
- __76-[_HAPAccessoryServerBTLE200 discoverAccessoriesAndReadCharacteristicTypes:]_block_invoke.201
- __76-[_HAPAccessoryServerBTLE200 discoverAccessoriesAndReadCharacteristicTypes:]_block_invoke_2.205
- __76-[_HAPAccessoryServerBTLE200 discoverAccessoriesAndReadCharacteristicTypes:]_block_invoke_3.206
- __77-[_HAPAccessoryServerBTLE200 handleDisconnectionWithError:completionHandler:]_block_invoke.923
- __77-[_HAPAccessoryServerBTLE200 handleDisconnectionWithError:completionHandler:]_block_invoke.928
- __78-[_HAPAccessoryServerBTLE200 removePairing:completionQueue:completionHandler:]_block_invoke.778
- __78-[_HAPAccessoryServerBTLE200 removePairing:completionQueue:completionHandler:]_block_invoke.785
- __78-[_HAPAccessoryServerBTLE200 removePairing:completionQueue:completionHandler:]_block_invoke.789
- __78-[_HAPAccessoryServerBTLE200 removePairing:completionQueue:completionHandler:]_block_invoke_2.793
- __79-[HAPAccessoryServerIP _queueListPairingWithCompletionQueue:completionHandler:]_block_invoke.186
- __79-[HAPAccessoryServerIP(HTTPActivity) _requestResource:queue:completionHandler:]_block_invoke.1323
- __79-[HAPAccessoryServerIP(HTTPActivity) _requestResource:queue:completionHandler:]_block_invoke.1324
- __79-[HAPAccessoryServerIP(HTTPActivity) _requestResource:queue:completionHandler:]_block_invoke_2.1325
- __79-[_HAPAccessoryServerBTLE200 generateBroadcastKey:queue:withCompletionHandler:]_block_invoke.939
- __80-[_HAPAccessoryServerBTLE200 _generateBroadcastKey:queue:withCompletionHandler:]_block_invoke.951
- __80-[_HAPAccessoryServerBTLE200 _readCharacteristicValues:queue:completionHandler:]_block_invoke.411
- __80-[_HAPAccessoryServerBTLE200 _readCharacteristicValues:queue:completionHandler:]_block_invoke.412
- __80-[_HAPAccessoryServerBTLE200 _removePairingOfAccessoryServerCancelledMidPairing]_block_invoke.191
- __80-[_HAPAccessoryServerBTLE200 listPairingsWithCompletionQueue:completionHandler:]_block_invoke.799
- __80-[_HAPAccessoryServerBTLE200 listPairingsWithCompletionQueue:completionHandler:]_block_invoke.800
- __80-[_HAPAccessoryServerBTLE200 listPairingsWithCompletionQueue:completionHandler:]_block_invoke.807
- __81-[HAPAccessoryServerIP _establishSecureSessionAndRemovePairing:queue:completion:]_block_invoke.633
- __83-[HAPAccessoryServerIP _performWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke.281
- __83-[HAPAccessoryServerIP _performWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke.289
- __83-[HAPAccessoryServerIP _performWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke_2.290
- __84-[_HAPAccessoryServerBTLE200 _configureCharacteristics:queue:withCompletionHandler:]_block_invoke.648
- __84-[_HAPAccessoryServerBTLE200 _configureCharacteristics:queue:withCompletionHandler:]_block_invoke.649
- __85-[HAPAccessoryServerIP _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.355
- __85-[HAPAccessoryServerIP _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.359
- __86-[HAPAccessoryServerIP _establishSecureConnectionAndFetchAttributeDatabaseWithReason:]_block_invoke.156
- __88-[HAPAccessoryServerIP _performTimedWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke.291
- __88-[HAPAccessoryServerIP _performTimedWriteValues:timeout:expiry:queue:completionHandler:]_block_invoke_2.294
- __88-[HAPAccessoryServerIP _queueAddPairingWithIdentifier:publicKey:admin:queue:completion:]_block_invoke.183
- __88-[HAPAccessoryServerIP _startAddPairingWithIdentifier:publicKey:admin:queue:completion:]_block_invoke.619
- __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.215
- __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.221
- __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.227
- __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.235
- __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.245
- __89-[HAPAccessoryServerIP _readCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke_2.246
- __89-[_HAPAccessoryServerBTLE200 _enableEvent:forCharacteristic:withCompletionHandler:queue:]_block_invoke.600
- __89-[_HAPAccessoryServerBTLE200 _enableEvent:forCharacteristic:withCompletionHandler:queue:]_block_invoke.601
- __90-[HAPAccessoryServerIP _queueEnableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.188
- __90-[HAPAccessoryServerIP _writeCharacteristicValues:timeout:expiry:queue:completionHandler:]_block_invoke.269
- __91-[_HAPAccessoryServerBTLE200 _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.576
- __91-[_HAPAccessoryServerBTLE200 _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.579
- __91-[_HAPAccessoryServerBTLE200 _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.582
- __91-[_HAPAccessoryServerBTLE200 _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.583
- __91-[_HAPAccessoryServerBTLE200 _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.586
- __91-[_HAPAccessoryServerBTLE200 _enableEvents:forCharacteristics:withCompletionHandler:queue:]_block_invoke.593
- __99-[HAPAccessoryServerIP writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.266
- __Block_byref_object_copy_.10294
- __Block_byref_object_copy_.10583
- __Block_byref_object_copy_.11428
- __Block_byref_object_copy_.11627
- __Block_byref_object_copy_.12634
- __Block_byref_object_copy_.13349
- __Block_byref_object_copy_.13581
- __Block_byref_object_copy_.14615
- __Block_byref_object_copy_.16886
- __Block_byref_object_copy_.17113
- __Block_byref_object_copy_.18097
- __Block_byref_object_copy_.18728
- __Block_byref_object_copy_.19809
- __Block_byref_object_copy_.20613
- __Block_byref_object_copy_.2117
- __Block_byref_object_copy_.24492
- __Block_byref_object_copy_.24662
- __Block_byref_object_copy_.2790
- __Block_byref_object_copy_.389
- __Block_byref_object_copy_.4374
- __Block_byref_object_copy_.5248
- __Block_byref_object_copy_.5523
- __Block_byref_object_copy_.6286
- __Block_byref_object_copy_.6460
- __Block_byref_object_copy_.7218
- __Block_byref_object_copy_.761
- __Block_byref_object_copy_.8751
- __Block_byref_object_copy_.9068
- __Block_byref_object_copy_.9273
- __Block_byref_object_dispose_.10295
- __Block_byref_object_dispose_.10584
- __Block_byref_object_dispose_.11429
- __Block_byref_object_dispose_.11628
- __Block_byref_object_dispose_.12635
- __Block_byref_object_dispose_.13350
- __Block_byref_object_dispose_.13582
- __Block_byref_object_dispose_.14616
- __Block_byref_object_dispose_.16887
- __Block_byref_object_dispose_.17114
- __Block_byref_object_dispose_.18098
- __Block_byref_object_dispose_.18729
- __Block_byref_object_dispose_.19810
- __Block_byref_object_dispose_.20614
- __Block_byref_object_dispose_.2118
- __Block_byref_object_dispose_.24493
- __Block_byref_object_dispose_.24663
- __Block_byref_object_dispose_.2791
- __Block_byref_object_dispose_.390
- __Block_byref_object_dispose_.4375
- __Block_byref_object_dispose_.5249
- __Block_byref_object_dispose_.5524
- __Block_byref_object_dispose_.6287
- __Block_byref_object_dispose_.6461
- __Block_byref_object_dispose_.7219
- __Block_byref_object_dispose_.762
- __Block_byref_object_dispose_.8752
- __Block_byref_object_dispose_.9069
- __Block_byref_object_dispose_.9274
- ___108-[HAPAccessoryServerIP _performExecuteWriteValues:prepareIdentifier:timeout:expiry:queue:completionHandler:]_block_invoke_4
- __block_literal_global.10663
- __block_literal_global.1117
- __block_literal_global.11424
- __block_literal_global.11806
- __block_literal_global.12905
- __block_literal_global.1347
- __block_literal_global.1384
- __block_literal_global.14727
- __block_literal_global.15157
- __block_literal_global.1609
- __block_literal_global.16490
- __block_literal_global.16902
- __block_literal_global.18296
- __block_literal_global.195
- __block_literal_global.19554
- __block_literal_global.19831
- __block_literal_global.20303
- __block_literal_global.2033
- __block_literal_global.21239
- __block_literal_global.22578
- __block_literal_global.22912
- __block_literal_global.24266
- __block_literal_global.24884
- __block_literal_global.2857
- __block_literal_global.3812
- __block_literal_global.400
- __block_literal_global.5331
- __block_literal_global.5517
- __block_literal_global.6299
- __block_literal_global.6436
- __block_literal_global.7545
- __block_literal_global.831
- __block_literal_global.8453
- __block_literal_global.8831
- __block_literal_global.916
- __block_literal_global.9387
- __block_literal_global.9972
- _objc_msgSend$hapCharacteristicMap
- _objc_msgSend$hapCharacteristicNameTypeMap
- _objc_msgSend$hapPropertyMap
- _objc_msgSend$hapServiceMap
- _objc_msgSend$hapServiceNameTypeMap
- _objc_msgSend$hapSupportsAuthDataSet
- _objc_msgSend$hapUnitMap
- _objc_msgSend$hmf_firstObjectWithValue:forKeyPath:
- _objc_msgSend$index
- _objc_msgSend$parseCharacteristicServiceTuples:
- _objc_msgSend$parseCharacteristics:
- _objc_msgSend$parseProperties:
- _objc_msgSend$parseServices:
- _objc_msgSend$parseUnits:
- _objc_msgSend$parsedUUIDs
- _objc_msgSend$setHapCharacteristicMap:
- _objc_msgSend$setHapCharacteristicNameTypeMap:
- _objc_msgSend$setHapPropertyMap:
- _objc_msgSend$setHapServiceMap:
- _objc_msgSend$setHapServiceNameTypeMap:
- _objc_msgSend$setHapSupportsAuthDataSet:
- _objc_msgSend$setHapUnitMap:
- _objc_msgSend$setParsedUUIDs:
- _objc_msgSend$updateRawPlist
- hkConfig.21223
- logCategory._hmf_once_t24
- logCategory._hmf_once_t34
- logCategory._hmf_once_t34.9971
- logCategory._hmf_once_t40
- logCategory._hmf_once_t405
- logCategory._hmf_once_v25
- logCategory._hmf_once_v35
- logCategory._hmf_once_v35.9973
- logCategory._hmf_once_v406
- logCategory._hmf_once_v41
- sharedInstance.onceToken.15156

```

## iTunesCloud

> `/System/Library/PrivateFrameworks/iTunesCloud.framework/Versions/A/iTunesCloud`

```diff

-4025.200.18.0.0
-  __TEXT.__text: 0x2ef27c
+4025.300.12.0.0
+  __TEXT.__text: 0x2f1ce0
   __TEXT.__auth_stubs: 0x12d0
-  __TEXT.__objc_methlist: 0x17724
+  __TEXT.__objc_methlist: 0x17834
   __TEXT.__const: 0x263e0
   __TEXT.__dlopen_cstrs: 0x2ff
   __TEXT.__gcc_except_tab: 0x3338
-  __TEXT.__cstring: 0x16ca0
-  __TEXT.__oslogstring: 0x1fb2d
+  __TEXT.__cstring: 0x16ce5
+  __TEXT.__oslogstring: 0x1ff29
   __TEXT.__ustring: 0x8e
-  __TEXT.__unwind_info: 0x62f0
+  __TEXT.__unwind_info: 0x6348
   __TEXT.__eh_frame: 0xb8
   __TEXT.__objc_classname: 0x3aa6
-  __TEXT.__objc_methname: 0x34ec5
-  __TEXT.__objc_methtype: 0x7cb6
-  __TEXT.__objc_stubs: 0x1aea0
+  __TEXT.__objc_methname: 0x354d0
+  __TEXT.__objc_methtype: 0x7d01
+  __TEXT.__objc_stubs: 0x1b020
   __DATA_CONST.__got: 0xf58
   __DATA_CONST.__const: 0x2890
   __DATA_CONST.__objc_classlist: 0xd58
   __DATA_CONST.__objc_catlist: 0x78
   __DATA_CONST.__objc_protolist: 0x2b8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x9f40
+  __DATA_CONST.__objc_selrefs: 0x9ff8
   __DATA_CONST.__objc_protorefs: 0xb8
   __DATA_CONST.__objc_superrefs: 0xb80
   __DATA_CONST.__objc_arraydata: 0x468
   __AUTH_CONST.__auth_got: 0x978
-  __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x177b0
-  __AUTH_CONST.__cfstring: 0x181e0
-  __AUTH_CONST.__objc_const: 0x2f590
+  __AUTH_CONST.__auth_ptr: 0x10
+  __AUTH_CONST.__const: 0x177e0
+  __AUTH_CONST.__cfstring: 0x18200
+  __AUTH_CONST.__objc_const: 0x2f5f0
   __AUTH_CONST.__objc_intobj: 0x408
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_dictobj: 0x230

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  UUID: 556678DC-7DA6-32F7-AC57-DD4BA97AAE5F
-  Functions: 9766
-  Symbols:   21437
+  UUID: CD77E6FE-5BCF-3355-9BD1-57EC6107D936
+  Functions: 9804
+  Symbols:   21488
   CStrings:  0
 
Symbols:
+ -[ICCloudClient deprioritizeCloudAlbumArtworkForPersistentID:]
+ -[ICCloudClient deprioritizePurchaseHistoryAlbumArtworkForPersistentID:]
+ -[ICCloudClient deprioritizeSubscriptionAlbumArtworkForPersistentID:]
+ -[ICCloudClient importCloudAlbumArtworkForPersistentID:artworkVariantType:completionHandler:]
+ -[ICCloudClient importPurchaseHistoryAlbumArtworkForPersistentID:artworkVariantType:completionHandler:]
+ -[ICCloudClient importSubscriptionAlbumArtworkForPersistentID:artworkVariantType:completionHandler:]
+ -[ICCloudClient importSubscriptionContainerArtworkForPersistentID:artworkVariantType:completionHandler:]
+ -[ICCloudClient loadArtworkInfoForCloudAlbumPersistentID:completionHandler:]
+ -[ICCloudClient loadArtworkInfoForPurchaseHistoryAlbumPersistentID:completionHandler:]
+ -[ICCloudClient loadArtworkInfoForSubscriptionAlbumPersistentID:completionHandler:]
+ -[ICCloudClient reconcileAvailabilityForItemSagaIDs:completion:]
+ -[ICDefaults setThermalLevelOverride:]
+ -[ICDefaults thermalLevelOverride]
+ GCC_except_table1334
+ GCC_except_table1533
+ GCC_except_table1546
+ GCC_except_table1799
+ GCC_except_table1982
+ GCC_except_table2013
+ GCC_except_table2028
+ GCC_except_table2076
+ GCC_except_table2188
+ GCC_except_table2204
+ GCC_except_table2253
+ GCC_except_table2255
+ GCC_except_table2261
+ GCC_except_table2268
+ GCC_except_table2296
+ GCC_except_table2311
+ GCC_except_table2316
+ GCC_except_table2318
+ GCC_except_table2323
+ GCC_except_table2326
+ GCC_except_table2339
+ GCC_except_table2435
+ GCC_except_table2477
+ GCC_except_table2508
+ GCC_except_table2510
+ GCC_except_table2512
+ GCC_except_table2514
+ GCC_except_table2864
+ GCC_except_table2916
+ GCC_except_table3079
+ GCC_except_table3096
+ GCC_except_table3108
+ GCC_except_table3131
+ GCC_except_table3141
+ GCC_except_table3240
+ GCC_except_table3508
+ GCC_except_table3514
+ GCC_except_table3517
+ GCC_except_table3532
+ GCC_except_table3543
+ GCC_except_table3562
+ GCC_except_table3602
+ GCC_except_table3618
+ GCC_except_table3731
+ GCC_except_table3891
+ GCC_except_table4058
+ GCC_except_table4101
+ GCC_except_table4199
+ GCC_except_table4207
+ GCC_except_table4211
+ GCC_except_table4215
+ GCC_except_table4219
+ GCC_except_table4226
+ GCC_except_table4230
+ GCC_except_table4245
+ GCC_except_table4249
+ GCC_except_table4428
+ GCC_except_table4481
+ GCC_except_table4485
+ GCC_except_table4488
+ GCC_except_table4493
+ GCC_except_table4557
+ GCC_except_table4599
+ GCC_except_table4603
+ GCC_except_table4605
+ GCC_except_table4672
+ GCC_except_table4749
+ GCC_except_table4911
+ GCC_except_table4979
+ GCC_except_table5060
+ GCC_except_table5222
+ GCC_except_table5479
+ GCC_except_table5574
+ GCC_except_table5621
+ GCC_except_table5645
+ GCC_except_table5686
+ GCC_except_table5687
+ GCC_except_table5762
+ GCC_except_table5780
+ GCC_except_table6047
+ GCC_except_table6055
+ GCC_except_table6066
+ GCC_except_table6068
+ GCC_except_table6069
+ GCC_except_table6070
+ GCC_except_table6071
+ GCC_except_table6076
+ GCC_except_table6081
+ GCC_except_table6086
+ GCC_except_table6097
+ GCC_except_table6113
+ GCC_except_table6115
+ GCC_except_table6121
+ GCC_except_table6130
+ GCC_except_table6139
+ GCC_except_table6173
+ GCC_except_table6215
+ GCC_except_table6222
+ GCC_except_table6223
+ GCC_except_table6283
+ GCC_except_table6286
+ GCC_except_table6306
+ GCC_except_table6329
+ GCC_except_table6340
+ GCC_except_table6343
+ GCC_except_table6346
+ GCC_except_table6349
+ GCC_except_table6352
+ GCC_except_table6355
+ GCC_except_table6358
+ GCC_except_table6361
+ GCC_except_table6364
+ GCC_except_table6367
+ GCC_except_table6370
+ GCC_except_table6471
+ GCC_except_table6684
+ GCC_except_table6691
+ GCC_except_table6865
+ GCC_except_table6869
+ GCC_except_table6871
+ GCC_except_table6898
+ GCC_except_table6944
+ GCC_except_table7126
+ GCC_except_table7259
+ GCC_except_table7403
+ GCC_except_table7416
+ GCC_except_table7439
+ GCC_except_table7452
+ GCC_except_table7496
+ GCC_except_table7497
+ GCC_except_table7498
+ GCC_except_table7499
+ GCC_except_table7500
+ GCC_except_table7541
+ GCC_except_table7559
+ GCC_except_table7611
+ GCC_except_table7614
+ GCC_except_table7625
+ GCC_except_table7634
+ GCC_except_table7681
+ GCC_except_table7700
+ GCC_except_table7733
+ GCC_except_table7799
+ GCC_except_table8217
+ GCC_except_table8221
+ GCC_except_table8225
+ GCC_except_table8247
+ GCC_except_table8253
+ GCC_except_table8266
+ GCC_except_table8306
+ GCC_except_table8309
+ GCC_except_table8376
+ GCC_except_table8421
+ GCC_except_table8470
+ GCC_except_table8498
+ GCC_except_table8503
+ GCC_except_table8505
+ GCC_except_table8507
+ GCC_except_table8539
+ GCC_except_table8682
+ GCC_except_table8690
+ GCC_except_table8695
+ GCC_except_table8710
+ GCC_except_table8718
+ GCC_except_table8762
+ GCC_except_table8797
+ GCC_except_table8912
+ GCC_except_table8916
+ GCC_except_table8918
+ GCC_except_table8955
+ GCC_except_table8958
+ GCC_except_table8965
+ GCC_except_table8968
+ GCC_except_table9177
+ GCC_except_table9183
+ GCC_except_table9223
+ GCC_except_table9321
+ GCC_except_table9326
+ MSVFastHexStringFromBytes.hexCharacters.42152
+ MusicLibraryLibraryCore.frameworkLibrary.22282
+ MusicLibraryLibraryCore.frameworkLibrary.31832
+ _MSV_XXH_XXH32_update.11839
+ _MSV_XXH_XXH32_update.17737
+ _MSV_XXH_XXH32_update.17854
+ _MSV_XXH_XXH32_update.20699
+ _MSV_XXH_XXH32_update.31770
+ _MSV_XXH_XXH32_update.42142
+ _MSV_XXH_XXH64_digest.17861
+ _MSV_XXH_XXH64_digest.31776
+ _MSV_XXH_XXH64_update.11840
+ _MSV_XXH_XXH64_update.17738
+ _MSV_XXH_XXH64_update.17855
+ _MSV_XXH_XXH64_update.20700
+ _MSV_XXH_XXH64_update.31771
+ _MSV_XXH_XXH64_update.42143
+ __100-[ICCloudClient importSubscriptionAlbumArtworkForPersistentID:artworkVariantType:completionHandler:]_block_invoke.158
+ __103-[ICCloudClient importPurchaseHistoryAlbumArtworkForPersistentID:artworkVariantType:completionHandler:]_block_invoke.157
+ __104-[ICCloudClient importSubscriptionContainerArtworkForPersistentID:artworkVariantType:completionHandler:]_block_invoke.153
+ __42-[ICCloudClient setPreferredVideoQuality:]_block_invoke.220
+ __42-[ICCloudClient uploadCloudItemProperties]_block_invoke.235
+ __45-[ICCloudClient setItemProperties:forSagaID:]_block_invoke.230
+ __46-[ICCloudClient uploadCloudPlaylistProperties]_block_invoke.240
+ __56-[ICCloudClient setItemProperties:forPurchaseHistoryID:]_block_invoke.225
+ __57-[ICCloudClient loadUpdateProgressWithCompletionHandler:]_block_invoke.203
+ __57-[ICCloudClient loadUpdateProgressWithCompletionHandler:]_block_invoke.204
+ __60-[ICCloudClient loadBooksForStoreIDs:withCompletionHandler:]_block_invoke.253
+ __60-[ICCloudClient loadBooksForStoreIDs:withCompletionHandler:]_block_invoke.254
+ __60-[ICCloudClient loadGeniusItemsForSagaID:completionHandler:]_block_invoke.192
+ __60-[ICCloudClient loadGeniusItemsForSagaID:completionHandler:]_block_invoke.193
+ __61-[ICCloudClient loadArtworkInfoForSagaIDs:completionHandler:]_block_invoke.171
+ __61-[ICCloudClient loadArtworkInfoForSagaIDs:completionHandler:]_block_invoke.172
+ __61-[ICCloudClient loadIsUpdateInProgressWithCompletionHandler:]_block_invoke.197
+ __61-[ICCloudClient loadSagaUpdateProgressWithCompletionHandler:]_block_invoke.212
+ __61-[ICCloudClient loadSagaUpdateProgressWithCompletionHandler:]_block_invoke.213
+ __64-[ICCloudClient loadJaliscoUpdateProgressWithCompletionHandler:]_block_invoke.214
+ __64-[ICCloudClient loadJaliscoUpdateProgressWithCompletionHandler:]_block_invoke.215
+ __64-[ICCloudClient loadScreenshotInfoForSagaIDs:completionHandler:]_block_invoke.175
+ __64-[ICCloudClient loadScreenshotInfoForSagaIDs:completionHandler:]_block_invoke.176
+ __64-[ICCloudClient reconcileAvailabilityForItemSagaIDs:completion:]_block_invoke.247
+ __64-[ICCloudClient reconcileAvailabilityForItemSagaIDs:completion:]_block_invoke.248
+ __64-[ICCloudClientCloudService _xpcConnectionWithListenerEndpoint:]_block_invoke.198
+ __64-[ICCloudClientCloudService _xpcConnectionWithListenerEndpoint:]_block_invoke.199
+ __64-[ICCloudClientCloudService _xpcConnectionWithListenerEndpoint:]_block_invoke.200
+ __65-[ICCloudClient loadIsSagaUpdateInProgressWithCompletionHandler:]_block_invoke.210
+ __68-[ICCloudClient loadIsJaliscoUpdateInProgressWithCompletionHandler:]_block_invoke.211
+ __70-[ICCloudClient loadArtworkInfoForContainerSagaIDs:completionHandler:]_block_invoke.173
+ __70-[ICCloudClient loadArtworkInfoForContainerSagaIDs:completionHandler:]_block_invoke.174
+ __72-[ICCloudClient loadArtworkInfoForPurchaseHistoryIDs:completionHandler:]_block_invoke.164
+ __72-[ICCloudClient loadArtworkInfoForPurchaseHistoryIDs:completionHandler:]_block_invoke.165
+ __75-[ICCloudClient loadScreenshotInfoForPurchaseHistoryIDs:completionHandler:]_block_invoke.169
+ __75-[ICCloudClient loadScreenshotInfoForPurchaseHistoryIDs:completionHandler:]_block_invoke.170
+ __75-[ICCloudClient setAlbumProperties:forAlbumPersistentID:completionHandler:]_block_invoke.243
+ __75-[ICCloudClient setAlbumProperties:forAlbumPersistentID:completionHandler:]_block_invoke.244
+ __76-[ICCloudClient loadArtworkInfoForCloudAlbumPersistentID:completionHandler:]_block_invoke.183
+ __76-[ICCloudClient loadArtworkInfoForCloudAlbumPersistentID:completionHandler:]_block_invoke.184
+ __81-[ICCloudClient setAlbumEntityProperties:forAlbumPersistentID:completionHandler:]_block_invoke.245
+ __81-[ICCloudClient setAlbumEntityProperties:forAlbumPersistentID:completionHandler:]_block_invoke.246
+ __82-[ICCloudClient loadScreenshotInfoForSubscriptionPersistentIDs:completionHandler:]_block_invoke.179
+ __82-[ICCloudClient loadScreenshotInfoForSubscriptionPersistentIDs:completionHandler:]_block_invoke.180
+ __83-[ICCloudClient loadArtworkInfoForSubscriptionAlbumPersistentID:completionHandler:]_block_invoke.190
+ __83-[ICCloudClient loadArtworkInfoForSubscriptionAlbumPersistentID:completionHandler:]_block_invoke.191
+ __83-[ICCloudClient loadArtworkInfoForSubscriptionItemPersistentIDs:completionHandler:]_block_invoke.177
+ __83-[ICCloudClient loadArtworkInfoForSubscriptionItemPersistentIDs:completionHandler:]_block_invoke.178
+ __86-[ICCloudClient loadArtworkInfoForPurchaseHistoryAlbumPersistentID:completionHandler:]_block_invoke.188
+ __86-[ICCloudClient loadArtworkInfoForPurchaseHistoryAlbumPersistentID:completionHandler:]_block_invoke.189
+ __87-[ICCloudClient setAlbumArtistProperties:forAlbumArtistPersistentID:completionHandler:]_block_invoke.249
+ __87-[ICCloudClient setAlbumArtistProperties:forAlbumArtistPersistentID:completionHandler:]_block_invoke.250
+ __88-[ICCloudClient loadArtworkInfoForSubscriptionContainerPersistentIDs:completionHandler:]_block_invoke.181
+ __88-[ICCloudClient loadArtworkInfoForSubscriptionContainerPersistentIDs:completionHandler:]_block_invoke.182
+ __93-[ICCloudClient importCloudAlbumArtworkForPersistentID:artworkVariantType:completionHandler:]_block_invoke.156
+ __97-[ICCloudClient handleAutomaticDownloadPreferenceChangedForMediaKindMusic:withCompletionHandler:]_block_invoke.259
+ __Block_byref_object_copy_.10613
+ __Block_byref_object_copy_.10816
+ __Block_byref_object_copy_.10947
+ __Block_byref_object_copy_.1167
+ __Block_byref_object_copy_.12423
+ __Block_byref_object_copy_.13748
+ __Block_byref_object_copy_.14299
+ __Block_byref_object_copy_.14525
+ __Block_byref_object_copy_.14793
+ __Block_byref_object_copy_.15213
+ __Block_byref_object_copy_.16376
+ __Block_byref_object_copy_.16885
+ __Block_byref_object_copy_.17116
+ __Block_byref_object_copy_.17466
+ __Block_byref_object_copy_.18933
+ __Block_byref_object_copy_.19297
+ __Block_byref_object_copy_.19508
+ __Block_byref_object_copy_.20528
+ __Block_byref_object_copy_.21449
+ __Block_byref_object_copy_.22242
+ __Block_byref_object_copy_.22857
+ __Block_byref_object_copy_.22967
+ __Block_byref_object_copy_.25382
+ __Block_byref_object_copy_.25837
+ __Block_byref_object_copy_.2614
+ __Block_byref_object_copy_.26439
+ __Block_byref_object_copy_.26803
+ __Block_byref_object_copy_.27789
+ __Block_byref_object_copy_.28761
+ __Block_byref_object_copy_.29798
+ __Block_byref_object_copy_.30152
+ __Block_byref_object_copy_.31188
+ __Block_byref_object_copy_.32124
+ __Block_byref_object_copy_.32516
+ __Block_byref_object_copy_.32708
+ __Block_byref_object_copy_.32877
+ __Block_byref_object_copy_.33625
+ __Block_byref_object_copy_.3548
+ __Block_byref_object_copy_.35780
+ __Block_byref_object_copy_.36020
+ __Block_byref_object_copy_.36156
+ __Block_byref_object_copy_.3621
+ __Block_byref_object_copy_.37100
+ __Block_byref_object_copy_.37275
+ __Block_byref_object_copy_.37981
+ __Block_byref_object_copy_.38252
+ __Block_byref_object_copy_.38889
+ __Block_byref_object_copy_.39071
+ __Block_byref_object_copy_.39384
+ __Block_byref_object_copy_.3974
+ __Block_byref_object_copy_.40239
+ __Block_byref_object_copy_.40829
+ __Block_byref_object_copy_.4291
+ __Block_byref_object_copy_.4465
+ __Block_byref_object_copy_.4499
+ __Block_byref_object_copy_.5393
+ __Block_byref_object_copy_.5548
+ __Block_byref_object_copy_.5639
+ __Block_byref_object_copy_.6394
+ __Block_byref_object_copy_.6844
+ __Block_byref_object_copy_.6961
+ __Block_byref_object_copy_.7415
+ __Block_byref_object_copy_.9642
+ __Block_byref_object_copy_.9752
+ __Block_byref_object_dispose_.10614
+ __Block_byref_object_dispose_.10817
+ __Block_byref_object_dispose_.10948
+ __Block_byref_object_dispose_.1168
+ __Block_byref_object_dispose_.12424
+ __Block_byref_object_dispose_.13749
+ __Block_byref_object_dispose_.14300
+ __Block_byref_object_dispose_.14526
+ __Block_byref_object_dispose_.14794
+ __Block_byref_object_dispose_.15214
+ __Block_byref_object_dispose_.16377
+ __Block_byref_object_dispose_.16886
+ __Block_byref_object_dispose_.17117
+ __Block_byref_object_dispose_.17467
+ __Block_byref_object_dispose_.18934
+ __Block_byref_object_dispose_.19298
+ __Block_byref_object_dispose_.19509
+ __Block_byref_object_dispose_.20529
+ __Block_byref_object_dispose_.21450
+ __Block_byref_object_dispose_.22243
+ __Block_byref_object_dispose_.22858
+ __Block_byref_object_dispose_.22968
+ __Block_byref_object_dispose_.25383
+ __Block_byref_object_dispose_.25838
+ __Block_byref_object_dispose_.2615
+ __Block_byref_object_dispose_.26440
+ __Block_byref_object_dispose_.26804
+ __Block_byref_object_dispose_.27790
+ __Block_byref_object_dispose_.28762
+ __Block_byref_object_dispose_.29799
+ __Block_byref_object_dispose_.30153
+ __Block_byref_object_dispose_.31189
+ __Block_byref_object_dispose_.32125
+ __Block_byref_object_dispose_.32517
+ __Block_byref_object_dispose_.32709
+ __Block_byref_object_dispose_.32878
+ __Block_byref_object_dispose_.33626
+ __Block_byref_object_dispose_.3549
+ __Block_byref_object_dispose_.35781
+ __Block_byref_object_dispose_.36021
+ __Block_byref_object_dispose_.36157
+ __Block_byref_object_dispose_.3622
+ __Block_byref_object_dispose_.37101
+ __Block_byref_object_dispose_.37276
+ __Block_byref_object_dispose_.37982
+ __Block_byref_object_dispose_.38253
+ __Block_byref_object_dispose_.38890
+ __Block_byref_object_dispose_.39072
+ __Block_byref_object_dispose_.39385
+ __Block_byref_object_dispose_.3975
+ __Block_byref_object_dispose_.40240
+ __Block_byref_object_dispose_.40830
+ __Block_byref_object_dispose_.4292
+ __Block_byref_object_dispose_.4466
+ __Block_byref_object_dispose_.4500
+ __Block_byref_object_dispose_.5394
+ __Block_byref_object_dispose_.5549
+ __Block_byref_object_dispose_.5640
+ __Block_byref_object_dispose_.6395
+ __Block_byref_object_dispose_.6845
+ __Block_byref_object_dispose_.6962
+ __Block_byref_object_dispose_.7416
+ __Block_byref_object_dispose_.9643
+ __Block_byref_object_dispose_.9753
+ __ICCloudClientMigrateAllowMatchOnCellularToAllowAutoDownloadOnCellular_block_invoke.635
+ __MusicLibraryLibraryCore_block_invoke.22283
+ __MusicLibraryLibraryCore_block_invoke.31833
+ ___100-[ICCloudClient importSubscriptionAlbumArtworkForPersistentID:artworkVariantType:completionHandler:]_block_invoke
+ ___103-[ICCloudClient importPurchaseHistoryAlbumArtworkForPersistentID:artworkVariantType:completionHandler:]_block_invoke
+ ___104-[ICCloudClient importSubscriptionContainerArtworkForPersistentID:artworkVariantType:completionHandler:]_block_invoke
+ ___62-[ICCloudClient deprioritizeCloudAlbumArtworkForPersistentID:]_block_invoke
+ ___64-[ICCloudClient reconcileAvailabilityForItemSagaIDs:completion:]_block_invoke
+ ___64-[ICCloudClient reconcileAvailabilityForItemSagaIDs:completion:]_block_invoke_2
+ ___69-[ICCloudClient deprioritizeSubscriptionAlbumArtworkForPersistentID:]_block_invoke
+ ___72-[ICCloudClient deprioritizePurchaseHistoryAlbumArtworkForPersistentID:]_block_invoke
+ ___76-[ICCloudClient loadArtworkInfoForCloudAlbumPersistentID:completionHandler:]_block_invoke
+ ___76-[ICCloudClient loadArtworkInfoForCloudAlbumPersistentID:completionHandler:]_block_invoke_2
+ ___83-[ICCloudClient loadArtworkInfoForSubscriptionAlbumPersistentID:completionHandler:]_block_invoke
+ ___83-[ICCloudClient loadArtworkInfoForSubscriptionAlbumPersistentID:completionHandler:]_block_invoke_2
+ ___86-[ICCloudClient loadArtworkInfoForPurchaseHistoryAlbumPersistentID:completionHandler:]_block_invoke
+ ___86-[ICCloudClient loadArtworkInfoForPurchaseHistoryAlbumPersistentID:completionHandler:]_block_invoke_2
+ ___93-[ICCloudClient importCloudAlbumArtworkForPersistentID:artworkVariantType:completionHandler:]_block_invoke
+ ___block_descriptor_40_e8_32bs_e34_v24?0"NSError"8"NSDictionary"16l
+ __block_literal_global.10147
+ __block_literal_global.11578
+ __block_literal_global.11993
+ __block_literal_global.12.15258
+ __block_literal_global.12.25175
+ __block_literal_global.12.26453
+ __block_literal_global.12555
+ __block_literal_global.13.39395
+ __block_literal_global.13179
+ __block_literal_global.13221
+ __block_literal_global.13787
+ __block_literal_global.14.26451
+ __block_literal_global.14980
+ __block_literal_global.1513
+ __block_literal_global.15274
+ __block_literal_global.16806
+ __block_literal_global.17524
+ __block_literal_global.17986
+ __block_literal_global.18.26449
+ __block_literal_global.18.35854
+ __block_literal_global.18357
+ __block_literal_global.18754
+ __block_literal_global.18987
+ __block_literal_global.19201
+ __block_literal_global.20384
+ __block_literal_global.22.26444
+ __block_literal_global.22079
+ __block_literal_global.22306
+ __block_literal_global.224
+ __block_literal_global.22761
+ __block_literal_global.22872
+ __block_literal_global.229
+ __block_literal_global.232
+ __block_literal_global.234
+ __block_literal_global.2358
+ __block_literal_global.237
+ __block_literal_global.239
+ __block_literal_global.242
+ __block_literal_global.243.25371
+ __block_literal_global.24415
+ __block_literal_global.2447
+ __block_literal_global.24541
+ __block_literal_global.25174
+ __block_literal_global.252
+ __block_literal_global.25367
+ __block_literal_global.25943
+ __block_literal_global.26095
+ __block_literal_global.26311
+ __block_literal_global.26459
+ __block_literal_global.270
+ __block_literal_global.2727
+ __block_literal_global.273
+ __block_literal_global.275
+ __block_literal_global.277
+ __block_literal_global.27827
+ __block_literal_global.279
+ __block_literal_global.281
+ __block_literal_global.28343
+ __block_literal_global.28590
+ __block_literal_global.29170
+ __block_literal_global.2924
+ __block_literal_global.29518
+ __block_literal_global.29815
+ __block_literal_global.29965
+ __block_literal_global.3.17993
+ __block_literal_global.30972
+ __block_literal_global.31494
+ __block_literal_global.31594
+ __block_literal_global.32008
+ __block_literal_global.3222
+ __block_literal_global.32601
+ __block_literal_global.33234
+ __block_literal_global.33664
+ __block_literal_global.34904
+ __block_literal_global.35411
+ __block_literal_global.35876
+ __block_literal_global.37041
+ __block_literal_global.3780
+ __block_literal_global.37995
+ __block_literal_global.38365
+ __block_literal_global.38461
+ __block_literal_global.38755
+ __block_literal_global.39212
+ __block_literal_global.39405
+ __block_literal_global.3993
+ __block_literal_global.40353
+ __block_literal_global.40493
+ __block_literal_global.40646
+ __block_literal_global.40834
+ __block_literal_global.41403
+ __block_literal_global.41634
+ __block_literal_global.41978
+ __block_literal_global.4265
+ __block_literal_global.4517
+ __block_literal_global.4581
+ __block_literal_global.4699
+ __block_literal_global.47.31634
+ __block_literal_global.58.31643
+ __block_literal_global.5807
+ __block_literal_global.6.26457
+ __block_literal_global.6280
+ __block_literal_global.7036
+ __block_literal_global.7133
+ __block_literal_global.73.22738
+ __block_literal_global.7434
+ __block_literal_global.7631
+ __block_literal_global.8.2439
+ __block_literal_global.8.26455
+ __block_literal_global.8357
+ __block_literal_global.8428
+ __block_literal_global.9346
+ __block_literal_global.96.29469
+ __getML3MusicLibraryClass_block_invoke.22281
+ _objc_msgSend$deprioritizeCloudAlbumArtworkForPersistentID:configuration:
+ _objc_msgSend$deprioritizePurchaseHistoryAlbumArtworkForPersistentID:configuration:
+ _objc_msgSend$deprioritizeSubscriptionAlbumArtworkForPersistentID:configuration:
+ _objc_msgSend$importCloudAlbumArtworkForPersistentID:artworkVariantType:configuration:completion:
+ _objc_msgSend$importPurchaseHistoryAlbumArtworkForPersistentID:artworkVariantType:configuration:completion:
+ _objc_msgSend$importSubscriptionAlbumArtworkForPersistentID:artworkVariantType:configuration:completion:
+ _objc_msgSend$importSubscriptionContainerArtworkForPersistentID:artworkVariantType:completionHandler:
+ _objc_msgSend$importSubscriptionContainerArtworkForPersistentID:artworkVariantType:configuration:completion:
+ _objc_msgSend$loadArtworkInfoForCloudAlbumPersistentID:configuration:completion:
+ _objc_msgSend$loadArtworkInfoForPurchaseHistoryAlbumPersistentID:configuration:completion:
+ _objc_msgSend$loadArtworkInfoForSubscriptionAlbumPersistentID:configuration:completion:
+ _objc_msgSend$reconcileAvailabilityForItemSagaIDs:configuration:completion:
+ _objc_msgSend$thermalLevelOverride
+ _supportedInterfaceForXPCConnection._supportedInterfaceForXPCConnection.25354
+ _supportedInterfaceForXPCConnection.onceToken.25353
+ audit_stringMusicLibrary.22298
+ audit_stringMusicLibrary.31836
+ getML3MusicLibraryClass.22279
+ getML3MusicLibraryClass.softClass.22280
+ shared.onceToken.38754
+ sharedCache.sOnceToken.29964
+ sharedCache.sSharedCache.29966
+ sharedController.sOnceToken.35875
+ sharedController.sOnceToken.39404
+ sharedController.sSharedController.35877
+ sharedController.sSharedController.39406
+ sharedManager.sOnceToken.19200
+ sharedManager.sOnceToken.28342
+ sharedManager.sOnceToken.2923
+ sharedManager.sSharedManager.19202
+ sharedManager.sSharedManager.28344
+ sharedManager.sSharedManager.2925
+ sharedMonitor.sOnceToken.18356
+ sharedMonitor.sOnceToken.40352
+ sharedMonitor.sSharedMonitor.18358
+ sharedMonitor.sSharedMonitor.40354
+ sharedProvider.sOnceToken.40645
+ sharedProvider.sSharedProvider.40647
- GCC_except_table1329
- GCC_except_table1497
- GCC_except_table1510
- GCC_except_table1763
- GCC_except_table1946
- GCC_except_table1977
- GCC_except_table1992
- GCC_except_table2040
- GCC_except_table2152
- GCC_except_table2168
- GCC_except_table2217
- GCC_except_table2219
- GCC_except_table2225
- GCC_except_table2232
- GCC_except_table2260
- GCC_except_table2275
- GCC_except_table2280
- GCC_except_table2282
- GCC_except_table2287
- GCC_except_table2290
- GCC_except_table2303
- GCC_except_table2399
- GCC_except_table2441
- GCC_except_table2472
- GCC_except_table2474
- GCC_except_table2476
- GCC_except_table2478
- GCC_except_table2828
- GCC_except_table2880
- GCC_except_table3043
- GCC_except_table3060
- GCC_except_table3072
- GCC_except_table3095
- GCC_except_table3105
- GCC_except_table3204
- GCC_except_table3472
- GCC_except_table3478
- GCC_except_table3481
- GCC_except_table3496
- GCC_except_table3507
- GCC_except_table3526
- GCC_except_table3566
- GCC_except_table3582
- GCC_except_table3695
- GCC_except_table3855
- GCC_except_table4022
- GCC_except_table4065
- GCC_except_table4163
- GCC_except_table4171
- GCC_except_table4173
- GCC_except_table4175
- GCC_except_table4177
- GCC_except_table4179
- GCC_except_table4183
- GCC_except_table4190
- GCC_except_table4194
- GCC_except_table4392
- GCC_except_table4445
- GCC_except_table4449
- GCC_except_table4452
- GCC_except_table4457
- GCC_except_table4521
- GCC_except_table4563
- GCC_except_table4567
- GCC_except_table4569
- GCC_except_table4636
- GCC_except_table4713
- GCC_except_table4875
- GCC_except_table4943
- GCC_except_table5024
- GCC_except_table5186
- GCC_except_table5443
- GCC_except_table5538
- GCC_except_table5585
- GCC_except_table5609
- GCC_except_table5650
- GCC_except_table5651
- GCC_except_table5726
- GCC_except_table5744
- GCC_except_table6004
- GCC_except_table6011
- GCC_except_table6019
- GCC_except_table6030
- GCC_except_table6032
- GCC_except_table6033
- GCC_except_table6034
- GCC_except_table6035
- GCC_except_table6045
- GCC_except_table6050
- GCC_except_table6061
- GCC_except_table6077
- GCC_except_table6079
- GCC_except_table6085
- GCC_except_table6094
- GCC_except_table6103
- GCC_except_table6137
- GCC_except_table6179
- GCC_except_table6186
- GCC_except_table6187
- GCC_except_table6247
- GCC_except_table6250
- GCC_except_table6270
- GCC_except_table6293
- GCC_except_table6298
- GCC_except_table6304
- GCC_except_table6307
- GCC_except_table6310
- GCC_except_table6313
- GCC_except_table6316
- GCC_except_table6319
- GCC_except_table6322
- GCC_except_table6325
- GCC_except_table6328
- GCC_except_table6331
- GCC_except_table6435
- GCC_except_table6646
- GCC_except_table6653
- GCC_except_table6827
- GCC_except_table6831
- GCC_except_table6833
- GCC_except_table6860
- GCC_except_table6906
- GCC_except_table7088
- GCC_except_table7221
- GCC_except_table7365
- GCC_except_table7378
- GCC_except_table7401
- GCC_except_table7414
- GCC_except_table7458
- GCC_except_table7459
- GCC_except_table7460
- GCC_except_table7461
- GCC_except_table7462
- GCC_except_table7503
- GCC_except_table7521
- GCC_except_table7573
- GCC_except_table7576
- GCC_except_table7587
- GCC_except_table7596
- GCC_except_table7643
- GCC_except_table7662
- GCC_except_table7695
- GCC_except_table7761
- GCC_except_table8179
- GCC_except_table8183
- GCC_except_table8187
- GCC_except_table8209
- GCC_except_table8215
- GCC_except_table8228
- GCC_except_table8233
- GCC_except_table8268
- GCC_except_table8338
- GCC_except_table8383
- GCC_except_table8432
- GCC_except_table8460
- GCC_except_table8465
- GCC_except_table8467
- GCC_except_table8469
- GCC_except_table8501
- GCC_except_table8644
- GCC_except_table8652
- GCC_except_table8657
- GCC_except_table8672
- GCC_except_table8680
- GCC_except_table8724
- GCC_except_table8759
- GCC_except_table8874
- GCC_except_table8878
- GCC_except_table8880
- GCC_except_table8917
- GCC_except_table8920
- GCC_except_table8927
- GCC_except_table8930
- GCC_except_table9139
- GCC_except_table9145
- GCC_except_table9185
- GCC_except_table9283
- GCC_except_table9288
- MSVFastHexStringFromBytes.hexCharacters.42159
- MusicLibraryLibraryCore.frameworkLibrary.22270
- MusicLibraryLibraryCore.frameworkLibrary.31821
- _MSV_XXH_XXH32_update.11805
- _MSV_XXH_XXH32_update.17712
- _MSV_XXH_XXH32_update.17830
- _MSV_XXH_XXH32_update.20670
- _MSV_XXH_XXH32_update.31759
- _MSV_XXH_XXH32_update.42149
- _MSV_XXH_XXH64_digest.17837
- _MSV_XXH_XXH64_digest.31765
- _MSV_XXH_XXH64_update.11806
- _MSV_XXH_XXH64_update.17713
- _MSV_XXH_XXH64_update.17831
- _MSV_XXH_XXH64_update.20671
- _MSV_XXH_XXH64_update.31760
- _MSV_XXH_XXH64_update.42150
- __42-[ICCloudClient setPreferredVideoQuality:]_block_invoke.208
- __42-[ICCloudClient uploadCloudItemProperties]_block_invoke.223
- __45-[ICCloudClient setItemProperties:forSagaID:]_block_invoke.218
- __46-[ICCloudClient uploadCloudPlaylistProperties]_block_invoke.228
- __56-[ICCloudClient setItemProperties:forPurchaseHistoryID:]_block_invoke.213
- __57-[ICCloudClient loadUpdateProgressWithCompletionHandler:]_block_invoke.191
- __57-[ICCloudClient loadUpdateProgressWithCompletionHandler:]_block_invoke.192
- __60-[ICCloudClient loadBooksForStoreIDs:withCompletionHandler:]_block_invoke.239
- __60-[ICCloudClient loadBooksForStoreIDs:withCompletionHandler:]_block_invoke.240
- __60-[ICCloudClient loadGeniusItemsForSagaID:completionHandler:]_block_invoke.180
- __60-[ICCloudClient loadGeniusItemsForSagaID:completionHandler:]_block_invoke.181
- __61-[ICCloudClient loadArtworkInfoForSagaIDs:completionHandler:]_block_invoke.168
- __61-[ICCloudClient loadArtworkInfoForSagaIDs:completionHandler:]_block_invoke.169
- __61-[ICCloudClient loadIsUpdateInProgressWithCompletionHandler:]_block_invoke.185
- __61-[ICCloudClient loadSagaUpdateProgressWithCompletionHandler:]_block_invoke.200
- __61-[ICCloudClient loadSagaUpdateProgressWithCompletionHandler:]_block_invoke.201
- __64-[ICCloudClient loadJaliscoUpdateProgressWithCompletionHandler:]_block_invoke.202
- __64-[ICCloudClient loadJaliscoUpdateProgressWithCompletionHandler:]_block_invoke.203
- __64-[ICCloudClient loadScreenshotInfoForSagaIDs:completionHandler:]_block_invoke.172
- __64-[ICCloudClient loadScreenshotInfoForSagaIDs:completionHandler:]_block_invoke.173
- __64-[ICCloudClientCloudService _xpcConnectionWithListenerEndpoint:]_block_invoke.187
- __64-[ICCloudClientCloudService _xpcConnectionWithListenerEndpoint:]_block_invoke.188
- __64-[ICCloudClientCloudService _xpcConnectionWithListenerEndpoint:]_block_invoke.189
- __65-[ICCloudClient loadIsSagaUpdateInProgressWithCompletionHandler:]_block_invoke.198
- __68-[ICCloudClient loadIsJaliscoUpdateInProgressWithCompletionHandler:]_block_invoke.199
- __70-[ICCloudClient loadArtworkInfoForContainerSagaIDs:completionHandler:]_block_invoke.170
- __70-[ICCloudClient loadArtworkInfoForContainerSagaIDs:completionHandler:]_block_invoke.171
- __72-[ICCloudClient loadArtworkInfoForPurchaseHistoryIDs:completionHandler:]_block_invoke.161
- __72-[ICCloudClient loadArtworkInfoForPurchaseHistoryIDs:completionHandler:]_block_invoke.162
- __75-[ICCloudClient loadScreenshotInfoForPurchaseHistoryIDs:completionHandler:]_block_invoke.166
- __75-[ICCloudClient loadScreenshotInfoForPurchaseHistoryIDs:completionHandler:]_block_invoke.167
- __75-[ICCloudClient setAlbumProperties:forAlbumPersistentID:completionHandler:]_block_invoke.231
- __75-[ICCloudClient setAlbumProperties:forAlbumPersistentID:completionHandler:]_block_invoke.232
- __81-[ICCloudClient setAlbumEntityProperties:forAlbumPersistentID:completionHandler:]_block_invoke.233
- __81-[ICCloudClient setAlbumEntityProperties:forAlbumPersistentID:completionHandler:]_block_invoke.234
- __82-[ICCloudClient loadScreenshotInfoForSubscriptionPersistentIDs:completionHandler:]_block_invoke.176
- __82-[ICCloudClient loadScreenshotInfoForSubscriptionPersistentIDs:completionHandler:]_block_invoke.177
- __83-[ICCloudClient loadArtworkInfoForSubscriptionItemPersistentIDs:completionHandler:]_block_invoke.174
- __83-[ICCloudClient loadArtworkInfoForSubscriptionItemPersistentIDs:completionHandler:]_block_invoke.175
- __85-[ICCloudClient importSubscriptionContainerArtworkForPersistentID:completionHandler:]_block_invoke.153
- __87-[ICCloudClient setAlbumArtistProperties:forAlbumArtistPersistentID:completionHandler:]_block_invoke.235
- __87-[ICCloudClient setAlbumArtistProperties:forAlbumArtistPersistentID:completionHandler:]_block_invoke.236
- __88-[ICCloudClient loadArtworkInfoForSubscriptionContainerPersistentIDs:completionHandler:]_block_invoke.178
- __88-[ICCloudClient loadArtworkInfoForSubscriptionContainerPersistentIDs:completionHandler:]_block_invoke.179
- __97-[ICCloudClient handleAutomaticDownloadPreferenceChangedForMediaKindMusic:withCompletionHandler:]_block_invoke.245
- __Block_byref_object_copy_.10579
- __Block_byref_object_copy_.10782
- __Block_byref_object_copy_.10913
- __Block_byref_object_copy_.1151
- __Block_byref_object_copy_.12389
- __Block_byref_object_copy_.13727
- __Block_byref_object_copy_.14278
- __Block_byref_object_copy_.14504
- __Block_byref_object_copy_.14772
- __Block_byref_object_copy_.15187
- __Block_byref_object_copy_.16350
- __Block_byref_object_copy_.16860
- __Block_byref_object_copy_.17091
- __Block_byref_object_copy_.17441
- __Block_byref_object_copy_.18909
- __Block_byref_object_copy_.19273
- __Block_byref_object_copy_.19484
- __Block_byref_object_copy_.20499
- __Block_byref_object_copy_.21437
- __Block_byref_object_copy_.22230
- __Block_byref_object_copy_.22845
- __Block_byref_object_copy_.22955
- __Block_byref_object_copy_.25373
- __Block_byref_object_copy_.25831
- __Block_byref_object_copy_.2598
- __Block_byref_object_copy_.26433
- __Block_byref_object_copy_.26797
- __Block_byref_object_copy_.27778
- __Block_byref_object_copy_.28750
- __Block_byref_object_copy_.29788
- __Block_byref_object_copy_.30142
- __Block_byref_object_copy_.31178
- __Block_byref_object_copy_.32113
- __Block_byref_object_copy_.32505
- __Block_byref_object_copy_.32697
- __Block_byref_object_copy_.32866
- __Block_byref_object_copy_.33612
- __Block_byref_object_copy_.3541
- __Block_byref_object_copy_.35769
- __Block_byref_object_copy_.36009
- __Block_byref_object_copy_.3614
- __Block_byref_object_copy_.36145
- __Block_byref_object_copy_.37087
- __Block_byref_object_copy_.37262
- __Block_byref_object_copy_.37968
- __Block_byref_object_copy_.38238
- __Block_byref_object_copy_.38875
- __Block_byref_object_copy_.39057
- __Block_byref_object_copy_.39370
- __Block_byref_object_copy_.3968
- __Block_byref_object_copy_.40224
- __Block_byref_object_copy_.40814
- __Block_byref_object_copy_.4261
- __Block_byref_object_copy_.4439
- __Block_byref_object_copy_.4473
- __Block_byref_object_copy_.5366
- __Block_byref_object_copy_.5521
- __Block_byref_object_copy_.5610
- __Block_byref_object_copy_.6364
- __Block_byref_object_copy_.6814
- __Block_byref_object_copy_.6932
- __Block_byref_object_copy_.7386
- __Block_byref_object_copy_.9612
- __Block_byref_object_copy_.9722
- __Block_byref_object_dispose_.10580
- __Block_byref_object_dispose_.10783
- __Block_byref_object_dispose_.10914
- __Block_byref_object_dispose_.1152
- __Block_byref_object_dispose_.12390
- __Block_byref_object_dispose_.13728
- __Block_byref_object_dispose_.14279
- __Block_byref_object_dispose_.14505
- __Block_byref_object_dispose_.14773
- __Block_byref_object_dispose_.15188
- __Block_byref_object_dispose_.16351
- __Block_byref_object_dispose_.16861
- __Block_byref_object_dispose_.17092
- __Block_byref_object_dispose_.17442
- __Block_byref_object_dispose_.18910
- __Block_byref_object_dispose_.19274
- __Block_byref_object_dispose_.19485
- __Block_byref_object_dispose_.20500
- __Block_byref_object_dispose_.21438
- __Block_byref_object_dispose_.22231
- __Block_byref_object_dispose_.22846
- __Block_byref_object_dispose_.22956
- __Block_byref_object_dispose_.25374
- __Block_byref_object_dispose_.25832
- __Block_byref_object_dispose_.2599
- __Block_byref_object_dispose_.26434
- __Block_byref_object_dispose_.26798
- __Block_byref_object_dispose_.27779
- __Block_byref_object_dispose_.28751
- __Block_byref_object_dispose_.29789
- __Block_byref_object_dispose_.30143
- __Block_byref_object_dispose_.31179
- __Block_byref_object_dispose_.32114
- __Block_byref_object_dispose_.32506
- __Block_byref_object_dispose_.32698
- __Block_byref_object_dispose_.32867
- __Block_byref_object_dispose_.33613
- __Block_byref_object_dispose_.3542
- __Block_byref_object_dispose_.35770
- __Block_byref_object_dispose_.36010
- __Block_byref_object_dispose_.36146
- __Block_byref_object_dispose_.3615
- __Block_byref_object_dispose_.37088
- __Block_byref_object_dispose_.37263
- __Block_byref_object_dispose_.37969
- __Block_byref_object_dispose_.38239
- __Block_byref_object_dispose_.38876
- __Block_byref_object_dispose_.39058
- __Block_byref_object_dispose_.39371
- __Block_byref_object_dispose_.3969
- __Block_byref_object_dispose_.40225
- __Block_byref_object_dispose_.40815
- __Block_byref_object_dispose_.4262
- __Block_byref_object_dispose_.4440
- __Block_byref_object_dispose_.4474
- __Block_byref_object_dispose_.5367
- __Block_byref_object_dispose_.5522
- __Block_byref_object_dispose_.5611
- __Block_byref_object_dispose_.6365
- __Block_byref_object_dispose_.6815
- __Block_byref_object_dispose_.6933
- __Block_byref_object_dispose_.7387
- __Block_byref_object_dispose_.9613
- __Block_byref_object_dispose_.9723
- __ICCloudClientMigrateAllowMatchOnCellularToAllowAutoDownloadOnCellular_block_invoke.610
- __MusicLibraryLibraryCore_block_invoke.22271
- __MusicLibraryLibraryCore_block_invoke.31822
- ___85-[ICCloudClient importSubscriptionContainerArtworkForPersistentID:completionHandler:]_block_invoke
- __block_literal_global.10117
- __block_literal_global.11544
- __block_literal_global.11959
- __block_literal_global.12.15232
- __block_literal_global.12.25163
- __block_literal_global.12.26447
- __block_literal_global.12528
- __block_literal_global.13.39381
- __block_literal_global.13152
- __block_literal_global.13194
- __block_literal_global.13766
- __block_literal_global.14.26445
- __block_literal_global.14954
- __block_literal_global.1497
- __block_literal_global.15248
- __block_literal_global.16781
- __block_literal_global.17499
- __block_literal_global.17962
- __block_literal_global.18.26443
- __block_literal_global.18.35843
- __block_literal_global.18333
- __block_literal_global.18730
- __block_literal_global.18963
- __block_literal_global.19177
- __block_literal_global.20361
- __block_literal_global.210
- __block_literal_global.212
- __block_literal_global.215
- __block_literal_global.217
- __block_literal_global.22.26438
- __block_literal_global.220
- __block_literal_global.22067
- __block_literal_global.22294
- __block_literal_global.225
- __block_literal_global.22749
- __block_literal_global.22860
- __block_literal_global.230.41411
- __block_literal_global.2343
- __block_literal_global.238
- __block_literal_global.243.25362
- __block_literal_global.2431
- __block_literal_global.24403
- __block_literal_global.24529
- __block_literal_global.25162
- __block_literal_global.25358
- __block_literal_global.256
- __block_literal_global.259
- __block_literal_global.25937
- __block_literal_global.26089
- __block_literal_global.261
- __block_literal_global.263
- __block_literal_global.26305
- __block_literal_global.26453
- __block_literal_global.265
- __block_literal_global.267
- __block_literal_global.2711
- __block_literal_global.27817
- __block_literal_global.28332
- __block_literal_global.28579
- __block_literal_global.2913
- __block_literal_global.29160
- __block_literal_global.29508
- __block_literal_global.29805
- __block_literal_global.29955
- __block_literal_global.3.17969
- __block_literal_global.30962
- __block_literal_global.31483
- __block_literal_global.31583
- __block_literal_global.31997
- __block_literal_global.3215
- __block_literal_global.32590
- __block_literal_global.33221
- __block_literal_global.33651
- __block_literal_global.34893
- __block_literal_global.35400
- __block_literal_global.35865
- __block_literal_global.37028
- __block_literal_global.3774
- __block_literal_global.37982
- __block_literal_global.38351
- __block_literal_global.38447
- __block_literal_global.38741
- __block_literal_global.39198
- __block_literal_global.39391
- __block_literal_global.3987
- __block_literal_global.40338
- __block_literal_global.40478
- __block_literal_global.40631
- __block_literal_global.40819
- __block_literal_global.41410
- __block_literal_global.41641
- __block_literal_global.41985
- __block_literal_global.4236
- __block_literal_global.4491
- __block_literal_global.4555
- __block_literal_global.4673
- __block_literal_global.47.31623
- __block_literal_global.5777
- __block_literal_global.58.31632
- __block_literal_global.6.26451
- __block_literal_global.6250
- __block_literal_global.7007
- __block_literal_global.7104
- __block_literal_global.73.22726
- __block_literal_global.7405
- __block_literal_global.7603
- __block_literal_global.8.2423
- __block_literal_global.8.26449
- __block_literal_global.8327
- __block_literal_global.8398
- __block_literal_global.9316
- __block_literal_global.96.29459
- __getML3MusicLibraryClass_block_invoke.22269
- _objc_msgSend$importSubscriptionContainerArtworkForPersistentID:configuration:completion:
- _supportedInterfaceForXPCConnection._supportedInterfaceForXPCConnection.25345
- _supportedInterfaceForXPCConnection.onceToken.25344
- audit_stringMusicLibrary.22286
- audit_stringMusicLibrary.31825
- getML3MusicLibraryClass.22267
- getML3MusicLibraryClass.softClass.22268
- shared.onceToken.38740
- sharedCache.sOnceToken.29954
- sharedCache.sSharedCache.29956
- sharedController.sOnceToken.35864
- sharedController.sOnceToken.39390
- sharedController.sSharedController.35866
- sharedController.sSharedController.39392
- sharedManager.sOnceToken.19176
- sharedManager.sOnceToken.28331
- sharedManager.sOnceToken.2912
- sharedManager.sSharedManager.19178
- sharedManager.sSharedManager.28333
- sharedManager.sSharedManager.2914
- sharedMonitor.sOnceToken.18332
- sharedMonitor.sOnceToken.40337
- sharedMonitor.sSharedMonitor.18334
- sharedMonitor.sSharedMonitor.40339
- sharedProvider.sOnceToken.40630
- sharedProvider.sSharedProvider.40632

```

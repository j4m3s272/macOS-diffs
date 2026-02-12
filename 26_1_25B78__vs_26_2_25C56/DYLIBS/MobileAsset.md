## MobileAsset

> `/System/Library/PrivateFrameworks/MobileAsset.framework/Versions/A/MobileAsset`

```diff

-1837.41.1.0.0
-  __TEXT.__text: 0x92370
-  __TEXT.__auth_stubs: 0x7a0
+1837.60.34.0.0
+  __TEXT.__text: 0x92470
+  __TEXT.__auth_stubs: 0x7b0
   __TEXT.__objc_methlist: 0x68ec
-  __TEXT.__const: 0x288
-  __TEXT.__cstring: 0x11880
-  __TEXT.__oslogstring: 0xa530
+  __TEXT.__const: 0x298
+  __TEXT.__cstring: 0x118a1
+  __TEXT.__oslogstring: 0xa59a
   __TEXT.__gcc_except_tab: 0x13d0
   __TEXT.__unwind_info: 0x1bf0
   __TEXT.__objc_classname: 0x8ad

   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x228
   __DATA_CONST.__objc_arraydata: 0x2f8
-  __AUTH_CONST.__auth_got: 0x3e0
+  __AUTH_CONST.__auth_got: 0x3e8
   __AUTH_CONST.__const: 0x1d90
   __AUTH_CONST.__cfstring: 0xe500
   __AUTH_CONST.__objc_const: 0xa3e0

   __AUTH.__objc_data: 0x9b0
   __DATA.__objc_ivar: 0x8d4
   __DATA.__data: 0x358
-  __DATA.__bss: 0x130
+  __DATA.__bss: 0x138
   __DATA_DIRTY.__objc_data: 0xdc0
   __DATA_DIRTY.__data: 0x10
   __DATA_DIRTY.__bss: 0x218

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: A0E445DB-E0C0-3D87-8A2D-1E77CCFBAF1D
-  Functions: 2944
-  Symbols:   5963
+  UUID: D25F6BAA-FF25-375F-9777-DB722FB62881
+  Functions: 2945
+  Symbols:   5966
   CStrings:  0
 
Symbols:
+ __101+[MAAutoAsset stageDownloadGroups:awaitingAllGroups:withStagingTimeout:reportingProgress:completion:]_block_invoke.1012
+ __113-[MAAutoAssetSet _alterEntriesRepresentingAtomic:toBeComprisedOfEntries:withNeedPolicy:isSynchronous:completion:]_block_invoke.445
+ __113-[MAAutoAssetSet _alterEntriesRepresentingAtomic:toBeComprisedOfEntries:withNeedPolicy:isSynchronous:completion:]_block_invoke.467
+ __118-[MAAutoAssetSet _lockAtomic:forAtomicInstance:withNeedPolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.526
+ __119+[MAAutoAsset(SoftwareUpdateSuspendResume) _sendRequestIsSynchronous:fromOperation:messageName:requestInfo:completion:]_block_invoke.436
+ __120-[MAAutoAssetSet _shortTermLockAtomicHelper:forAtomicInstance:performContentValidation:isSynchronous:completionHandler:]_block_invoke.604
+ __121-[MAAutoAssetSet checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:completion:]_block_invoke.483
+ __121-[MAAutoAssetSet checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:completion:]_block_invoke_2.484
+ __133+[MAAutoAssetSet endAtomicLocks:usingClientDomain:forClientName:forAssetSetIdentifier:ofAtomicInstance:removingLockCount:completion:]_block_invoke.729
+ __136-[MAAutoAssetSet _checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.514
+ __26-[MAAsset cancelDownload:]_block_invoke.1181
+ __26-[MAAsset purgeWithError:]_block_invoke.1176
+ __36+[MAAutoAsset stageCancelOperation:]_block_invoke.1040
+ __42-[MAXpcManager setClientConnectionHandler]_block_invoke.1142
+ __42-[MAXpcManager setClientConnectionHandler]_block_invoke.1143
+ __50-[MAPushNotificationController _serviceConnection]_block_invoke.1128
+ __60+[MAAsset startCatalogDownload:options:completionWithError:]_block_invoke.1165
+ __61+[MAAutoAsset stageDownloadAll:reportingProgress:completion:]_block_invoke.1031
+ __62+[MAAutoAsset stageDetermineAllAvailableForUpdate:completion:]_block_invoke.1003
+ __64+[MAAutoAsset determineIfAvailable:forAssetSelector:completion:]_block_invoke.853
+ __65+[MAAutoAsset stageDetermineGroupsAvailableForUpdate:completion:]_block_invoke.970
+ __65+[MAAutoAsset stageDetermineGroupsAvailableForUpdate:completion:]_block_invoke.974
+ __66-[MAAutoAssetControl _controlStatistics:isSynchronous:completion:]_block_invoke.414
+ __69-[MAAutoAssetSet _shortTermCurrentSetStatusIsSynchronous:completion:]_block_invoke.643
+ __77-[MASecureManifestStorage _storeManifest:manifestType:infoPlist:stage:error:]_block_invoke.1121
+ __78-[MAAutoAsset _interestInContent:withInterestPolicy:isSynchronous:completion:]_block_invoke.465
+ __80+[MAAutoAsset interestInContent:forAssetSelector:withInterestPolicy:completion:]_block_invoke.841
+ __84-[MAAutoAsset lockContent:withUsagePolicy:withTimeout:reportingProgress:completion:]_block_invoke.542
+ __84-[MAAutoAsset lockContent:withUsagePolicy:withTimeout:reportingProgress:completion:]_block_invoke_2.543
+ __84-[MAAutoAssetSet _shortTermEndAtomicLock:ofAtomicInstance:isSynchronous:completion:]_block_invoke.636
+ __94-[MAAutoAssetSetControl _autoAssetsOverview:limitedToSetIdentifiers:isSynchronous:completion:]_block_invoke.426
+ __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1134
+ __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1135
+ __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1137
+ __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1139
+ __99-[MAAutoAsset _lockContent:withUsagePolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.538
+ __Block_byref_object_copy_.1310
+ __Block_byref_object_copy_.753
+ __Block_byref_object_copy_.830
+ __Block_byref_object_dispose_.1311
+ __Block_byref_object_dispose_.754
+ __Block_byref_object_dispose_.831
+ __MABrainStartupTransaction.startupTransaction
+ ___MABrainStartupTransaction
+ ___MAensureExtension_block_invoke.1317
+ ___MAsendDownloadAsset_block_invoke.1214
+ ___MAsendPMVCancelDownload_block_invoke.1234
+ ___MAsendPMVCancelDownload_block_invoke.1240
+ ___MAsendPMVDownload_block_invoke.1220
+ __block_literal_global.1066
+ __block_literal_global.1068
+ __block_literal_global.1070
+ __block_literal_global.1073
+ __block_literal_global.1123
+ __block_literal_global.1127
+ __block_literal_global.1131
+ __block_literal_global.1133
+ __block_literal_global.1134
+ __block_literal_global.1172
+ __block_literal_global.1178
+ __block_literal_global.1188
+ __block_literal_global.1193
+ __block_literal_global.1217
+ __block_literal_global.1384
+ __block_literal_global.1386
+ __block_literal_global.1417
+ __block_literal_global.1435
+ __block_literal_global.2823
+ __block_literal_global.2825
+ __block_literal_global.2827
+ __block_literal_global.2829
+ __block_literal_global.452
+ __block_literal_global.483
+ __block_literal_global.489
+ __block_literal_global.491
+ __block_literal_global.567
+ __block_literal_global.695
+ __block_literal_global.729
+ __block_literal_global.735
+ __block_literal_global.737
+ __block_literal_global.855
+ __block_literal_global.857
+ __block_literal_global.859
+ _os_transaction_create
- __101+[MAAutoAsset stageDownloadGroups:awaitingAllGroups:withStagingTimeout:reportingProgress:completion:]_block_invoke.1003
- __113-[MAAutoAssetSet _alterEntriesRepresentingAtomic:toBeComprisedOfEntries:withNeedPolicy:isSynchronous:completion:]_block_invoke.436
- __113-[MAAutoAssetSet _alterEntriesRepresentingAtomic:toBeComprisedOfEntries:withNeedPolicy:isSynchronous:completion:]_block_invoke.458
- __118-[MAAutoAssetSet _lockAtomic:forAtomicInstance:withNeedPolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.517
- __119+[MAAutoAsset(SoftwareUpdateSuspendResume) _sendRequestIsSynchronous:fromOperation:messageName:requestInfo:completion:]_block_invoke.427
- __120-[MAAutoAssetSet _shortTermLockAtomicHelper:forAtomicInstance:performContentValidation:isSynchronous:completionHandler:]_block_invoke.595
- __121-[MAAutoAssetSet checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:completion:]_block_invoke.474
- __121-[MAAutoAssetSet checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:completion:]_block_invoke_2.475
- __133+[MAAutoAssetSet endAtomicLocks:usingClientDomain:forClientName:forAssetSetIdentifier:ofAtomicInstance:removingLockCount:completion:]_block_invoke.720
- __136-[MAAutoAssetSet _checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.505
- __26-[MAAsset cancelDownload:]_block_invoke.1172
- __26-[MAAsset purgeWithError:]_block_invoke.1167
- __36+[MAAutoAsset stageCancelOperation:]_block_invoke.1031
- __42-[MAXpcManager setClientConnectionHandler]_block_invoke.1133
- __42-[MAXpcManager setClientConnectionHandler]_block_invoke.1134
- __50-[MAPushNotificationController _serviceConnection]_block_invoke.1119
- __60+[MAAsset startCatalogDownload:options:completionWithError:]_block_invoke.1156
- __61+[MAAutoAsset stageDownloadAll:reportingProgress:completion:]_block_invoke.1022
- __62+[MAAutoAsset stageDetermineAllAvailableForUpdate:completion:]_block_invoke.994
- __64+[MAAutoAsset determineIfAvailable:forAssetSelector:completion:]_block_invoke.844
- __65+[MAAutoAsset stageDetermineGroupsAvailableForUpdate:completion:]_block_invoke.961
- __65+[MAAutoAsset stageDetermineGroupsAvailableForUpdate:completion:]_block_invoke.965
- __66-[MAAutoAssetControl _controlStatistics:isSynchronous:completion:]_block_invoke.405
- __69-[MAAutoAssetSet _shortTermCurrentSetStatusIsSynchronous:completion:]_block_invoke.634
- __77-[MASecureManifestStorage _storeManifest:manifestType:infoPlist:stage:error:]_block_invoke.1112
- __78-[MAAutoAsset _interestInContent:withInterestPolicy:isSynchronous:completion:]_block_invoke.456
- __80+[MAAutoAsset interestInContent:forAssetSelector:withInterestPolicy:completion:]_block_invoke.832
- __84-[MAAutoAsset lockContent:withUsagePolicy:withTimeout:reportingProgress:completion:]_block_invoke.533
- __84-[MAAutoAsset lockContent:withUsagePolicy:withTimeout:reportingProgress:completion:]_block_invoke_2.534
- __84-[MAAutoAssetSet _shortTermEndAtomicLock:ofAtomicInstance:isSynchronous:completion:]_block_invoke.627
- __94-[MAAutoAssetSetControl _autoAssetsOverview:limitedToSetIdentifiers:isSynchronous:completion:]_block_invoke.417
- __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1125
- __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1126
- __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1128
- __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1130
- __99-[MAAutoAsset _lockContent:withUsagePolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.529
- __Block_byref_object_copy_.1301
- __Block_byref_object_copy_.744
- __Block_byref_object_copy_.821
- __Block_byref_object_dispose_.1302
- __Block_byref_object_dispose_.745
- __Block_byref_object_dispose_.822
- ___MAensureExtension_block_invoke.1308
- ___MAsendDownloadAsset_block_invoke.1205
- ___MAsendPMVCancelDownload_block_invoke.1225
- ___MAsendPMVCancelDownload_block_invoke.1231
- ___MAsendPMVDownload_block_invoke.1211
- __block_literal_global.1057
- __block_literal_global.1059
- __block_literal_global.1061
- __block_literal_global.1064
- __block_literal_global.1114
- __block_literal_global.1118
- __block_literal_global.1122
- __block_literal_global.1124
- __block_literal_global.1125
- __block_literal_global.1163
- __block_literal_global.1169
- __block_literal_global.1179
- __block_literal_global.1184
- __block_literal_global.1208
- __block_literal_global.1375
- __block_literal_global.1377
- __block_literal_global.1408
- __block_literal_global.1426
- __block_literal_global.2814
- __block_literal_global.2816
- __block_literal_global.2818
- __block_literal_global.2820
- __block_literal_global.443
- __block_literal_global.474
- __block_literal_global.480
- __block_literal_global.482
- __block_literal_global.558
- __block_literal_global.686
- __block_literal_global.720
- __block_literal_global.726
- __block_literal_global.728
- __block_literal_global.841
- __block_literal_global.846
- __block_literal_global.848

```

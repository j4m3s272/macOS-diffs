## HomeKitMatter

> `/System/Library/PrivateFrameworks/HomeKitMatter.framework/Versions/A/HomeKitMatter`

```diff

-1349.1.3.4.1
-  __TEXT.__text: 0x15bf54
+1371.2.9.0.0
+  __TEXT.__text: 0x15dfd8
   __TEXT.__auth_stubs: 0x880
-  __TEXT.__objc_methlist: 0xa0f4
-  __TEXT.__const: 0x158
+  __TEXT.__objc_methlist: 0xa304
+  __TEXT.__const: 0x178
   __TEXT.__dlopen_cstrs: 0x58
-  __TEXT.__gcc_except_tab: 0x2c78
-  __TEXT.__cstring: 0x6737
-  __TEXT.__oslogstring: 0x26080
+  __TEXT.__gcc_except_tab: 0x2dd0
+  __TEXT.__cstring: 0x6801
+  __TEXT.__oslogstring: 0x263c8
   __TEXT.__ustring: 0x68
-  __TEXT.__unwind_info: 0x2de8
-  __TEXT.__objc_classname: 0x142b
-  __TEXT.__objc_methname: 0x24d0c
-  __TEXT.__objc_methtype: 0x3ae5
-  __TEXT.__objc_stubs: 0x15660
+  __TEXT.__unwind_info: 0x2e98
+  __TEXT.__objc_classname: 0x1440
+  __TEXT.__objc_methname: 0x253e6
+  __TEXT.__objc_methtype: 0x3b68
+  __TEXT.__objc_stubs: 0x15820
   __DATA_CONST.__got: 0x930
-  __DATA_CONST.__const: 0xbd0
-  __DATA_CONST.__objc_classlist: 0x410
+  __DATA_CONST.__const: 0xc10
+  __DATA_CONST.__objc_classlist: 0x418
   __DATA_CONST.__objc_catlist: 0x50
   __DATA_CONST.__objc_protolist: 0x128
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6920
+  __DATA_CONST.__objc_selrefs: 0x6a08
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x2d0
+  __DATA_CONST.__objc_superrefs: 0x2d8
   __DATA_CONST.__objc_arraydata: 0x248
   __AUTH_CONST.__auth_got: 0x450
-  __AUTH_CONST.__const: 0x5410
-  __AUTH_CONST.__cfstring: 0x69e0
-  __AUTH_CONST.__objc_const: 0xf100
-  __AUTH_CONST.__objc_intobj: 0x1710
+  __AUTH_CONST.__const: 0x5520
+  __AUTH_CONST.__cfstring: 0x6a20
+  __AUTH_CONST.__objc_const: 0xf4a0
+  __AUTH_CONST.__objc_intobj: 0x1740
   __AUTH_CONST.__objc_arrayobj: 0x180
   __AUTH_CONST.__objc_doubleobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH.__objc_data: 0x1d60
-  __DATA.__objc_ivar: 0xa8c
+  __DATA.__objc_ivar: 0xacc
   __DATA.__data: 0xde0
-  __DATA.__bss: 0x418
-  __DATA_DIRTY.__objc_data: 0xb40
-  __DATA_DIRTY.__bss: 0xc0
+  __DATA.__bss: 0x3f8
+  __DATA_DIRTY.__objc_data: 0xb90
+  __DATA_DIRTY.__bss: 0xe0
   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /System/Library/PrivateFrameworks/UARPKit.framework/Versions/A/UARPKit
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 3F337455-3CFE-3326-9E68-42A766727C23
-  Functions: 4230
-  Symbols:   10198
+  UUID: 986AC462-5A90-311D-900F-A672EA994BA4
+  Functions: 4288
+  Symbols:   10309
   CStrings:  0
 
Symbols:
+ +[HMMTRUARPAccessory fromUARPSupportedAccessory:]
+ -[HMMTRAccessoryServer _queueOpenPairingWindowWithPINForDuration:completionHandler:]
+ -[HMMTRAccessoryServer _retrieveRootEndpointPartsListWithDevice:completion:]
+ -[HMMTRAccessoryServer commissionCompletePending]
+ -[HMMTRAccessoryServer commissionMetricsReadyHandler]
+ -[HMMTRAccessoryServer rootEndpointPartsList]
+ -[HMMTRAccessoryServer setCommissionCompletePending:]
+ -[HMMTRAccessoryServer setCommissionMetricsReadyHandler:]
+ -[HMMTRAccessoryServer setRootEndpointPartsList:]
+ -[HMMTRAccessoryServer stopPairingWithError:metricsReadyHandler:]
+ -[HMMTRAccessoryServerBrowser _storageDidBecomeAvailable:]
+ -[HMMTRAccessoryServerBrowserDataSourceDefault makeMatterKeypair]
+ -[HMMTRDescriptorClusterManager endpointForClusterID:device:partsList:callbackQueue:completionHandler:]
+ -[HMMTRDescriptorClusterManager fetchHAPCategoryForCHIPDevice:nodeId:server:partsList:callbackQueue:completionHandler:]
+ -[HMMTRHAPService overriddenAsPrimary]
+ -[HMMTRHAPService serviceProperties]
+ -[HMMTRHAPService setOverriddenAsPrimary:]
+ -[HMMTRHAPService setPrimary]
+ -[HMMTRProtocolMap primaryHAPServiceAmongServices:]
+ -[HMMTRProtocolMap rawPlistOffsetForKey:]
+ -[HMMTRSystemCommissionerPairingManager _retrievePreferredThreadCredentialsOrCreateWithDataset:]
+ -[HMMTRSystemCommissionerPairingManager retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:]
+ -[HMMTRThreadRadioManager startThreadRadioForSystemCommissionerFabricUUID:completion:]
+ -[HMMTRUARPAccessory .cxx_destruct]
+ -[HMMTRUARPAccessory accessoryCategoryNumber]
+ -[HMMTRUARPAccessory accessoryInstallationGuideURL]
+ -[HMMTRUARPAccessory accessoryMarketingName]
+ -[HMMTRUARPAccessory accessoryProductLabel]
+ -[HMMTRUARPAccessory initWithProductNumber:vendorID:productID:vendorName:accessoryCategoryNumber:accessoryMarketingName:accessoryProductLabel:accessoryInstallationGuideURL:]
+ -[HMMTRUARPAccessory productID]
+ -[HMMTRUARPAccessory productNumber]
+ -[HMMTRUARPAccessory vendorID]
+ -[HMMTRUARPAccessory vendorName]
+ -[HMMTRVendorMetadataFileStore _handleCloudMetadataFetchFailure]
+ -[HMMTRVendorMetadataFileStore _handleCloudMetadataFetchSuccess]
+ -[HMMTRVendorMetadataFileStore attemptCloudMetadataFetch]
+ -[HMMTRVendorMetadataFileStore cancelCloudMetadataFetch]
+ -[HMMTRVendorMetadataFileStore fetchInProgress]
+ -[HMMTRVendorMetadataFileStore firstFailureTime]
+ -[HMMTRVendorMetadataFileStore retryCount]
+ -[HMMTRVendorMetadataFileStore retryIntervalOverride]
+ -[HMMTRVendorMetadataFileStore retryQueue]
+ -[HMMTRVendorMetadataFileStore retryTimer]
+ -[HMMTRVendorMetadataFileStore setFetchInProgress:]
+ -[HMMTRVendorMetadataFileStore setFirstFailureTime:]
+ -[HMMTRVendorMetadataFileStore setRetryCount:]
+ -[HMMTRVendorMetadataFileStore setRetryIntervalOverride:]
+ -[HMMTRVendorMetadataFileStore setRetryTimer:]
+ -[HMMTRVendorMetadataFileStore timerDidFire:]
+ GCC_except_table1012
+ GCC_except_table1018
+ GCC_except_table1020
+ GCC_except_table1126
+ GCC_except_table1194
+ GCC_except_table1240
+ GCC_except_table1248
+ GCC_except_table1299
+ GCC_except_table1307
+ GCC_except_table1344
+ GCC_except_table1381
+ GCC_except_table1410
+ GCC_except_table1609
+ GCC_except_table1652
+ GCC_except_table1811
+ GCC_except_table1831
+ GCC_except_table1832
+ GCC_except_table1833
+ GCC_except_table1834
+ GCC_except_table1835
+ GCC_except_table1838
+ GCC_except_table1841
+ GCC_except_table1842
+ GCC_except_table1843
+ GCC_except_table1844
+ GCC_except_table1845
+ GCC_except_table1846
+ GCC_except_table1847
+ GCC_except_table1906
+ GCC_except_table1914
+ GCC_except_table1997
+ GCC_except_table2111
+ GCC_except_table2113
+ GCC_except_table2143
+ GCC_except_table2153
+ GCC_except_table2155
+ GCC_except_table2206
+ GCC_except_table2255
+ GCC_except_table2323
+ GCC_except_table2575
+ GCC_except_table2579
+ GCC_except_table2633
+ GCC_except_table2666
+ GCC_except_table2709
+ GCC_except_table2711
+ GCC_except_table2736
+ GCC_except_table2737
+ GCC_except_table2738
+ GCC_except_table2759
+ GCC_except_table2760
+ GCC_except_table2761
+ GCC_except_table2762
+ GCC_except_table2763
+ GCC_except_table2765
+ GCC_except_table2766
+ GCC_except_table2778
+ GCC_except_table2780
+ GCC_except_table2799
+ GCC_except_table2814
+ GCC_except_table2820
+ GCC_except_table2833
+ GCC_except_table2836
+ GCC_except_table2840
+ GCC_except_table2857
+ GCC_except_table2860
+ GCC_except_table2864
+ GCC_except_table2866
+ GCC_except_table2885
+ GCC_except_table2891
+ GCC_except_table2896
+ GCC_except_table2908
+ GCC_except_table2961
+ GCC_except_table2962
+ GCC_except_table3332
+ GCC_except_table3333
+ GCC_except_table3334
+ GCC_except_table3338
+ GCC_except_table3344
+ GCC_except_table3347
+ GCC_except_table3361
+ GCC_except_table3377
+ GCC_except_table3442
+ GCC_except_table3443
+ GCC_except_table3469
+ GCC_except_table3470
+ GCC_except_table3483
+ GCC_except_table3510
+ GCC_except_table3514
+ GCC_except_table3523
+ GCC_except_table3542
+ GCC_except_table3545
+ GCC_except_table3586
+ GCC_except_table3590
+ GCC_except_table3608
+ GCC_except_table3610
+ GCC_except_table3631
+ GCC_except_table3697
+ GCC_except_table3744
+ GCC_except_table3788
+ GCC_except_table3792
+ GCC_except_table3807
+ GCC_except_table3808
+ GCC_except_table3809
+ GCC_except_table3815
+ GCC_except_table3822
+ GCC_except_table3861
+ GCC_except_table3881
+ GCC_except_table3941
+ GCC_except_table3947
+ GCC_except_table3950
+ GCC_except_table4035
+ GCC_except_table4092
+ GCC_except_table4095
+ GCC_except_table4159
+ GCC_except_table4219
+ GCC_except_table4224
+ GCC_except_table4230
+ GCC_except_table4234
+ GCC_except_table4268
+ GCC_except_table723
+ GCC_except_table730
+ GCC_except_table734
+ GCC_except_table738
+ GCC_except_table740
+ GCC_except_table742
+ GCC_except_table743
+ GCC_except_table805
+ GCC_except_table806
+ GCC_except_table807
+ GCC_except_table879
+ GCC_except_table944
+ GCC_except_table950
+ GCC_except_table952
+ GCC_except_table954
+ GCC_except_table956
+ GCC_except_table960
+ GCC_except_table964
+ GCC_except_table969
+ OBJC_IVAR_$_HMMTRAccessoryServer._commissionCompletePending
+ OBJC_IVAR_$_HMMTRAccessoryServer._commissionMetricsReadyHandler
+ OBJC_IVAR_$_HMMTRAccessoryServer._rootEndpointPartsList
+ OBJC_IVAR_$_HMMTRHAPService._overriddenAsPrimary
+ OBJC_IVAR_$_HMMTRUARPAccessory._accessoryCategoryNumber
+ OBJC_IVAR_$_HMMTRUARPAccessory._accessoryInstallationGuideURL
+ OBJC_IVAR_$_HMMTRUARPAccessory._accessoryMarketingName
+ OBJC_IVAR_$_HMMTRUARPAccessory._accessoryProductLabel
+ OBJC_IVAR_$_HMMTRUARPAccessory._productID
+ OBJC_IVAR_$_HMMTRUARPAccessory._productNumber
+ OBJC_IVAR_$_HMMTRUARPAccessory._vendorID
+ OBJC_IVAR_$_HMMTRUARPAccessory._vendorName
+ OBJC_IVAR_$_HMMTRVendorMetadataFileStore._fetchInProgress
+ OBJC_IVAR_$_HMMTRVendorMetadataFileStore._firstFailureTime
+ OBJC_IVAR_$_HMMTRVendorMetadataFileStore._retryCount
+ OBJC_IVAR_$_HMMTRVendorMetadataFileStore._retryIntervalOverride
+ OBJC_IVAR_$_HMMTRVendorMetadataFileStore._retryQueue
+ OBJC_IVAR_$_HMMTRVendorMetadataFileStore._retryTimer
+ _OBJC_CLASS_$_HMMTRUARPAccessory
+ _OBJC_METACLASS_$_HMMTRUARPAccessory
+ __100-[HMMTRAccessoryServer _writeCharacteristicValues:responseTuples:completionQueue:completionHandler:]_block_invoke.590
+ __100-[HMMTRAccessoryServer _writeCharacteristicValues:responseTuples:completionQueue:completionHandler:]_block_invoke_2.591
+ __101-[HMMTRAccessoryServer updateAccessoryControlToIncludeAdministratorNodes:sharedUserNodes:completion:]_block_invoke.952
+ __102-[HMMTRAccessoryServer updateAllCharacteristicValuesPostHAPServiceEnumerationForAccessory:completion:]_block_invoke.887
+ __107-[HMMTRAccessoryServerBrowser _fetchDevicePairingsForSystemCommissionerDeviceWithNodeID:completionHandler:]_block_invoke.245
+ __109-[HMMTRDescriptorClusterManager fetchHAPCategoryWithMTRDevice:nodeId:server:callbackQueue:completionHandler:]_block_invoke.133
+ __110-[HMMTRAccessoryServerBrowser removeAllDevicePairingsForSystemCommissionerDeviceWithNodeID:completionHandler:]_block_invoke.251
+ __111-[HMMTRDescriptorClusterManager _updateOTARequestorEndpointsInTopology:device:callbackQueue:completionHandler:]_block_invoke.364
+ __112-[HMMTRAccessoryServer _updateAdditionalCharacteristicsFromCharacteristicUpdate:service:path:completionHandler:]_block_invoke.394
+ __114-[HMMTRAccessoryServer announceOtaProvider:providerEndpoint:immediateAnnouncement:delayCounter:completionHandler:]_block_invoke.1005
+ __114-[HMMTRAccessoryServer announceOtaProvider:providerEndpoint:immediateAnnouncement:delayCounter:completionHandler:]_block_invoke.1008
+ __114-[HMMTRProtocolMap _selectedServiceTypeForServiceArray:device:mtrDevice:endpoint:callbackQueue:completionHandler:]_block_invoke.439
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.567
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.568
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.571
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.572
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.575
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.578
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.584
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.587
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke_2.576
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke_2.579
+ __119-[HMMTRAccessoryServerBrowser removeDevicePairingFabricForSystemCommissionerDeviceWithNodeID:fabric:completionHandler:]_block_invoke.237
+ __131-[HMMTRDescriptorClusterManager fetchDeviceTypesForEndpoints:device:endpointDeviceTypes:lastError:callbackQueue:completionHandler:]_block_invoke.353
+ __131-[HMMTRDescriptorClusterManager fetchDeviceTypesForEndpoints:device:endpointDeviceTypes:lastError:callbackQueue:completionHandler:]_block_invoke.356
+ __134-[HMMTRDescriptorClusterManager fetchDeviceTypesForEndpoints:mtrDevice:endpointDeviceTypes:lastError:callbackQueue:completionHandler:]_block_invoke.357
+ __134-[HMMTRDescriptorClusterManager fetchDeviceTypesForEndpoints:mtrDevice:endpointDeviceTypes:lastError:callbackQueue:completionHandler:]_block_invoke.358
+ __140-[HMMTRDescriptorClusterManager _runBlockForAllEndpointsWithClusterID:endpoints:device:callbackQueue:finishedRunningAllBlocksPromise:block:]_block_invoke.439
+ __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.392
+ __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.399
+ __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.400
+ __198-[HMMTRDescriptorClusterManager fetchHAPServicesForEndpoints:endpointDeviceTypes:device:nodeId:isBridge:bridgeAggregateNodeEndpoint:server:topology:hapAccessoryInfo:callbackQueue:completionHandler:]_block_invoke.372
+ __198-[HMMTRDescriptorClusterManager fetchHAPServicesForEndpoints:endpointDeviceTypes:device:nodeId:isBridge:bridgeAggregateNodeEndpoint:server:topology:hapAccessoryInfo:callbackQueue:completionHandler:]_block_invoke.374
+ __198-[HMMTRDescriptorClusterManager fetchHAPServicesForEndpoints:endpointDeviceTypes:device:nodeId:isBridge:bridgeAggregateNodeEndpoint:server:topology:hapAccessoryInfo:callbackQueue:completionHandler:]_block_invoke.382
+ __198-[HMMTRDescriptorClusterManager fetchHAPServicesForEndpoints:endpointDeviceTypes:device:nodeId:isBridge:bridgeAggregateNodeEndpoint:server:topology:hapAccessoryInfo:callbackQueue:completionHandler:]_block_invoke_2.375
+ __242-[HMMTRDescriptorClusterManager fetchHAPServicesAtCHIPEndpoint:deviceTopology:endpointDeviceTypes:accessoryInfo:hapToCHIPClusterMappingArray:device:isBridge:bridgeAggregateNodeEndpoint:isComposedDevice:server:callbackQueue:completionHandler:]_block_invoke.328
+ __278-[HMMTRAccessoryServerBrowser _stageAccessoryServerWithSetupPayload:deviceCredentialHandler:wifiScanResultsHandler:threadScanResultsHandler:readyToCancelHandler:progressUpdateHandler:commissioneeInfoHandler:scanningNetworks:hasPriorSuccessfulPairing:category:completionHandler:]_block_invoke.217
+ __280-[HMMTRDescriptorClusterManager _verifyHAPCharacteristicSupportAtCHIPEndpoint:device:endpointDeviceTypes:callbackQueue:clusterClassToQueryForFeatureMap:hapServicesToCheckForFeatureMap:hapServicesInUse:deviceTopology:bridgeAggregateNodeEndpoint:server:lastError:completionHandler:]_block_invoke.304
+ __37-[HMMTRAccessoryServer finishPairing]_block_invoke.859
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.723
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.724
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.727
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.728
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.732
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.736
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.739
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.744
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.745
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke_2.729
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke_2.746
+ __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.142
+ __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.144
+ __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.146
+ __43-[HMMTRAccessoryServer _setupThreadPairing]_block_invoke.517
+ __47-[HMMTRAccessoryServer processAttributeReport:]_block_invoke.1087
+ __49-[HMMTRAccessoryServerBrowser startBluetoothScan]_block_invoke.430
+ __51-[HMMTRAccessoryServer _collectNetworkCredentials:]_block_invoke.925
+ __51-[HMMTRAccessoryServer _collectNetworkCredentials:]_block_invoke.929
+ __51-[HMMTRAccessoryServer _collectNetworkCredentials:]_block_invoke.932
+ __51-[HMMTRAccessoryServer _collectNetworkCredentials:]_block_invoke.933
+ __51-[HMMTRAccessoryServer device:receivedEventReport:]_block_invoke.1088
+ __51-[HMMTRProtocolMap primaryHAPServiceAmongServices:]_block_invoke.571
+ __52-[HMMTRAccessoryServer populateACLEntriesForPairing]_block_invoke.721
+ __52-[HMMTRAccessoryServerBrowser _cleanupStagedServers]_block_invoke.368
+ __55-[HMMTRAccessoryServer device:receivedAttributeReport:]_block_invoke.1085
+ __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.460
+ __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.461
+ __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.465
+ __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.466
+ __58-[HMMTRProtocolMap _buildEventMapper:characteristicsDict:]_block_invoke.312
+ __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.482
+ __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.483
+ __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.488
+ __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.489
+ __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1012
+ __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1022
+ __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1027
+ __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.469
+ __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.470
+ __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.475
+ __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.480
+ __62-[HMMTRAccessoryServerBrowser stopDiscoveringAccessoryServers]_block_invoke.195
+ __63-[HMMTRAccessoryServer _handlePairingFailureWithError:context:]_block_invoke.923
+ __63-[HMMTRAccessoryServer _handlePairingFailureWithError:context:]_block_invoke.924
+ __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.547
+ __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.548
+ __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.502
+ __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.503
+ __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.506
+ __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.507
+ __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1044
+ __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1045
+ __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1046
+ __64-[HMMTRAccessoryServerBrowser _initializeAndStartBonjourBrowser]_block_invoke.154
+ __65-[HMMTRAccessoryServer stopPairingWithError:metricsReadyHandler:]_block_invoke.286
+ __66-[HMMTRAccessoryServer _fetchCurrentPairingWithCompletionHandler:]_block_invoke.499
+ __66-[HMMTRAccessoryServer _fetchCurrentPairingWithCompletionHandler:]_block_invoke.500
+ __68-[HMMTRAccessoryServer fetchLastKnownPairingsWithCompletionHandler:]_block_invoke.491
+ __68-[HMMTRAccessoryServer fetchLastKnownPairingsWithCompletionHandler:]_block_invoke.492
+ __68-[HMMTRAccessoryServer fetchLastKnownPairingsWithCompletionHandler:]_block_invoke.495
+ __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.533
+ __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.534
+ __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.537
+ __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.541
+ __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.542
+ __69-[HMMTRAccessoryServer readPairingWindowStatusWithCompletionHandler:]_block_invoke.446
+ __69-[HMMTRAccessoryServer readPairingWindowStatusWithCompletionHandler:]_block_invoke.451
+ __69-[HMMTRAccessoryServer readPairingWindowStatusWithCompletionHandler:]_block_invoke.455
+ __69-[HMMTRAccessoryServer readPairingWindowStatusWithCompletionHandler:]_block_invoke.456
+ __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.199
+ __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.205
+ __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.207
+ __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke_2.206
+ __71-[HMMTRThreadRadioManager _retryWEDConnectionToAccessoryWithDelayInMs:]_block_invoke.51
+ __71-[HMMTRThreadRadioManager _retryWEDConnectionToAccessoryWithDelayInMs:]_block_invoke.52
+ __72-[HMMTRAccessoryServer _openPairingWindowForDuration:completionHandler:]_block_invoke.421
+ __72-[HMMTRAccessoryServer _openPairingWindowForDuration:completionHandler:]_block_invoke.427
+ __72-[HMMTRAccessoryServer _openPairingWindowForDuration:completionHandler:]_block_invoke.430
+ __72-[HMMTRAccessoryServer _openPairingWindowForDuration:completionHandler:]_block_invoke.433
+ __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.521
+ __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.522
+ __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.526
+ __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.530
+ __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.531
+ __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.913
+ __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.914
+ __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.921
+ __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.922
+ __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke_2.915
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.888
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.889
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.898
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.906
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.907
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.911
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.912
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke_2.902
+ __76-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithNodeID:completion:]_block_invoke.210
+ __79-[HMMTRAccessoryServer updateAllCharacteristicValuesPostHAPServiceEnumeration:]_block_invoke.885
+ __79-[HMMTRAccessoryServerBrowser _updateAccessoryControlListForServer:completion:]_block_invoke.387
+ __82-[HMMTRAccessoryServer fetchColorControlClusterForHapAccessory:completionHandler:]_block_invoke.1028
+ __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.981
+ __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.982
+ __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.985
+ __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.989
+ __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.990
+ __82-[HMMTRAccessoryServerBrowser _discriminator:vendorID:productID:CM:fromTXTRecord:]_block_invoke.168
+ __82-[HMMTRAccessoryServerBrowser _discriminator:vendorID:productID:CM:fromTXTRecord:]_block_invoke.170
+ __82-[HMMTRProtocolMap _buildValueMapper:characteristicsDict:operation:forMTRCluster:]_block_invoke.286
+ __82-[HMMTRProtocolMap _buildValueMapper:characteristicsDict:operation:forMTRCluster:]_block_invoke.287
+ __82-[HMMTRProtocolMap _buildValueMapper:characteristicsDict:operation:forMTRCluster:]_block_invoke.288
+ __83-[HMMTRAccessoryServer updateAccessoryControlToRemoveAdministratorNode:completion:]_block_invoke.955
+ __84-[HMMTRAccessoryServer _queueOpenPairingWindowWithPINForDuration:completionHandler:]_block_invoke.435
+ __84-[HMMTRAccessoryServer _queueOpenPairingWindowWithPINForDuration:completionHandler:]_block_invoke.437
+ __84-[HMMTRAccessoryServer _queueOpenPairingWindowWithPINForDuration:completionHandler:]_block_invoke.438
+ __84-[HMMTRAccessoryServer _queueOpenPairingWindowWithPINForDuration:completionHandler:]_block_invoke.444
+ __84-[HMMTRAccessoryServer _queueOpenPairingWindowWithPINForDuration:completionHandler:]_block_invoke.445
+ __84-[HMMTRAccessoryServer _updatedCharacteristicsForAttributeReport:completionHandler:]_block_invoke.403
+ __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1000
+ __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1001
+ __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.991
+ __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.992
+ __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.993
+ __86-[HMMTRAccessoryServer _fetchAdditionalThreadNetworkInformationFromDevice:completion:]_block_invoke.1047
+ __86-[HMMTRAccessoryServer _fetchAdditionalThreadNetworkInformationFromDevice:completion:]_block_invoke.1048
+ __86-[HMMTRVendorMetadataFileStore _retrieveVendorMetadataForVendorID:productID:metadata:]_block_invoke.82
+ __88-[HMMTRAccessoryServerBrowser handleUpdateNotificationsEnabled:forFabric:keepAliveOnly:]_block_invoke.415
+ __88-[HMMTRAccessoryServerBrowser handleUpdateNotificationsEnabled:forFabric:keepAliveOnly:]_block_invoke.416
+ __91-[HMMTRProtocolMap servicesForDeviceTypes:device:endpoint:callbackQueue:completionHandler:]_block_invoke.442
+ __92-[HMMTRAccessoryServer _createFirmwareUpdateServiceWithInstanceID:device:completionHandler:]_block_invoke.874
+ __92-[HMMTRAccessoryServerBrowser _createCHIPAccessoryForNodeID:ifPaired:fabricUUID:fatalError:]_block_invoke.381
+ __92-[HMMTRAccessoryServerBrowser _createCHIPAccessoryForNodeID:ifPaired:fabricUUID:fatalError:]_block_invoke.384
+ __94-[HMMTRAccessoryServer updateAccessoryControlToAdministratorNodes:sharedUserNodes:completion:]_block_invoke.949
+ __94-[HMMTRAccessoryServerBrowser _handleAddOrUpdateWithDiscriminator:vendorID:productID:overBLE:]_block_invoke.177
+ __96-[HMMTRDescriptorClusterManager endpointForClusterID:mtrDevice:callbackQueue:completionHandler:]_block_invoke.426
+ __96-[HMMTRProtocolMap servicesOfMTRDevice:forDeviceTypes:endpoint:callbackQueue:completionHandler:]_block_invoke.444
+ __97-[HMMTRAccessoryServerBrowser removeAccessoryServer:fromDiscoveredAccessoryServerListWithReason:]_block_invoke.352
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.597
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.598
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.601
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.608
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.609
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke_2.605
+ __99-[HMMTRAccessoryServerBrowser removeSystemCommissionerFabricAccessoryWithNodeID:completionHandler:]_block_invoke.229
+ __Block_byref_object_copy_.10156
+ __Block_byref_object_copy_.10919
+ __Block_byref_object_copy_.11592
+ __Block_byref_object_copy_.12272
+ __Block_byref_object_copy_.12429
+ __Block_byref_object_copy_.1843
+ __Block_byref_object_copy_.3210
+ __Block_byref_object_copy_.3513
+ __Block_byref_object_copy_.4586
+ __Block_byref_object_copy_.5755
+ __Block_byref_object_copy_.7634
+ __Block_byref_object_copy_.8010
+ __Block_byref_object_copy_.9175
+ __Block_byref_object_dispose_.10157
+ __Block_byref_object_dispose_.10920
+ __Block_byref_object_dispose_.11593
+ __Block_byref_object_dispose_.12273
+ __Block_byref_object_dispose_.12430
+ __Block_byref_object_dispose_.1844
+ __Block_byref_object_dispose_.3211
+ __Block_byref_object_dispose_.3514
+ __Block_byref_object_dispose_.4587
+ __Block_byref_object_dispose_.5756
+ __Block_byref_object_dispose_.7635
+ __Block_byref_object_dispose_.8011
+ __Block_byref_object_dispose_.9176
+ __OBJC_$_CLASS_METHODS_HMMTRUARPAccessory
+ __OBJC_$_INSTANCE_METHODS_HMMTRUARPAccessory
+ __OBJC_$_INSTANCE_VARIABLES_HMMTRUARPAccessory
+ __OBJC_$_PROP_LIST_HMMTRUARPAccessory
+ __OBJC_CLASS_RO_$_HMMTRUARPAccessory
+ __OBJC_METACLASS_RO_$_HMMTRUARPAccessory
+ ___103-[HMMTRDescriptorClusterManager endpointForClusterID:device:partsList:callbackQueue:completionHandler:]_block_invoke
+ ___103-[HMMTRDescriptorClusterManager endpointForClusterID:device:partsList:callbackQueue:completionHandler:]_block_invoke_2
+ ___113-[HMMTRSystemCommissionerPairingManager retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:]_block_invoke
+ ___119-[HMMTRDescriptorClusterManager fetchHAPCategoryForCHIPDevice:nodeId:server:partsList:callbackQueue:completionHandler:]_block_invoke
+ ___45-[HMMTRVendorMetadataFileStore timerDidFire:]_block_invoke
+ ___50-[HMMTRVendorMetadataFileStore fetchCloudMetadata]_block_invoke
+ ___51-[HMMTRProtocolMap primaryHAPServiceAmongServices:]_block_invoke
+ ___51-[HMMTRProtocolMap primaryHAPServiceAmongServices:]_block_invoke_2
+ ___51-[HMMTRProtocolMap primaryHAPServiceAmongServices:]_block_invoke_3
+ ___51-[HMMTRProtocolMap primaryHAPServiceAmongServices:]_block_invoke_4
+ ___56-[HMMTRVendorMetadataFileStore cancelCloudMetadataFetch]_block_invoke
+ ___57-[HMMTRAccessoryServerBrowser storageDidBecomeAvailable:]_block_invoke
+ ___57-[HMMTRVendorMetadataFileStore attemptCloudMetadataFetch]_block_invoke
+ ___59-[HMMTRHAPEnumerator _serviceLabelIndexMapForDescriptions:]_block_invoke
+ ___64-[HMMTRVendorMetadataFileStore _handleCloudMetadataFetchFailure]_block_invoke
+ ___65-[HMMTRAccessoryServer stopPairingWithError:metricsReadyHandler:]_block_invoke
+ ___65-[HMMTRAccessoryServer stopPairingWithError:metricsReadyHandler:]_block_invoke_2
+ ___73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke_3
+ ___76-[HMMTRAccessoryServer _retrieveRootEndpointPartsListWithDevice:completion:]_block_invoke
+ ___79-[HMMTRAccessoryServer _openPairingWindowWithPINForDuration:completionHandler:]_block_invoke_2
+ ___84-[HMMTRAccessoryServer _queueOpenPairingWindowWithPINForDuration:completionHandler:]_block_invoke
+ ___86-[HMMTRThreadRadioManager startThreadRadioForSystemCommissionerFabricUUID:completion:]_block_invoke
+ ___86-[HMMTRVendorMetadataFileStore _retrieveVendorMetadataForVendorID:productID:metadata:]_block_invoke
+ ___97-[HMMTRAccessoryServer _getCommissioneeNetworkCommissioningClusterEndpointWithDevice:completion:]_block_invoke_2
+ ___block_descriptor_32_e28_"NSString"16?0"NSString"8l
+ ___block_descriptor_32_e30_"NSString"16?0"HAPService"8l
+ ___block_descriptor_40_e8_32s_e18_B16?0"NSString"8l
+ ___block_descriptor_48_e8_32bs40w_e5_v8?0l
+ ___block_descriptor_67_e8_32s40s48s56s_e5_v8?0l
+ __block_literal_global.10020
+ __block_literal_global.10628
+ __block_literal_global.1095
+ __block_literal_global.11173
+ __block_literal_global.1141
+ __block_literal_global.11411
+ __block_literal_global.11632
+ __block_literal_global.11766
+ __block_literal_global.11896
+ __block_literal_global.12111
+ __block_literal_global.1258
+ __block_literal_global.1366
+ __block_literal_global.1449
+ __block_literal_global.1668
+ __block_literal_global.1962
+ __block_literal_global.2016
+ __block_literal_global.2062
+ __block_literal_global.214
+ __block_literal_global.2149
+ __block_literal_global.2508
+ __block_literal_global.2662
+ __block_literal_global.290
+ __block_literal_global.2971
+ __block_literal_global.3115
+ __block_literal_global.3144
+ __block_literal_global.3238
+ __block_literal_global.3405
+ __block_literal_global.348
+ __block_literal_global.360.9144
+ __block_literal_global.3603
+ __block_literal_global.363
+ __block_literal_global.3753
+ __block_literal_global.3877
+ __block_literal_global.4365
+ __block_literal_global.440.9362
+ __block_literal_global.445
+ __block_literal_global.4684
+ __block_literal_global.4974
+ __block_literal_global.498
+ __block_literal_global.5109
+ __block_literal_global.5211
+ __block_literal_global.5470
+ __block_literal_global.562
+ __block_literal_global.564
+ __block_literal_global.5644
+ __block_literal_global.567
+ __block_literal_global.581
+ __block_literal_global.5896
+ __block_literal_global.6025
+ __block_literal_global.603
+ __block_literal_global.604
+ __block_literal_global.6163
+ __block_literal_global.62
+ __block_literal_global.6272
+ __block_literal_global.6306
+ __block_literal_global.6327
+ __block_literal_global.6578
+ __block_literal_global.6591
+ __block_literal_global.6685
+ __block_literal_global.6779
+ __block_literal_global.6873
+ __block_literal_global.6976
+ __block_literal_global.7070
+ __block_literal_global.7209
+ __block_literal_global.7352
+ __block_literal_global.7458
+ __block_literal_global.7535
+ __block_literal_global.7838
+ __block_literal_global.8022
+ __block_literal_global.8351
+ __block_literal_global.8481
+ __block_literal_global.8614
+ __block_literal_global.881
+ __block_literal_global.891
+ __block_literal_global.892
+ __block_literal_global.901
+ __block_literal_global.905
+ __block_literal_global.9198
+ __block_literal_global.961
+ __block_literal_global.9621
+ __block_literal_global.9944
+ _objc_msgSend$_handleCloudMetadataFetchFailure
+ _objc_msgSend$_handleCloudMetadataFetchSuccess
+ _objc_msgSend$_queueOpenPairingWindowWithPINForDuration:completionHandler:
+ _objc_msgSend$_retrievePreferredThreadCredentialsOrCreateWithDataset:
+ _objc_msgSend$_retrieveRootEndpointPartsListWithDevice:completion:
+ _objc_msgSend$_storageDidBecomeAvailable:
+ _objc_msgSend$attemptCloudMetadataFetch
+ _objc_msgSend$commissionCompletePending
+ _objc_msgSend$commissionMetricsReadyHandler
+ _objc_msgSend$endpointForClusterID:device:partsList:callbackQueue:completionHandler:
+ _objc_msgSend$fetchHAPCategoryForCHIPDevice:nodeId:server:partsList:callbackQueue:completionHandler:
+ _objc_msgSend$fromUARPSupportedAccessory:
+ _objc_msgSend$initWithProductNumber:vendorID:productID:vendorName:accessoryCategoryNumber:accessoryMarketingName:accessoryProductLabel:accessoryInstallationGuideURL:
+ _objc_msgSend$makeMatterKeypair
+ _objc_msgSend$overriddenAsPrimary
+ _objc_msgSend$primaryHAPServiceAmongServices:
+ _objc_msgSend$rawPlistOffsetForKey:
+ _objc_msgSend$readAttributeMinSetpointDeadBandWithParams:
+ _objc_msgSend$rootEndpointPartsList
+ _objc_msgSend$setCommissionCompletePending:
+ _objc_msgSend$setCommissionMetricsReadyHandler:
+ _objc_msgSend$setOverriddenAsPrimary:
+ _objc_msgSend$setPrimary
+ _objc_msgSend$setRootEndpointPartsList:
+ _objc_msgSend$startThreadRadioForSystemCommissionerFabricUUID:completion:
+ _objc_msgSend$stopPairingWithError:metricsReadyHandler:
+ logCategory._hmf_once_t0.3114
+ logCategory._hmf_once_t0.5643
+ logCategory._hmf_once_t0.6305
+ logCategory._hmf_once_t1.5108
+ logCategory._hmf_once_t10.12110
+ logCategory._hmf_once_t10.5895
+ logCategory._hmf_once_t123
+ logCategory._hmf_once_t13.3237
+ logCategory._hmf_once_t13.3602
+ logCategory._hmf_once_t14.1275
+ logCategory._hmf_once_t14.6590
+ logCategory._hmf_once_t14.6684
+ logCategory._hmf_once_t14.6778
+ logCategory._hmf_once_t14.6975
+ logCategory._hmf_once_t14.7069
+ logCategory._hmf_once_t14.7208
+ logCategory._hmf_once_t199
+ logCategory._hmf_once_t2.10019
+ logCategory._hmf_once_t2.5210
+ logCategory._hmf_once_t2.6271
+ logCategory._hmf_once_t2.7351
+ logCategory._hmf_once_t20.11765
+ logCategory._hmf_once_t26.6872
+ logCategory._hmf_once_t3.1365
+ logCategory._hmf_once_t31.11895
+ logCategory._hmf_once_t38
+ logCategory._hmf_once_t4.3752
+ logCategory._hmf_once_t4.7457
+ logCategory._hmf_once_t40.8021
+ logCategory._hmf_once_t6.2148
+ logCategory._hmf_once_t614
+ logCategory._hmf_once_t8.11410
+ logCategory._hmf_once_t8.8480
+ logCategory._hmf_once_v1.3116
+ logCategory._hmf_once_v1.5645
+ logCategory._hmf_once_v1.6307
+ logCategory._hmf_once_v11.12112
+ logCategory._hmf_once_v11.5897
+ logCategory._hmf_once_v124
+ logCategory._hmf_once_v14.3239
+ logCategory._hmf_once_v14.3604
+ logCategory._hmf_once_v15.1276
+ logCategory._hmf_once_v15.6592
+ logCategory._hmf_once_v15.6686
+ logCategory._hmf_once_v15.6780
+ logCategory._hmf_once_v15.6977
+ logCategory._hmf_once_v15.7071
+ logCategory._hmf_once_v15.7210
+ logCategory._hmf_once_v2.5110
+ logCategory._hmf_once_v200
+ logCategory._hmf_once_v21.11767
+ logCategory._hmf_once_v27.6874
+ logCategory._hmf_once_v3.10021
+ logCategory._hmf_once_v3.5212
+ logCategory._hmf_once_v3.6273
+ logCategory._hmf_once_v3.7353
+ logCategory._hmf_once_v32.11897
+ logCategory._hmf_once_v39
+ logCategory._hmf_once_v4.1367
+ logCategory._hmf_once_v41.8023
+ logCategory._hmf_once_v5.3754
+ logCategory._hmf_once_v5.7459
+ logCategory._hmf_once_v615
+ logCategory._hmf_once_v7.2150
+ logCategory._hmf_once_v9.11412
+ logCategory._hmf_once_v9.8482
- -[HMMTRDescriptorClusterManager endpointForClusterID:device:callbackQueue:completionHandler:]
- -[HMMTRDescriptorClusterManager fetchEndpointsForDevice:endpointID:callbackQueue:completionHandler:]
- -[HMMTRDescriptorClusterManager fetchHAPCategoryForCHIPDevice:nodeId:server:callbackQueue:completionHandler:]
- -[HMMTRDescriptorClusterManager runBlockForAllEndpointsWithClusterID:device:callbackQueue:block:]
- -[HMMTRSystemCommissionerPairingManager _retrievePreferredThreadCredentialsWithOptions:]
- -[HMMTRSystemCommissionerPairingManager retrievePreferredThreadCredentialsWithOptions:completionHandler:]
- -[HMMTRVendorMetadataVendor appBundleID]
- -[HMMTRVendorMetadataVendor appStoreID]
- -[HMMTRVendorMetadataVendor setAppBundleID:]
- -[HMMTRVendorMetadataVendor setAppStoreID:]
- GCC_except_table1087
- GCC_except_table1155
- GCC_except_table1201
- GCC_except_table1209
- GCC_except_table1260
- GCC_except_table1268
- GCC_except_table1305
- GCC_except_table1342
- GCC_except_table1371
- GCC_except_table1574
- GCC_except_table1615
- GCC_except_table1769
- GCC_except_table1770
- GCC_except_table1771
- GCC_except_table1774
- GCC_except_table1794
- GCC_except_table1795
- GCC_except_table1796
- GCC_except_table1797
- GCC_except_table1798
- GCC_except_table1801
- GCC_except_table1804
- GCC_except_table1805
- GCC_except_table1809
- GCC_except_table1810
- GCC_except_table1869
- GCC_except_table1877
- GCC_except_table1960
- GCC_except_table2074
- GCC_except_table2076
- GCC_except_table2106
- GCC_except_table2116
- GCC_except_table2118
- GCC_except_table2173
- GCC_except_table2223
- GCC_except_table2291
- GCC_except_table2542
- GCC_except_table2546
- GCC_except_table2598
- GCC_except_table2631
- GCC_except_table2674
- GCC_except_table2676
- GCC_except_table2701
- GCC_except_table2702
- GCC_except_table2703
- GCC_except_table2724
- GCC_except_table2725
- GCC_except_table2726
- GCC_except_table2727
- GCC_except_table2728
- GCC_except_table2729
- GCC_except_table2730
- GCC_except_table2731
- GCC_except_table2743
- GCC_except_table2745
- GCC_except_table2779
- GCC_except_table2785
- GCC_except_table2798
- GCC_except_table2801
- GCC_except_table2805
- GCC_except_table2822
- GCC_except_table2825
- GCC_except_table2829
- GCC_except_table2831
- GCC_except_table2850
- GCC_except_table2856
- GCC_except_table2861
- GCC_except_table2873
- GCC_except_table2926
- GCC_except_table2927
- GCC_except_table3291
- GCC_except_table3292
- GCC_except_table3293
- GCC_except_table3297
- GCC_except_table3303
- GCC_except_table3306
- GCC_except_table3320
- GCC_except_table3336
- GCC_except_table3401
- GCC_except_table3402
- GCC_except_table3425
- GCC_except_table3426
- GCC_except_table3439
- GCC_except_table3464
- GCC_except_table3468
- GCC_except_table3477
- GCC_except_table3496
- GCC_except_table3499
- GCC_except_table3540
- GCC_except_table3544
- GCC_except_table3562
- GCC_except_table3564
- GCC_except_table3585
- GCC_except_table3651
- GCC_except_table3695
- GCC_except_table3715
- GCC_except_table3739
- GCC_except_table3743
- GCC_except_table3758
- GCC_except_table3759
- GCC_except_table3771
- GCC_except_table3810
- GCC_except_table3830
- GCC_except_table3884
- GCC_except_table3890
- GCC_except_table3893
- GCC_except_table3976
- GCC_except_table3977
- GCC_except_table4037
- GCC_except_table4101
- GCC_except_table4161
- GCC_except_table4166
- GCC_except_table4172
- GCC_except_table4176
- GCC_except_table4210
- GCC_except_table705
- GCC_except_table709
- GCC_except_table770
- GCC_except_table771
- GCC_except_table772
- GCC_except_table840
- GCC_except_table905
- GCC_except_table911
- GCC_except_table913
- GCC_except_table915
- GCC_except_table917
- GCC_except_table921
- GCC_except_table925
- GCC_except_table930
- GCC_except_table973
- GCC_except_table979
- GCC_except_table981
- OBJC_IVAR_$_HMMTRVendorMetadataVendor._appBundleID
- OBJC_IVAR_$_HMMTRVendorMetadataVendor._appStoreID
- __100-[HMMTRAccessoryServer _writeCharacteristicValues:responseTuples:completionQueue:completionHandler:]_block_invoke.588
- __100-[HMMTRAccessoryServer _writeCharacteristicValues:responseTuples:completionQueue:completionHandler:]_block_invoke_2.589
- __101-[HMMTRAccessoryServer updateAccessoryControlToIncludeAdministratorNodes:sharedUserNodes:completion:]_block_invoke.946
- __102-[HMMTRAccessoryServer updateAllCharacteristicValuesPostHAPServiceEnumerationForAccessory:completion:]_block_invoke.885
- __107-[HMMTRAccessoryServerBrowser _fetchDevicePairingsForSystemCommissionerDeviceWithNodeID:completionHandler:]_block_invoke.242
- __109-[HMMTRDescriptorClusterManager fetchHAPCategoryForCHIPDevice:nodeId:server:callbackQueue:completionHandler:]_block_invoke.127
- __109-[HMMTRDescriptorClusterManager fetchHAPCategoryWithMTRDevice:nodeId:server:callbackQueue:completionHandler:]_block_invoke.132
- __110-[HMMTRAccessoryServerBrowser removeAllDevicePairingsForSystemCommissionerDeviceWithNodeID:completionHandler:]_block_invoke.248
- __111-[HMMTRDescriptorClusterManager _updateOTARequestorEndpointsInTopology:device:callbackQueue:completionHandler:]_block_invoke.355
- __112-[HMMTRAccessoryServer _updateAdditionalCharacteristicsFromCharacteristicUpdate:service:path:completionHandler:]_block_invoke.392
- __114-[HMMTRAccessoryServer announceOtaProvider:providerEndpoint:immediateAnnouncement:delayCounter:completionHandler:]_block_invoke.1002
- __114-[HMMTRAccessoryServer announceOtaProvider:providerEndpoint:immediateAnnouncement:delayCounter:completionHandler:]_block_invoke.999
- __114-[HMMTRProtocolMap _selectedServiceTypeForServiceArray:device:mtrDevice:endpoint:callbackQueue:completionHandler:]_block_invoke.433
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.563
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.564
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.569
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.570
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.573
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.576
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.582
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.585
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke_2.574
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke_2.577
- __119-[HMMTRAccessoryServerBrowser removeDevicePairingFabricForSystemCommissionerDeviceWithNodeID:fabric:completionHandler:]_block_invoke.234
- __131-[HMMTRDescriptorClusterManager fetchDeviceTypesForEndpoints:device:endpointDeviceTypes:lastError:callbackQueue:completionHandler:]_block_invoke.344
- __131-[HMMTRDescriptorClusterManager fetchDeviceTypesForEndpoints:device:endpointDeviceTypes:lastError:callbackQueue:completionHandler:]_block_invoke.347
- __134-[HMMTRDescriptorClusterManager fetchDeviceTypesForEndpoints:mtrDevice:endpointDeviceTypes:lastError:callbackQueue:completionHandler:]_block_invoke.348
- __134-[HMMTRDescriptorClusterManager fetchDeviceTypesForEndpoints:mtrDevice:endpointDeviceTypes:lastError:callbackQueue:completionHandler:]_block_invoke.349
- __140-[HMMTRDescriptorClusterManager _runBlockForAllEndpointsWithClusterID:endpoints:device:callbackQueue:finishedRunningAllBlocksPromise:block:]_block_invoke.429
- __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.390
- __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.391
- __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.394
- __198-[HMMTRDescriptorClusterManager fetchHAPServicesForEndpoints:endpointDeviceTypes:device:nodeId:isBridge:bridgeAggregateNodeEndpoint:server:topology:hapAccessoryInfo:callbackQueue:completionHandler:]_block_invoke.363
- __198-[HMMTRDescriptorClusterManager fetchHAPServicesForEndpoints:endpointDeviceTypes:device:nodeId:isBridge:bridgeAggregateNodeEndpoint:server:topology:hapAccessoryInfo:callbackQueue:completionHandler:]_block_invoke.365
- __198-[HMMTRDescriptorClusterManager fetchHAPServicesForEndpoints:endpointDeviceTypes:device:nodeId:isBridge:bridgeAggregateNodeEndpoint:server:topology:hapAccessoryInfo:callbackQueue:completionHandler:]_block_invoke.373
- __198-[HMMTRDescriptorClusterManager fetchHAPServicesForEndpoints:endpointDeviceTypes:device:nodeId:isBridge:bridgeAggregateNodeEndpoint:server:topology:hapAccessoryInfo:callbackQueue:completionHandler:]_block_invoke_2.366
- __242-[HMMTRDescriptorClusterManager fetchHAPServicesAtCHIPEndpoint:deviceTopology:endpointDeviceTypes:accessoryInfo:hapToCHIPClusterMappingArray:device:isBridge:bridgeAggregateNodeEndpoint:isComposedDevice:server:callbackQueue:completionHandler:]_block_invoke.319
- __278-[HMMTRAccessoryServerBrowser _stageAccessoryServerWithSetupPayload:deviceCredentialHandler:wifiScanResultsHandler:threadScanResultsHandler:readyToCancelHandler:progressUpdateHandler:commissioneeInfoHandler:scanningNetworks:hasPriorSuccessfulPairing:category:completionHandler:]_block_invoke.214
- __280-[HMMTRDescriptorClusterManager _verifyHAPCharacteristicSupportAtCHIPEndpoint:device:endpointDeviceTypes:callbackQueue:clusterClassToQueryForFeatureMap:hapServicesToCheckForFeatureMap:hapServicesInUse:deviceTopology:bridgeAggregateNodeEndpoint:server:lastError:completionHandler:]_block_invoke.295
- __37-[HMMTRAccessoryServer finishPairing]_block_invoke.857
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.721
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.722
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.725
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.726
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.730
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.734
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.737
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.742
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.743
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke_2.727
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke_2.744
- __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.139
- __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.141
- __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.143
- __43-[HMMTRAccessoryServer _setupThreadPairing]_block_invoke.515
- __45-[HMMTRAccessoryServer stopPairingWithError:]_block_invoke.286
- __47-[HMMTRAccessoryServer processAttributeReport:]_block_invoke.1081
- __49-[HMMTRAccessoryServerBrowser startBluetoothScan]_block_invoke.428
- __51-[HMMTRAccessoryServer _collectNetworkCredentials:]_block_invoke.920
- __51-[HMMTRAccessoryServer _collectNetworkCredentials:]_block_invoke.924
- __51-[HMMTRAccessoryServer _collectNetworkCredentials:]_block_invoke.927
- __51-[HMMTRAccessoryServer _collectNetworkCredentials:]_block_invoke.928
- __51-[HMMTRAccessoryServer device:receivedEventReport:]_block_invoke.1082
- __52-[HMMTRAccessoryServer populateACLEntriesForPairing]_block_invoke.719
- __52-[HMMTRAccessoryServerBrowser _cleanupStagedServers]_block_invoke.366
- __55-[HMMTRAccessoryServer device:receivedAttributeReport:]_block_invoke.1079
- __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.457
- __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.458
- __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.462
- __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.463
- __58-[HMMTRProtocolMap _buildEventMapper:characteristicsDict:]_block_invoke.306
- __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.479
- __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.480
- __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.485
- __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.486
- __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1006
- __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1010
- __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1021
- __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.465
- __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.466
- __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.473
- __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.478
- __62-[HMMTRAccessoryServerBrowser stopDiscoveringAccessoryServers]_block_invoke.192
- __63-[HMMTRAccessoryServer _handlePairingFailureWithError:context:]_block_invoke.918
- __63-[HMMTRAccessoryServer _handlePairingFailureWithError:context:]_block_invoke.919
- __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.541
- __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.542
- __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.499
- __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.500
- __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.504
- __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.505
- __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1038
- __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1039
- __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1040
- __64-[HMMTRAccessoryServerBrowser _initializeAndStartBonjourBrowser]_block_invoke.151
- __66-[HMMTRAccessoryServer _fetchCurrentPairingWithCompletionHandler:]_block_invoke.494
- __66-[HMMTRAccessoryServer _fetchCurrentPairingWithCompletionHandler:]_block_invoke.495
- __68-[HMMTRAccessoryServer fetchLastKnownPairingsWithCompletionHandler:]_block_invoke.488
- __68-[HMMTRAccessoryServer fetchLastKnownPairingsWithCompletionHandler:]_block_invoke.489
- __68-[HMMTRAccessoryServer fetchLastKnownPairingsWithCompletionHandler:]_block_invoke.493
- __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.530
- __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.531
- __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.535
- __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.539
- __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.540
- __69-[HMMTRAccessoryServer readPairingWindowStatusWithCompletionHandler:]_block_invoke.444
- __69-[HMMTRAccessoryServer readPairingWindowStatusWithCompletionHandler:]_block_invoke.449
- __69-[HMMTRAccessoryServer readPairingWindowStatusWithCompletionHandler:]_block_invoke.453
- __69-[HMMTRAccessoryServer readPairingWindowStatusWithCompletionHandler:]_block_invoke.454
- __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.193
- __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.202
- __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.204
- __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke_2.203
- __71-[HMMTRThreadRadioManager _retryWEDConnectionToAccessoryWithDelayInMs:]_block_invoke.48
- __71-[HMMTRThreadRadioManager _retryWEDConnectionToAccessoryWithDelayInMs:]_block_invoke.49
- __72-[HMMTRAccessoryServer _openPairingWindowForDuration:completionHandler:]_block_invoke.419
- __72-[HMMTRAccessoryServer _openPairingWindowForDuration:completionHandler:]_block_invoke.425
- __72-[HMMTRAccessoryServer _openPairingWindowForDuration:completionHandler:]_block_invoke.428
- __72-[HMMTRAccessoryServer _openPairingWindowForDuration:completionHandler:]_block_invoke.431
- __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.518
- __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.519
- __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.524
- __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.528
- __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.529
- __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.911
- __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.912
- __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.916
- __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.917
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.886
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.887
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.896
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.904
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.905
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.909
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.910
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke_2.900
- __76-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithNodeID:completion:]_block_invoke.207
- __79-[HMMTRAccessoryServer _openPairingWindowWithPINForDuration:completionHandler:]_block_invoke.433
- __79-[HMMTRAccessoryServer _openPairingWindowWithPINForDuration:completionHandler:]_block_invoke.435
- __79-[HMMTRAccessoryServer _openPairingWindowWithPINForDuration:completionHandler:]_block_invoke.436
- __79-[HMMTRAccessoryServer _openPairingWindowWithPINForDuration:completionHandler:]_block_invoke.442
- __79-[HMMTRAccessoryServer _openPairingWindowWithPINForDuration:completionHandler:]_block_invoke.443
- __79-[HMMTRAccessoryServer updateAllCharacteristicValuesPostHAPServiceEnumeration:]_block_invoke.883
- __79-[HMMTRAccessoryServerBrowser _updateAccessoryControlListForServer:completion:]_block_invoke.385
- __82-[HMMTRAccessoryServer fetchColorControlClusterForHapAccessory:completionHandler:]_block_invoke.1022
- __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.975
- __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.976
- __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.979
- __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.983
- __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.984
- __82-[HMMTRAccessoryServerBrowser _discriminator:vendorID:productID:CM:fromTXTRecord:]_block_invoke.165
- __82-[HMMTRAccessoryServerBrowser _discriminator:vendorID:productID:CM:fromTXTRecord:]_block_invoke.167
- __82-[HMMTRProtocolMap _buildValueMapper:characteristicsDict:operation:forMTRCluster:]_block_invoke.280
- __82-[HMMTRProtocolMap _buildValueMapper:characteristicsDict:operation:forMTRCluster:]_block_invoke.281
- __82-[HMMTRProtocolMap _buildValueMapper:characteristicsDict:operation:forMTRCluster:]_block_invoke.282
- __83-[HMMTRAccessoryServer updateAccessoryControlToRemoveAdministratorNode:completion:]_block_invoke.949
- __84-[HMMTRAccessoryServer _updatedCharacteristicsForAttributeReport:completionHandler:]_block_invoke.399
- __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.985
- __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.986
- __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.987
- __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.988
- __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.995
- __86-[HMMTRAccessoryServer _fetchAdditionalThreadNetworkInformationFromDevice:completion:]_block_invoke.1041
- __86-[HMMTRAccessoryServer _fetchAdditionalThreadNetworkInformationFromDevice:completion:]_block_invoke.1042
- __88-[HMMTRAccessoryServerBrowser handleUpdateNotificationsEnabled:forFabric:keepAliveOnly:]_block_invoke.412
- __88-[HMMTRAccessoryServerBrowser handleUpdateNotificationsEnabled:forFabric:keepAliveOnly:]_block_invoke.413
- __91-[HMMTRProtocolMap servicesForDeviceTypes:device:endpoint:callbackQueue:completionHandler:]_block_invoke.436
- __92-[HMMTRAccessoryServer _createFirmwareUpdateServiceWithInstanceID:device:completionHandler:]_block_invoke.872
- __92-[HMMTRAccessoryServerBrowser _createCHIPAccessoryForNodeID:ifPaired:fabricUUID:fatalError:]_block_invoke.379
- __92-[HMMTRAccessoryServerBrowser _createCHIPAccessoryForNodeID:ifPaired:fabricUUID:fatalError:]_block_invoke.382
- __93-[HMMTRDescriptorClusterManager endpointForClusterID:device:callbackQueue:completionHandler:]_block_invoke.412
- __94-[HMMTRAccessoryServer updateAccessoryControlToAdministratorNodes:sharedUserNodes:completion:]_block_invoke.943
- __94-[HMMTRAccessoryServerBrowser _handleAddOrUpdateWithDiscriminator:vendorID:productID:overBLE:]_block_invoke.174
- __96-[HMMTRDescriptorClusterManager endpointForClusterID:mtrDevice:callbackQueue:completionHandler:]_block_invoke.416
- __96-[HMMTRProtocolMap servicesOfMTRDevice:forDeviceTypes:endpoint:callbackQueue:completionHandler:]_block_invoke.438
- __97-[HMMTRAccessoryServerBrowser removeAccessoryServer:fromDiscoveredAccessoryServerListWithReason:]_block_invoke.350
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.593
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.594
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.599
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.606
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.607
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke_2.603
- __99-[HMMTRAccessoryServerBrowser removeSystemCommissionerFabricAccessoryWithNodeID:completionHandler:]_block_invoke.226
- __Block_byref_object_copy_.10100
- __Block_byref_object_copy_.10842
- __Block_byref_object_copy_.11525
- __Block_byref_object_copy_.12217
- __Block_byref_object_copy_.12374
- __Block_byref_object_copy_.1802
- __Block_byref_object_copy_.3175
- __Block_byref_object_copy_.3477
- __Block_byref_object_copy_.4580
- __Block_byref_object_copy_.5750
- __Block_byref_object_copy_.7618
- __Block_byref_object_copy_.8000
- __Block_byref_object_copy_.9120
- __Block_byref_object_dispose_.10101
- __Block_byref_object_dispose_.10843
- __Block_byref_object_dispose_.11526
- __Block_byref_object_dispose_.12218
- __Block_byref_object_dispose_.12375
- __Block_byref_object_dispose_.1803
- __Block_byref_object_dispose_.3176
- __Block_byref_object_dispose_.3478
- __Block_byref_object_dispose_.4581
- __Block_byref_object_dispose_.5751
- __Block_byref_object_dispose_.7619
- __Block_byref_object_dispose_.8001
- __Block_byref_object_dispose_.9121
- ___100-[HMMTRDescriptorClusterManager fetchEndpointsForDevice:endpointID:callbackQueue:completionHandler:]_block_invoke
- ___105-[HMMTRSystemCommissionerPairingManager retrievePreferredThreadCredentialsWithOptions:completionHandler:]_block_invoke
- ___109-[HMMTRDescriptorClusterManager fetchHAPCategoryForCHIPDevice:nodeId:server:callbackQueue:completionHandler:]_block_invoke
- ___45-[HMMTRAccessoryServer stopPairingWithError:]_block_invoke
- ___93-[HMMTRDescriptorClusterManager endpointForClusterID:device:callbackQueue:completionHandler:]_block_invoke
- ___97-[HMMTRDescriptorClusterManager runBlockForAllEndpointsWithClusterID:device:callbackQueue:block:]_block_invoke
- __block_literal_global.10574
- __block_literal_global.1089
- __block_literal_global.11104
- __block_literal_global.1127
- __block_literal_global.11342
- __block_literal_global.11566
- __block_literal_global.11707
- __block_literal_global.11837
- __block_literal_global.12054
- __block_literal_global.1244
- __block_literal_global.1352
- __block_literal_global.1427
- __block_literal_global.1650
- __block_literal_global.1921
- __block_literal_global.1975
- __block_literal_global.2021
- __block_literal_global.208
- __block_literal_global.2107
- __block_literal_global.2475
- __block_literal_global.2622
- __block_literal_global.284
- __block_literal_global.2934
- __block_literal_global.3077
- __block_literal_global.3106
- __block_literal_global.3202
- __block_literal_global.3369
- __block_literal_global.339
- __block_literal_global.3566
- __block_literal_global.358
- __block_literal_global.361
- __block_literal_global.3722
- __block_literal_global.3846
- __block_literal_global.435
- __block_literal_global.4360
- __block_literal_global.438.9323
- __block_literal_global.4676
- __block_literal_global.4966
- __block_literal_global.502
- __block_literal_global.5102
- __block_literal_global.5204
- __block_literal_global.5466
- __block_literal_global.552
- __block_literal_global.5639
- __block_literal_global.5888
- __block_literal_global.6017
- __block_literal_global.602
- __block_literal_global.602.10226
- __block_literal_global.6155
- __block_literal_global.6264
- __block_literal_global.6298
- __block_literal_global.6319
- __block_literal_global.6570
- __block_literal_global.6583
- __block_literal_global.6677
- __block_literal_global.6771
- __block_literal_global.6865
- __block_literal_global.6968
- __block_literal_global.7062
- __block_literal_global.7201
- __block_literal_global.7344
- __block_literal_global.7449
- __block_literal_global.7520
- __block_literal_global.7828
- __block_literal_global.8012
- __block_literal_global.8340
- __block_literal_global.8467
- __block_literal_global.858
- __block_literal_global.8600
- __block_literal_global.879
- __block_literal_global.890
- __block_literal_global.899
- __block_literal_global.903
- __block_literal_global.9144
- __block_literal_global.943
- __block_literal_global.9567
- __block_literal_global.9888
- __block_literal_global.9964
- _objc_msgSend$_retrievePreferredThreadCredentialsWithOptions:
- _objc_msgSend$_runBlockForAllEndpointsWithClusterID:endpoints:device:callbackQueue:finishedRunningAllBlocksPromise:block:
- _objc_msgSend$appBundleID
- _objc_msgSend$appStoreID
- _objc_msgSend$batchedAccessories
- _objc_msgSend$endpointForClusterID:device:callbackQueue:completionHandler:
- _objc_msgSend$fetchEndpointsForDevice:endpointID:callbackQueue:completionHandler:
- _objc_msgSend$fetchHAPCategoryForCHIPDevice:nodeId:server:callbackQueue:completionHandler:
- _objc_msgSend$mtrDeviceStateReported
- _objc_msgSend$setAppBundleID:
- _objc_msgSend$setAppStoreID:
- _objc_msgSend$setBatchedAccessories:
- logCategory._hmf_once_t0.3076
- logCategory._hmf_once_t0.5638
- logCategory._hmf_once_t0.6297
- logCategory._hmf_once_t1.5101
- logCategory._hmf_once_t10.12053
- logCategory._hmf_once_t108
- logCategory._hmf_once_t13.3201
- logCategory._hmf_once_t13.3565
- logCategory._hmf_once_t14.1261
- logCategory._hmf_once_t14.6582
- logCategory._hmf_once_t14.6676
- logCategory._hmf_once_t14.6770
- logCategory._hmf_once_t14.6967
- logCategory._hmf_once_t14.7061
- logCategory._hmf_once_t14.7200
- logCategory._hmf_once_t2.5203
- logCategory._hmf_once_t2.6263
- logCategory._hmf_once_t2.7343
- logCategory._hmf_once_t2.9963
- logCategory._hmf_once_t20.11706
- logCategory._hmf_once_t202
- logCategory._hmf_once_t26.6864
- logCategory._hmf_once_t3.1351
- logCategory._hmf_once_t30
- logCategory._hmf_once_t31.11836
- logCategory._hmf_once_t4.3721
- logCategory._hmf_once_t4.7448
- logCategory._hmf_once_t40.8011
- logCategory._hmf_once_t6.2106
- logCategory._hmf_once_t609
- logCategory._hmf_once_t8.11341
- logCategory._hmf_once_t8.8466
- logCategory._hmf_once_t9.6016
- logCategory._hmf_once_v1.3078
- logCategory._hmf_once_v1.5640
- logCategory._hmf_once_v1.6299
- logCategory._hmf_once_v10.6018
- logCategory._hmf_once_v109
- logCategory._hmf_once_v11.12055
- logCategory._hmf_once_v14.3203
- logCategory._hmf_once_v14.3567
- logCategory._hmf_once_v15.1262
- logCategory._hmf_once_v15.6584
- logCategory._hmf_once_v15.6678
- logCategory._hmf_once_v15.6772
- logCategory._hmf_once_v15.6969
- logCategory._hmf_once_v15.7063
- logCategory._hmf_once_v15.7202
- logCategory._hmf_once_v2.5103
- logCategory._hmf_once_v203
- logCategory._hmf_once_v21.11708
- logCategory._hmf_once_v27.6866
- logCategory._hmf_once_v3.5205
- logCategory._hmf_once_v3.6265
- logCategory._hmf_once_v3.7345
- logCategory._hmf_once_v3.9965
- logCategory._hmf_once_v31
- logCategory._hmf_once_v32.11838
- logCategory._hmf_once_v4.1353
- logCategory._hmf_once_v41.8013
- logCategory._hmf_once_v5.3723
- logCategory._hmf_once_v5.7450
- logCategory._hmf_once_v610
- logCategory._hmf_once_v7.2108
- logCategory._hmf_once_v9.11343
- logCategory._hmf_once_v9.8468

```

## HomeKitMatter

> `/System/Library/PrivateFrameworks/HomeKitMatter.framework/Versions/A/HomeKitMatter`

```diff

-1388.4.13.0.0
-  __TEXT.__text: 0x1633d4
-  __TEXT.__auth_stubs: 0x880
-  __TEXT.__objc_methlist: 0xa86c
-  __TEXT.__const: 0x178
+1418.5.15.0.0
+  __TEXT.__text: 0x165934
+  __TEXT.__auth_stubs: 0x860
+  __TEXT.__objc_methlist: 0xa62c
+  __TEXT.__const: 0x168
   __TEXT.__dlopen_cstrs: 0x58
-  __TEXT.__gcc_except_tab: 0x2d54
-  __TEXT.__cstring: 0x6b1d
-  __TEXT.__oslogstring: 0x26ebc
+  __TEXT.__gcc_except_tab: 0x3310
+  __TEXT.__cstring: 0x69d3
+  __TEXT.__oslogstring: 0x26fa9
   __TEXT.__ustring: 0x68
-  __TEXT.__unwind_info: 0x2f50
-  __TEXT.__objc_classname: 0x14b2
-  __TEXT.__objc_methname: 0x26020
-  __TEXT.__objc_methtype: 0x3e45
-  __TEXT.__objc_stubs: 0x161a0
+  __TEXT.__unwind_info: 0x3470
+  __TEXT.__objc_classname: 0x14b0
+  __TEXT.__objc_methname: 0x25a04
+  __TEXT.__objc_methtype: 0x3e09
+  __TEXT.__objc_stubs: 0x15f80
   __DATA_CONST.__got: 0x950
   __DATA_CONST.__const: 0xc48
   __DATA_CONST.__objc_classlist: 0x438
   __DATA_CONST.__objc_catlist: 0x50
   __DATA_CONST.__objc_protolist: 0x128
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6cb8
+  __DATA_CONST.__objc_selrefs: 0x6ba8
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x2f8
-  __DATA_CONST.__objc_arraydata: 0x248
-  __AUTH_CONST.__auth_got: 0x450
-  __AUTH_CONST.__const: 0x5520
-  __AUTH_CONST.__cfstring: 0x6d00
-  __AUTH_CONST.__objc_const: 0xfc70
-  __AUTH_CONST.__objc_intobj: 0x1788
+  __DATA_CONST.__objc_arraydata: 0x228
+  __AUTH_CONST.__auth_got: 0x440
+  __AUTH_CONST.__const: 0x5490
+  __AUTH_CONST.__cfstring: 0x6c20
+  __AUTH_CONST.__objc_const: 0xf9b8
+  __AUTH_CONST.__objc_intobj: 0x16e0
   __AUTH_CONST.__objc_arrayobj: 0x180
   __AUTH_CONST.__objc_doubleobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH.__objc_data: 0x1ea0
-  __DATA.__objc_ivar: 0xb2c
+  __AUTH.__objc_data: 0x1db0
+  __DATA.__objc_ivar: 0xb00
   __DATA.__data: 0xde0
   __DATA.__bss: 0x460
-  __DATA_DIRTY.__objc_data: 0xb90
-  __DATA_DIRTY.__bss: 0xc8
+  __DATA_DIRTY.__objc_data: 0xc80
+  __DATA_DIRTY.__bss: 0xb8
   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Matter.framework/Versions/A/Matter
+  - /System/Library/Frameworks/MatterSupport.framework/Versions/A/MatterSupport
   - /System/Library/Frameworks/Network.framework/Versions/A/Network
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/Frameworks/ThreadNetwork.framework/Versions/A/ThreadNetwork

   - /System/Library/PrivateFrameworks/UARPKit.framework/Versions/A/UARPKit
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 636DA784-8E90-34CD-8002-1D5FD8EBF821
-  Functions: 4396
-  Symbols:   10564
+  UUID: 9D4B301B-BDB0-3FA6-BDCF-4D53DF967F07
+  Functions: 4367
+  Symbols:   10495
   CStrings:  0
 
Symbols:
+ -[HMMTRAccessoryServerBrowser _discriminator:vendorID:productID:CM:deviceName:fromTXTRecord:]
+ -[HMMTRAccessoryServerBrowser _handleAddOrUpdateWithDiscriminator:vendorID:productID:deviceName:overBLE:]
+ -[HMMTRAccessoryServerBrowser _handleBonjourAddOrUpdateWithDiscriminator:vendorID:productID:deviceName:]
+ -[HMMTRAccessoryServerBrowser fetchPreferredThreadCredentialsForStagingWithCompletion:]
+ -[HMMTRAccessoryServerFactory vendAccessoryServerWithNodeID:setupCode:discriminator:category:vendorID:productID:serialNumber:firmwareRevision:deviceName:]
+ -[HMMTRAnnounceOtaSchedulerTimer init:server:endpoint:queue:]
+ -[HMMTRVendorMetadataFileStore _convertUARPMetadataToVendor:uarpProductInfoMetadata:vendorID:productID:]
+ -[HMMTRVendorMetadataFileStore _createUARPProductMetadata:productID:]
+ -[HMMTRVendorMetadataFileStore _createUARPVendorMetadata:vendorID:]
+ -[HMMTRVendorMetadataFileStore _generateRecordName:productID:]
+ -[HMMTRVendorMetadataFileStore _isDataInjectionActive]
+ -[HMMTRVendorMetadataFileStore _retrieveVendorMetadataFromInjectedData:productID:metadata:]
+ -[HMMTRVendorMetadataFileStore _retrieveVendorMetadataUsingNewAPIs:productID:]
+ -[HMMTRVendorMetadataFileStore configureMetaDataService]
+ -[HMMTRVendorMetadataFileStore loadTestInjectedMetadata]
+ -[HMMTRVendorMetadataFileStore setUarpController:]
+ GCC_except_table1036
+ GCC_except_table1042
+ GCC_except_table1044
+ GCC_except_table1168
+ GCC_except_table1236
+ GCC_except_table1282
+ GCC_except_table1290
+ GCC_except_table1341
+ GCC_except_table1349
+ GCC_except_table1386
+ GCC_except_table1423
+ GCC_except_table1452
+ GCC_except_table1648
+ GCC_except_table1691
+ GCC_except_table1845
+ GCC_except_table1846
+ GCC_except_table1847
+ GCC_except_table1850
+ GCC_except_table1870
+ GCC_except_table1871
+ GCC_except_table1880
+ GCC_except_table1881
+ GCC_except_table1882
+ GCC_except_table1883
+ GCC_except_table1884
+ GCC_except_table1885
+ GCC_except_table1886
+ GCC_except_table1945
+ GCC_except_table1953
+ GCC_except_table2030
+ GCC_except_table2144
+ GCC_except_table2146
+ GCC_except_table2176
+ GCC_except_table2186
+ GCC_except_table2188
+ GCC_except_table2244
+ GCC_except_table2290
+ GCC_except_table2314
+ GCC_except_table2385
+ GCC_except_table2648
+ GCC_except_table2652
+ GCC_except_table2708
+ GCC_except_table2741
+ GCC_except_table2782
+ GCC_except_table2784
+ GCC_except_table2809
+ GCC_except_table2810
+ GCC_except_table2811
+ GCC_except_table2833
+ GCC_except_table2834
+ GCC_except_table2835
+ GCC_except_table2836
+ GCC_except_table2837
+ GCC_except_table2838
+ GCC_except_table2839
+ GCC_except_table2840
+ GCC_except_table2852
+ GCC_except_table2854
+ GCC_except_table2879
+ GCC_except_table2894
+ GCC_except_table2900
+ GCC_except_table2913
+ GCC_except_table2916
+ GCC_except_table2920
+ GCC_except_table2935
+ GCC_except_table2938
+ GCC_except_table2942
+ GCC_except_table2944
+ GCC_except_table2963
+ GCC_except_table2970
+ GCC_except_table2975
+ GCC_except_table2987
+ GCC_except_table3040
+ GCC_except_table3041
+ GCC_except_table3418
+ GCC_except_table3419
+ GCC_except_table3420
+ GCC_except_table3424
+ GCC_except_table3430
+ GCC_except_table3449
+ GCC_except_table3464
+ GCC_except_table3532
+ GCC_except_table3533
+ GCC_except_table3562
+ GCC_except_table3593
+ GCC_except_table3597
+ GCC_except_table3605
+ GCC_except_table3624
+ GCC_except_table3627
+ GCC_except_table3669
+ GCC_except_table3673
+ GCC_except_table3691
+ GCC_except_table3693
+ GCC_except_table3714
+ GCC_except_table3791
+ GCC_except_table3838
+ GCC_except_table3858
+ GCC_except_table3882
+ GCC_except_table3886
+ GCC_except_table3901
+ GCC_except_table3902
+ GCC_except_table3903
+ GCC_except_table3909
+ GCC_except_table3916
+ GCC_except_table3956
+ GCC_except_table3976
+ GCC_except_table4018
+ GCC_except_table4024
+ GCC_except_table4027
+ GCC_except_table4112
+ GCC_except_table4113
+ GCC_except_table4170
+ GCC_except_table4173
+ GCC_except_table4237
+ GCC_except_table4297
+ GCC_except_table4303
+ GCC_except_table4309
+ GCC_except_table4313
+ GCC_except_table4347
+ GCC_except_table706
+ GCC_except_table707
+ GCC_except_table764
+ GCC_except_table765
+ GCC_except_table766
+ GCC_except_table841
+ GCC_except_table884
+ GCC_except_table949
+ GCC_except_table955
+ GCC_except_table957
+ GCC_except_table959
+ GCC_except_table961
+ GCC_except_table965
+ GCC_except_table969
+ GCC_except_table974
+ OBJC_IVAR_$_HMMTRVendorMetadataFileStore._injectedDataLock
+ OBJC_IVAR_$_HMMTRVendorMetadataFileStore._uarpLock
+ _HMMTRAnnounceOtaTimerInitiatorTypeAsString
+ __100-[HMMTRAccessoryServer _writeCharacteristicValues:responseTuples:completionQueue:completionHandler:]_block_invoke.614
+ __100-[HMMTRAccessoryServer _writeCharacteristicValues:responseTuples:completionQueue:completionHandler:]_block_invoke_2.615
+ __101-[HMMTRAccessoryServer updateAccessoryControlToIncludeAdministratorNodes:sharedUserNodes:completion:]_block_invoke.975
+ __102-[HMMTRAccessoryServer updateAllCharacteristicValuesPostHAPServiceEnumerationForAccessory:completion:]_block_invoke.913
+ __105-[HMMTRAccessoryServerBrowser _handleAddOrUpdateWithDiscriminator:vendorID:productID:deviceName:overBLE:]_block_invoke.179
+ __106-[HMMTRDescriptorClusterManager fetchDeviceTypesWithMTRDevice:atEndpoint:callbackQueue:completionHandler:]_block_invoke.436
+ __109-[HMMTRDescriptorClusterManager fetchHAPCategoryWithMTRDevice:nodeId:server:callbackQueue:completionHandler:]_block_invoke.137
+ __109-[HMMTRDescriptorClusterManager fetchHAPServicesWithMTRDevice:nodeId:server:callbackQueue:completionHandler:]_block_invoke.122
+ __109-[HMMTRDescriptorClusterManager fetchHAPServicesWithMTRDevice:nodeId:server:callbackQueue:completionHandler:]_block_invoke.126
+ __109-[HMMTRDescriptorClusterManager fetchHAPServicesWithMTRDevice:nodeId:server:callbackQueue:completionHandler:]_block_invoke.127
+ __110-[HMMTRDescriptorClusterManager _queryEndpointsForClusterID:endpoints:device:callbackQueue:completionHandler:]_block_invoke.452
+ __111-[HMMTRDescriptorClusterManager _updateOTARequestorEndpointsInTopology:device:callbackQueue:completionHandler:]_block_invoke.379
+ __114-[HMMTRAccessoryServer announceOtaProvider:providerEndpoint:immediateAnnouncement:delayCounter:completionHandler:]_block_invoke.1028
+ __114-[HMMTRAccessoryServer announceOtaProvider:providerEndpoint:immediateAnnouncement:delayCounter:completionHandler:]_block_invoke.1031
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.589
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.590
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.591
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.592
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.602
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.608
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.611
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke_2.600
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke_2.603
+ __119-[HMMTRDescriptorClusterManager fetchHAPCategoryForCHIPDevice:nodeId:server:partsList:callbackQueue:completionHandler:]_block_invoke.131
+ __129-[HMMTRDescriptorClusterManager fetchAccessoryConfigurationForDevice:nodeId:server:reasonString:callbackQueue:completionHandler:]_block_invoke.119
+ __131-[HMMTRDescriptorClusterManager _queryFeatureMapFromClusterAtCHIPEndpoint:device:callbackQueue:clusterClassName:completionHandler:]_block_invoke.145
+ __131-[HMMTRDescriptorClusterManager _queryFeatureMapFromClusterAtCHIPEndpoint:device:callbackQueue:clusterClassName:completionHandler:]_block_invoke.146
+ __131-[HMMTRDescriptorClusterManager fetchDeviceTypesForEndpoints:device:endpointDeviceTypes:lastError:callbackQueue:completionHandler:]_block_invoke.368
+ __134-[HMMTRDescriptorClusterManager fetchDeviceTypesForEndpoints:mtrDevice:endpointDeviceTypes:lastError:callbackQueue:completionHandler:]_block_invoke.369
+ __134-[HMMTRDescriptorClusterManager fetchDeviceTypesForEndpoints:mtrDevice:endpointDeviceTypes:lastError:callbackQueue:completionHandler:]_block_invoke.372
+ __139-[HMMTRAccessoryServer scheduleOrExecuteOTAProviderAnnouncement:initiatorType:immediateAnnouncement:endpoint:delayCounter:isUserTriggered:]_block_invoke.530
+ __140-[HMMTRDescriptorClusterManager _querySupportedAttributesFromClusterAtCHIPEndpoint:device:callbackQueue:clusterClassName:completionHandler:]_block_invoke.155
+ __140-[HMMTRDescriptorClusterManager _querySupportedAttributesFromClusterAtCHIPEndpoint:device:callbackQueue:clusterClassName:completionHandler:]_block_invoke.156
+ __140-[HMMTRDescriptorClusterManager _runBlockForAllEndpointsWithClusterID:endpoints:device:callbackQueue:finishedRunningAllBlocksPromise:block:]_block_invoke.456
+ __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.402
+ __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.403
+ __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.404
+ __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.405
+ __198-[HMMTRDescriptorClusterManager fetchHAPServicesForEndpoints:endpointDeviceTypes:device:nodeId:isBridge:bridgeAggregateNodeEndpoint:server:topology:hapAccessoryInfo:callbackQueue:completionHandler:]_block_invoke.389
+ __198-[HMMTRDescriptorClusterManager fetchHAPServicesForEndpoints:endpointDeviceTypes:device:nodeId:isBridge:bridgeAggregateNodeEndpoint:server:topology:hapAccessoryInfo:callbackQueue:completionHandler:]_block_invoke.391
+ __198-[HMMTRDescriptorClusterManager fetchHAPServicesForEndpoints:endpointDeviceTypes:device:nodeId:isBridge:bridgeAggregateNodeEndpoint:server:topology:hapAccessoryInfo:callbackQueue:completionHandler:]_block_invoke.399
+ __198-[HMMTRDescriptorClusterManager fetchHAPServicesForEndpoints:endpointDeviceTypes:device:nodeId:isBridge:bridgeAggregateNodeEndpoint:server:topology:hapAccessoryInfo:callbackQueue:completionHandler:]_block_invoke_2.392
+ __220-[HMMTRDescriptorClusterManager _queryAttributeValueFromClusterAtCHIPEndpoint:device:attributeValuesToCheckDict:attributeValuesSupportedDict:attributeValuesRetrievedDict:callbackQueue:clusterClassName:completionHandler:]_block_invoke.163
+ __220-[HMMTRDescriptorClusterManager _queryAttributeValueFromClusterAtCHIPEndpoint:device:attributeValuesToCheckDict:attributeValuesSupportedDict:attributeValuesRetrievedDict:callbackQueue:clusterClassName:completionHandler:]_block_invoke.164
+ __220-[HMMTRDescriptorClusterManager _queryAttributeValueFromClusterAtCHIPEndpoint:device:attributeValuesToCheckDict:attributeValuesSupportedDict:attributeValuesRetrievedDict:callbackQueue:clusterClassName:completionHandler:]_block_invoke.166
+ __220-[HMMTRDescriptorClusterManager _queryAttributeValueFromClusterAtCHIPEndpoint:device:attributeValuesToCheckDict:attributeValuesSupportedDict:attributeValuesRetrievedDict:callbackQueue:clusterClassName:completionHandler:]_block_invoke.170
+ __220-[HMMTRDescriptorClusterManager _queryAttributeValueFromClusterAtCHIPEndpoint:device:attributeValuesToCheckDict:attributeValuesSupportedDict:attributeValuesRetrievedDict:callbackQueue:clusterClassName:completionHandler:]_block_invoke.171
+ __242-[HMMTRDescriptorClusterManager fetchHAPServicesAtCHIPEndpoint:deviceTopology:endpointDeviceTypes:accessoryInfo:hapToCHIPClusterMappingArray:device:isBridge:bridgeAggregateNodeEndpoint:isComposedDevice:server:callbackQueue:completionHandler:]_block_invoke.337
+ __242-[HMMTRDescriptorClusterManager fetchHAPServicesAtCHIPEndpoint:deviceTopology:endpointDeviceTypes:accessoryInfo:hapToCHIPClusterMappingArray:device:isBridge:bridgeAggregateNodeEndpoint:isComposedDevice:server:callbackQueue:completionHandler:]_block_invoke.342
+ __242-[HMMTRDescriptorClusterManager fetchHAPServicesAtCHIPEndpoint:deviceTopology:endpointDeviceTypes:accessoryInfo:hapToCHIPClusterMappingArray:device:isBridge:bridgeAggregateNodeEndpoint:isComposedDevice:server:callbackQueue:completionHandler:]_block_invoke.343
+ __280-[HMMTRDescriptorClusterManager _verifyHAPCharacteristicSupportAtCHIPEndpoint:device:endpointDeviceTypes:callbackQueue:clusterClassToQueryForFeatureMap:hapServicesToCheckForFeatureMap:hapServicesInUse:deviceTopology:bridgeAggregateNodeEndpoint:server:lastError:completionHandler:]_block_invoke.311
+ __280-[HMMTRDescriptorClusterManager _verifyHAPCharacteristicSupportAtCHIPEndpoint:device:endpointDeviceTypes:callbackQueue:clusterClassToQueryForFeatureMap:hapServicesToCheckForFeatureMap:hapServicesInUse:deviceTopology:bridgeAggregateNodeEndpoint:server:lastError:completionHandler:]_block_invoke.324
+ __328-[HMMTRDescriptorClusterManager _verifyHAPOptionalCharacteristicSupportAtCHIPEndpoint:device:endpointDeviceTypes:callbackQueue:clusterClassToQueryForAttributes:hapServicesToCheckForOptionalMatterAttribute:clusterAttributesSupported:hapServicesInUse:deviceTopology:bridgeAggregateNodeEndpoint:server:lastError:completionHandler:]_block_invoke.326
+ __332-[HMMTRDescriptorClusterManager _verifyHAPCharacteristicSupportWithRequiredAttributeValuesAtCHIPEndpoint:device:callbackQueue:hapServicesToCheckForRequiredAttributeValues:hapCharacteristicsToCheckForRequiredAttributeValues:attributeValuesSupportedDict:attributeValuesRetrievedDict:deviceTopology:server:lastError:completionHandler:]_block_invoke.330
+ __332-[HMMTRDescriptorClusterManager _verifyHAPCharacteristicSupportWithRequiredAttributeValuesAtCHIPEndpoint:device:callbackQueue:hapServicesToCheckForRequiredAttributeValues:hapCharacteristicsToCheckForRequiredAttributeValues:attributeValuesSupportedDict:attributeValuesRetrievedDict:deviceTopology:server:lastError:completionHandler:]_block_invoke.331
+ __37-[HMMTRAccessoryServer finishPairing]_block_invoke.885
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.747
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.748
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.751
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.752
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.756
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.760
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.763
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.768
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.769
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke_2.753
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke_2.770
+ __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.142
+ __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.144
+ __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.146
+ __43-[HMMTRAccessoryServer _setupThreadPairing]_block_invoke.541
+ __47-[HMMTRAccessoryServer processAttributeReport:]_block_invoke.1119
+ __49-[HMMTRAccessoryServerBrowser startBluetoothScan]_block_invoke.435
+ __51-[HMMTRAccessoryServer device:receivedEventReport:]_block_invoke.1120
+ __51-[HMMTRProtocolMap primaryHAPServiceAmongServices:]_block_invoke.564
+ __52-[HMMTRAccessoryServer populateACLEntriesForPairing]_block_invoke.745
+ __52-[HMMTRAccessoryServerBrowser _cleanupStagedServers]_block_invoke.373
+ __55-[HMMTRAccessoryServer device:receivedAttributeReport:]_block_invoke.1117
+ __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1039
+ __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1045
+ __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1050
+ __62-[HMMTRAccessoryServerBrowser stopDiscoveringAccessoryServers]_block_invoke.197
+ __63-[HMMTRAccessoryServer _handlePairingFailureWithError:context:]_block_invoke.949
+ __63-[HMMTRAccessoryServer _handlePairingFailureWithError:context:]_block_invoke.950
+ __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.567
+ __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.568
+ __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.569
+ __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.570
+ __64-[HMMTRAccessoryServer _commissioning:complete:abstractMetrics:]_block_invoke.1069
+ __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1077
+ __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1078
+ __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1079
+ __64-[HMMTRAccessoryServerBrowser _initializeAndStartBonjourBrowser]_block_invoke.154
+ __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.556
+ __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.557
+ __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.558
+ __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.566
+ __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.198
+ __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.201
+ __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.207
+ __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.209
+ __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke_2.208
+ __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.544
+ __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.545
+ __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.546
+ __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.555
+ __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.939
+ __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.940
+ __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.947
+ __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.948
+ __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke_2.941
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.914
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.915
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.924
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.932
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.937
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.938
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke_2.928
+ __76-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithNodeID:completion:]_block_invoke.212
+ __79-[HMMTRAccessoryServer updateAllCharacteristicValuesPostHAPServiceEnumeration:]_block_invoke.911
+ __79-[HMMTRAccessoryServerBrowser _updateAccessoryControlListForServer:completion:]_block_invoke.392
+ __82-[HMMTRAccessoryServer fetchColorControlClusterForHapAccessory:completionHandler:]_block_invoke.1051
+ __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.1005
+ __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.1012
+ __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.1013
+ __83-[HMMTRAccessoryServer updateAccessoryControlToRemoveAdministratorNode:completion:]_block_invoke.978
+ __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1014
+ __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1015
+ __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1016
+ __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1017
+ __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1023
+ __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1024
+ __86-[HMMTRAccessoryServer _fetchAdditionalThreadNetworkInformationFromDevice:completion:]_block_invoke.1080
+ __86-[HMMTRAccessoryServer _fetchAdditionalThreadNetworkInformationFromDevice:completion:]_block_invoke.1081
+ __88-[HMMTRAccessoryServerBrowser handleUpdateNotificationsEnabled:forFabric:keepAliveOnly:]_block_invoke.419
+ __88-[HMMTRAccessoryServerBrowser handleUpdateNotificationsEnabled:forFabric:keepAliveOnly:]_block_invoke.420
+ __88-[HMMTRAccessoryServerBrowser handleUpdateNotificationsEnabled:forFabric:keepAliveOnly:]_block_invoke.421
+ __92-[HMMTRAccessoryServer _createFirmwareUpdateServiceWithInstanceID:device:completionHandler:]_block_invoke.900
+ __92-[HMMTRAccessoryServerBrowser _createCHIPAccessoryForNodeID:ifPaired:fabricUUID:fatalError:]_block_invoke.386
+ __92-[HMMTRAccessoryServerBrowser _createCHIPAccessoryForNodeID:ifPaired:fabricUUID:fatalError:]_block_invoke.389
+ __93-[HMMTRAccessoryServerBrowser _discriminator:vendorID:productID:CM:deviceName:fromTXTRecord:]_block_invoke.168
+ __93-[HMMTRAccessoryServerBrowser _discriminator:vendorID:productID:CM:deviceName:fromTXTRecord:]_block_invoke.170
+ __93-[HMMTRAccessoryServerBrowser _discriminator:vendorID:productID:CM:deviceName:fromTXTRecord:]_block_invoke.172
+ __94-[HMMTRAccessoryServer updateAccessoryControlToAdministratorNodes:sharedUserNodes:completion:]_block_invoke.972
+ __96-[HMMTRDescriptorClusterManager endpointForClusterID:mtrDevice:callbackQueue:completionHandler:]_block_invoke.442
+ __97-[HMMTRAccessoryServerBrowser removeAccessoryServer:fromDiscoveredAccessoryServerListWithReason:]_block_invoke.358
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.619
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.620
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.621
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.622
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.632
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.633
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke_2.629
+ __Block_byref_object_copy_.10583
+ __Block_byref_object_copy_.11270
+ __Block_byref_object_copy_.11911
+ __Block_byref_object_copy_.12577
+ __Block_byref_object_copy_.12731
+ __Block_byref_object_copy_.2032
+ __Block_byref_object_copy_.3599
+ __Block_byref_object_copy_.3902
+ __Block_byref_object_copy_.4927
+ __Block_byref_object_copy_.6102
+ __Block_byref_object_copy_.7967
+ __Block_byref_object_copy_.8363
+ __Block_byref_object_copy_.9592
+ __Block_byref_object_dispose_.10584
+ __Block_byref_object_dispose_.11271
+ __Block_byref_object_dispose_.11912
+ __Block_byref_object_dispose_.12578
+ __Block_byref_object_dispose_.12732
+ __Block_byref_object_dispose_.2033
+ __Block_byref_object_dispose_.3600
+ __Block_byref_object_dispose_.3903
+ __Block_byref_object_dispose_.4928
+ __Block_byref_object_dispose_.6103
+ __Block_byref_object_dispose_.7968
+ __Block_byref_object_dispose_.8364
+ __Block_byref_object_dispose_.9593
+ ___105-[HMMTRAccessoryServerBrowser _handleAddOrUpdateWithDiscriminator:vendorID:productID:deviceName:overBLE:]_block_invoke
+ ___106-[HMMTRDescriptorClusterManager fetchDeviceTypesWithMTRDevice:atEndpoint:callbackQueue:completionHandler:]_block_invoke
+ ___114-[HMMTRDescriptorClusterManager isEndpointPresentForClusterID:endpoint:mtrDevice:callbackQueue:completionHandler:]_block_invoke
+ ___114-[HMMTRDescriptorClusterManager isEndpointPresentForClusterID:endpoint:mtrDevice:callbackQueue:completionHandler:]_block_invoke_2
+ ___129-[HMMTRDescriptorClusterManager fetchAccessoryConfigurationForDevice:nodeId:server:reasonString:callbackQueue:completionHandler:]_block_invoke
+ ___129-[HMMTRDescriptorClusterManager fetchAccessoryConfigurationForDevice:nodeId:server:reasonString:callbackQueue:completionHandler:]_block_invoke_2
+ ___131-[HMMTRDescriptorClusterManager _queryFeatureMapFromClusterAtCHIPEndpoint:device:callbackQueue:clusterClassName:completionHandler:]_block_invoke
+ ___131-[HMMTRDescriptorClusterManager fetchDeviceTypesForEndpoints:device:endpointDeviceTypes:lastError:callbackQueue:completionHandler:]_block_invoke_2
+ ___140-[HMMTRDescriptorClusterManager _querySupportedAttributesFromClusterAtCHIPEndpoint:device:callbackQueue:clusterClassName:completionHandler:]_block_invoke
+ ___163-[HMMTRDescriptorClusterManager _populateAttributeValuesForClusterClassName:clusterClassFeatureMap:endpoint:device:deviceTopology:callbackQueue:completionHandler:]_block_invoke
+ ___220-[HMMTRDescriptorClusterManager _queryAttributeValueFromClusterAtCHIPEndpoint:device:attributeValuesToCheckDict:attributeValuesSupportedDict:attributeValuesRetrievedDict:callbackQueue:clusterClassName:completionHandler:]_block_invoke
+ ___87-[HMMTRAccessoryServerBrowser fetchPreferredThreadCredentialsForStagingWithCompletion:]_block_invoke
+ ___93-[HMMTRAccessoryServerBrowser _discriminator:vendorID:productID:CM:deviceName:fromTXTRecord:]_block_invoke
+ ___block_descriptor_73_e8_32s40s48s56s64s_e5_v8?0l
+ __block_literal_global.10045
+ __block_literal_global.10362
+ __block_literal_global.10440
+ __block_literal_global.105
+ __block_literal_global.1082
+ __block_literal_global.11075
+ __block_literal_global.1127
+ __block_literal_global.11551
+ __block_literal_global.116
+ __block_literal_global.11731
+ __block_literal_global.11952
+ __block_literal_global.1209
+ __block_literal_global.12156
+ __block_literal_global.12214
+ __block_literal_global.12429
+ __block_literal_global.1316
+ __block_literal_global.1474
+ __block_literal_global.1532
+ __block_literal_global.1625
+ __block_literal_global.1879
+ __block_literal_global.2244
+ __block_literal_global.2299
+ __block_literal_global.2346
+ __block_literal_global.2433
+ __block_literal_global.2792
+ __block_literal_global.2909
+ __block_literal_global.3050
+ __block_literal_global.3360
+ __block_literal_global.3504
+ __block_literal_global.3533
+ __block_literal_global.3627
+ __block_literal_global.363
+ __block_literal_global.365.9564
+ __block_literal_global.368
+ __block_literal_global.3794
+ __block_literal_global.3991
+ __block_literal_global.4120
+ __block_literal_global.4242
+ __block_literal_global.462
+ __block_literal_global.4718
+ __block_literal_global.5025
+ __block_literal_global.5316
+ __block_literal_global.5453
+ __block_literal_global.555.11190
+ __block_literal_global.5556
+ __block_literal_global.557
+ __block_literal_global.560
+ __block_literal_global.574
+ __block_literal_global.5816
+ __block_literal_global.5990
+ __block_literal_global.607
+ __block_literal_global.6233
+ __block_literal_global.628
+ __block_literal_global.6363
+ __block_literal_global.65
+ __block_literal_global.6500
+ __block_literal_global.6610
+ __block_literal_global.6644
+ __block_literal_global.6665
+ __block_literal_global.6916
+ __block_literal_global.6929
+ __block_literal_global.7023
+ __block_literal_global.7117
+ __block_literal_global.7211
+ __block_literal_global.7314
+ __block_literal_global.7408
+ __block_literal_global.7547
+ __block_literal_global.7690
+ __block_literal_global.77
+ __block_literal_global.7795
+ __block_literal_global.7866
+ __block_literal_global.8187
+ __block_literal_global.82.10363
+ __block_literal_global.8375
+ __block_literal_global.845
+ __block_literal_global.8714
+ __block_literal_global.8836
+ __block_literal_global.8966
+ __block_literal_global.900
+ __block_literal_global.907
+ __block_literal_global.918
+ __block_literal_global.931
+ __block_literal_global.9616
+ _objc_msgSend$_convertUARPMetadataToVendor:uarpProductInfoMetadata:vendorID:productID:
+ _objc_msgSend$_createUARPProductMetadata:productID:
+ _objc_msgSend$_createUARPVendorMetadata:vendorID:
+ _objc_msgSend$_discriminator:vendorID:productID:CM:deviceName:fromTXTRecord:
+ _objc_msgSend$_generateRecordName:productID:
+ _objc_msgSend$_handleAddOrUpdateWithDiscriminator:vendorID:productID:deviceName:overBLE:
+ _objc_msgSend$_handleBonjourAddOrUpdateWithDiscriminator:vendorID:productID:deviceName:
+ _objc_msgSend$_isDataInjectionActive
+ _objc_msgSend$_retrieveVendorMetadataFromInjectedData:productID:metadata:
+ _objc_msgSend$_retrieveVendorMetadataUsingNewAPIs:productID:
+ _objc_msgSend$accessoryServerBrowser:getThreadNetworkCredentialsForStagingWithCompletion:
+ _objc_msgSend$copyChipMetadataForRecordName:
+ _objc_msgSend$discoveryCapabilities
+ _objc_msgSend$init:server:endpoint:queue:
+ _objc_msgSend$loadTestInjectedMetadata
+ _objc_msgSend$setupPasscode
+ _objc_msgSend$subscribeForChipSupportedAccessories
+ _objc_msgSend$vendAccessoryServerWithNodeID:setupCode:discriminator:category:vendorID:productID:serialNumber:firmwareRevision:deviceName:
+ logCategory._hmf_once_t0.2298
+ logCategory._hmf_once_t0.3503
+ logCategory._hmf_once_t0.5989
+ logCategory._hmf_once_t0.6643
+ logCategory._hmf_once_t1.1531
+ logCategory._hmf_once_t1.5452
+ logCategory._hmf_once_t10.1473
+ logCategory._hmf_once_t10.6232
+ logCategory._hmf_once_t12
+ logCategory._hmf_once_t120
+ logCategory._hmf_once_t13.3626
+ logCategory._hmf_once_t13.3990
+ logCategory._hmf_once_t14.1226
+ logCategory._hmf_once_t14.6928
+ logCategory._hmf_once_t14.7022
+ logCategory._hmf_once_t14.7116
+ logCategory._hmf_once_t14.7313
+ logCategory._hmf_once_t14.7407
+ logCategory._hmf_once_t14.7546
+ logCategory._hmf_once_t196
+ logCategory._hmf_once_t2.10439
+ logCategory._hmf_once_t2.5555
+ logCategory._hmf_once_t2.6609
+ logCategory._hmf_once_t2.7689
+ logCategory._hmf_once_t20.12155
+ logCategory._hmf_once_t26.7210
+ logCategory._hmf_once_t3.1315
+ logCategory._hmf_once_t3.2908
+ logCategory._hmf_once_t31.12213
+ logCategory._hmf_once_t4.4119
+ logCategory._hmf_once_t40.8374
+ logCategory._hmf_once_t6.2432
+ logCategory._hmf_once_t6.4241
+ logCategory._hmf_once_t61
+ logCategory._hmf_once_t8.11730
+ logCategory._hmf_once_v1.2300
+ logCategory._hmf_once_v1.3505
+ logCategory._hmf_once_v1.5991
+ logCategory._hmf_once_v1.6645
+ logCategory._hmf_once_v11.1475
+ logCategory._hmf_once_v11.6234
+ logCategory._hmf_once_v121
+ logCategory._hmf_once_v13
+ logCategory._hmf_once_v14.3628
+ logCategory._hmf_once_v14.3992
+ logCategory._hmf_once_v15.1227
+ logCategory._hmf_once_v15.6930
+ logCategory._hmf_once_v15.7024
+ logCategory._hmf_once_v15.7118
+ logCategory._hmf_once_v15.7315
+ logCategory._hmf_once_v15.7409
+ logCategory._hmf_once_v15.7548
+ logCategory._hmf_once_v197
+ logCategory._hmf_once_v2.1533
+ logCategory._hmf_once_v2.5454
+ logCategory._hmf_once_v21.12157
+ logCategory._hmf_once_v27.7212
+ logCategory._hmf_once_v3.10441
+ logCategory._hmf_once_v3.5557
+ logCategory._hmf_once_v3.6611
+ logCategory._hmf_once_v3.7691
+ logCategory._hmf_once_v32.12215
+ logCategory._hmf_once_v4.1317
+ logCategory._hmf_once_v4.2910
+ logCategory._hmf_once_v41.8376
+ logCategory._hmf_once_v5.4121
+ logCategory._hmf_once_v62
+ logCategory._hmf_once_v7.2434
+ logCategory._hmf_once_v7.4243
+ logCategory._hmf_once_v9.11732
- +[HMMTRFeatures disableFeatureMatterHRAPDeviceTypesForTests]
- +[HMMTRFeatures disableFeatureMatterRVCForTests]
- +[HMMTRFeatures enableFeatureMatterHRAPDeviceTypesForTests]
- +[HMMTRFeatures enableFeatureMatterRVCForTests]
- +[HMMTRFeatures unsetFeatureMatterHRAPDeviceTypesForTests]
- +[HMMTRFeatures unsetFeatureMatterRVCForTests]
- -[HMMTRAccessoryServerBrowser _discriminator:vendorID:productID:CM:fromTXTRecord:]
- -[HMMTRAccessoryServerBrowser _handleAddOrUpdateWithDiscriminator:vendorID:productID:overBLE:]
- -[HMMTRAccessoryServerBrowser _handleBonjourAddOrUpdateWithDiscriminator:vendorID:productID:]
- -[HMMTRAccessoryServerFactory vendAccessoryServerWithNodeID:setupCode:discriminator:category:vendorID:productID:serialNumber:firmwareRevision:]
- -[HMMTRAnnounceOtaSchedulerTimer init:server:nodeID:endpoint:queue:]
- -[HMMTRAnnounceOtaSchedulerTimer nodeID]
- -[HMMTRAnnounceOtaSchedulerTimer setNodeID:]
- -[HMMTRStorage(Records) setThreadCredentialManagementEnabled:forSystemCommissionerFabricNode:]
- -[HMMTRStorage(Records) setThreadCredentialManagementEndpoint:forSystemCommissionerFabricNode:]
- -[HMMTRStorage(Records) threadCredentialManagementEnabledForSystemCommissionerFabricNode:]
- -[HMMTRStorage(Records) threadCredentialManagementEndpointForSystemCommissionerFabricNode:]
- -[HMMTRStorage(Records) threadCredentialManagementNodesAndEndpointsForSystemCommissioner]
- -[HMMTRSystemCommissionerPairingManager _retrievePreferredThreadCredentialsOrCreateWithDataset:]
- -[HMMTRSystemCommissionerPairingManager _updateThreadCredentialManagementEnabled:forSystemCommissionerPairingUUID:completionHandler:]
- -[HMMTRSystemCommissionerPairingManager retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:]
- -[HMMTRSystemCommissionerPairingManager updateThreadCredentialManagementEnabled:forSystemCommissionerPairingUUID:completionHandler:]
- -[HMMTRVendorMetadataFileStore _addProductInfoToMetadata:accessories:]
- -[HMMTRVendorMetadataFileStore _addVendorInfoToMetadata:accessories:]
- -[HMMTRVendorMetadataFileStore _handleCloudMetadataFetchFailure]
- -[HMMTRVendorMetadataFileStore _handleCloudMetadataFetchSuccess]
- -[HMMTRVendorMetadataFileStore _prepopulateCacheForKnownAccessories:]
- -[HMMTRVendorMetadataFileStore _processSupportedAccessories:]
- -[HMMTRVendorMetadataFileStore _retrieveVendorMetadataForVendorID:productID:metadata:]
- -[HMMTRVendorMetadataFileStore _saveMetadata:]
- -[HMMTRVendorMetadataFileStore attemptCloudMetadataFetch]
- -[HMMTRVendorMetadataFileStore batchedAccessories]
- -[HMMTRVendorMetadataFileStore cancelCloudMetadataFetch]
- -[HMMTRVendorMetadataFileStore dclCacheAvailable]
- -[HMMTRVendorMetadataFileStore delegate]
- -[HMMTRVendorMetadataFileStore fetchCloudMetadata]
- -[HMMTRVendorMetadataFileStore fetchInProgress]
- -[HMMTRVendorMetadataFileStore firstFailureTime]
- -[HMMTRVendorMetadataFileStore initWithFileURL:uarpController:fileManager:preferences:]
- -[HMMTRVendorMetadataFileStore logIdentifier]
- -[HMMTRVendorMetadataFileStore metadata]
- -[HMMTRVendorMetadataFileStore overrideMetadata]
- -[HMMTRVendorMetadataFileStore retryCount]
- -[HMMTRVendorMetadataFileStore retryIntervalOverride]
- -[HMMTRVendorMetadataFileStore retryQueue]
- -[HMMTRVendorMetadataFileStore retryTimer]
- -[HMMTRVendorMetadataFileStore sendMessageToAccessory:uarpMsg:error:]
- -[HMMTRVendorMetadataFileStore setBatchedAccessories:]
- -[HMMTRVendorMetadataFileStore setDclCacheAvailable:]
- -[HMMTRVendorMetadataFileStore setDelegate:]
- -[HMMTRVendorMetadataFileStore setFetchInProgress:]
- -[HMMTRVendorMetadataFileStore setFirstFailureTime:]
- -[HMMTRVendorMetadataFileStore setRetryCount:]
- -[HMMTRVendorMetadataFileStore setRetryIntervalOverride:]
- -[HMMTRVendorMetadataFileStore setRetryTimer:]
- -[HMMTRVendorMetadataFileStore staticMetadataFileURL]
- -[HMMTRVendorMetadataFileStore staticMetadata]
- -[HMMTRVendorMetadataFileStore supportedAccessories:forProductGroup:isComplete:]
- -[HMMTRVendorMetadataFileStore timerDidFire:]
- -[HMMTRVendorMetadataFileStore vendorMetadataCache]
- -[HMMTRVendorMetadataVendor invalid]
- -[HMMTRVendorMetadataVendor setInvalid:]
- GCC_except_table1000
- GCC_except_table1002
- GCC_except_table1006
- GCC_except_table1010
- GCC_except_table1015
- GCC_except_table1058
- GCC_except_table1064
- GCC_except_table1066
- GCC_except_table1193
- GCC_except_table1261
- GCC_except_table1307
- GCC_except_table1315
- GCC_except_table1366
- GCC_except_table1374
- GCC_except_table1411
- GCC_except_table1448
- GCC_except_table1477
- GCC_except_table1675
- GCC_except_table1718
- GCC_except_table1897
- GCC_except_table1898
- GCC_except_table1899
- GCC_except_table1900
- GCC_except_table1901
- GCC_except_table1904
- GCC_except_table1907
- GCC_except_table1908
- GCC_except_table1909
- GCC_except_table1910
- GCC_except_table1911
- GCC_except_table1912
- GCC_except_table1913
- GCC_except_table1972
- GCC_except_table1980
- GCC_except_table2063
- GCC_except_table2177
- GCC_except_table2179
- GCC_except_table2209
- GCC_except_table2219
- GCC_except_table2221
- GCC_except_table2272
- GCC_except_table2321
- GCC_except_table2389
- GCC_except_table2660
- GCC_except_table2664
- GCC_except_table2718
- GCC_except_table2751
- GCC_except_table2792
- GCC_except_table2794
- GCC_except_table2819
- GCC_except_table2820
- GCC_except_table2821
- GCC_except_table2843
- GCC_except_table2844
- GCC_except_table2845
- GCC_except_table2846
- GCC_except_table2847
- GCC_except_table2848
- GCC_except_table2849
- GCC_except_table2850
- GCC_except_table2862
- GCC_except_table2864
- GCC_except_table2889
- GCC_except_table2904
- GCC_except_table2910
- GCC_except_table2923
- GCC_except_table2926
- GCC_except_table2930
- GCC_except_table2945
- GCC_except_table2948
- GCC_except_table2952
- GCC_except_table2954
- GCC_except_table2973
- GCC_except_table2979
- GCC_except_table2984
- GCC_except_table2996
- GCC_except_table3049
- GCC_except_table3050
- GCC_except_table3427
- GCC_except_table3428
- GCC_except_table3429
- GCC_except_table3439
- GCC_except_table3442
- GCC_except_table3458
- GCC_except_table3473
- GCC_except_table3541
- GCC_except_table3542
- GCC_except_table3571
- GCC_except_table3602
- GCC_except_table3606
- GCC_except_table3615
- GCC_except_table3634
- GCC_except_table3637
- GCC_except_table3679
- GCC_except_table3683
- GCC_except_table3701
- GCC_except_table3703
- GCC_except_table3724
- GCC_except_table3801
- GCC_except_table3848
- GCC_except_table3868
- GCC_except_table3892
- GCC_except_table3896
- GCC_except_table3911
- GCC_except_table3912
- GCC_except_table3913
- GCC_except_table3919
- GCC_except_table3926
- GCC_except_table3966
- GCC_except_table3986
- GCC_except_table4047
- GCC_except_table4053
- GCC_except_table4056
- GCC_except_table4141
- GCC_except_table4142
- GCC_except_table4199
- GCC_except_table4202
- GCC_except_table4266
- GCC_except_table4326
- GCC_except_table4332
- GCC_except_table4338
- GCC_except_table4342
- GCC_except_table4376
- GCC_except_table723
- GCC_except_table730
- GCC_except_table734
- GCC_except_table738
- GCC_except_table740
- GCC_except_table742
- GCC_except_table743
- GCC_except_table805
- GCC_except_table806
- GCC_except_table807
- GCC_except_table882
- GCC_except_table925
- GCC_except_table990
- GCC_except_table996
- GCC_except_table998
- OBJC_IVAR_$_HMMTRAnnounceOtaSchedulerTimer._nodeID
- OBJC_IVAR_$_HMMTRVendorMetadataFileStore._batchedAccessories
- OBJC_IVAR_$_HMMTRVendorMetadataFileStore._dclCacheAvailable
- OBJC_IVAR_$_HMMTRVendorMetadataFileStore._delegate
- OBJC_IVAR_$_HMMTRVendorMetadataFileStore._fetchInProgress
- OBJC_IVAR_$_HMMTRVendorMetadataFileStore._firstFailureTime
- OBJC_IVAR_$_HMMTRVendorMetadataFileStore._lock
- OBJC_IVAR_$_HMMTRVendorMetadataFileStore._retryCount
- OBJC_IVAR_$_HMMTRVendorMetadataFileStore._retryIntervalOverride
- OBJC_IVAR_$_HMMTRVendorMetadataFileStore._retryQueue
- OBJC_IVAR_$_HMMTRVendorMetadataFileStore._retryTimer
- OBJC_IVAR_$_HMMTRVendorMetadataFileStore._vendorMetadataCache
- OBJC_IVAR_$_HMMTRVendorMetadataVendor._invalid
- _HMMTRAnnounceOtaTimerInitatorTypeAsString
- _HMMTRVendorMetadataFileName
- _HM_FEATURE_RVC_DEFAULTS_ENABLED
- __100-[HMMTRAccessoryServer _writeCharacteristicValues:responseTuples:completionQueue:completionHandler:]_block_invoke.618
- __100-[HMMTRAccessoryServer _writeCharacteristicValues:responseTuples:completionQueue:completionHandler:]_block_invoke_2.619
- __101-[HMMTRAccessoryServer updateAccessoryControlToIncludeAdministratorNodes:sharedUserNodes:completion:]_block_invoke.971
- __102-[HMMTRAccessoryServer updateAllCharacteristicValuesPostHAPServiceEnumerationForAccessory:completion:]_block_invoke.909
- __109-[HMMTRDescriptorClusterManager fetchHAPCategoryWithMTRDevice:nodeId:server:callbackQueue:completionHandler:]_block_invoke.133
- __109-[HMMTRDescriptorClusterManager fetchHAPServicesWithMTRDevice:nodeId:server:callbackQueue:completionHandler:]_block_invoke.120
- __109-[HMMTRDescriptorClusterManager fetchHAPServicesWithMTRDevice:nodeId:server:callbackQueue:completionHandler:]_block_invoke.123
- __109-[HMMTRDescriptorClusterManager fetchHAPServicesWithMTRDevice:nodeId:server:callbackQueue:completionHandler:]_block_invoke.124
- __111-[HMMTRDescriptorClusterManager _updateOTARequestorEndpointsInTopology:device:callbackQueue:completionHandler:]_block_invoke.364
- __114-[HMMTRAccessoryServer announceOtaProvider:providerEndpoint:immediateAnnouncement:delayCounter:completionHandler:]_block_invoke.1024
- __114-[HMMTRAccessoryServer announceOtaProvider:providerEndpoint:immediateAnnouncement:delayCounter:completionHandler:]_block_invoke.1027
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.593
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.594
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.600
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.603
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.606
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.612
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.615
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke_2.604
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke_2.607
- __131-[HMMTRDescriptorClusterManager fetchDeviceTypesForEndpoints:device:endpointDeviceTypes:lastError:callbackQueue:completionHandler:]_block_invoke.353
- __131-[HMMTRDescriptorClusterManager fetchDeviceTypesForEndpoints:device:endpointDeviceTypes:lastError:callbackQueue:completionHandler:]_block_invoke.356
- __134-[HMMTRDescriptorClusterManager fetchDeviceTypesForEndpoints:mtrDevice:endpointDeviceTypes:lastError:callbackQueue:completionHandler:]_block_invoke.357
- __134-[HMMTRDescriptorClusterManager fetchDeviceTypesForEndpoints:mtrDevice:endpointDeviceTypes:lastError:callbackQueue:completionHandler:]_block_invoke.358
- __139-[HMMTRAccessoryServer scheduleOrExecuteOTAProviderAnnouncement:initiatorType:immediateAnnouncement:endpoint:delayCounter:isUserTriggered:]_block_invoke.534
- __140-[HMMTRDescriptorClusterManager _runBlockForAllEndpointsWithClusterID:endpoints:device:callbackQueue:finishedRunningAllBlocksPromise:block:]_block_invoke.439
- __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.393
- __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.394
- __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.396
- __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.399
- __198-[HMMTRDescriptorClusterManager fetchHAPServicesForEndpoints:endpointDeviceTypes:device:nodeId:isBridge:bridgeAggregateNodeEndpoint:server:topology:hapAccessoryInfo:callbackQueue:completionHandler:]_block_invoke.372
- __198-[HMMTRDescriptorClusterManager fetchHAPServicesForEndpoints:endpointDeviceTypes:device:nodeId:isBridge:bridgeAggregateNodeEndpoint:server:topology:hapAccessoryInfo:callbackQueue:completionHandler:]_block_invoke.374
- __198-[HMMTRDescriptorClusterManager fetchHAPServicesForEndpoints:endpointDeviceTypes:device:nodeId:isBridge:bridgeAggregateNodeEndpoint:server:topology:hapAccessoryInfo:callbackQueue:completionHandler:]_block_invoke.382
- __198-[HMMTRDescriptorClusterManager fetchHAPServicesForEndpoints:endpointDeviceTypes:device:nodeId:isBridge:bridgeAggregateNodeEndpoint:server:topology:hapAccessoryInfo:callbackQueue:completionHandler:]_block_invoke_2.375
- __242-[HMMTRDescriptorClusterManager fetchHAPServicesAtCHIPEndpoint:deviceTopology:endpointDeviceTypes:accessoryInfo:hapToCHIPClusterMappingArray:device:isBridge:bridgeAggregateNodeEndpoint:isComposedDevice:server:callbackQueue:completionHandler:]_block_invoke.328
- __280-[HMMTRDescriptorClusterManager _verifyHAPCharacteristicSupportAtCHIPEndpoint:device:endpointDeviceTypes:callbackQueue:clusterClassToQueryForFeatureMap:hapServicesToCheckForFeatureMap:hapServicesInUse:deviceTopology:bridgeAggregateNodeEndpoint:server:lastError:completionHandler:]_block_invoke.304
- __37-[HMMTRAccessoryServer finishPairing]_block_invoke.881
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.745
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.746
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.749
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.750
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.754
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.758
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.761
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.766
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.767
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke_2.751
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke_2.768
- __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.143
- __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.145
- __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.147
- __43-[HMMTRAccessoryServer _setupThreadPairing]_block_invoke.545
- __47-[HMMTRAccessoryServer processAttributeReport:]_block_invoke.1115
- __49-[HMMTRAccessoryServerBrowser startBluetoothScan]_block_invoke.431
- __51-[HMMTRAccessoryServer device:receivedEventReport:]_block_invoke.1116
- __51-[HMMTRProtocolMap primaryHAPServiceAmongServices:]_block_invoke.571
- __52-[HMMTRAccessoryServer populateACLEntriesForPairing]_block_invoke.743
- __52-[HMMTRAccessoryServerBrowser _cleanupStagedServers]_block_invoke.369
- __55-[HMMTRAccessoryServer device:receivedAttributeReport:]_block_invoke.1113
- __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1031
- __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1041
- __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1046
- __62-[HMMTRAccessoryServerBrowser stopDiscoveringAccessoryServers]_block_invoke.196
- __63-[HMMTRAccessoryServer _handlePairingFailureWithError:context:]_block_invoke.945
- __63-[HMMTRAccessoryServer _handlePairingFailureWithError:context:]_block_invoke.946
- __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.573
- __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.574
- __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.575
- __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.576
- __64-[HMMTRAccessoryServer _commissioning:complete:abstractMetrics:]_block_invoke.1065
- __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1073
- __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1074
- __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1075
- __64-[HMMTRAccessoryServerBrowser _initializeAndStartBonjourBrowser]_block_invoke.155
- __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.560
- __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.562
- __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.569
- __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.570
- __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.197
- __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.200
- __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.206
- __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.208
- __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke_2.207
- __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.548
- __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.549
- __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.558
- __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.559
- __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.935
- __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.936
- __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.943
- __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.944
- __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke_2.937
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.910
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.911
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.920
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.928
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.929
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.934
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke_2.924
- __76-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithNodeID:completion:]_block_invoke.211
- __79-[HMMTRAccessoryServer updateAllCharacteristicValuesPostHAPServiceEnumeration:]_block_invoke.907
- __79-[HMMTRAccessoryServerBrowser _updateAccessoryControlListForServer:completion:]_block_invoke.388
- __82-[HMMTRAccessoryServer fetchColorControlClusterForHapAccessory:completionHandler:]_block_invoke.1047
- __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.1000
- __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.1001
- __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.1009
- __82-[HMMTRAccessoryServerBrowser _discriminator:vendorID:productID:CM:fromTXTRecord:]_block_invoke.169
- __82-[HMMTRAccessoryServerBrowser _discriminator:vendorID:productID:CM:fromTXTRecord:]_block_invoke.171
- __83-[HMMTRAccessoryServer updateAccessoryControlToRemoveAdministratorNode:completion:]_block_invoke.974
- __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1010
- __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1011
- __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1012
- __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1013
- __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1019
- __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1020
- __86-[HMMTRAccessoryServer _fetchAdditionalThreadNetworkInformationFromDevice:completion:]_block_invoke.1076
- __86-[HMMTRAccessoryServer _fetchAdditionalThreadNetworkInformationFromDevice:completion:]_block_invoke.1077
- __86-[HMMTRVendorMetadataFileStore _retrieveVendorMetadataForVendorID:productID:metadata:]_block_invoke.82
- __88-[HMMTRAccessoryServerBrowser handleUpdateNotificationsEnabled:forFabric:keepAliveOnly:]_block_invoke.415
- __88-[HMMTRAccessoryServerBrowser handleUpdateNotificationsEnabled:forFabric:keepAliveOnly:]_block_invoke.416
- __88-[HMMTRAccessoryServerBrowser handleUpdateNotificationsEnabled:forFabric:keepAliveOnly:]_block_invoke.417
- __92-[HMMTRAccessoryServer _createFirmwareUpdateServiceWithInstanceID:device:completionHandler:]_block_invoke.896
- __92-[HMMTRAccessoryServerBrowser _createCHIPAccessoryForNodeID:ifPaired:fabricUUID:fatalError:]_block_invoke.382
- __92-[HMMTRAccessoryServerBrowser _createCHIPAccessoryForNodeID:ifPaired:fabricUUID:fatalError:]_block_invoke.385
- __94-[HMMTRAccessoryServer updateAccessoryControlToAdministratorNodes:sharedUserNodes:completion:]_block_invoke.968
- __94-[HMMTRAccessoryServerBrowser _handleAddOrUpdateWithDiscriminator:vendorID:productID:overBLE:]_block_invoke.178
- __96-[HMMTRDescriptorClusterManager endpointForClusterID:mtrDevice:callbackQueue:completionHandler:]_block_invoke.426
- __97-[HMMTRAccessoryServerBrowser removeAccessoryServer:fromDiscoveredAccessoryServerListWithReason:]_block_invoke.353
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.623
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.624
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.626
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.629
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.636
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.637
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke_2.633
- __Block_byref_object_copy_.10647
- __Block_byref_object_copy_.11437
- __Block_byref_object_copy_.12055
- __Block_byref_object_copy_.12737
- __Block_byref_object_copy_.12891
- __Block_byref_object_copy_.2100
- __Block_byref_object_copy_.3600
- __Block_byref_object_copy_.3903
- __Block_byref_object_copy_.4973
- __Block_byref_object_copy_.6145
- __Block_byref_object_copy_.8024
- __Block_byref_object_copy_.8400
- __Block_byref_object_copy_.9642
- __Block_byref_object_dispose_.10648
- __Block_byref_object_dispose_.11438
- __Block_byref_object_dispose_.12056
- __Block_byref_object_dispose_.12738
- __Block_byref_object_dispose_.12892
- __Block_byref_object_dispose_.2101
- __Block_byref_object_dispose_.3601
- __Block_byref_object_dispose_.3904
- __Block_byref_object_dispose_.4974
- __Block_byref_object_dispose_.6146
- __Block_byref_object_dispose_.8025
- __Block_byref_object_dispose_.8401
- __Block_byref_object_dispose_.9643
- ___113-[HMMTRSystemCommissionerPairingManager retrievePreferredThreadCredentialsOrCreateWithDataset:completionHandler:]_block_invoke
- ___132-[HMMTRSystemCommissionerPairingManager updateThreadCredentialManagementEnabled:forSystemCommissionerPairingUUID:completionHandler:]_block_invoke
- ___45-[HMMTRVendorMetadataFileStore timerDidFire:]_block_invoke
- ___47-[HMMTRAnnounceOtaSchedulerTimer timerDidFire:]_block_invoke
- ___50-[HMMTRVendorMetadataFileStore fetchCloudMetadata]_block_invoke
- ___56-[HMMTRVendorMetadataFileStore cancelCloudMetadataFetch]_block_invoke
- ___57-[HMMTRVendorMetadataFileStore attemptCloudMetadataFetch]_block_invoke
- ___64-[HMMTRVendorMetadataFileStore _handleCloudMetadataFetchFailure]_block_invoke
- ___69-[HMMTRVendorMetadataFileStore _prepopulateCacheForKnownAccessories:]_block_invoke
- ___82-[HMMTRAccessoryServerBrowser _discriminator:vendorID:productID:CM:fromTXTRecord:]_block_invoke
- ___86-[HMMTRVendorMetadataFileStore _retrieveVendorMetadataForVendorID:productID:metadata:]_block_invoke
- ___94-[HMMTRAccessoryServerBrowser _handleAddOrUpdateWithDiscriminator:vendorID:productID:overBLE:]_block_invoke
- ___block_descriptor_48_e8_32s40s_e31_v24?0"NSNumber"8"NSNumber"16l
- ___block_descriptor_65_e8_32s40s48s56s_e5_v8?0l
- ___block_descriptor_65_e8_32s40s48s_e5_v8?0l
- ___block_descriptor_67_e8_32s40s48s56s_e5_v8?0l
- __block_literal_global.10111
- __block_literal_global.10428
- __block_literal_global.10504
- __block_literal_global.111
- __block_literal_global.11136
- __block_literal_global.1123
- __block_literal_global.1141
- __block_literal_global.11694
- __block_literal_global.11874
- __block_literal_global.12095
- __block_literal_global.122
- __block_literal_global.12230
- __block_literal_global.12360
- __block_literal_global.12576
- __block_literal_global.1258
- __block_literal_global.1366
- __block_literal_global.1524
- __block_literal_global.1581
- __block_literal_global.1670
- __block_literal_global.1925
- __block_literal_global.2219
- __block_literal_global.2274
- __block_literal_global.2321
- __block_literal_global.2408
- __block_literal_global.2767
- __block_literal_global.2891
- __block_literal_global.3047
- __block_literal_global.3361
- __block_literal_global.348
- __block_literal_global.3505
- __block_literal_global.3534
- __block_literal_global.361
- __block_literal_global.3628
- __block_literal_global.364.9583
- __block_literal_global.3795
- __block_literal_global.3993
- __block_literal_global.4143
- __block_literal_global.4265
- __block_literal_global.441
- __block_literal_global.4752
- __block_literal_global.5071
- __block_literal_global.5361
- __block_literal_global.5497
- __block_literal_global.5600
- __block_literal_global.562
- __block_literal_global.564
- __block_literal_global.567
- __block_literal_global.581
- __block_literal_global.5859
- __block_literal_global.603
- __block_literal_global.6033
- __block_literal_global.62
- __block_literal_global.6286
- __block_literal_global.632
- __block_literal_global.6415
- __block_literal_global.6553
- __block_literal_global.6662
- __block_literal_global.6696
- __block_literal_global.6717
- __block_literal_global.6968
- __block_literal_global.6981
- __block_literal_global.7075
- __block_literal_global.7169
- __block_literal_global.7263
- __block_literal_global.7366
- __block_literal_global.7460
- __block_literal_global.7599
- __block_literal_global.7742
- __block_literal_global.7848
- __block_literal_global.7925
- __block_literal_global.8228
- __block_literal_global.83
- __block_literal_global.8412
- __block_literal_global.8759
- __block_literal_global.88
- __block_literal_global.8881
- __block_literal_global.891
- __block_literal_global.9016
- __block_literal_global.903
- __block_literal_global.914
- __block_literal_global.923
- __block_literal_global.961
- __block_literal_global.9666
- _isFeatureMatterHRAPDeviceTypesEnabled
- _isFeatureMatterHRAPDeviceTypesEnabledForTests
- _isFeatureMatterRVCEnabled
- _isFeatureMatterRVCEnabledForTests
- _objc_msgSend$_addProductInfoToMetadata:accessories:
- _objc_msgSend$_addVendorInfoToMetadata:accessories:
- _objc_msgSend$_discriminator:vendorID:productID:CM:fromTXTRecord:
- _objc_msgSend$_handleAddOrUpdateWithDiscriminator:vendorID:productID:overBLE:
- _objc_msgSend$_handleBonjourAddOrUpdateWithDiscriminator:vendorID:productID:
- _objc_msgSend$_handleCloudMetadataFetchFailure
- _objc_msgSend$_handleCloudMetadataFetchSuccess
- _objc_msgSend$_prepopulateCacheForKnownAccessories:
- _objc_msgSend$_processSupportedAccessories:
- _objc_msgSend$_retrievePreferredThreadCredentialsOrCreateWithDataset:
- _objc_msgSend$_retrieveVendorMetadataForVendorID:productID:metadata:
- _objc_msgSend$_saveMetadata:
- _objc_msgSend$_updateThreadCredentialManagementEnabled:forSystemCommissionerPairingUUID:completionHandler:
- _objc_msgSend$attemptCloudMetadataFetch
- _objc_msgSend$copyVendorDetailsFromVendor:
- _objc_msgSend$dclCacheAvailable
- _objc_msgSend$forAllPairedMatterServersFetchVidPid:
- _objc_msgSend$fromUARPSupportedAccessory:
- _objc_msgSend$getBatchedSupportedAccessories:assetLocationType:
- _objc_msgSend$init:server:nodeID:endpoint:queue:
- _objc_msgSend$initWithFileURL:uarpController:fileManager:preferences:
- _objc_msgSend$invalid
- _objc_msgSend$overrideMetadata
- _objc_msgSend$readAttributeMinSetpointDeadBandWithParams:
- _objc_msgSend$removeAllGetters
- _objc_msgSend$rendezvousInformation
- _objc_msgSend$setDclCacheAvailable:
- _objc_msgSend$setInvalid:
- _objc_msgSend$setReadEndpointInformation:
- _objc_msgSend$staticMetadata
- _objc_msgSend$staticMetadataFileURL
- _objc_msgSend$threadCredentialManagementEnabledForSystemCommissionerFabricNode:
- _objc_msgSend$threadCredentialManagementEndpointForSystemCommissionerFabricNode:
- _objc_msgSend$vendAccessoryServerWithNodeID:setupCode:discriminator:category:vendorID:productID:serialNumber:firmwareRevision:
- _objc_msgSend$vendorMetadataCache
- _objc_retainAutoreleaseReturnValue
- logCategory._hmf_once_t0.2273
- logCategory._hmf_once_t0.3504
- logCategory._hmf_once_t0.6032
- logCategory._hmf_once_t0.6695
- logCategory._hmf_once_t1.5496
- logCategory._hmf_once_t10.12575
- logCategory._hmf_once_t10.1523
- logCategory._hmf_once_t10.6285
- logCategory._hmf_once_t123
- logCategory._hmf_once_t13.3627
- logCategory._hmf_once_t13.3992
- logCategory._hmf_once_t14.1275
- logCategory._hmf_once_t14.6980
- logCategory._hmf_once_t14.7074
- logCategory._hmf_once_t14.7168
- logCategory._hmf_once_t14.7365
- logCategory._hmf_once_t14.7459
- logCategory._hmf_once_t14.7598
- logCategory._hmf_once_t199
- logCategory._hmf_once_t2.10503
- logCategory._hmf_once_t2.5599
- logCategory._hmf_once_t2.6661
- logCategory._hmf_once_t2.7741
- logCategory._hmf_once_t20.12229
- logCategory._hmf_once_t26.7262
- logCategory._hmf_once_t3.1365
- logCategory._hmf_once_t31.12359
- logCategory._hmf_once_t38
- logCategory._hmf_once_t4.4142
- logCategory._hmf_once_t4.7847
- logCategory._hmf_once_t40.8411
- logCategory._hmf_once_t59
- logCategory._hmf_once_t6.2407
- logCategory._hmf_once_t6.4264
- logCategory._hmf_once_t8.11873
- logCategory._hmf_once_v1.2275
- logCategory._hmf_once_v1.3506
- logCategory._hmf_once_v1.6034
- logCategory._hmf_once_v1.6697
- logCategory._hmf_once_v11.12577
- logCategory._hmf_once_v11.1525
- logCategory._hmf_once_v11.6287
- logCategory._hmf_once_v124
- logCategory._hmf_once_v14.3629
- logCategory._hmf_once_v14.3994
- logCategory._hmf_once_v15.1276
- logCategory._hmf_once_v15.6982
- logCategory._hmf_once_v15.7076
- logCategory._hmf_once_v15.7170
- logCategory._hmf_once_v15.7367
- logCategory._hmf_once_v15.7461
- logCategory._hmf_once_v15.7600
- logCategory._hmf_once_v2.5498
- logCategory._hmf_once_v200
- logCategory._hmf_once_v21.12231
- logCategory._hmf_once_v27.7264
- logCategory._hmf_once_v3.10505
- logCategory._hmf_once_v3.5601
- logCategory._hmf_once_v3.6663
- logCategory._hmf_once_v3.7743
- logCategory._hmf_once_v32.12361
- logCategory._hmf_once_v39
- logCategory._hmf_once_v4.1367
- logCategory._hmf_once_v41.8413
- logCategory._hmf_once_v5.4144
- logCategory._hmf_once_v5.7849
- logCategory._hmf_once_v60
- logCategory._hmf_once_v7.2409
- logCategory._hmf_once_v7.4266
- logCategory._hmf_once_v9.11875

```

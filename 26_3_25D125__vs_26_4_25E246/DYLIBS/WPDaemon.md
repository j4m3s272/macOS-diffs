## WPDaemon

> `/System/Library/PrivateFrameworks/WPDaemon.framework/Versions/A/WPDaemon`

```diff

-193.9.0.2.0
-  __TEXT.__text: 0x5ddb8
-  __TEXT.__auth_stubs: 0x660
-  __TEXT.__objc_methlist: 0x3ff4
-  __TEXT.__cstring: 0x4118
+194.26.1.0.1
+  __TEXT.__text: 0x5cec8
+  __TEXT.__auth_stubs: 0x650
+  __TEXT.__objc_methlist: 0x3ffc
+  __TEXT.__cstring: 0x416f
   __TEXT.__const: 0x1c0
-  __TEXT.__oslogstring: 0x96d9
-  __TEXT.__gcc_except_tab: 0x1514
-  __TEXT.__unwind_info: 0x1c40
-  __TEXT.__objc_classname: 0x35f
-  __TEXT.__objc_methname: 0x9a9f
+  __TEXT.__oslogstring: 0x96dc
+  __TEXT.__gcc_except_tab: 0x138c
+  __TEXT.__unwind_info: 0x1d38
+  __TEXT.__objc_classname: 0x360
+  __TEXT.__objc_methname: 0x9b2d
   __TEXT.__objc_methtype: 0x1609
-  __TEXT.__objc_stubs: 0x78e0
-  __DATA_CONST.__got: 0x448
+  __TEXT.__objc_stubs: 0x7920
+  __DATA_CONST.__got: 0x450
   __DATA_CONST.__const: 0x2a0
   __DATA_CONST.__objc_classlist: 0xe8
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x25d0
+  __DATA_CONST.__objc_selrefs: 0x25e0
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0xd0
   __DATA_CONST.__objc_arraydata: 0x2c0
-  __AUTH_CONST.__auth_got: 0x340
+  __AUTH_CONST.__auth_got: 0x338
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x7040
-  __AUTH_CONST.__cfstring: 0x3220
-  __AUTH_CONST.__objc_const: 0x8000
-  __AUTH_CONST.__objc_intobj: 0x120
+  __AUTH_CONST.__cfstring: 0x3240
+  __AUTH_CONST.__objc_const: 0x8030
+  __AUTH_CONST.__objc_intobj: 0x138
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH.__objc_data: 0xf0
-  __DATA.__objc_ivar: 0x4dc
+  __DATA.__objc_ivar: 0x4e0
   __DATA.__data: 0x5a0
   __DATA.__bss: 0x4
   __DATA_DIRTY.__objc_data: 0x820

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: FC3670D4-5F67-3CFE-9A8D-D964E71B51E5
-  Functions: 3165
-  Symbols:   6114
+  UUID: 15BA132E-A15B-3479-A14F-84799B11E5EA
+  Functions: 3178
+  Symbols:   6158
   CStrings:  0
 
Symbols:
+ -[WPScanRequest heySiriElectionEndTimeNsec]
+ -[WPScanRequest setHeySiriElectionEndTimeNsec:]
+ GCC_except_table183
+ GCC_except_table374
+ OBJC_IVAR_$_WPScanRequest._heySiriElectionEndTimeNsec
+ _CBCentralManagerScanOptionHeySiriElectionEndTimeNsec
+ _OUTLINED_FUNCTION_20
+ _OUTLINED_FUNCTION_21
+ _OUTLINED_FUNCTION_22
+ _OUTLINED_FUNCTION_23
+ __20-[WPDClient destroy]_block_invoke.592
+ __24+[WPDManager initialize]_block_invoke.123
+ __24-[WPDConnection dealloc]_block_invoke.125
+ __24-[WPDPipeManager update]_block_invoke.776
+ __24-[WPDPipeManager update]_block_invoke.777
+ __24-[WPDScanManager update]_block_invoke.403
+ __24-[WPDScanManager update]_block_invoke.406
+ __24-[WPDScanManager update]_block_invoke.409
+ __24-[WPDScanManager update]_block_invoke.412
+ __24-[WPDZoneManager update]_block_invoke.171
+ __26-[WPDClient destroy_async]_block_invoke.599
+ __26-[WPDClient stopScanning:]_block_invoke.771
+ __27-[WPDClient tickleMachPort]_block_invoke.573
+ __28-[WPDClient setupConnection]_block_invoke.583
+ __28-[WPDClient setupConnection]_block_invoke.583.cold.1
+ __28-[WPDClient setupConnection]_block_invoke_2.584
+ __28-[WPDaemonServer addClient:]_block_invoke.244
+ __28-[WPDaemonServer addClient:]_block_invoke.248
+ __29-[WPDClient sendTestRequest:]_block_invoke.996
+ __29-[WPDClient stopAdvertising:]_block_invoke.664
+ __29-[WPDaemonServer initClients]_block_invoke.222
+ __29-[WPDaemonServer updateState]_block_invoke.235
+ __30+[WPDClient generateStateDump]_block_invoke.471
+ __30-[WPDClient discoveredDevice:]_block_invoke.694
+ __30-[WPDClient startAdvertising:]_block_invoke.619
+ __30-[WPDaemonServer initManagers]_block_invoke.210
+ __30-[WPDaemonServer initManagers]_block_invoke.210.cold.1
+ __30-[WPDaemonServer initManagers]_block_invoke.210.cold.2
+ __31-[WPDAdvertisingManager update]_block_invoke.492
+ __31-[WPDClient createdConnection:]_block_invoke.892
+ __31-[WPDClient discoveredDevices:]_block_invoke.700
+ __31-[WPDScanManager updateScanner]_block_invoke.417
+ __31-[WPDZoneManager updateScanner]_block_invoke.232
+ __31-[WPDZoneManager updateScanner]_block_invoke.236
+ __31-[WPDaemonServer removeClient:]_block_invoke.262
+ __32-[WPDClient disconnectFromPeer:]_block_invoke.868
+ __32-[WPDClient stopScanning_async:]_block_invoke.783
+ __32-[WPDZoneManager exitTimerFired]_block_invoke.247
+ __32-[WPDZoneManager exitTimerFired]_block_invoke.247.cold.1
+ __32-[WPDZoneManager startExitTimer]_block_invoke.242
+ __33-[WPDClient anyDiscoveredDevice:]_block_invoke.703
+ __33-[WPDClient startScanning_async:]_block_invoke.717
+ __33-[WPDClient startScanning_async:]_block_invoke.723
+ __33-[WPDClient startScanning_async:]_block_invoke.729
+ __33-[WPDClient startScanning_async:]_block_invoke.735
+ __33-[WPDClient startScanning_async:]_block_invoke.750.cold.1
+ __33-[WPDClient startScanning_async:]_block_invoke.750.cold.2
+ __33-[WPDClient startScanning_async:]_block_invoke.756
+ __33-[WPDClient startScanning_async:]_block_invoke.756.cold.1
+ __33-[WPDClient startScanning_async:]_block_invoke.756.cold.2
+ __33-[WPDClient startScanning_async:]_block_invoke.756.cold.3
+ __33-[WPDClient startScanning_async:]_block_invoke.763
+ __33-[WPDClient startScanning_async:]_block_invoke_2.757
+ __33-[WPDPipeManager channelHasData:]_block_invoke.830
+ __33-[WPDPipeManager channelHasData:]_block_invoke.834
+ __33-[WPDPipeManager channelHasData:]_block_invoke_2.831
+ __33-[WPDScanManager updateScanRules]_block_invoke.292
+ __33-[WPDScanManager updateScanRules]_block_invoke.297
+ __33-[WPDScanManager updateScanRules]_block_invoke.307
+ __33-[WPDScanManager updateScanRules]_block_invoke.309
+ __33-[WPDScanManager updateScanRules]_block_invoke.316
+ __33-[WPDScanManager updateScanRules]_block_invoke.319
+ __33-[WPDScanManager updateScanRules]_block_invoke.321
+ __33-[WPDScanManager updateScanRules]_block_invoke_2.320
+ __33-[WPDScanManager updateScanRules]_block_invoke_2.322
+ __33-[WPDScanManager updateScanRules]_block_invoke_3.323
+ __34-[WPDClient verifyApprovedUseCase]_block_invoke.466
+ __34-[WPDConnection sendDataToCentral]_block_invoke.248
+ __34-[WPDPipeManager sendChannelData:]_block_invoke.819
+ __35-[WPDClient stopAdvertising_async:]_block_invoke.673
+ __35-[WPDObjectDiscoveryManager update]_block_invoke.157
+ __35-[WPDScanManager addSpyScanClient:]_block_invoke.168
+ __35-[WPDScanManager isScannerTestMode]_block_invoke.238
+ __35-[WPDaemonServer generateStateDump]_block_invoke.296
+ __35-[WPDaemonServer generateStateDump]_block_invoke.300
+ __35-[WPDaemonServer generateStateDump]_block_invoke.314
+ __35-[WPDaemonServer getClientForUUID:]_block_invoke.229
+ __36-[WPDClient disconnectedPeer:error:]_block_invoke.873
+ __36-[WPDClient disconnectedPeer:error:]_block_invoke.879
+ __36-[WPDClient startAdvertising_async:]_block_invoke.622
+ __36-[WPDClient startAdvertising_async:]_block_invoke.632.cold.1
+ __36-[WPDClient startAdvertising_async:]_block_invoke.632.cold.2
+ __36-[WPDClient startAdvertising_async:]_block_invoke.638
+ __36-[WPDClient startAdvertising_async:]_block_invoke.638.cold.1
+ __36-[WPDClient startAdvertising_async:]_block_invoke.638.cold.2
+ __36-[WPDClient startAdvertising_async:]_block_invoke.638.cold.3
+ __36-[WPDClient startAdvertising_async:]_block_invoke.645
+ __36-[WPDClient startAdvertising_async:]_block_invoke.651
+ __36-[WPDClient startAdvertising_async:]_block_invoke.659
+ __36-[WPDClient startAdvertising_async:]_block_invoke_2.639
+ __36-[WPDPipeManager sendAck:errorCode:]_block_invoke.706
+ __36-[WPDScanManager heySiriScanActive:]_block_invoke.249
+ __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.229
+ __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.229.cold.1
+ __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.229.cold.2
+ __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.229.cold.3
+ __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.233
+ __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.239
+ __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.239.cold.1
+ __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.246
+ __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.246.cold.1
+ __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.246.cold.2
+ __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.246.cold.3
+ __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.250
+ __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.254
+ __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.261
+ __36-[WPDSearchPartyAgent initSPObjects]_block_invoke_2.230
+ __36-[WPDSearchPartyAgent initSPObjects]_block_invoke_2.240
+ __36-[WPDSearchPartyAgent initSPObjects]_block_invoke_2.247
+ __36-[WPDaemonServer SetupSignalHandler]_block_invoke.164
+ __37-[WPDConnection sendDataToPeripheral]_block_invoke.268
+ __37-[WPDPipeManager pipeInfo:forClient:]_block_invoke.498
+ __37-[WPDPipeManager stream:handleEvent:]_block_invoke.562
+ __37-[WPDPipeManager stream:handleEvent:]_block_invoke.572
+ __37-[WPDPipeManager stream:handleEvent:]_block_invoke_2.563
+ __38-[WPDScanManager removeSpyScanClient:]_block_invoke.173
+ __38-[WPDaemonServer dumpDaemonStateAsync]_block_invoke.321
+ __39-[WPDClient connectToPeer:withOptions:]_block_invoke.832
+ __39-[WPDClient connectedDeviceOverLEPipe:]_block_invoke.854
+ __39-[WPDPendingCompletions addCompletion:]_block_invoke.129
+ __39-[WPDPipeManager writeDataToPipe:pipe:]_block_invoke.750
+ __40-[WPDAdvertisingManager initWithServer:]_block_invoke.196
+ __40-[WPDAdvertisingManager initWithServer:]_block_invoke.202
+ __40-[WPDClient startScanning:withDispatch:]_block_invoke.711
+ __40-[WPDScanManager assertCBDiscoveryScan:]_block_invoke.228
+ __40-[WPDScanManager assertCBDiscoveryScan:]_block_invoke.235
+ __40-[WPDSearchPartyAgent generateStateDump]_block_invoke.218
+ __41-[WPDAdvertisingManager advertisingRules]_block_invoke.425
+ __41-[WPDAdvertisingManager advertisingRules]_block_invoke.437
+ __41-[WPDAdvertisingManager advertisingRules]_block_invoke.444
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.347
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.356
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.368
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.372
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.379
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.379.cold.1
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.379.cold.2
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.383
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.389
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.389.cold.1
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.389.cold.2
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.393
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.399
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.399.cold.1
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.406
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke_2.359
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke_2.380
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke_2.390
+ __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke_2.400
+ __41-[WPDState updateWithManager:Completion:]_block_invoke.131
+ __41-[WPDState updateWithManager:Completion:]_block_invoke.136
+ __41-[WPDaemonServer initWithCBStackAdaptor:]_block_invoke.178
+ __41-[WPDaemonServer initWithCBStackAdaptor:]_block_invoke.188
+ __41-[WPDaemonServer initWithCBStackAdaptor:]_block_invoke.188.cold.1
+ __41-[WPDaemonServer initWithCBStackAdaptor:]_block_invoke.188.cold.2
+ __41-[WPDaemonServer initWithCBStackAdaptor:]_block_invoke.193
+ __41-[WPDaemonServer initWithCBStackAdaptor:]_block_invoke.197
+ __42-[PipeDataTransfer generateSequenceNumber]_block_invoke.146
+ __42-[WPDClient initWithXPCConnection:server:]_block_invoke.486
+ __42-[WPDClient initWithXPCConnection:server:]_block_invoke.492
+ __42-[WPDClient initWithXPCConnection:server:]_block_invoke.492.cold.1
+ __42-[WPDClient initWithXPCConnection:server:]_block_invoke.492.cold.2
+ __42-[WPDScanManager clearExistingConnections]_block_invoke.396
+ __43-[WPDScanManager addScanRequest:forClient:]_block_invoke.200
+ __43-[WPDScanManager addScanRequest:forClient:]_block_invoke.204
+ __44-[WPDAdvertisingData addAdvertisingRequest:]_block_invoke.129
+ __44-[WPDObjectDiscoveryClient sendTestRequest:]_block_invoke.252
+ __44-[WPDObjectDiscoveryClient startSPBeaconing]_block_invoke.194
+ __44-[WPDObjectDiscoveryClient stopAdvertising:]_block_invoke.230
+ __44-[WPDObjectDiscoveryClient stopAdvertising:]_block_invoke.239
+ __44-[WPDPendingCompletions completeID:success:]_block_invoke.140
+ __44-[WPDPipeManager receivedAck:data:dataSize:]_block_invoke.665
+ __44-[WPDPipeManager receivedAck:data:dataSize:]_block_invoke.671
+ __44-[WPDPipeManager receivedAck:data:dataSize:]_block_invoke.678
+ __44-[WPDPipeManager receivedAck:data:dataSize:]_block_invoke_2.672
+ __44-[WPDSearchPartyAgent updateTestBeaconKeys:]_block_invoke.296
+ __44-[WPDZoneManager unregisterZones:forClient:]_block_invoke.285
+ __45-[WPDAdvertisingManager heySiriAdvertActive:]_block_invoke.470
+ __45-[WPDAdvertisingManager isAdvertiserTestMode]_block_invoke.459
+ __45-[WPDClient clearDuplicateFilterCache_async:]_block_invoke.797
+ __45-[WPDObjectDiscoveryClient generateStateDump]_block_invoke.168
+ __45-[WPDObjectDiscoveryClient startAdvertising:]_block_invoke.203
+ __45-[WPDObjectDiscoveryClient startAdvertising:]_block_invoke.210
+ __45-[WPDObjectDiscoveryClient startAdvertising:]_block_invoke.222
+ __45-[WPDObjectDiscoveryClient updateSPBeaconing]_block_invoke.188
+ __45-[WPDObjectDiscoveryManager updateAdvertiser]_block_invoke.201
+ __45-[WPDPipeManager invalidatePipeInfo:forPeer:]_block_invoke.850
+ __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke.437
+ __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke.441
+ __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke.447
+ __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke.451
+ __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke.461
+ __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke.465
+ __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke.472
+ __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke.473
+ __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke_2.469
+ __45-[WPDPipeManager sendRemainingData:wpClient:]_block_invoke.729
+ __45-[WPDScanManager reconcileScanRule:withRule:]_block_invoke.254
+ __45-[WPDScanManager reconcileScanRule:withRule:]_block_invoke.254.cold.1
+ __45-[WPDScanManager reconcileScanRule:withRule:]_block_invoke.254.cold.2
+ __45-[WPDScanManager reconcileScanRule:withRule:]_block_invoke.259
+ __45-[WPDSearchPartyAgent rollKeysWithRequestID:]_block_invoke.266.cold.1
+ __45-[WPDSearchPartyAgent rollKeysWithRequestID:]_block_invoke.266.cold.2
+ __45-[WPDSearchPartyAgent rollKeysWithRequestID:]_block_invoke.266.cold.3
+ __45-[WPDSearchPartyAgent rollKeysWithRequestID:]_block_invoke.266.cold.4
+ __45-[WPDSearchPartyAgent rollKeysWithRequestID:]_block_invoke.269
+ __45-[WPDSearchPartyAgent rollKeysWithRequestID:]_block_invoke.282
+ __46+[WPDSearchPartyAgent spBeaconKeyFromTestKey:]_block_invoke.322
+ __46-[WPDAdvertisingManager setupStackAdvertiser:]_block_invoke.339
+ __46-[WPDAdvertisingManager setupStackAdvertiser:]_block_invoke_2.340
+ __46-[WPDConnection peripheral:didModifyServices:]_block_invoke.202
+ __46-[WPDPipeManager receivedError:data:dataSize:]_block_invoke.686
+ __46-[WPDPipeManager receivedError:data:dataSize:]_block_invoke.695
+ __46-[WPDScanManager removeScanRequest:forClient:]_block_invoke.215
+ __47-[WPDPipeManager unregisterEndpoint:forClient:]_block_invoke.423
+ __48-[WPDAdvertisingManager removeServiceForClient:]_block_invoke.294
+ __48-[WPDClient advertisingStoppedOfType:withError:]_block_invoke.684
+ __48-[WPDClient notifyClientStateChange:Restricted:]_block_invoke.689
+ __48-[WPDConnection peripheral:didDiscoverServices:]_block_invoke.155
+ __48-[WPDConnection peripheral:didDiscoverServices:]_block_invoke.163
+ __48-[WPDConnection peripheral:didDiscoverServices:]_block_invoke.163.cold.1
+ __48-[WPDConnection peripheral:didDiscoverServices:]_block_invoke.163.cold.2
+ __48-[WPDPipeManager receivedPayload:data:dataSize:]_block_invoke.635
+ __48-[WPDPipeManager receivedPayload:data:dataSize:]_block_invoke.635.cold.1
+ __48-[WPDPipeManager receivedPayload:data:dataSize:]_block_invoke.645
+ __48-[WPDPipeManager receivedPayload:data:dataSize:]_block_invoke_2.636
+ __49-[WPDScanManager scanOptionsChanged:ForRequests:]_block_invoke.339
+ __49-[WPDScanManager scanOptionsChanged:ForRequests:]_block_invoke.342
+ __49-[WPDScanManager scanOptionsChanged:ForRequests:]_block_invoke.345
+ __49-[WPDScanManager scanOptionsChanged:ForRequests:]_block_invoke.348
+ __49-[WPDScanManager scanOptionsChanged:ForRequests:]_block_invoke.351
+ __49-[WPDScanManager scanOptionsChanged:ForRequests:]_block_invoke.354
+ __49-[WPDScanManager startTrackingPeripheral:ofType:]_block_invoke.516
+ __49-[WPDState coalesceState:Restricted:UpdateCache:]_block_invoke.142
+ __50-[WPDObjectDiscoveryManager advertOptionsChanged:]_block_invoke.165
+ __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.196.cold.1
+ __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.196.cold.2
+ __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.196.cold.3
+ __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.196.cold.4
+ __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.196.cold.5
+ __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.196.cold.6
+ __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.196.cold.7
+ __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.196.cold.8
+ __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.196.cold.9
+ __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.208
+ __51-[WPDScanManager addPeerTrackingRequest:forClient:]_block_invoke.474
+ __51-[WPDScanManager addPeerTrackingRequest:forClient:]_block_invoke.486
+ __51-[WPDScanManager addPeerTrackingRequest:forClient:]_block_invoke.492
+ __51-[WPDZoneManager addZoneTrackingRequest:forClient:]_block_invoke.267
+ __51-[WPDZoneManager addZoneTrackingRequest:forClient:]_block_invoke.274
+ __52-[WPDPipeManager receivedVersionInfo:data:dataSize:]_block_invoke.597
+ __53-[WPDPipeManager scalablePipeManager:pipeDidConnect:]_block_invoke.786
+ __53-[WPDPipeManager scalablePipeManager:pipeDidConnect:]_block_invoke.786.cold.1
+ __53-[WPDPipeManager scalablePipeManager:pipeDidConnect:]_block_invoke.786.cold.2
+ __53-[WPDPipeManager scalablePipeManager:pipeDidConnect:]_block_invoke.798
+ __53-[WPDPipeManager scalablePipeManager:pipeDidConnect:]_block_invoke.802
+ __53-[WPDScanManager removeConflictingRequest:forClient:]_block_invoke.178
+ __53-[WPDScanManager removeConflictingRequest:forClient:]_block_invoke.188
+ __54-[WPDAdvertisingManager heySiriAdvertActiveAllDevices]_block_invoke.475
+ __54-[WPDClient connectedDevice:withError:shouldDiscover:]_block_invoke.846
+ __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.566.cold.1
+ __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.566.cold.10
+ __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.566.cold.2
+ __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.566.cold.3
+ __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.566.cold.4
+ __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.566.cold.5
+ __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.566.cold.6
+ __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.566.cold.7
+ __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.566.cold.8
+ __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.566.cold.9
+ __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.587
+ __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.591
+ __54-[WPDScanManager clearDuplicateFilterCache:forClient:]_block_invoke.383
+ __54-[WPDScanManager clearDuplicateFilterCache:forClient:]_block_invoke.386
+ __54-[WPDScanManager logScanTypes:method:window:interval:]_block_invoke.378
+ __55-[WPDPipeManager handleIncomingPipeData:data:dataSize:]_block_invoke.586
+ __55-[WPDScanManager removePeripheralConnection:forClient:]_block_invoke.603.cold.1
+ __55-[WPDScanManager removePeripheralConnection:forClient:]_block_invoke.603.cold.2
+ __55-[WPDScanManager removePeripheralConnection:forClient:]_block_invoke.606
+ __56-[WPDClient sendDataToCharacteristic:inService:forPeer:]_block_invoke.936
+ __56-[WPDScanManager centralManager:didFailToScanWithError:]_block_invoke.463
+ __57-[WPDAdvertisingManager addAdvertisingRequest:forClient:]_block_invoke.313
+ __57-[WPDAdvertisingManager informClientsAdvertisingPending:]_block_invoke.480
+ __57-[WPDObjectDiscoveryClient initWithXPCConnection:server:]_block_invoke.155
+ __57-[WPDObjectDiscoveryClient initWithXPCConnection:server:]_block_invoke.155.cold.1
+ __57-[WPDObjectDiscoveryClient initWithXPCConnection:server:]_block_invoke.155.cold.2
+ __57-[WPDObjectDiscoveryClient initWithXPCConnection:server:]_block_invoke.159
+ __57-[WPDObjectDiscoveryClient initWithXPCConnection:server:]_block_invoke_2.156
+ __57-[WPDScanManager logScanRequests:method:window:interval:]_block_invoke.372
+ __57-[WPDScanManager removeAllPeerTrackingRequestsForClient:]_block_invoke.508
+ __57-[WPDZoneManager addSingleZoneTrackingRequest:forClient:]_block_invoke.254
+ __57-[WPDZoneManager addSingleZoneTrackingRequest:forClient:]_block_invoke.258
+ __57-[WPDZoneManager unregisterZonesForClient:updateScanner:]_block_invoke.293.cold.1
+ __57-[WPDZoneManager unregisterZonesForClient:updateScanner:]_block_invoke.299
+ __58-[WPDAdvertisingManager advertisingRulesCBStackAdvertiser]_block_invoke.455
+ __59-[WPDClient central:subscribed:toCharacteristic:inService:]_block_invoke.915
+ __59-[WPDPipeManager setConnectionInitiator:forPeer:forClient:]_block_invoke.483
+ __59-[WPDPipeManager setConnectionInitiator:forPeer:forClient:]_block_invoke.493
+ __59-[WPDScanManager centralManager:didFindPeripheral:forType:]_block_invoke.532
+ __59-[WPDScanManager centralManager:didLosePeripheral:forType:]_block_invoke.527
+ __60-[WPDConnection sendDataToCharacteristic:inService:forPeer:]_block_invoke.227
+ __60-[WPDConnection sendDataToCharacteristic:inService:forPeer:]_block_invoke.233
+ __61+[WPDObjectDiscoveryData objectDiscoveryReportFromAdvReport:]_block_invoke.153
+ __61+[WPDObjectDiscoveryData objectDiscoveryReportFromAdvReport:]_block_invoke.163
+ __61-[WPDScanManager connectToPeripheral:fromClient:withOptions:]_block_invoke.538
+ __61-[WPDScanManager connectToPeripheral:fromClient:withOptions:]_block_invoke.542
+ __61-[WPDScanManager connectToPeripheral:fromClient:withOptions:]_block_invoke.548
+ __62-[WPDClient discoverCharacteristicsAndServices:forPeripheral:]_block_invoke.923
+ __62-[WPDPipeManager scalablePipeManager:pipeDidDisconnect:error:]_block_invoke.842
+ __63-[WPDAdvertisingManager peripheralManager:didAddService:error:]_block_invoke.299
+ __63-[WPDObjectDiscoveryManager updateAdvertisingOptionsWithError:]_block_invoke.172
+ __63-[WPDObjectDiscoveryManager updateAdvertisingOptionsWithError:]_block_invoke.181
+ __63-[WPDSearchPartyAgent initWithQueue:beaconChange:tokensChange:]_block_invoke.187
+ __63-[WPDSearchPartyAgent initWithQueue:beaconChange:tokensChange:]_block_invoke.188
+ __64-[WPDAdvertisingManager addCharacteristic:forService:forClient:]_block_invoke.267
+ __64-[WPDAdvertisingManager addCharacteristic:forService:forClient:]_block_invoke.280
+ __64-[WPDAdvertisingManager addCharacteristic:forService:forClient:]_block_invoke.289
+ __65-[WPDClient registerWithDaemon:forProcess:machName:holdVouchers:]_block_invoke.524
+ __65-[WPDClient shouldSubscribe:toPeer:withCharacteristic:inService:]_block_invoke.899
+ __65-[WPDConnection peripheral:didWriteValueForCharacteristic:error:]_block_invoke.276
+ __66-[WPDConnection peripheral:didUpdateValueForCharacteristic:error:]_block_invoke.191
+ __66-[WPDPipeManager setPipeClientConnectionStatus:forPeer:forClient:]_block_invoke.478
+ __66-[WPDScanManager centralManager:didFailToConnectPeripheral:error:]_block_invoke.598
+ __67-[WPDAdvertisingManager peripheralManager:didReceiveWriteRequests:]_block_invoke.583
+ __67-[WPDConnection getCharacteristicWithUUID:inService:forPeripheral:]_block_invoke.281
+ __67-[WPDConnection getCharacteristicWithUUID:inService:forPeripheral:]_block_invoke.288
+ __67-[WPDObjectDiscoveryClient notifyClientObjectDiscoveryStateChange:]_block_invoke.244
+ __68-[WPDAdvertisingManager peripheralManagerDidStartAdvertising:error:]_block_invoke.503.cold.1
+ __68-[WPDAdvertisingManager peripheralManagerDidStartAdvertising:error:]_block_invoke.506
+ __68-[WPDAdvertisingManager peripheralManagerDidStartAdvertising:error:]_block_invoke_2.507
+ __68-[WPDAdvertisingManager peripheralManagerDidStartAdvertising:error:]_block_invoke_2.507.cold.1
+ __69-[WPDAdvertisingManager peripheralManagerIsReadyToUpdateSubscribers:]_block_invoke.588
+ __71-[WPDAdvertisingManager peripheralManager:didStopAdvertisingWithError:]_block_invoke.519
+ __71-[WPDAdvertisingManager peripheralManager:didStopAdvertisingWithError:]_block_invoke.529
+ __71-[WPDAdvertisingManager peripheralManager:didStopAdvertisingWithError:]_block_invoke.537
+ __71-[WPDConnection peripheral:didDiscoverCharacteristicsForService:error:]_block_invoke.168
+ __71-[WPDConnection peripheral:didDiscoverCharacteristicsForService:error:]_block_invoke.172
+ __72-[WPDObjectDiscoveryManager peripheralManagerDidStartAdvertising:error:]_block_invoke.219
+ __73-[WPDAdvertisingManager removeAdvertisingRequest:forClient:shouldUpdate:]_block_invoke.321
+ __73-[WPDAdvertisingManager removeAdvertisingRequest:forClient:shouldUpdate:]_block_invoke.321.cold.1
+ __74-[WPDPipeManager registerEndpoint:requireAck:requireEncryption:forClient:]_block_invoke.408
+ __74-[WPDPipeManager registerEndpoint:requireAck:requireEncryption:forClient:]_block_invoke.415
+ __74-[WPDScanManager removePeerTrackingRequest:checkZonesAvailable:forClient:]_block_invoke.497
+ __74-[WPDScanManager removePeerTrackingRequest:checkZonesAvailable:forClient:]_block_invoke.503
+ __75-[WPDObjectDiscoveryManager peripheralManager:didStopAdvertisingWithError:]_block_invoke.227
+ __76+[WPDManager initializeAdvDenylist:AdvAllowlist:ScanDenylist:ScanAllowlist:]_block_invoke.180
+ __78-[WPDAdvertisingManager addressChangeNotificationNeeded:advertiserTypeString:]_block_invoke.594
+ __78-[WPDConnection peripheral:didUpdateNotificationStateForCharacteristic:error:]_block_invoke.186
+ __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.422
+ __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.425
+ __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.432
+ __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.432.cold.1
+ __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.435
+ __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.445
+ __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.445.cold.1
+ __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.445.cold.2
+ __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.445.cold.3
+ __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.449
+ __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.455
+ __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke_2.446
+ __78-[WPDZoneManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.176
+ __78-[WPDZoneManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.183
+ __78-[WPDZoneManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.183.cold.1
+ __78-[WPDZoneManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.183.cold.2
+ __78-[WPDZoneManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.183.cold.3
+ __78-[WPDZoneManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.183.cold.4
+ __78-[WPDZoneManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.183.cold.5
+ __78-[WPDZoneManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.190
+ __79-[WPDAdvertisingManager addCharacteristic:Properties:Permissions:Service:Name:]_block_invoke.254
+ __79-[WPDAdvertisingManager addCharacteristic:Properties:Permissions:Service:Name:]_block_invoke.260
+ __80-[WPDAdvertisingManager peripheralManager:central:didSubscribeToCharacteristic:]_block_invoke.552
+ __80-[WPDAdvertisingManager peripheralManager:central:didSubscribeToCharacteristic:]_block_invoke.559
+ __81-[WPDClient updatedNotificationState:forCharacteristic:inService:withPeripheral:]_block_invoke.904
+ __83-[WPDScanManager disconnectFromPeripheral:withSubscribedCharacteristics:forClient:]_block_invoke.556
+ __84-[WPDAdvertisingManager peripheralManager:central:didUnsubscribeFromCharacteristic:]_block_invoke.573
+ ___block_descriptor_72_e8_32s40r48r56r64r_e30_v32?0"WPScanRequest"8Q16^B24l
+ ___copy_helper_block_e8_32s40r48r56r64r
+ ___destroy_helper_block_e8_32s40r48r56r64r
+ ___getCombinedAllowlist_block_invoke.361
+ __block_literal_global.1000
+ __block_literal_global.131
+ __block_literal_global.138
+ __block_literal_global.140
+ __block_literal_global.142
+ __block_literal_global.144
+ __block_literal_global.148
+ __block_literal_global.154
+ __block_literal_global.165
+ __block_literal_global.166
+ __block_literal_global.173
+ __block_literal_global.181
+ __block_literal_global.188
+ __block_literal_global.206
+ __block_literal_global.210
+ __block_literal_global.230
+ __block_literal_global.242
+ __block_literal_global.256
+ __block_literal_global.271
+ __block_literal_global.280
+ __block_literal_global.294
+ __block_literal_global.305
+ __block_literal_global.309
+ __block_literal_global.311
+ __block_literal_global.318
+ __block_literal_global.319
+ __block_literal_global.323
+ __block_literal_global.324
+ __block_literal_global.325
+ __block_literal_global.341
+ __block_literal_global.344
+ __block_literal_global.350
+ __block_literal_global.353
+ __block_literal_global.356
+ __block_literal_global.363
+ __block_literal_global.367
+ __block_literal_global.374
+ __block_literal_global.380
+ __block_literal_global.385
+ __block_literal_global.388
+ __block_literal_global.391
+ __block_literal_global.393
+ __block_literal_global.395
+ __block_literal_global.402
+ __block_literal_global.405
+ __block_literal_global.408
+ __block_literal_global.411
+ __block_literal_global.425
+ __block_literal_global.434
+ __block_literal_global.437
+ __block_literal_global.439
+ __block_literal_global.449
+ __block_literal_global.460
+ __block_literal_global.476
+ __block_literal_global.478
+ __block_literal_global.483
+ __block_literal_global.495
+ __block_literal_global.497
+ __block_literal_global.505
+ __block_literal_global.507
+ __block_literal_global.509
+ __block_literal_global.514
+ __block_literal_global.518
+ __block_literal_global.526
+ __block_literal_global.527
+ __block_literal_global.536
+ __block_literal_global.544
+ __block_literal_global.550
+ __block_literal_global.554
+ __block_literal_global.561
+ __block_literal_global.575
+ __block_literal_global.589
+ __block_literal_global.591
+ __block_literal_global.600
+ __block_literal_global.608
+ __block_literal_global.617
+ __block_literal_global.624
+ __block_literal_global.637
+ __block_literal_global.647
+ __block_literal_global.653
+ __block_literal_global.664
+ __block_literal_global.670
+ __block_literal_global.675
+ __block_literal_global.681
+ __block_literal_global.686
+ __block_literal_global.696
+ __block_literal_global.697
+ __block_literal_global.708
+ __block_literal_global.712
+ __block_literal_global.714
+ __block_literal_global.755
+ __block_literal_global.765
+ __block_literal_global.775
+ __block_literal_global.781
+ __block_literal_global.783
+ __block_literal_global.788
+ __block_literal_global.797
+ __block_literal_global.799
+ __block_literal_global.805
+ __block_literal_global.807
+ __block_literal_global.811
+ __block_literal_global.813
+ __block_literal_global.821
+ __block_literal_global.829
+ __block_literal_global.831
+ __block_literal_global.837
+ __block_literal_global.844
+ __block_literal_global.848
+ __block_literal_global.852
+ __block_literal_global.856
+ __block_literal_global.870
+ __block_literal_global.875
+ __block_literal_global.881
+ __block_literal_global.883
+ __block_literal_global.894
+ __block_literal_global.896
+ __block_literal_global.901
+ __block_literal_global.906
+ __block_literal_global.917
+ __block_literal_global.925
+ __block_literal_global.927
+ __block_literal_global.938
+ __block_literal_global.943
+ __block_literal_global.945
+ __block_literal_global.947
+ __block_literal_global.949
+ __block_literal_global.957
+ __block_literal_global.961
+ __block_literal_global.965
+ __block_literal_global.967
+ __block_literal_global.975
+ __block_literal_global.977
+ __block_literal_global.982
+ __block_literal_global.984
+ __block_literal_global.986
+ __block_literal_global.988
+ __block_literal_global.990
+ __block_literal_global.998
+ _objc_msgSend$heySiriElectionEndTimeNsec
+ _objc_msgSend$setHeySiriElectionEndTimeNsec:
+ _objc_msgSend$unsignedLongLongValue
- -[WPDScanManager shallStop]
- GCC_except_table184
- GCC_except_table375
- __20-[WPDClient destroy]_block_invoke.586
- __24+[WPDManager initialize]_block_invoke.117
- __24-[WPDConnection dealloc]_block_invoke.119
- __24-[WPDPipeManager update]_block_invoke.773
- __24-[WPDPipeManager update]_block_invoke.774
- __24-[WPDScanManager update]_block_invoke.399
- __24-[WPDScanManager update]_block_invoke.402
- __24-[WPDScanManager update]_block_invoke.405
- __24-[WPDScanManager update]_block_invoke.408
- __24-[WPDZoneManager update]_block_invoke.165
- __26-[WPDClient destroy_async]_block_invoke.593
- __26-[WPDClient stopScanning:]_block_invoke.768
- __27-[WPDClient tickleMachPort]_block_invoke.570
- __28-[WPDClient setupConnection]_block_invoke.580
- __28-[WPDClient setupConnection]_block_invoke.580.cold.1
- __28-[WPDClient setupConnection]_block_invoke_2.581
- __28-[WPDaemonServer addClient:]_block_invoke.241
- __28-[WPDaemonServer addClient:]_block_invoke.242
- __29-[WPDClient sendTestRequest:]_block_invoke.990
- __29-[WPDClient stopAdvertising:]_block_invoke.661
- __29-[WPDaemonServer initClients]_block_invoke.219
- __29-[WPDaemonServer updateState]_block_invoke.229
- __30+[WPDClient generateStateDump]_block_invoke.468
- __30-[WPDClient discoveredDevice:]_block_invoke.691
- __30-[WPDClient startAdvertising:]_block_invoke.616
- __30-[WPDaemonServer initManagers]_block_invoke.207
- __30-[WPDaemonServer initManagers]_block_invoke.207.cold.1
- __30-[WPDaemonServer initManagers]_block_invoke.207.cold.2
- __31-[WPDAdvertisingManager update]_block_invoke.483
- __31-[WPDClient createdConnection:]_block_invoke.883
- __31-[WPDClient discoveredDevices:]_block_invoke.697
- __31-[WPDScanManager updateScanner]_block_invoke.413
- __31-[WPDZoneManager updateScanner]_block_invoke.220
- __31-[WPDZoneManager updateScanner]_block_invoke.233
- __31-[WPDaemonServer removeClient:]_block_invoke.250
- __32-[WPDClient disconnectFromPeer:]_block_invoke.856
- __32-[WPDClient stopScanning_async:]_block_invoke.771
- __32-[WPDZoneManager exitTimerFired]_block_invoke.244
- __32-[WPDZoneManager exitTimerFired]_block_invoke.244.cold.1
- __32-[WPDZoneManager startExitTimer]_block_invoke.236
- __33-[WPDClient anyDiscoveredDevice:]_block_invoke.700
- __33-[WPDClient startScanning_async:]_block_invoke.714
- __33-[WPDClient startScanning_async:]_block_invoke.720
- __33-[WPDClient startScanning_async:]_block_invoke.726
- __33-[WPDClient startScanning_async:]_block_invoke.732
- __33-[WPDClient startScanning_async:]_block_invoke.738
- __33-[WPDClient startScanning_async:]_block_invoke.747.cold.1
- __33-[WPDClient startScanning_async:]_block_invoke.747.cold.2
- __33-[WPDClient startScanning_async:]_block_invoke.753.cold.1
- __33-[WPDClient startScanning_async:]_block_invoke.753.cold.2
- __33-[WPDClient startScanning_async:]_block_invoke.753.cold.3
- __33-[WPDClient startScanning_async:]_block_invoke.757
- __33-[WPDClient startScanning_async:]_block_invoke_2.754
- __33-[WPDPipeManager channelHasData:]_block_invoke.821
- __33-[WPDPipeManager channelHasData:]_block_invoke.831
- __33-[WPDPipeManager channelHasData:]_block_invoke_2.828
- __33-[WPDScanManager updateScanRules]_block_invoke.265
- __33-[WPDScanManager updateScanRules]_block_invoke.294
- __33-[WPDScanManager updateScanRules]_block_invoke.300
- __33-[WPDScanManager updateScanRules]_block_invoke.305
- __33-[WPDScanManager updateScanRules]_block_invoke.308
- __33-[WPDScanManager updateScanRules]_block_invoke.311
- __33-[WPDScanManager updateScanRules]_block_invoke.317
- __33-[WPDScanManager updateScanRules]_block_invoke_2.316
- __33-[WPDScanManager updateScanRules]_block_invoke_2.318
- __33-[WPDScanManager updateScanRules]_block_invoke_3.319
- __34-[WPDClient verifyApprovedUseCase]_block_invoke.460
- __34-[WPDConnection sendDataToCentral]_block_invoke.236
- __34-[WPDPipeManager sendChannelData:]_block_invoke.804
- __35-[WPDClient stopAdvertising_async:]_block_invoke.664
- __35-[WPDObjectDiscoveryManager update]_block_invoke.145
- __35-[WPDScanManager addSpyScanClient:]_block_invoke.165
- __35-[WPDScanManager isScannerTestMode]_block_invoke.235
- __35-[WPDaemonServer generateStateDump]_block_invoke.287
- __35-[WPDaemonServer generateStateDump]_block_invoke.297
- __35-[WPDaemonServer generateStateDump]_block_invoke.302
- __35-[WPDaemonServer getClientForUUID:]_block_invoke.226
- __36-[WPDClient disconnectedPeer:error:]_block_invoke.870
- __36-[WPDClient disconnectedPeer:error:]_block_invoke.876
- __36-[WPDClient startAdvertising_async:]_block_invoke.619
- __36-[WPDClient startAdvertising_async:]_block_invoke.623
- __36-[WPDClient startAdvertising_async:]_block_invoke.629.cold.1
- __36-[WPDClient startAdvertising_async:]_block_invoke.629.cold.2
- __36-[WPDClient startAdvertising_async:]_block_invoke.635.cold.1
- __36-[WPDClient startAdvertising_async:]_block_invoke.635.cold.2
- __36-[WPDClient startAdvertising_async:]_block_invoke.635.cold.3
- __36-[WPDClient startAdvertising_async:]_block_invoke.639
- __36-[WPDClient startAdvertising_async:]_block_invoke.648
- __36-[WPDClient startAdvertising_async:]_block_invoke.656
- __36-[WPDClient startAdvertising_async:]_block_invoke_2.636
- __36-[WPDPipeManager sendAck:errorCode:]_block_invoke.700
- __36-[WPDScanManager heySiriScanActive:]_block_invoke.246
- __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.226
- __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.226.cold.1
- __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.226.cold.2
- __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.226.cold.3
- __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.230
- __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.236
- __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.236.cold.1
- __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.243
- __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.243.cold.1
- __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.243.cold.2
- __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.243.cold.3
- __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.247
- __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.251
- __36-[WPDSearchPartyAgent initSPObjects]_block_invoke.255
- __36-[WPDSearchPartyAgent initSPObjects]_block_invoke_2.227
- __36-[WPDSearchPartyAgent initSPObjects]_block_invoke_2.237
- __36-[WPDSearchPartyAgent initSPObjects]_block_invoke_2.244
- __36-[WPDaemonServer SetupSignalHandler]_block_invoke.161
- __37-[WPDConnection sendDataToPeripheral]_block_invoke.256
- __37-[WPDPipeManager pipeInfo:forClient:]_block_invoke.495
- __37-[WPDPipeManager stream:handleEvent:]_block_invoke.520
- __37-[WPDPipeManager stream:handleEvent:]_block_invoke.563
- __37-[WPDPipeManager stream:handleEvent:]_block_invoke_2.560
- __38-[WPDScanManager removeSpyScanClient:]_block_invoke.170
- __38-[WPDaemonServer dumpDaemonStateAsync]_block_invoke.318
- __39-[WPDClient connectToPeer:withOptions:]_block_invoke.817
- __39-[WPDClient connectedDeviceOverLEPipe:]_block_invoke.848
- __39-[WPDPendingCompletions addCompletion:]_block_invoke.126
- __39-[WPDPipeManager writeDataToPipe:pipe:]_block_invoke.729
- __40-[WPDAdvertisingManager initWithServer:]_block_invoke.193
- __40-[WPDAdvertisingManager initWithServer:]_block_invoke.199
- __40-[WPDClient startScanning:withDispatch:]_block_invoke.708
- __40-[WPDScanManager assertCBDiscoveryScan:]_block_invoke.222
- __40-[WPDScanManager assertCBDiscoveryScan:]_block_invoke.229
- __40-[WPDSearchPartyAgent generateStateDump]_block_invoke.194
- __41-[WPDAdvertisingManager advertisingRules]_block_invoke.419
- __41-[WPDAdvertisingManager advertisingRules]_block_invoke.434
- __41-[WPDAdvertisingManager advertisingRules]_block_invoke.438
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.341
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.350
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.359
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.369
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.376
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.376.cold.1
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.376.cold.2
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.380
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.386
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.386.cold.1
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.386.cold.2
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.390
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.396
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.396.cold.1
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke.403
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke_2.356
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke_2.377
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke_2.387
- __41-[WPDAdvertisingManager updateAdvertiser]_block_invoke_2.397
- __41-[WPDState updateWithManager:Completion:]_block_invoke.128
- __41-[WPDState updateWithManager:Completion:]_block_invoke.133
- __41-[WPDaemonServer initWithCBStackAdaptor:]_block_invoke.175
- __41-[WPDaemonServer initWithCBStackAdaptor:]_block_invoke.185
- __41-[WPDaemonServer initWithCBStackAdaptor:]_block_invoke.185.cold.1
- __41-[WPDaemonServer initWithCBStackAdaptor:]_block_invoke.185.cold.2
- __41-[WPDaemonServer initWithCBStackAdaptor:]_block_invoke.190
- __41-[WPDaemonServer initWithCBStackAdaptor:]_block_invoke.194
- __42-[PipeDataTransfer generateSequenceNumber]_block_invoke.143
- __42-[WPDClient initWithXPCConnection:server:]_block_invoke.483
- __42-[WPDClient initWithXPCConnection:server:]_block_invoke.489
- __42-[WPDClient initWithXPCConnection:server:]_block_invoke.489.cold.1
- __42-[WPDClient initWithXPCConnection:server:]_block_invoke.489.cold.2
- __42-[WPDScanManager clearExistingConnections]_block_invoke.392
- __43-[WPDScanManager addScanRequest:forClient:]_block_invoke.194
- __43-[WPDScanManager addScanRequest:forClient:]_block_invoke.201
- __44-[WPDAdvertisingData addAdvertisingRequest:]_block_invoke.126
- __44-[WPDObjectDiscoveryClient sendTestRequest:]_block_invoke.246
- __44-[WPDObjectDiscoveryClient startSPBeaconing]_block_invoke.191
- __44-[WPDObjectDiscoveryClient stopAdvertising:]_block_invoke.224
- __44-[WPDObjectDiscoveryClient stopAdvertising:]_block_invoke.233
- __44-[WPDPendingCompletions completeID:success:]_block_invoke.131
- __44-[WPDPipeManager receivedAck:data:dataSize:]_block_invoke.647
- __44-[WPDPipeManager receivedAck:data:dataSize:]_block_invoke.668
- __44-[WPDPipeManager receivedAck:data:dataSize:]_block_invoke.672
- __44-[WPDPipeManager receivedAck:data:dataSize:]_block_invoke_2.669
- __44-[WPDSearchPartyAgent updateTestBeaconKeys:]_block_invoke.293
- __44-[WPDZoneManager unregisterZones:forClient:]_block_invoke.276
- __45-[WPDAdvertisingManager heySiriAdvertActive:]_block_invoke.467
- __45-[WPDAdvertisingManager isAdvertiserTestMode]_block_invoke.456
- __45-[WPDClient clearDuplicateFilterCache_async:]_block_invoke.785
- __45-[WPDObjectDiscoveryClient generateStateDump]_block_invoke.165
- __45-[WPDObjectDiscoveryClient startAdvertising:]_block_invoke.200
- __45-[WPDObjectDiscoveryClient startAdvertising:]_block_invoke.207
- __45-[WPDObjectDiscoveryClient startAdvertising:]_block_invoke.213
- __45-[WPDObjectDiscoveryClient updateSPBeaconing]_block_invoke.185
- __45-[WPDObjectDiscoveryManager updateAdvertiser]_block_invoke.198
- __45-[WPDPipeManager invalidatePipeInfo:forPeer:]_block_invoke.844
- __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke.425
- __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke.438
- __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke.444
- __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke.448
- __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke.452
- __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke.459
- __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke.469
- __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke.470
- __45-[WPDPipeManager sendData:forPeer:forClient:]_block_invoke_2.466
- __45-[WPDPipeManager sendRemainingData:wpClient:]_block_invoke.714
- __45-[WPDScanManager reconcileScanRule:withRule:]_block_invoke.251
- __45-[WPDScanManager reconcileScanRule:withRule:]_block_invoke.251.cold.1
- __45-[WPDScanManager reconcileScanRule:withRule:]_block_invoke.251.cold.2
- __45-[WPDScanManager reconcileScanRule:withRule:]_block_invoke.256
- __45-[WPDSearchPartyAgent rollKeysWithRequestID:]_block_invoke.263
- __45-[WPDSearchPartyAgent rollKeysWithRequestID:]_block_invoke.263.cold.1
- __45-[WPDSearchPartyAgent rollKeysWithRequestID:]_block_invoke.263.cold.2
- __45-[WPDSearchPartyAgent rollKeysWithRequestID:]_block_invoke.263.cold.3
- __45-[WPDSearchPartyAgent rollKeysWithRequestID:]_block_invoke.263.cold.4
- __45-[WPDSearchPartyAgent rollKeysWithRequestID:]_block_invoke.270
- __46+[WPDSearchPartyAgent spBeaconKeyFromTestKey:]_block_invoke.319
- __46-[WPDAdvertisingManager setupStackAdvertiser:]_block_invoke.333
- __46-[WPDAdvertisingManager setupStackAdvertiser:]_block_invoke_2.337
- __46-[WPDConnection peripheral:didModifyServices:]_block_invoke.193
- __46-[WPDPipeManager receivedError:data:dataSize:]_block_invoke.680
- __46-[WPDPipeManager receivedError:data:dataSize:]_block_invoke.689
- __46-[WPDScanManager removeScanRequest:forClient:]_block_invoke.209
- __47-[WPDPipeManager unregisterEndpoint:forClient:]_block_invoke.417
- __48-[WPDAdvertisingManager removeServiceForClient:]_block_invoke.291
- __48-[WPDClient advertisingStoppedOfType:withError:]_block_invoke.681
- __48-[WPDClient notifyClientStateChange:Restricted:]_block_invoke.686
- __48-[WPDConnection peripheral:didDiscoverServices:]_block_invoke.152
- __48-[WPDConnection peripheral:didDiscoverServices:]_block_invoke.157
- __48-[WPDConnection peripheral:didDiscoverServices:]_block_invoke.160.cold.1
- __48-[WPDConnection peripheral:didDiscoverServices:]_block_invoke.160.cold.2
- __48-[WPDPipeManager receivedPayload:data:dataSize:]_block_invoke.599
- __48-[WPDPipeManager receivedPayload:data:dataSize:]_block_invoke.632.cold.1
- __48-[WPDPipeManager receivedPayload:data:dataSize:]_block_invoke.636
- __48-[WPDPipeManager receivedPayload:data:dataSize:]_block_invoke_2.633
- __49-[WPDScanManager scanOptionsChanged:ForRequests:]_block_invoke.335
- __49-[WPDScanManager scanOptionsChanged:ForRequests:]_block_invoke.338
- __49-[WPDScanManager scanOptionsChanged:ForRequests:]_block_invoke.341
- __49-[WPDScanManager scanOptionsChanged:ForRequests:]_block_invoke.344
- __49-[WPDScanManager scanOptionsChanged:ForRequests:]_block_invoke.347
- __49-[WPDScanManager scanOptionsChanged:ForRequests:]_block_invoke.350
- __49-[WPDScanManager startTrackingPeripheral:ofType:]_block_invoke.513
- __49-[WPDState coalesceState:Restricted:UpdateCache:]_block_invoke.139
- __50-[WPDObjectDiscoveryManager advertOptionsChanged:]_block_invoke.159
- __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.193
- __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.193.cold.1
- __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.193.cold.2
- __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.193.cold.3
- __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.193.cold.4
- __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.193.cold.5
- __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.193.cold.6
- __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.193.cold.7
- __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.193.cold.8
- __50-[WPDZoneManager centralManager:didLoseZone:mask:]_block_invoke.193.cold.9
- __51-[WPDScanManager addPeerTrackingRequest:forClient:]_block_invoke.471
- __51-[WPDScanManager addPeerTrackingRequest:forClient:]_block_invoke.477
- __51-[WPDScanManager addPeerTrackingRequest:forClient:]_block_invoke.489
- __51-[WPDZoneManager addZoneTrackingRequest:forClient:]_block_invoke.264
- __51-[WPDZoneManager addZoneTrackingRequest:forClient:]_block_invoke.271
- __52-[WPDPipeManager receivedVersionInfo:data:dataSize:]_block_invoke.588
- __53-[WPDPipeManager scalablePipeManager:pipeDidConnect:]_block_invoke.783
- __53-[WPDPipeManager scalablePipeManager:pipeDidConnect:]_block_invoke.783.cold.1
- __53-[WPDPipeManager scalablePipeManager:pipeDidConnect:]_block_invoke.783.cold.2
- __53-[WPDPipeManager scalablePipeManager:pipeDidConnect:]_block_invoke.789
- __53-[WPDPipeManager scalablePipeManager:pipeDidConnect:]_block_invoke.796
- __53-[WPDScanManager removeConflictingRequest:forClient:]_block_invoke.175
- __53-[WPDScanManager removeConflictingRequest:forClient:]_block_invoke.182
- __54-[WPDAdvertisingManager heySiriAdvertActiveAllDevices]_block_invoke.472
- __54-[WPDClient connectedDevice:withError:shouldDiscover:]_block_invoke.837
- __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.560
- __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.563.cold.1
- __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.563.cold.10
- __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.563.cold.2
- __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.563.cold.3
- __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.563.cold.4
- __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.563.cold.5
- __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.563.cold.6
- __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.563.cold.7
- __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.563.cold.8
- __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.563.cold.9
- __54-[WPDScanManager centralManager:didConnectPeripheral:]_block_invoke.588
- __54-[WPDScanManager clearDuplicateFilterCache:forClient:]_block_invoke.379
- __54-[WPDScanManager clearDuplicateFilterCache:forClient:]_block_invoke.382
- __54-[WPDScanManager logScanTypes:method:window:interval:]_block_invoke.374
- __55-[WPDPipeManager handleIncomingPipeData:data:dataSize:]_block_invoke.574
- __55-[WPDScanManager removePeripheralConnection:forClient:]_block_invoke.600
- __55-[WPDScanManager removePeripheralConnection:forClient:]_block_invoke.600.cold.1
- __55-[WPDScanManager removePeripheralConnection:forClient:]_block_invoke.600.cold.2
- __56-[WPDClient sendDataToCharacteristic:inService:forPeer:]_block_invoke.927
- __56-[WPDScanManager centralManager:didFailToScanWithError:]_block_invoke.460
- __57-[WPDAdvertisingManager addAdvertisingRequest:forClient:]_block_invoke.310
- __57-[WPDAdvertisingManager informClientsAdvertisingPending:]_block_invoke.477
- __57-[WPDObjectDiscoveryClient initWithXPCConnection:server:]_block_invoke.152
- __57-[WPDObjectDiscoveryClient initWithXPCConnection:server:]_block_invoke.152.cold.1
- __57-[WPDObjectDiscoveryClient initWithXPCConnection:server:]_block_invoke.152.cold.2
- __57-[WPDObjectDiscoveryClient initWithXPCConnection:server:]_block_invoke.156
- __57-[WPDObjectDiscoveryClient initWithXPCConnection:server:]_block_invoke_2.153
- __57-[WPDScanManager logScanRequests:method:window:interval:]_block_invoke.368
- __57-[WPDScanManager removeAllPeerTrackingRequestsForClient:]_block_invoke.505
- __57-[WPDZoneManager addSingleZoneTrackingRequest:forClient:]_block_invoke.251
- __57-[WPDZoneManager addSingleZoneTrackingRequest:forClient:]_block_invoke.255
- __57-[WPDZoneManager unregisterZonesForClient:updateScanner:]_block_invoke.287
- __57-[WPDZoneManager unregisterZonesForClient:updateScanner:]_block_invoke.290.cold.1
- __58-[WPDAdvertisingManager advertisingRulesCBStackAdvertiser]_block_invoke.446
- __59-[WPDClient central:subscribed:toCharacteristic:inService:]_block_invoke.906
- __59-[WPDPipeManager setConnectionInitiator:forPeer:forClient:]_block_invoke.480
- __59-[WPDPipeManager setConnectionInitiator:forPeer:forClient:]_block_invoke.484
- __59-[WPDScanManager centralManager:didFindPeripheral:forType:]_block_invoke.529
- __59-[WPDScanManager centralManager:didLosePeripheral:forType:]_block_invoke.524
- __60-[WPDConnection sendDataToCharacteristic:inService:forPeer:]_block_invoke.218
- __60-[WPDConnection sendDataToCharacteristic:inService:forPeer:]_block_invoke.230
- __61+[WPDObjectDiscoveryData objectDiscoveryReportFromAdvReport:]_block_invoke.141
- __61+[WPDObjectDiscoveryData objectDiscoveryReportFromAdvReport:]_block_invoke.157
- __61-[WPDScanManager connectToPeripheral:fromClient:withOptions:]_block_invoke.532
- __61-[WPDScanManager connectToPeripheral:fromClient:withOptions:]_block_invoke.539
- __61-[WPDScanManager connectToPeripheral:fromClient:withOptions:]_block_invoke.545
- __62-[WPDClient discoverCharacteristicsAndServices:forPeripheral:]_block_invoke.920
- __62-[WPDPipeManager scalablePipeManager:pipeDidDisconnect:error:]_block_invoke.836
- __63-[WPDAdvertisingManager peripheralManager:didAddService:error:]_block_invoke.296
- __63-[WPDObjectDiscoveryManager updateAdvertisingOptionsWithError:]_block_invoke.169
- __63-[WPDObjectDiscoveryManager updateAdvertisingOptionsWithError:]_block_invoke.178
- __63-[WPDSearchPartyAgent initWithQueue:beaconChange:tokensChange:]_block_invoke.184
- __63-[WPDSearchPartyAgent initWithQueue:beaconChange:tokensChange:]_block_invoke.185
- __64-[WPDAdvertisingManager addCharacteristic:forService:forClient:]_block_invoke.264
- __64-[WPDAdvertisingManager addCharacteristic:forService:forClient:]_block_invoke.274
- __64-[WPDAdvertisingManager addCharacteristic:forService:forClient:]_block_invoke.283
- __65-[WPDClient registerWithDaemon:forProcess:machName:holdVouchers:]_block_invoke.515
- __65-[WPDClient shouldSubscribe:toPeer:withCharacteristic:inService:]_block_invoke.896
- __65-[WPDConnection peripheral:didWriteValueForCharacteristic:error:]_block_invoke.270
- __66-[WPDConnection peripheral:didUpdateValueForCharacteristic:error:]_block_invoke.188
- __66-[WPDPipeManager setPipeClientConnectionStatus:forPeer:forClient:]_block_invoke.475
- __66-[WPDScanManager centralManager:didFailToConnectPeripheral:error:]_block_invoke.595
- __67-[WPDAdvertisingManager peripheralManager:didReceiveWriteRequests:]_block_invoke.577
- __67-[WPDConnection getCharacteristicWithUUID:inService:forPeripheral:]_block_invoke.278
- __67-[WPDConnection getCharacteristicWithUUID:inService:forPeripheral:]_block_invoke.279
- __67-[WPDObjectDiscoveryClient notifyClientObjectDiscoveryStateChange:]_block_invoke.241
- __68-[WPDAdvertisingManager peripheralManagerDidStartAdvertising:error:]_block_invoke.494
- __68-[WPDAdvertisingManager peripheralManagerDidStartAdvertising:error:]_block_invoke.500.cold.1
- __68-[WPDAdvertisingManager peripheralManagerDidStartAdvertising:error:]_block_invoke_2.504
- __68-[WPDAdvertisingManager peripheralManagerDidStartAdvertising:error:]_block_invoke_2.504.cold.1
- __69-[WPDAdvertisingManager peripheralManagerIsReadyToUpdateSubscribers:]_block_invoke.585
- __71-[WPDAdvertisingManager peripheralManager:didStopAdvertisingWithError:]_block_invoke.513
- __71-[WPDAdvertisingManager peripheralManager:didStopAdvertisingWithError:]_block_invoke.520
- __71-[WPDAdvertisingManager peripheralManager:didStopAdvertisingWithError:]_block_invoke.531
- __71-[WPDConnection peripheral:didDiscoverCharacteristicsForService:error:]_block_invoke.165
- __71-[WPDConnection peripheral:didDiscoverCharacteristicsForService:error:]_block_invoke.169
- __72-[WPDObjectDiscoveryManager peripheralManagerDidStartAdvertising:error:]_block_invoke.210
- __73-[WPDAdvertisingManager removeAdvertisingRequest:forClient:shouldUpdate:]_block_invoke.318
- __73-[WPDAdvertisingManager removeAdvertisingRequest:forClient:shouldUpdate:]_block_invoke.318.cold.1
- __74-[WPDPipeManager registerEndpoint:requireAck:requireEncryption:forClient:]_block_invoke.402
- __74-[WPDPipeManager registerEndpoint:requireAck:requireEncryption:forClient:]_block_invoke.412
- __74-[WPDScanManager removePeerTrackingRequest:checkZonesAvailable:forClient:]_block_invoke.494
- __74-[WPDScanManager removePeerTrackingRequest:checkZonesAvailable:forClient:]_block_invoke.500
- __75-[WPDObjectDiscoveryManager peripheralManager:didStopAdvertisingWithError:]_block_invoke.221
- __76+[WPDManager initializeAdvDenylist:AdvAllowlist:ScanDenylist:ScanAllowlist:]_block_invoke.177
- __78-[WPDAdvertisingManager addressChangeNotificationNeeded:advertiserTypeString:]_block_invoke.591
- __78-[WPDConnection peripheral:didUpdateNotificationStateForCharacteristic:error:]_block_invoke.183
- __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.418
- __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.421
- __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.428
- __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.428.cold.1
- __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.431
- __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.442
- __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.442.cold.1
- __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.442.cold.2
- __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.442.cold.3
- __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.446
- __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.452
- __78-[WPDScanManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke_2.443
- __78-[WPDZoneManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.173
- __78-[WPDZoneManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.177
- __78-[WPDZoneManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.180.cold.1
- __78-[WPDZoneManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.180.cold.2
- __78-[WPDZoneManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.180.cold.3
- __78-[WPDZoneManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.180.cold.4
- __78-[WPDZoneManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.180.cold.5
- __78-[WPDZoneManager centralManager:didDiscoverPeripheral:advertisementData:RSSI:]_block_invoke.184
- __79-[WPDAdvertisingManager addCharacteristic:Properties:Permissions:Service:Name:]_block_invoke.251
- __79-[WPDAdvertisingManager addCharacteristic:Properties:Permissions:Service:Name:]_block_invoke.257
- __80-[WPDAdvertisingManager peripheralManager:central:didSubscribeToCharacteristic:]_block_invoke.543
- __80-[WPDAdvertisingManager peripheralManager:central:didSubscribeToCharacteristic:]_block_invoke.553
- __81-[WPDClient updatedNotificationState:forCharacteristic:inService:withPeripheral:]_block_invoke.901
- __83-[WPDScanManager disconnectFromPeripheral:withSubscribedCharacteristics:forClient:]_block_invoke.550
- __84-[WPDAdvertisingManager peripheralManager:central:didUnsubscribeFromCharacteristic:]_block_invoke.561
- ___block_descriptor_64_e8_32s40r48r56r_e30_v32?0"WPScanRequest"8Q16^B24l
- ___getCombinedAllowlist_block_invoke.355
- __block_literal_global.118
- __block_literal_global.119
- __block_literal_global.135
- __block_literal_global.137
- __block_literal_global.141
- __block_literal_global.143
- __block_literal_global.145
- __block_literal_global.147
- __block_literal_global.151
- __block_literal_global.160
- __block_literal_global.168
- __block_literal_global.169
- __block_literal_global.176
- __block_literal_global.184
- __block_literal_global.191
- __block_literal_global.209
- __block_literal_global.216
- __block_literal_global.239
- __block_literal_global.245
- __block_literal_global.259
- __block_literal_global.277
- __block_literal_global.283
- __block_literal_global.300
- __block_literal_global.312
- __block_literal_global.321
- __block_literal_global.337
- __block_literal_global.340
- __block_literal_global.349
- __block_literal_global.354
- __block_literal_global.370
- __block_literal_global.376
- __block_literal_global.378
- __block_literal_global.379
- __block_literal_global.381
- __block_literal_global.384
- __block_literal_global.387
- __block_literal_global.389
- __block_literal_global.394
- __block_literal_global.399
- __block_literal_global.401
- __block_literal_global.412
- __block_literal_global.415
- __block_literal_global.418
- __block_literal_global.420
- __block_literal_global.423
- __block_literal_global.433
- __block_literal_global.440
- __block_literal_global.445
- __block_literal_global.458
- __block_literal_global.459
- __block_literal_global.466
- __block_literal_global.479
- __block_literal_global.486
- __block_literal_global.493
- __block_literal_global.501
- __block_literal_global.506
- __block_literal_global.511
- __block_literal_global.512
- __block_literal_global.517
- __block_literal_global.521
- __block_literal_global.522
- __block_literal_global.533
- __block_literal_global.541
- __block_literal_global.542
- __block_literal_global.547
- __block_literal_global.557
- __block_literal_global.559
- __block_literal_global.573
- __block_literal_global.584
- __block_literal_global.592
- __block_literal_global.594
- __block_literal_global.614
- __block_literal_global.615
- __block_literal_global.635
- __block_literal_global.646
- __block_literal_global.650
- __block_literal_global.660
- __block_literal_global.667
- __block_literal_global.671
- __block_literal_global.676
- __block_literal_global.678
- __block_literal_global.690
- __block_literal_global.699
- __block_literal_global.707
- __block_literal_global.709
- __block_literal_global.711
- __block_literal_global.756
- __block_literal_global.767
- __block_literal_global.772
- __block_literal_global.778
- __block_literal_global.780
- __block_literal_global.784
- __block_literal_global.791
- __block_literal_global.798
- __block_literal_global.800
- __block_literal_global.802
- __block_literal_global.808
- __block_literal_global.810
- __block_literal_global.819
- __block_literal_global.820
- __block_literal_global.830
- __block_literal_global.834
- __block_literal_global.835
- __block_literal_global.843
- __block_literal_global.847
- __block_literal_global.855
- __block_literal_global.866
- __block_literal_global.878
- __block_literal_global.880
- __block_literal_global.882
- __block_literal_global.893
- __block_literal_global.895
- __block_literal_global.900
- __block_literal_global.905
- __block_literal_global.919
- __block_literal_global.924
- __block_literal_global.926
- __block_literal_global.940
- __block_literal_global.942
- __block_literal_global.944
- __block_literal_global.946
- __block_literal_global.954
- __block_literal_global.958
- __block_literal_global.962
- __block_literal_global.964
- __block_literal_global.972
- __block_literal_global.974
- __block_literal_global.979
- __block_literal_global.981
- __block_literal_global.983
- __block_literal_global.985
- __block_literal_global.987
- __block_literal_global.989
- __block_literal_global.997
- _objc_msgSend$shallStop
- _objc_retainAutoreleaseReturnValue

```

## WirelessProximity

> `/System/Library/PrivateFrameworks/WirelessProximity.framework/Versions/A/WirelessProximity`

```diff

-193.9.0.2.0
-  __TEXT.__text: 0x36d30
-  __TEXT.__auth_stubs: 0x3e0
-  __TEXT.__objc_methlist: 0x298c
+194.26.1.0.1
+  __TEXT.__text: 0x36078
+  __TEXT.__auth_stubs: 0x3d0
+  __TEXT.__objc_methlist: 0x29ac
   __TEXT.__const: 0x2c0
-  __TEXT.__cstring: 0x36cf
-  __TEXT.__oslogstring: 0x4661
-  __TEXT.__gcc_except_tab: 0x70c
-  __TEXT.__unwind_info: 0x14c0
-  __TEXT.__objc_classname: 0x1c9
-  __TEXT.__objc_methname: 0x52cf
+  __TEXT.__cstring: 0x3740
+  __TEXT.__oslogstring: 0x468b
+  __TEXT.__gcc_except_tab: 0x6c4
+  __TEXT.__unwind_info: 0x1520
+  __TEXT.__objc_classname: 0x1ca
+  __TEXT.__objc_methname: 0x5351
   __TEXT.__objc_methtype: 0xe1e
-  __TEXT.__objc_stubs: 0x43c0
+  __TEXT.__objc_stubs: 0x43e0
   __DATA_CONST.__got: 0x198
-  __DATA_CONST.__const: 0x2f0
+  __DATA_CONST.__const: 0x2f8
   __DATA_CONST.__objc_classlist: 0xb8
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x15b8
+  __DATA_CONST.__objc_selrefs: 0x15c8
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0xb8
-  __AUTH_CONST.__auth_got: 0x200
+  __AUTH_CONST.__auth_got: 0x1f8
   __AUTH_CONST.__const: 0x3b80
-  __AUTH_CONST.__cfstring: 0x2b20
-  __AUTH_CONST.__objc_const: 0x2c38
-  __AUTH_CONST.__objc_intobj: 0x1c8
+  __AUTH_CONST.__cfstring: 0x2b60
+  __AUTH_CONST.__objc_const: 0x2c68
+  __AUTH_CONST.__objc_intobj: 0x1e0
   __AUTH.__objc_data: 0x140
-  __DATA.__objc_ivar: 0x1cc
+  __DATA.__objc_ivar: 0x1d0
   __DATA.__data: 0x2a8
   __DATA_DIRTY.__objc_data: 0x5f0
   __DATA_DIRTY.__bss: 0x18

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: E17C6291-961B-35F9-AFE0-D9F7F8F50168
-  Functions: 1898
-  Symbols:   3564
+  UUID: 103307C0-ADA5-3D0D-8DD0-C1BBFA707C92
+  Functions: 1905
+  Symbols:   3598
   CStrings:  0
 
Symbols:
+ -[WPHeySiri startScanning:]
+ -[WPHeySiri startScanning:].cold.1
+ -[WPHeySiri startScanning:].cold.2
+ -[WPScanRequest heySiriElectionEndTimeNsec]
+ -[WPScanRequest setHeySiriElectionEndTimeNsec:]
+ GCC_except_table26
+ GCC_except_table28
+ GCC_except_table30
+ GCC_except_table37
+ GCC_except_table39
+ GCC_except_table41
+ OBJC_IVAR_$_WPScanRequest._heySiriElectionEndTimeNsec
+ _WPHeySiriElectionEndTimeNsec
+ __22-[WPClient connection]_block_invoke.181
+ __22-[WPClient connection]_block_invoke.181.cold.1
+ __22-[WPClient connection]_block_invoke.185
+ __22-[WPClient connection]_block_invoke_2.182
+ __23-[WPClient addServices]_block_invoke.410
+ __23-[WPClient addServices]_block_invoke_2.411
+ __23-[WPClient addServices]_block_invoke_2.411.cold.1
+ __23-[WPClient addServices]_block_invoke_2.411.cold.2
+ __23-[WPTransfer startScan]_block_invoke.168
+ __26-[WPClient enableTestMode]_block_invoke.674
+ __26-[WPClient enableTestMode]_block_invoke.674.cold.1
+ __26-[WPClient enableTestMode]_block_invoke.674.cold.2
+ __26-[WPClient enableTestMode]_block_invoke_2.677
+ __26-[WPClient startScanning:]_block_invoke.476
+ __26-[WPClient startScanning:]_block_invoke_2.477
+ __26-[WPTest sendData:toPeer:]_block_invoke.290
+ __26-[WPTest sendData:toPeer:]_block_invoke.296
+ __26-[WPTest sendData:toPeer:]_block_invoke.302
+ __27-[WPClient disableScanning]_block_invoke.728
+ __27-[WPClient disableScanning]_block_invoke.728.cold.1
+ __27-[WPClient disableScanning]_block_invoke.728.cold.2
+ __27-[WPClient disableScanning]_block_invoke_2.731
+ __27-[WPClient dumpDaemonState]_block_invoke.720
+ __27-[WPClient dumpDaemonState]_block_invoke.720.cold.1
+ __27-[WPClient dumpDaemonState]_block_invoke.720.cold.2
+ __27-[WPClient dumpDaemonState]_block_invoke_2.723
+ __27-[WPClient stateDidChange:]_block_invoke.656
+ __27-[WPHeySiri startScanning:]_block_invoke.184
+ __27-[WPRanging enableRanging:]_block_invoke.126
+ __27-[WPTransfer receivedData:]_block_invoke.296
+ __27-[WPTransfer receivedData:]_block_invoke.302
+ __27-[WPTransfer receivedData:]_block_invoke.321
+ __28-[WPClient sendTestRequest:]_block_invoke.736
+ __28-[WPClient sendTestRequest:]_block_invoke.736.cold.1
+ __28-[WPClient sendTestRequest:]_block_invoke.736.cold.2
+ __28-[WPClient sendTestRequest:]_block_invoke_2.739
+ __28-[WPNearby sendData:toPeer:]_block_invoke.358
+ __28-[WPNearby sendData:toPeer:]_block_invoke.364
+ __28-[WPNearby sendData:toPeer:]_block_invoke.368
+ __29-[WPClient getPowerLogStats:]_block_invoke.708
+ __29-[WPClient getPowerLogStats:]_block_invoke.708.cold.1
+ __29-[WPClient getPowerLogStats:]_block_invoke.708.cold.2
+ __29-[WPClient getPowerLogStats:]_block_invoke.714
+ __29-[WPClient getPowerLogStats:]_block_invoke_2.711
+ __29-[WPClient startAdvertising:]_block_invoke.438
+ __29-[WPClient startAdvertising:]_block_invoke.444
+ __29-[WPNearby deviceDiscovered:]_block_invoke.280
+ __29-[WPNearby deviceDiscovered:]_block_invoke.285
+ __29-[WPTest disconnectFromPeer:]_block_invoke.335
+ __30-[WPClient getAllTrackedZones]_block_invoke.620
+ __30-[WPClient getAllTrackedZones]_block_invoke.620.cold.1
+ __30-[WPClient getAllTrackedZones]_block_invoke.620.cold.2
+ __30-[WPClient getAllTrackedZones]_block_invoke_2.623
+ __30-[WPClient startTrackingZone:]_block_invoke.594
+ __30-[WPClient startTrackingZone:]_block_invoke.594.cold.1
+ __30-[WPClient startTrackingZone:]_block_invoke.594.cold.2
+ __30-[WPClient startTrackingZone:]_block_invoke_2.597
+ __30-[WPClient stopTrackingZones:]_block_invoke.602
+ __30-[WPClient stopTrackingZones:]_block_invoke.602.cold.1
+ __30-[WPClient stopTrackingZones:]_block_invoke.602.cold.2
+ __30-[WPClient stopTrackingZones:]_block_invoke_2.605
+ __30-[WPContinuity connectToPeer:]_block_invoke.285
+ __30-[WPHeySiri deviceDiscovered:]_block_invoke.228
+ __30-[WPTransfer startAdvertising]_block_invoke.184
+ __31-[WPClient establishConnection]_block_invoke.172
+ __31-[WPClient overrideAdvTimeout:]_block_invoke.700
+ __31-[WPClient overrideAdvTimeout:]_block_invoke.700.cold.1
+ __31-[WPClient overrideAdvTimeout:]_block_invoke.700.cold.2
+ __31-[WPClient overrideAdvTimeout:]_block_invoke_2.703
+ __31-[WPNearby disconnectFromPeer:]_block_invoke.406
+ __31-[WPTransfer deviceDiscovered:]_block_invoke.223
+ __32-[WPClient enableBubbleTestMode]_block_invoke.682
+ __32-[WPClient enableBubbleTestMode]_block_invoke.682.cold.1
+ __32-[WPClient enableBubbleTestMode]_block_invoke.682.cold.2
+ __32-[WPClient enableBubbleTestMode]_block_invoke_2.685
+ __32-[WPClient overrideScanTimeout:]_block_invoke.690
+ __32-[WPClient overrideScanTimeout:]_block_invoke.690.cold.1
+ __32-[WPClient overrideScanTimeout:]_block_invoke.690.cold.2
+ __32-[WPClient overrideScanTimeout:]_block_invoke_2.693
+ __32-[WPClient stopTrackingAllZones]_block_invoke.610
+ __32-[WPClient stopTrackingAllZones]_block_invoke.610.cold.1
+ __32-[WPClient stopTrackingAllZones]_block_invoke.610.cold.2
+ __32-[WPClient stopTrackingAllZones]_block_invoke_2.613
+ __32-[WPContinuity sendData:toPeer:]_block_invoke.366
+ __32-[WPContinuity sendData:toPeer:]_block_invoke.372
+ __32-[WPContinuity sendData:toPeer:]_block_invoke.376
+ __33-[WPClient checkAllowDuplicates:]_block_invoke.663
+ __33-[WPClient checkAllowDuplicates:]_block_invoke.663.cold.1
+ __33-[WPClient checkAllowDuplicates:]_block_invoke.663.cold.2
+ __33-[WPClient checkAllowDuplicates:]_block_invoke.669
+ __33-[WPClient checkAllowDuplicates:]_block_invoke_2.666
+ __33-[WPHomeKit stopScanningForType:]_block_invoke.204
+ __35-[WPClient initWithQueue:machName:]_block_invoke.157
+ __35-[WPContinuity disconnectFromPeer:]_block_invoke.340
+ __36-[WPDeviceScanner deviceDiscovered:]_block_invoke.197
+ __36-[WPTest connectToPeer:withOptions:]_block_invoke.268
+ __38-[WPClient connectToPeer:withOptions:]_block_invoke.559
+ __38-[WPClient connectToPeer:withOptions:]_block_invoke.559.cold.1
+ __38-[WPClient connectToPeer:withOptions:]_block_invoke.559.cold.2
+ __38-[WPClient connectToPeer:withOptions:]_block_invoke.572
+ __38-[WPClient connectToPeer:withOptions:]_block_invoke_2.573
+ __38-[WPClient connectToPeer:withOptions:]_block_invoke_2.573.cold.1
+ __38-[WPClient connectToPeer:withOptions:]_block_invoke_2.573.cold.2
+ __38-[WPNearby connectToPeer:withOptions:]_block_invoke.302
+ __39-[WPContinuity initWithDelegate:queue:]_block_invoke.149
+ __39-[WPDeviceScanner anyDiscoveredDevice:]_block_invoke.166
+ __39-[WPObjectDiscovery devicesDiscovered:]_block_invoke.274
+ __39-[WPTest disconnectedDevice:withError:]_block_invoke.345
+ __40-[WPClient stopTrackingPeerWithRequest:]_block_invoke.553
+ __40-[WPClient stopTrackingPeerWithRequest:]_block_invoke.553.cold.1
+ __40-[WPClient stopTrackingPeerWithRequest:]_block_invoke.553.cold.2
+ __40-[WPClient stopTrackingPeerWithRequest:]_block_invoke_2.554
+ __41-[WPClient startTrackingPeerWithRequest:]_block_invoke.538
+ __41-[WPClient startTrackingPeerWithRequest:]_block_invoke.538.cold.1
+ __41-[WPClient startTrackingPeerWithRequest:]_block_invoke.538.cold.2
+ __41-[WPClient startTrackingPeerWithRequest:]_block_invoke_2.542
+ __41-[WPNearby disconnectedDevice:withError:]_block_invoke.414
+ __42-[WPAWDL initWithDelegate:queue:machName:]_block_invoke.122
+ __42-[WPClient listenToBandwidthNotifications]_block_invoke.639
+ __42-[WPClient listenToBandwidthNotifications]_block_invoke.639.cold.1
+ __42-[WPClient listenToBandwidthNotifications]_block_invoke.639.cold.2
+ __42-[WPClient listenToBandwidthNotifications]_block_invoke_2.642
+ __42-[WPHomeKit startCBDiscoveryScan:forType:]_block_invoke.239
+ __42-[WPHomeKit startCBDiscoveryScan:forType:]_block_invoke.243
+ __42-[WPHomeKit startCBDiscoveryScan:forType:]_block_invoke.249
+ __42-[WPHomeKit startCBDiscoveryScan:forType:]_block_invoke.253
+ __42-[WPHomeKit startCBDiscoveryScan:forType:]_block_invoke.253.cold.1
+ __42-[WPHomeKit startCBDiscoveryScan:forType:]_block_invoke_2.254
+ __43-[WPHomeKit startScanningWithData:forType:]_block_invoke.178
+ __43-[WPHomeKit startScanningWithData:forType:]_block_invoke.188
+ __43-[WPHomeKit startScanningWithData:forType:]_block_invoke.194
+ __44-[WPObjectDiscovery initWithDelegate:queue:]_block_invoke.193
+ __45-[WPClient updateScanningRequest:withUpdate:]_block_invoke.498
+ __45-[WPContinuity disconnectedDevice:withError:]_block_invoke.348
+ __45-[WPPairing initWithDelegate:queue:machName:]_block_invoke.150
+ __45-[WPTest advertisingStoppedOfType:withError:]_block_invoke.196
+ __45-[WPTest advertisingStoppedOfType:withError:]_block_invoke.201
+ __46-[WPHeySiri updateScanningRequest:withUpdate:]_block_invoke.199
+ __46-[WPObjectDiscovery startScanningWithOptions:]_block_invoke.253
+ __46-[WPZoneTracker enteredZone:manufacturerData:]_block_invoke.168
+ __46-[WPZoneTracker enteredZone:manufacturerData:]_block_invoke.173
+ __47-[WPNearby advertisingStoppedOfType:withError:]_block_invoke.236
+ __48-[WPClient updateAdvertisingRequest:withUpdate:]_block_invoke.456
+ __49-[WPHeySiri updateAdvertisingRequest:withUpdate:]_block_invoke.179
+ __51-[WPContinuity advertisingStoppedOfType:withError:]_block_invoke.209
+ __51-[WPObjectDiscovery startScanningWithMode:Timeout:]_block_invoke.228
+ __51-[WPTest connectedDevice:withError:shouldDiscover:]_block_invoke.275
+ __52-[WPMagicSwitch advertisingStoppedOfType:withError:]_block_invoke.195
+ __53-[WPNearby connectedDevice:withError:shouldDiscover:]_block_invoke.312
+ __54-[WPTest sentData:toEndpoint:forPeripheral:withError:]_block_invoke.309
+ __55-[WPClient sendDataToCharacteristic:inService:forPeer:]_block_invoke.584
+ __55-[WPTransfer connectedDevice:withError:shouldDiscover:]_block_invoke.230
+ __55-[WPTransfer connectedDevice:withError:shouldDiscover:]_block_invoke.236
+ __56-[WPNearby sentData:toEndpoint:forPeripheral:withError:]_block_invoke.380
+ __56-[WPTest central:subscribed:toCharacteristic:inService:]_block_invoke.325
+ __57-[WPContinuity connectedDevice:withError:shouldDiscover:]_block_invoke.295
+ __58-[WPHeySiri(Test) startScanningAndAdvertisingWithOptions:]_block_invoke.290
+ __58-[WPHeySiri(Test) startScanningAndAdvertisingWithOptions:]_block_invoke.300
+ __58-[WPHeySiri(Test) startScanningAndAdvertisingWithOptions:]_block_invoke.303
+ __58-[WPNearby central:subscribed:toCharacteristic:inService:]_block_invoke.396
+ __59-[WPDeviceScanner parseCompanyData:forSize:intoDictionary:]_block_invoke.218
+ __60-[WPAWDL startConnectionlessAWDLServiceAdvertisingWithData:]_block_invoke.150
+ __60-[WPTest startAdvertisingOfType:data:priority:mode:options:]_block_invoke.173
+ __60-[WPTransfer central:subscribed:toCharacteristic:inService:]_block_invoke.359
+ __61+[WPDObjectDiscoveryData objectDiscoveryReportFromAdvReport:]_block_invoke.153
+ __61+[WPDObjectDiscoveryData objectDiscoveryReportFromAdvReport:]_block_invoke.163
+ __62-[WPContinuity central:subscribed:toCharacteristic:inService:]_block_invoke.403
+ __62-[WPNearby startAdvertisingOfType:data:priority:mode:options:]_block_invoke.211
+ __63-[WPNearby discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.324
+ __63-[WPNearby discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.326
+ __63-[WPNearby discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.331
+ __65-[WPTest receivedData:forCharacteristic:inService:forPeripheral:]_block_invoke.315
+ __65-[WPTransfer discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.245
+ __65-[WPTransfer discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.253
+ __65-[WPTransfer discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.253.cold.1
+ __65-[WPTransfer discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.257
+ __65-[WPTransfer discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.262
+ __67-[WPContinuity discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.307
+ __67-[WPContinuity discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.307.cold.1
+ __67-[WPContinuity discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.311
+ __67-[WPContinuity discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.316
+ __67-[WPNearby receivedData:forCharacteristic:inService:forPeripheral:]_block_invoke.386
+ __69-[WPTransfer receivedData:forCharacteristic:inService:forPeripheral:]_block_invoke.270
+ __69-[WPTransfer receivedData:forCharacteristic:inService:forPeripheral:]_block_invoke.280
+ __69-[WPTransfer receivedData:forCharacteristic:inService:forPeripheral:]_block_invoke.286
+ __71-[WPContinuity receivedData:forCharacteristic:inService:forPeripheral:]_block_invoke.391
+ __73-[WPNearby sentData:forCharacteristic:inService:forPeripheral:withError:]_block_invoke.375
+ __75-[WPTransfer sentData:forCharacteristic:inService:forPeripheral:withError:]_block_invoke.335
+ __77-[WPContinuity sentData:forCharacteristic:inService:forPeripheral:withError:]_block_invoke.383
+ __80-[WPContinuity startScanningForType:withData:mask:peers:boostedScan:duplicates:]_block_invoke.229
+ __80-[WPNearby updatedNotificationState:forCharacteristic:inService:withPeripheral:]_block_invoke.339
+ __80-[WPNearby updatedNotificationState:forCharacteristic:inService:withPeripheral:]_block_invoke.345
+ __82-[WPTest startScanningForType:data:mask:peers:scanMode:rssi:duplicates:scanCache:]_block_invoke.212
+ __84-[WPContinuity updatedNotificationState:forCharacteristic:inService:withPeripheral:]_block_invoke.324
+ __84-[WPContinuity updatedNotificationState:forCharacteristic:inService:withPeripheral:]_block_invoke.330
+ __96-[WPNearby startScanningForType:data:mask:peers:scanMode:rssi:duplicates:scanCache:useCaseList:]_block_invoke.252
+ __96-[WPNearby startScanningForType:data:mask:peers:scanMode:rssi:duplicates:scanCache:useCaseList:]_block_invoke.256
+ ___27-[WPHeySiri startScanning:]_block_invoke
+ __block_literal_global.124
+ __block_literal_global.125
+ __block_literal_global.131
+ __block_literal_global.133
+ __block_literal_global.145
+ __block_literal_global.150
+ __block_literal_global.151
+ __block_literal_global.155
+ __block_literal_global.160
+ __block_literal_global.166
+ __block_literal_global.170
+ __block_literal_global.174
+ __block_literal_global.176
+ __block_literal_global.185
+ __block_literal_global.198
+ __block_literal_global.206
+ __block_literal_global.215
+ __block_literal_global.223
+ __block_literal_global.231
+ __block_literal_global.233
+ __block_literal_global.238
+ __block_literal_global.239
+ __block_literal_global.240
+ __block_literal_global.245
+ __block_literal_global.247
+ __block_literal_global.257
+ __block_literal_global.259
+ __block_literal_global.270
+ __block_literal_global.272
+ __block_literal_global.282
+ __block_literal_global.287
+ __block_literal_global.291
+ __block_literal_global.292
+ __block_literal_global.297
+ __block_literal_global.302
+ __block_literal_global.304
+ __block_literal_global.309
+ __block_literal_global.316
+ __block_literal_global.326
+ __block_literal_global.327
+ __block_literal_global.333
+ __block_literal_global.335
+ __block_literal_global.337
+ __block_literal_global.342
+ __block_literal_global.350
+ __block_literal_global.356
+ __block_literal_global.360
+ __block_literal_global.364
+ __block_literal_global.366
+ __block_literal_global.368
+ __block_literal_global.370
+ __block_literal_global.377
+ __block_literal_global.378
+ __block_literal_global.388
+ __block_literal_global.393
+ __block_literal_global.397
+ __block_literal_global.398
+ __block_literal_global.403
+ __block_literal_global.409
+ __block_literal_global.414
+ __block_literal_global.416
+ __block_literal_global.424
+ __block_literal_global.430
+ __block_literal_global.432
+ __block_literal_global.440
+ __block_literal_global.446
+ __block_literal_global.451
+ __block_literal_global.453
+ __block_literal_global.458
+ __block_literal_global.460
+ __block_literal_global.465
+ __block_literal_global.470
+ __block_literal_global.485
+ __block_literal_global.490
+ __block_literal_global.495
+ __block_literal_global.500
+ __block_literal_global.502
+ __block_literal_global.507
+ __block_literal_global.511
+ __block_literal_global.516
+ __block_literal_global.518
+ __block_literal_global.537
+ __block_literal_global.544
+ __block_literal_global.552
+ __block_literal_global.556
+ __block_literal_global.558
+ __block_literal_global.564
+ __block_literal_global.575
+ __block_literal_global.577
+ __block_literal_global.579
+ __block_literal_global.581
+ __block_literal_global.586
+ __block_literal_global.599
+ __block_literal_global.607
+ __block_literal_global.615
+ __block_literal_global.625
+ __block_literal_global.627
+ __block_literal_global.632
+ __block_literal_global.634
+ __block_literal_global.644
+ __block_literal_global.658
+ __block_literal_global.660
+ __block_literal_global.668
+ __block_literal_global.679
+ __block_literal_global.687
+ __block_literal_global.695
+ __block_literal_global.705
+ __block_literal_global.713
+ __block_literal_global.725
+ __block_literal_global.733
+ __block_literal_global.741
+ __block_literal_global.743
+ __block_literal_global.891
+ _objc_msgSend$heySiriElectionEndTimeNsec
+ _objc_msgSend$setHeySiriElectionEndTimeNsec:
- -[WPHeySiri startScanning].cold.1
- -[WPHeySiri startScanning].cold.2
- GCC_except_table24
- GCC_except_table27
- GCC_except_table29
- GCC_except_table31
- GCC_except_table36
- GCC_except_table38
- GCC_except_table40
- __22-[WPClient connection]_block_invoke.178
- __22-[WPClient connection]_block_invoke.178.cold.1
- __22-[WPClient connection]_block_invoke.182
- __22-[WPClient connection]_block_invoke_2.179
- __23-[WPClient addServices]_block_invoke.407
- __23-[WPClient addServices]_block_invoke_2.408
- __23-[WPClient addServices]_block_invoke_2.408.cold.1
- __23-[WPClient addServices]_block_invoke_2.408.cold.2
- __23-[WPTransfer startScan]_block_invoke.162
- __26-[WPClient enableTestMode]_block_invoke.671
- __26-[WPClient enableTestMode]_block_invoke.671.cold.1
- __26-[WPClient enableTestMode]_block_invoke.671.cold.2
- __26-[WPClient enableTestMode]_block_invoke_2.674
- __26-[WPClient startScanning:]_block_invoke.473
- __26-[WPClient startScanning:]_block_invoke_2.474
- __26-[WPHeySiri startScanning]_block_invoke.178
- __26-[WPTest sendData:toPeer:]_block_invoke.287
- __26-[WPTest sendData:toPeer:]_block_invoke.293
- __26-[WPTest sendData:toPeer:]_block_invoke.299
- __27-[WPClient disableScanning]_block_invoke.725
- __27-[WPClient disableScanning]_block_invoke.725.cold.1
- __27-[WPClient disableScanning]_block_invoke.725.cold.2
- __27-[WPClient disableScanning]_block_invoke_2.728
- __27-[WPClient dumpDaemonState]_block_invoke.717
- __27-[WPClient dumpDaemonState]_block_invoke.717.cold.1
- __27-[WPClient dumpDaemonState]_block_invoke.717.cold.2
- __27-[WPClient dumpDaemonState]_block_invoke_2.720
- __27-[WPClient stateDidChange:]_block_invoke.644
- __27-[WPRanging enableRanging:]_block_invoke.123
- __27-[WPTransfer receivedData:]_block_invoke.293
- __27-[WPTransfer receivedData:]_block_invoke.299
- __27-[WPTransfer receivedData:]_block_invoke.306
- __28-[WPClient sendTestRequest:]_block_invoke.733
- __28-[WPClient sendTestRequest:]_block_invoke.733.cold.1
- __28-[WPClient sendTestRequest:]_block_invoke.733.cold.2
- __28-[WPClient sendTestRequest:]_block_invoke_2.736
- __28-[WPNearby sendData:toPeer:]_block_invoke.355
- __28-[WPNearby sendData:toPeer:]_block_invoke.361
- __28-[WPNearby sendData:toPeer:]_block_invoke.365
- __29-[WPClient getPowerLogStats:]_block_invoke.705
- __29-[WPClient getPowerLogStats:]_block_invoke.705.cold.1
- __29-[WPClient getPowerLogStats:]_block_invoke.705.cold.2
- __29-[WPClient getPowerLogStats:]_block_invoke.711
- __29-[WPClient getPowerLogStats:]_block_invoke_2.708
- __29-[WPClient startAdvertising:]_block_invoke.435
- __29-[WPClient startAdvertising:]_block_invoke.441
- __29-[WPNearby deviceDiscovered:]_block_invoke.277
- __29-[WPNearby deviceDiscovered:]_block_invoke.282
- __29-[WPTest disconnectFromPeer:]_block_invoke.332
- __30-[WPClient getAllTrackedZones]_block_invoke.617
- __30-[WPClient getAllTrackedZones]_block_invoke.617.cold.1
- __30-[WPClient getAllTrackedZones]_block_invoke.617.cold.2
- __30-[WPClient getAllTrackedZones]_block_invoke_2.620
- __30-[WPClient startTrackingZone:]_block_invoke.591
- __30-[WPClient startTrackingZone:]_block_invoke.591.cold.1
- __30-[WPClient startTrackingZone:]_block_invoke.591.cold.2
- __30-[WPClient startTrackingZone:]_block_invoke_2.594
- __30-[WPClient stopTrackingZones:]_block_invoke.599
- __30-[WPClient stopTrackingZones:]_block_invoke.599.cold.1
- __30-[WPClient stopTrackingZones:]_block_invoke.599.cold.2
- __30-[WPClient stopTrackingZones:]_block_invoke_2.602
- __30-[WPContinuity connectToPeer:]_block_invoke.279
- __30-[WPHeySiri deviceDiscovered:]_block_invoke.222
- __30-[WPTransfer startAdvertising]_block_invoke.181
- __31-[WPClient establishConnection]_block_invoke.169
- __31-[WPClient overrideAdvTimeout:]_block_invoke.697
- __31-[WPClient overrideAdvTimeout:]_block_invoke.697.cold.1
- __31-[WPClient overrideAdvTimeout:]_block_invoke.697.cold.2
- __31-[WPClient overrideAdvTimeout:]_block_invoke_2.700
- __31-[WPNearby disconnectFromPeer:]_block_invoke.403
- __31-[WPTransfer deviceDiscovered:]_block_invoke.202
- __32-[WPClient enableBubbleTestMode]_block_invoke.679
- __32-[WPClient enableBubbleTestMode]_block_invoke.679.cold.1
- __32-[WPClient enableBubbleTestMode]_block_invoke.679.cold.2
- __32-[WPClient enableBubbleTestMode]_block_invoke_2.682
- __32-[WPClient overrideScanTimeout:]_block_invoke.687
- __32-[WPClient overrideScanTimeout:]_block_invoke.687.cold.1
- __32-[WPClient overrideScanTimeout:]_block_invoke.687.cold.2
- __32-[WPClient overrideScanTimeout:]_block_invoke_2.690
- __32-[WPClient stopTrackingAllZones]_block_invoke.607
- __32-[WPClient stopTrackingAllZones]_block_invoke.607.cold.1
- __32-[WPClient stopTrackingAllZones]_block_invoke.607.cold.2
- __32-[WPClient stopTrackingAllZones]_block_invoke_2.610
- __32-[WPContinuity sendData:toPeer:]_block_invoke.360
- __32-[WPContinuity sendData:toPeer:]_block_invoke.369
- __32-[WPContinuity sendData:toPeer:]_block_invoke.373
- __33-[WPClient checkAllowDuplicates:]_block_invoke.660
- __33-[WPClient checkAllowDuplicates:]_block_invoke.660.cold.1
- __33-[WPClient checkAllowDuplicates:]_block_invoke.660.cold.2
- __33-[WPClient checkAllowDuplicates:]_block_invoke.666
- __33-[WPClient checkAllowDuplicates:]_block_invoke_2.663
- __33-[WPHomeKit stopScanningForType:]_block_invoke.198
- __35-[WPClient initWithQueue:machName:]_block_invoke.154
- __35-[WPContinuity disconnectFromPeer:]_block_invoke.337
- __36-[WPDeviceScanner deviceDiscovered:]_block_invoke.194
- __36-[WPTest connectToPeer:withOptions:]_block_invoke.262
- __38-[WPClient connectToPeer:withOptions:]_block_invoke.556
- __38-[WPClient connectToPeer:withOptions:]_block_invoke.556.cold.1
- __38-[WPClient connectToPeer:withOptions:]_block_invoke.556.cold.2
- __38-[WPClient connectToPeer:withOptions:]_block_invoke.569
- __38-[WPClient connectToPeer:withOptions:]_block_invoke_2.570
- __38-[WPClient connectToPeer:withOptions:]_block_invoke_2.570.cold.1
- __38-[WPClient connectToPeer:withOptions:]_block_invoke_2.570.cold.2
- __38-[WPNearby connectToPeer:withOptions:]_block_invoke.296
- __39-[WPContinuity initWithDelegate:queue:]_block_invoke.146
- __39-[WPDeviceScanner anyDiscoveredDevice:]_block_invoke.163
- __39-[WPObjectDiscovery devicesDiscovered:]_block_invoke.271
- __39-[WPTest disconnectedDevice:withError:]_block_invoke.342
- __40-[WPClient stopTrackingPeerWithRequest:]_block_invoke.544
- __40-[WPClient stopTrackingPeerWithRequest:]_block_invoke.547.cold.1
- __40-[WPClient stopTrackingPeerWithRequest:]_block_invoke.547.cold.2
- __40-[WPClient stopTrackingPeerWithRequest:]_block_invoke_2.551
- __41-[WPClient startTrackingPeerWithRequest:]_block_invoke.532
- __41-[WPClient startTrackingPeerWithRequest:]_block_invoke.532.cold.1
- __41-[WPClient startTrackingPeerWithRequest:]_block_invoke.532.cold.2
- __41-[WPClient startTrackingPeerWithRequest:]_block_invoke_2.539
- __41-[WPNearby disconnectedDevice:withError:]_block_invoke.411
- __42-[WPAWDL initWithDelegate:queue:machName:]_block_invoke.119
- __42-[WPClient listenToBandwidthNotifications]_block_invoke.636
- __42-[WPClient listenToBandwidthNotifications]_block_invoke.636.cold.1
- __42-[WPClient listenToBandwidthNotifications]_block_invoke.636.cold.2
- __42-[WPClient listenToBandwidthNotifications]_block_invoke_2.639
- __42-[WPHomeKit startCBDiscoveryScan:forType:]_block_invoke.236
- __42-[WPHomeKit startCBDiscoveryScan:forType:]_block_invoke.240
- __42-[WPHomeKit startCBDiscoveryScan:forType:]_block_invoke.246
- __42-[WPHomeKit startCBDiscoveryScan:forType:]_block_invoke.250
- __42-[WPHomeKit startCBDiscoveryScan:forType:]_block_invoke.250.cold.1
- __42-[WPHomeKit startCBDiscoveryScan:forType:]_block_invoke_2.251
- __43-[WPHomeKit startScanningWithData:forType:]_block_invoke.175
- __43-[WPHomeKit startScanningWithData:forType:]_block_invoke.185
- __43-[WPHomeKit startScanningWithData:forType:]_block_invoke.191
- __44-[WPObjectDiscovery initWithDelegate:queue:]_block_invoke.190
- __45-[WPClient updateScanningRequest:withUpdate:]_block_invoke.495
- __45-[WPContinuity disconnectedDevice:withError:]_block_invoke.345
- __45-[WPPairing initWithDelegate:queue:machName:]_block_invoke.147
- __45-[WPTest advertisingStoppedOfType:withError:]_block_invoke.193
- __45-[WPTest advertisingStoppedOfType:withError:]_block_invoke.198
- __46-[WPHeySiri updateScanningRequest:withUpdate:]_block_invoke.193
- __46-[WPObjectDiscovery startScanningWithOptions:]_block_invoke.250
- __46-[WPZoneTracker enteredZone:manufacturerData:]_block_invoke.165
- __46-[WPZoneTracker enteredZone:manufacturerData:]_block_invoke.170
- __47-[WPNearby advertisingStoppedOfType:withError:]_block_invoke.233
- __48-[WPClient updateAdvertisingRequest:withUpdate:]_block_invoke.453
- __49-[WPHeySiri updateAdvertisingRequest:withUpdate:]_block_invoke.173
- __51-[WPContinuity advertisingStoppedOfType:withError:]_block_invoke.206
- __51-[WPObjectDiscovery startScanningWithMode:Timeout:]_block_invoke.225
- __51-[WPTest connectedDevice:withError:shouldDiscover:]_block_invoke.272
- __52-[WPMagicSwitch advertisingStoppedOfType:withError:]_block_invoke.192
- __53-[WPNearby connectedDevice:withError:shouldDiscover:]_block_invoke.309
- __54-[WPTest sentData:toEndpoint:forPeripheral:withError:]_block_invoke.306
- __55-[WPClient sendDataToCharacteristic:inService:forPeer:]_block_invoke.581
- __55-[WPTransfer connectedDevice:withError:shouldDiscover:]_block_invoke.227
- __55-[WPTransfer connectedDevice:withError:shouldDiscover:]_block_invoke.233
- __56-[WPNearby sentData:toEndpoint:forPeripheral:withError:]_block_invoke.377
- __56-[WPTest central:subscribed:toCharacteristic:inService:]_block_invoke.319
- __57-[WPContinuity connectedDevice:withError:shouldDiscover:]_block_invoke.292
- __58-[WPHeySiri(Test) startScanningAndAdvertisingWithOptions:]_block_invoke.284
- __58-[WPHeySiri(Test) startScanningAndAdvertisingWithOptions:]_block_invoke.288
- __58-[WPHeySiri(Test) startScanningAndAdvertisingWithOptions:]_block_invoke.291
- __58-[WPNearby central:subscribed:toCharacteristic:inService:]_block_invoke.390
- __59-[WPDeviceScanner parseCompanyData:forSize:intoDictionary:]_block_invoke.215
- __60-[WPAWDL startConnectionlessAWDLServiceAdvertisingWithData:]_block_invoke.147
- __60-[WPTest startAdvertisingOfType:data:priority:mode:options:]_block_invoke.170
- __60-[WPTransfer central:subscribed:toCharacteristic:inService:]_block_invoke.341
- __61+[WPDObjectDiscoveryData objectDiscoveryReportFromAdvReport:]_block_invoke.141
- __61+[WPDObjectDiscoveryData objectDiscoveryReportFromAdvReport:]_block_invoke.157
- __62-[WPContinuity central:subscribed:toCharacteristic:inService:]_block_invoke.397
- __62-[WPNearby startAdvertisingOfType:data:priority:mode:options:]_block_invoke.208
- __63-[WPNearby discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.318
- __63-[WPNearby discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.323
- __63-[WPNearby discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.328
- __65-[WPTest receivedData:forCharacteristic:inService:forPeripheral:]_block_invoke.312
- __65-[WPTransfer discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.242
- __65-[WPTransfer discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.247
- __65-[WPTransfer discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.250.cold.1
- __65-[WPTransfer discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.254
- __65-[WPTransfer discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.259
- __67-[WPContinuity discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.301
- __67-[WPContinuity discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.304.cold.1
- __67-[WPContinuity discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.308
- __67-[WPContinuity discoveredCharacteristicsAndServices:forPeripheral:]_block_invoke.313
- __67-[WPNearby receivedData:forCharacteristic:inService:forPeripheral:]_block_invoke.383
- __69-[WPTransfer receivedData:forCharacteristic:inService:forPeripheral:]_block_invoke.264
- __69-[WPTransfer receivedData:forCharacteristic:inService:forPeripheral:]_block_invoke.271
- __69-[WPTransfer receivedData:forCharacteristic:inService:forPeripheral:]_block_invoke.283
- __71-[WPContinuity receivedData:forCharacteristic:inService:forPeripheral:]_block_invoke.388
- __73-[WPNearby sentData:forCharacteristic:inService:forPeripheral:withError:]_block_invoke.372
- __75-[WPTransfer sentData:forCharacteristic:inService:forPeripheral:withError:]_block_invoke.323
- __77-[WPContinuity sentData:forCharacteristic:inService:forPeripheral:withError:]_block_invoke.380
- __80-[WPContinuity startScanningForType:withData:mask:peers:boostedScan:duplicates:]_block_invoke.226
- __80-[WPNearby updatedNotificationState:forCharacteristic:inService:withPeripheral:]_block_invoke.336
- __80-[WPNearby updatedNotificationState:forCharacteristic:inService:withPeripheral:]_block_invoke.342
- __82-[WPTest startScanningForType:data:mask:peers:scanMode:rssi:duplicates:scanCache:]_block_invoke.209
- __84-[WPContinuity updatedNotificationState:forCharacteristic:inService:withPeripheral:]_block_invoke.321
- __84-[WPContinuity updatedNotificationState:forCharacteristic:inService:withPeripheral:]_block_invoke.327
- __96-[WPNearby startScanningForType:data:mask:peers:scanMode:rssi:duplicates:scanCache:useCaseList:]_block_invoke.249
- __96-[WPNearby startScanningForType:data:mask:peers:scanMode:rssi:duplicates:scanCache:useCaseList:]_block_invoke.253
- ___26-[WPHeySiri startScanning]_block_invoke
- __block_literal_global.121
- __block_literal_global.122
- __block_literal_global.128
- __block_literal_global.130
- __block_literal_global.140
- __block_literal_global.142
- __block_literal_global.147
- __block_literal_global.148
- __block_literal_global.153
- __block_literal_global.154
- __block_literal_global.158
- __block_literal_global.163
- __block_literal_global.172
- __block_literal_global.173
- __block_literal_global.177
- __block_literal_global.179
- __block_literal_global.188
- __block_literal_global.191
- __block_literal_global.209
- __block_literal_global.212
- __block_literal_global.218
- __block_literal_global.226
- __block_literal_global.234
- __block_literal_global.241
- __block_literal_global.242
- __block_literal_global.246
- __block_literal_global.248
- __block_literal_global.253
- __block_literal_global.263
- __block_literal_global.271
- __block_literal_global.273
- __block_literal_global.281
- __block_literal_global.283
- __block_literal_global.285
- __block_literal_global.289
- __block_literal_global.290
- __block_literal_global.293
- __block_literal_global.294
- __block_literal_global.295
- __block_literal_global.303
- __block_literal_global.310
- __block_literal_global.315
- __block_literal_global.322
- __block_literal_global.329
- __block_literal_global.330
- __block_literal_global.336
- __block_literal_global.338
- __block_literal_global.340
- __block_literal_global.353
- __block_literal_global.354
- __block_literal_global.362
- __block_literal_global.363
- __block_literal_global.367
- __block_literal_global.371
- __block_literal_global.375
- __block_literal_global.376
- __block_literal_global.384
- __block_literal_global.386
- __block_literal_global.394
- __block_literal_global.396
- __block_literal_global.400
- __block_literal_global.406
- __block_literal_global.410
- __block_literal_global.415
- __block_literal_global.427
- __block_literal_global.429
- __block_literal_global.434
- __block_literal_global.443
- __block_literal_global.448
- __block_literal_global.450
- __block_literal_global.452
- __block_literal_global.457
- __block_literal_global.462
- __block_literal_global.467
- __block_literal_global.482
- __block_literal_global.487
- __block_literal_global.492
- __block_literal_global.494
- __block_literal_global.499
- __block_literal_global.504
- __block_literal_global.508
- __block_literal_global.513
- __block_literal_global.515
- __block_literal_global.531
- __block_literal_global.541
- __block_literal_global.543
- __block_literal_global.553
- __block_literal_global.555
- __block_literal_global.561
- __block_literal_global.572
- __block_literal_global.574
- __block_literal_global.576
- __block_literal_global.578
- __block_literal_global.580
- __block_literal_global.590
- __block_literal_global.598
- __block_literal_global.606
- __block_literal_global.616
- __block_literal_global.624
- __block_literal_global.626
- __block_literal_global.631
- __block_literal_global.635
- __block_literal_global.643
- __block_literal_global.657
- __block_literal_global.659
- __block_literal_global.670
- __block_literal_global.678
- __block_literal_global.686
- __block_literal_global.696
- __block_literal_global.704
- __block_literal_global.716
- __block_literal_global.724
- __block_literal_global.732
- __block_literal_global.740
- __block_literal_global.888
- _objc_msgSend$startScanning
- _objc_retainAutoreleaseReturnValue

```

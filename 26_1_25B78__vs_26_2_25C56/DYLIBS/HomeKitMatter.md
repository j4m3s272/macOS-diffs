## HomeKitMatter

> `/System/Library/PrivateFrameworks/HomeKitMatter.framework/Versions/A/HomeKitMatter`

```diff

-1371.2.9.0.0
-  __TEXT.__text: 0x15dfd8
+1388.3.6.4.1
+  __TEXT.__text: 0x1631a4
   __TEXT.__auth_stubs: 0x880
-  __TEXT.__objc_methlist: 0xa304
+  __TEXT.__objc_methlist: 0xa85c
   __TEXT.__const: 0x178
   __TEXT.__dlopen_cstrs: 0x58
-  __TEXT.__gcc_except_tab: 0x2dd0
-  __TEXT.__cstring: 0x6801
-  __TEXT.__oslogstring: 0x263c8
+  __TEXT.__gcc_except_tab: 0x2d54
+  __TEXT.__cstring: 0x6b1c
+  __TEXT.__oslogstring: 0x26ebc
   __TEXT.__ustring: 0x68
-  __TEXT.__unwind_info: 0x2e98
-  __TEXT.__objc_classname: 0x1440
-  __TEXT.__objc_methname: 0x253e6
-  __TEXT.__objc_methtype: 0x3b68
-  __TEXT.__objc_stubs: 0x15820
-  __DATA_CONST.__got: 0x930
-  __DATA_CONST.__const: 0xc10
-  __DATA_CONST.__objc_classlist: 0x418
+  __TEXT.__unwind_info: 0x2f58
+  __TEXT.__objc_classname: 0x14b3
+  __TEXT.__objc_methname: 0x26013
+  __TEXT.__objc_methtype: 0x3e45
+  __TEXT.__objc_stubs: 0x16180
+  __DATA_CONST.__got: 0x950
+  __DATA_CONST.__const: 0xc48
+  __DATA_CONST.__objc_classlist: 0x438
   __DATA_CONST.__objc_catlist: 0x50
   __DATA_CONST.__objc_protolist: 0x128
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6a08
+  __DATA_CONST.__objc_selrefs: 0x6cb0
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x2d8
+  __DATA_CONST.__objc_superrefs: 0x2f8
   __DATA_CONST.__objc_arraydata: 0x248
   __AUTH_CONST.__auth_got: 0x450
   __AUTH_CONST.__const: 0x5520
-  __AUTH_CONST.__cfstring: 0x6a20
-  __AUTH_CONST.__objc_const: 0xf4a0
-  __AUTH_CONST.__objc_intobj: 0x1740
+  __AUTH_CONST.__cfstring: 0x6d00
+  __AUTH_CONST.__objc_const: 0xfc70
+  __AUTH_CONST.__objc_intobj: 0x1788
   __AUTH_CONST.__objc_arrayobj: 0x180
   __AUTH_CONST.__objc_doubleobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH.__objc_data: 0x1d60
-  __DATA.__objc_ivar: 0xacc
+  __AUTH.__objc_data: 0x1ea0
+  __DATA.__objc_ivar: 0xb2c
   __DATA.__data: 0xde0
-  __DATA.__bss: 0x3f8
+  __DATA.__bss: 0x450
   __DATA_DIRTY.__objc_data: 0xb90
-  __DATA_DIRTY.__bss: 0xe0
+  __DATA_DIRTY.__bss: 0xd8
   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /System/Library/PrivateFrameworks/UARPKit.framework/Versions/A/UARPKit
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 986AC462-5A90-311D-900F-A672EA994BA4
-  Functions: 4288
-  Symbols:   10309
+  UUID: 34698BB9-0D0C-3B4E-8D13-F3CDAC4D4803
+  Functions: 4395
+  Symbols:   10562
   CStrings:  0
 
Symbols:
+ +[HMMTRAccessoryServer shouldRetryPairingWithCommissioningSessionEstablishmentError:]
+ +[HMMTRAnnounceOtaSchedulerTimer logCategory]
+ +[HMMTRFeatures disableFeatureMatterHRAPDeviceTypesForTests]
+ +[HMMTRFeatures enableFeatureMatterHRAPDeviceTypesForTests]
+ +[HMMTRFeatures unsetFeatureMatterHRAPDeviceTypesForTests]
+ +[HMMTRProtocolMap resetCachedProtocolMapForTesting]
+ +[HMMTRQueryImageResponseBusyTimer logCategory]
+ +[HMMTRWEDPollingTimer logCategory]
+ -[HMMTRAccessoryServer _cleanupAnnounceOtaProviderSchedulerTimer]
+ -[HMMTRAccessoryServer _cleanupMatterSoftwareUpdateBusyTimer]
+ -[HMMTRAccessoryServer _collectThreadNetworkCredentials:completion:]
+ -[HMMTRAccessoryServer _collectWiFiNetworkCredentials:completion:]
+ -[HMMTRAccessoryServer _commissioning:complete:abstractMetrics:]
+ -[HMMTRAccessoryServer _commissioningAndPairedNodeRecoveryComplete:abstractMetrics:]
+ -[HMMTRAccessoryServer _computeSetupPayloadString]
+ -[HMMTRAccessoryServer _createCommissioningOperationWithParameters:setupPayload:]
+ -[HMMTRAccessoryServer _parametersForNewCommissioning]
+ -[HMMTRAccessoryServer _startNewCommissioningWithPayload:]
+ -[HMMTRAccessoryServer _syncAbortStagingWithError:context:]
+ -[HMMTRAccessoryServer _threadScanRequired]
+ -[HMMTRAccessoryServer _wifiScanRequired]
+ -[HMMTRAccessoryServer activeAnnounceOtaSchedulerTimer]
+ -[HMMTRAccessoryServer announceOtaQueue]
+ -[HMMTRAccessoryServer busyImageResponseTimer]
+ -[HMMTRAccessoryServer commissioning:completedDeviceAttestation:error:completion:]
+ -[HMMTRAccessoryServer commissioning:failedWithError:metrics:]
+ -[HMMTRAccessoryServer commissioning:readCommissioneeInfo:]
+ -[HMMTRAccessoryServer commissioning:succeededForNodeID:metrics:]
+ -[HMMTRAccessoryServer commissioningProvisionedNetworkCredentials:]
+ -[HMMTRAccessoryServer commissioningStartingNetworkScan:]
+ -[HMMTRAccessoryServer currentCommissioning]
+ -[HMMTRAccessoryServer dispatchedNetworkScanEnd]
+ -[HMMTRAccessoryServer hasBusyImageResponseTimer]
+ -[HMMTRAccessoryServer hasOtaProviderSchedulerTimer]
+ -[HMMTRAccessoryServer matchedSetupPayload]
+ -[HMMTRAccessoryServer resetBusyImageResponseCounter]
+ -[HMMTRAccessoryServer scheduleOrExecuteOTAProviderAnnouncement:initiatorType:immediateAnnouncement:endpoint:delayCounter:isUserTriggered:]
+ -[HMMTRAccessoryServer setActiveAnnounceOtaSchedulerTimer:]
+ -[HMMTRAccessoryServer setBusyImageResponseTimer:]
+ -[HMMTRAccessoryServer setCurrentCommissioning:]
+ -[HMMTRAccessoryServer setDispatchedNetworkScanEnd:]
+ -[HMMTRAccessoryServer setMatchedSetupPayload:]
+ -[HMMTRAccessoryServer startBusyImageResponseTimer:timeInterval:endpoint:requestParams:queue:]
+ -[HMMTRAccessoryServer startOtaProviderSchedulerTimer:endpoint:queue:]
+ -[HMMTRAccessoryServer stopBusyImageResponseTimer]
+ -[HMMTRAccessoryServer stopOtaProviderSchedulerTimer]
+ -[HMMTRAccessoryServerBrowser _isWedPollingAllowed]
+ -[HMMTRAccessoryServerBrowser _pollWedAccessories]
+ -[HMMTRAccessoryServerBrowser announceOtaProviderForNodeID:isRetry:isUserTriggered:timeZone:]
+ -[HMMTRAccessoryServerBrowser setWedPollingTimer:]
+ -[HMMTRAccessoryServerBrowser wedPollingTimer]
+ -[HMMTRAnnounceOtaScheduler .cxx_destruct]
+ -[HMMTRAnnounceOtaScheduler _currentTimeComponents]
+ -[HMMTRAnnounceOtaScheduler _getSoftwareInstallingWindowBeginHour]
+ -[HMMTRAnnounceOtaScheduler _getSoftwareInstallingWindowBeginMinute]
+ -[HMMTRAnnounceOtaScheduler _getSoftwareInstallingWindowBeginSecond]
+ -[HMMTRAnnounceOtaScheduler _getSoftwareInstallingWindowEndHour]
+ -[HMMTRAnnounceOtaScheduler _getSoftwareInstallingWindowEndMinute]
+ -[HMMTRAnnounceOtaScheduler _getSoftwareInstallingWindowEndSecond]
+ -[HMMTRAnnounceOtaScheduler _homeCalendar]
+ -[HMMTRAnnounceOtaScheduler _isWithinUpdateTimeWindowForComponents:windowBegin:windowEnd:]
+ -[HMMTRAnnounceOtaScheduler _secondsSinceMidnightForHour:minute:second:]
+ -[HMMTRAnnounceOtaScheduler _secondsUntilInstallationWindowBeginForComponents:targetDateTime:]
+ -[HMMTRAnnounceOtaScheduler calendar]
+ -[HMMTRAnnounceOtaScheduler homeTimeZone]
+ -[HMMTRAnnounceOtaScheduler init:]
+ -[HMMTRAnnounceOtaScheduler isWithinUpdateTimeWindow]
+ -[HMMTRAnnounceOtaScheduler secondsUntilInstallationWindowBegin]
+ -[HMMTRAnnounceOtaScheduler setCalendar:]
+ -[HMMTRAnnounceOtaSchedulerTimer .cxx_destruct]
+ -[HMMTRAnnounceOtaSchedulerTimer endpoint]
+ -[HMMTRAnnounceOtaSchedulerTimer init:server:nodeID:endpoint:queue:]
+ -[HMMTRAnnounceOtaSchedulerTimer logIdentifier]
+ -[HMMTRAnnounceOtaSchedulerTimer nodeID]
+ -[HMMTRAnnounceOtaSchedulerTimer queue]
+ -[HMMTRAnnounceOtaSchedulerTimer server]
+ -[HMMTRAnnounceOtaSchedulerTimer setEndpoint:]
+ -[HMMTRAnnounceOtaSchedulerTimer setNodeID:]
+ -[HMMTRAnnounceOtaSchedulerTimer setQueue:]
+ -[HMMTRAnnounceOtaSchedulerTimer setServer:]
+ -[HMMTRAnnounceOtaSchedulerTimer setTimeInterval:]
+ -[HMMTRAnnounceOtaSchedulerTimer setUpdateTimer:]
+ -[HMMTRAnnounceOtaSchedulerTimer start]
+ -[HMMTRAnnounceOtaSchedulerTimer stop]
+ -[HMMTRAnnounceOtaSchedulerTimer timeInterval]
+ -[HMMTRAnnounceOtaSchedulerTimer timerDidFire:]
+ -[HMMTRAnnounceOtaSchedulerTimer updateTimer]
+ -[HMMTRAttestationStatus accessoryServer:completedDeviceAttestation:error:completion:]
+ -[HMMTRAttestationStatus populateAttestationParameters:]
+ -[HMMTRQueryImageResponseBusyTimer .cxx_destruct]
+ -[HMMTRQueryImageResponseBusyTimer endpoint]
+ -[HMMTRQueryImageResponseBusyTimer initWithServer:softwareUpdateProvider:timeInterval:endpoint:requestParams:queue:]
+ -[HMMTRQueryImageResponseBusyTimer logIdentifier]
+ -[HMMTRQueryImageResponseBusyTimer queue]
+ -[HMMTRQueryImageResponseBusyTimer requestParams]
+ -[HMMTRQueryImageResponseBusyTimer server]
+ -[HMMTRQueryImageResponseBusyTimer setEndpoint:]
+ -[HMMTRQueryImageResponseBusyTimer setQueue:]
+ -[HMMTRQueryImageResponseBusyTimer setRequestParams:]
+ -[HMMTRQueryImageResponseBusyTimer setServer:]
+ -[HMMTRQueryImageResponseBusyTimer setSoftwareUpdateProvider:]
+ -[HMMTRQueryImageResponseBusyTimer setUpdateTimer:]
+ -[HMMTRQueryImageResponseBusyTimer softwareUpdateProvider]
+ -[HMMTRQueryImageResponseBusyTimer start]
+ -[HMMTRQueryImageResponseBusyTimer stop]
+ -[HMMTRQueryImageResponseBusyTimer timerDidFire:]
+ -[HMMTRQueryImageResponseBusyTimer updateTimer]
+ -[HMMTRSoftwareUpdateProvider notifyUpdateRequestedForNodeID:isUserTriggered:isRetry:timeZone:]
+ -[HMMTRSoftwareUpdateProvider triggerQueryImageWithPairing:initiationType:requestParams:completionHandler:]
+ -[HMMTRThreadRadioManager _connectToAccessoryWithExtendedMACAddress:asRetry:completion:]
+ -[HMMTRWEDPollingTimer .cxx_destruct]
+ -[HMMTRWEDPollingTimer _scheduleNextPolling]
+ -[HMMTRWEDPollingTimer attemptCount]
+ -[HMMTRWEDPollingTimer browser]
+ -[HMMTRWEDPollingTimer dealloc]
+ -[HMMTRWEDPollingTimer initWithBrowser:queue:]
+ -[HMMTRWEDPollingTimer logIdentifier]
+ -[HMMTRWEDPollingTimer pollingActive]
+ -[HMMTRWEDPollingTimer pollingTimer]
+ -[HMMTRWEDPollingTimer queue]
+ -[HMMTRWEDPollingTimer setAttemptCount:]
+ -[HMMTRWEDPollingTimer setBrowser:]
+ -[HMMTRWEDPollingTimer setPollingActive:]
+ -[HMMTRWEDPollingTimer setPollingTimer:]
+ -[HMMTRWEDPollingTimer setQueue:]
+ -[HMMTRWEDPollingTimer startPolling]
+ -[HMMTRWEDPollingTimer stopPolling]
+ -[HMMTRWEDPollingTimer timerDidFire:]
+ GCC_except_table1001
+ GCC_except_table1005
+ GCC_except_table1009
+ GCC_except_table1014
+ GCC_except_table1057
+ GCC_except_table1063
+ GCC_except_table1065
+ GCC_except_table1192
+ GCC_except_table1260
+ GCC_except_table1306
+ GCC_except_table1314
+ GCC_except_table1365
+ GCC_except_table1373
+ GCC_except_table1447
+ GCC_except_table1476
+ GCC_except_table1674
+ GCC_except_table1717
+ GCC_except_table1871
+ GCC_except_table1872
+ GCC_except_table1873
+ GCC_except_table1876
+ GCC_except_table1896
+ GCC_except_table1897
+ GCC_except_table1898
+ GCC_except_table1899
+ GCC_except_table1900
+ GCC_except_table1903
+ GCC_except_table1907
+ GCC_except_table1908
+ GCC_except_table1909
+ GCC_except_table1910
+ GCC_except_table1911
+ GCC_except_table1912
+ GCC_except_table1971
+ GCC_except_table1979
+ GCC_except_table2062
+ GCC_except_table2176
+ GCC_except_table2178
+ GCC_except_table2208
+ GCC_except_table2218
+ GCC_except_table2220
+ GCC_except_table2271
+ GCC_except_table2320
+ GCC_except_table2388
+ GCC_except_table2665
+ GCC_except_table2669
+ GCC_except_table2723
+ GCC_except_table2756
+ GCC_except_table2797
+ GCC_except_table2824
+ GCC_except_table2825
+ GCC_except_table2826
+ GCC_except_table2848
+ GCC_except_table2849
+ GCC_except_table2850
+ GCC_except_table2851
+ GCC_except_table2852
+ GCC_except_table2853
+ GCC_except_table2854
+ GCC_except_table2855
+ GCC_except_table2867
+ GCC_except_table2869
+ GCC_except_table2888
+ GCC_except_table2903
+ GCC_except_table2909
+ GCC_except_table2922
+ GCC_except_table2925
+ GCC_except_table2929
+ GCC_except_table2944
+ GCC_except_table2947
+ GCC_except_table2951
+ GCC_except_table2953
+ GCC_except_table2972
+ GCC_except_table2978
+ GCC_except_table2983
+ GCC_except_table2995
+ GCC_except_table3048
+ GCC_except_table3049
+ GCC_except_table3426
+ GCC_except_table3427
+ GCC_except_table3428
+ GCC_except_table3432
+ GCC_except_table3438
+ GCC_except_table3441
+ GCC_except_table3457
+ GCC_except_table3472
+ GCC_except_table3540
+ GCC_except_table3541
+ GCC_except_table3570
+ GCC_except_table3601
+ GCC_except_table3605
+ GCC_except_table3614
+ GCC_except_table3633
+ GCC_except_table3636
+ GCC_except_table3678
+ GCC_except_table3682
+ GCC_except_table3700
+ GCC_except_table3702
+ GCC_except_table3723
+ GCC_except_table3800
+ GCC_except_table3847
+ GCC_except_table3867
+ GCC_except_table3891
+ GCC_except_table3895
+ GCC_except_table3910
+ GCC_except_table3911
+ GCC_except_table3912
+ GCC_except_table3918
+ GCC_except_table3925
+ GCC_except_table3965
+ GCC_except_table3985
+ GCC_except_table4046
+ GCC_except_table4052
+ GCC_except_table4055
+ GCC_except_table4140
+ GCC_except_table4141
+ GCC_except_table4198
+ GCC_except_table4201
+ GCC_except_table4265
+ GCC_except_table4325
+ GCC_except_table4331
+ GCC_except_table4337
+ GCC_except_table4341
+ GCC_except_table4375
+ GCC_except_table882
+ GCC_except_table924
+ GCC_except_table989
+ GCC_except_table995
+ GCC_except_table997
+ GCC_except_table999
+ OBJC_IVAR_$_HMMTRAccessoryServer._activeAnnounceOtaSchedulerTimer
+ OBJC_IVAR_$_HMMTRAccessoryServer._announceOtaQueue
+ OBJC_IVAR_$_HMMTRAccessoryServer._busyImageResponseTimer
+ OBJC_IVAR_$_HMMTRAccessoryServer._currentCommissioning
+ OBJC_IVAR_$_HMMTRAccessoryServer._dispatchedNetworkScanEnd
+ OBJC_IVAR_$_HMMTRAccessoryServer._matchedSetupPayload
+ OBJC_IVAR_$_HMMTRAccessoryServerBrowser._wedPollingTimer
+ OBJC_IVAR_$_HMMTRAnnounceOtaScheduler._calendar
+ OBJC_IVAR_$_HMMTRAnnounceOtaScheduler._homeTimeZone
+ OBJC_IVAR_$_HMMTRAnnounceOtaSchedulerTimer._endpoint
+ OBJC_IVAR_$_HMMTRAnnounceOtaSchedulerTimer._nodeID
+ OBJC_IVAR_$_HMMTRAnnounceOtaSchedulerTimer._queue
+ OBJC_IVAR_$_HMMTRAnnounceOtaSchedulerTimer._server
+ OBJC_IVAR_$_HMMTRAnnounceOtaSchedulerTimer._timeInterval
+ OBJC_IVAR_$_HMMTRAnnounceOtaSchedulerTimer._updateTimer
+ OBJC_IVAR_$_HMMTRQueryImageResponseBusyTimer._endpoint
+ OBJC_IVAR_$_HMMTRQueryImageResponseBusyTimer._queue
+ OBJC_IVAR_$_HMMTRQueryImageResponseBusyTimer._requestParams
+ OBJC_IVAR_$_HMMTRQueryImageResponseBusyTimer._server
+ OBJC_IVAR_$_HMMTRQueryImageResponseBusyTimer._softwareUpdateProvider
+ OBJC_IVAR_$_HMMTRQueryImageResponseBusyTimer._updateTimer
+ OBJC_IVAR_$_HMMTRWEDPollingTimer._attemptCount
+ OBJC_IVAR_$_HMMTRWEDPollingTimer._browser
+ OBJC_IVAR_$_HMMTRWEDPollingTimer._pollingActive
+ OBJC_IVAR_$_HMMTRWEDPollingTimer._pollingTimer
+ OBJC_IVAR_$_HMMTRWEDPollingTimer._queue
+ _HMMTRAnnounceOtaTimerInitatorTypeAsString
+ _HMMTRQueryImageInitiationTypeAsString
+ _OBJC_CLASS_$_HMMTRAnnounceOtaScheduler
+ _OBJC_CLASS_$_HMMTRAnnounceOtaSchedulerTimer
+ _OBJC_CLASS_$_HMMTRQueryImageResponseBusyTimer
+ _OBJC_CLASS_$_HMMTRWEDPollingTimer
+ _OBJC_CLASS_$_MTRAttributeRequestPath
+ _OBJC_CLASS_$_MTRCommissioningOperation
+ _OBJC_CLASS_$_MTRNetworkCommissioningClusterScanNetworksResponseParams
+ _OBJC_CLASS_$_NSDateComponents
+ _OBJC_METACLASS_$_HMMTRAnnounceOtaScheduler
+ _OBJC_METACLASS_$_HMMTRAnnounceOtaSchedulerTimer
+ _OBJC_METACLASS_$_HMMTRQueryImageResponseBusyTimer
+ _OBJC_METACLASS_$_HMMTRWEDPollingTimer
+ __100-[HMMTRAccessoryServer _writeCharacteristicValues:responseTuples:completionQueue:completionHandler:]_block_invoke.618
+ __100-[HMMTRAccessoryServer _writeCharacteristicValues:responseTuples:completionQueue:completionHandler:]_block_invoke_2.619
+ __101-[HMMTRAccessoryServer updateAccessoryControlToIncludeAdministratorNodes:sharedUserNodes:completion:]_block_invoke.971
+ __102-[HMMTRAccessoryServer updateAllCharacteristicValuesPostHAPServiceEnumerationForAccessory:completion:]_block_invoke.909
+ __107-[HMMTRAccessoryServerBrowser _fetchDevicePairingsForSystemCommissionerDeviceWithNodeID:completionHandler:]_block_invoke.246
+ __110-[HMMTRAccessoryServerBrowser removeAllDevicePairingsForSystemCommissionerDeviceWithNodeID:completionHandler:]_block_invoke.252
+ __112-[HMMTRAccessoryServer _updateAdditionalCharacteristicsFromCharacteristicUpdate:service:path:completionHandler:]_block_invoke.410
+ __114-[HMMTRAccessoryServer announceOtaProvider:providerEndpoint:immediateAnnouncement:delayCounter:completionHandler:]_block_invoke.1024
+ __114-[HMMTRAccessoryServer announceOtaProvider:providerEndpoint:immediateAnnouncement:delayCounter:completionHandler:]_block_invoke.1027
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.593
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.594
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.595
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.596
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.599
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.600
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.603
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.606
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.612
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.615
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke_2.604
+ __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke_2.607
+ __119-[HMMTRAccessoryServerBrowser removeDevicePairingFabricForSystemCommissionerDeviceWithNodeID:fabric:completionHandler:]_block_invoke.238
+ __139-[HMMTRAccessoryServer scheduleOrExecuteOTAProviderAnnouncement:initiatorType:immediateAnnouncement:endpoint:delayCounter:isUserTriggered:]_block_invoke.534
+ __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.394
+ __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.401
+ __278-[HMMTRAccessoryServerBrowser _stageAccessoryServerWithSetupPayload:deviceCredentialHandler:wifiScanResultsHandler:threadScanResultsHandler:readyToCancelHandler:progressUpdateHandler:commissioneeInfoHandler:scanningNetworks:hasPriorSuccessfulPairing:category:completionHandler:]_block_invoke.218
+ __37-[HMMTRAccessoryServer finishPairing]_block_invoke.881
+ __37-[HMMTRAccessoryServer timerDidFire:]_block_invoke.287
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.746
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.749
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.750
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.754
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.758
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.761
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.766
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.767
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke_2.751
+ __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke_2.768
+ __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.143
+ __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.145
+ __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.147
+ __42-[HMMTRAccessoryServer _setupMatterDevice]_block_invoke.336
+ __43-[HMMTRAccessoryServer _setupThreadPairing]_block_invoke.545
+ __43-[HMMTRAccessoryServer _unpair:completion:]_block_invoke.324
+ __43-[HMMTRAccessoryServer discoverAccessories]_block_invoke.329
+ __47-[HMMTRAccessoryServer processAttributeReport:]_block_invoke.1115
+ __49-[HMMTRAccessoryServerBrowser startBluetoothScan]_block_invoke.431
+ __51-[HMMTRAccessoryServer device:receivedEventReport:]_block_invoke.1116
+ __52-[HMMTRAccessoryServer populateACLEntriesForPairing]_block_invoke.743
+ __52-[HMMTRAccessoryServerBrowser _cleanupStagedServers]_block_invoke.369
+ __55-[HMMTRAccessoryServer device:receivedAttributeReport:]_block_invoke.1113
+ __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.475
+ __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.476
+ __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.477
+ __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.480
+ __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.481
+ __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.482
+ __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.497
+ __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.498
+ __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.499
+ __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.503
+ __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.504
+ __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.505
+ __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1031
+ __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1035
+ __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1041
+ __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1046
+ __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.483
+ __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.484
+ __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.485
+ __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.486
+ __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.491
+ __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.496
+ __62-[HMMTRAccessoryServerBrowser stopDiscoveringAccessoryServers]_block_invoke.196
+ __63-[HMMTRAccessoryServer _handlePairingFailureWithError:context:]_block_invoke.945
+ __63-[HMMTRAccessoryServer _handlePairingFailureWithError:context:]_block_invoke.946
+ __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.571
+ __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.572
+ __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.573
+ __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.574
+ __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.575
+ __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.576
+ __64-[HMMTRAccessoryServer _commissioning:complete:abstractMetrics:]_block_invoke.1065
+ __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.517
+ __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.518
+ __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.519
+ __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.522
+ __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.523
+ __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1073
+ __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1074
+ __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1075
+ __64-[HMMTRAccessoryServerBrowser _initializeAndStartBonjourBrowser]_block_invoke.155
+ __65-[HMMTRAccessoryServer stopPairingWithError:metricsReadyHandler:]_block_invoke.302
+ __66-[HMMTRAccessoryServer _fetchCurrentPairingWithCompletionHandler:]_block_invoke.512
+ __66-[HMMTRAccessoryServer _fetchCurrentPairingWithCompletionHandler:]_block_invoke.513
+ __66-[HMMTRAccessoryServer _fetchCurrentPairingWithCompletionHandler:]_block_invoke.514
+ __66-[HMMTRAccessoryServer _fetchCurrentPairingWithCompletionHandler:]_block_invoke.515
+ __66-[HMMTRAccessoryServer _fetchCurrentPairingWithCompletionHandler:]_block_invoke.516
+ __68-[HMMTRAccessoryServer fetchLastKnownPairingsWithCompletionHandler:]_block_invoke.506
+ __68-[HMMTRAccessoryServer fetchLastKnownPairingsWithCompletionHandler:]_block_invoke.507
+ __68-[HMMTRAccessoryServer fetchLastKnownPairingsWithCompletionHandler:]_block_invoke.508
+ __68-[HMMTRAccessoryServer fetchLastKnownPairingsWithCompletionHandler:]_block_invoke.511
+ __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.560
+ __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.561
+ __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.562
+ __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.565
+ __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.569
+ __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.570
+ __69-[HMMTRAccessoryServer readPairingWindowStatusWithCompletionHandler:]_block_invoke.462
+ __69-[HMMTRAccessoryServer readPairingWindowStatusWithCompletionHandler:]_block_invoke.467
+ __69-[HMMTRAccessoryServer readPairingWindowStatusWithCompletionHandler:]_block_invoke.471
+ __69-[HMMTRAccessoryServer readPairingWindowStatusWithCompletionHandler:]_block_invoke.472
+ __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.197
+ __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.200
+ __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.206
+ __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.208
+ __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke_2.207
+ __72-[HMMTRAccessoryServer _openPairingWindowForDuration:completionHandler:]_block_invoke.437
+ __72-[HMMTRAccessoryServer _openPairingWindowForDuration:completionHandler:]_block_invoke.443
+ __72-[HMMTRAccessoryServer _openPairingWindowForDuration:completionHandler:]_block_invoke.446
+ __72-[HMMTRAccessoryServer _openPairingWindowForDuration:completionHandler:]_block_invoke.449
+ __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.548
+ __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.549
+ __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.550
+ __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.554
+ __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.558
+ __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.559
+ __72-[HMMTRAccessoryServer queueAccessoryOperation:highPriority:completion:]_block_invoke.269
+ __72-[HMMTRAccessoryServer queueAccessoryOperation:highPriority:completion:]_block_invoke.270
+ __72-[HMMTRAccessoryServer queueAccessoryOperation:highPriority:completion:]_block_invoke.271
+ __72-[HMMTRAccessoryServer queueAccessoryOperation:highPriority:completion:]_block_invoke.276
+ __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.935
+ __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.936
+ __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.943
+ __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.944
+ __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke_2.937
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.910
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.920
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.928
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.929
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.933
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.934
+ __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke_2.924
+ __76-[HMMTRAccessoryServer removePairingForCurrentControllerOnQueue:completion:]_block_invoke.309
+ __76-[HMMTRAccessoryServer removePairingForCurrentControllerOnQueue:completion:]_block_invoke.310
+ __76-[HMMTRAccessoryServer removePairingForCurrentControllerOnQueue:completion:]_block_invoke.311
+ __76-[HMMTRAccessoryServer removePairingForCurrentControllerOnQueue:completion:]_block_invoke.315
+ __76-[HMMTRAccessoryServer removePairingForCurrentControllerOnQueue:completion:]_block_invoke.318
+ __76-[HMMTRAccessoryServer removePairingForCurrentControllerOnQueue:completion:]_block_invoke.319
+ __76-[HMMTRAccessoryServer removePairingForCurrentControllerOnQueue:completion:]_block_invoke.322
+ __76-[HMMTRAccessoryServer removePairingForCurrentControllerOnQueue:completion:]_block_invoke_2.312
+ __76-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithNodeID:completion:]_block_invoke.211
+ __79-[HMMTRAccessoryServer updateAllCharacteristicValuesPostHAPServiceEnumeration:]_block_invoke.907
+ __79-[HMMTRAccessoryServerBrowser _updateAccessoryControlListForServer:completion:]_block_invoke.388
+ __82-[HMMTRAccessoryServer fetchColorControlClusterForHapAccessory:completionHandler:]_block_invoke.1047
+ __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.1000
+ __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.1001
+ __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.1004
+ __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.1008
+ __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.1009
+ __82-[HMMTRAccessoryServerBrowser _discriminator:vendorID:productID:CM:fromTXTRecord:]_block_invoke.169
+ __82-[HMMTRAccessoryServerBrowser _discriminator:vendorID:productID:CM:fromTXTRecord:]_block_invoke.171
+ __83-[HMMTRAccessoryServer updateAccessoryControlToRemoveAdministratorNode:completion:]_block_invoke.974
+ __84-[HMMTRAccessoryServer _queueOpenPairingWindowWithPINForDuration:completionHandler:]_block_invoke.451
+ __84-[HMMTRAccessoryServer _queueOpenPairingWindowWithPINForDuration:completionHandler:]_block_invoke.453
+ __84-[HMMTRAccessoryServer _queueOpenPairingWindowWithPINForDuration:completionHandler:]_block_invoke.454
+ __84-[HMMTRAccessoryServer _queueOpenPairingWindowWithPINForDuration:completionHandler:]_block_invoke.460
+ __84-[HMMTRAccessoryServer _queueOpenPairingWindowWithPINForDuration:completionHandler:]_block_invoke.461
+ __84-[HMMTRAccessoryServer _updatedCharacteristicsForAttributeReport:completionHandler:]_block_invoke.417
+ __84-[HMMTRAccessoryServer _updatedCharacteristicsForAttributeReport:completionHandler:]_block_invoke.419
+ __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1010
+ __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1011
+ __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1012
+ __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1013
+ __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1019
+ __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1020
+ __86-[HMMTRAccessoryServer _fetchAdditionalThreadNetworkInformationFromDevice:completion:]_block_invoke.1076
+ __86-[HMMTRAccessoryServer _fetchAdditionalThreadNetworkInformationFromDevice:completion:]_block_invoke.1077
+ __86-[HMMTRAttestationStatus accessoryServer:completedDeviceAttestation:error:completion:]_block_invoke.12
+ __86-[HMMTRAttestationStatus accessoryServer:completedDeviceAttestation:error:completion:]_block_invoke.14
+ __86-[HMMTRAttestationStatus accessoryServer:completedDeviceAttestation:error:completion:]_block_invoke.15
+ __86-[HMMTRAttestationStatus accessoryServer:completedDeviceAttestation:error:completion:]_block_invoke.16
+ __86-[HMMTRAttestationStatus accessoryServer:completedDeviceAttestation:error:completion:]_block_invoke.22
+ __86-[HMMTRAttestationStatus accessoryServer:completedDeviceAttestation:error:completion:]_block_invoke.9
+ __88-[HMMTRAccessoryServerBrowser handleUpdateNotificationsEnabled:forFabric:keepAliveOnly:]_block_invoke.417
+ __88-[HMMTRThreadRadioManager _connectToAccessoryWithExtendedMACAddress:asRetry:completion:]_block_invoke.25
+ __92-[HMMTRAccessoryServer _createFirmwareUpdateServiceWithInstanceID:device:completionHandler:]_block_invoke.896
+ __92-[HMMTRAccessoryServerBrowser _createCHIPAccessoryForNodeID:ifPaired:fabricUUID:fatalError:]_block_invoke.382
+ __92-[HMMTRAccessoryServerBrowser _createCHIPAccessoryForNodeID:ifPaired:fabricUUID:fatalError:]_block_invoke.385
+ __94-[HMMTRAccessoryServer updateAccessoryControlToAdministratorNodes:sharedUserNodes:completion:]_block_invoke.968
+ __94-[HMMTRAccessoryServerBrowser _handleAddOrUpdateWithDiscriminator:vendorID:productID:overBLE:]_block_invoke.178
+ __97-[HMMTRAccessoryServerBrowser removeAccessoryServer:fromDiscoveredAccessoryServerListWithReason:]_block_invoke.353
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.623
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.624
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.625
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.626
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.629
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.636
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.637
+ __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke_2.633
+ __99-[HMMTRAccessoryServerBrowser removeSystemCommissionerFabricAccessoryWithNodeID:completionHandler:]_block_invoke.230
+ __Block_byref_object_copy_.10656
+ __Block_byref_object_copy_.11433
+ __Block_byref_object_copy_.12051
+ __Block_byref_object_copy_.12733
+ __Block_byref_object_copy_.12887
+ __Block_byref_object_copy_.2099
+ __Block_byref_object_copy_.3599
+ __Block_byref_object_copy_.3902
+ __Block_byref_object_copy_.4972
+ __Block_byref_object_copy_.6143
+ __Block_byref_object_copy_.8022
+ __Block_byref_object_copy_.8398
+ __Block_byref_object_copy_.9657
+ __Block_byref_object_dispose_.10657
+ __Block_byref_object_dispose_.11434
+ __Block_byref_object_dispose_.12052
+ __Block_byref_object_dispose_.12734
+ __Block_byref_object_dispose_.12888
+ __Block_byref_object_dispose_.2100
+ __Block_byref_object_dispose_.3600
+ __Block_byref_object_dispose_.3903
+ __Block_byref_object_dispose_.4973
+ __Block_byref_object_dispose_.6144
+ __Block_byref_object_dispose_.8023
+ __Block_byref_object_dispose_.8399
+ __Block_byref_object_dispose_.9658
+ __OBJC_$_CLASS_METHODS_HMMTRAnnounceOtaSchedulerTimer
+ __OBJC_$_CLASS_METHODS_HMMTRQueryImageResponseBusyTimer
+ __OBJC_$_CLASS_METHODS_HMMTRWEDPollingTimer
+ __OBJC_$_INSTANCE_METHODS_HMMTRAnnounceOtaScheduler
+ __OBJC_$_INSTANCE_METHODS_HMMTRAnnounceOtaSchedulerTimer
+ __OBJC_$_INSTANCE_METHODS_HMMTRQueryImageResponseBusyTimer
+ __OBJC_$_INSTANCE_METHODS_HMMTRWEDPollingTimer
+ __OBJC_$_INSTANCE_VARIABLES_HMMTRAnnounceOtaScheduler
+ __OBJC_$_INSTANCE_VARIABLES_HMMTRAnnounceOtaSchedulerTimer
+ __OBJC_$_INSTANCE_VARIABLES_HMMTRQueryImageResponseBusyTimer
+ __OBJC_$_INSTANCE_VARIABLES_HMMTRWEDPollingTimer
+ __OBJC_$_PROP_LIST_HMMTRAnnounceOtaScheduler
+ __OBJC_$_PROP_LIST_HMMTRAnnounceOtaSchedulerTimer
+ __OBJC_$_PROP_LIST_HMMTRQueryImageResponseBusyTimer
+ __OBJC_$_PROP_LIST_HMMTRWEDPollingTimer
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_MTRCommissioningDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_MTRCommissioningDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_MTRCommissioningDelegate
+ __OBJC_$_PROTOCOL_REFS_MTRCommissioningDelegate
+ __OBJC_CLASS_PROTOCOLS_$_HMMTRAnnounceOtaSchedulerTimer
+ __OBJC_CLASS_PROTOCOLS_$_HMMTRQueryImageResponseBusyTimer
+ __OBJC_CLASS_PROTOCOLS_$_HMMTRWEDPollingTimer
+ __OBJC_CLASS_RO_$_HMMTRAnnounceOtaScheduler
+ __OBJC_CLASS_RO_$_HMMTRAnnounceOtaSchedulerTimer
+ __OBJC_CLASS_RO_$_HMMTRQueryImageResponseBusyTimer
+ __OBJC_CLASS_RO_$_HMMTRWEDPollingTimer
+ __OBJC_LABEL_PROTOCOL_$_MTRCommissioningDelegate
+ __OBJC_METACLASS_RO_$_HMMTRAnnounceOtaScheduler
+ __OBJC_METACLASS_RO_$_HMMTRAnnounceOtaSchedulerTimer
+ __OBJC_METACLASS_RO_$_HMMTRQueryImageResponseBusyTimer
+ __OBJC_METACLASS_RO_$_HMMTRWEDPollingTimer
+ __OBJC_PROTOCOL_$_MTRCommissioningDelegate
+ ___107-[HMMTRSoftwareUpdateProvider triggerQueryImageWithPairing:initiationType:requestParams:completionHandler:]_block_invoke
+ ___139-[HMMTRAccessoryServer scheduleOrExecuteOTAProviderAnnouncement:initiatorType:immediateAnnouncement:endpoint:delayCounter:isUserTriggered:]_block_invoke
+ ___35+[HMMTRWEDPollingTimer logCategory]_block_invoke
+ ___35-[HMMTRWEDPollingTimer stopPolling]_block_invoke
+ ___36-[HMMTRWEDPollingTimer startPolling]_block_invoke
+ ___45+[HMMTRAnnounceOtaSchedulerTimer logCategory]_block_invoke
+ ___47+[HMMTRQueryImageResponseBusyTimer logCategory]_block_invoke
+ ___47-[HMMTRAnnounceOtaSchedulerTimer timerDidFire:]_block_invoke
+ ___49-[HMMTRQueryImageResponseBusyTimer timerDidFire:]_block_invoke
+ ___50-[HMMTRAccessoryServerBrowser _pollWedAccessories]_block_invoke
+ ___59-[HMMTRAccessoryServer commissioning:readCommissioneeInfo:]_block_invoke
+ ___64-[HMMTRAccessoryServer _commissioning:complete:abstractMetrics:]_block_invoke
+ ___64-[HMMTRAccessoryServer _commissioning:complete:abstractMetrics:]_block_invoke_2
+ ___66-[HMMTRAccessoryServer _collectWiFiNetworkCredentials:completion:]_block_invoke
+ ___68-[HMMTRAccessoryServer _collectThreadNetworkCredentials:completion:]_block_invoke
+ ___86-[HMMTRAttestationStatus accessoryServer:completedDeviceAttestation:error:completion:]_block_invoke
+ ___86-[HMMTRAttestationStatus accessoryServer:completedDeviceAttestation:error:completion:]_block_invoke_2
+ ___88-[HMMTRThreadRadioManager _connectToAccessoryWithExtendedMACAddress:asRetry:completion:]_block_invoke
+ ___88-[HMMTRThreadRadioManager _connectToAccessoryWithExtendedMACAddress:asRetry:completion:]_block_invoke_2
+ ___95-[HMMTRSoftwareUpdateProvider notifyUpdateRequestedForNodeID:isUserTriggered:isRetry:timeZone:]_block_invoke
+ ___block_descriptor_48_e8_32s40bs_e77_v24?0"MTRGeneralCommissioningClusterArmFailSafeResponseParams"8"NSError"16l
+ ___block_descriptor_48_e8_32s40bs_e84_v32?0"MTRCommissioningParameters"8"NSError"16"HMMTRAccessoryPairingEndContext"24l
+ ___block_descriptor_48_e8_32s40w_e68_v24?0"HMMTRSoftwareUpdateProviderQueryResponseParams"8"NSError"16l
+ ___block_descriptor_65_e8_32s40s48s_e5_v8?0l
+ ___block_descriptor_66_e8_32s40s48s56s_e17_v16?0"NSError"8l
+ __block_literal_global.10126
+ __block_literal_global.10443
+ __block_literal_global.10519
+ __block_literal_global.11139
+ __block_literal_global.1123
+ __block_literal_global.11690
+ __block_literal_global.11870
+ __block_literal_global.12091
+ __block_literal_global.12226
+ __block_literal_global.12356
+ __block_literal_global.12572
+ __block_literal_global.1524
+ __block_literal_global.1581
+ __block_literal_global.1669
+ __block_literal_global.1924
+ __block_literal_global.2218
+ __block_literal_global.2273
+ __block_literal_global.2320
+ __block_literal_global.2407
+ __block_literal_global.2766
+ __block_literal_global.2890
+ __block_literal_global.3046
+ __block_literal_global.3360
+ __block_literal_global.3504
+ __block_literal_global.3533
+ __block_literal_global.361
+ __block_literal_global.3627
+ __block_literal_global.364.9598
+ __block_literal_global.3794
+ __block_literal_global.3992
+ __block_literal_global.4142
+ __block_literal_global.4264
+ __block_literal_global.441
+ __block_literal_global.4751
+ __block_literal_global.5070
+ __block_literal_global.5360
+ __block_literal_global.5495
+ __block_literal_global.5598
+ __block_literal_global.5857
+ __block_literal_global.6031
+ __block_literal_global.6284
+ __block_literal_global.632
+ __block_literal_global.6413
+ __block_literal_global.6551
+ __block_literal_global.6660
+ __block_literal_global.6694
+ __block_literal_global.6715
+ __block_literal_global.6966
+ __block_literal_global.6979
+ __block_literal_global.7073
+ __block_literal_global.7167
+ __block_literal_global.7261
+ __block_literal_global.7364
+ __block_literal_global.7597
+ __block_literal_global.7740
+ __block_literal_global.7846
+ __block_literal_global.7923
+ __block_literal_global.8226
+ __block_literal_global.8410
+ __block_literal_global.8757
+ __block_literal_global.8879
+ __block_literal_global.9014
+ __block_literal_global.903
+ __block_literal_global.914
+ __block_literal_global.923
+ __block_literal_global.927
+ __block_literal_global.9681
+ __windowBeginSeconds
+ __windowBoundariesInitialized
+ __windowEndSeconds
+ _isFeatureMatterHRAPDeviceTypesEnabled
+ _isFeatureMatterHRAPDeviceTypesEnabledForTests
+ _objc_msgSend$_cleanupAnnounceOtaProviderSchedulerTimer
+ _objc_msgSend$_cleanupMatterSoftwareUpdateBusyTimer
+ _objc_msgSend$_commissioning:complete:abstractMetrics:
+ _objc_msgSend$_commissioningAndPairedNodeRecoveryComplete:abstractMetrics:
+ _objc_msgSend$_computeSetupPayloadString
+ _objc_msgSend$_connectToAccessoryWithExtendedMACAddress:asRetry:completion:
+ _objc_msgSend$_controllerIsOnWiFiNetworkWhichSupportsBothBands
+ _objc_msgSend$_createCommissioningOperationWithParameters:setupPayload:
+ _objc_msgSend$_currentTimeComponents
+ _objc_msgSend$_getSoftwareInstallingWindowBeginHour
+ _objc_msgSend$_getSoftwareInstallingWindowBeginMinute
+ _objc_msgSend$_getSoftwareInstallingWindowBeginSecond
+ _objc_msgSend$_getSoftwareInstallingWindowEndHour
+ _objc_msgSend$_getSoftwareInstallingWindowEndMinute
+ _objc_msgSend$_getSoftwareInstallingWindowEndSecond
+ _objc_msgSend$_homeCalendar
+ _objc_msgSend$_isWedPollingAllowed
+ _objc_msgSend$_isWithinUpdateTimeWindowForComponents:windowBegin:windowEnd:
+ _objc_msgSend$_parametersForNewCommissioning
+ _objc_msgSend$_pollWedAccessories
+ _objc_msgSend$_scheduleNextPolling
+ _objc_msgSend$_secondsSinceMidnightForHour:minute:second:
+ _objc_msgSend$_secondsUntilInstallationWindowBeginForComponents:targetDateTime:
+ _objc_msgSend$_startNewCommissioningWithPayload:
+ _objc_msgSend$_syncAbortStagingWithError:context:
+ _objc_msgSend$_threadScanRequired
+ _objc_msgSend$_wifiScanRequired
+ _objc_msgSend$accessoryServer:completedDeviceAttestation:error:completion:
+ _objc_msgSend$activeAnnounceOtaSchedulerTimer
+ _objc_msgSend$announceOtaProviderForNodeID:isRetry:isUserTriggered:timeZone:
+ _objc_msgSend$announceOtaQueue
+ _objc_msgSend$attemptCount
+ _objc_msgSend$attributes
+ _objc_msgSend$busyImageResponseTimer
+ _objc_msgSend$calendar
+ _objc_msgSend$cancelCommissioningForNodeID:error:
+ _objc_msgSend$currentCalendar
+ _objc_msgSend$currentCommissioning
+ _objc_msgSend$dateByAddingUnit:value:toDate:options:
+ _objc_msgSend$day
+ _objc_msgSend$defaultThreadOperationalDataset
+ _objc_msgSend$dispatchedNetworkScanEnd
+ _objc_msgSend$handlePairingForThreadAccessoryWithTargetFabricUUID:nodeID:
+ _objc_msgSend$hasBusyImageResponseTimer
+ _objc_msgSend$hasOtaProviderSchedulerTimer
+ _objc_msgSend$homeTimeZone
+ _objc_msgSend$hour
+ _objc_msgSend$init:
+ _objc_msgSend$init:server:nodeID:endpoint:queue:
+ _objc_msgSend$initWithBrowser:queue:
+ _objc_msgSend$initWithParameters:setupPayload:delegate:queue:
+ _objc_msgSend$initWithServer:softwareUpdateProvider:timeInterval:endpoint:requestParams:queue:
+ _objc_msgSend$isWithinUpdateTimeWindow
+ _objc_msgSend$matchedPayload
+ _objc_msgSend$matchedSetupPayload
+ _objc_msgSend$minute
+ _objc_msgSend$month
+ _objc_msgSend$pollingActive
+ _objc_msgSend$pollingTimer
+ _objc_msgSend$populateAttestationParameters:
+ _objc_msgSend$qrCodeString
+ _objc_msgSend$queryImageWithPairing:requestParams:queue:initiationType:completionHandler:
+ _objc_msgSend$requestParams
+ _objc_msgSend$requestPathWithEndpointID:clusterID:attributeID:
+ _objc_msgSend$resetBusyImageResponseCounter
+ _objc_msgSend$scheduleOrExecuteOTAProviderAnnouncement:initiatorType:immediateAnnouncement:endpoint:delayCounter:isUserTriggered:
+ _objc_msgSend$second
+ _objc_msgSend$secondsUntilInstallationWindowBegin
+ _objc_msgSend$setActiveAnnounceOtaSchedulerTimer:
+ _objc_msgSend$setAttemptCount:
+ _objc_msgSend$setBusyImageResponseTimer:
+ _objc_msgSend$setCurrentCommissioning:
+ _objc_msgSend$setDay:
+ _objc_msgSend$setDeferStartThreadForPairing:
+ _objc_msgSend$setDispatchedNetworkScanEnd:
+ _objc_msgSend$setExtraAttributesToRead:
+ _objc_msgSend$setForceThreadScan:
+ _objc_msgSend$setForceWiFiScan:
+ _objc_msgSend$setMatchedSetupPayload:
+ _objc_msgSend$setMonth:
+ _objc_msgSend$setPollingActive:
+ _objc_msgSend$setPollingTimer:
+ _objc_msgSend$setThreadScanResults:
+ _objc_msgSend$setWiFiScanResults:
+ _objc_msgSend$setYear:
+ _objc_msgSend$shouldRetryPairingWithCommissioningSessionEstablishmentError:
+ _objc_msgSend$stageNetworkScanRequested
+ _objc_msgSend$stageThreadScanResultsHandler
+ _objc_msgSend$stageWiFiScanResultsHandler
+ _objc_msgSend$startOtaProviderSchedulerTimer:endpoint:queue:
+ _objc_msgSend$startPolling
+ _objc_msgSend$startWithController:
+ _objc_msgSend$stopBusyImageResponseTimer
+ _objc_msgSend$stopOtaProviderSchedulerTimer
+ _objc_msgSend$stopPolling
+ _objc_msgSend$systemTimeZone
+ _objc_msgSend$threadOperationalDataset
+ _objc_msgSend$triggerQueryImageWithPairing:initiationType:requestParams:completionHandler:
+ _objc_msgSend$wedPollingTimer
+ _objc_msgSend$wifiCredentials
+ _objc_msgSend$wifiSSID
+ _objc_msgSend$year
+ _onceToken
+ logCategory._hmf_once_t0.2272
+ logCategory._hmf_once_t0.3503
+ logCategory._hmf_once_t0.6030
+ logCategory._hmf_once_t0.6693
+ logCategory._hmf_once_t1.5494
+ logCategory._hmf_once_t10.12571
+ logCategory._hmf_once_t10.1523
+ logCategory._hmf_once_t10.6283
+ logCategory._hmf_once_t13.3626
+ logCategory._hmf_once_t13.3991
+ logCategory._hmf_once_t14.6978
+ logCategory._hmf_once_t14.7072
+ logCategory._hmf_once_t14.7166
+ logCategory._hmf_once_t14.7363
+ logCategory._hmf_once_t14.7457
+ logCategory._hmf_once_t14.7596
+ logCategory._hmf_once_t2.10518
+ logCategory._hmf_once_t2.5597
+ logCategory._hmf_once_t2.6659
+ logCategory._hmf_once_t2.7739
+ logCategory._hmf_once_t20.12225
+ logCategory._hmf_once_t26.7260
+ logCategory._hmf_once_t31.12355
+ logCategory._hmf_once_t354
+ logCategory._hmf_once_t4.4141
+ logCategory._hmf_once_t4.7845
+ logCategory._hmf_once_t40.8409
+ logCategory._hmf_once_t5
+ logCategory._hmf_once_t6.2406
+ logCategory._hmf_once_t6.4263
+ logCategory._hmf_once_t619
+ logCategory._hmf_once_t8.11869
+ logCategory._hmf_once_v1.2274
+ logCategory._hmf_once_v1.3505
+ logCategory._hmf_once_v1.6032
+ logCategory._hmf_once_v1.6695
+ logCategory._hmf_once_v11.12573
+ logCategory._hmf_once_v11.1525
+ logCategory._hmf_once_v11.6285
+ logCategory._hmf_once_v14.3628
+ logCategory._hmf_once_v14.3993
+ logCategory._hmf_once_v15.6980
+ logCategory._hmf_once_v15.7074
+ logCategory._hmf_once_v15.7168
+ logCategory._hmf_once_v15.7365
+ logCategory._hmf_once_v15.7459
+ logCategory._hmf_once_v15.7598
+ logCategory._hmf_once_v2.5496
+ logCategory._hmf_once_v21.12227
+ logCategory._hmf_once_v27.7262
+ logCategory._hmf_once_v3.10520
+ logCategory._hmf_once_v3.5599
+ logCategory._hmf_once_v3.6661
+ logCategory._hmf_once_v3.7741
+ logCategory._hmf_once_v32.12357
+ logCategory._hmf_once_v355
+ logCategory._hmf_once_v41.8411
+ logCategory._hmf_once_v5.4143
+ logCategory._hmf_once_v5.7847
+ logCategory._hmf_once_v6
+ logCategory._hmf_once_v620
+ logCategory._hmf_once_v7.2408
+ logCategory._hmf_once_v7.4265
+ logCategory._hmf_once_v9.11871
- -[HMMTRAccessoryServer _collectNetworkCredentials:]
- -[HMMTRAccessoryServer _commissionWithParams:]
- -[HMMTRAccessoryServer _controller:commissioningAndPairedNodeRecoveryComplete:nodeID:abstractMetrics:]
- -[HMMTRAccessoryServer _controller:commissioningComplete:nodeID:abstractMetrics:]
- -[HMMTRAccessoryServer _fetchAdditionalThreadNetworkInformationWithCompletion:]
- -[HMMTRAccessoryServer _getCommissioneeHasActiveNetworkWithNetworkCommissioningCluster:completion:]
- -[HMMTRAccessoryServer _getCommissioneeNetworkCommissioningClusterEndpointWithDevice:completion:]
- -[HMMTRAccessoryServer commissionCompletePending]
- -[HMMTRAccessoryServer commissioneeNetworks]
- -[HMMTRAccessoryServer controller:commissioneeHasReceivedNetworkCredentials:]
- -[HMMTRAccessoryServer controller:commissioningComplete:nodeID:metrics:]
- -[HMMTRAccessoryServer controller:commissioningSessionEstablishmentDone:]
- -[HMMTRAccessoryServer controller:readCommissioneeInfo:]
- -[HMMTRAccessoryServer controller:statusUpdate:]
- -[HMMTRAccessoryServer setCommissionCompletePending:]
- -[HMMTRAccessoryServer setCommissioneeNetworks:]
- -[HMMTRAccessoryServerBrowser _getRandomFabricId]
- -[HMMTRAccessoryServerBrowser _pollWedAccessoriesIfAllowed]
- -[HMMTRAccessoryServerBrowser announceOtaProviderForNodeID:isRetry:]
- -[HMMTRAttestationStatus deviceAttestationCompletedForController:opaqueDeviceHandle:attestationDeviceInfo:error:]
- -[HMMTRAttestationStatus populateDelegate:]
- -[HMMTRSoftwareUpdateProvider notifyUpdateRequestedForNodeID:isUserTriggered:isRetry:]
- -[HMMTRSoftwareUpdateProvider triggerQueryImageWithPairing:accessoryInitiated:requestParams:completionHandler:]
- -[HMMTRThreadRadioManager _connectToAccessoryWithExtendedMACAddress:forRetry:completion:]
- GCC_except_table1012
- GCC_except_table1018
- GCC_except_table1020
- GCC_except_table1126
- GCC_except_table1194
- GCC_except_table1240
- GCC_except_table1248
- GCC_except_table1299
- GCC_except_table1307
- GCC_except_table1344
- GCC_except_table1381
- GCC_except_table1609
- GCC_except_table1652
- GCC_except_table1806
- GCC_except_table1807
- GCC_except_table1808
- GCC_except_table1811
- GCC_except_table1831
- GCC_except_table1832
- GCC_except_table1833
- GCC_except_table1834
- GCC_except_table1835
- GCC_except_table1838
- GCC_except_table1841
- GCC_except_table1842
- GCC_except_table1843
- GCC_except_table1844
- GCC_except_table1845
- GCC_except_table1846
- GCC_except_table1847
- GCC_except_table1914
- GCC_except_table1997
- GCC_except_table2111
- GCC_except_table2113
- GCC_except_table2143
- GCC_except_table2153
- GCC_except_table2155
- GCC_except_table2206
- GCC_except_table2255
- GCC_except_table2323
- GCC_except_table2575
- GCC_except_table2579
- GCC_except_table2633
- GCC_except_table2666
- GCC_except_table2709
- GCC_except_table2711
- GCC_except_table2736
- GCC_except_table2737
- GCC_except_table2738
- GCC_except_table2759
- GCC_except_table2760
- GCC_except_table2761
- GCC_except_table2762
- GCC_except_table2763
- GCC_except_table2764
- GCC_except_table2765
- GCC_except_table2766
- GCC_except_table2778
- GCC_except_table2780
- GCC_except_table2814
- GCC_except_table2820
- GCC_except_table2833
- GCC_except_table2836
- GCC_except_table2840
- GCC_except_table2857
- GCC_except_table2860
- GCC_except_table2864
- GCC_except_table2866
- GCC_except_table2885
- GCC_except_table2891
- GCC_except_table2896
- GCC_except_table2908
- GCC_except_table2961
- GCC_except_table2962
- GCC_except_table3332
- GCC_except_table3333
- GCC_except_table3334
- GCC_except_table3338
- GCC_except_table3344
- GCC_except_table3347
- GCC_except_table3361
- GCC_except_table3377
- GCC_except_table3442
- GCC_except_table3443
- GCC_except_table3469
- GCC_except_table3470
- GCC_except_table3483
- GCC_except_table3510
- GCC_except_table3514
- GCC_except_table3523
- GCC_except_table3542
- GCC_except_table3545
- GCC_except_table3586
- GCC_except_table3590
- GCC_except_table3608
- GCC_except_table3610
- GCC_except_table3631
- GCC_except_table3697
- GCC_except_table3744
- GCC_except_table3764
- GCC_except_table3788
- GCC_except_table3792
- GCC_except_table3807
- GCC_except_table3808
- GCC_except_table3809
- GCC_except_table3815
- GCC_except_table3822
- GCC_except_table3861
- GCC_except_table3881
- GCC_except_table3941
- GCC_except_table3947
- GCC_except_table3950
- GCC_except_table4034
- GCC_except_table4035
- GCC_except_table4092
- GCC_except_table4095
- GCC_except_table4159
- GCC_except_table4219
- GCC_except_table4224
- GCC_except_table4230
- GCC_except_table4234
- GCC_except_table4268
- GCC_except_table879
- GCC_except_table944
- GCC_except_table950
- GCC_except_table952
- GCC_except_table954
- GCC_except_table956
- GCC_except_table960
- GCC_except_table964
- GCC_except_table969
- OBJC_IVAR_$_HMMTRAccessoryServer._commissionCompletePending
- OBJC_IVAR_$_HMMTRAccessoryServer._commissioneeNetworks
- _OBJC_CLASS_$_MTRBaseClusterNetworkCommissioning
- __100-[HMMTRAccessoryServer _writeCharacteristicValues:responseTuples:completionQueue:completionHandler:]_block_invoke.590
- __100-[HMMTRAccessoryServer _writeCharacteristicValues:responseTuples:completionQueue:completionHandler:]_block_invoke_2.591
- __101-[HMMTRAccessoryServer updateAccessoryControlToIncludeAdministratorNodes:sharedUserNodes:completion:]_block_invoke.952
- __102-[HMMTRAccessoryServer updateAllCharacteristicValuesPostHAPServiceEnumerationForAccessory:completion:]_block_invoke.887
- __107-[HMMTRAccessoryServerBrowser _fetchDevicePairingsForSystemCommissionerDeviceWithNodeID:completionHandler:]_block_invoke.245
- __110-[HMMTRAccessoryServerBrowser removeAllDevicePairingsForSystemCommissionerDeviceWithNodeID:completionHandler:]_block_invoke.251
- __112-[HMMTRAccessoryServer _updateAdditionalCharacteristicsFromCharacteristicUpdate:service:path:completionHandler:]_block_invoke.394
- __113-[HMMTRAttestationStatus deviceAttestationCompletedForController:opaqueDeviceHandle:attestationDeviceInfo:error:]_block_invoke.12
- __113-[HMMTRAttestationStatus deviceAttestationCompletedForController:opaqueDeviceHandle:attestationDeviceInfo:error:]_block_invoke.15
- __113-[HMMTRAttestationStatus deviceAttestationCompletedForController:opaqueDeviceHandle:attestationDeviceInfo:error:]_block_invoke.16
- __113-[HMMTRAttestationStatus deviceAttestationCompletedForController:opaqueDeviceHandle:attestationDeviceInfo:error:]_block_invoke.17
- __113-[HMMTRAttestationStatus deviceAttestationCompletedForController:opaqueDeviceHandle:attestationDeviceInfo:error:]_block_invoke.23
- __113-[HMMTRAttestationStatus deviceAttestationCompletedForController:opaqueDeviceHandle:attestationDeviceInfo:error:]_block_invoke.9
- __114-[HMMTRAccessoryServer announceOtaProvider:providerEndpoint:immediateAnnouncement:delayCounter:completionHandler:]_block_invoke.1005
- __114-[HMMTRAccessoryServer announceOtaProvider:providerEndpoint:immediateAnnouncement:delayCounter:completionHandler:]_block_invoke.1008
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.565
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.566
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.567
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.568
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.571
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.572
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.575
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.578
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.584
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke.587
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke_2.576
- __119-[HMMTRAccessoryServer _readCharacteristicValues:timeout:skipCache:sendNotification:completionQueue:completionHandler:]_block_invoke_2.579
- __119-[HMMTRAccessoryServerBrowser removeDevicePairingFabricForSystemCommissionerDeviceWithNodeID:fabric:completionHandler:]_block_invoke.237
- __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.392
- __155-[HMMTRAccessoryServerBrowser finishSystemCommissionerFabricCommissioningWithFabricID:rootCACert:ipk:controllerNodeID:commissioneeNodeID:queue:completion:]_block_invoke.395
- __278-[HMMTRAccessoryServerBrowser _stageAccessoryServerWithSetupPayload:deviceCredentialHandler:wifiScanResultsHandler:threadScanResultsHandler:readyToCancelHandler:progressUpdateHandler:commissioneeInfoHandler:scanningNetworks:hasPriorSuccessfulPairing:category:completionHandler:]_block_invoke.217
- __37-[HMMTRAccessoryServer finishPairing]_block_invoke.859
- __37-[HMMTRAccessoryServer timerDidFire:]_block_invoke.271
- __38-[HMMTROTAAnnounceTimer timerDidFire:]_block_invoke.9
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.723
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.724
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.727
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.728
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.732
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.736
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.739
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke.744
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke_2.729
- __40-[HMMTRAccessoryServer _finalizePairing]_block_invoke_2.746
- __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.142
- __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.144
- __40-[HMMTRAccessoryServerBrowser configure]_block_invoke.146
- __42-[HMMTRAccessoryServer _setupMatterDevice]_block_invoke.320
- __43-[HMMTRAccessoryServer _setupThreadPairing]_block_invoke.517
- __43-[HMMTRAccessoryServer _unpair:completion:]_block_invoke.308
- __43-[HMMTRAccessoryServer discoverAccessories]_block_invoke.313
- __47-[HMMTRAccessoryServer processAttributeReport:]_block_invoke.1087
- __49-[HMMTRAccessoryServerBrowser startBluetoothScan]_block_invoke.430
- __51-[HMMTRAccessoryServer _collectNetworkCredentials:]_block_invoke.925
- __51-[HMMTRAccessoryServer _collectNetworkCredentials:]_block_invoke.929
- __51-[HMMTRAccessoryServer _collectNetworkCredentials:]_block_invoke.932
- __51-[HMMTRAccessoryServer _collectNetworkCredentials:]_block_invoke.933
- __51-[HMMTRAccessoryServer device:receivedEventReport:]_block_invoke.1088
- __52-[HMMTRAccessoryServer populateACLEntriesForPairing]_block_invoke.721
- __52-[HMMTRAccessoryServerBrowser _cleanupStagedServers]_block_invoke.368
- __55-[HMMTRAccessoryServer device:receivedAttributeReport:]_block_invoke.1085
- __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.459
- __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.460
- __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.461
- __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.464
- __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.465
- __56-[HMMTRAccessoryServer removePairing:completionHandler:]_block_invoke.466
- __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.481
- __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.482
- __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.483
- __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.487
- __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.488
- __59-[HMMTRAccessoryServer fetchPairingsWithCompletionHandler:]_block_invoke.489
- __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1012
- __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1016
- __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1022
- __60-[HMMTRAccessoryServer createDoorLockClusterObjectWithFlow:]_block_invoke.1027
- __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.467
- __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.468
- __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.469
- __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.470
- __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.475
- __60-[HMMTRAccessoryServer updateFabricLabel:completionHandler:]_block_invoke.480
- __62-[HMMTRAccessoryServerBrowser stopDiscoveringAccessoryServers]_block_invoke.195
- __63-[HMMTRAccessoryServer _handlePairingFailureWithError:context:]_block_invoke.923
- __63-[HMMTRAccessoryServer _handlePairingFailureWithError:context:]_block_invoke.924
- __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.543
- __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.544
- __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.545
- __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.546
- __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.547
- __63-[HMMTRAccessoryServer removeAllPairingsWithCompletionHandler:]_block_invoke.548
- __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.501
- __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.502
- __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.503
- __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.506
- __64-[HMMTRAccessoryServer _fetchSerialNumberWithCompletionHandler:]_block_invoke.507
- __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1044
- __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1045
- __64-[HMMTRAccessoryServer refreshThreadCapabilitiesWithCompletion:]_block_invoke.1046
- __64-[HMMTRAccessoryServerBrowser _initializeAndStartBonjourBrowser]_block_invoke.154
- __65-[HMMTRAccessoryServer stopPairingWithError:metricsReadyHandler:]_block_invoke.286
- __66-[HMMTRAccessoryServer _fetchCurrentPairingWithCompletionHandler:]_block_invoke.496
- __66-[HMMTRAccessoryServer _fetchCurrentPairingWithCompletionHandler:]_block_invoke.497
- __66-[HMMTRAccessoryServer _fetchCurrentPairingWithCompletionHandler:]_block_invoke.498
- __66-[HMMTRAccessoryServer _fetchCurrentPairingWithCompletionHandler:]_block_invoke.499
- __66-[HMMTRAccessoryServer _fetchCurrentPairingWithCompletionHandler:]_block_invoke.500
- __68-[HMMTRAccessoryServer fetchLastKnownPairingsWithCompletionHandler:]_block_invoke.490
- __68-[HMMTRAccessoryServer fetchLastKnownPairingsWithCompletionHandler:]_block_invoke.491
- __68-[HMMTRAccessoryServer fetchLastKnownPairingsWithCompletionHandler:]_block_invoke.492
- __68-[HMMTRAccessoryServer fetchLastKnownPairingsWithCompletionHandler:]_block_invoke.495
- __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.532
- __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.533
- __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.534
- __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.537
- __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.541
- __69-[HMMTRAccessoryServer fetchExtendedMACAddressFromDevice:completion:]_block_invoke.542
- __69-[HMMTRAccessoryServer readPairingWindowStatusWithCompletionHandler:]_block_invoke.446
- __69-[HMMTRAccessoryServer readPairingWindowStatusWithCompletionHandler:]_block_invoke.451
- __69-[HMMTRAccessoryServer readPairingWindowStatusWithCompletionHandler:]_block_invoke.455
- __69-[HMMTRAccessoryServer readPairingWindowStatusWithCompletionHandler:]_block_invoke.456
- __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.196
- __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.199
- __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.205
- __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke.207
- __69-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithIdentifier:]_block_invoke_2.206
- __72-[HMMTRAccessoryServer _openPairingWindowForDuration:completionHandler:]_block_invoke.421
- __72-[HMMTRAccessoryServer _openPairingWindowForDuration:completionHandler:]_block_invoke.427
- __72-[HMMTRAccessoryServer _openPairingWindowForDuration:completionHandler:]_block_invoke.430
- __72-[HMMTRAccessoryServer _openPairingWindowForDuration:completionHandler:]_block_invoke.433
- __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.520
- __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.521
- __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.522
- __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.526
- __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.530
- __72-[HMMTRAccessoryServer fetchWEDSupportInformationFromDevice:completion:]_block_invoke.531
- __72-[HMMTRAccessoryServer queueAccessoryOperation:highPriority:completion:]_block_invoke.253
- __72-[HMMTRAccessoryServer queueAccessoryOperation:highPriority:completion:]_block_invoke.254
- __72-[HMMTRAccessoryServer queueAccessoryOperation:highPriority:completion:]_block_invoke.255
- __72-[HMMTRAccessoryServer queueAccessoryOperation:highPriority:completion:]_block_invoke.260
- __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.913
- __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.914
- __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.921
- __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke.922
- __73-[HMMTRAccessoryServer _buildHAPCategoriesFromCHIPWithCompletionHandler:]_block_invoke_2.915
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.888
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.889
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.898
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.906
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.907
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke.912
- __73-[HMMTRAccessoryServer _rebuildHAPServicesFromCHIPWithCompletionHandler:]_block_invoke_2.902
- __76-[HMMTRAccessoryServer removePairingForCurrentControllerOnQueue:completion:]_block_invoke.293
- __76-[HMMTRAccessoryServer removePairingForCurrentControllerOnQueue:completion:]_block_invoke.294
- __76-[HMMTRAccessoryServer removePairingForCurrentControllerOnQueue:completion:]_block_invoke.295
- __76-[HMMTRAccessoryServer removePairingForCurrentControllerOnQueue:completion:]_block_invoke.299
- __76-[HMMTRAccessoryServer removePairingForCurrentControllerOnQueue:completion:]_block_invoke.302
- __76-[HMMTRAccessoryServer removePairingForCurrentControllerOnQueue:completion:]_block_invoke.303
- __76-[HMMTRAccessoryServer removePairingForCurrentControllerOnQueue:completion:]_block_invoke.306
- __76-[HMMTRAccessoryServer removePairingForCurrentControllerOnQueue:completion:]_block_invoke_2.296
- __76-[HMMTRAccessoryServerBrowser discoverAccessoryServerWithNodeID:completion:]_block_invoke.210
- __79-[HMMTRAccessoryServer updateAllCharacteristicValuesPostHAPServiceEnumeration:]_block_invoke.885
- __79-[HMMTRAccessoryServerBrowser _updateAccessoryControlListForServer:completion:]_block_invoke.387
- __82-[HMMTRAccessoryServer fetchColorControlClusterForHapAccessory:completionHandler:]_block_invoke.1028
- __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.981
- __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.982
- __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.985
- __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.989
- __82-[HMMTRAccessoryServer generateAccessoryConfigurationForReason:completionHandler:]_block_invoke.990
- __82-[HMMTRAccessoryServerBrowser _discriminator:vendorID:productID:CM:fromTXTRecord:]_block_invoke.168
- __82-[HMMTRAccessoryServerBrowser _discriminator:vendorID:productID:CM:fromTXTRecord:]_block_invoke.170
- __83-[HMMTRAccessoryServer updateAccessoryControlToRemoveAdministratorNode:completion:]_block_invoke.955
- __84-[HMMTRAccessoryServer _queueOpenPairingWindowWithPINForDuration:completionHandler:]_block_invoke.435
- __84-[HMMTRAccessoryServer _queueOpenPairingWindowWithPINForDuration:completionHandler:]_block_invoke.437
- __84-[HMMTRAccessoryServer _queueOpenPairingWindowWithPINForDuration:completionHandler:]_block_invoke.438
- __84-[HMMTRAccessoryServer _queueOpenPairingWindowWithPINForDuration:completionHandler:]_block_invoke.444
- __84-[HMMTRAccessoryServer _queueOpenPairingWindowWithPINForDuration:completionHandler:]_block_invoke.445
- __84-[HMMTRAccessoryServer _updatedCharacteristicsForAttributeReport:completionHandler:]_block_invoke.401
- __84-[HMMTRAccessoryServer _updatedCharacteristicsForAttributeReport:completionHandler:]_block_invoke.403
- __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1000
- __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.1001
- __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.991
- __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.992
- __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.993
- __84-[HMMTRAccessoryServer updateDefaultOtaProvider:providerEndpoint:completionHandler:]_block_invoke.994
- __86-[HMMTRAccessoryServer _fetchAdditionalThreadNetworkInformationFromDevice:completion:]_block_invoke.1047
- __86-[HMMTRAccessoryServer _fetchAdditionalThreadNetworkInformationFromDevice:completion:]_block_invoke.1048
- __88-[HMMTRAccessoryServerBrowser handleUpdateNotificationsEnabled:forFabric:keepAliveOnly:]_block_invoke.414
- __89-[HMMTRThreadRadioManager _connectToAccessoryWithExtendedMACAddress:forRetry:completion:]_block_invoke.25
- __92-[HMMTRAccessoryServer _createFirmwareUpdateServiceWithInstanceID:device:completionHandler:]_block_invoke.874
- __92-[HMMTRAccessoryServerBrowser _createCHIPAccessoryForNodeID:ifPaired:fabricUUID:fatalError:]_block_invoke.381
- __92-[HMMTRAccessoryServerBrowser _createCHIPAccessoryForNodeID:ifPaired:fabricUUID:fatalError:]_block_invoke.384
- __94-[HMMTRAccessoryServer updateAccessoryControlToAdministratorNodes:sharedUserNodes:completion:]_block_invoke.949
- __94-[HMMTRAccessoryServerBrowser _handleAddOrUpdateWithDiscriminator:vendorID:productID:overBLE:]_block_invoke.177
- __97-[HMMTRAccessoryServerBrowser removeAccessoryServer:fromDiscoveredAccessoryServerListWithReason:]_block_invoke.352
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.595
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.596
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.597
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.598
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.601
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.608
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke.609
- __99-[HMMTRAccessoryServer writeCharacteristicValues:timeout:expiry:completionQueue:completionHandler:]_block_invoke_2.605
- __99-[HMMTRAccessoryServerBrowser removeSystemCommissionerFabricAccessoryWithNodeID:completionHandler:]_block_invoke.229
- __Block_byref_object_copy_.10156
- __Block_byref_object_copy_.10919
- __Block_byref_object_copy_.11592
- __Block_byref_object_copy_.12272
- __Block_byref_object_copy_.12429
- __Block_byref_object_copy_.1843
- __Block_byref_object_copy_.3210
- __Block_byref_object_copy_.3513
- __Block_byref_object_copy_.4586
- __Block_byref_object_copy_.5755
- __Block_byref_object_copy_.7634
- __Block_byref_object_copy_.8010
- __Block_byref_object_copy_.9175
- __Block_byref_object_dispose_.10157
- __Block_byref_object_dispose_.10920
- __Block_byref_object_dispose_.11593
- __Block_byref_object_dispose_.12273
- __Block_byref_object_dispose_.12430
- __Block_byref_object_dispose_.1844
- __Block_byref_object_dispose_.3211
- __Block_byref_object_dispose_.3514
- __Block_byref_object_dispose_.4587
- __Block_byref_object_dispose_.5756
- __Block_byref_object_dispose_.7635
- __Block_byref_object_dispose_.8011
- __Block_byref_object_dispose_.9176
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_MTRDeviceAttestationDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_MTRDeviceAttestationDelegate
- __OBJC_$_PROTOCOL_REFS_MTRDeviceAttestationDelegate
- __OBJC_CLASS_PROTOCOLS_$_HMMTRAttestationStatus
- __OBJC_LABEL_PROTOCOL_$_MTRDeviceAttestationDelegate
- __OBJC_PROTOCOL_$_MTRDeviceAttestationDelegate
- ___111-[HMMTRSoftwareUpdateProvider triggerQueryImageWithPairing:accessoryInitiated:requestParams:completionHandler:]_block_invoke
- ___113-[HMMTRAttestationStatus deviceAttestationCompletedForController:opaqueDeviceHandle:attestationDeviceInfo:error:]_block_invoke
- ___113-[HMMTRAttestationStatus deviceAttestationCompletedForController:opaqueDeviceHandle:attestationDeviceInfo:error:]_block_invoke_2
- ___51-[HMMTRAccessoryServer _collectNetworkCredentials:]_block_invoke
- ___56-[HMMTRAccessoryServer controller:readCommissioneeInfo:]_block_invoke
- ___59-[HMMTRAccessoryServerBrowser _pollWedAccessoriesIfAllowed]_block_invoke
- ___68-[HMMTRAccessoryServerBrowser announceOtaProviderForNodeID:isRetry:]_block_invoke
- ___81-[HMMTRAccessoryServer _controller:commissioningComplete:nodeID:abstractMetrics:]_block_invoke
- ___86-[HMMTRSoftwareUpdateProvider notifyUpdateRequestedForNodeID:isUserTriggered:isRetry:]_block_invoke
- ___89-[HMMTRThreadRadioManager _connectToAccessoryWithExtendedMACAddress:forRetry:completion:]_block_invoke
- ___89-[HMMTRThreadRadioManager _connectToAccessoryWithExtendedMACAddress:forRetry:completion:]_block_invoke_2
- ___97-[HMMTRAccessoryServer _getCommissioneeNetworkCommissioningClusterEndpointWithDevice:completion:]_block_invoke
- ___97-[HMMTRAccessoryServer _getCommissioneeNetworkCommissioningClusterEndpointWithDevice:completion:]_block_invoke_2
- ___99-[HMMTRAccessoryServer _getCommissioneeHasActiveNetworkWithNetworkCommissioningCluster:completion:]_block_invoke
- ___block_descriptor_48_e8_32s40s_e84_v32?0"MTRCommissioningParameters"8"NSError"16"HMMTRAccessoryPairingEndContext"24l
- ___block_descriptor_56_e8_32s40s_e45_v28?0"HMMTRAccessoryServer"8B16"NSError"20l
- ___block_descriptor_57_e8_32s40s48s_e17_v16?0"NSError"8l
- ___block_descriptor_65_e8_32s40s48s56bs_e30_v24?0"NSNumber"8"NSError"16l
- ___block_descriptor_72_e8_32s40s48bs56r64w_e30_v24?0"NSNumber"8"NSError"16l
- ___block_descriptor_72_e8_32s40s48s56s_e5_v8?0l
- ___block_descriptor_81_e8_32s40s48s56s64bs72w_e20_v20?0B8"NSError"12l
- ___copy_helper_block_e8_32s40s48b56r64w
- ___copy_helper_block_e8_32s40s48s56s64b72w
- ___destroy_helper_block_e8_32s40s48s56s64s72w
- __block_literal_global.10020
- __block_literal_global.10628
- __block_literal_global.1095
- __block_literal_global.11173
- __block_literal_global.11411
- __block_literal_global.11632
- __block_literal_global.11766
- __block_literal_global.11896
- __block_literal_global.12111
- __block_literal_global.1449
- __block_literal_global.1668
- __block_literal_global.1962
- __block_literal_global.2016
- __block_literal_global.2062
- __block_literal_global.2149
- __block_literal_global.2508
- __block_literal_global.2662
- __block_literal_global.2971
- __block_literal_global.3115
- __block_literal_global.3144
- __block_literal_global.3238
- __block_literal_global.3405
- __block_literal_global.360.9144
- __block_literal_global.3603
- __block_literal_global.363
- __block_literal_global.3753
- __block_literal_global.3877
- __block_literal_global.4365
- __block_literal_global.440.9362
- __block_literal_global.4684
- __block_literal_global.4974
- __block_literal_global.5109
- __block_literal_global.5211
- __block_literal_global.5470
- __block_literal_global.5644
- __block_literal_global.5896
- __block_literal_global.6025
- __block_literal_global.604
- __block_literal_global.6163
- __block_literal_global.6272
- __block_literal_global.6306
- __block_literal_global.6327
- __block_literal_global.6578
- __block_literal_global.6591
- __block_literal_global.6685
- __block_literal_global.6779
- __block_literal_global.6873
- __block_literal_global.6976
- __block_literal_global.7070
- __block_literal_global.7209
- __block_literal_global.7352
- __block_literal_global.7535
- __block_literal_global.7838
- __block_literal_global.8022
- __block_literal_global.8351
- __block_literal_global.8481
- __block_literal_global.8614
- __block_literal_global.881
- __block_literal_global.892
- __block_literal_global.901
- __block_literal_global.905
- __block_literal_global.9198
- __block_literal_global.9621
- __block_literal_global.9944
- _objc_msgSend$_commissionWithParams:
- _objc_msgSend$_connectToAccessoryWithExtendedMACAddress:forRetry:completion:
- _objc_msgSend$_controller:commissioningAndPairedNodeRecoveryComplete:nodeID:abstractMetrics:
- _objc_msgSend$_controller:commissioningComplete:nodeID:abstractMetrics:
- _objc_msgSend$_fetchAdditionalThreadNetworkInformationWithCompletion:
- _objc_msgSend$_getCommissioneeHasActiveNetworkWithNetworkCommissioningCluster:completion:
- _objc_msgSend$_getCommissioneeNetworkCommissioningClusterEndpointWithDevice:completion:
- _objc_msgSend$_pollWedAccessoriesIfAllowed
- _objc_msgSend$allFabricIDs
- _objc_msgSend$announceOtaProviderForNodeID:isRetry:
- _objc_msgSend$commissionCompletePending
- _objc_msgSend$commissionDevice:commissioningParams:error:
- _objc_msgSend$commissioneeNetworkCommissioningClusterEndpoint
- _objc_msgSend$commissioneeNetworks
- _objc_msgSend$continueCommissioningDevice:ignoreAttestationFailure:error:
- _objc_msgSend$endpointForClusterID:device:partsList:callbackQueue:completionHandler:
- _objc_msgSend$getDeviceBeingCommissioned:error:
- _objc_msgSend$populateDelegate:
- _objc_msgSend$queryImageWithPairing:requestParams:queue:accessoryInitiated:completionHandler:
- _objc_msgSend$readAttributeNetworksWithCompletion:
- _objc_msgSend$sessionTransportType
- _objc_msgSend$setCommissionCompletePending:
- _objc_msgSend$setCommissioneeNetworkCommissioningClusterEndpoint:
- _objc_msgSend$setCommissioneeNetworks:
- _objc_msgSend$setDeviceAttestationDelegate:
- _objc_msgSend$stopDevicePairing:error:
- _objc_msgSend$triggerQueryImageWithPairing:accessoryInitiated:requestParams:completionHandler:
- logCategory._hmf_once_t0.3114
- logCategory._hmf_once_t0.5643
- logCategory._hmf_once_t0.6305
- logCategory._hmf_once_t1.5108
- logCategory._hmf_once_t10.12110
- logCategory._hmf_once_t10.5895
- logCategory._hmf_once_t13.3237
- logCategory._hmf_once_t13.3602
- logCategory._hmf_once_t14.6590
- logCategory._hmf_once_t14.6684
- logCategory._hmf_once_t14.6778
- logCategory._hmf_once_t14.6975
- logCategory._hmf_once_t14.7069
- logCategory._hmf_once_t14.7208
- logCategory._hmf_once_t2.10019
- logCategory._hmf_once_t2.5210
- logCategory._hmf_once_t2.6271
- logCategory._hmf_once_t2.7351
- logCategory._hmf_once_t20.11765
- logCategory._hmf_once_t26.6872
- logCategory._hmf_once_t31.11895
- logCategory._hmf_once_t356
- logCategory._hmf_once_t4.3752
- logCategory._hmf_once_t4.7457
- logCategory._hmf_once_t40.8021
- logCategory._hmf_once_t6.2148
- logCategory._hmf_once_t614
- logCategory._hmf_once_t8.11410
- logCategory._hmf_once_t8.8480
- logCategory._hmf_once_v1.3116
- logCategory._hmf_once_v1.5645
- logCategory._hmf_once_v1.6307
- logCategory._hmf_once_v11.12112
- logCategory._hmf_once_v11.5897
- logCategory._hmf_once_v14.3239
- logCategory._hmf_once_v14.3604
- logCategory._hmf_once_v15.6592
- logCategory._hmf_once_v15.6686
- logCategory._hmf_once_v15.6780
- logCategory._hmf_once_v15.6977
- logCategory._hmf_once_v15.7071
- logCategory._hmf_once_v15.7210
- logCategory._hmf_once_v2.5110
- logCategory._hmf_once_v21.11767
- logCategory._hmf_once_v27.6874
- logCategory._hmf_once_v3.10021
- logCategory._hmf_once_v3.5212
- logCategory._hmf_once_v3.6273
- logCategory._hmf_once_v3.7353
- logCategory._hmf_once_v32.11897
- logCategory._hmf_once_v357
- logCategory._hmf_once_v41.8023
- logCategory._hmf_once_v5.3754
- logCategory._hmf_once_v5.7459
- logCategory._hmf_once_v615
- logCategory._hmf_once_v7.2150
- logCategory._hmf_once_v9.11412
- logCategory._hmf_once_v9.8482
- protocolMap.onceToken

```

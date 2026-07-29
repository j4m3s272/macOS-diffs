## WiFiPolicy

> `/System/Library/PrivateFrameworks/WiFiPolicy.framework/Versions/A/WiFiPolicy`

```diff

-1033.3.0.0.0
-  __TEXT.__text: 0xcab30
-  __TEXT.__auth_stubs: 0x1330
-  __TEXT.__objc_methlist: 0x11700
-  __TEXT.__const: 0x638
-  __TEXT.__cstring: 0x1c66f
-  __TEXT.__oslogstring: 0x385e
-  __TEXT.__gcc_except_tab: 0x1840
-  __TEXT.__unwind_info: 0x21e8
-  __TEXT.__objc_classname: 0x1405
-  __TEXT.__objc_methname: 0x3297e
-  __TEXT.__objc_methtype: 0x3ba0
-  __TEXT.__objc_stubs: 0x185a0
-  __DATA_CONST.__got: 0xa18
-  __DATA_CONST.__const: 0xbd0
-  __DATA_CONST.__objc_classlist: 0x530
+1045.19.0.0.0
+  __TEXT.__text: 0xd7854
+  __TEXT.__auth_stubs: 0x1480
+  __TEXT.__objc_methlist: 0x11e90
+  __TEXT.__const: 0x678
+  __TEXT.__cstring: 0x1e441
+  __TEXT.__oslogstring: 0x3b79
+  __TEXT.__gcc_except_tab: 0x1780
+  __TEXT.__dlopen_cstrs: 0x52
+  __TEXT.__unwind_info: 0x2e70
+  __TEXT.__objc_classname: 0x147c
+  __TEXT.__objc_methname: 0x33c15
+  __TEXT.__objc_methtype: 0x3e3a
+  __TEXT.__objc_stubs: 0x191e0
+  __DATA_CONST.__got: 0xa58
+  __DATA_CONST.__const: 0xc00
+  __DATA_CONST.__objc_classlist: 0x560
   __DATA_CONST.__objc_catlist: 0x58
-  __DATA_CONST.__objc_protolist: 0x100
+  __DATA_CONST.__objc_protolist: 0x108
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x99a0
+  __DATA_CONST.__objc_selrefs: 0x9d28
   __DATA_CONST.__objc_protorefs: 0x20
-  __DATA_CONST.__objc_superrefs: 0x438
-  __DATA_CONST.__objc_arraydata: 0xae0
-  __AUTH_CONST.__auth_got: 0x9b0
+  __DATA_CONST.__objc_superrefs: 0x478
+  __DATA_CONST.__objc_arraydata: 0xb48
+  __AUTH_CONST.__auth_got: 0xa58
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x1d50
-  __AUTH_CONST.__cfstring: 0x19140
-  __AUTH_CONST.__objc_const: 0x217d0
-  __AUTH_CONST.__objc_intobj: 0x1848
-  __AUTH_CONST.__objc_arrayobj: 0x3a8
-  __AUTH_CONST.__objc_dictobj: 0x140
+  __AUTH_CONST.__const: 0x1e60
+  __AUTH_CONST.__cfstring: 0x1a200
+  __AUTH_CONST.__objc_const: 0x22640
+  __AUTH_CONST.__objc_intobj: 0x19c8
+  __AUTH_CONST.__objc_arrayobj: 0x3d8
+  __AUTH_CONST.__objc_dictobj: 0x168
   __AUTH_CONST.__objc_doubleobj: 0x20
-  __AUTH.__objc_data: 0x7a8
-  __DATA.__objc_ivar: 0x2158
-  __DATA.__data: 0x1bc0
-  __DATA.__bss: 0x2a
-  __DATA_DIRTY.__objc_data: 0x2c38
+  __AUTH.__objc_data: 0x758
+  __DATA.__objc_ivar: 0x2224
+  __DATA.__data: 0x1c20
+  __DATA.__bss: 0x68
+  __DATA_DIRTY.__objc_data: 0x2e68
   __DATA_DIRTY.__data: 0x8
-  __DATA_DIRTY.__bss: 0x27b
+  __DATA_DIRTY.__bss: 0x2bb
   __DATA_DIRTY.__common: 0x20
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork
   - /System/Library/Frameworks/CoreData.framework/Versions/A/CoreData

   - /System/Library/PrivateFrameworks/NPTKit.framework/Versions/A/NPTKit
   - /System/Library/PrivateFrameworks/PassKitCore.framework/Versions/A/PassKitCore
   - /System/Library/PrivateFrameworks/Rapport.framework/Versions/A/Rapport
+  - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /System/Library/PrivateFrameworks/SymptomDiagnosticReporter.framework/Versions/A/SymptomDiagnosticReporter
   - /System/Library/PrivateFrameworks/Symptoms.framework/Versions/A/Frameworks/SymptomAnalytics.framework/Versions/A/SymptomAnalytics
   - /System/Library/PrivateFrameworks/Symptoms.framework/Versions/A/Frameworks/SymptomPresentationFeed.framework/Versions/A/SymptomPresentationFeed

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 32A433C0-F7BB-3977-9EA6-9DEB18591FCC
-  Functions: 6181
-  Symbols:   13893
+  UUID: 4DB83A23-4F09-33F2-8CDA-7E210815CDAD
+  Functions: 6423
+  Symbols:   14434
   CStrings:  0
 
Symbols:
+ +[IoRegisterClient sharedInstance]
+ +[IoRegisterClient sharedInstance].cold.1
+ +[WiFiScanMonitor sharedScanMonitor]
+ +[WiFiScanMonitor sharedScanMonitor].cold.1
+ +[WiFiUsageConfiguration getPlatformConfigFor:from:]
+ +[WiFiUsageConfiguration getPlatformConfigFor:from:].cold.1
+ +[WiFiUsagePlatformConfig initialize]
+ +[WiFiUsagePoorLinkSession describeWiFiUsageMonitor_tdCellularState:]
+ +[WiFiUsagePrivacyFilter canPerformActionWithDynamicBaseSampleRate:]
+ +[WiFiUsagePrivacyFilter scalingFactorForSamplingRate:]
+ -[IoRegisterClient .cxx_destruct]
+ -[IoRegisterClient _collectEntryInfo:propertyKeys:planeName:]
+ -[IoRegisterClient _collectEntryInfo:propertyKeys:planeName:].cold.1
+ -[IoRegisterClient _collectEntryInfo:propertyKeys:planeName:].cold.2
+ -[IoRegisterClient _collectEntryInfo:propertyKeys:planeName:].cold.3
+ -[IoRegisterClient _collectEntryInfo:propertyKeys:planeName:].cold.4
+ -[IoRegisterClient _isMatch:onClassNames:]
+ -[IoRegisterClient _isMatch:onKeys:planeName:results:]
+ -[IoRegisterClient _searchEntry:hasMatchedDepth:currentDepth:maxDepth:classNames:keys:planeName:results:]
+ -[IoRegisterClient _searchEntry:hasMatchedDepth:currentDepth:maxDepth:classNames:keys:planeName:results:].cold.1
+ -[IoRegisterClient description]
+ -[IoRegisterClient fetchEntriesForClasses:depth:keys:plane:error:]
+ -[IoRegisterClient init]
+ -[IoRegisterClient internalQueue]
+ -[IoRegisterClient setInternalQueue:]
+ -[WFLoggerFileWithTTL WFLog:privacy:cfStrMsg:]
+ -[WFLoggerFileWithTTL WFLog:privacy:message:valist:]
+ -[WFLoggerFileWithTTL checkForRotation]
+ -[WFLoggerFileWithTTL cleanupOldFiles]
+ -[WFLoggerFileWithTTL cleanupOldFiles].cold.1
+ -[WFLoggerFileWithTTL createLogDirectoryIfNeeded]
+ -[WFLoggerFileWithTTL createNewLogFile]
+ -[WFLoggerFileWithTTL createPurgeableClassCFile:]
+ -[WFLoggerFileWithTTL createPurgeableClassCFile:].cold.1
+ -[WFLoggerFileWithTTL createPurgeableClassCFile:].cold.2
+ -[WFLoggerFileWithTTL dealloc]
+ -[WFLoggerFileWithTTL getLogDirURL]
+ -[WFLoggerFileWithTTL getLogFileNamePrefix]
+ -[WFLoggerFileWithTTL getLogFilePath]
+ -[WFLoggerFileWithTTL getLogLevelEnable]
+ -[WFLoggerFileWithTTL getLogLevelPersist]
+ -[WFLoggerFileWithTTL getLogLifespanInDays]
+ -[WFLoggerFileWithTTL getLogPrivacy]
+ -[WFLoggerFileWithTTL getMaxFileSizeInMB]
+ -[WFLoggerFileWithTTL initWithDirectoryPath:dirPath:fileNamePrefix:runLoopRef:runLoopMode:dateFormatter:maxFileSizeInMB:ttlInHours:rotationIntervalInHours:dispatchQueue:]
+ -[WFLoggerFileWithTTL parseTimestampFromFilename:]
+ -[WFLoggerFileWithTTL rotateToNewFile]
+ -[WFLoggerFileWithTTL setLogLevelEnable:]
+ -[WFLoggerFileWithTTL setLogLevelPersist:]
+ -[WFLoggerFileWithTTL setLogLifespanInDays:]
+ -[WFLoggerFileWithTTL setLogPrivacy:]
+ -[WFLoggerFileWithTTL setMaxFileSizeInMB:]
+ -[WFLoggerFileWithTTL shouldRotateFile]
+ -[WFLoggerFileWithTTL softError]
+ -[WFLoggerFileWithTTL startWatchingLogFile]
+ -[WFLoggerFileWithTTL startWatchingLogFile].cold.1
+ -[WFLoggerFileWithTTL startWatchingLogFile].cold.2
+ -[WFLoggerFileWithTTL startWatchingLogFile].cold.3
+ -[WFLoggerFileWithTTL stopWatchingLogFile]
+ -[WFLoggerFileWithTTL writeToFile:cfStrMsg:]
+ -[WiFi3BarsNetwork setAccessPoints:]
+ -[WiFiScanMonitor .cxx_destruct]
+ -[WiFiScanMonitor gatherScanStatisticsForClient:error:is2GScan:is2GScanScanCore:is5GScan:is5GScanScanCore:is6GScan:is6GScanScanCore:scanDuration2G:scanDuration5G:scanDuration6G:scanCore2GScanDuration:scanCore5GScanDuration:scanCore6GScanDuration:]
+ -[WiFiScanMonitor init]
+ -[WiFiScanMonitor scanAggregator]
+ -[WiFiScanMonitor setScanAggregator:]
+ -[WiFiScanStatistics add:with:]
+ -[WiFiScanStatistics aggregateValues:]
+ -[WiFiScanStatistics aggregateValues:].cold.1
+ -[WiFiScanStatistics client]
+ -[WiFiScanStatistics err]
+ -[WiFiScanStatistics failureCount]
+ -[WiFiScanStatistics gatherDataToBePosted:]
+ -[WiFiScanStatistics initForClient:]
+ -[WiFiScanStatistics is2GScanScanCore]
+ -[WiFiScanStatistics is2GScan]
+ -[WiFiScanStatistics is5GScanScanCore]
+ -[WiFiScanStatistics is5GScan]
+ -[WiFiScanStatistics is6GScanScanCore]
+ -[WiFiScanStatistics is6GScan]
+ -[WiFiScanStatistics postDailyScanMetricsToCA]
+ -[WiFiScanStatistics postIndividualScanMetricsToCA]
+ -[WiFiScanStatistics reset]
+ -[WiFiScanStatistics scanCore2GScanDuration]
+ -[WiFiScanStatistics scanCore5GScanDuration]
+ -[WiFiScanStatistics scanCore6GScanDuration]
+ -[WiFiScanStatistics scanCoreScanDurationAllBands]
+ -[WiFiScanStatistics scanDuration2G]
+ -[WiFiScanStatistics scanDuration5G]
+ -[WiFiScanStatistics scanDuration6G]
+ -[WiFiScanStatistics scanDurationAllBands]
+ -[WiFiScanStatistics setClient:]
+ -[WiFiScanStatistics setErr:]
+ -[WiFiScanStatistics setFailureCount:]
+ -[WiFiScanStatistics setIs2GScan:]
+ -[WiFiScanStatistics setIs2GScanScanCore:]
+ -[WiFiScanStatistics setIs5GScan:]
+ -[WiFiScanStatistics setIs5GScanScanCore:]
+ -[WiFiScanStatistics setIs6GScan:]
+ -[WiFiScanStatistics setIs6GScanScanCore:]
+ -[WiFiScanStatistics setScanCore2GScanDuration:]
+ -[WiFiScanStatistics setScanCore5GScanDuration:]
+ -[WiFiScanStatistics setScanCore6GScanDuration:]
+ -[WiFiScanStatistics setScanCoreScanDurationAllBands:]
+ -[WiFiScanStatistics setScanDuration2G:]
+ -[WiFiScanStatistics setScanDuration5G:]
+ -[WiFiScanStatistics setScanDuration6G:]
+ -[WiFiScanStatistics setScanDurationAllBands:]
+ -[WiFiScanStatistics setSuccessCount:]
+ -[WiFiScanStatistics successCount]
+ -[WiFiScanStatistics twoSigFig:]
+ -[WiFiScanStatisticsAggregator .cxx_destruct]
+ -[WiFiScanStatisticsAggregator aggregateClientMetrics:]
+ -[WiFiScanStatisticsAggregator aggregator]
+ -[WiFiScanStatisticsAggregator canSubmitToCA:]
+ -[WiFiScanStatisticsAggregator init]
+ -[WiFiScanStatisticsAggregator internalQueue]
+ -[WiFiScanStatisticsAggregator lastSubmissionTime]
+ -[WiFiScanStatisticsAggregator setAggregator:]
+ -[WiFiScanStatisticsAggregator setInternalQueue:]
+ -[WiFiScanStatisticsAggregator setLastSubmissionTime:]
+ -[WiFiSoftError createBackgroundTapToRadarDraftWithTitle:description:component:componentVersion:componentIdentifier:keywords:displayReason:diagnosticExtensions:completionHandler:]
+ -[WiFiSoftError createBackgroundTapToRadarDraftWithTitle:description:component:componentVersion:componentIdentifier:keywords:displayReason:diagnosticExtensions:completionHandler:].cold.1
+ -[WiFiSoftError createBackgroundTapToRadarDraftWithTitle:description:component:componentVersion:componentIdentifier:keywords:displayReason:diagnosticExtensions:completionHandler:].cold.2
+ -[WiFiSoftError createBackgroundTapToRadarDraftWithTitle:description:component:componentVersion:componentIdentifier:keywords:displayReason:diagnosticExtensions:completionHandler:].cold.3
+ -[WiFiSoftError createBackgroundTapToRadarDraftWithTitle:description:keywords:displayReason:completionHandler:]
+ -[WiFiUsageMonitor appendUsbStatsToDict:].cold.1
+ -[WiFiUsageMonitor appendUsbStatsToDict:].cold.2
+ -[WiFiUsageMonitor findHighestNomSignFqMHz:]
+ -[WiFiUsageMonitor mapIORegistryEntryPathToCAFieldPort:]
+ -[WiFiUsageMonitor mapIORegistryEntryPathToCAFieldPort:].cold.1
+ -[WiFiUsageMonitor mapIORegistryEntryPathToCAFieldTransport:]
+ -[WiFiUsageMonitor setLinkEventWithIntegerReason:isInvoluntary:linkChangeReason:linkChangeSubreason:withNetworkDetails:forInterface:]
+ -[WiFiUsageMonitor setSoftApState:]
+ -[WiFiUsageMonitor setTdLogic_cellularState:forInterface:]
+ -[WiFiUsageNetworkDetails isAirplane]
+ -[WiFiUsageNetworkDetails isAppleInternalNetwork]
+ -[WiFiUsageNetworkDetails setIsAirplane:]
+ -[WiFiUsageNetworkSession _isInternalDeviceAndAppleInternalNetwork]
+ -[WiFiUsagePlatformConfig .cxx_destruct]
+ -[WiFiUsagePlatformConfig config]
+ -[WiFiUsagePlatformConfig initWith:platform:key:]
+ -[WiFiUsagePlatformConfig platform]
+ -[WiFiUsagePlatformConfig setConfig:]
+ -[WiFiUsagePlatformConfig setPlatform:]
+ -[WiFiUsagePoorLinkSession captureCellularStateAtLinkDown]
+ -[WiFiUsagePoorLinkSession cellularStateAtLinkDown]
+ -[WiFiUsagePoorLinkSession isCellularStateAtLinkDownValid]
+ -[WiFiUsagePoorLinkSession isLastCellularStateValid]
+ -[WiFiUsagePoorLinkSession lastRoamCacheAt]
+ -[WiFiUsagePoorLinkSession lastRoamCacheMaxRssi2G]
+ -[WiFiUsagePoorLinkSession lastRoamCacheMaxRssi5G]
+ -[WiFiUsagePoorLinkSession lastRoamCacheMaxRssi6G]
+ -[WiFiUsagePoorLinkSession lastSuccessfulRoamAt]
+ -[WiFiUsagePoorLinkSession last_CellularState]
+ -[WiFiUsagePoorLinkSession roamCacheDidUpdate:]
+ -[WiFiUsagePoorLinkSession setCellularStateAtLinkDown:]
+ -[WiFiUsagePoorLinkSession setIsCellularStateAtLinkDownValid:]
+ -[WiFiUsagePoorLinkSession setIsLastCellularStateValid:]
+ -[WiFiUsagePoorLinkSession setLastRoamCacheAt:]
+ -[WiFiUsagePoorLinkSession setLastRoamCacheMaxRssi2G:]
+ -[WiFiUsagePoorLinkSession setLastRoamCacheMaxRssi5G:]
+ -[WiFiUsagePoorLinkSession setLastRoamCacheMaxRssi6G:]
+ -[WiFiUsagePoorLinkSession setLastSuccessfulRoamAt:]
+ -[WiFiUsagePoorLinkSession setLast_CellularState:]
+ -[WiFiUsagePoorLinkSession setTimeFromLastRoamCacheToSessionEnd:]
+ -[WiFiUsagePoorLinkSession setTimeFromLastRoamCacheToTDConfirmed:]
+ -[WiFiUsagePoorLinkSession setTimeFromLastSuccessfulRoamToSessionEnd:]
+ -[WiFiUsagePoorLinkSession setTimeFromLastSuccessfulRoamToTDConfirmed:]
+ -[WiFiUsagePoorLinkSession tdLogic_cellularState:]
+ -[WiFiUsagePoorLinkSession timeFromLastRoamCacheToSessionEnd]
+ -[WiFiUsagePoorLinkSession timeFromLastRoamCacheToTDConfirmed]
+ -[WiFiUsagePoorLinkSession timeFromLastSuccessfulRoamToSessionEnd]
+ -[WiFiUsagePoorLinkSession timeFromLastSuccessfulRoamToTDConfirmed]
+ -[WiFiUsagePrivacyFilterSamplingRate description]
+ -[WiFiUsagePrivacyFilterSamplingRate initWithValue:]
+ -[WiFiUsagePrivacyFilterSamplingRate samplingBase]
+ -[WiFiUsagePrivacyFilterSamplingRate samplingRate]
+ -[WiFiUsageSession softApStateDidChange:]
+ -[WiFiUsageSession tdLogic_cellularState:]
+ -[WiFiUsageSoftApSession dynamicPowerModeDurationSec]
+ -[WiFiUsageSoftApSession lowPowerModeDurationSec]
+ -[WiFiUsageSoftApSession setDynamicPowerModeDurationSec:]
+ -[WiFiUsageSoftApSession setLowPowerModeDurationSec:]
+ -[WiFiUsageSoftApSession softApStateDidChange:]
+ -[WiFiUsageSoftApStateInfo .cxx_destruct]
+ -[WiFiUsageSoftApStateInfo active]
+ -[WiFiUsageSoftApStateInfo changeReason]
+ -[WiFiUsageSoftApStateInfo channelNumber]
+ -[WiFiUsageSoftApStateInfo compatibilityMode]
+ -[WiFiUsageSoftApStateInfo countryCode]
+ -[WiFiUsageSoftApStateInfo description]
+ -[WiFiUsageSoftApStateInfo dynamicPowerModeDurationSec]
+ -[WiFiUsageSoftApStateInfo idleTimeAfterLastClientDisconnectedSec]
+ -[WiFiUsageSoftApStateInfo idleTimeBeforeTeardownSec]
+ -[WiFiUsageSoftApStateInfo init]
+ -[WiFiUsageSoftApStateInfo isAwdlUp]
+ -[WiFiUsageSoftApStateInfo isHidden]
+ -[WiFiUsageSoftApStateInfo isInfraConnected]
+ -[WiFiUsageSoftApStateInfo lowPowerModeDurationSec]
+ -[WiFiUsageSoftApStateInfo requestToUpLatency]
+ -[WiFiUsageSoftApStateInfo requester]
+ -[WiFiUsageSoftApStateInfo setActive:]
+ -[WiFiUsageSoftApStateInfo setChangeReason:]
+ -[WiFiUsageSoftApStateInfo setChannelNumber:]
+ -[WiFiUsageSoftApStateInfo setCompatibilityMode:]
+ -[WiFiUsageSoftApStateInfo setCountryCode:]
+ -[WiFiUsageSoftApStateInfo setDynamicPowerModeDurationSec:]
+ -[WiFiUsageSoftApStateInfo setIdleTimeAfterLastClientDisconnectedSec:]
+ -[WiFiUsageSoftApStateInfo setIdleTimeBeforeTeardownSec:]
+ -[WiFiUsageSoftApStateInfo setIsAwdlUp:]
+ -[WiFiUsageSoftApStateInfo setIsHidden:]
+ -[WiFiUsageSoftApStateInfo setIsInfraConnected:]
+ -[WiFiUsageSoftApStateInfo setLowPowerModeDurationSec:]
+ -[WiFiUsageSoftApStateInfo setRequestToUpLatency:]
+ -[WiFiUsageSoftApStateInfo setRequester:]
+ -[WiFiUsageSoftApStateInfo setStatus:]
+ -[WiFiUsageSoftApStateInfo status]
+ GCC_except_table108
+ GCC_except_table249
+ GCC_except_table42
+ GCC_except_table50
+ GCC_except_table53
+ GCC_except_table56
+ GCC_except_table63
+ GCC_except_table64
+ OBJC_IVAR_$_IoRegisterClient._internalQueue
+ OBJC_IVAR_$_WFLoggerFileWithTTL._cleanupAgeInSeconds
+ OBJC_IVAR_$_WFLoggerFileWithTTL._directoryURL
+ OBJC_IVAR_$_WFLoggerFileWithTTL._enabledLevel
+ OBJC_IVAR_$_WFLoggerFileWithTTL._eventSource
+ OBJC_IVAR_$_WFLoggerFileWithTTL._fileCreationDate
+ OBJC_IVAR_$_WFLoggerFileWithTTL._fileNamePrefix
+ OBJC_IVAR_$_WFLoggerFileWithTTL._filePtr
+ OBJC_IVAR_$_WFLoggerFileWithTTL._logFilePath
+ OBJC_IVAR_$_WFLoggerFileWithTTL._maxFileSizeInBytes
+ OBJC_IVAR_$_WFLoggerFileWithTTL._rotationIntervalInHours
+ OBJC_IVAR_$_WFLoggerFileWithTTL._softError
+ OBJC_IVAR_$_WFLoggerFileWithTTL._timestampFormatter
+ OBJC_IVAR_$_WFLoggerFileWithTTL._ttlInHours
+ OBJC_IVAR_$_WiFi3BarsNetwork._accessPoints
+ OBJC_IVAR_$_WiFiScanMonitor._scanAggregator
+ OBJC_IVAR_$_WiFiScanStatistics._client
+ OBJC_IVAR_$_WiFiScanStatistics._err
+ OBJC_IVAR_$_WiFiScanStatistics._failureCount
+ OBJC_IVAR_$_WiFiScanStatistics._is2GScan
+ OBJC_IVAR_$_WiFiScanStatistics._is2GScanScanCore
+ OBJC_IVAR_$_WiFiScanStatistics._is5GScan
+ OBJC_IVAR_$_WiFiScanStatistics._is5GScanScanCore
+ OBJC_IVAR_$_WiFiScanStatistics._is6GScan
+ OBJC_IVAR_$_WiFiScanStatistics._is6GScanScanCore
+ OBJC_IVAR_$_WiFiScanStatistics._scanCore2GScanDuration
+ OBJC_IVAR_$_WiFiScanStatistics._scanCore5GScanDuration
+ OBJC_IVAR_$_WiFiScanStatistics._scanCore6GScanDuration
+ OBJC_IVAR_$_WiFiScanStatistics._scanCoreScanDurationAllBands
+ OBJC_IVAR_$_WiFiScanStatistics._scanDuration2G
+ OBJC_IVAR_$_WiFiScanStatistics._scanDuration5G
+ OBJC_IVAR_$_WiFiScanStatistics._scanDuration6G
+ OBJC_IVAR_$_WiFiScanStatistics._scanDurationAllBands
+ OBJC_IVAR_$_WiFiScanStatistics._successCount
+ OBJC_IVAR_$_WiFiScanStatisticsAggregator._aggregator
+ OBJC_IVAR_$_WiFiScanStatisticsAggregator._internalQueue
+ OBJC_IVAR_$_WiFiScanStatisticsAggregator._lastSubmissionTime
+ OBJC_IVAR_$_WiFiUsageNetworkDetails._isAirplane
+ OBJC_IVAR_$_WiFiUsagePlatformConfig._config
+ OBJC_IVAR_$_WiFiUsagePlatformConfig._platform
+ OBJC_IVAR_$_WiFiUsagePoorLinkSession._cellularStateAtLinkDown
+ OBJC_IVAR_$_WiFiUsagePoorLinkSession._isCellularStateAtLinkDownValid
+ OBJC_IVAR_$_WiFiUsagePoorLinkSession._isLastCellularStateValid
+ OBJC_IVAR_$_WiFiUsagePoorLinkSession._lastRoamCacheAt
+ OBJC_IVAR_$_WiFiUsagePoorLinkSession._lastRoamCacheMaxRssi2G
+ OBJC_IVAR_$_WiFiUsagePoorLinkSession._lastRoamCacheMaxRssi5G
+ OBJC_IVAR_$_WiFiUsagePoorLinkSession._lastRoamCacheMaxRssi6G
+ OBJC_IVAR_$_WiFiUsagePoorLinkSession._lastSuccessfulRoamAt
+ OBJC_IVAR_$_WiFiUsagePoorLinkSession._last_CellularState
+ OBJC_IVAR_$_WiFiUsagePoorLinkSession._timeFromLastRoamCacheToSessionEnd
+ OBJC_IVAR_$_WiFiUsagePoorLinkSession._timeFromLastRoamCacheToTDConfirmed
+ OBJC_IVAR_$_WiFiUsagePoorLinkSession._timeFromLastSuccessfulRoamToSessionEnd
+ OBJC_IVAR_$_WiFiUsagePoorLinkSession._timeFromLastSuccessfulRoamToTDConfirmed
+ OBJC_IVAR_$_WiFiUsagePrivacyFilterSamplingRate._samplingBase
+ OBJC_IVAR_$_WiFiUsagePrivacyFilterSamplingRate._samplingRate
+ OBJC_IVAR_$_WiFiUsageSoftApSession._dynamicPowerModeDurationSec
+ OBJC_IVAR_$_WiFiUsageSoftApSession._lowPowerModeDurationSec
+ OBJC_IVAR_$_WiFiUsageSoftApStateInfo._active
+ OBJC_IVAR_$_WiFiUsageSoftApStateInfo._changeReason
+ OBJC_IVAR_$_WiFiUsageSoftApStateInfo._channelNumber
+ OBJC_IVAR_$_WiFiUsageSoftApStateInfo._compatibilityMode
+ OBJC_IVAR_$_WiFiUsageSoftApStateInfo._countryCode
+ OBJC_IVAR_$_WiFiUsageSoftApStateInfo._dynamicPowerModeDurationSec
+ OBJC_IVAR_$_WiFiUsageSoftApStateInfo._idleTimeAfterLastClientDisconnectedSec
+ OBJC_IVAR_$_WiFiUsageSoftApStateInfo._idleTimeBeforeTeardownSec
+ OBJC_IVAR_$_WiFiUsageSoftApStateInfo._isAwdlUp
+ OBJC_IVAR_$_WiFiUsageSoftApStateInfo._isHidden
+ OBJC_IVAR_$_WiFiUsageSoftApStateInfo._isInfraConnected
+ OBJC_IVAR_$_WiFiUsageSoftApStateInfo._lowPowerModeDurationSec
+ OBJC_IVAR_$_WiFiUsageSoftApStateInfo._requestToUpLatency
+ OBJC_IVAR_$_WiFiUsageSoftApStateInfo._requester
+ OBJC_IVAR_$_WiFiUsageSoftApStateInfo._status
+ TapToRadarKitLibraryCore.frameworkLibrary
+ WFLoggerAirplaneWiFiDetectorFileHandle.cold.1
+ WFLoggerAirplaneWiFiDetectorFileHandle.cold.2
+ WFLoggerAirplaneWiFiDetectorFileHandle.log
+ WFLoggerAirplaneWiFiDetectorFileHandle.onceToken
+ WiFiPolicyLibraryCore.frameworkLibrary
+ _CFDateFormatterSetProperty
+ _CFRunLoopGetMain
+ _CFStringGetLength
+ _CFTimeZoneCreateWithName
+ _IOIteratorNext
+ _IOObjectConformsTo
+ _IOObjectGetClass
+ _IOObjectRelease
+ _IORegistryEntryCreateCFProperty
+ _IORegistryEntryGetChildIterator
+ _IORegistryEntryGetNameInPlane
+ _IORegistryEntryGetPath
+ _IORegistryEntryGetRegistryEntryID
+ _IORegistryGetRootEntry
+ _NSFilePosixPermissions
+ _OBJC_CLASS_$_IoRegisterClient
+ _OBJC_CLASS_$_WFLoggerFileWithTTL
+ _OBJC_CLASS_$_WiFiScanMonitor
+ _OBJC_CLASS_$_WiFiScanStatistics
+ _OBJC_CLASS_$_WiFiScanStatisticsAggregator
+ _OBJC_CLASS_$_WiFiUsageConfiguration
+ _OBJC_CLASS_$_WiFiUsagePlatformConfig
+ _OBJC_CLASS_$_WiFiUsagePrivacyFilterSamplingRate
+ _OBJC_CLASS_$_WiFiUsageSoftApStateInfo
+ _OBJC_METACLASS_$_IoRegisterClient
+ _OBJC_METACLASS_$_WFLoggerFileWithTTL
+ _OBJC_METACLASS_$_WiFiScanMonitor
+ _OBJC_METACLASS_$_WiFiScanStatistics
+ _OBJC_METACLASS_$_WiFiScanStatisticsAggregator
+ _OBJC_METACLASS_$_WiFiUsageConfiguration
+ _OBJC_METACLASS_$_WiFiUsagePlatformConfig
+ _OBJC_METACLASS_$_WiFiUsagePrivacyFilterSamplingRate
+ _OBJC_METACLASS_$_WiFiUsageSoftApStateInfo
+ _OUTLINED_FUNCTION_17
+ _OUTLINED_FUNCTION_18
+ _OUTLINED_FUNCTION_19
+ _OUTLINED_FUNCTION_20
+ _OUTLINED_FUNCTION_21
+ _OUTLINED_FUNCTION_22
+ _OUTLINED_FUNCTION_23
+ _OUTLINED_FUNCTION_24
+ _TapToRadarKitLibrary
+ _TapToRadarKitLibraryCore
+ _WFLoggerAirplaneWiFiDetectorFileHandle
+ __179-[WiFiSoftError createBackgroundTapToRadarDraftWithTitle:description:component:componentVersion:componentIdentifier:keywords:displayReason:diagnosticExtensions:completionHandler:]_block_invoke_2.cold.1
+ __24-[WiFiUsageMonitor init]_block_invoke.296
+ __24-[WiFiUsageMonitor init]_block_invoke.299
+ __29-[WiFiSoftError submitMetric]_block_invoke.93
+ __33-[WCAClient executeFetchRequest:]_block_invoke.334
+ __33-[WCAClient executeFetchRequest:]_block_invoke_2.335
+ __33-[WCAClient executeFetchRequest:]_block_invoke_3.336
+ __36-[WiFiUsageMonitor submitAnalytics:]_block_invoke.839
+ __38-[WiFiSoftError submitMetricWithData:]_block_invoke.97
+ __39-[WCAClient _establishDaemonConnection]_block_invoke.355
+ __39-[WCAClient _establishDaemonConnection]_block_invoke_2.356
+ __40-[WiFiSoftError initWithName:andParams:]_block_invoke.45
+ __40-[WiFiSoftError initWithName:andParams:]_block_invoke.60
+ __41-[SiriNWConnection _configureConnection:]_block_invoke.174
+ __41-[SiriNWConnection _configureConnection:]_block_invoke.181
+ __43-[WFLoggerFileWithTTL startWatchingLogFile]_block_invoke.173
+ __43-[WFMeasure dispatchSiriTest:trafficClass:]_block_invoke_6.cold.1
+ __49-[WiFiSoftError submitABCReportWithReason:event:]_block_invoke.121
+ __53-[WiFiSoftError tapToRadarWithURL:completionHandler:]_block_invoke.153
+ __53-[WiFiSoftError tapToRadarWithURL:completionHandler:]_block_invoke.153.cold.1
+ __55-[WiFiScanStatisticsAggregator aggregateClientMetrics:]_block_invoke.cold.1
+ __62-[WiFiUsageLinkSession performLinkTestFor:isTriggeredByFault:]_block_invoke.376
+ __62-[WiFiUsageLinkSession performLinkTestFor:isTriggeredByFault:]_block_invoke.cold.2
+ __69-[WiFiUsageMonitor startMonitoringWiFiInterface:withLinkSessionOnly:]_block_invoke.320
+ __84-[SiriNWConnection openConnectionForURL:withConnectionId:initialPayload:completion:]_block_invoke.146
+ __85-[WiFiUsageMonitor submitScanResultWithNeighborBSS:withOtherBSS:withChannelInfoList:]_block_invoke.763
+ __85-[WiFiUsageMonitor updateKnownNetworksSupportingSeamless:forBSS:andSSID:beaconCache:]_block_invoke.914
+ __85-[WiFiUsageMonitor updateKnownNetworksSupportingSeamless:forBSS:andSSID:beaconCache:]_block_invoke.922
+ __94-[WiFiUsageLQMWindowAnalysis initWithRollingWindow:andReason:andContext:andTimestamp:onQueue:]_block_invoke.158
+ __OBJC_$_CLASS_METHODS_IoRegisterClient
+ __OBJC_$_CLASS_METHODS_WiFiScanMonitor
+ __OBJC_$_CLASS_METHODS_WiFiUsageConfiguration
+ __OBJC_$_CLASS_METHODS_WiFiUsagePlatformConfig
+ __OBJC_$_INSTANCE_METHODS_IoRegisterClient
+ __OBJC_$_INSTANCE_METHODS_WFLoggerFileWithTTL
+ __OBJC_$_INSTANCE_METHODS_WiFiScanMonitor
+ __OBJC_$_INSTANCE_METHODS_WiFiScanStatistics
+ __OBJC_$_INSTANCE_METHODS_WiFiScanStatisticsAggregator
+ __OBJC_$_INSTANCE_METHODS_WiFiUsagePlatformConfig
+ __OBJC_$_INSTANCE_METHODS_WiFiUsagePrivacyFilterSamplingRate
+ __OBJC_$_INSTANCE_METHODS_WiFiUsageSoftApStateInfo
+ __OBJC_$_INSTANCE_VARIABLES_IoRegisterClient
+ __OBJC_$_INSTANCE_VARIABLES_WFLoggerFileWithTTL
+ __OBJC_$_INSTANCE_VARIABLES_WiFiScanMonitor
+ __OBJC_$_INSTANCE_VARIABLES_WiFiScanStatistics
+ __OBJC_$_INSTANCE_VARIABLES_WiFiScanStatisticsAggregator
+ __OBJC_$_INSTANCE_VARIABLES_WiFiUsagePlatformConfig
+ __OBJC_$_INSTANCE_VARIABLES_WiFiUsagePrivacyFilterSamplingRate
+ __OBJC_$_INSTANCE_VARIABLES_WiFiUsageSoftApStateInfo
+ __OBJC_$_PROP_LIST_IoRegisterClient
+ __OBJC_$_PROP_LIST_WFLoggerFileWithTTL
+ __OBJC_$_PROP_LIST_WiFiScanMonitor
+ __OBJC_$_PROP_LIST_WiFiScanStatistics
+ __OBJC_$_PROP_LIST_WiFiScanStatisticsAggregator
+ __OBJC_$_PROP_LIST_WiFiUsageAccessPointProfileConfiguration
+ __OBJC_$_PROP_LIST_WiFiUsageBeaconParsingConfiguration
+ __OBJC_$_PROP_LIST_WiFiUsageLQMConfiguration
+ __OBJC_$_PROP_LIST_WiFiUsageLQMDistributionConfiguration
+ __OBJC_$_PROP_LIST_WiFiUsagePlatformConfig
+ __OBJC_$_PROP_LIST_WiFiUsagePrivacyFilterSamplingRate
+ __OBJC_$_PROP_LIST_WiFiUsageSoftApStateInfo
+ __OBJC_$_PROTOCOL_CLASS_METHODS_WiFiUsageConfiguration
+ __OBJC_$_PROTOCOL_METHOD_TYPES_WiFiUsageConfiguration
+ __OBJC_$_PROTOCOL_REFS_WiFiUsageConfiguration
+ __OBJC_CLASS_PROTOCOLS_$_WiFiUsageAccessPointProfileConfiguration
+ __OBJC_CLASS_PROTOCOLS_$_WiFiUsageBeaconParsingConfiguration
+ __OBJC_CLASS_PROTOCOLS_$_WiFiUsageLQMConfiguration
+ __OBJC_CLASS_PROTOCOLS_$_WiFiUsageLQMDistributionConfiguration
+ __OBJC_CLASS_RO_$_IoRegisterClient
+ __OBJC_CLASS_RO_$_WFLoggerFileWithTTL
+ __OBJC_CLASS_RO_$_WiFiScanMonitor
+ __OBJC_CLASS_RO_$_WiFiScanStatistics
+ __OBJC_CLASS_RO_$_WiFiScanStatisticsAggregator
+ __OBJC_CLASS_RO_$_WiFiUsageConfiguration
+ __OBJC_CLASS_RO_$_WiFiUsagePlatformConfig
+ __OBJC_CLASS_RO_$_WiFiUsagePrivacyFilterSamplingRate
+ __OBJC_CLASS_RO_$_WiFiUsageSoftApStateInfo
+ __OBJC_LABEL_PROTOCOL_$_WiFiUsageConfiguration
+ __OBJC_METACLASS_RO_$_IoRegisterClient
+ __OBJC_METACLASS_RO_$_WFLoggerFileWithTTL
+ __OBJC_METACLASS_RO_$_WiFiScanMonitor
+ __OBJC_METACLASS_RO_$_WiFiScanStatistics
+ __OBJC_METACLASS_RO_$_WiFiScanStatisticsAggregator
+ __OBJC_METACLASS_RO_$_WiFiUsageConfiguration
+ __OBJC_METACLASS_RO_$_WiFiUsagePlatformConfig
+ __OBJC_METACLASS_RO_$_WiFiUsagePrivacyFilterSamplingRate
+ __OBJC_METACLASS_RO_$_WiFiUsageSoftApStateInfo
+ __OBJC_PROTOCOL_$_WiFiUsageConfiguration
+ __WFLoggerAirplaneWiFiDetectorGetFileLogger
+ __ZNSt12length_errorC1B9nqe210106EPKc
+ __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__115basic_stringbufIcNS_11char_traitsIcEENS_9allocatorIcEEE15__init_buf_ptrsB9nqe210106Ev
+ __ZNSt3__115basic_stringbufIcNS_11char_traitsIcEENS_9allocatorIcEEEC2B9nqe210106Ej
+ __ZNSt3__116__pad_and_outputB9nqe210106IcNS_11char_traitsIcEEEENS_19ostreambuf_iteratorIT_T0_EES6_PKS4_S8_S8_RNS_8ios_baseES4_
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorIN6gloria6TileIdEEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS7_m
+ __ZNSt3__119basic_ostringstreamIcNS_11char_traitsIcEENS_9allocatorIcEEEC1B9nqe210106Ev
+ __ZNSt3__120__throw_length_errorB9nqe210106EPKc
+ __ZNSt3__124__put_character_sequenceB9nqe210106IcNS_11char_traitsIcEEEERNS_13basic_ostreamIT_T0_EES7_PKS4_m
+ __ZNSt3__127__tree_balance_after_insertB9nqe210106IPNS_16__tree_node_baseIPvEEEEvT_S5_
+ __ZNSt3__16vectorIN6gloria6TileIdENS_9allocatorIS2_EEE20__throw_length_errorB9nqe210106Ev
+ __ZSt28__throw_bad_array_new_lengthB9nqe210106v
+ ___179-[WiFiSoftError createBackgroundTapToRadarDraftWithTitle:description:component:componentVersion:componentIdentifier:keywords:displayReason:diagnosticExtensions:completionHandler:]_block_invoke
+ ___179-[WiFiSoftError createBackgroundTapToRadarDraftWithTitle:description:component:componentVersion:componentIdentifier:keywords:displayReason:diagnosticExtensions:completionHandler:]_block_invoke_2
+ ___34+[IoRegisterClient sharedInstance]_block_invoke
+ ___35-[WiFiUsageMonitor setSoftApState:]_block_invoke
+ ___36+[WiFiScanMonitor sharedScanMonitor]_block_invoke
+ ___43-[WFLoggerFileWithTTL startWatchingLogFile]_block_invoke
+ ___43-[WFMeasure dispatchSiriTest:trafficClass:]_block_invoke_6
+ ___46-[WiFiScanStatistics postDailyScanMetricsToCA]_block_invoke
+ ___51-[WiFiScanStatistics postIndividualScanMetricsToCA]_block_invoke
+ ___55-[WiFiScanStatisticsAggregator aggregateClientMetrics:]_block_invoke
+ ___58-[WiFiUsageMonitor setTdLogic_cellularState:forInterface:]_block_invoke
+ ___TapToRadarKitLibraryCore_block_invoke
+ ___WFLoggerAirplaneWiFiDetectorFileHandle_block_invoke
+ ___WFLoggerAirplaneWiFiDetectorFileHandle_block_invoke_2
+ ___WiFiPolicyLibraryCore_block_invoke
+ ___block_descriptor_112_e8_32s40s48s56s64s72s80s88s96bs_e5_v8?0l
+ ___block_descriptor_112_e8_32s40s_e5_v8?0l
+ ___block_descriptor_40_e5_v8?0l
+ ___block_descriptor_40_e5_v8?0ls32l8
+ ___block_descriptor_40_e8_32r_e19_"NSDictionary"8?0l
+ ___block_descriptor_40_e8_32w_e17_v16?0"NSError"8l
+ ___block_descriptor_64_e8_32s40s48s_e15_v32?0816^B24l
+ ___block_descriptor_68_e8_32s40s48r_e5_v8?0l
+ ___block_descriptor_70_e8_32s40s48s_e5_v8?0l
+ ___block_descriptor_73_e8_32s40s48s_e5_v8?0l
+ ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96b
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96s
+ ___getRadarComponentClass_block_invoke
+ ___getRadarDraftClass_block_invoke
+ ___getTapToRadarServiceClass_block_invoke
+ ___getWiFi3BarsNetworkClass_block_invoke
+ __airplaneFileLogger
+ __airplaneFileOnceToken
+ __block_literal_global.10
+ __block_literal_global.205
+ __block_literal_global.237
+ __block_literal_global.283
+ __block_literal_global.301
+ __block_literal_global.361
+ __block_literal_global.63
+ __block_literal_global.917
+ __block_literal_global.925
+ __block_literal_global.927
+ __block_literal_global.929
+ __getWiFi3BarsNetworkClass_block_invoke.cold.1
+ __platformsKeys
+ __sl_dlopen
+ _abort_report_np
+ _audit_stringWiFiPolicy
+ _fdopen
+ _fsctl
+ _getprogname
+ _kCFDateFormatterTimeZone
+ _kCFRunLoopDefaultMode
+ _kIOMainPortDefault
+ _objc_msgSend$_collectEntryInfo:propertyKeys:planeName:
+ _objc_msgSend$_isInternalDeviceAndAppleInternalNetwork
+ _objc_msgSend$_isMatch:onClassNames:
+ _objc_msgSend$_isMatch:onKeys:planeName:results:
+ _objc_msgSend$_searchEntry:hasMatchedDepth:currentDepth:maxDepth:classNames:keys:planeName:results:
+ _objc_msgSend$active
+ _objc_msgSend$add:with:
+ _objc_msgSend$aggregateClientMetrics:
+ _objc_msgSend$aggregateValues:
+ _objc_msgSend$aggregator
+ _objc_msgSend$canPerformActionWithDynamicBaseSampleRate:
+ _objc_msgSend$canSubmitToCA:
+ _objc_msgSend$captureCellularStateAtLinkDown
+ _objc_msgSend$cellularStateAtLinkDown
+ _objc_msgSend$changeReason
+ _objc_msgSend$cleanupOldFiles
+ _objc_msgSend$client
+ _objc_msgSend$compatibilityMode
+ _objc_msgSend$contentsOfDirectoryAtPath:error:
+ _objc_msgSend$countryCode
+ _objc_msgSend$createBackgroundTapToRadarDraftWithTitle:description:component:componentVersion:componentIdentifier:keywords:displayReason:diagnosticExtensions:completionHandler:
+ _objc_msgSend$createDirectoryAtURL:withIntermediateDirectories:attributes:error:
+ _objc_msgSend$createDraft:forProcessNamed:withDisplayReason:completionHandler:
+ _objc_msgSend$createLogDirectoryIfNeeded
+ _objc_msgSend$createNewLogFile
+ _objc_msgSend$createPurgeableClassCFile:
+ _objc_msgSend$dynamicPowerModeDurationSec
+ _objc_msgSend$err
+ _objc_msgSend$failureCount
+ _objc_msgSend$fetchEntriesForClasses:depth:keys:plane:error:
+ _objc_msgSend$findHighestNomSignFqMHz:
+ _objc_msgSend$gatherDataToBePosted:
+ _objc_msgSend$idleTimeAfterLastClientDisconnectedSec
+ _objc_msgSend$idleTimeBeforeTeardownSec
+ _objc_msgSend$initForClient:
+ _objc_msgSend$initWith:platform:key:
+ _objc_msgSend$initWithDirectoryPath:dirPath:fileNamePrefix:runLoopRef:runLoopMode:dateFormatter:maxFileSizeInMB:ttlInHours:rotationIntervalInHours:dispatchQueue:
+ _objc_msgSend$initWithName:version:identifier:
+ _objc_msgSend$intersectsSet:
+ _objc_msgSend$is2GScan
+ _objc_msgSend$is2GScanScanCore
+ _objc_msgSend$is5GScan
+ _objc_msgSend$is5GScanScanCore
+ _objc_msgSend$is6GScan
+ _objc_msgSend$is6GScanScanCore
+ _objc_msgSend$isAppleInternalNetwork
+ _objc_msgSend$isAwdlUp
+ _objc_msgSend$isCellularStateAtLinkDownValid
+ _objc_msgSend$isInfraConnected
+ _objc_msgSend$joinReasonAsString:
+ _objc_msgSend$lastSubmissionTime
+ _objc_msgSend$last_CellularState
+ _objc_msgSend$lowPowerModeDurationSec
+ _objc_msgSend$mapIORegistryEntryPathToCAFieldPort:
+ _objc_msgSend$mapIORegistryEntryPathToCAFieldTransport:
+ _objc_msgSend$parseTimestampFromFilename:
+ _objc_msgSend$platform
+ _objc_msgSend$postDailyScanMetricsToCA
+ _objc_msgSend$postIndividualScanMetricsToCA
+ _objc_msgSend$rangeOfString:
+ _objc_msgSend$requestToUpLatency
+ _objc_msgSend$requester
+ _objc_msgSend$rotateToNewFile
+ _objc_msgSend$scalingFactorForSamplingRate:
+ _objc_msgSend$scanAggregator
+ _objc_msgSend$scanCore2GScanDuration
+ _objc_msgSend$scanCore5GScanDuration
+ _objc_msgSend$scanCore6GScanDuration
+ _objc_msgSend$scanCoreScanDurationAllBands
+ _objc_msgSend$scanDuration2G
+ _objc_msgSend$scanDuration5G
+ _objc_msgSend$scanDuration6G
+ _objc_msgSend$scanDurationAllBands
+ _objc_msgSend$setAggregator:
+ _objc_msgSend$setCellularStateAtLinkDown:
+ _objc_msgSend$setClassification:
+ _objc_msgSend$setClient:
+ _objc_msgSend$setComponent:
+ _objc_msgSend$setDiagnosticExtensionIDs:
+ _objc_msgSend$setDynamicPowerModeDurationSec:
+ _objc_msgSend$setErr:
+ _objc_msgSend$setFailureCount:
+ _objc_msgSend$setIs2GScan:
+ _objc_msgSend$setIs2GScanScanCore:
+ _objc_msgSend$setIs5GScan:
+ _objc_msgSend$setIs5GScanScanCore:
+ _objc_msgSend$setIs6GScan:
+ _objc_msgSend$setIs6GScanScanCore:
+ _objc_msgSend$setIsAirplane:
+ _objc_msgSend$setIsCellularStateAtLinkDownValid:
+ _objc_msgSend$setIsLastCellularStateValid:
+ _objc_msgSend$setIsUserInitiated:
+ _objc_msgSend$setKeywords:
+ _objc_msgSend$setLastRoamCacheAt:
+ _objc_msgSend$setLastRoamCacheMaxRssi2G:
+ _objc_msgSend$setLastRoamCacheMaxRssi5G:
+ _objc_msgSend$setLastRoamCacheMaxRssi6G:
+ _objc_msgSend$setLastSubmissionTime:
+ _objc_msgSend$setLastSuccessfulRoamAt:
+ _objc_msgSend$setLast_CellularState:
+ _objc_msgSend$setLinkEvent:isInvoluntary:linkChangeReason:linkChangeSubreason:withNetworkDetails:forInterface:
+ _objc_msgSend$setLowPowerModeDurationSec:
+ _objc_msgSend$setPlatform:
+ _objc_msgSend$setProblemDescription:
+ _objc_msgSend$setReproducibility:
+ _objc_msgSend$setScanAggregator:
+ _objc_msgSend$setScanCore2GScanDuration:
+ _objc_msgSend$setScanCore5GScanDuration:
+ _objc_msgSend$setScanCore6GScanDuration:
+ _objc_msgSend$setScanCoreScanDurationAllBands:
+ _objc_msgSend$setScanDuration2G:
+ _objc_msgSend$setScanDuration5G:
+ _objc_msgSend$setScanDuration6G:
+ _objc_msgSend$setScanDurationAllBands:
+ _objc_msgSend$setSuccessCount:
+ _objc_msgSend$setTimeFromLastRoamCacheToSessionEnd:
+ _objc_msgSend$setTimeFromLastRoamCacheToTDConfirmed:
+ _objc_msgSend$setTimeFromLastSuccessfulRoamToSessionEnd:
+ _objc_msgSend$setTimeFromLastSuccessfulRoamToTDConfirmed:
+ _objc_msgSend$setTitle:
+ _objc_msgSend$shared
+ _objc_msgSend$sharedWFLoggerSingleton
+ _objc_msgSend$shouldRotateFile
+ _objc_msgSend$softApStateDidChange:
+ _objc_msgSend$successCount
+ _objc_msgSend$tdLogic_cellularState:
+ _open_dprotected_np
+ _os_parse_boot_arg_int
+ _pthread_threadid_np
+ getRadarComponentClass.softClass
+ getRadarDraftClass.softClass
+ getTapToRadarServiceClass.softClass
+ getWiFi3BarsNetworkClass.softClass
+ sharedScanMonitor.onceToken
+ sharedScanMonitor.sharedMonitor
- +[WiFiUsageLQMConfiguration getConfigForPlatform]
- +[WiFiUsagePrivacyFilter scalingFactorForRawSampleRate:]
- -[WCAFetchBeaconDBParameters .cxx_destruct]
- -[WCAFetchBeaconDBParameters QBSS_Load]
- -[WCAFetchBeaconDBParameters UAPSD]
- -[WCAFetchBeaconDBParameters antennas11c]
- -[WCAFetchBeaconDBParameters antennas11n]
- -[WCAFetchBeaconDBParameters beaconInterval]
- -[WCAFetchBeaconDBParameters fetchWithCompletion:]
- -[WCAFetchBeaconDBParameters has_11krm]
- -[WCAFetchBeaconDBParameters max_rates]
- -[WCAFetchBeaconDBParameters setAntennas11c:]
- -[WCAFetchBeaconDBParameters setAntennas11n:]
- -[WCAFetchBeaconDBParameters setBeaconInterval:]
- -[WCAFetchBeaconDBParameters setHas_11krm:]
- -[WCAFetchBeaconDBParameters setMax_rates:]
- -[WCAFetchBeaconDBParameters setQBSS_Load:]
- -[WCAFetchBeaconDBParameters setUAPSD:]
- -[WCAFetchBeaconDBParameters setWlanAsel:]
- -[WCAFetchBeaconDBParameters setWlanFixedCapabilities:]
- -[WCAFetchBeaconDBParameters setWlanHTAmpduparam:]
- -[WCAFetchBeaconDBParameters setWlanHTCapabilities:]
- -[WCAFetchBeaconDBParameters setWlanHtexCapabilities:]
- -[WCAFetchBeaconDBParameters setWlanTimDtimPeriod:]
- -[WCAFetchBeaconDBParameters setWlanTxbf:]
- -[WCAFetchBeaconDBParameters setWlanVhtCapabilities:]
- -[WCAFetchBeaconDBParameters setWlanWfaIeWmeQosInfo:]
- -[WCAFetchBeaconDBParameters wlanAsel]
- -[WCAFetchBeaconDBParameters wlanFixedCapabilities]
- -[WCAFetchBeaconDBParameters wlanHTAmpduparam]
- -[WCAFetchBeaconDBParameters wlanHTCapabilities]
- -[WCAFetchBeaconDBParameters wlanHtexCapabilities]
- -[WCAFetchBeaconDBParameters wlanTimDtimPeriod]
- -[WCAFetchBeaconDBParameters wlanTxbf]
- -[WCAFetchBeaconDBParameters wlanVhtCapabilities]
- -[WCAFetchBeaconDBParameters wlanWfaIeWmeQosInfo]
- -[WCAFetchSQLiteBeaconDBRequest init]
- -[WiFi3BarsNetwork containsAccessPointMatchingBSSIDs:].cold.1
- -[WiFi3BarsNetwork network]
- -[WiFi3BarsNetwork setNetwork:]
- -[WiFiUsageLQMAnalysisSamplingRate description]
- -[WiFiUsageLQMAnalysisSamplingRate initWithValue:]
- -[WiFiUsageLQMAnalysisSamplingRate samplingBase]
- -[WiFiUsageLQMAnalysisSamplingRate samplingRate]
- -[WiFiUsageMonitor setSoftApState:requester:status:changeReason:channelNumber:countryCode:isHidden:isInfraConnected:isAwdlUp:lowPowerModeDuration:compatibilityMode:requestToUpLatency:idleTimeBeforeTeardownSec:idleTimeAfterLastClientDisconnectedSec:]
- -[WiFiUsageSession softApStateDidChange:requester:status:changeReason:channelNumber:countryCode:isHidden:isInfraConnected:isAwdlUp:lowPowerModeDuration:compatibilityMode:requestToUpLatency:idleTimeBeforeTeardownSec:idleTimeAfterLastClientDisconnectedSec:]
- -[WiFiUsageSoftApSession lowPowerModeDuration]
- -[WiFiUsageSoftApSession setLowPowerModeDuration:]
- -[WiFiUsageSoftApSession softApStateDidChange:requester:status:changeReason:channelNumber:countryCode:isHidden:isInfraConnected:isAwdlUp:lowPowerModeDuration:compatibilityMode:requestToUpLatency:idleTimeBeforeTeardownSec:idleTimeAfterLastClientDisconnectedSec:]
- GCC_except_table105
- GCC_except_table244
- GCC_except_table25
- GCC_except_table31
- GCC_except_table33
- GCC_except_table51
- GCC_except_table61
- OBJC_IVAR_$_SiriNWConnection._dateToDisable
- OBJC_IVAR_$_WCAFetchBeaconDBParameters._QBSS_Load
- OBJC_IVAR_$_WCAFetchBeaconDBParameters._UAPSD
- OBJC_IVAR_$_WCAFetchBeaconDBParameters._antennas11c
- OBJC_IVAR_$_WCAFetchBeaconDBParameters._antennas11n
- OBJC_IVAR_$_WCAFetchBeaconDBParameters._beaconInterval
- OBJC_IVAR_$_WCAFetchBeaconDBParameters._has_11krm
- OBJC_IVAR_$_WCAFetchBeaconDBParameters._max_rates
- OBJC_IVAR_$_WCAFetchBeaconDBParameters._wlanAsel
- OBJC_IVAR_$_WCAFetchBeaconDBParameters._wlanFixedCapabilities
- OBJC_IVAR_$_WCAFetchBeaconDBParameters._wlanHTAmpduparam
- OBJC_IVAR_$_WCAFetchBeaconDBParameters._wlanHTCapabilities
- OBJC_IVAR_$_WCAFetchBeaconDBParameters._wlanHtexCapabilities
- OBJC_IVAR_$_WCAFetchBeaconDBParameters._wlanTimDtimPeriod
- OBJC_IVAR_$_WCAFetchBeaconDBParameters._wlanTxbf
- OBJC_IVAR_$_WCAFetchBeaconDBParameters._wlanVhtCapabilities
- OBJC_IVAR_$_WCAFetchBeaconDBParameters._wlanWfaIeWmeQosInfo
- OBJC_IVAR_$_WiFi3BarsNetwork._network
- OBJC_IVAR_$_WiFiUsageLQMAnalysisSamplingRate._samplingBase
- OBJC_IVAR_$_WiFiUsageLQMAnalysisSamplingRate._samplingRate
- OBJC_IVAR_$_WiFiUsageSoftApSession._lowPowerModeDuration
- _OBJC_CLASS_$_WCAFetchBeaconDBParameters
- _OBJC_CLASS_$_WCAFetchSQLiteBeaconDBRequest
- _OBJC_CLASS_$_WiFiUsageLQMAnalysisSamplingRate
- _OBJC_METACLASS_$_WCAFetchBeaconDBParameters
- _OBJC_METACLASS_$_WCAFetchSQLiteBeaconDBRequest
- _OBJC_METACLASS_$_WiFiUsageLQMAnalysisSamplingRate
- __24-[WiFiUsageMonitor init]_block_invoke.266
- __24-[WiFiUsageMonitor init]_block_invoke.269
- __29-[WiFiSoftError submitMetric]_block_invoke.82
- __33-[WCAClient executeFetchRequest:]_block_invoke.4
- __33-[WCAClient executeFetchRequest:]_block_invoke_2.5
- __33-[WCAClient executeFetchRequest:]_block_invoke_3.6
- __36-[WiFiUsageMonitor submitAnalytics:]_block_invoke.755
- __38-[WiFiSoftError submitMetricWithData:]_block_invoke.86
- __39-[WCAClient _establishDaemonConnection]_block_invoke.25
- __39-[WCAClient _establishDaemonConnection]_block_invoke_2.26
- __40-[WiFiSoftError initWithName:andParams:]_block_invoke.34
- __40-[WiFiSoftError initWithName:andParams:]_block_invoke.49
- __41-[SiriNWConnection _configureConnection:]_block_invoke.197
- __41-[SiriNWConnection _configureConnection:]_block_invoke.204
- __49-[WiFiSoftError submitABCReportWithReason:event:]_block_invoke.110
- __53-[WiFiSoftError tapToRadarWithURL:completionHandler:]_block_invoke.142
- __53-[WiFiSoftError tapToRadarWithURL:completionHandler:]_block_invoke.142.cold.1
- __62-[WiFiUsageLinkSession performLinkTestFor:isTriggeredByFault:]_block_invoke.372
- __69-[WiFiUsageMonitor startMonitoringWiFiInterface:withLinkSessionOnly:]_block_invoke.290
- __84-[SiriNWConnection openConnectionForURL:withConnectionId:initialPayload:completion:]_block_invoke.167
- __85-[WiFiUsageMonitor submitScanResultWithNeighborBSS:withOtherBSS:withChannelInfoList:]_block_invoke.679
- __85-[WiFiUsageMonitor updateKnownNetworksSupportingSeamless:forBSS:andSSID:beaconCache:]_block_invoke.830
- __85-[WiFiUsageMonitor updateKnownNetworksSupportingSeamless:forBSS:andSSID:beaconCache:]_block_invoke.841
- __94-[WiFiUsageLQMWindowAnalysis initWithRollingWindow:andReason:andContext:andTimestamp:onQueue:]_block_invoke.175
- __OBJC_$_INSTANCE_METHODS_WCAFetchBeaconDBParameters
- __OBJC_$_INSTANCE_METHODS_WCAFetchSQLiteBeaconDBRequest
- __OBJC_$_INSTANCE_METHODS_WiFiUsageLQMAnalysisSamplingRate
- __OBJC_$_INSTANCE_VARIABLES_WCAFetchBeaconDBParameters
- __OBJC_$_INSTANCE_VARIABLES_WiFiUsageLQMAnalysisSamplingRate
- __OBJC_$_PROP_LIST_WCAFetchBeaconDBParameters
- __OBJC_$_PROP_LIST_WiFiUsageLQMAnalysisSamplingRate
- __OBJC_CLASS_RO_$_WCAFetchBeaconDBParameters
- __OBJC_CLASS_RO_$_WCAFetchSQLiteBeaconDBRequest
- __OBJC_CLASS_RO_$_WiFiUsageLQMAnalysisSamplingRate
- __OBJC_METACLASS_RO_$_WCAFetchBeaconDBParameters
- __OBJC_METACLASS_RO_$_WCAFetchSQLiteBeaconDBRequest
- __OBJC_METACLASS_RO_$_WiFiUsageLQMAnalysisSamplingRate
- __ZNSt12length_errorC1B8ne200100EPKc
- __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__115basic_stringbufIcNS_11char_traitsIcEENS_9allocatorIcEEE15__init_buf_ptrsB8ne200100Ev
- __ZNSt3__115basic_stringbufIcNS_11char_traitsIcEENS_9allocatorIcEEEC2B8ne200100Ej
- __ZNSt3__116__pad_and_outputB8ne200100IcNS_11char_traitsIcEEEENS_19ostreambuf_iteratorIT_T0_EES6_PKS4_S8_S8_RNS_8ios_baseES4_
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorIN6gloria6TileIdEEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS7_m
- __ZNSt3__119basic_ostringstreamIcNS_11char_traitsIcEENS_9allocatorIcEEEC1B8ne200100Ev
- __ZNSt3__120__throw_length_errorB8ne200100EPKc
- __ZNSt3__124__put_character_sequenceB8ne200100IcNS_11char_traitsIcEEEERNS_13basic_ostreamIT_T0_EES7_PKS4_m
- __ZNSt3__127__tree_balance_after_insertB8ne200100IPNS_16__tree_node_baseIPvEEEEvT_S5_
- __ZNSt3__16vectorIN6gloria6TileIdENS_9allocatorIS2_EEE20__throw_length_errorB8ne200100Ev
- __ZSt28__throw_bad_array_new_lengthB8ne200100v
- ___249-[WiFiUsageMonitor setSoftApState:requester:status:changeReason:channelNumber:countryCode:isHidden:isInfraConnected:isAwdlUp:lowPowerModeDuration:compatibilityMode:requestToUpLatency:idleTimeBeforeTeardownSec:idleTimeAfterLastClientDisconnectedSec:]_block_invoke
- ___50-[WCAFetchBeaconDBParameters fetchWithCompletion:]_block_invoke
- ___block_descriptor_104_e8_32s40s_e5_v8?0l
- ___block_descriptor_117_e8_32s40s48s56s_e5_v8?0l
- ___block_descriptor_48_e8_32s40s_e15_v32?0816^B24l
- ___block_descriptor_74_e8_32s40s48s_e5_v8?0l
- ___block_descriptor_81_e8_32s40s48s_e5_v8?0l
- __block_literal_global.207
- __block_literal_global.228
- __block_literal_global.253
- __block_literal_global.271
- __block_literal_global.31
- __block_literal_global.52
- __block_literal_global.833
- __block_literal_global.844
- __block_literal_global.846
- __block_literal_global.848
- _objc_msgSend$QBSS_Load
- _objc_msgSend$UAPSD
- _objc_msgSend$accessPointCount
- _objc_msgSend$antennas11c
- _objc_msgSend$antennas11n
- _objc_msgSend$beaconInterval
- _objc_msgSend$beaconsDataAsset
- _objc_msgSend$dateFromString:
- _objc_msgSend$getConfigForPlatform
- _objc_msgSend$has_11krm
- _objc_msgSend$max_rates
- _objc_msgSend$records
- _objc_msgSend$scalingFactorForRawSampleRate:
- _objc_msgSend$setColumnNames:
- _objc_msgSend$setLimit:
- _objc_msgSend$setLowPowerModeDuration:
- _objc_msgSend$setParameters:
- _objc_msgSend$setTableName:
- _objc_msgSend$softApStateDidChange:requester:status:changeReason:channelNumber:countryCode:isHidden:isInfraConnected:isAwdlUp:lowPowerModeDuration:compatibilityMode:requestToUpLatency:idleTimeBeforeTeardownSec:idleTimeAfterLastClientDisconnectedSec:
- _objc_msgSend$wlanAsel
- _objc_msgSend$wlanFixedCapabilities
- _objc_msgSend$wlanHTAmpduparam
- _objc_msgSend$wlanHTCapabilities
- _objc_msgSend$wlanHtexCapabilities
- _objc_msgSend$wlanTimDtimPeriod
- _objc_msgSend$wlanTxbf
- _objc_msgSend$wlanVhtCapabilities
- _objc_msgSend$wlanWfaIeWmeQosInfo
- _objc_retainAutoreleaseReturnValue

```

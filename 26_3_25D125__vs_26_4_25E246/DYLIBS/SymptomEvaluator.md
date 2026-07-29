## SymptomEvaluator

> `/System/Library/PrivateFrameworks/Symptoms.framework/Versions/A/Frameworks/SymptomEvaluator.framework/Versions/A/SymptomEvaluator`

```diff

-2158.80.11.0.0
-  __TEXT.__text: 0x1e7d20
-  __TEXT.__auth_stubs: 0x25c0
-  __TEXT.__objc_methlist: 0x1137c
-  __TEXT.__cstring: 0x1a628
+2169.100.30.0.0
+  __TEXT.__text: 0x1ecf24
+  __TEXT.__auth_stubs: 0x25b0
+  __TEXT.__objc_methlist: 0x115dc
+  __TEXT.__cstring: 0x1a568
   __TEXT.__const: 0xc82
-  __TEXT.__oslogstring: 0x288ef
-  __TEXT.__gcc_except_tab: 0x35c8
+  __TEXT.__oslogstring: 0x28d5f
+  __TEXT.__gcc_except_tab: 0x34e4
   __TEXT.__dlopen_cstrs: 0x56
   __TEXT.__swift5_typeref: 0x304
   __TEXT.__swift5_capture: 0x37c

   __TEXT.__swift_as_entry: 0x3c
   __TEXT.__swift_as_ret: 0x60
   __TEXT.evaluator_cfg: 0x647c
-  __TEXT.__unwind_info: 0x50b0
-  __TEXT.__eh_frame: 0x698
-  __TEXT.__objc_classname: 0x167a
-  __TEXT.__objc_methname: 0x29f29
-  __TEXT.__objc_methtype: 0x4ddd
-  __TEXT.__objc_stubs: 0x18040
-  __DATA_CONST.__got: 0xbe0
-  __DATA_CONST.__const: 0x2b78
-  __DATA_CONST.__objc_classlist: 0x6a0
+  __TEXT.__unwind_info: 0x5868
+  __TEXT.__eh_frame: 0x6c8
+  __TEXT.__objc_classname: 0x169c
+  __TEXT.__objc_methname: 0x2a6a9
+  __TEXT.__objc_methtype: 0x4ed8
+  __TEXT.__objc_stubs: 0x18100
+  __DATA_CONST.__got: 0xbf8
+  __DATA_CONST.__const: 0x2bb0
+  __DATA_CONST.__objc_classlist: 0x6a8
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x130
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x9680
+  __DATA_CONST.__objc_selrefs: 0x9728
   __DATA_CONST.__objc_protorefs: 0x20
-  __DATA_CONST.__objc_superrefs: 0x448
+  __DATA_CONST.__objc_superrefs: 0x450
   __DATA_CONST.__objc_arraydata: 0xc8
-  __AUTH_CONST.__auth_got: 0x12f8
+  __AUTH_CONST.__auth_got: 0x12f0
   __AUTH_CONST.__auth_ptr: 0xd8
-  __AUTH_CONST.__const: 0x4d40
-  __AUTH_CONST.__cfstring: 0x14ee0
-  __AUTH_CONST.__objc_const: 0x2a568
-  __AUTH_CONST.__objc_intobj: 0x600
+  __AUTH_CONST.__const: 0x4d70
+  __AUTH_CONST.__cfstring: 0x15120
+  __AUTH_CONST.__objc_const: 0x2ac58
+  __AUTH_CONST.__objc_intobj: 0x5e8
   __AUTH_CONST.__objc_dictobj: 0xc8
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_arrayobj: 0x60
-  __AUTH.__objc_data: 0x1060
+  __AUTH.__objc_data: 0x1010
   __AUTH.__data: 0xc8
-  __DATA.__objc_ivar: 0x1c9c
-  __DATA.__data: 0x17e8
+  __DATA.__objc_ivar: 0x1d28
+  __DATA.__data: 0x1758
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0xe38
+  __DATA.__bss: 0xe40
   __DATA.__common: 0x18098
-  __DATA_DIRTY.__objc_data: 0x3200
-  __DATA_DIRTY.__data: 0x98
-  __DATA_DIRTY.__bss: 0x1078
-  __DATA_DIRTY.__common: 0x1a0
+  __DATA_DIRTY.__objc_data: 0x32a0
+  __DATA_DIRTY.__data: 0x140
+  __DATA_DIRTY.__bss: 0x1088
+  __DATA_DIRTY.__common: 0x1a8
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork
   - /System/Library/Frameworks/CoreData.framework/Versions/A/CoreData
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: D21E23E5-4B45-3858-84AE-DE36C19610BD
-  Functions: 8828
-  Symbols:   18749
+  UUID: FB2A18BF-6CED-38EE-956B-1D15730888E0
+  Functions: 9000
+  Symbols:   19013
   CStrings:  0
 
Symbols:
+ -[CellularStateRelay cellRoaming]
+ -[CellularStateRelay isCellularSliceActive]
+ -[CellularStateRelay newCellularStateSnapshot]
+ -[CellularStateRelay setCellRoaming:]
+ -[CellularStateSnapshot .cxx_destruct]
+ -[CellularStateSnapshot cellBandInfo]
+ -[CellularStateSnapshot cellBandwidth]
+ -[CellularStateSnapshot cellDualSimStatus]
+ -[CellularStateSnapshot cellMCC]
+ -[CellularStateSnapshot cellMNC]
+ -[CellularStateSnapshot cellNonPreferredMCC]
+ -[CellularStateSnapshot cellNonPreferredMNC]
+ -[CellularStateSnapshot cellPID]
+ -[CellularStateSnapshot cellRSRP]
+ -[CellularStateSnapshot cellRoaming]
+ -[CellularStateSnapshot cellRrcConnected]
+ -[CellularStateSnapshot cellSNR]
+ -[CellularStateSnapshot cellTAC]
+ -[CellularStateSnapshot cellType]
+ -[CellularStateSnapshot cellUARFCN]
+ -[CellularStateSnapshot initWithLinkQuality:knownGood:radioTechnology:signalBars:nrFrequencyBand:ratSelectionIsNR:cellMNC:cellMCC:cellUARFCN:cellPID:cellBandInfo:cellRSRP:cellSNR:cellType:cellBandwidth:cellTAC:cellRrcConnected:cellDualSimStatus:cellNonPreferredMNC:cellNonPreferredMCC:cellularSliceActive:isNonTerrestrialNetworkActive:isStewieActive:cellRoaming:]
+ -[CellularStateSnapshot isCellularSliceActive]
+ -[CellularStateSnapshot isNonTerrestrialNetworkActive]
+ -[CellularStateSnapshot isStewieActive]
+ -[CellularStateSnapshot knownGood]
+ -[CellularStateSnapshot linkQuality]
+ -[CellularStateSnapshot nrFrequencyBand]
+ -[CellularStateSnapshot radioTechnology]
+ -[CellularStateSnapshot ratSelectionIsNR]
+ -[CellularStateSnapshot signalBars]
+ -[NetworkAnalyticsEngine _computeExpMovingAvgOfRssi:snr:txRate:rxRate:isInitialized:]
+ -[NetworkAnalyticsEngine _computeLoadedLQMFrom:oldLqm:isLowInternetDL:isLowInternetUL:stallMetric:onInterfaceType:]
+ -[NetworkAnalyticsEngine _evaluateL2ForLoadedLqmOnInterfaceType:]
+ -[NetworkAnalyticsEngine _getRssiEMA]
+ -[NetworkAnalyticsEngine _getRxRateEMA]
+ -[NetworkAnalyticsEngine _getSnrEMA]
+ -[NetworkAnalyticsEngine _getTxRateEMA]
+ -[NoBackhaulHandler alwaysInitialize]
+ -[NoBackhaulHandler canRemediateWithCellular]
+ -[NoBackhaulHandler shouldEvaluateCellularPredicates]
+ -[SFL2Report setWifiType:]
+ -[SFL2Report wiFiTypeToString:]
+ -[SFL2Report wifiType]
+ -[TCPProgressProbe fetchMetricsForFlowsAged:metrics:includeQUICFlows:includeLocalFlows:resultBlock:]
+ -[WiFiShim isCaptive]
+ -[WiFiShim isCarPlay]
+ -[WiFiShim isCarrierBundle]
+ -[WiFiShim isEAP]
+ -[WiFiShim isOpen]
+ -[WiFiStateRelay isCaptive]
+ -[WiFiStateRelay isCarPlay]
+ -[WiFiStateRelay isCarrierBundle]
+ -[WiFiStateRelay isEAP]
+ -[WiFiStateRelay isOpen]
+ -[WiFiStateRelay setIsCaptive:]
+ -[WiFiStateRelay setIsCarPlay:]
+ -[WiFiStateRelay setIsCarrierBundle:]
+ -[WiFiStateRelay setIsEAP:]
+ -[WiFiStateRelay setIsOpen:]
+ GCC_except_table102
+ GCC_except_table106
+ GCC_except_table110
+ GCC_except_table114
+ GCC_except_table119
+ GCC_except_table123
+ GCC_except_table134
+ GCC_except_table138
+ GCC_except_table144
+ GCC_except_table147
+ GCC_except_table150
+ GCC_except_table151
+ GCC_except_table154
+ GCC_except_table158
+ GCC_except_table163
+ GCC_except_table166
+ GCC_except_table171
+ GCC_except_table172
+ GCC_except_table174
+ GCC_except_table178
+ GCC_except_table179
+ GCC_except_table180
+ GCC_except_table186
+ GCC_except_table190
+ GCC_except_table194
+ GCC_except_table198
+ GCC_except_table202
+ GCC_except_table206
+ GCC_except_table210
+ GCC_except_table214
+ GCC_except_table220
+ GCC_except_table221
+ GCC_except_table222
+ GCC_except_table234
+ GCC_except_table246
+ GCC_except_table261
+ GCC_except_table272
+ GCC_except_table40
+ GCC_except_table66
+ GCC_except_table79
+ GCC_except_table86
+ GCC_except_table90
+ GCC_except_table93
+ GCC_except_table94
+ OBJC_IVAR_$_CellularStateRelay._cellRoaming
+ OBJC_IVAR_$_CellularStateSnapshot._cellBandInfo
+ OBJC_IVAR_$_CellularStateSnapshot._cellBandwidth
+ OBJC_IVAR_$_CellularStateSnapshot._cellDualSimStatus
+ OBJC_IVAR_$_CellularStateSnapshot._cellMCC
+ OBJC_IVAR_$_CellularStateSnapshot._cellMNC
+ OBJC_IVAR_$_CellularStateSnapshot._cellNonPreferredMCC
+ OBJC_IVAR_$_CellularStateSnapshot._cellNonPreferredMNC
+ OBJC_IVAR_$_CellularStateSnapshot._cellPID
+ OBJC_IVAR_$_CellularStateSnapshot._cellRSRP
+ OBJC_IVAR_$_CellularStateSnapshot._cellRoaming
+ OBJC_IVAR_$_CellularStateSnapshot._cellRrcConnected
+ OBJC_IVAR_$_CellularStateSnapshot._cellSNR
+ OBJC_IVAR_$_CellularStateSnapshot._cellTAC
+ OBJC_IVAR_$_CellularStateSnapshot._cellType
+ OBJC_IVAR_$_CellularStateSnapshot._cellUARFCN
+ OBJC_IVAR_$_CellularStateSnapshot._isCellularSliceActive
+ OBJC_IVAR_$_CellularStateSnapshot._isNonTerrestrialNetworkActive
+ OBJC_IVAR_$_CellularStateSnapshot._isStewieActive
+ OBJC_IVAR_$_CellularStateSnapshot._knownGood
+ OBJC_IVAR_$_CellularStateSnapshot._linkQuality
+ OBJC_IVAR_$_CellularStateSnapshot._nrFrequencyBand
+ OBJC_IVAR_$_CellularStateSnapshot._radioTechnology
+ OBJC_IVAR_$_CellularStateSnapshot._ratSelectionIsNR
+ OBJC_IVAR_$_CellularStateSnapshot._signalBars
+ OBJC_IVAR_$_NetworkAnalyticsEngine.rssiEMA
+ OBJC_IVAR_$_NetworkAnalyticsEngine.rxRateEMA
+ OBJC_IVAR_$_NetworkAnalyticsEngine.snrEMA
+ OBJC_IVAR_$_NetworkAnalyticsEngine.txRateEMA
+ OBJC_IVAR_$_NetworkStateRelay._networkStateRelayLock
+ OBJC_IVAR_$_NoBackhaulHandler._alwaysInitialize
+ OBJC_IVAR_$_NoBackhaulHandler._hasBasebandHardware
+ OBJC_IVAR_$_SFL2Report._wifiType
+ OBJC_IVAR_$_WiFiStateRelay._isCaptive
+ OBJC_IVAR_$_WiFiStateRelay._isCarPlay
+ OBJC_IVAR_$_WiFiStateRelay._isCarrierBundle
+ OBJC_IVAR_$_WiFiStateRelay._isEAP
+ OBJC_IVAR_$_WiFiStateRelay._isOpen
+ _OBJC_CLASS_$_CellularStateSnapshot
+ _OBJC_METACLASS_$_CellularStateSnapshot
+ _OUTLINED_FUNCTION_26
+ _OUTLINED_FUNCTION_27
+ _OUTLINED_FUNCTION_28
+ _OUTLINED_FUNCTION_29
+ _OUTLINED_FUNCTION_30
+ _OUTLINED_FUNCTION_31
+ _OUTLINED_FUNCTION_32
+ _OUTLINED_FUNCTION_33
+ __115-[NetworkAnalyticsEngine _computeLoadedLQMFrom:oldLqm:isLowInternetDL:isLowInternetUL:stallMetric:onInterfaceType:]_block_invoke.307
+ __25-[NoBackhaulHandler init]_block_invoke.74
+ __42-[NoBackhaulHandler _administrativeEnable]_block_invoke.192
+ __43-[NetworkAnalyticsEngine _armDOASuspector:]_block_invoke.539
+ __46-[NetworkAnalyticsEngine _initializeInternals]_block_invoke.381
+ __46-[NetworkAnalyticsEngine _initializeInternals]_block_invoke.399
+ __46-[NetworkAnalyticsEngine _initializeInternals]_block_invoke.404
+ __46-[NetworkAnalyticsEngine _initializeInternals]_block_invoke.409
+ __46-[NetworkAnalyticsEngine _initializeInternals]_block_invoke_2.390
+ __46-[NetworkAnalyticsEngine _initializeInternals]_block_invoke_2.400
+ __46-[NetworkAnalyticsEngine _initializeInternals]_block_invoke_3.391
+ __48-[NWActivityHelper _getNWActivitySummaryReport:]_block_invoke.270
+ __48-[NWActivityHelper _getNWActivitySummaryReport:]_block_invoke.469
+ __51-[NetworkAnalyticsEngine _idleExitTransactionCheck]_block_invoke.538
+ __53-[NetworkAnalyticsEngine didReceiveProtocolSnapshot:]_block_invoke.437
+ __54-[NetworkAnalyticsEngine _armFatalSuspector:isActive:]_block_invoke.544
+ __54-[NetworkAnalyticsEngine _armFatalSuspector:isActive:]_block_invoke.549
+ __54-[NetworkAnalyticsEngine _armFatalSuspector:isActive:]_block_invoke.552
+ __54-[NoBackhaulHandler _idempotentInitializationFromIdle]_block_invoke.135
+ __55-[NetworkAnalyticsEngine _layer2MetricsOn:queue:reply:]_block_invoke.593
+ __55-[NetworkAnalyticsEngine _layer2MetricsOn:queue:reply:]_block_invoke.596
+ __57-[NetworkAnalyticsEngine _awdCaptureIn:replyQueue:reply:]_block_invoke.686
+ __57-[NetworkAnalyticsEngine initWithWorkspace:params:queue:]_block_invoke.353
+ __61-[NetworkAnalyticsEngine _performNetAttachmentQueryOn:reply:]_block_invoke.585
+ __61-[NetworkAnalyticsEngine wifiShim_L2NewMetrics:forInterface:]_block_invoke.503
+ __62-[NetworkAnalyticsEngine _awdCaptureInstant:replyQueue:reply:]_block_invoke.682
+ __62-[NetworkAnalyticsEngine _awdCaptureInstant:replyQueue:reply:]_block_invoke.684
+ __OBJC_$_INSTANCE_METHODS_CellularStateSnapshot
+ __OBJC_$_INSTANCE_VARIABLES_CellularStateSnapshot
+ __OBJC_$_PROP_LIST_CellularStateSnapshot
+ __OBJC_CLASS_RO_$_CellularStateSnapshot
+ __OBJC_METACLASS_RO_$_CellularStateSnapshot
+ ___115-[NetworkAnalyticsEngine _computeLoadedLQMFrom:oldLqm:isLowInternetDL:isLowInternetUL:stallMetric:onInterfaceType:]_block_invoke
+ ___24-[NetworkStateRelay loi]_block_invoke
+ ___27-[NetworkStateRelay arpOut]_block_invoke
+ ___27-[NetworkStateRelay dnsOut]_block_invoke
+ ___27-[NetworkStateRelay rpmAvg]_block_invoke
+ ___27-[NetworkStateRelay rpmVar]_block_invoke
+ ___27-[NetworkStateRelay rxRate]_block_invoke
+ ___27-[NetworkStateRelay txRate]_block_invoke
+ ___28-[NetworkStateRelay setLoi:]_block_invoke
+ ___29-[NetworkStateRelay advisory]_block_invoke
+ ___29-[NetworkStateRelay rpmCount]_block_invoke
+ ___30-[NetworkStateRelay expensive]_block_invoke
+ ___30-[NetworkStateRelay knownGood]_block_invoke
+ ___31-[NetworkStateRelay rpmExitAvg]_block_invoke
+ ___31-[NetworkStateRelay rpmExitVar]_block_invoke
+ ___31-[NetworkStateRelay setArpOut:]_block_invoke
+ ___31-[NetworkStateRelay setDnsOut:]_block_invoke
+ ___31-[NetworkStateRelay setRpmAvg:]_block_invoke
+ ___31-[NetworkStateRelay setRpmVar:]_block_invoke
+ ___31-[NetworkStateRelay setRxRate:]_block_invoke
+ ___31-[NetworkStateRelay setTxRate:]_block_invoke
+ ___31-[NetworkStateRelay signalBars]_block_invoke
+ ___32-[NetworkStateRelay apsdFailure]_block_invoke
+ ___32-[NetworkStateRelay constrained]_block_invoke
+ ___32-[NetworkStateRelay description]_block_invoke
+ ___32-[NetworkStateRelay linkQuality]_block_invoke
+ ___32-[NetworkStateRelay lqmAsystole]_block_invoke
+ ___32-[NetworkStateRelay powerCostDL]_block_invoke
+ ___32-[NetworkStateRelay powerCostUL]_block_invoke
+ ___33-[NetworkStateRelay rpmExitCount]_block_invoke
+ ___33-[NetworkStateRelay setAdvisory:]_block_invoke
+ ___33-[NetworkStateRelay setRpmCount:]_block_invoke
+ ___34-[NetworkStateRelay knownSporadic]_block_invoke
+ ___34-[NetworkStateRelay setExpensive:]_block_invoke
+ ___34-[NetworkStateRelay setKnownGood:]_block_invoke
+ ___34-[NetworkStateRelay stuckDefRoute]_block_invoke
+ ___34-[NetworkStateRelay txThresholded]_block_invoke
+ ___35-[NetworkStateRelay internetDnsOut]_block_invoke
+ ___35-[NetworkStateRelay setRpmExitAvg:]_block_invoke
+ ___35-[NetworkStateRelay setRpmExitVar:]_block_invoke
+ ___35-[NetworkStateRelay setSignalBars:]_block_invoke
+ ___36-[NetworkStateRelay firstAttachment]_block_invoke
+ ___36-[NetworkStateRelay noCostAdvantage]_block_invoke
+ ___36-[NetworkStateRelay radioTechnology]_block_invoke
+ ___36-[NetworkStateRelay setApsdFailure:]_block_invoke
+ ___36-[NetworkStateRelay setConstrained:]_block_invoke
+ ___36-[NetworkStateRelay setLinkQuality:]_block_invoke
+ ___36-[NetworkStateRelay setLqmAsystole:]_block_invoke
+ ___36-[NetworkStateRelay setPowerCostDL:]_block_invoke
+ ___36-[NetworkStateRelay setPowerCostUL:]_block_invoke
+ ___37-[NetworkStateRelay knowableSporadic]_block_invoke
+ ___37-[NetworkStateRelay rxSignalFullBars]_block_invoke
+ ___37-[NetworkStateRelay setRpmExitCount:]_block_invoke
+ ___38-[NetworkStateRelay setKnownSporadic:]_block_invoke
+ ___38-[NetworkStateRelay setStuckDefRoute:]_block_invoke
+ ___38-[NetworkStateRelay setTxThresholded:]_block_invoke
+ ___39-[NetworkStateRelay rxSignalExemptions]_block_invoke
+ ___39-[NetworkStateRelay setInternetDnsOut:]_block_invoke
+ ___40-[NetworkStateRelay rxSignalThresholded]_block_invoke
+ ___40-[NetworkStateRelay setFirstAttachment:]_block_invoke
+ ___40-[NetworkStateRelay setNoCostAdvantage:]_block_invoke
+ ___40-[NetworkStateRelay setRadioTechnology:]_block_invoke
+ ___41-[NetworkStateRelay setKnowableSporadic:]_block_invoke
+ ___41-[NetworkStateRelay setRxSignalFullBars:]_block_invoke
+ ___42-[NetworkStateRelay tcpExtraStatsPositive]_block_invoke
+ ___42-[NetworkStateRelay tcpProgressHintsScore]_block_invoke
+ ___43-[NetworkStateRelay setRxSignalExemptions:]_block_invoke
+ ___44-[NetworkStateRelay setRxSignalThresholded:]_block_invoke
+ ___46-[CellularStateRelay newCellularStateSnapshot]_block_invoke
+ ___46-[NetworkStateRelay setTcpExtraStatsPositive:]_block_invoke
+ ___46-[NetworkStateRelay setTcpProgressHintsScore:]_block_invoke
+ ___52-[NetworkStateRelay appleServicesConnectionFriction]_block_invoke
+ ___56-[NetworkStateRelay setAppleServicesConnectionFriction:]_block_invoke
+ ___61-[NetworkAnalyticsEngine wifiShim_L2NewMetrics:forInterface:]_block_invoke
+ ___block_descriptor_64_e8_32s_e5_v8?0l
+ __block_literal_global.142
+ __block_literal_global.215
+ __block_literal_global.367
+ __block_literal_global.383
+ __block_literal_global.412
+ __block_literal_global.518
+ __block_literal_global.592
+ __symtrans_main_block_invoke.cold.1
+ _objc_msgSend$_computeExpMovingAvgOfRssi:snr:txRate:rxRate:isInitialized:
+ _objc_msgSend$_computeLoadedLQMFrom:oldLqm:isLowInternetDL:isLowInternetUL:stallMetric:onInterfaceType:
+ _objc_msgSend$_evaluateL2ForLoadedLqmOnInterfaceType:
+ _objc_msgSend$canRemediateWithCellular
+ _objc_msgSend$fetchMetricsForFlowsAged:metrics:includeQUICFlows:includeLocalFlows:resultBlock:
+ _objc_msgSend$initWithLinkQuality:knownGood:radioTechnology:signalBars:nrFrequencyBand:ratSelectionIsNR:cellMNC:cellMCC:cellUARFCN:cellPID:cellBandInfo:cellRSRP:cellSNR:cellType:cellBandwidth:cellTAC:cellRrcConnected:cellDualSimStatus:cellNonPreferredMNC:cellNonPreferredMCC:cellularSliceActive:isNonTerrestrialNetworkActive:isStewieActive:cellRoaming:
+ _objc_msgSend$isAddReasonCarrierBundle
+ _objc_msgSend$isCaptive
+ _objc_msgSend$isCarPlay
+ _objc_msgSend$isCarrierBundle
+ _objc_msgSend$isCellularSliceActive
+ _objc_msgSend$isOpen
+ _objc_msgSend$newCellularStateSnapshot
+ _objc_msgSend$setIsCaptive:
+ _objc_msgSend$setIsCarPlay:
+ _objc_msgSend$setIsCarrierBundle:
+ _objc_msgSend$setIsEAP:
+ _objc_msgSend$setIsOpen:
+ _objc_msgSend$setWifiType:
+ _objc_msgSend$shouldEvaluateCellularPredicates
+ _objc_msgSend$wiFiTypeToString:
+ _objc_msgSend$wifiType
+ loadedLqmState.0
+ loadedLqmState.1
+ symtrans_main.cold.1
+ wifiShim_L2NewMetrics:forInterface:.isInitialized
- -[LiveLinkHandler excludeLocalFlowsTrackingOnInterface:]
- -[LiveLinkHandler includeLocalFlowsTrackingOnInterface:]
- -[LiveLinkObserver disableLocalFlowsTracking]
- -[LiveLinkObserver enableLocalFlowsTracking]
- -[NetworkStateRelay setQueueStatistics:]
- -[TCPProgressProbe fetchMetricsForFlowsAged:metrics:includeQUICFlows:resultBlock:]
- -[TCPProgressProbe localFlowTracking]
- -[TCPProgressProbe setLocalFlowTracking:]
- GCC_except_table111
- GCC_except_table112
- GCC_except_table117
- GCC_except_table120
- GCC_except_table121
- GCC_except_table135
- GCC_except_table140
- GCC_except_table141
- GCC_except_table145
- GCC_except_table153
- GCC_except_table160
- GCC_except_table161
- GCC_except_table224
- GCC_except_table251
- GCC_except_table262
- GCC_except_table91
- OBJC_IVAR_$_LiveLinkObserver._localFlowsDisabled
- OBJC_IVAR_$_LiveLinkObserver._localFlowsEnabled
- OBJC_IVAR_$_TCPProgressProbe._localFlowTracking
- _MVRangeCheck
- __25-[NoBackhaulHandler init]_block_invoke.73
- __42-[NoBackhaulHandler _administrativeEnable]_block_invoke.190
- __43-[NetworkAnalyticsEngine _armDOASuspector:]_block_invoke.519
- __46-[NetworkAnalyticsEngine _initializeInternals]_block_invoke.349
- __46-[NetworkAnalyticsEngine _initializeInternals]_block_invoke.361
- __46-[NetworkAnalyticsEngine _initializeInternals]_block_invoke.379
- __46-[NetworkAnalyticsEngine _initializeInternals]_block_invoke.384
- __46-[NetworkAnalyticsEngine _initializeInternals]_block_invoke_2.370
- __46-[NetworkAnalyticsEngine _initializeInternals]_block_invoke_2.380
- __46-[NetworkAnalyticsEngine _initializeInternals]_block_invoke_3.371
- __48-[NWActivityHelper _getNWActivitySummaryReport:]_block_invoke.264
- __48-[NWActivityHelper _getNWActivitySummaryReport:]_block_invoke.457
- __51-[NetworkAnalyticsEngine _idleExitTransactionCheck]_block_invoke.518
- __53-[NetworkAnalyticsEngine didReceiveProtocolSnapshot:]_block_invoke.417
- __54-[NetworkAnalyticsEngine _armFatalSuspector:isActive:]_block_invoke.524
- __54-[NetworkAnalyticsEngine _armFatalSuspector:isActive:]_block_invoke.529
- __54-[NetworkAnalyticsEngine _armFatalSuspector:isActive:]_block_invoke.532
- __54-[NoBackhaulHandler _idempotentInitializationFromIdle]_block_invoke.133
- __55-[NetworkAnalyticsEngine _layer2MetricsOn:queue:reply:]_block_invoke.573
- __55-[NetworkAnalyticsEngine _layer2MetricsOn:queue:reply:]_block_invoke.576
- __57-[NetworkAnalyticsEngine _awdCaptureIn:replyQueue:reply:]_block_invoke.666
- __57-[NetworkAnalyticsEngine initWithWorkspace:params:queue:]_block_invoke.333
- __61-[NetworkAnalyticsEngine _performNetAttachmentQueryOn:reply:]_block_invoke.565
- __62-[NetworkAnalyticsEngine _awdCaptureInstant:replyQueue:reply:]_block_invoke.662
- __62-[NetworkAnalyticsEngine _awdCaptureInstant:replyQueue:reply:]_block_invoke.664
- ___101-[NetworkAnalyticsEngine _computeAndApplyLoadedLqmFrom:oldLqm:onInterfaceType:loadedLqmAuditRecords:]_block_invoke
- __block_literal_global.140
- __block_literal_global.347
- __block_literal_global.363
- __block_literal_global.392
- __block_literal_global.495
- __block_literal_global.572
- __networkStateRelayLock
- _objc_msgSend$advisory
- _objc_msgSend$arpOut
- _objc_msgSend$constrained
- _objc_msgSend$disableLocalFlowsTracking
- _objc_msgSend$enableLocalFlowsTracking
- _objc_msgSend$expensive
- _objc_msgSend$fetchMetricsForFlowsAged:metrics:includeQUICFlows:resultBlock:
- _objc_msgSend$localFlowTracking
- _objc_msgSend$networkSlicingStates
- _objc_msgSend$rxSignalExemptions
- _objc_msgSend$setLocalFlowTracking:
- _objc_msgSend$setLowerRSSIThreshold:
- _objc_msgSend$setLowerSNRThreshold:
- _objc_msgSend$setUpperRSSIThreshold:
- _objc_msgSend$setUpperSNRThreshold:
- _objc_msgSend$tcpExtraStatsPositive

```

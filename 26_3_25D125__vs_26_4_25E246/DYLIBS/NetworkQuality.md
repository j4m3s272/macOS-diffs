## NetworkQuality

> `/System/Library/PrivateFrameworks/NetworkQuality.framework/Versions/A/NetworkQuality`

```diff

-194.80.3.0.0
-  __TEXT.__text: 0x1b5bc
-  __TEXT.__auth_stubs: 0x9f0
-  __TEXT.__objc_methlist: 0x1734
-  __TEXT.__const: 0x188
-  __TEXT.__gcc_except_tab: 0x52c
-  __TEXT.__cstring: 0x24ad
-  __TEXT.__oslogstring: 0x17bf
-  __TEXT.__unwind_info: 0x520
-  __TEXT.__objc_classname: 0x344
-  __TEXT.__objc_methname: 0x401c
-  __TEXT.__objc_methtype: 0xcd8
-  __TEXT.__objc_stubs: 0x34a0
-  __DATA_CONST.__got: 0x190
-  __DATA_CONST.__const: 0x198
-  __DATA_CONST.__objc_classlist: 0xc8
+194.100.10.0.0
+  __TEXT.__text: 0x22d7c
+  __TEXT.__auth_stubs: 0xa60
+  __TEXT.__objc_methlist: 0x1c88
+  __TEXT.__const: 0x1a8
+  __TEXT.__gcc_except_tab: 0x6f0
+  __TEXT.__cstring: 0x2a82
+  __TEXT.__oslogstring: 0x2138
+  __TEXT.__unwind_info: 0x6b8
+  __TEXT.__objc_classname: 0x375
+  __TEXT.__objc_methname: 0x504e
+  __TEXT.__objc_methtype: 0xd9f
+  __TEXT.__objc_stubs: 0x4080
+  __DATA_CONST.__got: 0x1e8
+  __DATA_CONST.__const: 0x1f0
+  __DATA_CONST.__objc_classlist: 0xd0
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xf88
+  __DATA_CONST.__objc_selrefs: 0x12a0
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0xa0
+  __DATA_CONST.__objc_superrefs: 0xb0
   __DATA_CONST.__objc_arraydata: 0x58
-  __AUTH_CONST.__auth_got: 0x508
-  __AUTH_CONST.__const: 0x5c0
-  __AUTH_CONST.__cfstring: 0x19a0
-  __AUTH_CONST.__objc_const: 0x37d0
+  __AUTH_CONST.__auth_got: 0x540
+  __AUTH_CONST.__const: 0x680
+  __AUTH_CONST.__cfstring: 0x1d20
+  __AUTH_CONST.__objc_const: 0x4378
   __AUTH_CONST.__objc_intobj: 0x1c8
   __AUTH_CONST.__objc_floatobj: 0x10
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH.__objc_data: 0x7d0
-  __DATA.__objc_ivar: 0x3cc
+  __AUTH.__objc_data: 0x820
+  __DATA.__objc_ivar: 0x4f8
   __DATA.__data: 0x360
   __DATA.__bss: 0x20
   __DATA.__common: 0x8

   - /System/Library/PrivateFrameworks/Rapport.framework/Versions/A/Rapport
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 2722A35D-BB48-32F1-9535-EE3E24E15E97
-  Functions: 589
-  Symbols:   1755
+  UUID: 68301ADE-8EB4-3BED-9C05-D446CC767A73
+  Functions: 733
+  Symbols:   2127
   CStrings:  0
 
Symbols:
+ -[BodyWriter callCompletionHandlerWithBytesSent:]
+ -[BodyWriter completionHandler]
+ -[BodyWriter init]
+ -[BodyWriter setCompletionHandler:]
+ -[IdleLatencyURLSessionDelegate URLSession:task:didCompleteWithError:].cold.2
+ -[LatencyURLSessionDelegate attemptRecovery:]
+ -[LatencyURLSessionDelegate calculateMaxFailuresAllowed]
+ -[LatencyURLSessionDelegate captureDetailedError:context:recovered:]
+ -[LatencyURLSessionDelegate categorizeError:]
+ -[LatencyURLSessionDelegate categoryString:]
+ -[LatencyURLSessionDelegate clearErrorArrays]
+ -[LatencyURLSessionDelegate collectIdleLatencyMetricsFromTransactionMetrics:atMetricIndex:fromFullMetrics:]
+ -[LatencyURLSessionDelegate connectionErrors]
+ -[LatencyURLSessionDelegate dnsErrors]
+ -[LatencyURLSessionDelegate enrichErrorWithURL:url:]
+ -[LatencyURLSessionDelegate errorDetails]
+ -[LatencyURLSessionDelegate handleNetworkError:]
+ -[LatencyURLSessionDelegate httpErrors]
+ -[LatencyURLSessionDelegate incrementErrorCount:]
+ -[LatencyURLSessionDelegate networkErrors]
+ -[LatencyURLSessionDelegate populateErrorCounts]
+ -[LatencyURLSessionDelegate recoveredErrors]
+ -[LatencyURLSessionDelegate resetMeasurementState]
+ -[NetworkQualityAssessment idleLatencyProbeCompleted:]
+ -[NetworkQualityConfiguration continuousRunMode]
+ -[NetworkQualityConfiguration delegateTrafficBundleIdentifier]
+ -[NetworkQualityConfiguration heartbeatInterval]
+ -[NetworkQualityConfiguration idleLatencyOnly]
+ -[NetworkQualityConfiguration idleLatencyProbeCount]
+ -[NetworkQualityConfiguration loadBearingConnectionTTL]
+ -[NetworkQualityConfiguration maxConcurrentForeignProbes]
+ -[NetworkQualityConfiguration maxConcurrentSelfProbes]
+ -[NetworkQualityConfiguration maxFailurePercentage]
+ -[NetworkQualityConfiguration maxRecoveryAttempts]
+ -[NetworkQualityConfiguration maxRequestTimeout]
+ -[NetworkQualityConfiguration recoveryBackoffSeconds]
+ -[NetworkQualityConfiguration setContinuousRunMode:]
+ -[NetworkQualityConfiguration setDelegateTrafficBundleIdentifier:]
+ -[NetworkQualityConfiguration setHeartbeatInterval:]
+ -[NetworkQualityConfiguration setIdleLatencyOnly:]
+ -[NetworkQualityConfiguration setIdleLatencyProbeCount:]
+ -[NetworkQualityConfiguration setLoadBearingConnectionTTL:]
+ -[NetworkQualityConfiguration setMaxConcurrentForeignProbes:]
+ -[NetworkQualityConfiguration setMaxConcurrentSelfProbes:]
+ -[NetworkQualityConfiguration setMaxFailurePercentage:]
+ -[NetworkQualityConfiguration setMaxRecoveryAttempts:]
+ -[NetworkQualityConfiguration setMaxRequestTimeout:]
+ -[NetworkQualityConfiguration setRecoveryBackoffSeconds:]
+ -[NetworkQualityExecutions completeNWActivity:withError:]
+ -[NetworkQualityExecutions createDefaultNSURLSessionConfiguration].cold.1
+ -[NetworkQualityExecutions isErrorActivityCompleting:]
+ -[NetworkQualityExecutions reportIdleLatencyProbe:]
+ -[NetworkQualityExecutions scheduleHeartbeat]
+ -[NetworkQualityExecutionsResult clearAllMeasurements]
+ -[NetworkQualityExecutionsResult mutableCopyWithZone:]
+ -[NetworkQualityHTTPServer activeConnectionCount]
+ -[NetworkQualityHTTPServer connectionDidEnd]
+ -[NetworkQualityHTTPServer connectionDidEnd].cold.1
+ -[NetworkQualityHTTPServer connectionDidStart]
+ -[NetworkQualityHTTPServer connectionDidStart].cold.1
+ -[NetworkQualityHTTPServer dealloc]
+ -[NetworkQualityHTTPServer setIdleExitHandler:timeout:]
+ -[NetworkQualityHTTPServer startIdleTimer]
+ -[NetworkQualityResult connectionTimeouts]
+ -[NetworkQualityResult dnsErrors]
+ -[NetworkQualityResult downlinkPhaseEnd]
+ -[NetworkQualityResult downlinkPhaseStart]
+ -[NetworkQualityResult errorDetails]
+ -[NetworkQualityResult httpErrors]
+ -[NetworkQualityResult networkErrors]
+ -[NetworkQualityResult recoveredErrors]
+ -[NetworkQualityResult setConnectionTimeouts:]
+ -[NetworkQualityResult setDnsErrors:]
+ -[NetworkQualityResult setDownlinkPhaseEnd:]
+ -[NetworkQualityResult setDownlinkPhaseStart:]
+ -[NetworkQualityResult setErrorDetails:]
+ -[NetworkQualityResult setHttpErrors:]
+ -[NetworkQualityResult setNetworkErrors:]
+ -[NetworkQualityResult setRecoveredErrors:]
+ -[NetworkQualityResult setTotalNetworkErrors:]
+ -[NetworkQualityResult setUplinkPhaseEnd:]
+ -[NetworkQualityResult setUplinkPhaseStart:]
+ -[NetworkQualityResult totalNetworkErrors]
+ -[NetworkQualityResult uplinkPhaseEnd]
+ -[NetworkQualityResult uplinkPhaseStart]
+ -[NetworkQualityServerConfiguration accessLogEnabled]
+ -[NetworkQualityServerConfiguration setAccessLogEnabled:]
+ -[SequentialIdleLatencyURLSessionDelegate URLSession:task:didCompleteWithError:]
+ -[SequentialIdleLatencyURLSessionDelegate URLSession:task:didCompleteWithError:].cold.1
+ -[SequentialIdleLatencyURLSessionDelegate URLSession:task:didFinishCollectingMetrics:]
+ -[SequentialIdleLatencyURLSessionDelegate executeNextProbe]
+ -[SequentialIdleLatencyURLSessionDelegate executeTaskWithRequest:completionHandler:]
+ -[SequentialIdleLatencyURLSessionDelegate initWithConfiguration:testName:queue:testEndpoint:resultsObject:resultsDelegate:tcpKey:tlsKey:reqrespKey:selfKey:]
+ -[ThroughputDelegate attemptRecovery:]
+ -[ThroughputDelegate captureDetailedError:context:recovered:]
+ -[ThroughputDelegate categorizeError:]
+ -[ThroughputDelegate categoryString:]
+ -[ThroughputDelegate checkAndReplaceExpiredSessions]
+ -[ThroughputDelegate checkForNetworkOutage]
+ -[ThroughputDelegate clearErrorArrays]
+ -[ThroughputDelegate connectionErrors]
+ -[ThroughputDelegate dnsErrors]
+ -[ThroughputDelegate enrichErrorWithURL:url:]
+ -[ThroughputDelegate errorDetails]
+ -[ThroughputDelegate handleNetworkError:]
+ -[ThroughputDelegate httpErrors]
+ -[ThroughputDelegate incrementErrorCount:]
+ -[ThroughputDelegate networkErrors]
+ -[ThroughputDelegate populateErrorCounts]
+ -[ThroughputDelegate recoverFromNetworkOutage]
+ -[ThroughputDelegate recoveredErrors]
+ -[ThroughputDelegate streamCount]
+ -[WorkingLatencyURLSessionDelegate cancelWithCompletionHandler:]
+ -[WorkingLatencyURLSessionDelegate checkForResponsivenessOutage]
+ -[WorkingLatencyURLSessionDelegate recoverFromResponsivenessOutage]
+ -[WorkingLatencyURLSessionDelegate resetMeasurementState]
+ -[WorkingLatencyURLSessionDelegate startResponsivenessOutageMonitoring]
+ GCC_except_table11
+ GCC_except_table12
+ GCC_except_table17
+ GCC_except_table18
+ GCC_except_table2
+ GCC_except_table27
+ GCC_except_table3
+ GCC_except_table33
+ GCC_except_table4
+ GCC_except_table41
+ GCC_except_table42
+ GCC_except_table44
+ GCC_except_table45
+ GCC_except_table47
+ GCC_except_table6
+ GCC_except_table65
+ GCC_except_table76
+ OBJC_IVAR_$_BodyWriter._completionHandler
+ OBJC_IVAR_$_BodyWriter._totalBytesSent
+ OBJC_IVAR_$_LatencyURLSessionDelegate._connectionErrors
+ OBJC_IVAR_$_LatencyURLSessionDelegate._dnsErrors
+ OBJC_IVAR_$_LatencyURLSessionDelegate._errorDetailsArray
+ OBJC_IVAR_$_LatencyURLSessionDelegate._failedRequests
+ OBJC_IVAR_$_LatencyURLSessionDelegate._httpErrors
+ OBJC_IVAR_$_LatencyURLSessionDelegate._maxFailuresAllowed
+ OBJC_IVAR_$_LatencyURLSessionDelegate._networkErrorsArray
+ OBJC_IVAR_$_LatencyURLSessionDelegate._otherErrors
+ OBJC_IVAR_$_LatencyURLSessionDelegate._probesCompleted
+ OBJC_IVAR_$_LatencyURLSessionDelegate._recoveredErrors
+ OBJC_IVAR_$_LatencyURLSessionDelegate._recoveryAttempts
+ OBJC_IVAR_$_LatencyURLSessionDelegate._sslErrors
+ OBJC_IVAR_$_LatencyURLSessionDelegate._tasksWithHttpErrors
+ OBJC_IVAR_$_LatencyURLSessionDelegate._totalProbes
+ OBJC_IVAR_$_LatencyURLSessionDelegate._totalRequests
+ OBJC_IVAR_$_NetworkQualityConfiguration._continuousRunMode
+ OBJC_IVAR_$_NetworkQualityConfiguration._delegateTrafficBundleIdentifier
+ OBJC_IVAR_$_NetworkQualityConfiguration._heartbeatInterval
+ OBJC_IVAR_$_NetworkQualityConfiguration._idleLatencyOnly
+ OBJC_IVAR_$_NetworkQualityConfiguration._idleLatencyProbeCount
+ OBJC_IVAR_$_NetworkQualityConfiguration._loadBearingConnectionTTL
+ OBJC_IVAR_$_NetworkQualityConfiguration._maxConcurrentForeignProbes
+ OBJC_IVAR_$_NetworkQualityConfiguration._maxConcurrentSelfProbes
+ OBJC_IVAR_$_NetworkQualityConfiguration._maxFailurePercentage
+ OBJC_IVAR_$_NetworkQualityConfiguration._maxRecoveryAttempts
+ OBJC_IVAR_$_NetworkQualityConfiguration._maxRequestTimeout
+ OBJC_IVAR_$_NetworkQualityConfiguration._recoveryBackoffSeconds
+ OBJC_IVAR_$_NetworkQualityExecutions._cumulativeConnectionErrors
+ OBJC_IVAR_$_NetworkQualityExecutions._cumulativeDnsErrors
+ OBJC_IVAR_$_NetworkQualityExecutions._cumulativeErrorDetails
+ OBJC_IVAR_$_NetworkQualityExecutions._cumulativeHttpErrors
+ OBJC_IVAR_$_NetworkQualityExecutions._cumulativeNetworkErrors
+ OBJC_IVAR_$_NetworkQualityExecutions._cumulativeRecoveredErrors
+ OBJC_IVAR_$_NetworkQualityExecutions._cumulativeTotalErrors
+ OBJC_IVAR_$_NetworkQualityExecutions._heartbeatScheduled
+ OBJC_IVAR_$_NetworkQualityHTTPServer._activeConnections
+ OBJC_IVAR_$_NetworkQualityHTTPServer._idleExitHandler
+ OBJC_IVAR_$_NetworkQualityHTTPServer._idleTimeout
+ OBJC_IVAR_$_NetworkQualityHTTPServer._idleTimer
+ OBJC_IVAR_$_NetworkQualityHTTPServer.accessLogEnabled
+ OBJC_IVAR_$_NetworkQualityResult._connectionTimeouts
+ OBJC_IVAR_$_NetworkQualityResult._dnsErrors
+ OBJC_IVAR_$_NetworkQualityResult._downlinkPhaseEnd
+ OBJC_IVAR_$_NetworkQualityResult._downlinkPhaseStart
+ OBJC_IVAR_$_NetworkQualityResult._errorDetails
+ OBJC_IVAR_$_NetworkQualityResult._httpErrors
+ OBJC_IVAR_$_NetworkQualityResult._networkErrors
+ OBJC_IVAR_$_NetworkQualityResult._recoveredErrors
+ OBJC_IVAR_$_NetworkQualityResult._totalNetworkErrors
+ OBJC_IVAR_$_NetworkQualityResult._uplinkPhaseEnd
+ OBJC_IVAR_$_NetworkQualityResult._uplinkPhaseStart
+ OBJC_IVAR_$_NetworkQualityServerConfiguration._accessLogEnabled
+ OBJC_IVAR_$_SequentialIdleLatencyURLSessionDelegate._currentProbeIndex
+ OBJC_IVAR_$_SequentialIdleLatencyURLSessionDelegate._totalProbes
+ OBJC_IVAR_$_ThroughputDelegate._connectionErrors
+ OBJC_IVAR_$_ThroughputDelegate._dnsErrors
+ OBJC_IVAR_$_ThroughputDelegate._errorDetailsArray
+ OBJC_IVAR_$_ThroughputDelegate._httpErrors
+ OBJC_IVAR_$_ThroughputDelegate._lastThroughputMeasurement
+ OBJC_IVAR_$_ThroughputDelegate._networkErrorsArray
+ OBJC_IVAR_$_ThroughputDelegate._networkOutageDetected
+ OBJC_IVAR_$_ThroughputDelegate._otherErrors
+ OBJC_IVAR_$_ThroughputDelegate._outageDetectionTimer
+ OBJC_IVAR_$_ThroughputDelegate._recoveredErrors
+ OBJC_IVAR_$_ThroughputDelegate._recoveryAttempts
+ OBJC_IVAR_$_ThroughputDelegate._sessionCreationTimes
+ OBJC_IVAR_$_ThroughputDelegate._sslErrors
+ OBJC_IVAR_$_ThroughputDelegate._taskToSessionMap
+ OBJC_IVAR_$_ThroughputDelegate._tasksWithHttpErrors
+ OBJC_IVAR_$_ThroughputDelegate._ttlCheckTimer
+ OBJC_IVAR_$_WorkingLatencyURLSessionDelegate._lastProbeDataReceived
+ OBJC_IVAR_$_WorkingLatencyURLSessionDelegate._responsivenessOutageDetected
+ OBJC_IVAR_$_WorkingLatencyURLSessionDelegate._responsivenessOutageTimer
+ _NSRunLoopCommonModes
+ _OBJC_CLASS_$_NSMapTable
+ _OBJC_CLASS_$_NSMutableSet
+ _OBJC_CLASS_$_NSRunLoop
+ _OBJC_CLASS_$_NSTimer
+ _OBJC_CLASS_$_SequentialIdleLatencyURLSessionDelegate
+ _OBJC_METACLASS_$_SequentialIdleLatencyURLSessionDelegate
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ __107-[LatencyURLSessionDelegate collectIdleLatencyMetricsFromTransactionMetrics:atMetricIndex:fromFullMetrics:]_block_invoke.89
+ __31-[NetworkQualityExecutions run]_block_invoke.107
+ __31-[NetworkQualityExecutions run]_block_invoke.107.cold.1
+ __31-[NetworkQualityExecutions run]_block_invoke.108
+ __31-[NetworkQualityExecutions run]_block_invoke.121
+ __31-[NetworkQualityExecutions run]_block_invoke.121.cold.1
+ __31-[NetworkQualityExecutions run]_block_invoke.122
+ __31-[NetworkQualityExecutions run]_block_invoke.93
+ __31-[NetworkQualityExecutions run]_block_invoke.93.cold.1
+ __31-[NetworkQualityExecutions run]_block_invoke.94
+ __33-[NetworkQualityExecutions drain]_block_invoke.59
+ __33-[NetworkQualityExecutions drain]_block_invoke.59.cold.1
+ __33-[NetworkQualityExecutions drain]_block_invoke.65
+ __33-[NetworkQualityExecutions drain]_block_invoke.65.cold.1
+ __33-[NetworkQualityExecutions drain]_block_invoke.66
+ __33-[NetworkQualityExecutions drain]_block_invoke.66.cold.1
+ __34-[NetworkQualityHTTPServer start:]_block_invoke.24
+ __34-[NetworkQualityHTTPServer start:]_block_invoke.31
+ __40-[NetworkQualityHTTPServer receiveLoop:]_block_invoke.44
+ __40-[NetworkQualityHTTPServer receiveLoop:]_block_invoke.75
+ __40-[NetworkQualityHTTPServer receiveLoop:]_block_invoke.80
+ __52-[NetworkQualityHTTPServer HTTP2ParametersForServer]_block_invoke.5
+ __53-[NetworkQualityExecutions runWithCompletionHandler:]_block_invoke.125
+ __53-[NetworkQualityExecutions runWithCompletionHandler:]_block_invoke.144
+ __53-[NetworkQualityExecutions runWithCompletionHandler:]_block_invoke.144.cold.1
+ __55-[WorkingLatencyURLSessionDelegate scheduleNewTaskSelf]_block_invoke.354
+ __56-[NetworkQualityExecutions execDLWithCompletionHandler:]_block_invoke.191
+ __56-[NetworkQualityExecutions execDLWithCompletionHandler:]_block_invoke.191.cold.1
+ __56-[NetworkQualityExecutions execULWithCompletionHandler:]_block_invoke.199
+ __56-[NetworkQualityExecutions execULWithCompletionHandler:]_block_invoke.199.cold.1
+ __58-[WorkingLatencyURLSessionDelegate scheduleNewTaskForeign]_block_invoke.355
+ __62-[NetworkQualityExecutions execParallelWithCompletionHandler:]_block_invoke.206
+ __62-[NetworkQualityExecutions execParallelWithCompletionHandler:]_block_invoke.206.cold.1
+ __62-[NetworkQualityExecutions execParallelWithCompletionHandler:]_block_invoke.207
+ __62-[NetworkQualityExecutions execParallelWithCompletionHandler:]_block_invoke.208
+ __62-[NetworkQualityExecutions execParallelWithCompletionHandler:]_block_invoke.208.cold.1
+ __OBJC_$_INSTANCE_METHODS_SequentialIdleLatencyURLSessionDelegate
+ __OBJC_$_INSTANCE_VARIABLES_SequentialIdleLatencyURLSessionDelegate
+ __OBJC_$_PROP_LIST_NetworkQualityHTTPServer
+ __OBJC_CLASS_RO_$_SequentialIdleLatencyURLSessionDelegate
+ __OBJC_METACLASS_RO_$_SequentialIdleLatencyURLSessionDelegate
+ ___107-[LatencyURLSessionDelegate collectIdleLatencyMetricsFromTransactionMetrics:atMetricIndex:fromFullMetrics:]_block_invoke
+ ___41-[ThroughputDelegate handleNetworkError:]_block_invoke
+ ___42-[NetworkQualityHTTPServer startIdleTimer]_block_invoke
+ ___45-[NetworkQualityExecutions scheduleHeartbeat]_block_invoke
+ ___48-[LatencyURLSessionDelegate handleNetworkError:]_block_invoke
+ ___50-[ThroughputDelegate addNewThroughputMeasurement:]_block_invoke
+ ___54-[NetworkQualityAssessment idleLatencyProbeCompleted:]_block_invoke
+ ___55-[WorkingLatencyURLSessionDelegate scheduleNewTaskSelf]_block_invoke_2
+ ___59-[ThroughputDelegate URLSession:task:didCompleteWithError:]_block_invoke
+ ___71-[WorkingLatencyURLSessionDelegate startResponsivenessOutageMonitoring]_block_invoke
+ ___81-[ThroughputDelegate executeTaskWithRequest:saturationHandler:completionHandler:]_block_invoke
+ ___86-[SequentialIdleLatencyURLSessionDelegate URLSession:task:didFinishCollectingMetrics:]_block_invoke
+ ___block_descriptor_40_e8_32s_e54_B28?0"NSObject<OS_nw_protocol_definition>"8i16i20B24l
+ ___block_descriptor_48_e8_32s40s_e34_v20?0i8"NSObject<OS_nw_error>"12l
+ ___block_descriptor_48_e8_32s_e5_v8?0l
+ ___block_descriptor_52_e8_32r_e8_v16?0Q8l
+ ___kCFBooleanTrue
+ ___stdoutp
+ __dispatch_main_q
+ __dispatch_source_type_timer
+ _dispatch_resume
+ _dispatch_source_cancel
+ _dispatch_source_create
+ _dispatch_source_set_event_handler
+ _dispatch_source_set_timer
+ _fflush
+ _objc_msgSend$_sourceApplicationBundleIdentifier
+ _objc_msgSend$accessLogEnabled
+ _objc_msgSend$addTimer:forMode:
+ _objc_msgSend$attemptRecovery:
+ _objc_msgSend$calculateMaxFailuresAllowed
+ _objc_msgSend$callCompletionHandlerWithBytesSent:
+ _objc_msgSend$captureDetailedError:context:recovered:
+ _objc_msgSend$categorizeError:
+ _objc_msgSend$categoryString:
+ _objc_msgSend$checkAndReplaceExpiredSessions
+ _objc_msgSend$checkForNetworkOutage
+ _objc_msgSend$clearAllMeasurements
+ _objc_msgSend$clearErrorArrays
+ _objc_msgSend$collectIdleLatencyMetricsFromTransactionMetrics:atMetricIndex:fromFullMetrics:
+ _objc_msgSend$completeNWActivity:withError:
+ _objc_msgSend$completionHandler
+ _objc_msgSend$connectionDidEnd
+ _objc_msgSend$connectionDidStart
+ _objc_msgSend$connectionErrors
+ _objc_msgSend$connectionTimeouts
+ _objc_msgSend$containsObject:
+ _objc_msgSend$continuousRunMode
+ _objc_msgSend$decodeDoubleForKey:
+ _objc_msgSend$delegateTrafficBundleIdentifier
+ _objc_msgSend$dnsErrors
+ _objc_msgSend$downlinkPhaseEnd
+ _objc_msgSend$downlinkPhaseStart
+ _objc_msgSend$encodeDouble:forKey:
+ _objc_msgSend$enrichErrorWithURL:url:
+ _objc_msgSend$errorDetails
+ _objc_msgSend$executeNextProbe
+ _objc_msgSend$handleNetworkError:
+ _objc_msgSend$heartbeatInterval
+ _objc_msgSend$httpErrors
+ _objc_msgSend$idleLatencyOnly
+ _objc_msgSend$idleLatencyProbeCompleted:
+ _objc_msgSend$idleLatencyProbeCount
+ _objc_msgSend$incrementErrorCount:
+ _objc_msgSend$invalidate
+ _objc_msgSend$isErrorActivityCompleting:
+ _objc_msgSend$loadBearingConnectionTTL
+ _objc_msgSend$mainRunLoop
+ _objc_msgSend$maxConcurrentForeignProbes
+ _objc_msgSend$maxConcurrentSelfProbes
+ _objc_msgSend$maxFailurePercentage
+ _objc_msgSend$maxRecoveryAttempts
+ _objc_msgSend$maxRequestTimeout
+ _objc_msgSend$networkErrors
+ _objc_msgSend$numberWithUnsignedInteger:
+ _objc_msgSend$populateErrorCounts
+ _objc_msgSend$recoverFromNetworkOutage
+ _objc_msgSend$recoverFromResponsivenessOutage
+ _objc_msgSend$recoveredErrors
+ _objc_msgSend$recoveryBackoffSeconds
+ _objc_msgSend$remoteAddress
+ _objc_msgSend$removeAllObjects
+ _objc_msgSend$removeObjectForKey:
+ _objc_msgSend$replaceObjectAtIndex:withObject:
+ _objc_msgSend$reportIdleLatencyProbe:
+ _objc_msgSend$resetMeasurementState
+ _objc_msgSend$scheduleHeartbeat
+ _objc_msgSend$scheduledTimerWithTimeInterval:target:selector:userInfo:repeats:
+ _objc_msgSend$setCompletionHandler:
+ _objc_msgSend$setConnectionTimeouts:
+ _objc_msgSend$setContinuousRunMode:
+ _objc_msgSend$setDelegateTrafficBundleIdentifier:
+ _objc_msgSend$setDnsErrors:
+ _objc_msgSend$setDownlinkPhaseEnd:
+ _objc_msgSend$setDownlinkPhaseStart:
+ _objc_msgSend$setErrorDetails:
+ _objc_msgSend$setHeartbeatInterval:
+ _objc_msgSend$setHttpErrors:
+ _objc_msgSend$setIdleLatencyOnly:
+ _objc_msgSend$setIdleLatencyProbeCount:
+ _objc_msgSend$setLoadBearingConnectionTTL:
+ _objc_msgSend$setMaxConcurrentForeignProbes:
+ _objc_msgSend$setMaxConcurrentSelfProbes:
+ _objc_msgSend$setMaxFailurePercentage:
+ _objc_msgSend$setMaxRecoveryAttempts:
+ _objc_msgSend$setMaxRequestTimeout:
+ _objc_msgSend$setNetworkErrors:
+ _objc_msgSend$setRecoveredErrors:
+ _objc_msgSend$setRecoveryBackoffSeconds:
+ _objc_msgSend$setTotalNetworkErrors:
+ _objc_msgSend$setUplinkPhaseEnd:
+ _objc_msgSend$setUplinkPhaseStart:
+ _objc_msgSend$set_sourceApplicationBundleIdentifier:
+ _objc_msgSend$startIdleTimer
+ _objc_msgSend$startResponsivenessOutageMonitoring
+ _objc_msgSend$streamCount
+ _objc_msgSend$strongToStrongObjectsMapTable
+ _objc_msgSend$totalNetworkErrors
+ _objc_msgSend$uplinkPhaseEnd
+ _objc_msgSend$uplinkPhaseStart
+ _objc_msgSend$userInfo
+ _objc_opt_respondsToSelector
+ _printf
- GCC_except_table0
- GCC_except_table26
- GCC_except_table40
- GCC_except_table46
- GCC_except_table58
- __31-[NetworkQualityExecutions run]_block_invoke.112
- __31-[NetworkQualityExecutions run]_block_invoke.112.cold.1
- __31-[NetworkQualityExecutions run]_block_invoke.113
- __31-[NetworkQualityExecutions run]_block_invoke.84
- __31-[NetworkQualityExecutions run]_block_invoke.84.cold.1
- __31-[NetworkQualityExecutions run]_block_invoke.85
- __31-[NetworkQualityExecutions run]_block_invoke.98
- __31-[NetworkQualityExecutions run]_block_invoke.98.cold.1
- __31-[NetworkQualityExecutions run]_block_invoke.99
- __33-[NetworkQualityExecutions drain]_block_invoke.51
- __33-[NetworkQualityExecutions drain]_block_invoke.51.cold.1
- __33-[NetworkQualityExecutions drain]_block_invoke.57
- __33-[NetworkQualityExecutions drain]_block_invoke.57.cold.1
- __33-[NetworkQualityExecutions drain]_block_invoke.58
- __33-[NetworkQualityExecutions drain]_block_invoke.58.cold.1
- __34-[NetworkQualityHTTPServer start:]_block_invoke.22
- __34-[NetworkQualityHTTPServer start:]_block_invoke.29
- __40-[NetworkQualityHTTPServer receiveLoop:]_block_invoke.40
- __40-[NetworkQualityHTTPServer receiveLoop:]_block_invoke.68
- __52-[NetworkQualityHTTPServer HTTP2ParametersForServer]_block_invoke.3
- __53-[NetworkQualityExecutions runWithCompletionHandler:]_block_invoke.116
- __53-[NetworkQualityExecutions runWithCompletionHandler:]_block_invoke.135
- __53-[NetworkQualityExecutions runWithCompletionHandler:]_block_invoke.135.cold.1
- __55-[WorkingLatencyURLSessionDelegate scheduleNewTaskSelf]_block_invoke.238
- __56-[NetworkQualityExecutions execDLWithCompletionHandler:]_block_invoke.183
- __56-[NetworkQualityExecutions execDLWithCompletionHandler:]_block_invoke.183.cold.1
- __56-[NetworkQualityExecutions execULWithCompletionHandler:]_block_invoke.191
- __56-[NetworkQualityExecutions execULWithCompletionHandler:]_block_invoke.191.cold.1
- __58-[WorkingLatencyURLSessionDelegate scheduleNewTaskForeign]_block_invoke.239
- __62-[NetworkQualityExecutions execParallelWithCompletionHandler:]_block_invoke.198
- __62-[NetworkQualityExecutions execParallelWithCompletionHandler:]_block_invoke.198.cold.1
- __62-[NetworkQualityExecutions execParallelWithCompletionHandler:]_block_invoke.199
- __62-[NetworkQualityExecutions execParallelWithCompletionHandler:]_block_invoke.200
- __62-[NetworkQualityExecutions execParallelWithCompletionHandler:]_block_invoke.200.cold.1
- __76-[IdleLatencyURLSessionDelegate URLSession:task:didFinishCollectingMetrics:]_block_invoke.177
- ___76-[IdleLatencyURLSessionDelegate URLSession:task:didFinishCollectingMetrics:]_block_invoke
- _objc_retainAutoreleaseReturnValue

```

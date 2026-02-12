## Transparency

> `/System/Library/PrivateFrameworks/Transparency.framework/Versions/A/Transparency`

```diff

-1547.40.20.0.0
-  __TEXT.__text: 0x4fe54
+1547.60.20.0.0
+  __TEXT.__text: 0x513b8
   __TEXT.__auth_stubs: 0xc20
-  __TEXT.__objc_methlist: 0x41c4
-  __TEXT.__cstring: 0x275e
-  __TEXT.__const: 0x12b8
+  __TEXT.__objc_methlist: 0x446c
+  __TEXT.__cstring: 0x280e
+  __TEXT.__const: 0x12c0
   __TEXT.__gcc_except_tab: 0x51c
-  __TEXT.__oslogstring: 0x1b91
+  __TEXT.__oslogstring: 0x1bbd
   __TEXT.__swift5_typeref: 0x390
   __TEXT.__constg_swiftt: 0x2f0
-  __TEXT.__swift5_reflstr: 0x485
-  __TEXT.__swift5_fieldmd: 0x4e0
+  __TEXT.__swift5_reflstr: 0x4e9
+  __TEXT.__swift5_fieldmd: 0x504
   __TEXT.__swift5_proto: 0x10c
   __TEXT.__swift5_types: 0x4c
   __TEXT.__swift5_assocty: 0x78
   __TEXT.__swift5_builtin: 0x14
-  __TEXT.__unwind_info: 0x1958
+  __TEXT.__unwind_info: 0x19a8
   __TEXT.__eh_frame: 0x4d0
-  __TEXT.__objc_classname: 0x6e4
-  __TEXT.__objc_methname: 0x7260
-  __TEXT.__objc_methtype: 0x1e3c
-  __TEXT.__objc_stubs: 0x5700
-  __DATA_CONST.__got: 0x3e0
+  __TEXT.__objc_classname: 0x724
+  __TEXT.__objc_methname: 0x75f8
+  __TEXT.__objc_methtype: 0x1f31
+  __TEXT.__objc_stubs: 0x5a00
+  __DATA_CONST.__got: 0x3f0
   __DATA_CONST.__const: 0x6c8
-  __DATA_CONST.__objc_classlist: 0x1f8
+  __DATA_CONST.__objc_classlist: 0x210
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x88
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1d10
+  __DATA_CONST.__objc_selrefs: 0x1e08
   __DATA_CONST.__objc_protorefs: 0x38
-  __DATA_CONST.__objc_superrefs: 0x168
+  __DATA_CONST.__objc_superrefs: 0x180
   __AUTH_CONST.__auth_got: 0x620
   __AUTH_CONST.__auth_ptr: 0x1c0
-  __AUTH_CONST.__const: 0x3810
-  __AUTH_CONST.__cfstring: 0x3780
-  __AUTH_CONST.__objc_const: 0x7020
+  __AUTH_CONST.__const: 0x3880
+  __AUTH_CONST.__cfstring: 0x38e0
+  __AUTH_CONST.__objc_const: 0x75a8
   __AUTH_CONST.__objc_intobj: 0x1b0
-  __AUTH.__objc_data: 0x218
+  __AUTH.__objc_data: 0x308
   __AUTH.__data: 0x120
-  __DATA.__objc_ivar: 0x364
+  __DATA.__objc_ivar: 0x3a0
   __DATA.__data: 0x8f8
   __DATA.__bss: 0x1a80
   __DATA_DIRTY.__objc_data: 0x12b8

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
-  UUID: 45BC5D32-275B-3F10-9C03-FC8474DAADDE
-  Functions: 2474
-  Symbols:   4592
+  UUID: 3A0756C9-6039-3FB2-9E46-82645616A2B9
+  Functions: 2529
+  Symbols:   4721
   CStrings:  0
 
Symbols:
+ +[KTIDSDataURI supportsSecureCoding]
+ +[KTQueryOptions supportsSecureCoding]
+ +[KTVerificationInfo decodeKTOptsData:]
+ +[KTVerifierResultQueryPerformance supportsSecureCoding]
+ -[KTIDSData idsServerHint]
+ -[KTIDSData ktOptIn]
+ -[KTIDSData ktOpts]
+ -[KTIDSData setIdsServerHint:]
+ -[KTIDSData setKtOptIn:]
+ -[KTIDSData setKtOpts:]
+ -[KTIDSDataURI .cxx_destruct]
+ -[KTIDSDataURI description]
+ -[KTIDSDataURI encodeWithCoder:]
+ -[KTIDSDataURI idsData]
+ -[KTIDSDataURI initWithCoder:]
+ -[KTIDSDataURI initWithIDSData:ktResponse:]
+ -[KTIDSDataURI ktResponse]
+ -[KTIDSDataURI setIdsData:]
+ -[KTIDSDataURI setKtResponse:]
+ -[KTNetworkResponse error]
+ -[KTNetworkResponse initWithUUID:]
+ -[KTNetworkResponse init]
+ -[KTNetworkResponse queryTime]
+ -[KTNetworkResponse requestUUID]
+ -[KTNetworkResponse setError:]
+ -[KTNetworkResponse setQueryTime:]
+ -[KTNetworkResponse setRequestUUID:]
+ -[KTNetworkResponse setType:]
+ -[KTNetworkResponse setUri:]
+ -[KTNetworkResponse type]
+ -[KTNetworkResponse uri]
+ -[KTQueryOptions description]
+ -[KTQueryOptions encodeWithCoder:]
+ -[KTQueryOptions flags]
+ -[KTQueryOptions initWithCoder:]
+ -[KTQueryOptions setFlags:]
+ -[KTQueryOptions setTimeout:]
+ -[KTQueryOptions timeout]
+ -[KTVerificationInfo ktOptsData]
+ -[KTVerificationInfo ktOpts]
+ -[KTVerificationInfo setKtOpts:]
+ -[KTVerifierResult queryPerformance]
+ -[KTVerifierResult setQueryPerformance:]
+ -[KTVerifierResultQueryPerformance encodeWithCoder:]
+ -[KTVerifierResultQueryPerformance initWithCoder:]
+ -[KTVerifierResultQueryPerformance networkQueryTimeInterval]
+ -[KTVerifierResultQueryPerformance setNetworkQueryTimeInterval:]
+ -[TransparencyAnalytics logRockwellFailureForEventNamed:withAttributes:]
+ -[TransparencyDaemon ktQuery:application:queryOptions:trace:complete:]
+ -[TransparencyDaemon validateURIs:queryOptions:complete:]
+ -[TransparencySFAnalytics logRockwellFailureForEventNamed:withAttributes:]
+ GCC_except_table156
+ GCC_except_table195
+ GCC_except_table234
+ GCC_except_table47
+ GCC_except_table49
+ GCC_except_table50
+ OBJC_IVAR_$_KTIDSData._idsServerHint
+ OBJC_IVAR_$_KTIDSData._ktOptIn
+ OBJC_IVAR_$_KTIDSData._ktOpts
+ OBJC_IVAR_$_KTIDSDataURI._idsData
+ OBJC_IVAR_$_KTIDSDataURI._ktResponse
+ OBJC_IVAR_$_KTNetworkResponse._error
+ OBJC_IVAR_$_KTNetworkResponse._queryTime
+ OBJC_IVAR_$_KTNetworkResponse._requestUUID
+ OBJC_IVAR_$_KTNetworkResponse._type
+ OBJC_IVAR_$_KTNetworkResponse._uri
+ OBJC_IVAR_$_KTQueryOptions._flags
+ OBJC_IVAR_$_KTQueryOptions._timeout
+ OBJC_IVAR_$_KTVerificationInfo._ktOpts
+ OBJC_IVAR_$_KTVerifierResult._queryPerformance
+ OBJC_IVAR_$_KTVerifierResultQueryPerformance._networkQueryTimeInterval
+ _OBJC_CLASS_$_KTIDSDataURI
+ _OBJC_CLASS_$_KTQueryOptions
+ _OBJC_CLASS_$_KTVerifierResultQueryPerformance
+ _OBJC_METACLASS_$_KTIDSDataURI
+ _OBJC_METACLASS_$_KTQueryOptions
+ _OBJC_METACLASS_$_KTVerifierResultQueryPerformance
+ __125-[TransparencyDaemon replaySelfValidate:application:pcsAccountKey:queryRequest:queryResponse:responseTime:completionHandler:]_block_invoke.547
+ __40-[TransparencyDaemon getAllOptInStates:]_block_invoke.625
+ __40-[TransparencyDaemon ktRepair:complete:]_block_invoke.698
+ __44-[TransparencyDaemon configurationBagFetch:]_block_invoke.467
+ __44-[TransparencyDaemon setOSVersion:complete:]_block_invoke.645
+ __44-[TransparencyDaemon setOSVersion:complete:]_block_invoke.648
+ __44-[TransparencyDaemon transparencyFetchIDMS:]_block_invoke.513
+ __44-[TransparencyDaemon transparencyFetchSelf:]_block_invoke.519
+ __44-[TransparencyDaemon transparencyIDSRepair:]_block_invoke.473
+ __44-[TransparencyDaemon transparencyIDSRepair:]_block_invoke_2.474
+ __45-[TransparencyDaemon getOptInState:complete:]_block_invoke.616
+ __45-[TransparencyDaemon maybeUpdateMonitorState]_block_invoke.527
+ __45-[TransparencyDaemon maybeUpdateMonitorState]_block_invoke.527.cold.1
+ __45-[TransparencyDaemon maybeUpdateMonitorState]_block_invoke_2.530
+ __46-[TransparencyDaemon transparencySysDiagnose:]_block_invoke.477
+ __47-[TransparencyDaemon transparencyCloudDevices:]_block_invoke.595
+ __47-[TransparencyDaemon transparencyValidateSelf:]_block_invoke.516
+ __48-[TransparencyDaemon clearEligibilityOverrides:]_block_invoke.656
+ __49-[TransparencyAnalytics logSuccessForEventNamed:]_block_invoke.116
+ __49-[TransparencyDaemon reportEligibility:complete:]_block_invoke.659
+ __49-[TransparencyDaemon transparencyCheckIDSHealth:]_block_invoke.576
+ __49-[TransparencyDaemon transparencyCheckIDSHealth:]_block_invoke.580
+ __49-[TransparencyDaemon transparencyIDMSDeviceList:]_block_invoke.535
+ __49-[TransparencyDaemon transparencyIDMSDeviceList:]_block_invoke.539
+ __49-[TransparencyDaemon transparencyIDMSDeviceList:]_block_invoke.539.cold.1
+ __49-[TransparencyDaemon transparencyIDMSDeviceList:]_block_invoke_2.542
+ __50-[TransparencyDaemon transparencyFetchPublicKeys:]_block_invoke.550
+ __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.481
+ __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.483
+ __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.487
+ __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.487.cold.1
+ __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.491
+ __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.503
+ __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke_2.488
+ __52-[TransparencyDaemon performAndWaitForSelfValidate:]_block_invoke.522
+ __55-[TransparencyDaemon updateIDSRecommendation:complete:]_block_invoke.642
+ __57-[TransparencyDaemon transparencyDumpKTRegistrationData:]_block_invoke.586
+ __57-[TransparencyDaemon transparencyTriggerIDSRegistration:]_block_invoke.553
+ __57-[TransparencyDaemon validateURIs:queryOptions:complete:]_block_invoke.705
+ __57-[TransparencyDaemon validateURIs:queryOptions:complete:]_block_invoke.cold.1
+ __58-[TransparencyDaemon getAggregateResult:element:complete:]_block_invoke.662
+ __58-[TransparencyDaemon getOptInForURI:application:complete:]_block_invoke.619
+ __58-[TransparencyDaemon networkKTQuery:application:complete:]_block_invoke.676
+ __58-[TransparencyDaemon networkKTQuery:application:complete:]_block_invoke.680
+ __58-[TransparencyDaemon transparencyClearKTRegistrationData:]_block_invoke.592
+ __59-[TransparencyDaemon clearTapToRadarNotification:complete:]_block_invoke.570
+ __59-[TransparencyDaemon getOptInStateForApplication:complete:]_block_invoke.628
+ __59-[TransparencyDaemon transparencyGetKTSignatures:complete:]_block_invoke.589
+ __60-[TransparencyDaemon changeOptInState:application:complete:]_block_invoke.613
+ __60-[TransparencyDaemon transparencyTriggerOperation:complete:]_block_invoke.608
+ __61-[TransparencyDaemon transparencyCheckKTAccountKey:complete:]_block_invoke.556
+ __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke.559
+ __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke.559.cold.1
+ __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke.564
+ __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke.564.cold.1
+ __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke_2.560
+ __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke_2.565
+ __62-[TransparencyAnalytics logResultForEvent:hardFailure:result:]_block_invoke.140
+ __63-[TransparencyDaemon setOverrideTimeBetweenReports:completion:]_block_invoke.653
+ __63-[TransparencyDaemon successInfoForElement:samples:completion:]_block_invoke.673
+ __63-[TransparencyDaemon transparencyPerformRegistrationSignature:]_block_invoke.583
+ __63-[TransparencyDaemon triggerReportAndMaybeOptInWithCompletion:]_block_invoke.670
+ __65-[TransparencyDaemon clearOptInStateForURI:application:complete:]_block_invoke.631
+ __68-[TransparencyAnalytics logHardFailureForEventNamed:withAttributes:]_block_invoke.124
+ __69-[TransparencyDaemon transparencyCloudDeviceAdd:clientData:complete:]_block_invoke.634
+ __70-[TransparencyDaemon ktQuery:application:queryOptions:trace:complete:]_block_invoke.692
+ __70-[TransparencyDaemon ktQuery:application:queryOptions:trace:complete:]_block_invoke.cold.1
+ __72-[TransparencyDaemon networkKTQuery:application:trace:timeout:complete:]_block_invoke.689
+ __72-[TransparencyDaemon transparencyCloudDeviceRemove:clientData:complete:]_block_invoke.637
+ __73-[TransparencyDaemon insertResultForElement:samplesAgo:success:complete:]_block_invoke.667
+ __74-[TransparencyDaemon validateIDSData:ktQueryData:ktResponseData:complete:]_block_invoke.702
+ __76-[TransparencyDaemon networkKTQuery:application:traceUUID:timeout:complete:]_block_invoke.683
+ __76-[TransparencyDaemon networkKTQuery:application:traceUUID:timeout:complete:]_block_invoke.686
+ __77-[TransparencyAnalytics logResultForEvent:hardFailure:result:withAttributes:]_block_invoke.145
+ __77-[TransparencyDaemon setOptInForURI:application:state:smtTimestamp:complete:]_block_invoke.622
+ __81-[TransparencyDaemon validateSelfForThisDeviceForApplication:pushToken:complete:]_block_invoke.695
+ __OBJC_$_CLASS_METHODS_KTIDSDataURI
+ __OBJC_$_CLASS_METHODS_KTQueryOptions
+ __OBJC_$_CLASS_METHODS_KTVerifierResultQueryPerformance
+ __OBJC_$_CLASS_PROP_LIST_KTIDSDataURI
+ __OBJC_$_CLASS_PROP_LIST_KTQueryOptions
+ __OBJC_$_CLASS_PROP_LIST_KTVerifierResultQueryPerformance
+ __OBJC_$_INSTANCE_METHODS_KTIDSDataURI
+ __OBJC_$_INSTANCE_METHODS_KTQueryOptions
+ __OBJC_$_INSTANCE_METHODS_KTVerifierResultQueryPerformance
+ __OBJC_$_INSTANCE_VARIABLES_KTIDSDataURI
+ __OBJC_$_INSTANCE_VARIABLES_KTQueryOptions
+ __OBJC_$_INSTANCE_VARIABLES_KTVerifierResultQueryPerformance
+ __OBJC_$_PROP_LIST_KTIDSDataURI
+ __OBJC_$_PROP_LIST_KTQueryOptions
+ __OBJC_$_PROP_LIST_KTVerifierResultQueryPerformance
+ __OBJC_CLASS_PROTOCOLS_$_KTIDSDataURI
+ __OBJC_CLASS_PROTOCOLS_$_KTQueryOptions
+ __OBJC_CLASS_PROTOCOLS_$_KTVerifierResultQueryPerformance
+ __OBJC_CLASS_RO_$_KTIDSDataURI
+ __OBJC_CLASS_RO_$_KTQueryOptions
+ __OBJC_CLASS_RO_$_KTVerifierResultQueryPerformance
+ __OBJC_METACLASS_RO_$_KTIDSDataURI
+ __OBJC_METACLASS_RO_$_KTQueryOptions
+ __OBJC_METACLASS_RO_$_KTVerifierResultQueryPerformance
+ ___57-[TransparencyDaemon validateURIs:queryOptions:complete:]_block_invoke
+ ___57-[TransparencyDaemon validateURIs:queryOptions:complete:]_block_invoke_2
+ ___70-[TransparencyDaemon ktQuery:application:queryOptions:trace:complete:]_block_invoke
+ ___70-[TransparencyDaemon ktQuery:application:queryOptions:trace:complete:]_block_invoke_2
+ ___74-[TransparencySFAnalytics logRockwellFailureForEventNamed:withAttributes:]_block_invoke
+ ___block_descriptor_72_e8_32s40s48s56s64bs_e46_v24?0"<transparencyd_protocol>"8"NSError"16l
+ __block_literal_global.147
+ __block_literal_global.149
+ __block_literal_global.472
+ __block_literal_global.476
+ __block_literal_global.480
+ __block_literal_global.490
+ __block_literal_global.512
+ __block_literal_global.515
+ __block_literal_global.518
+ __block_literal_global.521
+ __block_literal_global.524
+ __block_literal_global.529
+ __block_literal_global.532
+ __block_literal_global.541
+ __block_literal_global.544
+ __block_literal_global.558
+ __block_literal_global.562
+ __block_literal_global.567
+ __block_literal_global.569
+ __block_literal_global.575
+ __block_literal_global.582
+ __block_literal_global.594
+ __block_literal_global.597
+ __block_literal_global.618
+ __block_literal_global.621
+ __block_literal_global.624
+ __block_literal_global.627
+ __block_literal_global.630
+ __block_literal_global.633
+ __block_literal_global.636
+ __block_literal_global.639
+ __block_literal_global.644
+ __block_literal_global.65
+ __block_literal_global.650
+ __block_literal_global.655
+ __block_literal_global.658
+ __block_literal_global.661
+ __block_literal_global.664
+ __block_literal_global.669
+ __block_literal_global.672
+ __block_literal_global.675
+ __block_literal_global.682
+ __block_literal_global.688
+ __block_literal_global.691
+ __block_literal_global.694
+ __block_literal_global.697
+ __block_literal_global.701
+ __block_literal_global.704
+ _objc_msgSend$JSONObjectWithData:options:error:
+ _objc_msgSend$UUID
+ _objc_msgSend$UUIDString
+ _objc_msgSend$decodeKTOptsData:
+ _objc_msgSend$flags
+ _objc_msgSend$idsData
+ _objc_msgSend$idsServerHint
+ _objc_msgSend$initWithUUID:
+ _objc_msgSend$ktOptIn
+ _objc_msgSend$ktOpts
+ _objc_msgSend$ktOptsData
+ _objc_msgSend$ktQuery:application:queryOptions:trace:complete:
+ _objc_msgSend$ktResponse
+ _objc_msgSend$networkQueryTimeInterval
+ _objc_msgSend$queryTime
+ _objc_msgSend$requestUUID
+ _objc_msgSend$setFlags:
+ _objc_msgSend$setIdsData:
+ _objc_msgSend$setIdsServerHint:
+ _objc_msgSend$setKtOptIn:
+ _objc_msgSend$setKtOpts:
+ _objc_msgSend$setKtResponse:
+ _objc_msgSend$setNetworkQueryTimeInterval:
+ _objc_msgSend$setQueryTime:
+ _objc_msgSend$setRequestUUID:
+ _objc_msgSend$validateURIs:queryOptions:complete:
- -[TransparencyAnalytics logRockwellForEventNamed:withAttributes:]
- -[TransparencySFAnalytics logRockwellForEventNamed:withAttributes:]
- GCC_except_table126
- GCC_except_table165
- GCC_except_table204
- GCC_except_table44
- GCC_except_table45
- GCC_except_table46
- __125-[TransparencyDaemon replaySelfValidate:application:pcsAccountKey:queryRequest:queryResponse:responseTime:completionHandler:]_block_invoke.463
- __40-[TransparencyDaemon getAllOptInStates:]_block_invoke.541
- __40-[TransparencyDaemon ktRepair:complete:]_block_invoke.611
- __44-[TransparencyDaemon configurationBagFetch:]_block_invoke.383
- __44-[TransparencyDaemon setOSVersion:complete:]_block_invoke.561
- __44-[TransparencyDaemon setOSVersion:complete:]_block_invoke.564
- __44-[TransparencyDaemon transparencyFetchIDMS:]_block_invoke.429
- __44-[TransparencyDaemon transparencyFetchSelf:]_block_invoke.435
- __44-[TransparencyDaemon transparencyIDSRepair:]_block_invoke.389
- __44-[TransparencyDaemon transparencyIDSRepair:]_block_invoke_2.390
- __45-[TransparencyDaemon getOptInState:complete:]_block_invoke.532
- __45-[TransparencyDaemon maybeUpdateMonitorState]_block_invoke.443
- __45-[TransparencyDaemon maybeUpdateMonitorState]_block_invoke.443.cold.1
- __45-[TransparencyDaemon maybeUpdateMonitorState]_block_invoke_2.446
- __46-[TransparencyDaemon transparencySysDiagnose:]_block_invoke.393
- __47-[TransparencyDaemon transparencyCloudDevices:]_block_invoke.511
- __47-[TransparencyDaemon transparencyValidateSelf:]_block_invoke.432
- __48-[TransparencyDaemon clearEligibilityOverrides:]_block_invoke.572
- __49-[TransparencyAnalytics logSuccessForEventNamed:]_block_invoke.119
- __49-[TransparencyDaemon reportEligibility:complete:]_block_invoke.575
- __49-[TransparencyDaemon transparencyCheckIDSHealth:]_block_invoke.492
- __49-[TransparencyDaemon transparencyCheckIDSHealth:]_block_invoke.496
- __49-[TransparencyDaemon transparencyIDMSDeviceList:]_block_invoke.451
- __49-[TransparencyDaemon transparencyIDMSDeviceList:]_block_invoke.455
- __49-[TransparencyDaemon transparencyIDMSDeviceList:]_block_invoke.455.cold.1
- __49-[TransparencyDaemon transparencyIDMSDeviceList:]_block_invoke_2.458
- __50-[TransparencyDaemon transparencyFetchPublicKeys:]_block_invoke.466
- __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.397
- __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.399
- __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.403
- __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.403.cold.1
- __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.407
- __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.419
- __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke_2.404
- __52-[TransparencyDaemon performAndWaitForSelfValidate:]_block_invoke.438
- __55-[TransparencyDaemon updateIDSRecommendation:complete:]_block_invoke.558
- __57-[TransparencyDaemon transparencyDumpKTRegistrationData:]_block_invoke.502
- __57-[TransparencyDaemon transparencyTriggerIDSRegistration:]_block_invoke.469
- __58-[TransparencyDaemon getAggregateResult:element:complete:]_block_invoke.578
- __58-[TransparencyDaemon getOptInForURI:application:complete:]_block_invoke.535
- __58-[TransparencyDaemon networkKTQuery:application:complete:]_block_invoke.592
- __58-[TransparencyDaemon networkKTQuery:application:complete:]_block_invoke.596
- __58-[TransparencyDaemon transparencyClearKTRegistrationData:]_block_invoke.508
- __59-[TransparencyDaemon clearTapToRadarNotification:complete:]_block_invoke.486
- __59-[TransparencyDaemon getOptInStateForApplication:complete:]_block_invoke.544
- __59-[TransparencyDaemon transparencyGetKTSignatures:complete:]_block_invoke.505
- __60-[TransparencyDaemon changeOptInState:application:complete:]_block_invoke.529
- __60-[TransparencyDaemon transparencyTriggerOperation:complete:]_block_invoke.524
- __61-[TransparencyDaemon transparencyCheckKTAccountKey:complete:]_block_invoke.472
- __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke.475
- __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke.475.cold.1
- __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke.480
- __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke.480.cold.1
- __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke_2.476
- __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke_2.481
- __62-[TransparencyAnalytics logResultForEvent:hardFailure:result:]_block_invoke.142
- __63-[TransparencyDaemon setOverrideTimeBetweenReports:completion:]_block_invoke.569
- __63-[TransparencyDaemon successInfoForElement:samples:completion:]_block_invoke.589
- __63-[TransparencyDaemon transparencyPerformRegistrationSignature:]_block_invoke.499
- __63-[TransparencyDaemon triggerReportAndMaybeOptInWithCompletion:]_block_invoke.586
- __65-[TransparencyDaemon clearOptInStateForURI:application:complete:]_block_invoke.547
- __68-[TransparencyAnalytics logHardFailureForEventNamed:withAttributes:]_block_invoke.126
- __69-[TransparencyDaemon transparencyCloudDeviceAdd:clientData:complete:]_block_invoke.550
- __72-[TransparencyDaemon networkKTQuery:application:trace:timeout:complete:]_block_invoke.605
- __72-[TransparencyDaemon transparencyCloudDeviceRemove:clientData:complete:]_block_invoke.553
- __73-[TransparencyDaemon insertResultForElement:samplesAgo:success:complete:]_block_invoke.583
- __74-[TransparencyDaemon validateIDSData:ktQueryData:ktResponseData:complete:]_block_invoke.616
- __76-[TransparencyDaemon networkKTQuery:application:traceUUID:timeout:complete:]_block_invoke.599
- __76-[TransparencyDaemon networkKTQuery:application:traceUUID:timeout:complete:]_block_invoke.602
- __77-[TransparencyAnalytics logResultForEvent:hardFailure:result:withAttributes:]_block_invoke.148
- __77-[TransparencyDaemon setOptInForURI:application:state:smtTimestamp:complete:]_block_invoke.538
- __81-[TransparencyDaemon validateSelfForThisDeviceForApplication:pushToken:complete:]_block_invoke.608
- ___67-[TransparencySFAnalytics logRockwellForEventNamed:withAttributes:]_block_invoke
- __block_literal_global.132
- __block_literal_global.144
- __block_literal_global.150
- __block_literal_global.161
- __block_literal_global.388
- __block_literal_global.392
- __block_literal_global.396
- __block_literal_global.406
- __block_literal_global.428
- __block_literal_global.431
- __block_literal_global.434
- __block_literal_global.437
- __block_literal_global.440
- __block_literal_global.442
- __block_literal_global.445
- __block_literal_global.448
- __block_literal_global.450
- __block_literal_global.457
- __block_literal_global.460
- __block_literal_global.462
- __block_literal_global.465
- __block_literal_global.468
- __block_literal_global.471
- __block_literal_global.474
- __block_literal_global.478
- __block_literal_global.483
- __block_literal_global.485
- __block_literal_global.491
- __block_literal_global.498
- __block_literal_global.501
- __block_literal_global.504
- __block_literal_global.507
- __block_literal_global.510
- __block_literal_global.513
- __block_literal_global.523
- __block_literal_global.531
- __block_literal_global.537
- __block_literal_global.540
- __block_literal_global.543
- __block_literal_global.560
- __block_literal_global.566
- __block_literal_global.571
- __block_literal_global.574
- __block_literal_global.577
- __block_literal_global.580
- __block_literal_global.598
- __block_literal_global.604
- __block_literal_global.68
- _objc_msgSend$ktOptChangeReason
- _objc_msgSend$setKtOptChangeReason:

```

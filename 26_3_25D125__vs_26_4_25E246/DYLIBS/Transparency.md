## Transparency

> `/System/Library/PrivateFrameworks/Transparency.framework/Versions/A/Transparency`

```diff

-1547.80.8.0.0
-  __TEXT.__text: 0x50f70
-  __TEXT.__auth_stubs: 0xc20
-  __TEXT.__objc_methlist: 0x4470
-  __TEXT.__cstring: 0x280e
-  __TEXT.__const: 0x12c0
-  __TEXT.__gcc_except_tab: 0x51c
-  __TEXT.__oslogstring: 0x1ba2
-  __TEXT.__swift5_typeref: 0x390
-  __TEXT.__constg_swiftt: 0x2f0
-  __TEXT.__swift5_reflstr: 0x4e9
+1547.100.136.0.0
+  __TEXT.__text: 0x522b8
+  __TEXT.__auth_stubs: 0xcd0
+  __TEXT.__objc_methlist: 0x451c
+  __TEXT.__cstring: 0x27eb
+  __TEXT.__const: 0x17f6
+  __TEXT.__gcc_except_tab: 0x4fc
+  __TEXT.__oslogstring: 0x1bdc
+  __TEXT.__swift5_typeref: 0x41d
+  __TEXT.__constg_swiftt: 0x344
+  __TEXT.__swift5_reflstr: 0x4fb
   __TEXT.__swift5_fieldmd: 0x504
-  __TEXT.__swift5_proto: 0x10c
-  __TEXT.__swift5_types: 0x4c
-  __TEXT.__swift5_assocty: 0x78
-  __TEXT.__swift5_builtin: 0x14
-  __TEXT.__unwind_info: 0x1988
-  __TEXT.__eh_frame: 0x4d0
-  __TEXT.__objc_classname: 0x724
-  __TEXT.__objc_methname: 0x7618
-  __TEXT.__objc_methtype: 0x1f3e
-  __TEXT.__objc_stubs: 0x5a00
-  __DATA_CONST.__got: 0x3f0
-  __DATA_CONST.__const: 0x6c8
-  __DATA_CONST.__objc_classlist: 0x210
+  __TEXT.__swift5_proto: 0x158
+  __TEXT.__swift5_types: 0x58
+  __TEXT.__swift5_assocty: 0xf0
+  __TEXT.__swift5_builtin: 0x50
+  __TEXT.__unwind_info: 0x1a40
+  __TEXT.__eh_frame: 0x600
+  __TEXT.__objc_classname: 0x79b
+  __TEXT.__objc_methname: 0x7840
+  __TEXT.__objc_methtype: 0x1f9f
+  __TEXT.__objc_stubs: 0x5ba0
+  __DATA_CONST.__got: 0x418
+  __DATA_CONST.__const: 0x6e8
+  __DATA_CONST.__objc_classlist: 0x218
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x88
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1e08
+  __DATA_CONST.__objc_selrefs: 0x1e58
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x180
-  __AUTH_CONST.__auth_got: 0x620
-  __AUTH_CONST.__auth_ptr: 0x1c0
-  __AUTH_CONST.__const: 0x3840
-  __AUTH_CONST.__cfstring: 0x38e0
-  __AUTH_CONST.__objc_const: 0x75a0
+  __AUTH_CONST.__auth_got: 0x678
+  __AUTH_CONST.__auth_ptr: 0x220
+  __AUTH_CONST.__const: 0x39d0
+  __AUTH_CONST.__cfstring: 0x3980
+  __AUTH_CONST.__objc_const: 0x76a8
   __AUTH_CONST.__objc_intobj: 0x1b0
-  __AUTH.__objc_data: 0x308
-  __AUTH.__data: 0x120
-  __DATA.__objc_ivar: 0x3a0
-  __DATA.__data: 0x8f8
-  __DATA.__bss: 0x1a80
-  __DATA_DIRTY.__objc_data: 0x12b8
-  __DATA_DIRTY.__data: 0x278
-  __DATA_DIRTY.__bss: 0xa78
+  __AUTH.__objc_data: 0x2b8
+  __AUTH.__data: 0x118
+  __DATA.__objc_ivar: 0x3a8
+  __DATA.__data: 0x988
+  __DATA.__bss: 0x2410
+  __DATA_DIRTY.__objc_data: 0x1358
+  __DATA_DIRTY.__data: 0x270
+  __DATA_DIRTY.__bss: 0xa74
   __DATA_DIRTY.__common: 0x30
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
+  - /System/Library/PrivateFrameworks/CoreTransparency.framework/Versions/A/CoreTransparency
   - /System/Library/PrivateFrameworks/FeatureFlags.framework/Versions/A/FeatureFlags
   - /System/Library/PrivateFrameworks/OSAnalytics.framework/Versions/A/OSAnalytics
   - /System/Library/PrivateFrameworks/ProtectedCloudStorage.framework/Versions/A/ProtectedCloudStorage

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
-  UUID: DC41EE3A-CF93-3235-A8E0-4C4AEDA6F9C9
-  Functions: 2522
-  Symbols:   4712
+  - /usr/lib/swift/libswiftos.dylib
+  UUID: 6482831F-AC9B-3A11-BA36-20355503DD2C
+  Functions: 2602
+  Symbols:   4778
   CStrings:  0
 
Symbols:
+ +[TransparencyAnalytics doSuppressMetrics:]
+ +[TransparencySettings sharedSettings]
+ +[TransparencySettings sharedSettings].cold.1
+ +[TransparencyXPCConnection cachedConnection:interfaceClass:]
+ +[TransparencyXPCConnectionCache cachedConnection:interface:]
+ -[KTIDSSession localSessionID]
+ -[KTIDSSession peerSessionID]
+ -[KTIDSSession setLocalSessionID:]
+ -[KTIDSSession setPeerSessionID:]
+ -[KTVerifierResult supportConditionalEnforcement]
+ -[TransparencyDaemon networkKTPublicKeyBag:queryOptions:traceUUID:complete:]
+ -[TransparencySettings deviceUserAgent]
+ -[TransparencySettings optionalEnforcement]
+ GCC_except_table102
+ GCC_except_table29
+ OBJC_IVAR_$_KTIDSSession._localSessionID
+ OBJC_IVAR_$_KTIDSSession._peerSessionID
+ _OBJC_CLASS_$_TransparencyXPCConnectionCache
+ _OBJC_METACLASS_$_TransparencyXPCConnectionCache
+ _OUTLINED_FUNCTION_0
+ _PROTOCOLS__TtC12Transparency8KTRepair.14
+ __125-[TransparencyDaemon replaySelfValidate:application:pcsAccountKey:queryRequest:queryResponse:responseTime:completionHandler:]_block_invoke.547
+ __40-[TransparencyDaemon getAllOptInStates:]_block_invoke.625
+ __40-[TransparencyDaemon ktRepair:complete:]_block_invoke.704
+ __40-[TransparencyStaticKey listKTSessions:]_block_invoke.341
+ __40-[TransparencyStaticKey listKTSessions:]_block_invoke.347
+ __40-[TransparencyStaticKey listKTSessions:]_block_invoke.347.cold.1
+ __40-[TransparencyStaticKey listKTSessions:]_block_invoke_2.348
+ __44-[TransparencyDaemon configurationBagFetch:]_block_invoke.470
+ __44-[TransparencyDaemon setOSVersion:complete:]_block_invoke.648
+ __44-[TransparencyDaemon transparencyFetchIDMS:]_block_invoke.516
+ __44-[TransparencyDaemon transparencyIDSRepair:]_block_invoke.476
+ __44-[TransparencyDaemon transparencyIDSRepair:]_block_invoke_2.477
+ __45-[TransparencyDaemon getOptInState:complete:]_block_invoke.616
+ __45-[TransparencyDaemon maybeUpdateMonitorState]_block_invoke.527
+ __45-[TransparencyDaemon maybeUpdateMonitorState]_block_invoke.527.cold.1
+ __45-[TransparencyDaemon maybeUpdateMonitorState]_block_invoke_2.530
+ __46+[TransparencySettings jsonDictFromPlistDict:]_block_invoke.160
+ __46-[TransparencyDaemon transparencySysDiagnose:]_block_invoke.480
+ __47-[TransparencyDaemon transparencyCloudDevices:]_block_invoke.595
+ __47-[TransparencyDaemon transparencyValidateSelf:]_block_invoke.519
+ __48-[TransparencyDaemon clearEligibilityOverrides:]_block_invoke.656
+ __49-[TransparencyAnalytics logSuccessForEventNamed:]_block_invoke.120
+ __49-[TransparencyDaemon reportEligibility:complete:]_block_invoke.659
+ __49-[TransparencyDaemon transparencyCheckIDSHealth:]_block_invoke.576
+ __49-[TransparencyDaemon transparencyCheckIDSHealth:]_block_invoke.580
+ __49-[TransparencyDaemon transparencyIDMSDeviceList:]_block_invoke.535
+ __49-[TransparencyDaemon transparencyIDMSDeviceList:]_block_invoke.539
+ __49-[TransparencyDaemon transparencyIDMSDeviceList:]_block_invoke.539.cold.1
+ __49-[TransparencyDaemon transparencyIDMSDeviceList:]_block_invoke_2.542
+ __49-[TransparencyStaticKey setupKTSession:complete:]_block_invoke.319
+ __49-[TransparencyStaticKey setupKTSession:complete:]_block_invoke.322
+ __49-[TransparencyStaticKey setupKTSession:complete:]_block_invoke.322.cold.1
+ __49-[TransparencyStaticKey setupKTSession:complete:]_block_invoke_2.323
+ __50-[TransparencyDaemon transparencyFetchPublicKeys:]_block_invoke.550
+ __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.484
+ __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.486
+ __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.490
+ __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.490.cold.1
+ __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.494
+ __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.506
+ __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke_2.491
+ __50-[TransparencyStaticKey deleteKTSession:complete:]_block_invoke.331
+ __50-[TransparencyStaticKey deleteKTSession:complete:]_block_invoke.335
+ __50-[TransparencyStaticKey deleteKTSession:complete:]_block_invoke.335.cold.1
+ __50-[TransparencyStaticKey deleteKTSession:complete:]_block_invoke_2.336
+ __51-[TransparencyStaticKey getKTSessionByID:complete:]_block_invoke.359
+ __51-[TransparencyStaticKey getKTSessionByID:complete:]_block_invoke.363
+ __51-[TransparencyStaticKey getKTSessionByID:complete:]_block_invoke.363.cold.1
+ __51-[TransparencyStaticKey getKTSessionByID:complete:]_block_invoke_2.364
+ __52-[TransparencyDaemon performAndWaitForSelfValidate:]_block_invoke.522
+ __55-[TransparencyDaemon updateIDSRecommendation:complete:]_block_invoke.642
+ __55-[TransparencyStaticKey getKTSessionByHandle:complete:]_block_invoke.353
+ __55-[TransparencyStaticKey getKTSessionByHandle:complete:]_block_invoke_2.354
+ __55-[TransparencyStaticKey getKTSessionByHandle:complete:]_block_invoke_2.354.cold.1
+ __57-[TransparencyDaemon transparencyDumpKTRegistrationData:]_block_invoke.586
+ __57-[TransparencyDaemon transparencyTriggerIDSRegistration:]_block_invoke.553
+ __58-[TransparencyDaemon getAggregateResult:element:complete:]_block_invoke.662
+ __58-[TransparencyDaemon getOptInForURI:application:complete:]_block_invoke.619
+ __58-[TransparencyDaemon transparencyClearKTRegistrationData:]_block_invoke.592
+ __58-[TransparencyStaticKey transparencyHaveContact:complete:]_block_invoke.380
+ __59-[TransparencyDaemon clearTapToRadarNotification:complete:]_block_invoke.570
+ __59-[TransparencyDaemon getOptInStateForApplication:complete:]_block_invoke.628
+ __59-[TransparencyDaemon transparencyGetKTSignatures:complete:]_block_invoke.589
+ __60+[TransparencyStaticKey sasTTR:toHandle:pushToken:complete:]_block_invoke.369
+ __60+[TransparencyStaticKey sasTTR:toHandle:pushToken:complete:]_block_invoke.370
+ __60+[TransparencyStaticKey sasTTR:toHandle:pushToken:complete:]_block_invoke.370.cold.1
+ __60+[TransparencyStaticKey sasTTR:toHandle:pushToken:complete:]_block_invoke_2.371
+ __60-[TransparencyDaemon changeOptInState:application:complete:]_block_invoke.613
+ __60-[TransparencyDaemon transparencyTriggerOperation:complete:]_block_invoke.608
+ __61-[TransparencyDaemon transparencyCheckKTAccountKey:complete:]_block_invoke.556
+ __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke.559
+ __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke.559.cold.1
+ __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke.564
+ __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke.564.cold.1
+ __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke_2.560
+ __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke_2.565
+ __62-[TransparencyAnalytics logResultForEvent:hardFailure:result:]_block_invoke.143
+ __63-[TransparencyDaemon setOverrideTimeBetweenReports:completion:]_block_invoke.653
+ __63-[TransparencyDaemon successInfoForElement:samples:completion:]_block_invoke.673
+ __63-[TransparencyDaemon transparencyPerformRegistrationSignature:]_block_invoke.583
+ __63-[TransparencyDaemon triggerReportAndMaybeOptInWithCompletion:]_block_invoke.670
+ __65-[TransparencyDaemon clearOptInStateForURI:application:complete:]_block_invoke.631
+ __67-[TransparencyDaemon validateURIs:queryOptions:traceUUID:complete:]_block_invoke.711
+ __68-[TransparencyAnalytics logHardFailureForEventNamed:withAttributes:]_block_invoke.127
+ __68-[TransparencyDaemon networkKTQuery:application:traceUUID:complete:]_block_invoke.685
+ __68-[TransparencyDaemon networkKTQuery:application:traceUUID:complete:]_block_invoke.689
+ __69-[TransparencyDaemon transparencyCloudDeviceAdd:clientData:complete:]_block_invoke.634
+ __70+[KTLoggableData loggableDataForDeviceID:application:completionBlock:]_block_invoke.135
+ __70+[KTLoggableData loggableDataForDeviceID:application:completionBlock:]_block_invoke.139
+ __70-[TransparencyDaemon ktQuery:application:queryOptions:trace:complete:]_block_invoke.698
+ __72-[TransparencyDaemon transparencyCloudDeviceRemove:clientData:complete:]_block_invoke.637
+ __73-[TransparencyDaemon insertResultForElement:samplesAgo:success:complete:]_block_invoke.667
+ __74-[TransparencyDaemon validateIDSData:ktQueryData:ktResponseData:complete:]_block_invoke.708
+ __76-[TransparencyDaemon networkKTPublicKeyBag:queryOptions:traceUUID:complete:]_block_invoke.676
+ __76-[TransparencyDaemon networkKTPublicKeyBag:queryOptions:traceUUID:complete:]_block_invoke.682
+ __76-[TransparencyDaemon networkKTPublicKeyBag:queryOptions:traceUUID:complete:]_block_invoke.cold.1
+ __76-[TransparencyDaemon networkKTQuery:application:traceUUID:timeout:complete:]_block_invoke.692
+ __76-[TransparencyDaemon networkKTQuery:application:traceUUID:timeout:complete:]_block_invoke.695
+ __77-[TransparencyAnalytics logResultForEvent:hardFailure:result:withAttributes:]_block_invoke.148
+ __77-[TransparencyDaemon setOptInForURI:application:state:smtTimestamp:complete:]_block_invoke.622
+ __81-[TransparencyDaemon validateSelfForThisDeviceForApplication:pushToken:complete:]_block_invoke.701
+ __OBJC_$_CLASS_METHODS_TransparencyXPCConnectionCache
+ __OBJC_CLASS_RO_$_TransparencyXPCConnectionCache
+ __OBJC_METACLASS_RO_$_TransparencyXPCConnectionCache
+ ___38+[TransparencySettings sharedSettings]_block_invoke
+ ___76-[TransparencyDaemon networkKTPublicKeyBag:queryOptions:traceUUID:complete:]_block_invoke
+ ___76-[TransparencyDaemon networkKTPublicKeyBag:queryOptions:traceUUID:complete:]_block_invoke_2
+ ___block_descriptor_40_e8_32bs_e45_v32?0"NSData"8"NSDictionary"16"NSError"24l
+ ___kCFBooleanTrue
+ __block_literal_global.123
+ __block_literal_global.129
+ __block_literal_global.137
+ __block_literal_global.144
+ __block_literal_global.145
+ __block_literal_global.150
+ __block_literal_global.161
+ __block_literal_global.162
+ __block_literal_global.318
+ __block_literal_global.325
+ __block_literal_global.330
+ __block_literal_global.338
+ __block_literal_global.356
+ __block_literal_global.358
+ __block_literal_global.366
+ __block_literal_global.368
+ __block_literal_global.373
+ __block_literal_global.475
+ __block_literal_global.479
+ __block_literal_global.483
+ __block_literal_global.493
+ __block_literal_global.524
+ __block_literal_global.532
+ __block_literal_global.534
+ __block_literal_global.544
+ __block_literal_global.558
+ __block_literal_global.562
+ __block_literal_global.567
+ __block_literal_global.569
+ __block_literal_global.575
+ __block_literal_global.597
+ __block_literal_global.610
+ __block_literal_global.639
+ __block_literal_global.644
+ __block_literal_global.650
+ __block_literal_global.664
+ __block_literal_global.675
+ __block_literal_global.684
+ __block_literal_global.691
+ __block_literal_global.703
+ __block_literal_global.707
+ __block_literal_global.710
+ __swift_FORCE_LOAD_$_swiftos
+ __swift_FORCE_LOAD_$_swiftos_$_Transparency
+ __swift_get_extra_inhabitant_index.13Tm
+ __swift_store_extra_inhabitant_index.14Tm
+ _associated conformance 12Transparency04CoreA13EnumShimErrorO10Foundation021_ObjectiveCBridgeableE0AAs0E0
+ _associated conformance 12Transparency04CoreA13EnumShimErrorO10Foundation13CustomNSErrorAAs0E0
+ _associated conformance 12Transparency04CoreA13EnumShimErrorO10Foundation15_BridgedNSErrorAA8RawValueSY_s17FixedWidthInteger
+ _associated conformance 12Transparency04CoreA13EnumShimErrorO10Foundation15_BridgedNSErrorAASH
+ _associated conformance 12Transparency04CoreA13EnumShimErrorO10Foundation15_BridgedNSErrorAASY
+ _associated conformance 12Transparency04CoreA13EnumShimErrorO10Foundation15_BridgedNSErrorAaD021_ObjectiveCBridgeableE0
+ _associated conformance 12Transparency04CoreA13EnumShimErrorOSHAASQ
+ _associated conformance 12Transparency04CoreA15ApplicationShimOSHAASQ
+ _associated conformance 12Transparency04CoreA15ApplicationShimOs12CaseIterableAA8AllCasessADP_Sl
+ _associated conformance 12Transparency04CoreA21ServerEnvironmentShimOSHAASQ
+ _associated conformance 12Transparency04CoreA21ServerEnvironmentShimOs12CaseIterableAA8AllCasessADP_Sl
+ _objc_msgSend$cachedConnection:interfaceClass:
+ _objc_msgSend$deviceUserAgent
+ _objc_msgSend$initWithData:encoding:
+ _objc_msgSend$initWithInteger:
+ _objc_msgSend$integerValue
+ _objc_msgSend$localSessionID
+ _objc_msgSend$longLongValue
+ _objc_msgSend$networkKTPublicKeyBag:queryOptions:traceUUID:complete:
+ _objc_msgSend$optionalEnforcement
+ _objc_msgSend$peerSessionID
+ _objc_msgSend$setLocalSessionID:
+ _objc_msgSend$setPeerSessionID:
+ _objc_msgSend$sharedSettings
+ _sharedConnectionLock
+ _swift_allocError
+ _swift_willThrow
+ _symbolic Say_____G 12Transparency04CoreA15ApplicationShimO
+ _symbolic Say_____G 12Transparency04CoreA21ServerEnvironmentShimO
+ _symbolic _____ 12Transparency04CoreA13EnumShimErrorO
+ _symbolic _____ 12Transparency04CoreA15ApplicationShimO
+ _symbolic _____ 12Transparency04CoreA21ServerEnvironmentShimO
+ _symbolic _____Sg 16CoreTransparency13CTApplicationO
+ _symbolic _____Sg 16CoreTransparency19CTServerEnvironmentO
+ sharedSettings.onceToken
+ sharedSettings.shared
- GCC_except_table17
- GCC_except_table28
- _PROTOCOLS__TtC12Transparency8KTRepair.12
- __125-[TransparencyDaemon replaySelfValidate:application:pcsAccountKey:queryRequest:queryResponse:responseTime:completionHandler:]_block_invoke.544
- __40-[TransparencyDaemon getAllOptInStates:]_block_invoke.622
- __40-[TransparencyDaemon ktRepair:complete:]_block_invoke.694
- __40-[TransparencyStaticKey listKTSessions:]_block_invoke.325
- __40-[TransparencyStaticKey listKTSessions:]_block_invoke.331
- __40-[TransparencyStaticKey listKTSessions:]_block_invoke.331.cold.1
- __40-[TransparencyStaticKey listKTSessions:]_block_invoke_2.332
- __44-[TransparencyDaemon configurationBagFetch:]_block_invoke.467
- __44-[TransparencyDaemon setOSVersion:complete:]_block_invoke.642
- __44-[TransparencyDaemon transparencyFetchIDMS:]_block_invoke.513
- __44-[TransparencyDaemon transparencyIDSRepair:]_block_invoke.473
- __44-[TransparencyDaemon transparencyIDSRepair:]_block_invoke_2.474
- __45-[TransparencyDaemon getOptInState:complete:]_block_invoke.613
- __45-[TransparencyDaemon maybeUpdateMonitorState]_block_invoke.524
- __45-[TransparencyDaemon maybeUpdateMonitorState]_block_invoke.524.cold.1
- __45-[TransparencyDaemon maybeUpdateMonitorState]_block_invoke_2.527
- __46+[TransparencySettings jsonDictFromPlistDict:]_block_invoke.157
- __46-[TransparencyDaemon transparencySysDiagnose:]_block_invoke.477
- __47-[TransparencyDaemon transparencyCloudDevices:]_block_invoke.592
- __47-[TransparencyDaemon transparencyValidateSelf:]_block_invoke.516
- __48-[TransparencyDaemon clearEligibilityOverrides:]_block_invoke.653
- __49-[TransparencyAnalytics logSuccessForEventNamed:]_block_invoke.116
- __49-[TransparencyDaemon reportEligibility:complete:]_block_invoke.656
- __49-[TransparencyDaemon transparencyCheckIDSHealth:]_block_invoke.573
- __49-[TransparencyDaemon transparencyCheckIDSHealth:]_block_invoke.577
- __49-[TransparencyDaemon transparencyIDMSDeviceList:]_block_invoke.532
- __49-[TransparencyDaemon transparencyIDMSDeviceList:]_block_invoke.536
- __49-[TransparencyDaemon transparencyIDMSDeviceList:]_block_invoke.536.cold.1
- __49-[TransparencyDaemon transparencyIDMSDeviceList:]_block_invoke_2.539
- __49-[TransparencyStaticKey setupKTSession:complete:]_block_invoke.303
- __49-[TransparencyStaticKey setupKTSession:complete:]_block_invoke.306
- __49-[TransparencyStaticKey setupKTSession:complete:]_block_invoke.306.cold.1
- __49-[TransparencyStaticKey setupKTSession:complete:]_block_invoke_2.307
- __50-[TransparencyDaemon transparencyFetchPublicKeys:]_block_invoke.547
- __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.481
- __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.483
- __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.487
- __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.487.cold.1
- __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.491
- __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke.503
- __50-[TransparencyDaemon transparencySysDiagnoseData:]_block_invoke_2.488
- __50-[TransparencyStaticKey deleteKTSession:complete:]_block_invoke.315
- __50-[TransparencyStaticKey deleteKTSession:complete:]_block_invoke.319
- __50-[TransparencyStaticKey deleteKTSession:complete:]_block_invoke.319.cold.1
- __50-[TransparencyStaticKey deleteKTSession:complete:]_block_invoke_2.320
- __51-[TransparencyStaticKey getKTSessionByID:complete:]_block_invoke.343
- __51-[TransparencyStaticKey getKTSessionByID:complete:]_block_invoke.347
- __51-[TransparencyStaticKey getKTSessionByID:complete:]_block_invoke.347.cold.1
- __51-[TransparencyStaticKey getKTSessionByID:complete:]_block_invoke_2.348
- __52-[TransparencyDaemon performAndWaitForSelfValidate:]_block_invoke.519
- __55-[TransparencyDaemon updateIDSRecommendation:complete:]_block_invoke.639
- __55-[TransparencyStaticKey getKTSessionByHandle:complete:]_block_invoke.337
- __55-[TransparencyStaticKey getKTSessionByHandle:complete:]_block_invoke_2.338
- __55-[TransparencyStaticKey getKTSessionByHandle:complete:]_block_invoke_2.338.cold.1
- __57-[TransparencyDaemon transparencyDumpKTRegistrationData:]_block_invoke.583
- __57-[TransparencyDaemon transparencyTriggerIDSRegistration:]_block_invoke.550
- __58-[TransparencyDaemon getAggregateResult:element:complete:]_block_invoke.659
- __58-[TransparencyDaemon getOptInForURI:application:complete:]_block_invoke.616
- __58-[TransparencyDaemon transparencyClearKTRegistrationData:]_block_invoke.589
- __58-[TransparencyStaticKey transparencyHaveContact:complete:]_block_invoke.364
- __59-[TransparencyDaemon clearTapToRadarNotification:complete:]_block_invoke.567
- __59-[TransparencyDaemon getOptInStateForApplication:complete:]_block_invoke.625
- __59-[TransparencyDaemon transparencyGetKTSignatures:complete:]_block_invoke.586
- __60+[TransparencyStaticKey sasTTR:toHandle:pushToken:complete:]_block_invoke.353
- __60+[TransparencyStaticKey sasTTR:toHandle:pushToken:complete:]_block_invoke.354
- __60+[TransparencyStaticKey sasTTR:toHandle:pushToken:complete:]_block_invoke.354.cold.1
- __60+[TransparencyStaticKey sasTTR:toHandle:pushToken:complete:]_block_invoke_2.355
- __60-[TransparencyDaemon changeOptInState:application:complete:]_block_invoke.610
- __60-[TransparencyDaemon transparencyTriggerOperation:complete:]_block_invoke.605
- __61-[TransparencyDaemon transparencyCheckKTAccountKey:complete:]_block_invoke.553
- __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke.556
- __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke.556.cold.1
- __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke.561
- __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke.561.cold.1
- __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke_2.557
- __61-[TransparencyDaemon transparencyTriggerTTR:handle:complete:]_block_invoke_2.562
- __62-[TransparencyAnalytics logResultForEvent:hardFailure:result:]_block_invoke.140
- __63-[TransparencyDaemon setOverrideTimeBetweenReports:completion:]_block_invoke.650
- __63-[TransparencyDaemon successInfoForElement:samples:completion:]_block_invoke.670
- __63-[TransparencyDaemon transparencyPerformRegistrationSignature:]_block_invoke.580
- __63-[TransparencyDaemon triggerReportAndMaybeOptInWithCompletion:]_block_invoke.667
- __65-[TransparencyDaemon clearOptInStateForURI:application:complete:]_block_invoke.628
- __67-[TransparencyDaemon validateURIs:queryOptions:traceUUID:complete:]_block_invoke.701
- __68-[TransparencyAnalytics logHardFailureForEventNamed:withAttributes:]_block_invoke.124
- __68-[TransparencyDaemon networkKTQuery:application:traceUUID:complete:]_block_invoke.673
- __68-[TransparencyDaemon networkKTQuery:application:traceUUID:complete:]_block_invoke.679
- __69-[TransparencyDaemon transparencyCloudDeviceAdd:clientData:complete:]_block_invoke.631
- __70+[KTLoggableData loggableDataForDeviceID:application:completionBlock:]_block_invoke.129
- __70+[KTLoggableData loggableDataForDeviceID:application:completionBlock:]_block_invoke.133
- __70-[TransparencyDaemon ktQuery:application:queryOptions:trace:complete:]_block_invoke.688
- __72-[TransparencyDaemon transparencyCloudDeviceRemove:clientData:complete:]_block_invoke.634
- __73-[TransparencyDaemon insertResultForElement:samplesAgo:success:complete:]_block_invoke.664
- __74-[TransparencyDaemon validateIDSData:ktQueryData:ktResponseData:complete:]_block_invoke.698
- __76-[TransparencyDaemon networkKTQuery:application:traceUUID:timeout:complete:]_block_invoke.682
- __76-[TransparencyDaemon networkKTQuery:application:traceUUID:timeout:complete:]_block_invoke.685
- __77-[TransparencyAnalytics logResultForEvent:hardFailure:result:withAttributes:]_block_invoke.145
- __77-[TransparencyDaemon setOptInForURI:application:state:smtTimestamp:complete:]_block_invoke.619
- __81-[TransparencyDaemon validateSelfForThisDeviceForApplication:pushToken:complete:]_block_invoke.691
- __block_literal_global.128
- __block_literal_global.141
- __block_literal_global.147
- __block_literal_global.149
- __block_literal_global.151
- __block_literal_global.156
- __block_literal_global.302
- __block_literal_global.309
- __block_literal_global.322
- __block_literal_global.324
- __block_literal_global.334
- __block_literal_global.336
- __block_literal_global.342
- __block_literal_global.357
- __block_literal_global.472
- __block_literal_global.476
- __block_literal_global.480
- __block_literal_global.490
- __block_literal_global.512
- __block_literal_global.523
- __block_literal_global.531
- __block_literal_global.538
- __block_literal_global.543
- __block_literal_global.559
- __block_literal_global.564
- __block_literal_global.566
- __block_literal_global.572
- __block_literal_global.579
- __block_literal_global.604
- __block_literal_global.612
- __block_literal_global.641
- __block_literal_global.647
- __block_literal_global.652
- __block_literal_global.666
- __block_literal_global.681
- __block_literal_global.687
- __block_literal_global.690
- __block_literal_global.693
- __swift_get_extra_inhabitant_index.14Tm
- __swift_store_extra_inhabitant_index.15Tm
- _objc_retainAutoreleaseReturnValue
- _sharedConectionLock
- _swift_bridgeObjectRelease_n

```

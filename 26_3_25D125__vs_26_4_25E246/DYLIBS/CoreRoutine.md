## CoreRoutine

> `/System/Library/PrivateFrameworks/CoreRoutine.framework/Versions/A/CoreRoutine`

```diff

-1071.0.1.0.0
-  __TEXT.__text: 0x662bc
-  __TEXT.__auth_stubs: 0x490
-  __TEXT.__objc_methlist: 0x7688
+1072.0.6.0.0
+  __TEXT.__text: 0x68bb4
+  __TEXT.__auth_stubs: 0x480
+  __TEXT.__objc_methlist: 0x7974
   __TEXT.__const: 0x278
-  __TEXT.__oslogstring: 0x2eab
-  __TEXT.__cstring: 0x6178
-  __TEXT.__gcc_except_tab: 0x368
-  __TEXT.__unwind_info: 0x1c40
-  __TEXT.__objc_classname: 0xeda
-  __TEXT.__objc_methname: 0xe0a8
-  __TEXT.__objc_methtype: 0x24f6
-  __TEXT.__objc_stubs: 0x6e00
-  __DATA_CONST.__got: 0x470
+  __TEXT.__oslogstring: 0x3031
+  __TEXT.__cstring: 0x635f
+  __TEXT.__gcc_except_tab: 0x344
+  __TEXT.__unwind_info: 0x1df0
+  __TEXT.__objc_classname: 0xf3b
+  __TEXT.__objc_methname: 0xe5c8
+  __TEXT.__objc_methtype: 0x25a1
+  __TEXT.__objc_stubs: 0x70c0
+  __DATA_CONST.__got: 0x488
   __DATA_CONST.__const: 0x4e0
-  __DATA_CONST.__objc_classlist: 0x420
+  __DATA_CONST.__objc_classlist: 0x440
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2630
+  __DATA_CONST.__objc_selrefs: 0x2700
   __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0x3f0
+  __DATA_CONST.__objc_superrefs: 0x408
   __DATA_CONST.__objc_arraydata: 0x98
-  __AUTH_CONST.__auth_got: 0x258
-  __AUTH_CONST.__const: 0x1300
-  __AUTH_CONST.__cfstring: 0x5380
-  __AUTH_CONST.__objc_const: 0xd588
+  __AUTH_CONST.__auth_got: 0x250
+  __AUTH_CONST.__const: 0x1320
+  __AUTH_CONST.__cfstring: 0x54e0
+  __AUTH_CONST.__objc_const: 0xda88
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_intobj: 0xa8
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH.__objc_data: 0x1220
-  __DATA.__objc_ivar: 0x78c
+  __AUTH.__objc_data: 0x12c0
+  __DATA.__objc_ivar: 0x7b0
   __DATA.__data: 0x2f0
   __DATA_DIRTY.__objc_ivar: 0x120
-  __DATA_DIRTY.__objc_data: 0x1720
+  __DATA_DIRTY.__objc_data: 0x17c0
   __DATA_DIRTY.__data: 0x30
   __DATA_DIRTY.__bss: 0x50
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/PrivateFrameworks/GeoServices.framework/Versions/A/GeoServices
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 6754803F-3A8A-3B79-B79A-5E603391380F
-  Functions: 2678
-  Symbols:   5652
+  UUID: 577840BB-300B-36D1-A743-211B36F0CAE8
+  Functions: 2742
+  Symbols:   5784
   CStrings:  0
 
Symbols:
+ +[RTBusinessHours supportsSecureCoding]
+ +[RTDailyHours supportsSecureCoding]
+ +[RTLocalTimeInterval supportsSecureCoding]
+ -[RTBusinessHours .cxx_destruct]
+ -[RTBusinessHours copyWithZone:]
+ -[RTBusinessHours dailyHours]
+ -[RTBusinessHours description]
+ -[RTBusinessHours encodeWithCoder:]
+ -[RTBusinessHours hash]
+ -[RTBusinessHours hoursType]
+ -[RTBusinessHours initWithCoder:]
+ -[RTBusinessHours initWithHoursType:dailyHours:]
+ -[RTBusinessHours init]
+ -[RTBusinessHours isEqual:]
+ -[RTBusinessHours isEqualToBusinessHours:]
+ -[RTDailyHours .cxx_destruct]
+ -[RTDailyHours copyWithZone:]
+ -[RTDailyHours description]
+ -[RTDailyHours encodeWithCoder:]
+ -[RTDailyHours hash]
+ -[RTDailyHours initWithCoder:]
+ -[RTDailyHours initWithWeekday:timeIntervals:]
+ -[RTDailyHours init]
+ -[RTDailyHours isEqual:]
+ -[RTDailyHours isEqualToDailyHours:]
+ -[RTDailyHours timeIntervals]
+ -[RTDailyHours weekday]
+ -[RTLocalTimeInterval copyWithZone:]
+ -[RTLocalTimeInterval description]
+ -[RTLocalTimeInterval encodeWithCoder:]
+ -[RTLocalTimeInterval endTime]
+ -[RTLocalTimeInterval hash]
+ -[RTLocalTimeInterval initWithCoder:]
+ -[RTLocalTimeInterval initWithStartTime:endTime:]
+ -[RTLocalTimeInterval init]
+ -[RTLocalTimeInterval isEqual:]
+ -[RTLocalTimeInterval isEqualToLocalTimeInterval:]
+ -[RTLocalTimeInterval startTime]
+ -[RTMapItem businessHours]
+ -[RTMapItem initWithIdentifier:name:category:categoryMUID:address:location:source:mapItemPlaceType:muid:resultProviderID:geoMapItemHandle:geoMapItemIdentifier:creationDate:expirationDate:extendedAttributes:displayLanguage:disputed:businessHours:]
+ -[RTRoutineManager generatedTripSegmentRegistrant]
+ -[RTRoutineManager initWithRestorationIdentifier:targetUserSession:]
+ -[RTRoutineManager onGeneratedTripSegment:withError:]
+ -[RTRoutineManager setGeneratedTripSegmentRegistrant:]
+ -[RTRoutineManager startMonitoringForGeneratedTripSegmentsWithCallback:]
+ -[RTRoutineManager stopMonitoringForGeneratedTripSegments]
+ -[RTRoutineManagerExportedObject onGeneratedTripSegment:withError:]
+ -[RTRoutineManagerRegistrantGeneratedTripSegments .cxx_destruct]
+ -[RTRoutineManagerRegistrantGeneratedTripSegments clientCallback]
+ -[RTRoutineManagerRegistrantGeneratedTripSegments isRegistered]
+ -[RTRoutineManagerRegistrantGeneratedTripSegments onGeneratedTripSegment:andError:]
+ -[RTRoutineManagerRegistrantGeneratedTripSegments setClientCallback:]
+ -[RTRoutineManagerRegistrantGeneratedTripSegments startMonitoringWithCallback:]
+ -[RTRoutineManagerRegistrantGeneratedTripSegments stopMonitoring]
+ GCC_except_table186
+ GCC_except_table187
+ GCC_except_table200
+ GCC_except_table561
+ OBJC_IVAR_$_RTBusinessHours._dailyHours
+ OBJC_IVAR_$_RTBusinessHours._hoursType
+ OBJC_IVAR_$_RTDailyHours._timeIntervals
+ OBJC_IVAR_$_RTDailyHours._weekday
+ OBJC_IVAR_$_RTLocalTimeInterval._endTime
+ OBJC_IVAR_$_RTLocalTimeInterval._startTime
+ OBJC_IVAR_$_RTMapItem._businessHours
+ OBJC_IVAR_$_RTRoutineManager._generatedTripSegmentRegistrant
+ OBJC_IVAR_$_RTRoutineManagerRegistrantGeneratedTripSegments._clientCallback
+ _OBJC_CLASS_$_RTBusinessHours
+ _OBJC_CLASS_$_RTDailyHours
+ _OBJC_CLASS_$_RTLocalTimeInterval
+ _OBJC_CLASS_$_RTRoutineManagerRegistrantGeneratedTripSegments
+ _OBJC_METACLASS_$_RTBusinessHours
+ _OBJC_METACLASS_$_RTDailyHours
+ _OBJC_METACLASS_$_RTLocalTimeInterval
+ _OBJC_METACLASS_$_RTRoutineManagerRegistrantGeneratedTripSegments
+ __37-[RTRoutineManager _createConnection]_block_invoke.391
+ __37-[RTRoutineManager _createConnection]_block_invoke.392
+ __38-[RTRoutineManager stopLeechingVisits]_block_invoke.509
+ __38-[RTRoutineManager stopLeechingVisits]_block_invoke_2.510
+ __40-[RTRoutineManager stopMonitoringVisits]_block_invoke.507
+ __40-[RTRoutineManager stopMonitoringVisits]_block_invoke_2.508
+ __42-[RTRoutineManager addElevations:handler:]_block_invoke.635
+ __49-[RTRoutineManager fetchRoutineStateWithHandler:]_block_invoke.461
+ __49-[RTRoutineManager stopMonitoringPlaceInferences]_block_invoke.517
+ __49-[RTRoutineManager stopMonitoringPlaceInferences]_block_invoke_2.518
+ __50-[RTRoutineManager fetchAuthorizedLocationStatus:]_block_invoke.593
+ __51-[RTRoutineManager fetchRoutineEnabledWithHandler:]_block_invoke.453
+ __51-[RTRoutineManager stopLeechingLowConfidenceVisits]_block_invoke.511
+ __51-[RTRoutineManager stopLeechingLowConfidenceVisits]_block_invoke_2.512
+ __53-[RTRoutineManager clearAllVehicleEventsWithHandler:]_block_invoke.597
+ __53-[RTRoutineManager clearAllVehicleEventsWithHandler:]_block_invoke.598
+ __53-[RTRoutineManager fetchElevationsWithOptions:reply:]_block_invoke.636
+ __56-[RTRoutineManager stopMonitoringScenarioTriggerOfType:]_block_invoke.549
+ __56-[RTRoutineManager stopMonitoringScenarioTriggerOfType:]_block_invoke_2.550
+ __57-[RTRoutineManager fetchStoredVisitsWithOptions:handler:]_block_invoke.519
+ __58-[RTRoutineManager _enumerateElevationsWithOptions:reply:]_block_invoke.637
+ __58-[RTRoutineManager _enumerateElevationsWithOptions:reply:]_block_invoke.640
+ __58-[RTRoutineManager stopMonitoringForGeneratedTripSegments]_block_invoke.442
+ __58-[RTRoutineManager stopMonitoringForGeneratedTripSegments]_block_invoke_2.443
+ __58-[RTRoutineManager stopMonitoringRemoteStatusWithHandler:]_block_invoke.481
+ __58-[RTRoutineManager stopMonitoringRemoteStatusWithHandler:]_block_invoke_2.482
+ __59-[RTRoutineManager enumerateObjectsWithOptions:usingBlock:]_block_invoke.495
+ __59-[RTRoutineManager startMonitoringRemoteStatusWithHandler:]_block_invoke.476
+ __59-[RTRoutineManager startMonitoringRemoteStatusWithHandler:]_block_invoke_2.477
+ __62-[RTRoutineManager stopMonitoringPredictedContextWithHandler:]_block_invoke.538
+ __62-[RTRoutineManager stopMonitoringPredictedContextWithHandler:]_block_invoke_2.539
+ __63-[RTRoutineManager fetchLocationsOfInterestOfType:withHandler:]_block_invoke.563
+ __63-[RTRoutineManager submitUserCurationForDate:newLabel:handler:]_block_invoke.643
+ __65-[RTRoutineManager addBackgroundInertialOdometrySamples:handler:]_block_invoke.642
+ __68-[RTRoutineManager _enumerateStoredLocationsWithOptions:usingBlock:]_block_invoke.500
+ __68-[RTRoutineManager _enumerateStoredLocationsWithOptions:usingBlock:]_block_invoke.501
+ __69-[RTRoutineManager fetchTransitionsBetweenStartDate:endDate:handler:]_block_invoke.423
+ __70-[RTRoutineManager fetchLocationOfInterestWithIdentifier:withHandler:]_block_invoke.555
+ __70-[RTRoutineManager startMonitoringPlaceInferencesWithOptions:handler:]_block_invoke.513
+ __70-[RTRoutineManager startMonitoringPlaceInferencesWithOptions:handler:]_block_invoke_2.514
+ __73-[RTRoutineManager fetchLocationsOfInterestVisitedSinceDate:withHandler:]_block_invoke.569
+ __73-[RTRoutineManager submitUserCurationForVisitDateRange:newLabel:handler:]_block_invoke.644
+ __77-[RTRoutineManager _proxyForServicingSelector:asynchronous:withErrorHandler:]_block_invoke.400
+ __77-[RTRoutineManager _proxyForServicingSelector:asynchronous:withErrorHandler:]_block_invoke.401
+ __78-[RTRoutineManager fetchBackgroundInertialOdometrySamplesWithOptions:handler:]_block_invoke.641
+ __81-[RTRoutineManager startMonitoringPredictedContextWithOptions:completionHandler:]_block_invoke.536
+ __81-[RTRoutineManager startMonitoringPredictedContextWithOptions:completionHandler:]_block_invoke_2.537
+ __88-[RTRoutineManager fetchLocationsOfInterestVisitedBetweenStartDate:endDate:withHandler:]_block_invoke.573
+ __96-[RTRoutineManager correctLabelForVisitWithIdentifier:entryDate:originalLabel:newLabel:handler:]_block_invoke.645
+ __Block_byref_object_copy_.638
+ __Block_byref_object_dispose_.639
+ __OBJC_$_CLASS_METHODS_RTBusinessHours
+ __OBJC_$_CLASS_METHODS_RTDailyHours
+ __OBJC_$_CLASS_METHODS_RTLocalTimeInterval
+ __OBJC_$_CLASS_PROP_LIST_RTBusinessHours
+ __OBJC_$_CLASS_PROP_LIST_RTDailyHours
+ __OBJC_$_CLASS_PROP_LIST_RTLocalTimeInterval
+ __OBJC_$_INSTANCE_METHODS_RTBusinessHours
+ __OBJC_$_INSTANCE_METHODS_RTDailyHours
+ __OBJC_$_INSTANCE_METHODS_RTLocalTimeInterval
+ __OBJC_$_INSTANCE_METHODS_RTRoutineManagerRegistrantGeneratedTripSegments
+ __OBJC_$_INSTANCE_VARIABLES_RTBusinessHours
+ __OBJC_$_INSTANCE_VARIABLES_RTDailyHours
+ __OBJC_$_INSTANCE_VARIABLES_RTLocalTimeInterval
+ __OBJC_$_INSTANCE_VARIABLES_RTRoutineManagerRegistrantGeneratedTripSegments
+ __OBJC_$_PROP_LIST_RTBusinessHours
+ __OBJC_$_PROP_LIST_RTDailyHours
+ __OBJC_$_PROP_LIST_RTLocalTimeInterval
+ __OBJC_$_PROP_LIST_RTRoutineManagerRegistrantGeneratedTripSegments
+ __OBJC_CLASS_PROTOCOLS_$_RTBusinessHours
+ __OBJC_CLASS_PROTOCOLS_$_RTDailyHours
+ __OBJC_CLASS_PROTOCOLS_$_RTLocalTimeInterval
+ __OBJC_CLASS_RO_$_RTBusinessHours
+ __OBJC_CLASS_RO_$_RTDailyHours
+ __OBJC_CLASS_RO_$_RTLocalTimeInterval
+ __OBJC_CLASS_RO_$_RTRoutineManagerRegistrantGeneratedTripSegments
+ __OBJC_METACLASS_RO_$_RTBusinessHours
+ __OBJC_METACLASS_RO_$_RTDailyHours
+ __OBJC_METACLASS_RO_$_RTLocalTimeInterval
+ __OBJC_METACLASS_RO_$_RTRoutineManagerRegistrantGeneratedTripSegments
+ ___58-[RTRoutineManager stopMonitoringForGeneratedTripSegments]_block_invoke
+ ___58-[RTRoutineManager stopMonitoringForGeneratedTripSegments]_block_invoke_2
+ ___58-[RTRoutineManager stopMonitoringForGeneratedTripSegments]_block_invoke_3
+ ___67-[RTRoutineManagerExportedObject onGeneratedTripSegment:withError:]_block_invoke
+ ___72-[RTRoutineManager startMonitoringForGeneratedTripSegmentsWithCallback:]_block_invoke
+ ___72-[RTRoutineManager startMonitoringForGeneratedTripSegmentsWithCallback:]_block_invoke_2
+ ___72-[RTRoutineManager startMonitoringForGeneratedTripSegmentsWithCallback:]_block_invoke_3
+ ___72-[RTRoutineManager startMonitoringForGeneratedTripSegmentsWithCallback:]_block_invoke_4
+ ___72-[RTRoutineManager startMonitoringForGeneratedTripSegmentsWithCallback:]_block_invoke_5
+ __block_literal_global.441
+ __block_literal_global.548
+ __block_literal_global.602
+ __block_literal_global.604
+ __block_literal_global.608
+ __block_literal_global.610
+ __block_literal_global.612
+ __block_literal_global.614
+ __block_literal_global.616
+ __block_literal_global.618
+ __block_literal_global.620
+ __block_literal_global.622
+ __block_literal_global.624
+ __block_literal_global.626
+ __block_literal_global.628
+ __block_literal_global.630
+ __block_literal_global.632
+ __block_literal_global.634
+ _objc_msgSend$clientCallback
+ _objc_msgSend$dailyHours
+ _objc_msgSend$endTime
+ _objc_msgSend$generatedTripSegmentRegistrant
+ _objc_msgSend$hoursType
+ _objc_msgSend$initWithHoursType:dailyHours:
+ _objc_msgSend$initWithIdentifier:name:category:categoryMUID:address:location:source:mapItemPlaceType:muid:resultProviderID:geoMapItemHandle:geoMapItemIdentifier:creationDate:expirationDate:extendedAttributes:displayLanguage:disputed:businessHours:
+ _objc_msgSend$initWithRestorationIdentifier:targetUserSession:
+ _objc_msgSend$initWithStartTime:endTime:
+ _objc_msgSend$initWithWeekday:timeIntervals:
+ _objc_msgSend$isEqualToBusinessHours:
+ _objc_msgSend$isEqualToDailyHours:
+ _objc_msgSend$isEqualToLocalTimeInterval:
+ _objc_msgSend$isRegistered
+ _objc_msgSend$onGeneratedTripSegment:andError:
+ _objc_msgSend$onGeneratedTripSegment:withError:
+ _objc_msgSend$setClientCallback:
+ _objc_msgSend$startMonitoringForGeneratedTripSegmentsWithCallback:
+ _objc_msgSend$startMonitoringForGeneratedTripSegmentsWithReply:
+ _objc_msgSend$startMonitoringWithCallback:
+ _objc_msgSend$startTime
+ _objc_msgSend$stopMonitoring
+ _objc_msgSend$stopMonitoringForGeneratedTripSegmentsWithReply:
+ _objc_msgSend$timeIntervals
- -[RTRoutineManager initWithRestorationIdentifier:targertUserSession:]
- GCC_except_table171
- GCC_except_table172
- GCC_except_table185
- GCC_except_table546
- __37-[RTRoutineManager _createConnection]_block_invoke.386
- __37-[RTRoutineManager _createConnection]_block_invoke.387
- __38-[RTRoutineManager stopLeechingVisits]_block_invoke.496
- __38-[RTRoutineManager stopLeechingVisits]_block_invoke_2.497
- __40-[RTRoutineManager stopMonitoringVisits]_block_invoke.494
- __40-[RTRoutineManager stopMonitoringVisits]_block_invoke_2.495
- __42-[RTRoutineManager addElevations:handler:]_block_invoke.626
- __49-[RTRoutineManager fetchRoutineStateWithHandler:]_block_invoke.446
- __49-[RTRoutineManager stopMonitoringPlaceInferences]_block_invoke.504
- __49-[RTRoutineManager stopMonitoringPlaceInferences]_block_invoke_2.505
- __50-[RTRoutineManager fetchAuthorizedLocationStatus:]_block_invoke.582
- __51-[RTRoutineManager fetchRoutineEnabledWithHandler:]_block_invoke.436
- __51-[RTRoutineManager stopLeechingLowConfidenceVisits]_block_invoke.498
- __51-[RTRoutineManager stopLeechingLowConfidenceVisits]_block_invoke_2.499
- __53-[RTRoutineManager clearAllVehicleEventsWithHandler:]_block_invoke.586
- __53-[RTRoutineManager clearAllVehicleEventsWithHandler:]_block_invoke.587
- __53-[RTRoutineManager fetchElevationsWithOptions:reply:]_block_invoke.627
- __56-[RTRoutineManager stopMonitoringScenarioTriggerOfType:]_block_invoke.536
- __56-[RTRoutineManager stopMonitoringScenarioTriggerOfType:]_block_invoke_2.537
- __57-[RTRoutineManager fetchStoredVisitsWithOptions:handler:]_block_invoke.506
- __58-[RTRoutineManager _enumerateElevationsWithOptions:reply:]_block_invoke.628
- __58-[RTRoutineManager _enumerateElevationsWithOptions:reply:]_block_invoke.631
- __58-[RTRoutineManager stopMonitoringRemoteStatusWithHandler:]_block_invoke.466
- __58-[RTRoutineManager stopMonitoringRemoteStatusWithHandler:]_block_invoke_2.467
- __59-[RTRoutineManager enumerateObjectsWithOptions:usingBlock:]_block_invoke.482
- __59-[RTRoutineManager startMonitoringRemoteStatusWithHandler:]_block_invoke.461
- __59-[RTRoutineManager startMonitoringRemoteStatusWithHandler:]_block_invoke_2.462
- __62-[RTRoutineManager stopMonitoringPredictedContextWithHandler:]_block_invoke.525
- __62-[RTRoutineManager stopMonitoringPredictedContextWithHandler:]_block_invoke_2.526
- __63-[RTRoutineManager fetchLocationsOfInterestOfType:withHandler:]_block_invoke.552
- __63-[RTRoutineManager submitUserCurationForDate:newLabel:handler:]_block_invoke.634
- __65-[RTRoutineManager addBackgroundInertialOdometrySamples:handler:]_block_invoke.633
- __68-[RTRoutineManager _enumerateStoredLocationsWithOptions:usingBlock:]_block_invoke.487
- __68-[RTRoutineManager _enumerateStoredLocationsWithOptions:usingBlock:]_block_invoke.488
- __69-[RTRoutineManager fetchTransitionsBetweenStartDate:endDate:handler:]_block_invoke.418
- __70-[RTRoutineManager fetchLocationOfInterestWithIdentifier:withHandler:]_block_invoke.544
- __70-[RTRoutineManager startMonitoringPlaceInferencesWithOptions:handler:]_block_invoke.500
- __70-[RTRoutineManager startMonitoringPlaceInferencesWithOptions:handler:]_block_invoke_2.501
- __73-[RTRoutineManager fetchLocationsOfInterestVisitedSinceDate:withHandler:]_block_invoke.558
- __73-[RTRoutineManager submitUserCurationForVisitDateRange:newLabel:handler:]_block_invoke.635
- __77-[RTRoutineManager _proxyForServicingSelector:asynchronous:withErrorHandler:]_block_invoke.395
- __77-[RTRoutineManager _proxyForServicingSelector:asynchronous:withErrorHandler:]_block_invoke.396
- __78-[RTRoutineManager fetchBackgroundInertialOdometrySamplesWithOptions:handler:]_block_invoke.632
- __81-[RTRoutineManager startMonitoringPredictedContextWithOptions:completionHandler:]_block_invoke.523
- __81-[RTRoutineManager startMonitoringPredictedContextWithOptions:completionHandler:]_block_invoke_2.524
- __88-[RTRoutineManager fetchLocationsOfInterestVisitedBetweenStartDate:endDate:withHandler:]_block_invoke.562
- __96-[RTRoutineManager correctLabelForVisitWithIdentifier:entryDate:originalLabel:newLabel:handler:]_block_invoke.636
- __Block_byref_object_copy_.629
- __Block_byref_object_dispose_.630
- __block_literal_global.535
- __block_literal_global.591
- __block_literal_global.593
- __block_literal_global.597
- __block_literal_global.599
- __block_literal_global.601
- __block_literal_global.603
- __block_literal_global.605
- __block_literal_global.607
- __block_literal_global.609
- __block_literal_global.611
- __block_literal_global.615
- __block_literal_global.617
- __block_literal_global.619
- __block_literal_global.621
- __block_literal_global.623
- __block_literal_global.625
- _objc_msgSend$initWithIdentifier:name:category:categoryMUID:address:location:source:mapItemPlaceType:muid:resultProviderID:geoMapItemHandle:geoMapItemIdentifier:creationDate:expirationDate:extendedAttributes:displayLanguage:disputed:
- _objc_msgSend$initWithRestorationIdentifier:targertUserSession:
- _objc_retainAutoreleaseReturnValue

```

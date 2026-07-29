## GeoAnalytics

> `/System/Library/PrivateFrameworks/GeoAnalytics.framework/Versions/A/GeoAnalytics`

```diff

-2027.23.11.13.3
-  __TEXT.__text: 0x94340
+2031.24.7.17.31
+  __TEXT.__text: 0x95008
   __TEXT.__auth_stubs: 0x690
-  __TEXT.__objc_methlist: 0x1f54
-  __TEXT.__const: 0x5e8
+  __TEXT.__objc_methlist: 0x1fac
+  __TEXT.__const: 0x678
   __TEXT.__dlopen_cstrs: 0x54
-  __TEXT.__gcc_except_tab: 0x8c4
-  __TEXT.__cstring: 0xddd3
+  __TEXT.__swift5_typeref: 0x4e
+  __TEXT.__swift5_capture: 0x24
+  __TEXT.__constg_swiftt: 0x54
+  __TEXT.__swift5_reflstr: 0x17
+  __TEXT.__swift5_fieldmd: 0x44
+  __TEXT.__swift5_builtin: 0x14
+  __TEXT.__swift5_types: 0x8
+  __TEXT.__gcc_except_tab: 0x504
+  __TEXT.__cstring: 0xde4a
   __TEXT.__oslogstring: 0xb9f
-  __TEXT.__unwind_info: 0xde8
+  __TEXT.__unwind_info: 0xe20
   __TEXT.__objc_classname: 0x381
-  __TEXT.__objc_methname: 0x123bd
-  __TEXT.__objc_methtype: 0x1b23
-  __TEXT.__objc_stubs: 0xd220
+  __TEXT.__objc_methname: 0x12a3f
+  __TEXT.__objc_methtype: 0x1c6e
+  __TEXT.__objc_stubs: 0xd320
   __DATA_CONST.__got: 0x638
-  __DATA_CONST.__const: 0x5cb8
+  __DATA_CONST.__const: 0x5cf8
   __DATA_CONST.__objc_classlist: 0xc0
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3c70
+  __DATA_CONST.__objc_selrefs: 0x3cc8
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x80
   __DATA_CONST.__objc_arraydata: 0xe08
   __AUTH_CONST.__auth_got: 0x360
-  __AUTH_CONST.__const: 0x3420
-  __AUTH_CONST.__cfstring: 0x138a0
+  __AUTH_CONST.__auth_ptr: 0x18
+  __AUTH_CONST.__const: 0x34c8
+  __AUTH_CONST.__cfstring: 0x13960
   __AUTH_CONST.__objc_const: 0x1d98
-  __AUTH_CONST.__objc_intobj: 0x1b48
+  __AUTH_CONST.__objc_intobj: 0x1c20
   __AUTH_CONST.__objc_dictobj: 0x4b0
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_arrayobj: 0x2e8
   __AUTH.__objc_data: 0x140
   __AUTH.__data: 0x40
   __DATA.__objc_ivar: 0x13c
-  __DATA.__data: 0x1e0
-  __DATA.__bss: 0x68
+  __DATA.__data: 0x1e8
+  __DATA.__bss: 0x60
   __DATA.__common: 0x8
   __DATA_DIRTY.__objc_data: 0x640
   __DATA_DIRTY.__data: 0x10
-  __DATA_DIRTY.__bss: 0x1c0
+  __DATA_DIRTY.__bss: 0x1c8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/PrivateFrameworks/GeoServices.framework/Versions/A/GeoServices
+  - /System/Library/PrivateFrameworks/GeoServicesCore.framework/Versions/A/GeoServicesCore
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 5F8DFC85-734B-34D4-B285-B1F49D4E4D9B
-  Functions: 1358
-  Symbols:   4729
+  - /usr/lib/swift/libswiftCore.dylib
+  - /usr/lib/swift/libswiftCoreFoundation.dylib
+  - /usr/lib/swift/libswiftDispatch.dylib
+  - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftXPC.dylib
+  - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswiftos.dylib
+  UUID: AFD2DEBB-0B66-32C6-BA7A-0A4285766CA9
+  Functions: 1386
+  Symbols:   4772
   CStrings:  0
 
Symbols:
+ +[GEOAPPortal captureClientACKeypressWithQuery:queryTokens:entries:keypressStatus:]
+ +[GEOAPPortal captureClientACResponseWithQuery:queryTokens:entries:shouldDifferentiateClientAndServerResults:overallLatencyInMs:isRerankerTriggered:isRetainedQuery:]
+ +[GEOAPPortal capturePredExTrainingWithChanceOfPrecipitation:chanceOfRain:chanceOfSnow:endTime:durationUntilEventEnd:durationUntilEventStart:startTime:temperature:timeOfDay:timeSinceBackgrounded:actualTransportMode:dayOfWeek:distanceFromHereToHome:distanceFromHereToOrigin:distanceFromHereToParkedCar:distanceFromHereToWork:distanceFromHere:distanceFromOriginToDestination:entryType:weatherType:mapType:predictedTransportMode:preferredTransportMode:isInBasemode:isCarplayConnected:isTourist:isTransitPossible:routePlanningScreenPresented:userLocationGeohash4:isVehicleBluetoothConnected:weatherAqi:modelName:modelVersion:modelTrainedDate:experimentID:treatmentID:]
+ +[GEOAPPortal capturePredExTrainingWithChanceOfPrecipitation:chanceOfRain:chanceOfSnow:endTime:durationUntilEventEnd:durationUntilEventStart:startTime:temperature:timeOfDay:timeSinceBackgrounded:actualTransportMode:dayOfWeek:distanceFromHereToHome:distanceFromHereToOrigin:distanceFromHereToParkedCar:distanceFromHereToWork:distanceFromHere:distanceFromOriginToDestination:entryType:weatherType:mapType:predictedTransportMode:preferredTransportMode:isInBasemode:isCarplayConnected:isTourist:isTransitPossible:routePlanningScreenPresented:userLocationGeohash4:isVehicleBluetoothConnected:weatherAqi:modelName:modelVersion:modelTrainedDate:experimentID:treatmentID:additionalStates:providedDropRate:completionQueue:completionBlock:]
+ +[GEOAPPortal(PredEx) capturePredExTrainingWithChanceOfPrecipitation:chanceOfRain:chanceOfSnow:endTime:durationUntilEventEnd:durationUntilEventStart:startTime:temperature:timeOfDay:timeSinceBackgrounded:actualTransportMode:dayOfWeek:distanceFromHereToHome:distanceFromHereToOrigin:distanceFromHereToParkedCar:distanceFromHereToWork:distanceFromHere:distanceFromOriginToDestination:entryType:weatherType:mapType:predictedTransportMode:preferredTransportMode:isTourist:isCarplayConnected:isTransitPossible:userLocation:isVehicleBluetoothConnected:weatherAqi:modelName:modelVersion:modelTrainedDate:experimentationId:experimentTreatmentId:]
+ +[GEOAPUtils uuidFrom:]
+ -[GEOAPSharedStateData rdar165650327_homeHasEnriched]
+ -[GEOAPSharedStateData rdar165650327_homeHasPlacesSection]
+ -[GEOAPSharedStateData rdar165650327_itemIsEnriched]
+ GCC_except_table1002
+ GCC_except_table1006
+ GCC_except_table1008
+ GCC_except_table1220
+ GCC_except_table1260
+ GCC_except_table512
+ GCC_except_table520
+ GCC_except_table524
+ GCC_except_table525
+ GCC_except_table570
+ GCC_except_table576
+ GCC_except_table577
+ GCC_except_table586
+ GCC_except_table857
+ GCC_except_table957
+ GCC_except_table982
+ GCC_except_table984
+ __730+[GEOAPPortal capturePredExTrainingWithChanceOfPrecipitation:chanceOfRain:chanceOfSnow:endTime:durationUntilEventEnd:durationUntilEventStart:startTime:temperature:timeOfDay:timeSinceBackgrounded:actualTransportMode:dayOfWeek:distanceFromHereToHome:distanceFromHereToOrigin:distanceFromHereToParkedCar:distanceFromHereToWork:distanceFromHere:distanceFromOriginToDestination:entryType:weatherType:mapType:predictedTransportMode:preferredTransportMode:isInBasemode:isCarplayConnected:isTourist:isTransitPossible:routePlanningScreenPresented:userLocationGeohash4:isVehicleBluetoothConnected:weatherAqi:modelName:modelVersion:modelTrainedDate:experimentID:treatmentID:additionalStates:providedDropRate:completionQueue:completionBlock:]_block_invoke.88
+ __82+[GEOMetroRegionAssetProvider preloadAssetForCountryCode:preloadQueue:completion:]_block_invoke.383
+ __Block_byref_object_copy_.1201
+ __Block_byref_object_copy_.2253
+ __Block_byref_object_copy_.2849
+ __Block_byref_object_copy_.2923
+ __Block_byref_object_dispose_.1202
+ __Block_byref_object_dispose_.2254
+ __Block_byref_object_dispose_.2850
+ __Block_byref_object_dispose_.2924
+ ___730+[GEOAPPortal capturePredExTrainingWithChanceOfPrecipitation:chanceOfRain:chanceOfSnow:endTime:durationUntilEventEnd:durationUntilEventStart:startTime:temperature:timeOfDay:timeSinceBackgrounded:actualTransportMode:dayOfWeek:distanceFromHereToHome:distanceFromHereToOrigin:distanceFromHereToParkedCar:distanceFromHereToWork:distanceFromHere:distanceFromOriginToDestination:entryType:weatherType:mapType:predictedTransportMode:preferredTransportMode:isInBasemode:isCarplayConnected:isTourist:isTransitPossible:routePlanningScreenPresented:userLocationGeohash4:isVehicleBluetoothConnected:weatherAqi:modelName:modelVersion:modelTrainedDate:experimentID:treatmentID:additionalStates:providedDropRate:completionQueue:completionBlock:]_block_invoke
+ ___swift_memcpy16_8
+ ___swift_noop_void_return
+ ___swift_reflection_version
+ __block_literal_global.103
+ __block_literal_global.103.1605
+ __block_literal_global.103.2214
+ __block_literal_global.1049
+ __block_literal_global.105
+ __block_literal_global.109.1612
+ __block_literal_global.111
+ __block_literal_global.1148
+ __block_literal_global.115
+ __block_literal_global.115.1619
+ __block_literal_global.117
+ __block_literal_global.1206
+ __block_literal_global.122
+ __block_literal_global.123
+ __block_literal_global.123.1628
+ __block_literal_global.123.2041
+ __block_literal_global.129.1635
+ __block_literal_global.129.2048
+ __block_literal_global.13.2268
+ __block_literal_global.1315
+ __block_literal_global.135
+ __block_literal_global.135.1642
+ __block_literal_global.135.2053
+ __block_literal_global.14.1436
+ __block_literal_global.14.1527
+ __block_literal_global.14.1976
+ __block_literal_global.141.1649
+ __block_literal_global.141.2060
+ __block_literal_global.1416
+ __block_literal_global.1430
+ __block_literal_global.147.1656
+ __block_literal_global.147.2067
+ __block_literal_global.147.2224
+ __block_literal_global.1517
+ __block_literal_global.153
+ __block_literal_global.153.1663
+ __block_literal_global.153.2074
+ __block_literal_global.165
+ __block_literal_global.166
+ __block_literal_global.168
+ __block_literal_global.171
+ __block_literal_global.173
+ __block_literal_global.18.1164
+ __block_literal_global.180
+ __block_literal_global.183
+ __block_literal_global.185
+ __block_literal_global.186
+ __block_literal_global.191
+ __block_literal_global.195
+ __block_literal_global.1968
+ __block_literal_global.198
+ __block_literal_global.20
+ __block_literal_global.201
+ __block_literal_global.204.2236
+ __block_literal_global.21.1444
+ __block_literal_global.21.1537
+ __block_literal_global.213
+ __block_literal_global.216
+ __block_literal_global.2173
+ __block_literal_global.219.2429
+ __block_literal_global.221
+ __block_literal_global.222.2433
+ __block_literal_global.225
+ __block_literal_global.2264
+ __block_literal_global.228
+ __block_literal_global.231
+ __block_literal_global.231.2443
+ __block_literal_global.234.2445
+ __block_literal_global.238.2452
+ __block_literal_global.241
+ __block_literal_global.243
+ __block_literal_global.255
+ __block_literal_global.255.2460
+ __block_literal_global.258.2462
+ __block_literal_global.26
+ __block_literal_global.261
+ __block_literal_global.263
+ __block_literal_global.2662
+ __block_literal_global.270
+ __block_literal_global.273
+ __block_literal_global.273.2470
+ __block_literal_global.276.2472
+ __block_literal_global.285
+ __block_literal_global.288
+ __block_literal_global.2890
+ __block_literal_global.29
+ __block_literal_global.291
+ __block_literal_global.291.2476
+ __block_literal_global.303
+ __block_literal_global.305
+ __block_literal_global.3066
+ __block_literal_global.309.2480
+ __block_literal_global.3110
+ __block_literal_global.315
+ __block_literal_global.318
+ __block_literal_global.328
+ __block_literal_global.330
+ __block_literal_global.331
+ __block_literal_global.333
+ __block_literal_global.335
+ __block_literal_global.336
+ __block_literal_global.343
+ __block_literal_global.345
+ __block_literal_global.348
+ __block_literal_global.351
+ __block_literal_global.353
+ __block_literal_global.360
+ __block_literal_global.360.2491
+ __block_literal_global.363
+ __block_literal_global.363.2493
+ __block_literal_global.366
+ __block_literal_global.366.2497
+ __block_literal_global.372
+ __block_literal_global.378
+ __block_literal_global.381
+ __block_literal_global.384.2513
+ __block_literal_global.387
+ __block_literal_global.39.1455
+ __block_literal_global.390
+ __block_literal_global.393
+ __block_literal_global.393.2520
+ __block_literal_global.405
+ __block_literal_global.405.2528
+ __block_literal_global.41
+ __block_literal_global.411
+ __block_literal_global.411.2530
+ __block_literal_global.417
+ __block_literal_global.417.2532
+ __block_literal_global.423
+ __block_literal_global.423.2534
+ __block_literal_global.432
+ __block_literal_global.44
+ __block_literal_global.441.2542
+ __block_literal_global.444
+ __block_literal_global.447
+ __block_literal_global.447.2544
+ __block_literal_global.450
+ __block_literal_global.453.2546
+ __block_literal_global.456
+ __block_literal_global.459.2552
+ __block_literal_global.462
+ __block_literal_global.465
+ __block_literal_global.465.2558
+ __block_literal_global.471
+ __block_literal_global.471.2564
+ __block_literal_global.474
+ __block_literal_global.477
+ __block_literal_global.477.2566
+ __block_literal_global.480
+ __block_literal_global.486
+ __block_literal_global.489
+ __block_literal_global.489.2574
+ __block_literal_global.49
+ __block_literal_global.492
+ __block_literal_global.495
+ __block_literal_global.497
+ __block_literal_global.503
+ __block_literal_global.503.2578
+ __block_literal_global.506
+ __block_literal_global.509
+ __block_literal_global.509.2580
+ __block_literal_global.518
+ __block_literal_global.521
+ __block_literal_global.521.2582
+ __block_literal_global.524
+ __block_literal_global.527
+ __block_literal_global.527.2584
+ __block_literal_global.53
+ __block_literal_global.533
+ __block_literal_global.533.2586
+ __block_literal_global.536
+ __block_literal_global.541
+ __block_literal_global.547
+ __block_literal_global.553
+ __block_literal_global.559
+ __block_literal_global.56
+ __block_literal_global.571
+ __block_literal_global.577
+ __block_literal_global.582
+ __block_literal_global.583
+ __block_literal_global.589
+ __block_literal_global.59
+ __block_literal_global.597
+ __block_literal_global.603
+ __block_literal_global.609
+ __block_literal_global.61
+ __block_literal_global.621
+ __block_literal_global.627
+ __block_literal_global.633
+ __block_literal_global.639
+ __block_literal_global.65.2209
+ __block_literal_global.651
+ __block_literal_global.663
+ __block_literal_global.669
+ __block_literal_global.675
+ __block_literal_global.68
+ __block_literal_global.681
+ __block_literal_global.693
+ __block_literal_global.699
+ __block_literal_global.705
+ __block_literal_global.71
+ __block_literal_global.711
+ __block_literal_global.717
+ __block_literal_global.723
+ __block_literal_global.728
+ __block_literal_global.729
+ __block_literal_global.73
+ __block_literal_global.735
+ __block_literal_global.741
+ __block_literal_global.747
+ __block_literal_global.753
+ __block_literal_global.759
+ __block_literal_global.765
+ __block_literal_global.771
+ __block_literal_global.779
+ __block_literal_global.785
+ __block_literal_global.791
+ __block_literal_global.797
+ __block_literal_global.803
+ __block_literal_global.809
+ __block_literal_global.815
+ __block_literal_global.821
+ __block_literal_global.822
+ __block_literal_global.827
+ __block_literal_global.85
+ __block_literal_global.85.1584
+ __block_literal_global.905
+ __block_literal_global.91
+ __block_literal_global.91.1591
+ __block_literal_global.93
+ __block_literal_global.97.1598
+ __block_literal_global.99.2653
+ __swift_FORCE_LOAD_$_swiftCoreFoundation
+ __swift_FORCE_LOAD_$_swiftCoreFoundation_$_GeoAnalytics
+ __swift_FORCE_LOAD_$_swiftDispatch
+ __swift_FORCE_LOAD_$_swiftDispatch_$_GeoAnalytics
+ __swift_FORCE_LOAD_$_swiftFoundation
+ __swift_FORCE_LOAD_$_swiftFoundation_$_GeoAnalytics
+ __swift_FORCE_LOAD_$_swiftIOKit
+ __swift_FORCE_LOAD_$_swiftIOKit_$_GeoAnalytics
+ __swift_FORCE_LOAD_$_swiftObjectiveC
+ __swift_FORCE_LOAD_$_swiftObjectiveC_$_GeoAnalytics
+ __swift_FORCE_LOAD_$_swiftXPC
+ __swift_FORCE_LOAD_$_swiftXPC_$_GeoAnalytics
+ __swift_FORCE_LOAD_$_swift_Builtin_float
+ __swift_FORCE_LOAD_$_swift_Builtin_float_$_GeoAnalytics
+ __swift_FORCE_LOAD_$_swiftos
+ __swift_FORCE_LOAD_$_swiftos_$_GeoAnalytics
+ _objc_autorelease
+ _objc_msgSend$captureClientACResponseWithQuery:queryTokens:entries:shouldDifferentiateClientAndServerResults:overallLatencyInMs:isRerankerTriggered:isRetainedQuery:responseStatus:GEOModelMetadata_modelVersion:GEOModelMetadata_rolloutId:GEOModelMetadata_rolloutDeploymentId:GEOModelMetadata_rolloutFactorpackId:GEOModelMetadata_rolloutRampId:GEOExperimentMetadata_experimentId:GEOExperimentMetadata_deploymentId:GEOExperimentMetadata_treatmentId:GEOExperimentMetadata_experimentDescription:
+ _objc_msgSend$capturePredExTrainingWithChanceOfPrecipitation:chanceOfRain:chanceOfSnow:endTime:durationUntilEventEnd:durationUntilEventStart:startTime:temperature:timeOfDay:timeSinceBackgrounded:actualTransportMode:dayOfWeek:distanceFromHereToHome:distanceFromHereToOrigin:distanceFromHereToParkedCar:distanceFromHereToWork:distanceFromHere:distanceFromOriginToDestination:entryType:weatherType:mapType:predictedTransportMode:preferredTransportMode:isInBasemode:isCarplayConnected:isTourist:isTransitPossible:routePlanningScreenPresented:userLocationGeohash4:isVehicleBluetoothConnected:weatherAqi:modelName:modelVersion:modelTrainedDate:experimentID:treatmentID:
+ _objc_msgSend$capturePredExTrainingWithChanceOfPrecipitation:chanceOfRain:chanceOfSnow:endTime:durationUntilEventEnd:durationUntilEventStart:startTime:temperature:timeOfDay:timeSinceBackgrounded:actualTransportMode:dayOfWeek:distanceFromHereToHome:distanceFromHereToOrigin:distanceFromHereToParkedCar:distanceFromHereToWork:distanceFromHere:distanceFromOriginToDestination:entryType:weatherType:mapType:predictedTransportMode:preferredTransportMode:isInBasemode:isCarplayConnected:isTourist:isTransitPossible:routePlanningScreenPresented:userLocationGeohash4:isVehicleBluetoothConnected:weatherAqi:modelName:modelVersion:modelTrainedDate:experimentID:treatmentID:additionalStates:providedDropRate:completionQueue:completionBlock:
+ _objc_msgSend$initWithUUIDBytes:
+ _objc_msgSend$rdar165650327_homeHasEnriched
+ _objc_msgSend$rdar165650327_homeHasPlacesSection
+ _objc_msgSend$rdar165650327_itemIsEnriched
+ _objc_msgSend$setExperimentID:
+ _objc_msgSend$setTreatmentID:
+ _registerStateCaptureCallbacks.1520
+ _registerStateCaptureCallbacks.1971
+ _registerStateCaptureCallbacks.2176
+ _registerStateCaptureCallbacks.2267
+ _stateCaptureCallbackRegistration.1518
+ _stateCaptureCallbackRegistration.1969
+ _stateCaptureCallbackRegistration.2174
+ _stateCaptureCallbackRegistration.2265
+ _swift_getForeignTypeMetadata
+ _symbolic Sd_____S2d_____AAS2dIgyyyyyyyy_ So12GEOSessionIDV s6UInt32V
+ _symbolic So14GEOUserSessionC
+ _symbolic _____ 12GeoAnalytics22GEOAPEnrichmentSessionV
+ _symbolic _____ So12GEOSessionIDV
+ _symbolic _____ s6UInt64V
+ _symbolic _____Sg 10Foundation4UUIDV
+ _type_layout_string 12GeoAnalytics22GEOAPEnrichmentSessionV
+ _type_layout_string So12GEOSessionIDV
+ sharedManager.onceToken.1182
- +[GEOAPPortal capturePredExTrainingWithChanceOfPrecipitation:chanceOfRain:chanceOfSnow:endTime:durationUntilEventEnd:durationUntilEventStart:startTime:temperature:timeOfDay:timeSinceBackgrounded:actualTransportMode:dayOfWeek:distanceFromHereToHome:distanceFromHereToOrigin:distanceFromHereToParkedCar:distanceFromHereToWork:distanceFromHere:distanceFromOriginToDestination:entryType:weatherType:mapType:predictedTransportMode:preferredTransportMode:isInBasemode:isCarplayConnected:isTourist:isTransitPossible:routePlanningScreenPresented:userLocationGeohash4:isVehicleBluetoothConnected:weatherAqi:modelName:modelVersion:modelTrainedDate:additionalStates:providedDropRate:completionQueue:completionBlock:]
- GCC_except_table1000
- GCC_except_table1212
- GCC_except_table1252
- GCC_except_table509
- GCC_except_table514
- GCC_except_table521
- GCC_except_table522
- GCC_except_table565
- GCC_except_table571
- GCC_except_table572
- GCC_except_table581
- GCC_except_table852
- GCC_except_table952
- GCC_except_table974
- GCC_except_table976
- GCC_except_table994
- GCC_except_table998
- __705+[GEOAPPortal capturePredExTrainingWithChanceOfPrecipitation:chanceOfRain:chanceOfSnow:endTime:durationUntilEventEnd:durationUntilEventStart:startTime:temperature:timeOfDay:timeSinceBackgrounded:actualTransportMode:dayOfWeek:distanceFromHereToHome:distanceFromHereToOrigin:distanceFromHereToParkedCar:distanceFromHereToWork:distanceFromHere:distanceFromOriginToDestination:entryType:weatherType:mapType:predictedTransportMode:preferredTransportMode:isInBasemode:isCarplayConnected:isTourist:isTransitPossible:routePlanningScreenPresented:userLocationGeohash4:isVehicleBluetoothConnected:weatherAqi:modelName:modelVersion:modelTrainedDate:additionalStates:providedDropRate:completionQueue:completionBlock:]_block_invoke.88
- __82+[GEOMetroRegionAssetProvider preloadAssetForCountryCode:preloadQueue:completion:]_block_invoke.335
- __Block_byref_object_copy_.1032
- __Block_byref_object_copy_.2199
- __Block_byref_object_copy_.2767
- __Block_byref_object_copy_.2841
- __Block_byref_object_dispose_.1033
- __Block_byref_object_dispose_.2200
- __Block_byref_object_dispose_.2768
- __Block_byref_object_dispose_.2842
- ___705+[GEOAPPortal capturePredExTrainingWithChanceOfPrecipitation:chanceOfRain:chanceOfSnow:endTime:durationUntilEventEnd:durationUntilEventStart:startTime:temperature:timeOfDay:timeSinceBackgrounded:actualTransportMode:dayOfWeek:distanceFromHereToHome:distanceFromHereToOrigin:distanceFromHereToParkedCar:distanceFromHereToWork:distanceFromHere:distanceFromOriginToDestination:entryType:weatherType:mapType:predictedTransportMode:preferredTransportMode:isInBasemode:isCarplayConnected:isTourist:isTransitPossible:routePlanningScreenPresented:userLocationGeohash4:isVehicleBluetoothConnected:weatherAqi:modelName:modelVersion:modelTrainedDate:additionalStates:providedDropRate:completionQueue:completionBlock:]_block_invoke
- __block_literal_global.1037
- __block_literal_global.104
- __block_literal_global.104.1434
- __block_literal_global.104.1950
- __block_literal_global.109.1441
- __block_literal_global.109.1957
- __block_literal_global.11
- __block_literal_global.1138
- __block_literal_global.114
- __block_literal_global.114.1448
- __block_literal_global.114.1962
- __block_literal_global.116
- __block_literal_global.119
- __block_literal_global.119.1455
- __block_literal_global.119.1969
- __block_literal_global.12
- __block_literal_global.12.1334
- __block_literal_global.12.1872
- __block_literal_global.124
- __block_literal_global.124.1462
- __block_literal_global.124.1976
- __block_literal_global.1243
- __block_literal_global.1257
- __block_literal_global.129.1469
- __block_literal_global.129.1983
- __block_literal_global.1324
- __block_literal_global.134
- __block_literal_global.136
- __block_literal_global.137.2559
- __block_literal_global.139
- __block_literal_global.140
- __block_literal_global.142
- __block_literal_global.144
- __block_literal_global.146
- __block_literal_global.149
- __block_literal_global.151
- __block_literal_global.152
- __block_literal_global.154
- __block_literal_global.156
- __block_literal_global.157
- __block_literal_global.158
- __block_literal_global.164
- __block_literal_global.169
- __block_literal_global.17
- __block_literal_global.172
- __block_literal_global.178
- __block_literal_global.18.1269
- __block_literal_global.18.1344
- __block_literal_global.18.995
- __block_literal_global.182
- __block_literal_global.184
- __block_literal_global.1864
- __block_literal_global.194
- __block_literal_global.194.2182
- __block_literal_global.197
- __block_literal_global.199.2943
- __block_literal_global.202
- __block_literal_global.209
- __block_literal_global.2119
- __block_literal_global.212
- __block_literal_global.214
- __block_literal_global.217
- __block_literal_global.217.2374
- __block_literal_global.219.2378
- __block_literal_global.22
- __block_literal_global.2210
- __block_literal_global.224
- __block_literal_global.226
- __block_literal_global.227
- __block_literal_global.227.2385
- __block_literal_global.229
- __block_literal_global.229.2387
- __block_literal_global.23
- __block_literal_global.232.2394
- __block_literal_global.234.2398
- __block_literal_global.236
- __block_literal_global.236.2402
- __block_literal_global.239
- __block_literal_global.242
- __block_literal_global.244.2406
- __block_literal_global.25
- __block_literal_global.254
- __block_literal_global.254.2408
- __block_literal_global.257
- __block_literal_global.2587
- __block_literal_global.259
- __block_literal_global.260
- __block_literal_global.262
- __block_literal_global.264.2410
- __block_literal_global.269
- __block_literal_global.272
- __block_literal_global.272.2414
- __block_literal_global.274
- __block_literal_global.277
- __block_literal_global.28
- __block_literal_global.2808
- __block_literal_global.283
- __block_literal_global.284
- __block_literal_global.287
- __block_literal_global.289
- __block_literal_global.290
- __block_literal_global.292
- __block_literal_global.292.2421
- __block_literal_global.298
- __block_literal_global.2980
- __block_literal_global.299
- __block_literal_global.30
- __block_literal_global.302.2425
- __block_literal_global.3024
- __block_literal_global.304
- __block_literal_global.304.2427
- __block_literal_global.307
- __block_literal_global.311
- __block_literal_global.316
- __block_literal_global.319
- __block_literal_global.327.2442
- __block_literal_global.329
- __block_literal_global.329.2446
- __block_literal_global.332
- __block_literal_global.337.2075
- __block_literal_global.344
- __block_literal_global.346
- __block_literal_global.347
- __block_literal_global.352
- __block_literal_global.354.2464
- __block_literal_global.359
- __block_literal_global.364
- __block_literal_global.365
- __block_literal_global.37
- __block_literal_global.370
- __block_literal_global.374
- __block_literal_global.379
- __block_literal_global.380
- __block_literal_global.388
- __block_literal_global.389
- __block_literal_global.394
- __block_literal_global.398
- __block_literal_global.400
- __block_literal_global.404
- __block_literal_global.404.2478
- __block_literal_global.406
- __block_literal_global.409
- __block_literal_global.410
- __block_literal_global.412
- __block_literal_global.414.2490
- __block_literal_global.415
- __block_literal_global.416
- __block_literal_global.418
- __block_literal_global.42
- __block_literal_global.42.1896
- __block_literal_global.421
- __block_literal_global.422
- __block_literal_global.427
- __block_literal_global.431
- __block_literal_global.431.2500
- __block_literal_global.436
- __block_literal_global.437
- __block_literal_global.439
- __block_literal_global.441.2504
- __block_literal_global.443
- __block_literal_global.446
- __block_literal_global.45
- __block_literal_global.451
- __block_literal_global.453.2506
- __block_literal_global.455
- __block_literal_global.457
- __block_literal_global.458
- __block_literal_global.461
- __block_literal_global.463
- __block_literal_global.463.2508
- __block_literal_global.47.1901
- __block_literal_global.473
- __block_literal_global.478
- __block_literal_global.488
- __block_literal_global.493
- __block_literal_global.505
- __block_literal_global.510
- __block_literal_global.52
- __block_literal_global.52.1906
- __block_literal_global.520
- __block_literal_global.525
- __block_literal_global.535
- __block_literal_global.540
- __block_literal_global.545
- __block_literal_global.550
- __block_literal_global.555
- __block_literal_global.560
- __block_literal_global.562
- __block_literal_global.57
- __block_literal_global.57.1911
- __block_literal_global.570
- __block_literal_global.575
- __block_literal_global.580
- __block_literal_global.585
- __block_literal_global.590
- __block_literal_global.595
- __block_literal_global.60.1292
- __block_literal_global.600
- __block_literal_global.605
- __block_literal_global.610
- __block_literal_global.62.2155
- __block_literal_global.620
- __block_literal_global.625
- __block_literal_global.630
- __block_literal_global.635
- __block_literal_global.640
- __block_literal_global.652
- __block_literal_global.656
- __block_literal_global.66.1926
- __block_literal_global.662
- __block_literal_global.667
- __block_literal_global.672
- __block_literal_global.677
- __block_literal_global.682
- __block_literal_global.692
- __block_literal_global.72
- __block_literal_global.72.1390
- __block_literal_global.739
- __block_literal_global.74
- __block_literal_global.77.1397
- __block_literal_global.82.1404
- __block_literal_global.84
- __block_literal_global.87.1411
- __block_literal_global.883
- __block_literal_global.89
- __block_literal_global.92
- __block_literal_global.92.1418
- __block_literal_global.94
- __block_literal_global.97.1425
- __block_literal_global.979
- __block_literal_global.98
- __block_literal_global.99.2578
- _objc_msgSend$capturePredExTrainingWithChanceOfPrecipitation:chanceOfRain:chanceOfSnow:endTime:durationUntilEventEnd:durationUntilEventStart:startTime:temperature:timeOfDay:timeSinceBackgrounded:actualTransportMode:dayOfWeek:distanceFromHereToHome:distanceFromHereToOrigin:distanceFromHereToParkedCar:distanceFromHereToWork:distanceFromHere:distanceFromOriginToDestination:entryType:weatherType:mapType:predictedTransportMode:preferredTransportMode:isInBasemode:isCarplayConnected:isTourist:isTransitPossible:routePlanningScreenPresented:userLocationGeohash4:isVehicleBluetoothConnected:weatherAqi:modelName:modelVersion:modelTrainedDate:additionalStates:providedDropRate:completionQueue:completionBlock:
- _objc_retainAutorelease
- _objc_retainAutoreleaseReturnValue
- _registerStateCaptureCallbacks.1327
- _registerStateCaptureCallbacks.1867
- _registerStateCaptureCallbacks.2122
- _registerStateCaptureCallbacks.2213
- _stateCaptureCallbackRegistration.1325
- _stateCaptureCallbackRegistration.1865
- _stateCaptureCallbackRegistration.2120
- _stateCaptureCallbackRegistration.2211
- sharedManager.onceToken.1013

```

## MediaMiningKit

> `/System/Library/PrivateFrameworks/MediaMiningKit.framework/Versions/A/MediaMiningKit`

```diff

-831.0.104.0.0
-  __TEXT.__text: 0x8ae08
-  __TEXT.__auth_stubs: 0x17f0
-  __TEXT.__objc_methlist: 0x7090
-  __TEXT.__const: 0xb00
-  __TEXT.__cstring: 0x42e5
-  __TEXT.__swift5_typeref: 0x4da
-  __TEXT.__swift5_capture: 0x1b4
-  __TEXT.__oslogstring: 0x3810
-  __TEXT.__constg_swiftt: 0x27c
+841.0.101.0.0
+  __TEXT.__text: 0x91af0
+  __TEXT.__auth_stubs: 0x18a0
+  __TEXT.__objc_methlist: 0x7208
+  __TEXT.__const: 0xb70
+  __TEXT.__cstring: 0x3f87
+  __TEXT.__swift5_typeref: 0x54f
+  __TEXT.__swift5_capture: 0x23c
+  __TEXT.__oslogstring: 0x3bfa
+  __TEXT.__constg_swiftt: 0x28c
   __TEXT.__swift5_reflstr: 0x155
   __TEXT.__swift5_fieldmd: 0x12c
   __TEXT.__swift5_proto: 0x4
   __TEXT.__swift5_types: 0x18
-  __TEXT.__swift_as_entry: 0x54
-  __TEXT.__swift_as_ret: 0x54
-  __TEXT.__gcc_except_tab: 0x2d04
+  __TEXT.__swift_as_entry: 0x70
+  __TEXT.__swift_as_ret: 0x6c
+  __TEXT.__gcc_except_tab: 0x2e00
   __TEXT.__ustring: 0xec
-  __TEXT.__unwind_info: 0x2178
-  __TEXT.__eh_frame: 0xd6c
-  __TEXT.__objc_classname: 0xec7
-  __TEXT.__objc_methname: 0x12acd
-  __TEXT.__objc_methtype: 0x1b7e
-  __TEXT.__objc_stubs: 0xc780
-  __DATA_CONST.__got: 0xae0
-  __DATA_CONST.__const: 0xa80
-  __DATA_CONST.__objc_classlist: 0x420
+  __TEXT.__unwind_info: 0x2560
+  __TEXT.__eh_frame: 0xf48
+  __TEXT.__objc_classname: 0x1003
+  __TEXT.__objc_methname: 0x13262
+  __TEXT.__objc_methtype: 0x1d2e
+  __TEXT.__objc_stubs: 0xca20
+  __DATA_CONST.__got: 0xb18
+  __DATA_CONST.__const: 0xad0
+  __DATA_CONST.__objc_classlist: 0x430
   __DATA_CONST.__objc_catlist: 0x70
   __DATA_CONST.__objc_protolist: 0xe8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4190
+  __DATA_CONST.__objc_selrefs: 0x4240
   __DATA_CONST.__objc_protorefs: 0x40
-  __DATA_CONST.__objc_superrefs: 0x2d8
+  __DATA_CONST.__objc_superrefs: 0x2e8
   __DATA_CONST.__objc_arraydata: 0x2b0
-  __AUTH_CONST.__auth_got: 0xc08
-  __AUTH_CONST.__auth_ptr: 0x138
-  __AUTH_CONST.__const: 0x22c8
-  __AUTH_CONST.__cfstring: 0x5280
-  __AUTH_CONST.__objc_const: 0xd4c0
+  __AUTH_CONST.__auth_got: 0xc60
+  __AUTH_CONST.__auth_ptr: 0x140
+  __AUTH_CONST.__const: 0x24a8
+  __AUTH_CONST.__cfstring: 0x5340
+  __AUTH_CONST.__objc_const: 0xd780
   __AUTH_CONST.__objc_arrayobj: 0x258
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_intobj: 0x3f0
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0x6b8
-  __AUTH.__data: 0x50
-  __DATA.__objc_ivar: 0x8e8
-  __DATA.__data: 0xa40
+  __AUTH.__objc_data: 0x770
+  __AUTH.__data: 0x58
+  __DATA.__objc_ivar: 0x904
+  __DATA.__data: 0xad8
   __DATA.__bss: 0x130
   __DATA.__common: 0x8
-  __DATA_DIRTY.__objc_data: 0x2680
-  __DATA_DIRTY.__data: 0x218
+  __DATA_DIRTY.__objc_data: 0x2678
+  __DATA_DIRTY.__data: 0x208
   __DATA_DIRTY.__bss: 0x108
   __DATA_DIRTY.__common: 0x18
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate

   - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftQuartzCore.dylib
+  - /usr/lib/swift/libswiftSpatial.dylib
   - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftVideoToolbox.dylib
   - /usr/lib/swift/libswiftXPC.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 45EA203E-A177-3186-86A4-51B683C82C7E
-  Functions: 2742
-  Symbols:   6926
+  UUID: 07001299-6277-3643-832F-A78D1E86CCB3
+  Functions: 2818
+  Symbols:   7032
   CStrings:  0
 
Symbols:
+ +[CLSPublicEventCache timeIntervalForDate:]
+ +[CLSPublicEventStaleTuplesResult emptyResult]
+ -[CLSCachedTimeLocationTuple .cxx_destruct]
+ -[CLSCachedTimeLocationTuple coordinates]
+ -[CLSCachedTimeLocationTuple endDate]
+ -[CLSCachedTimeLocationTuple initWithQueryLocation:lastValidatedDate:]
+ -[CLSCachedTimeLocationTuple initWithStartDate:endDate:coordinates:lastValidatedDate:]
+ -[CLSCachedTimeLocationTuple lastValidatedDate]
+ -[CLSCachedTimeLocationTuple startDate]
+ -[CLSCachedTimeLocationTuple timeLocationIdentifier]
+ -[CLSPublicEventCache _processQueryLocationsInContext:matchingPredicate:processingBlock:error:]
+ -[CLSPublicEventCache _removeQueryLocationsForTimeLocationTuples:inContext:error:]
+ -[CLSPublicEventCache invalidateCacheItemsBeforeDateWithTimestamp:error:]
+ -[CLSPublicEventCache invalidateCacheItemsWithTimeLocationTuples:error:]
+ -[CLSPublicEventCache timeLocationTuplesFromCacheWithError:]
+ -[CLSPublicEventCache updateTimeLocationTuples:withTimestamp:error:]
+ -[CLSPublicEventManager _invalidateStaleTimeLocationTuplesInResult:allCachedTimeLocationTuples:analyticsPayload:error:]
+ -[CLSPublicEventManager invalidateAllCaches]
+ -[CLSPublicEventManager invalidateAllTimeLocationTuplesWithError:]
+ -[CLSPublicEventManager invalidateCacheItemsBeforeDateWithTimestamp:error:]
+ -[CLSPublicEventManager invalidateStaleCacheItemsUsingServiceWithCompletionBlock:]
+ -[CLSPublicEventManager invalidateTimeLocationTuplesBeforeDate:error:]
+ -[CLSPublicEventManager invalidateTimeLocationTuplesFromTuples:error:]
+ -[CLSPublicEventManager staleTuplesWithCompletionBlock:]
+ -[CLSPublicEventManager updateAllTimeLocationTuplesWithDate:error:]
+ -[CLSPublicEventStaleTuplesResult .cxx_destruct]
+ -[CLSPublicEventStaleTuplesResult initWithStaleLocationTuples:lastQueriedDate:]
+ -[CLSPublicEventStaleTuplesResult lastQueriedDate]
+ -[CLSPublicEventStaleTuplesResult staleTimeLocationTuples]
+ GCC_except_table1116
+ GCC_except_table1211
+ GCC_except_table1378
+ GCC_except_table1387
+ GCC_except_table1392
+ GCC_except_table1420
+ GCC_except_table1422
+ GCC_except_table1472
+ GCC_except_table1478
+ GCC_except_table1480
+ GCC_except_table1485
+ GCC_except_table1504
+ GCC_except_table1683
+ GCC_except_table1688
+ GCC_except_table1695
+ GCC_except_table1703
+ GCC_except_table1706
+ GCC_except_table1708
+ GCC_except_table1709
+ GCC_except_table1711
+ GCC_except_table1716
+ GCC_except_table1718
+ GCC_except_table1729
+ GCC_except_table1731
+ GCC_except_table1732
+ GCC_except_table1769
+ GCC_except_table1813
+ GCC_except_table1857
+ GCC_except_table1865
+ GCC_except_table1866
+ GCC_except_table1867
+ GCC_except_table1871
+ GCC_except_table1884
+ GCC_except_table1906
+ GCC_except_table1908
+ GCC_except_table1909
+ GCC_except_table1915
+ GCC_except_table1916
+ GCC_except_table1917
+ GCC_except_table1922
+ GCC_except_table1925
+ GCC_except_table1962
+ GCC_except_table1964
+ GCC_except_table1967
+ GCC_except_table1969
+ GCC_except_table2029
+ GCC_except_table2033
+ GCC_except_table2035
+ GCC_except_table2086
+ GCC_except_table2109
+ GCC_except_table2314
+ GCC_except_table2318
+ GCC_except_table2322
+ GCC_except_table2324
+ GCC_except_table2328
+ GCC_except_table2330
+ GCC_except_table2334
+ GCC_except_table2338
+ GCC_except_table2343
+ GCC_except_table2348
+ GCC_except_table2351
+ GCC_except_table2353
+ GCC_except_table2434
+ GCC_except_table2435
+ GCC_except_table2436
+ GCC_except_table2437
+ GCC_except_table2438
+ GCC_except_table2439
+ GCC_except_table2445
+ GCC_except_table2450
+ OBJC_IVAR_$_CLSCachedTimeLocationTuple._coordinates
+ OBJC_IVAR_$_CLSCachedTimeLocationTuple._endDate
+ OBJC_IVAR_$_CLSCachedTimeLocationTuple._lastValidatedDate
+ OBJC_IVAR_$_CLSCachedTimeLocationTuple._startDate
+ OBJC_IVAR_$_CLSCachedTimeLocationTuple._timeLocationIdentifier
+ OBJC_IVAR_$_CLSPublicEventStaleTuplesResult._lastQueriedDate
+ OBJC_IVAR_$_CLSPublicEventStaleTuplesResult._staleTimeLocationTuples
+ _CLSExpandedDateIntervalForTimeLocationTuple
+ _CLSExpandedEndDateForTimeLocationTuple
+ _CLSExpandedStartDateForTimeLocationTuple
+ _CLSPublicEventAnalyticsKeyInvalidatedStaleTuples
+ _CLSPublicEventAnalyticsKeyNumberOfInvalidatedStaleTuples
+ _CLSPublicEventAnalyticsKeyPercentOfTuplesInvalidated
+ _CLSPublicEventAnalyticsKeyUpdatedTupleTimestamps
+ _CLSPublicEventManagerErrorDomain
+ _CLSPublicEventManagerFullResetTupleThreshold
+ _CLSPublicEventTimeLocationTupleMaxFetchBatchSize
+ _CLSTimeLocationTupleIdentifier
+ _OBJC_CLASS_$_CLSCachedTimeLocationTuple
+ _OBJC_CLASS_$_CLSPublicEventStaleTuplesResult
+ _OBJC_METACLASS_$_CLSCachedTimeLocationTuple
+ _OBJC_METACLASS_$_CLSPublicEventStaleTuplesResult
+ _PROTOCOLS_CLSPublicEventGeoServiceClient.6
+ _PROTOCOLS_CLSPublicEventShazamServiceClient.6
+ __Block_byref_object_copy_.3933
+ __Block_byref_object_copy_.4414
+ __Block_byref_object_copy_.5779
+ __Block_byref_object_copy_.6462
+ __Block_byref_object_copy_.7507
+ __Block_byref_object_dispose_.3934
+ __Block_byref_object_dispose_.4415
+ __Block_byref_object_dispose_.5780
+ __Block_byref_object_dispose_.6463
+ __Block_byref_object_dispose_.7508
+ __IVARS_CLSPublicEventGeoServiceClient
+ __OBJC_$_CLASS_METHODS_CLSPublicEventStaleTuplesResult
+ __OBJC_$_INSTANCE_METHODS_CLSCachedTimeLocationTuple
+ __OBJC_$_INSTANCE_METHODS_CLSPublicEventStaleTuplesResult
+ __OBJC_$_INSTANCE_VARIABLES_CLSCachedTimeLocationTuple
+ __OBJC_$_INSTANCE_VARIABLES_CLSPublicEventStaleTuplesResult
+ __OBJC_$_PROP_LIST_CLSCachedTimeLocationTuple
+ __OBJC_$_PROP_LIST_CLSPublicEventStaleTuplesResult
+ __OBJC_CLASS_PROTOCOLS_$_CLSCachedTimeLocationTuple
+ __OBJC_CLASS_RO_$_CLSCachedTimeLocationTuple
+ __OBJC_CLASS_RO_$_CLSPublicEventStaleTuplesResult
+ __OBJC_METACLASS_RO_$_CLSCachedTimeLocationTuple
+ __OBJC_METACLASS_RO_$_CLSPublicEventStaleTuplesResult
+ ___56-[CLSPublicEventManager staleTuplesWithCompletionBlock:]_block_invoke
+ ___60-[CLSPublicEventCache timeLocationTuplesFromCacheWithError:]_block_invoke
+ ___68-[CLSPublicEventCache updateTimeLocationTuples:withTimestamp:error:]_block_invoke
+ ___68-[CLSPublicEventCache updateTimeLocationTuples:withTimestamp:error:]_block_invoke_2
+ ___72-[CLSPublicEventCache invalidateCacheItemsWithTimeLocationTuples:error:]_block_invoke
+ ___73-[CLSPublicEventCache invalidateCacheItemsBeforeDateWithTimestamp:error:]_block_invoke
+ ___73-[CLSPublicEventCache invalidateCacheItemsBeforeDateWithTimestamp:error:]_block_invoke_2
+ ___82-[CLSPublicEventCache _removeQueryLocationsForTimeLocationTuples:inContext:error:]_block_invoke
+ ___82-[CLSPublicEventManager invalidateStaleCacheItemsUsingServiceWithCompletionBlock:]_block_invoke
+ ___block_descriptor_40_e21_B24?0"NSArray"8^16l
+ ___block_descriptor_40_e8_32bs_e53_v24?0"CLSPublicEventStaleTuplesResult"8"NSError"16l
+ ___block_descriptor_40_e8_32s_e21_B24?0"NSArray"8^16l
+ ___block_descriptor_56_e8_32s40r48r_e5_v8?0l
+ ___block_descriptor_64_e8_32s40s48s56bs_e53_v24?0"CLSPublicEventStaleTuplesResult"8"NSError"16l
+ ___block_descriptor_72_e8_32s40s48r56r_e5_v8?0l
+ ___block_descriptor_72_e8_32s40s48s56r64r_e5_v8?0l
+ __block_literal_global.19.4413
+ __block_literal_global.3126
+ __block_literal_global.3593
+ __block_literal_global.3930
+ __block_literal_global.4447
+ __block_literal_global.5170
+ __block_literal_global.5808
+ __block_literal_global.5946
+ __block_literal_global.6250
+ __block_literal_global.6588
+ __block_literal_global.7966
+ __block_literal_global.8032
+ __block_literal_global.95.6190
+ __swift_FORCE_LOAD_$_swiftSpatial
+ __swift_FORCE_LOAD_$_swiftSpatial_$_MediaMiningKit
+ _objc_msgSend$_invalidateStaleTimeLocationTuplesInResult:allCachedTimeLocationTuples:analyticsPayload:error:
+ _objc_msgSend$_processQueryLocationsInContext:matchingPredicate:processingBlock:error:
+ _objc_msgSend$_removeQueryLocationsForTimeLocationTuples:inContext:error:
+ _objc_msgSend$dateWithTimeIntervalSince1970:
+ _objc_msgSend$emptyResult
+ _objc_msgSend$initWithCategory:localizedName:localizedSubcategories:
+ _objc_msgSend$initWithMapsIdentifierString:
+ _objc_msgSend$initWithQueryLocation:lastValidatedDate:
+ _objc_msgSend$initWithStaleLocationTuples:lastQueriedDate:
+ _objc_msgSend$initWithStartDate:endDate:coordinates:lastValidatedDate:
+ _objc_msgSend$initWithTimeLocationTuples:radius:
+ _objc_msgSend$initWithVersionString:dateOfServerUpdate:
+ _objc_msgSend$invalidateCacheItemsBeforeDateWithTimestamp:error:
+ _objc_msgSend$invalidateCacheItemsWithTimeLocationTuples:error:
+ _objc_msgSend$invalidateTimeLocationTuplesFromTuples:error:
+ _objc_msgSend$lastQueriedDate
+ _objc_msgSend$lastValidatedDate
+ _objc_msgSend$maxParametersCountForSpatialEventLookup
+ _objc_msgSend$orPredicateWithSubpredicates:
+ _objc_msgSend$staleTimeLocationTuples
+ _objc_msgSend$staleTimeLocationTuplesFromTuples:queryRadius:completionBlock:
+ _objc_msgSend$stringFromDate:
+ _objc_msgSend$timeIntervalForDate:
+ _objc_msgSend$timeLocationTuplesFromCacheWithError:
+ _objc_msgSend$updateTimeLocationTuples:withTimestamp:error:
+ _objc_msgSend$updateTimestamp
+ _swift_arrayInitWithCopy
+ _symbolic So31CLSPublicEventStaleTuplesResultCSgSo7NSErrorCSgIeyBhyy_
+ _symbolic So7NSArrayC
+ _symbolic _____ySS______pG s18_DictionaryStorageC So20CLSTimeLocationTupleP
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 10Foundation4DateV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 12ShazamEvents12EventServiceV19GeoRegionDescriptorV
+ objectdestroy.12Tm
+ objectdestroy.19Tm
+ sCLSDateHelperGMTTimeZone.5162
- -[CLSPublicEventCache invalidateCacheItemsBeforeDateWithTimestamp:]
- -[CLSPublicEventManager invalidateCacheItemsBeforeDateWithTimestamp:]
- GCC_except_table1112
- GCC_except_table1207
- GCC_except_table1374
- GCC_except_table1383
- GCC_except_table1388
- GCC_except_table1416
- GCC_except_table1418
- GCC_except_table1468
- GCC_except_table1474
- GCC_except_table1476
- GCC_except_table1481
- GCC_except_table1500
- GCC_except_table1679
- GCC_except_table1680
- GCC_except_table1685
- GCC_except_table1686
- GCC_except_table1687
- GCC_except_table1696
- GCC_except_table1699
- GCC_except_table1707
- GCC_except_table1710
- GCC_except_table1712
- GCC_except_table1717
- GCC_except_table1723
- GCC_except_table1724
- GCC_except_table1765
- GCC_except_table1798
- GCC_except_table1842
- GCC_except_table1850
- GCC_except_table1851
- GCC_except_table1852
- GCC_except_table1856
- GCC_except_table1869
- GCC_except_table1872
- GCC_except_table1879
- GCC_except_table1891
- GCC_except_table1893
- GCC_except_table1900
- GCC_except_table1901
- GCC_except_table1907
- GCC_except_table1910
- GCC_except_table1947
- GCC_except_table1949
- GCC_except_table1952
- GCC_except_table1955
- GCC_except_table2010
- GCC_except_table2014
- GCC_except_table2016
- GCC_except_table2067
- GCC_except_table2090
- GCC_except_table2286
- GCC_except_table2290
- GCC_except_table2294
- GCC_except_table2296
- GCC_except_table2298
- GCC_except_table2302
- GCC_except_table2306
- GCC_except_table2311
- GCC_except_table2396
- GCC_except_table2397
- GCC_except_table2398
- GCC_except_table2399
- GCC_except_table2400
- GCC_except_table2401
- GCC_except_table2407
- GCC_except_table2412
- _PROTOCOLS_CLSPublicEventGeoServiceClient.4
- _PROTOCOLS_CLSPublicEventShazamServiceClient.4
- __Block_byref_object_copy_.3925
- __Block_byref_object_copy_.4406
- __Block_byref_object_copy_.5732
- __Block_byref_object_copy_.6384
- __Block_byref_object_copy_.7371
- __Block_byref_object_dispose_.3926
- __Block_byref_object_dispose_.4407
- __Block_byref_object_dispose_.5733
- __Block_byref_object_dispose_.6385
- __Block_byref_object_dispose_.7372
- __IVARS_CLSPublicEventShazamServiceClient
- ___67-[CLSPublicEventCache invalidateCacheItemsBeforeDateWithTimestamp:]_block_invoke
- ___67-[CLSPublicEventCache invalidateCacheItemsBeforeDateWithTimestamp:]_block_invoke_2
- ___block_descriptor_40_e8_32s_e49_v24?0"NSManagedObjectContext"8"NSMutableSet"16l
- __block_literal_global.19.4405
- __block_literal_global.3118
- __block_literal_global.3585
- __block_literal_global.3922
- __block_literal_global.4439
- __block_literal_global.5162
- __block_literal_global.5761
- __block_literal_global.5899
- __block_literal_global.6172
- __block_literal_global.6510
- __block_literal_global.7795
- __block_literal_global.7861
- __block_literal_global.95.6112
- _objc_msgSend$expandedEndDate
- _objc_msgSend$expandedStartDate
- _objc_msgSend$invalidateCacheItemsBeforeDateWithTimestamp:
- _objc_msgSend$processPendingChanges
- _objc_msgSend$queryLocations
- _objc_retainAutoreleaseReturnValue
- objectdestroy.18Tm
- objectdestroy.9Tm
- sCLSDateHelperGMTTimeZone.5154

```

## EventKit

> `/System/Library/Frameworks/EventKit.framework/Versions/A/EventKit`

```diff

-1934.3.1.0.0
-  __TEXT.__text: 0x16c64c
-  __TEXT.__auth_stubs: 0x17f0
-  __TEXT.__objc_methlist: 0x1560c
+1934.4.8.0.0
+  __TEXT.__text: 0x16dd74
+  __TEXT.__auth_stubs: 0x17e0
+  __TEXT.__objc_methlist: 0x1565c
   __TEXT.__const: 0xe58
-  __TEXT.__cstring: 0xbd7e
-  __TEXT.__oslogstring: 0xe16e
-  __TEXT.__gcc_except_tab: 0x3b4c
+  __TEXT.__cstring: 0xb87f
+  __TEXT.__oslogstring: 0xe19e
+  __TEXT.__gcc_except_tab: 0x3a5c
   __TEXT.__dlopen_cstrs: 0x47c
   __TEXT.__ustring: 0x1a0
   __TEXT.__swift5_typeref: 0x590

   __TEXT.__swift_as_entry: 0x14
   __TEXT.__swift_as_ret: 0x14
   __TEXT.__swift5_capture: 0x10
-  __TEXT.__unwind_info: 0x55b8
-  __TEXT.__eh_frame: 0x3a0
-  __TEXT.__objc_classname: 0x1b32
-  __TEXT.__objc_methname: 0x2eb38
-  __TEXT.__objc_methtype: 0x49cf
-  __TEXT.__objc_stubs: 0x210a0
-  __DATA_CONST.__got: 0x1748
+  __TEXT.__unwind_info: 0x5d10
+  __TEXT.__eh_frame: 0x348
+  __TEXT.__objc_classname: 0x1cd9
+  __TEXT.__objc_methname: 0x2eee0
+  __TEXT.__objc_methtype: 0x4a46
+  __TEXT.__objc_stubs: 0x21420
+  __DATA_CONST.__got: 0x1758
   __DATA_CONST.__const: 0x1298
   __DATA_CONST.__objc_classlist: 0x768
   __DATA_CONST.__objc_catlist: 0xa0
   __DATA_CONST.__objc_protolist: 0x220
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xac48
+  __DATA_CONST.__objc_selrefs: 0xac78
   __DATA_CONST.__objc_protorefs: 0x50
   __DATA_CONST.__objc_superrefs: 0x500
   __DATA_CONST.__objc_arraydata: 0x5d8
-  __AUTH_CONST.__auth_got: 0xc08
+  __AUTH_CONST.__auth_got: 0xc00
   __AUTH_CONST.__auth_ptr: 0x210
   __AUTH_CONST.__const: 0x5f48
   __AUTH_CONST.__cfstring: 0x9dc0
-  __AUTH_CONST.__objc_const: 0x176f8
+  __AUTH_CONST.__objc_const: 0x17708
   __AUTH_CONST.__objc_intobj: 0x6d8
   __AUTH_CONST.__objc_arrayobj: 0x1f8
   __AUTH_CONST.__objc_dictobj: 0x1b8

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 0B9ACD01-2919-3330-A0DC-37A8293048A5
-  Functions: 9125
-  Symbols:   18507
+  UUID: A8C3C5BA-321A-30CC-9867-D4922D097F9D
+  Functions: 9174
+  Symbols:   18683
   CStrings:  0
 
Symbols:
+ +[EKEventStore realAuthorizationStatusForEntityType:preferredConnection:]
+ +[EKSpotlightSearch reindexingInProgress]
+ -[EKBirthdayListener incrementalUpdateWithContext:].cold.3
+ -[EKEvent passthroughSpotlightAttributes]
+ -[EKEvent setPassthroughSpotlightAttributes:]
+ -[EKEventStore _trimCaches]
+ -[EKEventStore partialReset]
+ GCC_except_table119
+ GCC_except_table142
+ GCC_except_table154
+ GCC_except_table158
+ GCC_except_table160
+ GCC_except_table163
+ GCC_except_table188
+ GCC_except_table197
+ GCC_except_table199
+ GCC_except_table206
+ GCC_except_table213
+ GCC_except_table216
+ GCC_except_table219
+ GCC_except_table254
+ GCC_except_table258
+ GCC_except_table260
+ GCC_except_table263
+ GCC_except_table266
+ GCC_except_table269
+ GCC_except_table271
+ GCC_except_table273
+ GCC_except_table277
+ GCC_except_table281
+ GCC_except_table290
+ GCC_except_table292
+ GCC_except_table294
+ GCC_except_table299
+ GCC_except_table302
+ GCC_except_table308
+ GCC_except_table311
+ GCC_except_table346
+ GCC_except_table348
+ GCC_except_table349
+ GCC_except_table351
+ GCC_except_table379
+ GCC_except_table383
+ GCC_except_table385
+ GCC_except_table387
+ GCC_except_table389
+ GCC_except_table391
+ GCC_except_table396
+ GCC_except_table400
+ GCC_except_table404
+ GCC_except_table405
+ GCC_except_table408
+ GCC_except_table410
+ GCC_except_table417
+ GCC_except_table420
+ GCC_except_table423
+ GCC_except_table428
+ GCC_except_table43
+ GCC_except_table440
+ GCC_except_table444
+ GCC_except_table449
+ GCC_except_table470
+ GCC_except_table475
+ GCC_except_table479
+ GCC_except_table481
+ GCC_except_table482
+ GCC_except_table491
+ GCC_except_table495
+ GCC_except_table498
+ GCC_except_table501
+ GCC_except_table505
+ GCC_except_table508
+ GCC_except_table534
+ GCC_except_table536
+ GCC_except_table555
+ GCC_except_table568
+ GCC_except_table582
+ GCC_except_table591
+ GCC_except_table604
+ GCC_except_table618
+ GCC_except_table620
+ GCC_except_table624
+ GCC_except_table643
+ GCC_except_table675
+ GCC_except_table677
+ GCC_except_table679
+ GCC_except_table69
+ GCC_except_table721
+ GCC_except_table725
+ GCC_except_table727
+ GCC_except_table743
+ GCC_except_table750
+ GCC_except_table753
+ GCC_except_table760
+ GCC_except_table767
+ GCC_except_table775
+ GCC_except_table777
+ GCC_except_table779
+ GCC_except_table781
+ GCC_except_table787
+ GCC_except_table789
+ GCC_except_table791
+ GCC_except_table806
+ GCC_except_table810
+ GCC_except_table83
+ GCC_except_table868
+ GCC_except_table897
+ _OBJC_CLASS_$_CADSpotlightDefaults
+ _OUTLINED_FUNCTION_24
+ _OUTLINED_FUNCTION_25
+ _OUTLINED_FUNCTION_26
+ _OUTLINED_FUNCTION_27
+ _OUTLINED_FUNCTION_28
+ _OUTLINED_FUNCTION_29
+ _OUTLINED_FUNCTION_30
+ _OUTLINED_FUNCTION_31
+ _OUTLINED_FUNCTION_32
+ _OUTLINED_FUNCTION_33
+ _OUTLINED_FUNCTION_34
+ _OUTLINED_FUNCTION_35
+ _OUTLINED_FUNCTION_36
+ _OUTLINED_FUNCTION_37
+ _OUTLINED_FUNCTION_38
+ _OUTLINED_FUNCTION_39
+ __99-[EKSpotlightSearch initWithSearchWithCSQuery:inStore:inCalendars:resultHandler:completionHandler:]_block_invoke.15
+ __99-[EKSpotlightSearch initWithSearchWithCSQuery:inStore:inCalendars:resultHandler:completionHandler:]_block_invoke.18
+ ___27-[EKEventStore _trimCaches]_block_invoke
+ ___27-[EKEventStore _trimCaches]_block_invoke_2
+ ___block_descriptor_56_e8_32s40s48r_e21_v24?0"NSArray"8^B16l
+ __block_literal_global.1726
+ _kCalEventPassthroughSpotlightAttributes
+ _objc_msgSend$_trimCaches
+ _objc_msgSend$batchedEventsMatchingPredicate:batchSize:error:handler:
+ _objc_msgSend$beginSearchForTerm:
+ _objc_msgSend$cachedMeltedObjects
+ _objc_msgSend$conferenceRoomForSource:
+ _objc_msgSend$conferenceRoomSearchResults
+ _objc_msgSend$contactsSearchResults
+ _objc_msgSend$decodeObjectForKey:
+ _objc_msgSend$eventsSearchResults
+ _objc_msgSend$initWithBool:
+ _objc_msgSend$initWithUnsignedInteger:
+ _objc_msgSend$insertedPersistentObjectWithEntityName:
+ _objc_msgSend$isPendingInsert
+ _objc_msgSend$mapCompletionSearchResults
+ _objc_msgSend$partialReset
+ _objc_msgSend$persistentObjectWithEntityName:
+ _objc_msgSend$realAuthorizationStatusForEntityType:preferredConnection:
+ _objc_msgSend$recentsSearchResults
+ _objc_msgSend$reindexingInProgress
+ _objc_msgSend$resultsPending
+ _objc_msgSend$searchFor:onSource:withContext:
+ _objc_msgSend$setCachedMeltedObjects:
+ _objc_msgSend$setFindPeople:
+ _objc_msgSend$setFindRecents:
+ _objc_msgSend$setLocalCustomObject:forKey:
+ _objc_msgSend$setSupportedSearchTypes:
+ _objc_msgSend$setUseDirectorySearch:
+ _objc_msgSend$textualSearchResults
+ _objc_msgSend$updatedPropertiesWithOnlyPersistentObjects
+ _objc_msgSend$virtualObjectIDWithEntityType:
+ _swift_bridgeObjectRelease_n
- GCC_except_table118
- GCC_except_table141
- GCC_except_table146
- GCC_except_table157
- GCC_except_table159
- GCC_except_table162
- GCC_except_table183
- GCC_except_table187
- GCC_except_table196
- GCC_except_table198
- GCC_except_table212
- GCC_except_table215
- GCC_except_table218
- GCC_except_table253
- GCC_except_table257
- GCC_except_table259
- GCC_except_table262
- GCC_except_table265
- GCC_except_table268
- GCC_except_table270
- GCC_except_table272
- GCC_except_table276
- GCC_except_table280
- GCC_except_table289
- GCC_except_table291
- GCC_except_table293
- GCC_except_table298
- GCC_except_table301
- GCC_except_table307
- GCC_except_table310
- GCC_except_table345
- GCC_except_table347
- GCC_except_table350
- GCC_except_table378
- GCC_except_table382
- GCC_except_table384
- GCC_except_table386
- GCC_except_table388
- GCC_except_table390
- GCC_except_table395
- GCC_except_table398
- GCC_except_table403
- GCC_except_table407
- GCC_except_table409
- GCC_except_table416
- GCC_except_table419
- GCC_except_table422
- GCC_except_table427
- GCC_except_table438
- GCC_except_table439
- GCC_except_table443
- GCC_except_table445
- GCC_except_table469
- GCC_except_table474
- GCC_except_table478
- GCC_except_table480
- GCC_except_table490
- GCC_except_table494
- GCC_except_table497
- GCC_except_table500
- GCC_except_table504
- GCC_except_table507
- GCC_except_table533
- GCC_except_table535
- GCC_except_table553
- GCC_except_table563
- GCC_except_table577
- GCC_except_table586
- GCC_except_table599
- GCC_except_table613
- GCC_except_table615
- GCC_except_table619
- GCC_except_table638
- GCC_except_table670
- GCC_except_table672
- GCC_except_table674
- GCC_except_table68
- GCC_except_table716
- GCC_except_table720
- GCC_except_table722
- GCC_except_table738
- GCC_except_table740
- GCC_except_table748
- GCC_except_table75
- GCC_except_table755
- GCC_except_table762
- GCC_except_table770
- GCC_except_table772
- GCC_except_table774
- GCC_except_table776
- GCC_except_table782
- GCC_except_table784
- GCC_except_table786
- GCC_except_table801
- GCC_except_table805
- GCC_except_table82
- GCC_except_table863
- GCC_except_table892
- __51-[EKBirthdayListener incrementalUpdateWithContext:]_block_invoke.cold.4
- __51-[EKBirthdayListener incrementalUpdateWithContext:]_block_invoke.cold.5
- __99-[EKSpotlightSearch initWithSearchWithCSQuery:inStore:inCalendars:resultHandler:completionHandler:]_block_invoke.14
- __99-[EKSpotlightSearch initWithSearchWithCSQuery:inStore:inCalendars:resultHandler:completionHandler:]_block_invoke.17
- ___block_descriptor_48_e8_32s40s_e21_v24?0"EKEvent"8^B16l
- __block_literal_global.1724
- _objc_msgSend$enumerateEventsMatchingPredicate:usingBlock:
- _objc_msgSend$isObjectInserted:
- _swift_bridgeObjectRetain_n

```

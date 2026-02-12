## EventKit

> `/System/Library/Frameworks/EventKit.framework/Versions/A/EventKit`

```diff

-1934.2.3.0.0
-  __TEXT.__text: 0x16c5b4
+1934.3.1.0.0
+  __TEXT.__text: 0x16c64c
   __TEXT.__auth_stubs: 0x17f0
-  __TEXT.__objc_methlist: 0x155f4
+  __TEXT.__objc_methlist: 0x1560c
   __TEXT.__const: 0xe58
-  __TEXT.__cstring: 0xbd6e
-  __TEXT.__oslogstring: 0xe12e
+  __TEXT.__cstring: 0xbd7e
+  __TEXT.__oslogstring: 0xe16e
   __TEXT.__gcc_except_tab: 0x3b4c
   __TEXT.__dlopen_cstrs: 0x47c
   __TEXT.__ustring: 0x1a0

   __TEXT.__swift_as_entry: 0x14
   __TEXT.__swift_as_ret: 0x14
   __TEXT.__swift5_capture: 0x10
-  __TEXT.__unwind_info: 0x55c0
+  __TEXT.__unwind_info: 0x55b8
   __TEXT.__eh_frame: 0x3a0
-  __TEXT.__objc_classname: 0x1b2e
-  __TEXT.__objc_methname: 0x2eb03
-  __TEXT.__objc_methtype: 0x497e
-  __TEXT.__objc_stubs: 0x21080
+  __TEXT.__objc_classname: 0x1b32
+  __TEXT.__objc_methname: 0x2eb38
+  __TEXT.__objc_methtype: 0x49cf
+  __TEXT.__objc_stubs: 0x210a0
   __DATA_CONST.__got: 0x1748
   __DATA_CONST.__const: 0x1298
   __DATA_CONST.__objc_classlist: 0x768
   __DATA_CONST.__objc_catlist: 0xa0
   __DATA_CONST.__objc_protolist: 0x220
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xac40
+  __DATA_CONST.__objc_selrefs: 0xac48
   __DATA_CONST.__objc_protorefs: 0x50
   __DATA_CONST.__objc_superrefs: 0x500
   __DATA_CONST.__objc_arraydata: 0x5d8
   __AUTH_CONST.__auth_got: 0xc08
   __AUTH_CONST.__auth_ptr: 0x210
-  __AUTH_CONST.__const: 0x5f18
+  __AUTH_CONST.__const: 0x5f48
   __AUTH_CONST.__cfstring: 0x9dc0
-  __AUTH_CONST.__objc_const: 0x17650
+  __AUTH_CONST.__objc_const: 0x176f8
   __AUTH_CONST.__objc_intobj: 0x6d8
   __AUTH_CONST.__objc_arrayobj: 0x1f8
   __AUTH_CONST.__objc_dictobj: 0x1b8
   __AUTH_CONST.__objc_doubleobj: 0x100
   __AUTH.__objc_data: 0x2b90
   __AUTH.__data: 0x1e0
-  __DATA.__objc_ivar: 0xd08
+  __DATA.__objc_ivar: 0xd1c
   __DATA.__data: 0x1b30
   __DATA.__bss: 0xaf0
   __DATA.__common: 0x58

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: CB318C32-F3EE-3E7A-99D2-331751505221
-  Functions: 9121
-  Symbols:   18496
+  UUID: 0B9ACD01-2919-3330-A0DC-37A8293048A5
+  Functions: 9125
+  Symbols:   18507
   CStrings:  0
 
Symbols:
+ -[EKEventStore batchedEventsMatchingPredicate:batchSize:error:handler:]
+ -[EKEventStore batchedEventsMatchingPredicate:batchSize:error:handler:].cold.1
+ -[EKPredicateSearch stepWithBatchSize:completed:error:]
+ GCC_except_table38
+ GCC_except_table44
+ GCC_except_table670
+ GCC_except_table672
+ GCC_except_table674
+ OBJC_IVAR_$_EKPredicateSearch._batchError
+ OBJC_IVAR_$_EKPredicateSearch._batchSize
+ OBJC_IVAR_$_EKPredicateSearch._batchingEnabled
+ OBJC_IVAR_$_EKPredicateSearch._returnedFirstBatch
+ OBJC_IVAR_$_EKPredicateSearch._returnedLastBatch
+ _OBJC_$_PROP_LIST_EKPredicateMonitor.137
+ __32-[EKDaemonConnection disconnect]_block_invoke.336
+ __47-[EKDaemonConnection setInitializationOptions:]_block_invoke.339
+ __47-[EKDaemonConnection setInitializationOptions:]_block_invoke.339.cold.1
+ __80-[EKPredicateSearch _startProcessingWithCompletion:synchronous:processor:queue:]_block_invoke.66
+ ___block_descriptor_56_e8_32s40bs48bs_e23_v24?0i8"NSArray"12B20l
+ ___copy_helper_block_e8_32s40b48b
+ __block_literal_global.75
+ __block_literal_global.78
+ _objc_msgSend$CADDatabaseFetchEventsWithPredicate:fetchIdentifier:batchSize:reply:
+ _objc_msgSend$stepWithBatchSize:completed:error:
- -[EKEventStore predicateForRandomMasterEventsWithStartDate:endDate:needToHaveAttendee:needToHaveLocation:allDay:filteredOutTitles:limit:calendars:]
- GCC_except_table35
- GCC_except_table669
- GCC_except_table671
- GCC_except_table673
- _OBJC_$_PROP_LIST_EKPredicateMonitor.136
- __32-[EKDaemonConnection disconnect]_block_invoke.333
- __47-[EKDaemonConnection setInitializationOptions:]_block_invoke.336
- __47-[EKDaemonConnection setInitializationOptions:]_block_invoke.336.cold.1
- __block_literal_global.71
- __block_literal_global.74
- _objc_msgSend$initWithEntityType:filters:calendars:limit:randomize:

```

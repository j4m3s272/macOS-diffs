## CalendarDaemon

> `/System/Library/PrivateFrameworks/CalendarDaemon.framework/Versions/A/CalendarDaemon`

```diff

-1224.2.3.0.0
-  __TEXT.__text: 0x783a0
+1224.3.1.0.0
+  __TEXT.__text: 0x7904c
   __TEXT.__auth_stubs: 0x3550
-  __TEXT.__objc_methlist: 0x60a4
+  __TEXT.__objc_methlist: 0x60fc
   __TEXT.__cstring: 0x7030
   __TEXT.__const: 0x160
-  __TEXT.__oslogstring: 0x8168
-  __TEXT.__gcc_except_tab: 0x1cd4
+  __TEXT.__oslogstring: 0x8262
+  __TEXT.__gcc_except_tab: 0x1d00
   __TEXT.__dlopen_cstrs: 0xc0
   __TEXT.__ustring: 0x4
-  __TEXT.__unwind_info: 0x1af0
-  __TEXT.__objc_classname: 0x142f
-  __TEXT.__objc_methname: 0xe5ef
-  __TEXT.__objc_methtype: 0x6759
-  __TEXT.__objc_stubs: 0x96a0
+  __TEXT.__unwind_info: 0x1b20
+  __TEXT.__objc_classname: 0x1444
+  __TEXT.__objc_methname: 0xe67a
+  __TEXT.__objc_methtype: 0x68f5
+  __TEXT.__objc_stubs: 0x9700
   __DATA_CONST.__got: 0x960
   __DATA_CONST.__const: 0x550
-  __DATA_CONST.__objc_classlist: 0x3e8
+  __DATA_CONST.__objc_classlist: 0x3f0
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x1c0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3058
+  __DATA_CONST.__objc_selrefs: 0x3070
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x298
+  __DATA_CONST.__objc_superrefs: 0x2a0
   __DATA_CONST.__objc_arraydata: 0x350
   __AUTH_CONST.__auth_got: 0x1ab8
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x2570
+  __AUTH_CONST.__const: 0x25a0
   __AUTH_CONST.__cfstring: 0x7960
-  __AUTH_CONST.__objc_const: 0xbf10
+  __AUTH_CONST.__objc_const: 0xc110
   __AUTH_CONST.__objc_intobj: 0x468
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH.__objc_data: 0xf28
+  __AUTH.__objc_data: 0xf78
   __AUTH.__data: 0xa50
-  __DATA.__objc_ivar: 0x778
+  __DATA.__objc_ivar: 0x798
   __DATA.__data: 0x16c8
   __DATA.__bss: 0x130
   __DATA_DIRTY.__objc_data: 0x17e8

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libz.1.dylib
-  UUID: B1307471-5AC3-374B-B20C-E178B9FE24FA
-  Functions: 2199
-  Symbols:   6742
+  UUID: 75AA61BC-F8F9-392F-9DA7-2BBB2F9FB4B8
+  Functions: 2206
+  Symbols:   6770
   CStrings:  0
 
Symbols:
+ +[CADFetchCalendarItemsWithPredicateOperation queryDatabase:withID:batchSize:batchToken:predicate:connection:serializer:cancellationToken:completed:]
+ -[CADBatchedFetchAgent .cxx_destruct]
+ -[CADBatchedFetchAgent fetchBatch:complete:]
+ -[CADBatchedFetchAgent initWithPredicate:connection:token:]
+ -[CADBatchedFetchAgent loadDatabaseIDs]
+ -[CADBatchedFetchAgent token]
+ -[CADFetchedObjectSerializer count]
+ -[CADPredicate copyNextBatchFromDatabase:batchSize:complete:]
+ -[CADPropertySearchPredicate copyNextBatchFromDatabase:batchSize:complete:]
+ -[CADXPCImplementation(CADCalendarItemOperationGroup) CADDatabaseFetchEventsWithPredicate:fetchIdentifier:batchSize:reply:]
+ OBJC_IVAR_$_CADBatchedFetchAgent._conn
+ OBJC_IVAR_$_CADBatchedFetchAgent._databaseIDs
+ OBJC_IVAR_$_CADBatchedFetchAgent._databaseIndex
+ OBJC_IVAR_$_CADBatchedFetchAgent._predicate
+ OBJC_IVAR_$_CADBatchedFetchAgent._token
+ OBJC_IVAR_$_CADPropertySearchPredicate._batchOffset
+ OBJC_IVAR_$_CADPropertySearchPredicate._databaseID
+ OBJC_IVAR_$_CADPropertySearchPredicate._types
+ OBJC_IVAR_$_CADPropertySearchPredicate._values
+ OBJC_IVAR_$_CADPropertySearchPredicate._whereClause
+ _OBJC_CLASS_$_CADBatchedFetchAgent
+ _OBJC_METACLASS_$_CADBatchedFetchAgent
+ __OBJC_$_INSTANCE_METHODS_CADBatchedFetchAgent
+ __OBJC_$_INSTANCE_VARIABLES_CADBatchedFetchAgent
+ __OBJC_$_PROP_LIST_CADBatchedFetchAgent
+ __OBJC_CLASS_PROTOCOLS_$_CADBatchedFetchAgent
+ __OBJC_CLASS_RO_$_CADBatchedFetchAgent
+ __OBJC_METACLASS_RO_$_CADBatchedFetchAgent
+ ___39-[CADBatchedFetchAgent loadDatabaseIDs]_block_invoke
+ ___44-[CADBatchedFetchAgent fetchBatch:complete:]_block_invoke
+ ___block_descriptor_68_e8_32s40s48r56r_e340_v20?0i8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}12l
+ __block_literal_global.376
+ _objc_msgSend$copyNextBatchFromDatabase:batchSize:complete:
+ _objc_msgSend$fetchBatch:complete:
+ _objc_msgSend$initWithPredicate:connection:token:
+ _objc_msgSend$loadDatabaseIDs
+ _objc_msgSend$queryDatabase:withID:batchSize:batchToken:predicate:connection:serializer:cancellationToken:completed:
- +[CADFetchCalendarItemsWithPredicateOperation queryDatabase:withID:predicate:connection:serializer:cancellationToken:]
- -[CADPropertySearchPredicate initWithEntityType:filters:calendars:limit:randomize:]
- -[CADPropertySearchPredicate initWithEntityType:filters:calendars:source:limit:randomize:]
- -[CADPropertySearchPredicate limit]
- -[CADPropertySearchPredicate randomize]
- OBJC_IVAR_$_CADPropertySearchPredicate._limit
- OBJC_IVAR_$_CADPropertySearchPredicate._randomize
- __block_literal_global.372
- _objc_msgSend$initWithEntityType:filters:calendars:source:limit:randomize:
- _objc_msgSend$queryDatabase:withID:predicate:connection:serializer:cancellationToken:

```

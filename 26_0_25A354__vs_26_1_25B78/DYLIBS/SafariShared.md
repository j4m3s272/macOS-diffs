## SafariShared

> `/System/iOSSupport/System/Library/PrivateFrameworks/SafariShared.framework/Versions/A/SafariShared`

```diff

-622.1.22.11.14
-  __TEXT.__text: 0x16ed68
+622.2.11.11.9
+  __TEXT.__text: 0x16f2ec
   __TEXT.__auth_stubs: 0x1fb0
-  __TEXT.__objc_methlist: 0x11254
-  __TEXT.__const: 0xa4388
-  __TEXT.__gcc_except_tab: 0x1c98c
-  __TEXT.__cstring: 0x18c60
+  __TEXT.__objc_methlist: 0x1125c
+  __TEXT.__const: 0xa4568
+  __TEXT.__gcc_except_tab: 0x1ca30
+  __TEXT.__cstring: 0x18c90
   __TEXT.__ustring: 0xcb42
-  __TEXT.__oslogstring: 0xe1e2
+  __TEXT.__oslogstring: 0xe242
   __TEXT.__dlopen_cstrs: 0xe9
   __TEXT.__constg_swiftt: 0x134
   __TEXT.__swift5_typeref: 0xfc

   __TEXT.__swift5_assocty: 0x60
   __TEXT.__swift5_proto: 0x24
   __TEXT.__swift5_types: 0x18
-  __TEXT.__unwind_info: 0xa2a0
+  __TEXT.__unwind_info: 0xa2b0
   __TEXT.__objc_classname: 0x2ae6
-  __TEXT.__objc_methname: 0x30d61
-  __TEXT.__objc_methtype: 0x9a04
-  __TEXT.__objc_stubs: 0x1ae20
+  __TEXT.__objc_methname: 0x30ddf
+  __TEXT.__objc_methtype: 0x9a3a
+  __TEXT.__objc_stubs: 0x1aea0
   __DATA_CONST.__got: 0x12e8
-  __DATA_CONST.__const: 0x13b10
+  __DATA_CONST.__const: 0x13af8
   __DATA_CONST.__objc_classlist: 0x9c0
   __DATA_CONST.__objc_catlist: 0x80
   __DATA_CONST.__objc_protolist: 0x258
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x9698
+  __DATA_CONST.__objc_selrefs: 0x96b0
   __DATA_CONST.__objc_protorefs: 0x88
   __DATA_CONST.__objc_superrefs: 0x7d0
   __DATA_CONST.__objc_arraydata: 0x990
   __AUTH_CONST.__auth_got: 0xff0
   __AUTH_CONST.__auth_ptr: 0x100
-  __AUTH_CONST.__const: 0x2cf8
-  __AUTH_CONST.__cfstring: 0x15e60
+  __AUTH_CONST.__const: 0x2cb8
+  __AUTH_CONST.__cfstring: 0x15f20
   __AUTH_CONST.__objc_const: 0x1e6b8
   __AUTH_CONST.__objc_intobj: 0x4f8
   __AUTH_CONST.__objc_arrayobj: 0x2a0

   __AUTH.__objc_data: 0x2e50
   __AUTH.__data: 0xe0
   __DATA.__objc_ivar: 0x13b8
-  __DATA.__data: 0x2fb0
+  __DATA.__data: 0x2fe8
   __DATA.__bss: 0xcc0
   __DATA_DIRTY.__objc_data: 0x32f0
-  __DATA_DIRTY.__data: 0xe8
+  __DATA_DIRTY.__data: 0xd8
   __DATA_DIRTY.__bss: 0x6b0
   __DATA_DIRTY.__common: 0x20
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 0F463B2B-97E8-332C-BBBF-A42FD2F5B795
-  Functions: 8747
-  Symbols:   21643
+  UUID: 4433E2B7-344B-334B-952A-D53BC63A620C
+  Functions: 8748
+  Symbols:   21645
   CStrings:  0
 
Symbols:
+ +[WBSSiriIntelligenceDonor _safariCSSearchableIndex]
+ -[NSURL(SafariSharedExtras) safari_looksLikeAboutSrcdocURL]
+ -[WBSHistory historyStoreDidFailDatabaseIntegrityCheck:error:databaseURLs:]
+ -[WBSHistoryServiceStore _databaseURLs]
+ _WBSAboutSrcdocString
+ __112-[WBSSiriIntelligenceDonor _indexCoreSpotlightData:filterDeletedHistoryItems:onDispatchQueue:completionHandler:]_block_invoke.174
+ __114-[WBSSiriIntelligenceDonor reindexBookmarkAndHistoryItemsWithIdentifiers:allBookmarks:withAcknowledgementHandler:]_block_invoke.161
+ __114-[WBSSiriIntelligenceDonor reindexBookmarkAndHistoryItemsWithIdentifiers:allBookmarks:withAcknowledgementHandler:]_block_invoke.161.cold.1
+ __114-[WBSSiriIntelligenceDonor reindexBookmarkAndHistoryItemsWithIdentifiers:allBookmarks:withAcknowledgementHandler:]_block_invoke.162
+ __114-[WBSSiriIntelligenceDonor reindexBookmarkAndHistoryItemsWithIdentifiers:allBookmarks:withAcknowledgementHandler:]_block_invoke.162.cold.1
+ __32-[WBSHistoryServiceStore _load:]_block_invoke.37
+ __32-[WBSHistoryServiceStore _load:]_block_invoke.37.cold.1
+ __32-[WBSHistoryServiceStore _load:]_block_invoke.37.cold.2
+ __32-[WBSHistoryServiceStore _load:]_block_invoke.38
+ __32-[WBSHistoryServiceStore _load:]_block_invoke.43
+ __32-[WBSHistoryServiceStore _load:]_block_invoke.43.cold.1
+ __32-[WBSHistoryServiceStore _load:]_block_invoke.46
+ __32-[WBSHistoryServiceStore _load:]_block_invoke.46.cold.1
+ __32-[WBSHistoryServiceStore _load:]_block_invoke.51
+ __32-[WBSHistoryServiceStore _load:]_block_invoke.53
+ __46-[WBSHistoryServiceStore _scheduleMaintenance]_block_invoke.78
+ __46-[WBSHistoryServiceStore _scheduleMaintenance]_block_invoke_2.80
+ __46-[WBSHistoryServiceStore _scheduleMaintenance]_block_invoke_2.80.cold.1
+ __52-[WBSHistoryServiceStore loadWithCompletionHandler:]_block_invoke.18
+ __52-[WBSHistoryServiceStore loadWithCompletionHandler:]_block_invoke.20
+ __52-[WBSHistoryServiceStore loadWithCompletionHandler:]_block_invoke.23
+ __56-[WBSHistoryServiceStore handleEvent:completionHandler:]_block_invoke.117
+ __56-[WBSHistoryServiceStore handleEvent:completionHandler:]_block_invoke.122.cold.1
+ __56-[WBSHistoryServiceStore handleEvent:completionHandler:]_block_invoke.123
+ __56-[WBSHistoryServiceStore handleEvent:completionHandler:]_block_invoke.123.cold.1
+ __56-[WBSHistoryServiceStore handleEvent:completionHandler:]_block_invoke.123.cold.2
+ __56-[WBSHistoryServiceStore handleEvent:completionHandler:]_block_invoke.125
+ __58-[WBSHistoryServiceStore _loadOnDatabaseQueue:readHandle:]_block_invoke.29
+ __58-[WBSHistoryServiceStore _loadOnDatabaseQueue:readHandle:]_block_invoke.32
+ __64-[WBSHistoryServiceStore _connectWithOptions:completionHandler:]_block_invoke.16
+ __64-[WBSHistoryServiceStore _connectWithOptions:completionHandler:]_block_invoke.16.cold.1
+ __75-[WBSHistoryServiceStore removePastHistoryVisitsForItem:completionHandler:]_block_invoke.67
+ __75-[WBSHistoryServiceStore removePastHistoryVisitsForItem:completionHandler:]_block_invoke.67.cold.1
+ __75-[WBSHistoryServiceStore removePastHistoryVisitsForItem:completionHandler:]_block_invoke.69
+ __75-[WBSHistoryServiceStore removePastHistoryVisitsForItem:completionHandler:]_block_invoke.69.cold.1
+ __76-[WBSSiriIntelligenceDonor removeAllCoreSpotlightHistoryDataDonatedBySafari]_block_invoke.175
+ __76-[WBSSiriIntelligenceDonor removeAllCoreSpotlightHistoryDataDonatedBySafari]_block_invoke.175.cold.1
+ __76-[WBSSiriIntelligenceDonor removeAllCoreSpotlightHistoryDataDonatedBySafari]_block_invoke.175.cold.2
+ __87-[WBSSiriIntelligenceDonor donateSafariBookmarksToCoreSpotlight:withCompletionHandler:]_block_invoke.142
+ __87-[WBSSiriIntelligenceDonor donateSafariBookmarksToCoreSpotlight:withCompletionHandler:]_block_invoke.150
+ __88-[WBSHistoryServiceStore clearHistoryVisitsAddedAfterDate:beforeDate:completionHandler:]_block_invoke.72
+ __88-[WBSHistoryServiceStore clearHistoryVisitsAddedAfterDate:beforeDate:completionHandler:]_block_invoke.73
+ __89-[WBSSiriIntelligenceDonor reindexAllBookmarkAndHistoryItems:withAcknowledgementHandler:]_block_invoke.156
+ __89-[WBSSiriIntelligenceDonor reindexAllBookmarkAndHistoryItems:withAcknowledgementHandler:]_block_invoke.156.cold.1
+ __89-[WBSSiriIntelligenceDonor reindexAllBookmarkAndHistoryItems:withAcknowledgementHandler:]_block_invoke.158
+ __96-[WBSHistoryServiceStore _fetchHistoryItemsForTopics:fromStartDate:toEndDate:completionHandler:]_block_invoke.104
+ __96-[WBSHistoryServiceStore _fetchHistoryItemsForTopics:fromStartDate:toEndDate:completionHandler:]_block_invoke_2.107
+ __Block_byref_object_copy_.26
+ __Block_byref_object_copy_.56
+ __Block_byref_object_dispose_.27
+ __Block_byref_object_dispose_.57
+ __ZNK12SafariShared21URLCompletionEntryMap33uniqueLocalCanonicalURLVisitCountEv
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.128
+ __block_literal_global.130
+ __block_literal_global.160
+ __block_literal_global.172
+ __block_literal_global.271
+ __block_literal_global.87
+ __block_literal_global.99
+ _objc_msgSend$_databaseURLs
+ _objc_msgSend$_safariCSSearchableIndex
+ _objc_msgSend$historyStoreDidFailDatabaseIntegrityCheck:error:databaseURLs:
+ _objc_msgSend$initWithName:bundleIdentifier:
+ _objc_msgSend$writeAheadLogSharedMemoryURLForDatabaseURL:
- -[NSString(SafariSharedExtras) safari_containedURLs]
- -[NSURL(SafariSharedExtras) safari_isBlobURL]
- -[WBSHistory historyStoreDidFailDatabaseIntegrityCheck:]
- GCC_except_table186
- __112-[WBSSiriIntelligenceDonor _indexCoreSpotlightData:filterDeletedHistoryItems:onDispatchQueue:completionHandler:]_block_invoke.168
- __114-[WBSSiriIntelligenceDonor reindexBookmarkAndHistoryItemsWithIdentifiers:allBookmarks:withAcknowledgementHandler:]_block_invoke.155
- __114-[WBSSiriIntelligenceDonor reindexBookmarkAndHistoryItemsWithIdentifiers:allBookmarks:withAcknowledgementHandler:]_block_invoke.155.cold.1
- __114-[WBSSiriIntelligenceDonor reindexBookmarkAndHistoryItemsWithIdentifiers:allBookmarks:withAcknowledgementHandler:]_block_invoke.156
- __114-[WBSSiriIntelligenceDonor reindexBookmarkAndHistoryItemsWithIdentifiers:allBookmarks:withAcknowledgementHandler:]_block_invoke.156.cold.1
- __32-[WBSHistoryServiceStore _load:]_block_invoke.33
- __32-[WBSHistoryServiceStore _load:]_block_invoke.33.cold.1
- __32-[WBSHistoryServiceStore _load:]_block_invoke.33.cold.2
- __32-[WBSHistoryServiceStore _load:]_block_invoke.34
- __32-[WBSHistoryServiceStore _load:]_block_invoke.39
- __32-[WBSHistoryServiceStore _load:]_block_invoke.39.cold.1
- __32-[WBSHistoryServiceStore _load:]_block_invoke.42
- __32-[WBSHistoryServiceStore _load:]_block_invoke.42.cold.1
- __32-[WBSHistoryServiceStore _load:]_block_invoke.45
- __32-[WBSHistoryServiceStore _load:]_block_invoke.47
- __46-[WBSHistoryServiceStore _scheduleMaintenance]_block_invoke.75
- __46-[WBSHistoryServiceStore _scheduleMaintenance]_block_invoke_2.77
- __46-[WBSHistoryServiceStore _scheduleMaintenance]_block_invoke_2.77.cold.1
- __52-[WBSHistoryServiceStore loadWithCompletionHandler:]_block_invoke.14
- __52-[WBSHistoryServiceStore loadWithCompletionHandler:]_block_invoke.16
- __52-[WBSHistoryServiceStore loadWithCompletionHandler:]_block_invoke.19
- __56-[WBSHistoryServiceStore handleEvent:completionHandler:]_block_invoke.114
- __56-[WBSHistoryServiceStore handleEvent:completionHandler:]_block_invoke.119
- __56-[WBSHistoryServiceStore handleEvent:completionHandler:]_block_invoke.119.cold.1
- __56-[WBSHistoryServiceStore handleEvent:completionHandler:]_block_invoke.120
- __56-[WBSHistoryServiceStore handleEvent:completionHandler:]_block_invoke.120.cold.1
- __56-[WBSHistoryServiceStore handleEvent:completionHandler:]_block_invoke.120.cold.2
- __58-[WBSHistoryServiceStore _loadOnDatabaseQueue:readHandle:]_block_invoke.25
- __58-[WBSHistoryServiceStore _loadOnDatabaseQueue:readHandle:]_block_invoke.28
- __64-[WBSHistoryServiceStore _connectWithOptions:completionHandler:]_block_invoke.12
- __64-[WBSHistoryServiceStore _connectWithOptions:completionHandler:]_block_invoke.12.cold.1
- __75-[WBSHistoryServiceStore removePastHistoryVisitsForItem:completionHandler:]_block_invoke.63
- __75-[WBSHistoryServiceStore removePastHistoryVisitsForItem:completionHandler:]_block_invoke.63.cold.1
- __75-[WBSHistoryServiceStore removePastHistoryVisitsForItem:completionHandler:]_block_invoke.65
- __75-[WBSHistoryServiceStore removePastHistoryVisitsForItem:completionHandler:]_block_invoke.65.cold.1
- __76-[WBSSiriIntelligenceDonor removeAllCoreSpotlightHistoryDataDonatedBySafari]_block_invoke_2.cold.1
- __76-[WBSSiriIntelligenceDonor removeAllCoreSpotlightHistoryDataDonatedBySafari]_block_invoke_2.cold.2
- __87-[WBSSiriIntelligenceDonor donateSafariBookmarksToCoreSpotlight:withCompletionHandler:]_block_invoke.136
- __87-[WBSSiriIntelligenceDonor donateSafariBookmarksToCoreSpotlight:withCompletionHandler:]_block_invoke.144
- __88-[WBSHistoryServiceStore clearHistoryVisitsAddedAfterDate:beforeDate:completionHandler:]_block_invoke.69
- __88-[WBSHistoryServiceStore clearHistoryVisitsAddedAfterDate:beforeDate:completionHandler:]_block_invoke.70
- __89-[WBSSiriIntelligenceDonor reindexAllBookmarkAndHistoryItems:withAcknowledgementHandler:]_block_invoke.150
- __89-[WBSSiriIntelligenceDonor reindexAllBookmarkAndHistoryItems:withAcknowledgementHandler:]_block_invoke.150.cold.1
- __89-[WBSSiriIntelligenceDonor reindexAllBookmarkAndHistoryItems:withAcknowledgementHandler:]_block_invoke.152
- __96-[WBSHistoryServiceStore _fetchHistoryItemsForTopics:fromStartDate:toEndDate:completionHandler:]_block_invoke.101
- __96-[WBSHistoryServiceStore _fetchHistoryItemsForTopics:fromStartDate:toEndDate:completionHandler:]_block_invoke_2.104
- __Block_byref_object_copy_.22
- __Block_byref_object_copy_.52
- __Block_byref_object_copy_.98
- __Block_byref_object_dispose_.23
- __Block_byref_object_dispose_.53
- __Block_byref_object_dispose_.99
- ___52-[NSString(SafariSharedExtras) safari_containedURLs]_block_invoke
- ___76-[WBSSiriIntelligenceDonor removeAllCoreSpotlightHistoryDataDonatedBySafari]_block_invoke_2
- ___block_descriptor_32_e18_16?0"NSString"8l
- ___swift_instantiateConcreteTypeFromMangledName
- __block_literal_global.108
- __block_literal_global.154
- __block_literal_global.166
- __block_literal_global.170
- __block_literal_global.265
- __block_literal_global.79
- __block_literal_global.89
- __block_literal_global.96
- _objc_msgSend$historyStoreDidFailDatabaseIntegrityCheck:

```

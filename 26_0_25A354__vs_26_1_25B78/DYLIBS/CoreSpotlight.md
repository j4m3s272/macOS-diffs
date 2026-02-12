## CoreSpotlight

> `/System/Library/Frameworks/CoreSpotlight.framework/Versions/A/CoreSpotlight`

```diff

-2393.405.0.0.0
-  __TEXT.__text: 0xe791c
-  __TEXT.__auth_stubs: 0x1f40
-  __TEXT.__objc_methlist: 0xcc90
-  __TEXT.__const: 0xcc2
-  __TEXT.__gcc_except_tab: 0x3060
-  __TEXT.__cstring: 0x12d62
-  __TEXT.__oslogstring: 0x7e71
+2400.14.402.0.0
+  __TEXT.__text: 0xe8034
+  __TEXT.__auth_stubs: 0x1f60
+  __TEXT.__objc_methlist: 0xcce8
+  __TEXT.__const: 0xd48
+  __TEXT.__gcc_except_tab: 0x3044
+  __TEXT.__cstring: 0x12dc2
+  __TEXT.__oslogstring: 0x7e59
   __TEXT.__dlopen_cstrs: 0x365
   __TEXT.__ustring: 0x3c
   __TEXT.__swift5_typeref: 0x2a0

   __TEXT.__swift_as_ret: 0x24
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x3560
+  __TEXT.__unwind_info: 0x3580
   __TEXT.__eh_frame: 0x1c0
   __TEXT.__objc_classname: 0x1028
-  __TEXT.__objc_methname: 0x1e0b0
-  __TEXT.__objc_methtype: 0x2104
-  __TEXT.__objc_stubs: 0x101a0
+  __TEXT.__objc_methname: 0x1e169
+  __TEXT.__objc_methtype: 0x2112
+  __TEXT.__objc_stubs: 0x10220
   __DATA_CONST.__got: 0x7c8
-  __DATA_CONST.__const: 0x3800
+  __DATA_CONST.__const: 0x3808
   __DATA_CONST.__objc_classlist: 0x468
-  __DATA_CONST.__objc_catlist: 0x40
+  __DATA_CONST.__objc_catlist: 0x48
   __DATA_CONST.__objc_protolist: 0x80
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x7930
+  __DATA_CONST.__objc_selrefs: 0x7960
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x340
   __DATA_CONST.__objc_arraydata: 0xbc0
-  __AUTH_CONST.__auth_got: 0xfb0
+  __AUTH_CONST.__auth_got: 0xfc0
   __AUTH_CONST.__auth_ptr: 0x128
-  __AUTH_CONST.__const: 0x3920
-  __AUTH_CONST.__cfstring: 0x12140
-  __AUTH_CONST.__objc_const: 0x12aa8
+  __AUTH_CONST.__const: 0x3940
+  __AUTH_CONST.__cfstring: 0x12180
+  __AUTH_CONST.__objc_const: 0x12b28
   __AUTH_CONST.__objc_intobj: 0x7b0
   __AUTH_CONST.__objc_doubleobj: 0xc0
   __AUTH_CONST.__objc_dictobj: 0xc8
   __AUTH_CONST.__objc_arrayobj: 0xa08
-  __AUTH.__objc_data: 0x1680
+  __AUTH.__objc_data: 0x1a68
   __AUTH.__data: 0x3a0
-  __DATA.__objc_ivar: 0xbdc
+  __DATA.__objc_ivar: 0xbe0
   __DATA.__data: 0xa40
-  __DATA.__bss: 0x11d0
-  __DATA_DIRTY.__objc_data: 0x1590
+  __DATA.__bss: 0x1200
+  __DATA_DIRTY.__objc_data: 0x11a8
   __DATA_DIRTY.__data: 0x18
-  __DATA_DIRTY.__bss: 0x7eb0
+  __DATA_DIRTY.__bss: 0x7e98
   __DATA_DIRTY.__common: 0x10
   - /System/Library/Frameworks/CoreData.framework/Versions/A/CoreData
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 410A4F53-130E-3911-82AC-C3D4A21A7B68
-  Functions: 5645
-  Symbols:   12436
+  UUID: 821862AE-3810-37BC-8D7F-F53BB9871EA8
+  Functions: 5656
+  Symbols:   12460
   CStrings:  0
 
Symbols:
+ +[CSIndexJob jobOptionsFromProvideOptions:]
+ +[CSIndexJob provideOptionsFromJobOptions:]
+ -[CSSearchQueryContext dateSortedL1]
+ -[CSSearchQueryContext setDateSortedL1:]
+ -[CSSearchableIndex _issueDiagnose:bundleID:logQuery:completionHandler:]
+ -[CSSearchableItem(Internal) setFilePath:]
+ -[CSUnhousedSearchableIndex initWithPath:protectionClass:bundleID:]
+ -[CSUserQuery handleParseResult:].cold.1
+ -[NSUUID(CSCoderAdditions) encodeWithCSCoder:]
+ GCC_except_table179
+ GCC_except_table180
+ GCC_except_table185
+ GCC_except_table186
+ GCC_except_table193
+ GCC_except_table194
+ GCC_except_table197
+ GCC_except_table198
+ GCC_except_table202
+ GCC_except_table203
+ GCC_except_table206
+ GCC_except_table207
+ GCC_except_table212
+ GCC_except_table213
+ GCC_except_table231
+ GCC_except_table232
+ GCC_except_table236
+ GCC_except_table237
+ GCC_except_table242
+ GCC_except_table243
+ GCC_except_table251
+ GCC_except_table252
+ GCC_except_table260
+ GCC_except_table267
+ GCC_except_table268
+ GCC_except_table274
+ GCC_except_table275
+ GCC_except_table279
+ GCC_except_table280
+ GCC_except_table284
+ GCC_except_table289
+ GCC_except_table290
+ GCC_except_table294
+ GCC_except_table295
+ GCC_except_table298
+ GCC_except_table299
+ GCC_except_table302
+ GCC_except_table303
+ GCC_except_table307
+ GCC_except_table310
+ GCC_except_table327
+ GCC_except_table328
+ GCC_except_table331
+ GCC_except_table345
+ GCC_except_table356
+ GCC_except_table357
+ GCC_except_table362
+ GCC_except_table372
+ GCC_except_table379
+ GCC_except_table392
+ GCC_except_table393
+ GCC_except_table396
+ GCC_except_table402
+ GCC_except_table406
+ GCC_except_table412
+ GCC_except_table413
+ GCC_except_table422
+ GCC_except_table510
+ GCC_except_table511
+ GCC_except_table519
+ GCC_except_table556
+ GCC_except_table606
+ OBJC_IVAR_$_CSSearchQueryContext._dateSortedL1
+ SSSemanticSearchMD7Enabled.ffStatus
+ SSSemanticSearchMD7Enabled.onceToken
+ _CFUUIDCreateFromString
+ _MDItemShortcutsToolIconData
+ __21-[CSSearchQuery poll]_block_invoke.1150
+ __23-[CSSearchQuery cancel]_block_invoke.1159
+ __34-[CSSearchConnection cancelQuery:]_block_invoke.1556
+ __34-[CSSearchConnection cancelQuery:]_block_invoke.1556.cold.1
+ __36-[CSSearchQuery processResultItems:]_block_invoke.1215
+ __54-[CSSearchQuery copyResultsFromPlist:protectionClass:]_block_invoke.1183
+ __54-[CSSearchQuery copyResultsFromPlist:protectionClass:]_block_invoke.1185
+ __57-[CSSearchQuery initMDQueryWithQueryString:queryContext:]_block_invoke.1086
+ __57-[CSSearchQuery initMDQueryWithQueryString:queryContext:]_block_invoke.1087
+ __63-[_MDRemoteExtensionContext performJob:acknowledgementHandler:]_block_invoke.120
+ __63-[_MDRemoteExtensionContext performJob:acknowledgementHandler:]_block_invoke.137
+ __63-[_MDRemoteExtensionContext performJob:acknowledgementHandler:]_block_invoke.137.cold.1
+ __63-[_MDRemoteExtensionContext performJob:acknowledgementHandler:]_block_invoke.158
+ __63-[_MDRemoteExtensionContext performJob:acknowledgementHandler:]_block_invoke.169
+ __63-[_MDRemoteExtensionContext performJob:acknowledgementHandler:]_block_invoke.169.cold.1
+ __63-[_MDRemoteExtensionContext performJob:acknowledgementHandler:]_block_invoke_2.161
+ __63-[_MDRemoteExtensionContext performJob:acknowledgementHandler:]_block_invoke_2.161.cold.1
+ __72-[CSSearchableIndex _issueDiagnose:bundleID:logQuery:completionHandler:]_block_invoke.302
+ __80-[CSSearchQuery filterMegadomePeopleSuggestions:isShortQuery:completionHandler:]_block_invoke.1190
+ __MDQuerySetDateSortedL1
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_NSUUID_$_CSCoderAdditions
+ __OBJC_$_CATEGORY_NSUUID_$_CSCoderAdditions
+ ___72-[CSSearchableIndex _issueDiagnose:bundleID:logQuery:completionHandler:]_block_invoke
+ ___72-[CSSearchableIndex _issueDiagnose:bundleID:logQuery:completionHandler:]_block_invoke_2
+ ___76-[CSSearchableIndex provideDataForBundle:identifier:type:completionHandler:]_block_invoke
+ ___79-[CSSearchableIndex provideFileURLForBundle:identifier:type:completionHandler:]_block_invoke
+ ___SSSemanticSearchMD7Enabled_block_invoke
+ ___block_descriptor_61_e8_32s40s48w_e5_v8?0l
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.104
+ __block_literal_global.1051
+ __block_literal_global.1092
+ __block_literal_global.1096
+ __block_literal_global.1162
+ __block_literal_global.1527
+ __block_literal_global.1529
+ __block_literal_global.1531
+ __block_literal_global.1534
+ __block_literal_global.1656
+ __block_literal_global.997
+ _objc_msgSend$dateSortedL1
+ _objc_msgSend$initWithPath:protectionClass:bundleID:
+ _objc_msgSend$provideOptionsFromJobOptions:
+ _objc_msgSend$setDateSortedL1:
+ connectionWithToken:.connectionLock
+ defaultSearchableIndex.onceToken.868
+ defaultSearchableIndex.onceToken.875
+ defaultSearchableIndex.sDefaultInstance.867
+ defaultSearchableIndex.sDefaultInstance.874
- -[CSSearchableIndex _issueDiagnose:logQuery:completionHandler:]
- GCC_except_table177
- GCC_except_table178
- GCC_except_table183
- GCC_except_table184
- GCC_except_table187
- GCC_except_table188
- GCC_except_table195
- GCC_except_table196
- GCC_except_table200
- GCC_except_table201
- GCC_except_table204
- GCC_except_table205
- GCC_except_table210
- GCC_except_table211
- GCC_except_table229
- GCC_except_table230
- GCC_except_table234
- GCC_except_table235
- GCC_except_table240
- GCC_except_table241
- GCC_except_table249
- GCC_except_table250
- GCC_except_table256
- GCC_except_table265
- GCC_except_table266
- GCC_except_table270
- GCC_except_table273
- GCC_except_table277
- GCC_except_table278
- GCC_except_table282
- GCC_except_table283
- GCC_except_table288
- GCC_except_table292
- GCC_except_table293
- GCC_except_table296
- GCC_except_table297
- GCC_except_table300
- GCC_except_table301
- GCC_except_table305
- GCC_except_table306
- GCC_except_table325
- GCC_except_table326
- GCC_except_table329
- GCC_except_table343
- GCC_except_table354
- GCC_except_table355
- GCC_except_table360
- GCC_except_table366
- GCC_except_table377
- GCC_except_table390
- GCC_except_table391
- GCC_except_table394
- GCC_except_table400
- GCC_except_table404
- GCC_except_table410
- GCC_except_table411
- GCC_except_table418
- GCC_except_table506
- GCC_except_table507
- GCC_except_table517
- GCC_except_table528
- GCC_except_table554
- GCC_except_table604
- __21-[CSSearchQuery poll]_block_invoke.1141
- __23-[CSSearchQuery cancel]_block_invoke.1150
- __34-[CSSearchConnection cancelQuery:]_block_invoke.1547
- __34-[CSSearchConnection cancelQuery:]_block_invoke.1547.cold.1
- __36-[CSSearchQuery processResultItems:]_block_invoke.1206
- __54-[CSSearchQuery copyResultsFromPlist:protectionClass:]_block_invoke.1174
- __54-[CSSearchQuery copyResultsFromPlist:protectionClass:]_block_invoke.1176
- __57-[CSSearchQuery initMDQueryWithQueryString:queryContext:]_block_invoke.1077
- __57-[CSSearchQuery initMDQueryWithQueryString:queryContext:]_block_invoke.1078
- __63-[CSSearchableIndex _issueDiagnose:logQuery:completionHandler:]_block_invoke.302
- __63-[_MDRemoteExtensionContext performJob:acknowledgementHandler:]_block_invoke.118
- __63-[_MDRemoteExtensionContext performJob:acknowledgementHandler:]_block_invoke.136
- __63-[_MDRemoteExtensionContext performJob:acknowledgementHandler:]_block_invoke.136.cold.1
- __63-[_MDRemoteExtensionContext performJob:acknowledgementHandler:]_block_invoke.157
- __63-[_MDRemoteExtensionContext performJob:acknowledgementHandler:]_block_invoke.168
- __63-[_MDRemoteExtensionContext performJob:acknowledgementHandler:]_block_invoke.168.cold.1
- __63-[_MDRemoteExtensionContext performJob:acknowledgementHandler:]_block_invoke_2.160
- __63-[_MDRemoteExtensionContext performJob:acknowledgementHandler:]_block_invoke_2.160.cold.1
- __80-[CSSearchQuery filterMegadomePeopleSuggestions:isShortQuery:completionHandler:]_block_invoke.1181
- ___63-[CSSearchableIndex _issueDiagnose:logQuery:completionHandler:]_block_invoke
- ___63-[CSSearchableIndex _issueDiagnose:logQuery:completionHandler:]_block_invoke_2
- ___block_descriptor_53_e8_32s40w_e5_v8?0l
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.103
- __block_literal_global.1042
- __block_literal_global.1083
- __block_literal_global.1087
- __block_literal_global.1144
- __block_literal_global.1518
- __block_literal_global.1520
- __block_literal_global.1522
- __block_literal_global.1525
- __block_literal_global.1528
- __block_literal_global.1647
- defaultSearchableIndex.onceToken.867
- defaultSearchableIndex.onceToken.874
- defaultSearchableIndex.sDefaultInstance.866
- defaultSearchableIndex.sDefaultInstance.873

```

## Contacts

> `/System/Library/Frameworks/Contacts.framework/Versions/A/Contacts`

```diff

-3804.200.81.0.0
-  __TEXT.__text: 0x1d2d10
-  __TEXT.__auth_stubs: 0x2220
-  __TEXT.__objc_methlist: 0x1acf8
+3804.300.31.1.1
+  __TEXT.__text: 0x1d4464
+  __TEXT.__auth_stubs: 0x2200
+  __TEXT.__objc_methlist: 0x1ae68
   __TEXT.__const: 0x24d0
-  __TEXT.__gcc_except_tab: 0x2eb4
-  __TEXT.__cstring: 0xd1d2
-  __TEXT.__dlopen_cstrs: 0x998
-  __TEXT.__oslogstring: 0xb9ea
+  __TEXT.__gcc_except_tab: 0x304c
+  __TEXT.__cstring: 0xd1f2
+  __TEXT.__dlopen_cstrs: 0x9e4
+  __TEXT.__oslogstring: 0xbb1a
   __TEXT.__ustring: 0xe
   __TEXT.__constg_swiftt: 0xdc4
   __TEXT.__swift5_typeref: 0xea1

   __TEXT.__swift5_capture: 0x5d4
   __TEXT.__swift_as_entry: 0x68
   __TEXT.__swift_as_ret: 0x5c
-  __TEXT.__unwind_info: 0x7d58
+  __TEXT.__unwind_info: 0x7e18
   __TEXT.__eh_frame: 0x2548
-  __TEXT.__objc_classname: 0x43bc
-  __TEXT.__objc_methname: 0x2c1d8
-  __TEXT.__objc_methtype: 0x5036
+  __TEXT.__objc_classname: 0x440f
+  __TEXT.__objc_methname: 0x2c181
+  __TEXT.__objc_methtype: 0x500f
   __TEXT.__objc_stubs: 0x20460
-  __DATA_CONST.__got: 0x1a20
-  __DATA_CONST.__const: 0x2bb8
-  __DATA_CONST.__objc_classlist: 0x10f0
+  __DATA_CONST.__got: 0x1a30
+  __DATA_CONST.__const: 0x2bc8
+  __DATA_CONST.__objc_classlist: 0x1108
   __DATA_CONST.__objc_catlist: 0x60
-  __DATA_CONST.__objc_protolist: 0x328
+  __DATA_CONST.__objc_protolist: 0x320
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x9f88
+  __DATA_CONST.__objc_selrefs: 0x9f98
   __DATA_CONST.__objc_protorefs: 0xe8
-  __DATA_CONST.__objc_superrefs: 0x960
+  __DATA_CONST.__objc_superrefs: 0x958
   __DATA_CONST.__objc_arraydata: 0x340
-  __AUTH_CONST.__auth_got: 0x1120
+  __AUTH_CONST.__auth_got: 0x1110
   __AUTH_CONST.__auth_ptr: 0x408
-  __AUTH_CONST.__const: 0xb038
-  __AUTH_CONST.__cfstring: 0xdf40
-  __AUTH_CONST.__objc_const: 0x2b3b0
+  __AUTH_CONST.__const: 0xb0b8
+  __AUTH_CONST.__cfstring: 0xde20
+  __AUTH_CONST.__objc_const: 0x2b570
   __AUTH_CONST.__objc_intobj: 0x5d0
   __AUTH_CONST.__objc_arrayobj: 0x1e0
   __AUTH_CONST.__objc_dictobj: 0x230
-  __AUTH.__objc_data: 0x5430
+  __AUTH.__objc_data: 0x5570
   __AUTH.__data: 0x630
-  __DATA.__objc_ivar: 0x11b0
-  __DATA.__data: 0x2e50
-  __DATA.__bss: 0x26b0
+  __DATA.__objc_ivar: 0x11a8
+  __DATA.__data: 0x2df0
+  __DATA.__bss: 0x2710
   __DATA.__common: 0x78
-  __DATA_DIRTY.__objc_data: 0x6068
+  __DATA_DIRTY.__objc_data: 0x6018
   __DATA_DIRTY.__data: 0x58
-  __DATA_DIRTY.__bss: 0xe80
+  __DATA_DIRTY.__bss: 0xe70
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/ClassKit.framework/Versions/A/ClassKit
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: D9BA37EB-92E3-3700-9D26-267D133A7A77
-  Functions: 12473
-  Symbols:   25250
+  UUID: 9FCE790A-9F1E-3FC7-AA55-D20F0BCDCA75
+  Functions: 12536
+  Symbols:   25351
   CStrings:  0
 
Symbols:
+ +[CN(PropertyDescription) deviceNameDescription]
+ +[CN(PropertyDescription) deviceNameDescription].cold.1
+ +[CN(PropertyDescription) expiryDateDescription]
+ +[CN(PropertyDescription) expiryDateDescription].cold.1
+ +[CN(PropertyDescription) isSharingPairedDescription]
+ +[CN(PropertyDescription) isSharingPairedDescription].cold.1
+ +[CNSharingPairedContactsFetcher fetchSharingPairedContactsWithCompletion:]
+ +[CNSharingPairedContactsFetcher fetchSharingPairedContactsWithCompletion:].cold.1
+ +[CNSharingPairedContactsFetcher fetchSharingPairedContactsWithTimeout:error:]
+ +[CNSharingPairedContactsFetcher fetchSharingPairedContactsWithTimeout:error:].cold.1
+ +[CNSharingPairedContactsFetcher fetchSharingPairedContactsWithTimeout:error:].cold.2
+ -[CNContact deviceName]
+ -[CNContact expiryDate]
+ -[CNContact isSharingPaired]
+ -[CNContactImageFetchRequest description]
+ -[CNDeviceNameDescription CNValueForContact:]
+ -[CNDeviceNameDescription decodeUsingCoder:contact:]
+ -[CNDeviceNameDescription encodeUsingCoder:contact:]
+ -[CNDeviceNameDescription init]
+ -[CNDeviceNameDescription isEqualForContact:other:]
+ -[CNDeviceNameDescription setCNValue:onContact:]
+ -[CNDeviceNameDescription valueClass]
+ -[CNDeviceNameDescription(ContactsPersistence) coreDataKey]
+ -[CNDeviceNameDescription(ContactsPersistence) setValue:onCoreDataContact:]
+ -[CNDeviceNameDescription(ContactsPersistence) valueFromCoreDataContact:]
+ -[CNExpiryDateDescription CNValueForContact:]
+ -[CNExpiryDateDescription decodeUsingCoder:contact:]
+ -[CNExpiryDateDescription encodeUsingCoder:contact:]
+ -[CNExpiryDateDescription init]
+ -[CNExpiryDateDescription isEqualForContact:other:]
+ -[CNExpiryDateDescription setCNValue:onContact:]
+ -[CNExpiryDateDescription valueClass]
+ -[CNExpiryDateDescription(ContactsPersistence) coreDataKey]
+ -[CNExpiryDateDescription(ContactsPersistence) setValue:onCoreDataContact:]
+ -[CNExpiryDateDescription(ContactsPersistence) valueFromCoreDataContact:]
+ -[CNFavoritesEntry fallbackContactAndLabeledValue]
+ -[CNFavoritesEntry fallbackContact]
+ -[CNFavoritesEntry fallbackContact].cold.1
+ -[CNFavoritesEntry setFetchedContact:]
+ -[CNFavoritesEntry setFetchedContact:].cold.1
+ -[CNIsSharingPairedDescription CNValueForContact:]
+ -[CNIsSharingPairedDescription decodeUsingCoder:contact:]
+ -[CNIsSharingPairedDescription encodeUsingCoder:contact:]
+ -[CNIsSharingPairedDescription init]
+ -[CNIsSharingPairedDescription isEqualForContact:other:]
+ -[CNIsSharingPairedDescription setCNValue:onContact:]
+ -[CNIsSharingPairedDescription valueClass]
+ -[CNIsSharingPairedDescription(ContactsPersistence) coreDataKey]
+ -[CNIsSharingPairedDescription(ContactsPersistence) setValue:onCoreDataContact:]
+ -[CNIsSharingPairedDescription(ContactsPersistence) valueFromCoreDataContact:]
+ -[CNMutableContact deviceName]
+ -[CNMutableContact expiryDate]
+ -[CNMutableContact isSharingPaired]
+ -[CNMutableContact setDeviceName:]
+ -[CNMutableContact setExpiryDate:]
+ -[CNMutableContact setIsSharingPaired:]
+ CNSharingPairedContactsFetcherLog.cn_once_object_0
+ CNSharingPairedContactsFetcherLog.cn_once_token_0
+ CNSharingPairedContactsFetcherLog.cold.1
+ GCC_except_table164
+ GCC_except_table212
+ GCC_except_table386
+ GCC_except_table390
+ GCC_except_table396
+ GCC_except_table405
+ GCC_except_table67
+ OBJC_IVAR_$_CNContact._deviceName
+ OBJC_IVAR_$_CNContact._expiryDate
+ OBJC_IVAR_$_CNContact._isSharingPaired
+ SharingLibraryCore.frameworkLibrary
+ _CNContactDeviceNameKey
+ _CNContactExpiryDateKey
+ _CNContactIsSharingPairedKey
+ _CNSharingPairedContactsFetcherLog
+ _OBJC_CLASS_$_CNDeviceNameDescription
+ _OBJC_CLASS_$_CNExpiryDateDescription
+ _OBJC_CLASS_$_CNIsSharingPairedDescription
+ _OBJC_CLASS_$_CNSharingPairedContactsFetcher
+ _OBJC_METACLASS_$_CNDeviceNameDescription
+ _OBJC_METACLASS_$_CNExpiryDateDescription
+ _OBJC_METACLASS_$_CNIsSharingPairedDescription
+ _OBJC_METACLASS_$_CNSharingPairedContactsFetcher
+ _OUTLINED_FUNCTION_22
+ __17-[CNContact hash]_block_invoke.352
+ __21-[CNContact isEqual:]_block_invoke.339
+ __21-[CNContact isEqual:]_block_invoke_2.340
+ __23-[CNPostalAddress hash]_block_invoke.60
+ __24-[CNFavoritesEntry hash]_block_invoke.115
+ __27-[CNContact initWithCoder:]_block_invoke.277
+ __27-[CNPostalAddress isEqual:]_block_invoke.57
+ __29-[CNContact encodeWithCoder:]_block_invoke.295
+ __46-[CNMutableContact overwriteStateFromContact:]_block_invoke_2.249
+ __63-[CNContact areKeysAvailable:useIgnorableKeys:findMissingKeys:]_block_invoke.319
+ __69-[CNDataMapperContactStore contactsForFetchRequest:matchInfos:error:]_block_invoke.91
+ __72+[CNContact _contactWithContact:createNewInstance:propertyDescriptions:]_block_invoke.253
+ __75+[CNSharingPairedContactsFetcher fetchSharingPairedContactsWithCompletion:]_block_invoke.cold.1
+ __75+[CNSharingPairedContactsFetcher fetchSharingPairedContactsWithCompletion:]_block_invoke.cold.2
+ __78-[CNDataMapperContactStore executeFetchRequest:progressiveResults:completion:]_block_invoke.101
+ __78-[CNDataMapperContactStore executeFetchRequest:progressiveResults:completion:]_block_invoke.105
+ __78-[CNDataMapperContactStore executeFetchRequest:progressiveResults:completion:]_block_invoke.99
+ __79-[CNDataMapperContactStore unifiedContactsMatchingPredicate:keysToFetch:error:]_block_invoke.60
+ __79-[CNDataMapperContactStore unifiedContactsMatchingPredicate:keysToFetch:error:]_block_invoke.65
+ __91-[CNDataMapperContactStore enumerateContactsAndMatchInfoWithFetchRequest:error:usingBlock:]_block_invoke.69
+ __91-[CNDataMapperContactStore enumerateContactsAndMatchInfoWithFetchRequest:error:usingBlock:]_block_invoke.69.cold.1
+ __91-[CNDataMapperContactStore enumerateContactsAndMatchInfoWithFetchRequest:error:usingBlock:]_block_invoke.88
+ __91-[CNDataMapperContactStore enumerateContactsAndMatchInfoWithFetchRequest:error:usingBlock:]_block_invoke_2.76
+ __OBJC_$_CLASS_METHODS_CNSharingPairedContactsFetcher
+ __OBJC_$_INSTANCE_METHODS_CNDeviceNameDescription(ContactsPersistence)
+ __OBJC_$_INSTANCE_METHODS_CNExpiryDateDescription(ContactsPersistence)
+ __OBJC_$_INSTANCE_METHODS_CNIsSharingPairedDescription(ContactsPersistence)
+ __OBJC_$_PROP_LIST_CNDeviceNameDescription
+ __OBJC_$_PROP_LIST_CNExpiryDateDescription
+ __OBJC_$_PROP_LIST_CNIsSharingPairedDescription
+ __OBJC_CLASS_PROTOCOLS_$_CNDeviceNameDescription
+ __OBJC_CLASS_PROTOCOLS_$_CNExpiryDateDescription
+ __OBJC_CLASS_PROTOCOLS_$_CNIsSharingPairedDescription
+ __OBJC_CLASS_RO_$_CNDeviceNameDescription
+ __OBJC_CLASS_RO_$_CNExpiryDateDescription
+ __OBJC_CLASS_RO_$_CNIsSharingPairedDescription
+ __OBJC_CLASS_RO_$_CNSharingPairedContactsFetcher
+ __OBJC_METACLASS_RO_$_CNDeviceNameDescription
+ __OBJC_METACLASS_RO_$_CNExpiryDateDescription
+ __OBJC_METACLASS_RO_$_CNIsSharingPairedDescription
+ __OBJC_METACLASS_RO_$_CNSharingPairedContactsFetcher
+ ___23-[CNContact deviceName]_block_invoke
+ ___23-[CNContact expiryDate]_block_invoke
+ ___28-[CNContact isSharingPaired]_block_invoke
+ ___30-[CNMutableContact deviceName]_block_invoke
+ ___30-[CNMutableContact expiryDate]_block_invoke
+ ___34-[CNMutableContact setDeviceName:]_block_invoke
+ ___34-[CNMutableContact setExpiryDate:]_block_invoke
+ ___35-[CNMutableContact isSharingPaired]_block_invoke
+ ___39-[CNMutableContact setIsSharingPaired:]_block_invoke
+ ___48+[CN(PropertyDescription) deviceNameDescription]_block_invoke
+ ___48+[CN(PropertyDescription) expiryDateDescription]_block_invoke
+ ___53+[CN(PropertyDescription) isSharingPairedDescription]_block_invoke
+ ___75+[CNSharingPairedContactsFetcher fetchSharingPairedContactsWithCompletion:]_block_invoke
+ ___78+[CNSharingPairedContactsFetcher fetchSharingPairedContactsWithTimeout:error:]_block_invoke
+ ___CNSharingPairedContactsFetcherLog_block_invoke
+ ___SharingLibraryCore_block_invoke
+ ___block_descriptor_40_e8_32bs_e29_v24?0"NSArray"8"NSError"16l
+ ___block_descriptor_48_e8_32s40r_e17_v16?0"NSArray"8l
+ ___getSFCreatePairedContactManagerSymbolLoc_block_invoke
+ __block_literal_global.180
+ __block_literal_global.257
+ __block_literal_global.312
+ __block_literal_global.323
+ __block_literal_global.347
+ __block_literal_global.365
+ __block_literal_global.369
+ __block_literal_global.403
+ __block_literal_global.406
+ __block_literal_global.409
+ __block_literal_global.72
+ __block_literal_global.845
+ __block_literal_global.899
+ __block_literal_global.90
+ __block_literal_global.908
+ __block_literal_global.94
+ _audit_stringSharing
+ _objc_msgSend$_cn_shortMD5Hash
+ _objc_msgSend$deviceName
+ _objc_msgSend$deviceNameDescription
+ _objc_msgSend$expiryDate
+ _objc_msgSend$expiryDateDescription
+ _objc_msgSend$fetchAllContactsWithCompletion:
+ _objc_msgSend$fetchSharingPairedContactsWithCompletion:
+ _objc_msgSend$isSharingPaired
+ _objc_msgSend$isSharingPairedDescription
+ _objc_msgSend$newDefaultLibrary
+ _objc_msgSend$setDeviceName:
+ _objc_msgSend$setExpiryDate:
+ _objc_msgSend$setIsSharingPaired:
+ _objc_msgSend$shouldRedactLoggingDescription
+ areAllAvailableKeysEqualToContact:ignoringIdentifiers:.cn_once_object_13
+ areAllAvailableKeysEqualToContact:ignoringIdentifiers:.cn_once_token_13
+ deviceNameDescription.cn_once_object_98
+ deviceNameDescription.cn_once_token_98
+ expiryDateDescription.cn_once_object_97
+ expiryDateDescription.cn_once_token_97
+ getSFCreatePairedContactManagerSymbolLoc.ptr
+ isEqual:.cn_once_object_12
+ isEqual:.cn_once_token_12
+ isSharingPairedDescription.cn_once_object_96
+ isSharingPairedDescription.cn_once_token_96
+ preferredImageComparator.cn_once_object_14
+ preferredImageComparator.cn_once_token_14
- +[CNContact _shortHashForName:]
- +[CNContact _shouldRedactDescription]
- -[CNCoreDataMapperX shouldCaptureMetricsForQueries]
- -[CNDataMapperContactStore queryAnalyticsLogger]
- -[CNQueryAnalyticsLogger .cxx_destruct]
- -[CNQueryAnalyticsLogger assumedIdentity]
- -[CNQueryAnalyticsLogger auditToken]
- -[CNQueryAnalyticsLogger initWithAuditToken:assumedIdentity:]
- -[CNQueryAnalyticsLogger keyboardStateMonitor]
- -[CNQueryAnalyticsLogger processIdentity]
- -[CNQueryAnalyticsLogger recordQueryWithFetchRequest:]
- -[CNQueryAnalyticsLogger setAssumedIdentity:]
- -[CNQueryAnalyticsLogger setAuditToken:]
- -[CNQueryAnalyticsLogger setKeyboardStateMonitor:]
- -[CNQueryAnalyticsLogger setProcessIdentity:]
- GCC_except_table156
- GCC_except_table206
- OBJC_IVAR_$_CNDataMapperContactStore._queryAnalyticsLogger
- OBJC_IVAR_$_CNQueryAnalyticsLogger._assumedIdentity
- OBJC_IVAR_$_CNQueryAnalyticsLogger._auditToken
- OBJC_IVAR_$_CNQueryAnalyticsLogger._keyboardStateMonitor
- OBJC_IVAR_$_CNQueryAnalyticsLogger._processIdentity
- _AnalyticsSendEventLazy
- _OBJC_CLASS_$_CNQueryAnalyticsLogger
- _OBJC_METACLASS_$_CNQueryAnalyticsLogger
- __17-[CNContact hash]_block_invoke.355
- __21-[CNContact isEqual:]_block_invoke.342
- __21-[CNContact isEqual:]_block_invoke_2.343
- __23-[CNPostalAddress hash]_block_invoke.59
- __24-[CNFavoritesEntry hash]_block_invoke.114
- __27-[CNContact initWithCoder:]_block_invoke.280
- __27-[CNPostalAddress isEqual:]_block_invoke.56
- __29-[CNContact encodeWithCoder:]_block_invoke.298
- __46-[CNMutableContact overwriteStateFromContact:]_block_invoke.249
- __63-[CNContact areKeysAvailable:useIgnorableKeys:findMissingKeys:]_block_invoke.322
- __69-[CNDataMapperContactStore contactsForFetchRequest:matchInfos:error:]_block_invoke.94
- __72+[CNContact _contactWithContact:createNewInstance:propertyDescriptions:]_block_invoke.256
- __78-[CNDataMapperContactStore executeFetchRequest:progressiveResults:completion:]_block_invoke.102
- __78-[CNDataMapperContactStore executeFetchRequest:progressiveResults:completion:]_block_invoke.104
- __78-[CNDataMapperContactStore executeFetchRequest:progressiveResults:completion:]_block_invoke.108
- __79-[CNDataMapperContactStore unifiedContactsMatchingPredicate:keysToFetch:error:]_block_invoke.63
- __79-[CNDataMapperContactStore unifiedContactsMatchingPredicate:keysToFetch:error:]_block_invoke.68
- __91-[CNDataMapperContactStore enumerateContactsAndMatchInfoWithFetchRequest:error:usingBlock:]_block_invoke.72.cold.1
- __91-[CNDataMapperContactStore enumerateContactsAndMatchInfoWithFetchRequest:error:usingBlock:]_block_invoke.78
- __91-[CNDataMapperContactStore enumerateContactsAndMatchInfoWithFetchRequest:error:usingBlock:]_block_invoke.91
- __91-[CNDataMapperContactStore enumerateContactsAndMatchInfoWithFetchRequest:error:usingBlock:]_block_invoke_2.79
- __OBJC_$_INSTANCE_METHODS_CNQueryAnalyticsLogger
- __OBJC_$_INSTANCE_VARIABLES_CNQueryAnalyticsLogger
- __OBJC_$_PROP_LIST_CNQueryAnalyticsLogger
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_CNQueryAnalyticsLogger
- __OBJC_$_PROTOCOL_METHOD_TYPES_CNQueryAnalyticsLogger
- __OBJC_$_PROTOCOL_REFS_CNQueryAnalyticsLogger
- __OBJC_CLASS_PROTOCOLS_$_CNQueryAnalyticsLogger
- __OBJC_CLASS_RO_$_CNQueryAnalyticsLogger
- __OBJC_LABEL_PROTOCOL_$_CNQueryAnalyticsLogger
- __OBJC_METACLASS_RO_$_CNQueryAnalyticsLogger
- __OBJC_PROTOCOL_$_CNQueryAnalyticsLogger
- ___41-[CNQueryAnalyticsLogger processIdentity]_block_invoke
- ___54-[CNQueryAnalyticsLogger recordQueryWithFetchRequest:]_block_invoke
- ___block_descriptor_64_e8_32s40s48r_e5_v8?0l
- ___block_descriptor_72_e8_32s40s48s56s_e19_"NSDictionary"8?0l
- __block_literal_global.100
- __block_literal_global.258
- __block_literal_global.315
- __block_literal_global.326
- __block_literal_global.350
- __block_literal_global.368
- __block_literal_global.372
- __block_literal_global.65
- __block_literal_global.839
- __block_literal_global.884
- __block_literal_global.893
- __block_literal_global.93
- _objc_msgSend$_cn_hexString
- _objc_msgSend$_shortHashForName:
- _objc_msgSend$_shouldRedactDescription
- _objc_msgSend$cn_hasHighSpecificity
- _objc_msgSend$dataUsingEncoding:
- _objc_msgSend$isInternalBuild
- _objc_msgSend$newDefaultLibraryWithBundle:error:
- _objc_msgSend$processIdentity
- _objc_msgSend$processName
- _objc_msgSend$processNameForAuditToken:
- _objc_msgSend$queryAnalyticsLogger
- _objc_msgSend$recordQueryWithFetchRequest:
- _objc_msgSend$shouldCaptureMetricsForQueries
- _objc_msgSend$userDefaults
- _tcc_object_copy_description
- areAllAvailableKeysEqualToContact:ignoringIdentifiers:.cn_once_object_14
- areAllAvailableKeysEqualToContact:ignoringIdentifiers:.cn_once_token_14
- isEqual:.cn_once_object_13
- isEqual:.cn_once_token_13
- preferredImageComparator.cn_once_object_15
- preferredImageComparator.cn_once_token_15

```

## CascadeEngine

> `/System/Library/PrivateFrameworks/CascadeEngine.framework/Versions/A/CascadeEngine`

```diff

-200.6.0.0.0
-  __TEXT.__text: 0x24534
-  __TEXT.__auth_stubs: 0x550
-  __TEXT.__objc_methlist: 0x189c
-  __TEXT.__const: 0x128
-  __TEXT.__gcc_except_tab: 0x7e0
-  __TEXT.__cstring: 0x13e6
-  __TEXT.__oslogstring: 0x37f9
+209.15.0.2.0
+  __TEXT.__text: 0x216b8
+  __TEXT.__auth_stubs: 0x530
+  __TEXT.__objc_methlist: 0x1674
+  __TEXT.__const: 0xd0
+  __TEXT.__gcc_except_tab: 0x6e4
+  __TEXT.__cstring: 0x1991
+  __TEXT.__oslogstring: 0x2e61
   __TEXT.__dlopen_cstrs: 0x47
-  __TEXT.__unwind_info: 0x8d0
-  __TEXT.__objc_classname: 0x465
-  __TEXT.__objc_methname: 0x5683
-  __TEXT.__objc_methtype: 0x10ba
-  __TEXT.__objc_stubs: 0x4760
-  __DATA_CONST.__got: 0x278
-  __DATA_CONST.__const: 0x1f0
-  __DATA_CONST.__objc_classlist: 0xd8
+  __TEXT.__unwind_info: 0x858
+  __TEXT.__objc_classname: 0x431
+  __TEXT.__objc_methname: 0x5383
+  __TEXT.__objc_methtype: 0x10f5
+  __TEXT.__objc_stubs: 0x4580
+  __DATA_CONST.__got: 0x280
+  __DATA_CONST.__const: 0x1d0
+  __DATA_CONST.__objc_classlist: 0xc8
   __DATA_CONST.__objc_catlist: 0x10
-  __DATA_CONST.__objc_protolist: 0x90
+  __DATA_CONST.__objc_protolist: 0x88
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1420
+  __DATA_CONST.__objc_selrefs: 0x1348
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0xd0
-  __DATA_CONST.__objc_arraydata: 0xb8
-  __AUTH_CONST.__auth_got: 0x2c0
-  __AUTH_CONST.__const: 0xc30
-  __AUTH_CONST.__cfstring: 0x13e0
-  __AUTH_CONST.__objc_const: 0x3350
+  __DATA_CONST.__objc_superrefs: 0xc8
+  __DATA_CONST.__objc_arraydata: 0x48
+  __AUTH_CONST.__auth_got: 0x2b0
+  __AUTH_CONST.__const: 0xb90
+  __AUTH_CONST.__cfstring: 0x13c0
+  __AUTH_CONST.__objc_const: 0x2e58
   __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH_CONST.__objc_intobj: 0xf0
-  __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0x3c0
-  __DATA.__objc_ivar: 0x29c
-  __DATA.__data: 0x6c0
+  __AUTH_CONST.__objc_intobj: 0x48
+  __AUTH.__objc_data: 0x460
+  __DATA.__objc_ivar: 0x240
+  __DATA.__data: 0x660
   __DATA.__bss: 0x30
-  __DATA_DIRTY.__objc_data: 0x4b0
-  __DATA_DIRTY.__bss: 0x38
+  __DATA_DIRTY.__objc_data: 0x370
+  __DATA_DIRTY.__bss: 0x20
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 6F60F107-B2D4-3F3C-8C3B-2D6C07A7351F
-  Functions: 764
-  Symbols:   2112
+  UUID: DAD790AC-5FB0-337E-A931-0C57E84016AE
+  Functions: 664
+  Symbols:   1956
   CStrings:  0
 
Symbols:
+ +[CCSetVersionedMergeable writeOnlyInstanceForSet:donationServiceProvider:]
+ -[CCDifferentialSetUpdater .cxx_destruct]
+ -[CCDifferentialSetUpdater _deleteStaleItems:]
+ -[CCDifferentialSetUpdater _diffUpdateItemContentData:metaContentData:error:]
+ -[CCDifferentialSetUpdater _diffUpdateItemContentData:metaContentData:error:].cold.1
+ -[CCDifferentialSetUpdater _diffUpdateItemContentData:metaContentData:error:].cold.2
+ -[CCDifferentialSetUpdater _diffUpdateItemContentData:metaContentData:error:].cold.3
+ -[CCDifferentialSetUpdater _diffUpdateItemContentData:metaContentData:error:].cold.4
+ -[CCDifferentialSetUpdater _finishWithRevisionToken:designateAsFullSet:error:]
+ -[CCDifferentialSetUpdater _readLocalSourcePriorsFromDatabase]
+ -[CCDifferentialSetUpdater _statusForUpdate]
+ -[CCDifferentialSetUpdater _tombstoneSet:]
+ -[CCDifferentialSetUpdater _unsupportedUpdateTypeForMethod:]
+ -[CCDifferentialSetUpdater _unsupportedUpdateTypeForMethod:].cold.1
+ -[CCDifferentialSetUpdater abort]
+ -[CCDifferentialSetUpdater abort].cold.1
+ -[CCDifferentialSetUpdater addDocumentCacheContents:associatedItemContents:associatedItemMetaContents:associatedSet:error:]
+ -[CCDifferentialSetUpdater addItemsWithContents:metaContents:error:]
+ -[CCDifferentialSetUpdater clientAddOrUpdateCount]
+ -[CCDifferentialSetUpdater clientFinished]
+ -[CCDifferentialSetUpdater clientRemoveCount]
+ -[CCDifferentialSetUpdater description]
+ -[CCDifferentialSetUpdater finishUpdateWithRevisionToken:designateAsFullSet:tombstoneSet:error:]
+ -[CCDifferentialSetUpdater fullSetFallbackError]
+ -[CCDifferentialSetUpdater initWithRequest:databaseWriter:dataResource:error:]
+ -[CCDifferentialSetUpdater priorVersion]
+ -[CCDifferentialSetUpdater priors]
+ -[CCDifferentialSetUpdater removeItemsMatchingPredicate:error:]
+ -[CCDifferentialSetUpdater removeSourceItemIdentifier:error:]
+ -[CCDifferentialSetUpdater request]
+ -[CCDifferentialSetUpdater setStatus:]
+ -[CCDifferentialSetUpdater status]
+ -[CCDifferentialSetUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:error:]
+ -[CCDifferentialSetUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:error:].cold.1
+ -[CCDifferentialSetUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:error:].cold.2
+ -[CCDifferentialSetUpdaterFactory .cxx_destruct]
+ -[CCDifferentialSetUpdaterFactory beginUpdateForDonationRequest:error:]
+ -[CCDifferentialSetUpdaterFactory initWithWriteAccess:]
+ -[CCDifferentialUpdateCache addUnwrittenSourceItemIdHash:]
+ -[CCDifferentialUpdateCache hasUnwrittenSourceItemIdHash:]
+ -[CCDifferentialUpdateCache unwrittenItemCount]
+ -[CCDonationRequest .cxx_destruct]
+ -[CCDonationRequest accessAssertion]
+ -[CCDonationRequest attributionFunction]
+ -[CCDonationRequest description]
+ -[CCDonationRequest hasInlineFallback]
+ -[CCDonationRequest hash]
+ -[CCDonationRequest initWithSet:sourceVersion:sourceValidity:options:accessAssertion:]
+ -[CCDonationRequest isEqual:]
+ -[CCDonationRequest isEqualToDonationRequest:]
+ -[CCDonationRequest isFullSet]
+ -[CCDonationRequest isRemoteSync]
+ -[CCDonationRequest noBusyWait]
+ -[CCDonationRequest options]
+ -[CCDonationRequest requestId]
+ -[CCDonationRequest set]
+ -[CCDonationRequest sourceValidity]
+ -[CCDonationRequest sourceVersion]
+ -[CCDonationServiceConnection .cxx_destruct]
+ -[CCDonationServiceConnection _cancelDonation:operation:forError:]
+ -[CCDonationServiceConnection _cancelDonation:operation:forError:].cold.1
+ -[CCDonationServiceConnection _cancelRequestedDonation:forError:]
+ -[CCDonationServiceConnection _cancelRequestedDonation:forError:].cold.1
+ -[CCDonationServiceConnection _performOperation:onUpdater:withBlock:error:]
+ -[CCDonationServiceConnection _performOperation:reply:withBlock:]
+ -[CCDonationServiceConnection _requestUpdateForSetWithIdentifier:descriptors:sourceVersion:sourceValidity:options:error:]
+ -[CCDonationServiceConnection _serviceError:operation:]
+ -[CCDonationServiceConnection _setDonationProgressTimerWithOperationCount:timeElapsed:]
+ -[CCDonationServiceConnection _startDonationProgressTimer]
+ -[CCDonationServiceConnection addItemsWithContents:metaContents:cacheContents:reply:]
+ -[CCDonationServiceConnection beginSetDonationWithItemType:encodedDescriptors:sourceVersion:sourceValidity:options:reply:]
+ -[CCDonationServiceConnection cancelSetDonation:]
+ -[CCDonationServiceConnection description]
+ -[CCDonationServiceConnection endSetDonationWithOptions:revisionToken:reply:]
+ -[CCDonationServiceConnection initWithXPCConnection:updaterFactory:writeAccess:timeoutCheckInterval:timeoutCheckProgress:queue:]
+ -[CCDonationServiceConnection remoteUpdateFromDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:reply:]
+ -[CCDonationServiceConnection removeItemsMatchingPredicate:reply:]
+ -[CCDonationServiceConnection removeSourceItemIdentifier:reply:]
+ -[CCDonationServiceFactory .cxx_destruct]
+ -[CCDonationServiceFactory initWithWriteAccess:]
+ -[CCDonationServiceFactory initWithWriteAccess:timeoutCheckInterval:timeoutCheckProgress:]
+ -[CCDonationServiceFactory makeConnection:]
+ -[CCDonationServiceFactory makeXPCConnection:]
+ -[CCRapportSyncEngine initWithQueue:rapportManager:readAccess:donationServiceProvider:localDeviceUUID:]
+ -[CCSetStoreUpdateServiceExported addItemsWithContents:metaContents:cacheContents:reply:]
+ -[CCSetStoreUpdateServiceExported beginSetDonationWithItemType:encodedDescriptors:sourceVersion:sourceValidity:options:reply:]
+ -[CCSetStoreUpdateServiceExported cancelSetDonation:]
+ -[CCSetStoreUpdateServiceExported endSetDonationWithOptions:revisionToken:reply:]
+ -[CCSetStoreUpdateServiceExported initWithQueue:process:connection:writeAccess:donationServiceFactory:]
+ -[CCSetStoreUpdateServiceExported remoteUpdateFromDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:reply:]
+ -[CCSetStoreUpdateServiceExported removeItemsMatchingPredicate:reply:]
+ -[CCSetStoreUpdateServiceExported removeSourceItemIdentifier:reply:]
+ -[CCSetVersionedMergeable _donateRemoteUpdateWithType:fromPeerDeviceUUID:peerDeviceSite:relayedDeviceSites:mergeableDelta:].cold.2
+ -[CCSetVersionedMergeable _donateRemoteUpdateWithType:fromPeerDeviceUUID:peerDeviceSite:relayedDeviceSites:mergeableDelta:].cold.3
+ -[CCSetVersionedMergeable _donateRemoteUpdateWithType:fromPeerDeviceUUID:peerDeviceSite:relayedDeviceSites:mergeableDelta:].cold.4
+ -[CCSetVersionedMergeable initWithSet:readAccess:donationServiceProvider:mergeableDeltasFileURL:]
+ GCC_except_table19
+ GCC_except_table8
+ OBJC_IVAR_$_CCDifferentialSetUpdater._clientAddOrUpdateCount
+ OBJC_IVAR_$_CCDifferentialSetUpdater._clientFinished
+ OBJC_IVAR_$_CCDifferentialSetUpdater._clientRemoveCount
+ OBJC_IVAR_$_CCDifferentialSetUpdater._dataResource
+ OBJC_IVAR_$_CCDifferentialSetUpdater._databaseWriter
+ OBJC_IVAR_$_CCDifferentialSetUpdater._diffUpdateCache
+ OBJC_IVAR_$_CCDifferentialSetUpdater._fullSetFallbackError
+ OBJC_IVAR_$_CCDifferentialSetUpdater._itemType
+ OBJC_IVAR_$_CCDifferentialSetUpdater._priors
+ OBJC_IVAR_$_CCDifferentialSetUpdater._request
+ OBJC_IVAR_$_CCDifferentialSetUpdater._status
+ OBJC_IVAR_$_CCDifferentialSetUpdaterFactory._writeAccess
+ OBJC_IVAR_$_CCDifferentialUpdateCache._unwritten_set
+ OBJC_IVAR_$_CCDonationRequest._accessAssertion
+ OBJC_IVAR_$_CCDonationRequest._attributionFunction
+ OBJC_IVAR_$_CCDonationRequest._description
+ OBJC_IVAR_$_CCDonationRequest._options
+ OBJC_IVAR_$_CCDonationRequest._requestId
+ OBJC_IVAR_$_CCDonationRequest._set
+ OBJC_IVAR_$_CCDonationRequest._sourceValidity
+ OBJC_IVAR_$_CCDonationRequest._sourceVersion
+ OBJC_IVAR_$_CCDonationServiceConnection._cacheUpdater
+ OBJC_IVAR_$_CCDonationServiceConnection._cancelationError
+ OBJC_IVAR_$_CCDonationServiceConnection._queue
+ OBJC_IVAR_$_CCDonationServiceConnection._setUpdater
+ OBJC_IVAR_$_CCDonationServiceConnection._timeoutCheckInterval
+ OBJC_IVAR_$_CCDonationServiceConnection._timeoutCheckProgress
+ OBJC_IVAR_$_CCDonationServiceConnection._updaterFactory
+ OBJC_IVAR_$_CCDonationServiceConnection._writeAccess
+ OBJC_IVAR_$_CCDonationServiceConnection._xpcConnection
+ OBJC_IVAR_$_CCDonationServiceFactory._queue
+ OBJC_IVAR_$_CCDonationServiceFactory._timeoutCheckInterval
+ OBJC_IVAR_$_CCDonationServiceFactory._timeoutCheckProgress
+ OBJC_IVAR_$_CCDonationServiceFactory._updaterFactory
+ OBJC_IVAR_$_CCDonationServiceFactory._writeAccess
+ OBJC_IVAR_$_CCRapportSyncEngine._donationServiceProvider
+ OBJC_IVAR_$_CCSetStoreUpdateService._donationServiceFactory
+ OBJC_IVAR_$_CCSetStoreUpdateServiceExported._donationServiceConnection
+ OBJC_IVAR_$_CCSetStoreUpdateServiceExported._donationServiceFactory
+ OBJC_IVAR_$_CCSetVersionedMergeable._donationServiceProvider
+ _BMAccessErrorDomain
+ _CCAttributionFunctionForSet
+ _CCDatabaseErrorDomain
+ _CCDatabaseUnderlyingError
+ _CCDonationServiceRequestDescription
+ _CCDonationServiceRequestParametersDescription
+ _CCDonationServiceStatusDescription
+ _CCItemErrorDomain
+ _CCSetDonationErrorDomain
+ _CCSetErrorWithDetails
+ _CCSourceItemIdentifierHash
+ _OBJC_CLASS_$_CCCachedDocumentUtilities
+ _OBJC_CLASS_$_CCDifferentialSetUpdater
+ _OBJC_CLASS_$_CCDifferentialSetUpdaterFactory
+ _OBJC_CLASS_$_CCDonationRequest
+ _OBJC_CLASS_$_CCDonationServiceConnection
+ _OBJC_CLASS_$_CCDonationServiceFactory
+ _OBJC_CLASS_$_CCDonationServicePriors
+ _OBJC_METACLASS_$_CCDifferentialSetUpdater
+ _OBJC_METACLASS_$_CCDifferentialSetUpdaterFactory
+ _OBJC_METACLASS_$_CCDonationRequest
+ _OBJC_METACLASS_$_CCDonationServiceConnection
+ _OBJC_METACLASS_$_CCDonationServiceFactory
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ __114-[CCDifferentialSetUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:error:]_block_invoke.75
+ __114-[CCDifferentialSetUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:error:]_block_invoke.75.cold.1
+ __114-[CCDifferentialSetUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:error:]_block_invoke.76
+ __114-[CCDifferentialSetUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:error:]_block_invoke.cold.1
+ __114-[CCDifferentialSetUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:error:]_block_invoke.cold.2
+ __46-[CCDifferentialSetUpdater _deleteStaleItems:]_block_invoke.cold.1
+ __57-[CCRapportSyncEngine fetchMergeableDeltasRequestHandler]_block_invoke.95
+ __77-[CCSetVersionedMergeable mergeableDeltasForMetadata:atomBatchVersion:error:]_block_invoke.22
+ __OBJC_$_INSTANCE_METHODS_CCDifferentialSetUpdater
+ __OBJC_$_INSTANCE_METHODS_CCDifferentialSetUpdaterFactory
+ __OBJC_$_INSTANCE_METHODS_CCDonationRequest
+ __OBJC_$_INSTANCE_METHODS_CCDonationServiceConnection
+ __OBJC_$_INSTANCE_METHODS_CCDonationServiceFactory
+ __OBJC_$_INSTANCE_VARIABLES_CCDifferentialSetUpdater
+ __OBJC_$_INSTANCE_VARIABLES_CCDifferentialSetUpdaterFactory
+ __OBJC_$_INSTANCE_VARIABLES_CCDonationRequest
+ __OBJC_$_INSTANCE_VARIABLES_CCDonationServiceConnection
+ __OBJC_$_INSTANCE_VARIABLES_CCDonationServiceFactory
+ __OBJC_$_PROP_LIST_CCDifferentialSetUpdater
+ __OBJC_$_PROP_LIST_CCDonationRequest
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CCDonationService
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CCDonationService
+ __OBJC_$_PROTOCOL_REFS_CCDonationServiceClient
+ __OBJC_$_PROTOCOL_REFS_CCDonationServiceServer
+ __OBJC_CLASS_PROTOCOLS_$_CCDonationServiceConnection
+ __OBJC_CLASS_RO_$_CCDifferentialSetUpdater
+ __OBJC_CLASS_RO_$_CCDifferentialSetUpdaterFactory
+ __OBJC_CLASS_RO_$_CCDonationRequest
+ __OBJC_CLASS_RO_$_CCDonationServiceConnection
+ __OBJC_CLASS_RO_$_CCDonationServiceFactory
+ __OBJC_LABEL_PROTOCOL_$_CCDonationService
+ __OBJC_LABEL_PROTOCOL_$_CCDonationServiceClient
+ __OBJC_LABEL_PROTOCOL_$_CCDonationServiceServer
+ __OBJC_METACLASS_RO_$_CCDifferentialSetUpdater
+ __OBJC_METACLASS_RO_$_CCDifferentialSetUpdaterFactory
+ __OBJC_METACLASS_RO_$_CCDonationRequest
+ __OBJC_METACLASS_RO_$_CCDonationServiceConnection
+ __OBJC_METACLASS_RO_$_CCDonationServiceFactory
+ __OBJC_PROTOCOL_$_CCDonationService
+ __OBJC_PROTOCOL_$_CCDonationServiceClient
+ __OBJC_PROTOCOL_$_CCDonationServiceServer
+ __ZSt28__throw_bad_array_new_lengthB9nqe210106v
+ ___114-[CCDifferentialSetUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:error:]_block_invoke
+ ___121-[CCDonationServiceConnection remoteUpdateFromDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:reply:]_block_invoke
+ ___122-[CCDonationServiceConnection beginSetDonationWithItemType:encodedDescriptors:sourceVersion:sourceValidity:options:reply:]_block_invoke
+ ___46-[CCDifferentialSetUpdater _deleteStaleItems:]_block_invoke
+ ___49-[CCDonationServiceConnection cancelSetDonation:]_block_invoke
+ ___63-[CCDifferentialSetUpdater removeItemsMatchingPredicate:error:]_block_invoke
+ ___64-[CCDonationServiceConnection removeSourceItemIdentifier:reply:]_block_invoke
+ ___65-[CCDonationServiceConnection _performOperation:reply:withBlock:]_block_invoke
+ ___66-[CCDonationServiceConnection removeItemsMatchingPredicate:reply:]_block_invoke
+ ___75-[CCDonationServiceConnection _performOperation:onUpdater:withBlock:error:]_block_invoke
+ ___77-[CCDonationServiceConnection endSetDonationWithOptions:revisionToken:reply:]_block_invoke
+ ___85-[CCDonationServiceConnection addItemsWithContents:metaContents:cacheContents:reply:]_block_invoke
+ ___87-[CCDonationServiceConnection _setDonationProgressTimerWithOperationCount:timeElapsed:]_block_invoke
+ ___block_descriptor_32_e38_B24?0"CCDifferentialSetUpdater"8^16l
+ ___block_descriptor_40_e8_32s_e38_B24?0"CCDifferentialSetUpdater"8^16l
+ ___block_descriptor_42_e8_32s_e38_B24?0"CCDifferentialSetUpdater"8^16l
+ ___block_descriptor_48_e8_32s40r_e18_B16?0"NSNumber"8l
+ ___block_descriptor_48_e8_32s40s_e39_v24?0"CCContentProvenanceRecord"8^B16l
+ ___block_descriptor_64_e8_32r40w_e5_v8?0l
+ ___block_descriptor_64_e8_32s40bs48r56r_e5_v8?0l
+ ___block_descriptor_64_e8_32s40s48bs56bs_e5_v8?0l
+ ___block_descriptor_64_e8_32s40s48r56r_e18_B16?0"NSNumber"8l
+ ___block_descriptor_64_e8_32s40s48r56r_e30_v40?0{_NSRange=QQ}8C24C28^B32l
+ ___block_descriptor_64_e8_32s40s48s56s_e38_B24?0"CCDifferentialSetUpdater"8^16l
+ ___block_descriptor_72_e8_32s40s48s56r64r_e28_v32?0"CKAtomProxy"8Q16^B24l
+ ___block_descriptor_74_e8_32s40s48s56s64s_e38_B24?0"CCDifferentialSetUpdater"8^16l
+ ___block_descriptor_76_e8_32s40s48s56s64bs_e5_v8?0l
+ ___block_descriptor_80_e8_32s40s48s56s64r72r_e41_v24?0"CKDistributedSiteIdentifier"8^B16l
+ ___copy_helper_block_e8_32r40w
+ ___copy_helper_block_e8_32s40b48r56r
+ ___copy_helper_block_e8_32s40s48b56b
+ ___copy_helper_block_e8_32s40s48r56r
+ ___copy_helper_block_e8_32s40s48s56s
+ ___copy_helper_block_e8_32s40s48s56s64r72r
+ ___copy_helper_block_e8_32s40s48s56s64s
+ ___destroy_helper_block_e8_32r40w
+ ___destroy_helper_block_e8_32s40s48r56r
+ ___destroy_helper_block_e8_32s40s48s56s64r72r
+ __block_literal_global.101
+ __block_literal_global.103
+ __block_literal_global.105
+ _bzero
+ _objc_msgSend$_cancelDonation:operation:forError:
+ _objc_msgSend$_cancelRequestedDonation:forError:
+ _objc_msgSend$_deleteStaleItems:
+ _objc_msgSend$_diffUpdateItemContentData:metaContentData:error:
+ _objc_msgSend$_finishWithRevisionToken:designateAsFullSet:error:
+ _objc_msgSend$_performOperation:onUpdater:withBlock:error:
+ _objc_msgSend$_performOperation:reply:withBlock:
+ _objc_msgSend$_remoteCRDTSetDonationWithItemType:descriptors:serviceProvider:error:
+ _objc_msgSend$_requestUpdateForSetWithIdentifier:descriptors:sourceVersion:sourceValidity:options:error:
+ _objc_msgSend$_serviceError:operation:
+ _objc_msgSend$_setDonationProgressTimerWithOperationCount:timeElapsed:
+ _objc_msgSend$_startDonationProgressTimer
+ _objc_msgSend$_statusForUpdate
+ _objc_msgSend$_tombstoneSet:
+ _objc_msgSend$_unsupportedUpdateTypeForMethod:
+ _objc_msgSend$addDocumentCacheContents:associatedItemContents:associatedItemMetaContents:associatedSet:error:
+ _objc_msgSend$addItemsWithContents:metaContents:cacheContents:reply:
+ _objc_msgSend$addItemsWithContents:metaContents:error:
+ _objc_msgSend$addUnwrittenSourceItemIdHash:
+ _objc_msgSend$attributionFunction
+ _objc_msgSend$beginSetDonationWithItemType:encodedDescriptors:sourceVersion:sourceValidity:options:reply:
+ _objc_msgSend$beginUpdateForDonationRequest:error:
+ _objc_msgSend$cacheDescriptorsFromAssociatedSet:error:
+ _objc_msgSend$cancelSetDonation:
+ _objc_msgSend$commitUpdate:
+ _objc_msgSend$databaseWriterForDonationRequest:outDataResource:error:
+ _objc_msgSend$date
+ _objc_msgSend$deleteAllLocalInstances:
+ _objc_msgSend$deleteContentRecordsNoLongerReferencedByAnyProvenanceRecord:
+ _objc_msgSend$deleteSourceItemIdHash:error:
+ _objc_msgSend$deltaProduced
+ _objc_msgSend$documentCachePredicateFromAssociatedSetPredicate:error:
+ _objc_msgSend$documentCacheSetIdentifier
+ _objc_msgSend$endSetDonationWithOptions:revisionToken:reply:
+ _objc_msgSend$enumerateAllSetsWithIdentifiers:descriptors:options:startAfterSet:error:usingBlock:
+ _objc_msgSend$enumerateContentProvenanceRecordsForStateVector:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:
+ _objc_msgSend$enumerateLocalInstancesMatchingPredicate:error:usingBlock:
+ _objc_msgSend$enumerateUnwrittenLocalInstancesWithError:usingBlock:
+ _objc_msgSend$expireRemoteDeviceUUID:error:
+ _objc_msgSend$finishUpdateWithRevisionToken:designateAsFullSet:tombstoneSet:error:
+ _objc_msgSend$fullSetFallbackError
+ _objc_msgSend$hasUnwrittenSourceItemIdHash:
+ _objc_msgSend$initWithQueue:process:connection:writeAccess:donationServiceFactory:
+ _objc_msgSend$initWithQueue:rapportManager:readAccess:donationServiceProvider:localDeviceUUID:
+ _objc_msgSend$initWithRequest:databaseWriter:dataResource:error:
+ _objc_msgSend$initWithSet:readAccess:donationServiceProvider:mergeableDeltasFileURL:
+ _objc_msgSend$initWithSet:sourceVersion:sourceValidity:options:accessAssertion:
+ _objc_msgSend$initWithWriteAccess:timeoutCheckInterval:timeoutCheckProgress:
+ _objc_msgSend$initWithXPCConnection:updaterFactory:writeAccess:timeoutCheckInterval:timeoutCheckProgress:queue:
+ _objc_msgSend$insertItemWithSourceItemIdHash:instanceHash:contentHash:metaContent:content:isDuplicate:error:
+ _objc_msgSend$insertRemoteContent:contentHash:sequenceNumber:onDeviceRowId:error:
+ _objc_msgSend$isCacheEnabledAssociatedSet:
+ _objc_msgSend$isDocumentCacheSet:
+ _objc_msgSend$isEqualToDonationRequest:
+ _objc_msgSend$joinDonatedDocumentCacheContents:withAssociatedItemContents:associatedItemMetaContents:associatedSet:outContents:outMetaContents:error:
+ _objc_msgSend$numberWithLongLong:
+ _objc_msgSend$prepareItemFieldIndexes:
+ _objc_msgSend$registerRemoteDeviceSite:peerDeviceUUID:isRelayed:hasDeltas:returningRowId:error:
+ _objc_msgSend$remoteUpdateFromDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:reply:
+ _objc_msgSend$remoteUpdateFromDeviceUUID:withType:mergeableDelta:peerDeviceSite:relayedDeviceSites:error:
+ _objc_msgSend$removeItemsMatchingPredicate:error:
+ _objc_msgSend$removeItemsMatchingPredicate:reply:
+ _objc_msgSend$removeSourceItemIdentifier:error:
+ _objc_msgSend$removeSourceItemIdentifier:reply:
+ _objc_msgSend$rollbackUpdate:
+ _objc_msgSend$selectAllDeviceRecords:
+ _objc_msgSend$selectSourceItemIdHash:outInstanceHash:outContentHash:isDuplicate:error:
+ _objc_msgSend$sequenceNumber
+ _objc_msgSend$setStatus:
+ _objc_msgSend$sharedItemRevisedCount
+ _objc_msgSend$status
+ _objc_msgSend$timeIntervalSince1970
+ _objc_msgSend$tombstoneContentSequenceNumbersInRange:forRemoteDeviceRowId:error:
+ _objc_msgSend$unwrittenItemCount
+ _objc_msgSend$updateContent:andMetaContent:sourceItemIdHash:contentHash:instanceHash:isDuplicate:error:
+ _objc_msgSend$updateLastLocalDonationDate:error:
+ _objc_msgSend$updateMetaContent:sourceItemIdHash:instanceHash:contentHash:isDuplicate:error:
+ _objc_msgSend$updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:error:
+ _objc_msgSend$updateRevisionToken:error:
+ _objc_msgSend$writeOnlyInstanceForSet:donationServiceProvider:
- +[CCDifferentialUpdater updaterForSet:withRequest:setWriter:changeNotifier:timeout:]
- +[CCDifferentialUpdater updaterForSet:withRequest:setWriter:changeNotifier:timeout:].cold.1
- +[CCSetVersionedMergeable writeOnlyInstanceForSet:donateServiceProvider:]
- -[CCDifferentialUpdateCache addUnmodifiedSourceItemIdHash:]
- -[CCDifferentialUpdateCache hasUnmodifiedSourceItemIdHash:]
- -[CCDifferentialUpdateCache unmodifiedItemCount]
- -[CCDifferentialUpdater .cxx_destruct]
- -[CCDifferentialUpdater _clearSetTombstoneStatus]
- -[CCDifferentialUpdater _complete:]
- -[CCDifferentialUpdater _deleteStaleItems]
- -[CCDifferentialUpdater _diffUpdateItemsWithContents:metaContents:]
- -[CCDifferentialUpdater _diffUpdateItemsWithContents:metaContents:].cold.1
- -[CCDifferentialUpdater _diffUpdateItemsWithContents:metaContents:].cold.2
- -[CCDifferentialUpdater _finishWithRevisionToken:designateAsFullSet:]
- -[CCDifferentialUpdater _finishWithRevisionToken:designateAsFullSet:].cold.1
- -[CCDifferentialUpdater _interrupt]
- -[CCDifferentialUpdater _readLocalSourcePriorsFromDatabase]
- -[CCDifferentialUpdater _tombstoneSet]
- -[CCDifferentialUpdater _tombstoneSet].cold.1
- -[CCDifferentialUpdater _tombstoneSet].cold.2
- -[CCDifferentialUpdater abort]
- -[CCDifferentialUpdater addItemsWithContents:metaContents:]
- -[CCDifferentialUpdater addItemsWithContents:metaContents:].cold.1
- -[CCDifferentialUpdater addItemsWithContents:metaContents:].cold.2
- -[CCDifferentialUpdater addItemsWithContents:metaContents:].cold.3
- -[CCDifferentialUpdater clientAddOrUpdateCount]
- -[CCDifferentialUpdater clientFinished]
- -[CCDifferentialUpdater clientRemoveCount]
- -[CCDifferentialUpdater description]
- -[CCDifferentialUpdater didCommit]
- -[CCDifferentialUpdater finishUpdateWithRevisionToken:designateAsFullSet:]
- -[CCDifferentialUpdater incrementalErrorCode]
- -[CCDifferentialUpdater initWithSet:request:setWriter:database:changeNotifier:completion:]
- -[CCDifferentialUpdater modifiedRowCount]
- -[CCDifferentialUpdater priorVersion]
- -[CCDifferentialUpdater priors]
- -[CCDifferentialUpdater removeSourceItemIdentifier:]
- -[CCDifferentialUpdater removeSourceItemIdentifier:].cold.1
- -[CCDifferentialUpdater removeSourceItemIdentifier:].cold.2
- -[CCDifferentialUpdater setDidCommit:]
- -[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:]
- -[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:].cold.1
- -[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:].cold.2
- -[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:].cold.3
- -[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:].cold.4
- -[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:].cold.5
- -[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:].cold.6
- -[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:].cold.7
- -[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:].cold.8
- -[CCDifferentialUpdater updateType]
- -[CCDifferentialUpdater waitForCommit:]
- -[CCDifferentialUpdaterFactory .cxx_destruct]
- -[CCDifferentialUpdaterFactory initWithWriteAccess:changeNotifier:timeout:]
- -[CCDifferentialUpdaterFactory updaterForSet:withRequest:]
- -[CCDifferentialUpdaterFactory updaterForSet:withRequest:].cold.1
- -[CCDonateConnection .cxx_destruct]
- -[CCDonateConnection _cleanupDonation:]
- -[CCDonateConnection _cleanupRequestState]
- -[CCDonateConnection abortSetDonation]
- -[CCDonateConnection addItemsWithContents:metaContents:completion:]
- -[CCDonateConnection attributionFunction]
- -[CCDonateConnection beginSetDonationWithItemType:encodedDescriptors:sourceVersion:sourceValidity:options:completion:]
- -[CCDonateConnection beginSetDonationWithItemType:encodedDescriptors:sourceVersion:sourceValidity:options:completion:].cold.1
- -[CCDonateConnection beginSetDonationWithItemType:encodedDescriptors:sourceVersion:sourceValidity:options:completion:].cold.2
- -[CCDonateConnection beginSetDonationWithItemType:encodedDescriptors:sourceVersion:sourceValidity:options:completion:].cold.3
- -[CCDonateConnection beginSetDonationWithItemType:encodedDescriptors:sourceVersion:sourceValidity:options:completion:].cold.4
- -[CCDonateConnection endSetDonationWithOptions:revisionToken:completion:]
- -[CCDonateConnection initWithRequestManager:xpcConnection:]
- -[CCDonateConnection init]
- -[CCDonateConnection isAlive]
- -[CCDonateConnection isXPC]
- -[CCDonateConnection openStreamCompletion]
- -[CCDonateConnection queue]
- -[CCDonateConnection rejectConnection]
- -[CCDonateConnection remoteUpdateFromDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:completion:]
- -[CCDonateConnection removeSourceItemIdentifier:completion:]
- -[CCDonateConnection requestManager]
- -[CCDonateConnection request]
- -[CCDonateConnection resume]
- -[CCDonateConnection resume].cold.1
- -[CCDonateConnection resume].cold.2
- -[CCDonateConnection resume].cold.3
- -[CCDonateConnection setAttributionFunction:]
- -[CCDonateConnection setOpenStreamCompletion:]
- -[CCDonateConnection setQueue:]
- -[CCDonateConnection setRequest:]
- -[CCDonateConnection setRequestManager:]
- -[CCDonateConnection setSet:]
- -[CCDonateConnection setUpdater:]
- -[CCDonateConnection setXpcConnection:]
- -[CCDonateConnection set]
- -[CCDonateConnection timeout]
- -[CCDonateConnection updater]
- -[CCDonateConnection xpcConnection]
- -[CCDonateConnectionFactory .cxx_destruct]
- -[CCDonateConnectionFactory initWithRequestManager:]
- -[CCDonateConnectionFactory makeConnection:]
- -[CCDonateConnectionFactory makeXPCConnection:]
- -[CCDonateConnectionFactory terminateConnection:]
- -[CCDonateRequest .cxx_destruct]
- -[CCDonateRequest _connectionTypeString]
- -[CCDonateRequest accessAssertion]
- -[CCDonateRequest description]
- -[CCDonateRequest encodedDescriptors]
- -[CCDonateRequest handle]
- -[CCDonateRequest hasInlineFallback]
- -[CCDonateRequest hash]
- -[CCDonateRequest initWithConnection:manager:itemType:encodedDescriptors:personaIdentifier:sourceVersion:sourceValidity:options:accessAssertion:]
- -[CCDonateRequest isEqual:]
- -[CCDonateRequest isEqualToDonateRequest:]
- -[CCDonateRequest isFullSet]
- -[CCDonateRequest isRemoteSync]
- -[CCDonateRequest itemType]
- -[CCDonateRequest options]
- -[CCDonateRequest personaIdentifier]
- -[CCDonateRequest reject]
- -[CCDonateRequest requestId]
- -[CCDonateRequest sourceValidity]
- -[CCDonateRequest sourceVersion]
- -[CCDonateRequest terminateWithType:]
- -[CCDonateRequest timeout]
- -[CCDonateRequestManager .cxx_destruct]
- -[CCDonateRequestManager _beginTransaction]
- -[CCDonateRequestManager _beginTransaction].cold.1
- -[CCDonateRequestManager _dequeue]
- -[CCDonateRequestManager _endTransaction]
- -[CCDonateRequestManager _endTransaction].cold.1
- -[CCDonateRequestManager _enqueue:]
- -[CCDonateRequestManager _handleNextRequest]
- -[CCDonateRequestManager _handleNextRequest].cold.1
- -[CCDonateRequestManager _isActiveRequestId:]
- -[CCDonateRequestManager completeRequest:]
- -[CCDonateRequestManager initWithWriteAccess:]
- -[CCDonateRequestManager initWithWriteAccess:changeNotifier:donationTimeout:]
- -[CCDonateRequestManager init]
- -[CCDonateRequestManager requestAccessToResource:withMode:error:]
- -[CCDonateRequestManager resume]
- -[CCDonateRequestManager submitRequest:]
- -[CCDonateRequestManager suspend]
- -[CCDonateRequestManager updaterFactory]
- -[CCDonateRequestQueueNode .cxx_destruct]
- -[CCDonateRequestQueueNode next]
- -[CCDonateRequestQueueNode request]
- -[CCDonateRequestQueueNode setNext:]
- -[CCDonateRequestQueueNode setRequest:]
- -[CCRapportSyncEngine initWithQueue:rapportManager:readAccess:donateServiceProvider:localDeviceUUID:]
- -[CCSetStoreUpdateServiceExported _setupDonateConnectionWithItemType:]
- -[CCSetStoreUpdateServiceExported _setupDonateConnectionWithItemType:].cold.1
- -[CCSetStoreUpdateServiceExported _setupDonateConnectionWithItemType:].cold.2
- -[CCSetStoreUpdateServiceExported abortSetDonation]
- -[CCSetStoreUpdateServiceExported addItemsWithContents:metaContents:completion:]
- -[CCSetStoreUpdateServiceExported beginSetDonationWithItemType:encodedDescriptors:sourceVersion:sourceValidity:options:completion:]
- -[CCSetStoreUpdateServiceExported endSetDonationWithOptions:revisionToken:completion:]
- -[CCSetStoreUpdateServiceExported initWithQueue:process:connection:writeAccess:donateConnectionFactory:]
- -[CCSetStoreUpdateServiceExported remoteUpdateFromDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:completion:]
- -[CCSetStoreUpdateServiceExported removeSourceItemIdentifier:completion:]
- -[CCSetVersionedMergeable initWithSet:readAccess:donateServiceProvider:mergeableDeltasFileURL:]
- GCC_except_table25
- GCC_except_table33
- GCC_except_table7
- GCC_except_table71
- GCC_except_table76
- GCC_except_table78
- OBJC_IVAR_$_CCDifferentialUpdateCache._unmodified_set
- OBJC_IVAR_$_CCDifferentialUpdater._changeNotifier
- OBJC_IVAR_$_CCDifferentialUpdater._clientAddOrUpdateCount
- OBJC_IVAR_$_CCDifferentialUpdater._clientFinished
- OBJC_IVAR_$_CCDifferentialUpdater._clientRemoveCount
- OBJC_IVAR_$_CCDifferentialUpdater._completion
- OBJC_IVAR_$_CCDifferentialUpdater._databaseUpdater
- OBJC_IVAR_$_CCDifferentialUpdater._deltaProduced
- OBJC_IVAR_$_CCDifferentialUpdater._didCommit
- OBJC_IVAR_$_CCDifferentialUpdater._diffUpdateCache
- OBJC_IVAR_$_CCDifferentialUpdater._incrementalErrorCode
- OBJC_IVAR_$_CCDifferentialUpdater._interrupt
- OBJC_IVAR_$_CCDifferentialUpdater._priors
- OBJC_IVAR_$_CCDifferentialUpdater._requestDescription
- OBJC_IVAR_$_CCDifferentialUpdater._set
- OBJC_IVAR_$_CCDifferentialUpdater._setWriter
- OBJC_IVAR_$_CCDifferentialUpdater._updateType
- OBJC_IVAR_$_CCDifferentialUpdaterFactory._changeNotifier
- OBJC_IVAR_$_CCDifferentialUpdaterFactory._timeout
- OBJC_IVAR_$_CCDifferentialUpdaterFactory._writeAccess
- OBJC_IVAR_$_CCDonateConnection._attributionFunction
- OBJC_IVAR_$_CCDonateConnection._isXPC
- OBJC_IVAR_$_CCDonateConnection._openStreamCompletion
- OBJC_IVAR_$_CCDonateConnection._queue
- OBJC_IVAR_$_CCDonateConnection._request
- OBJC_IVAR_$_CCDonateConnection._requestManager
- OBJC_IVAR_$_CCDonateConnection._set
- OBJC_IVAR_$_CCDonateConnection._updater
- OBJC_IVAR_$_CCDonateConnection._xpcConnection
- OBJC_IVAR_$_CCDonateConnectionFactory._requestManager
- OBJC_IVAR_$_CCDonateRequest._accessAssertion
- OBJC_IVAR_$_CCDonateRequest._connection
- OBJC_IVAR_$_CCDonateRequest._encodedDescriptors
- OBJC_IVAR_$_CCDonateRequest._itemType
- OBJC_IVAR_$_CCDonateRequest._manager
- OBJC_IVAR_$_CCDonateRequest._options
- OBJC_IVAR_$_CCDonateRequest._personaIdentifier
- OBJC_IVAR_$_CCDonateRequest._requestHandledSignpostId
- OBJC_IVAR_$_CCDonateRequest._requestId
- OBJC_IVAR_$_CCDonateRequest._requestQueuedSignpostId
- OBJC_IVAR_$_CCDonateRequest._sourceValidity
- OBJC_IVAR_$_CCDonateRequest._sourceVersion
- OBJC_IVAR_$_CCDonateRequestManager._activeRequest
- OBJC_IVAR_$_CCDonateRequestManager._changeNotifier
- OBJC_IVAR_$_CCDonateRequestManager._donationTimeout
- OBJC_IVAR_$_CCDonateRequestManager._eventIdCounter
- OBJC_IVAR_$_CCDonateRequestManager._executionQueue
- OBJC_IVAR_$_CCDonateRequestManager._firstNode
- OBJC_IVAR_$_CCDonateRequestManager._lastNode
- OBJC_IVAR_$_CCDonateRequestManager._registryQueue
- OBJC_IVAR_$_CCDonateRequestManager._suspended
- OBJC_IVAR_$_CCDonateRequestManager._transaction
- OBJC_IVAR_$_CCDonateRequestManager._transactionCounter
- OBJC_IVAR_$_CCDonateRequestManager._updaterFactory
- OBJC_IVAR_$_CCDonateRequestManager._writeAccess
- OBJC_IVAR_$_CCDonateRequestQueueNode._next
- OBJC_IVAR_$_CCDonateRequestQueueNode._request
- OBJC_IVAR_$_CCRapportSyncEngine._donateServiceProvider
- OBJC_IVAR_$_CCSetStoreUpdateService._donateConnectionFactory
- OBJC_IVAR_$_CCSetStoreUpdateService._donateRequestManager
- OBJC_IVAR_$_CCSetStoreUpdateServiceExported._donateConnection
- OBJC_IVAR_$_CCSetStoreUpdateServiceExported._donateConnectionFactory
- OBJC_IVAR_$_CCSetVersionedMergeable._donateServiceProvider
- _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.MobileSMS
- _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.mobilecal
- _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.mobilesafari
- _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.mobileslideshow
- _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.podcasts
- _ATTRIBUTE_WORK_TO__AppIntentsIndexedEntity-com.apple.reminders
- _CCAttributionIdentifier
- _CCDifferentialUpdateTypeDescription
- _CCDonateRequestTerminationTypeDescription
- _CCDonateServiceRequestDescription
- _CCDonateServiceResponseDescription
- _CCHash64String
- _NSInternalInconsistencyException
- _OBJC_CLASS_$_CCDatabaseUpdater
- _OBJC_CLASS_$_CCDifferentialUpdater
- _OBJC_CLASS_$_CCDifferentialUpdaterFactory
- _OBJC_CLASS_$_CCDonateConnection
- _OBJC_CLASS_$_CCDonateConnectionFactory
- _OBJC_CLASS_$_CCDonateRequest
- _OBJC_CLASS_$_CCDonateRequestManager
- _OBJC_CLASS_$_CCDonateRequestQueueNode
- _OBJC_CLASS_$_CCDonateServicePriors
- _OBJC_CLASS_$_CCSetChangeRemoteXPCNotifier
- _OBJC_CLASS_$_NSConstantDictionary
- _OBJC_CLASS_$_NSConstantDoubleNumber
- _OBJC_CLASS_$_NSException
- _OBJC_METACLASS_$_CCDifferentialUpdater
- _OBJC_METACLASS_$_CCDifferentialUpdaterFactory
- _OBJC_METACLASS_$_CCDonateConnection
- _OBJC_METACLASS_$_CCDonateConnectionFactory
- _OBJC_METACLASS_$_CCDonateRequest
- _OBJC_METACLASS_$_CCDonateRequestManager
- _OBJC_METACLASS_$_CCDonateRequestQueueNode
- __105-[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:]_block_invoke.63
- __105-[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:]_block_invoke.63.cold.1
- __105-[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:]_block_invoke.64
- __105-[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:]_block_invoke.64.cold.1
- __105-[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:]_block_invoke.cold.1
- __105-[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:]_block_invoke.cold.2
- __105-[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:]_block_invoke.cold.3
- __105-[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:]_block_invoke.cold.4
- __105-[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:]_block_invoke.cold.5
- __105-[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:]_block_invoke.cold.6
- __117-[CCDonateConnection remoteUpdateFromDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:completion:]_block_invoke_2.cold.1
- __123-[CCSetVersionedMergeable _donateRemoteUpdateWithType:fromPeerDeviceUUID:peerDeviceSite:relayedDeviceSites:mergeableDelta:]_block_invoke.10
- __123-[CCSetVersionedMergeable _donateRemoteUpdateWithType:fromPeerDeviceUUID:peerDeviceSite:relayedDeviceSites:mergeableDelta:]_block_invoke.10.cold.1
- __123-[CCSetVersionedMergeable _donateRemoteUpdateWithType:fromPeerDeviceUUID:peerDeviceSite:relayedDeviceSites:mergeableDelta:]_block_invoke.10.cold.2
- __123-[CCSetVersionedMergeable _donateRemoteUpdateWithType:fromPeerDeviceUUID:peerDeviceSite:relayedDeviceSites:mergeableDelta:]_block_invoke.cold.1
- __25-[CCDonateRequest handle]_block_invoke.cold.1
- __28-[CCDonateConnection resume]_block_invoke.48
- __28-[CCDonateConnection resume]_block_invoke.49
- __42-[CCDifferentialUpdater _deleteStaleItems]_block_invoke.cold.1
- __42-[CCDonateRequestManager completeRequest:]_block_invoke.cold.1
- __44-[CCDonateRequestManager _handleNextRequest]_block_invoke.23
- __44-[CCDonateRequestManager _handleNextRequest]_block_invoke.23.cold.1
- __57-[CCRapportSyncEngine fetchMergeableDeltasRequestHandler]_block_invoke.92
- __77-[CCSetVersionedMergeable mergeableDeltasForMetadata:atomBatchVersion:error:]_block_invoke.31
- __84+[CCDifferentialUpdater updaterForSet:withRequest:setWriter:changeNotifier:timeout:]_block_invoke.11
- __84+[CCDifferentialUpdater updaterForSet:withRequest:setWriter:changeNotifier:timeout:]_block_invoke.12
- __84+[CCDifferentialUpdater updaterForSet:withRequest:setWriter:changeNotifier:timeout:]_block_invoke.12.cold.1
- __ATTRIBUTE_WORK_TO__UNKNOWN
- __OBJC_$_CLASS_METHODS_CCDifferentialUpdater
- __OBJC_$_INSTANCE_METHODS_CCDifferentialUpdater
- __OBJC_$_INSTANCE_METHODS_CCDifferentialUpdaterFactory
- __OBJC_$_INSTANCE_METHODS_CCDonateConnection
- __OBJC_$_INSTANCE_METHODS_CCDonateConnectionFactory
- __OBJC_$_INSTANCE_METHODS_CCDonateRequest
- __OBJC_$_INSTANCE_METHODS_CCDonateRequestManager
- __OBJC_$_INSTANCE_METHODS_CCDonateRequestQueueNode
- __OBJC_$_INSTANCE_VARIABLES_CCDifferentialUpdater
- __OBJC_$_INSTANCE_VARIABLES_CCDifferentialUpdaterFactory
- __OBJC_$_INSTANCE_VARIABLES_CCDonateConnection
- __OBJC_$_INSTANCE_VARIABLES_CCDonateConnectionFactory
- __OBJC_$_INSTANCE_VARIABLES_CCDonateRequest
- __OBJC_$_INSTANCE_VARIABLES_CCDonateRequestManager
- __OBJC_$_INSTANCE_VARIABLES_CCDonateRequestQueueNode
- __OBJC_$_PROP_LIST_CCDifferentialUpdater
- __OBJC_$_PROP_LIST_CCDonateConnection
- __OBJC_$_PROP_LIST_CCDonateRequest
- __OBJC_$_PROP_LIST_CCDonateRequestManager
- __OBJC_$_PROP_LIST_CCDonateRequestQueueNode
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_CCDonateService
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_CCDonateServiceProvider
- __OBJC_$_PROTOCOL_METHOD_TYPES_CCDonateService
- __OBJC_$_PROTOCOL_METHOD_TYPES_CCDonateServiceProvider
- __OBJC_$_PROTOCOL_REFS_CCDonateServiceClient
- __OBJC_$_PROTOCOL_REFS_CCDonateServiceServer
- __OBJC_CLASS_PROTOCOLS_$_CCDonateConnection
- __OBJC_CLASS_PROTOCOLS_$_CCDonateConnectionFactory
- __OBJC_CLASS_RO_$_CCDifferentialUpdater
- __OBJC_CLASS_RO_$_CCDifferentialUpdaterFactory
- __OBJC_CLASS_RO_$_CCDonateConnection
- __OBJC_CLASS_RO_$_CCDonateConnectionFactory
- __OBJC_CLASS_RO_$_CCDonateRequest
- __OBJC_CLASS_RO_$_CCDonateRequestManager
- __OBJC_CLASS_RO_$_CCDonateRequestQueueNode
- __OBJC_LABEL_PROTOCOL_$_CCDonateService
- __OBJC_LABEL_PROTOCOL_$_CCDonateServiceClient
- __OBJC_LABEL_PROTOCOL_$_CCDonateServiceProvider
- __OBJC_LABEL_PROTOCOL_$_CCDonateServiceServer
- __OBJC_METACLASS_RO_$_CCDifferentialUpdater
- __OBJC_METACLASS_RO_$_CCDifferentialUpdaterFactory
- __OBJC_METACLASS_RO_$_CCDonateConnection
- __OBJC_METACLASS_RO_$_CCDonateConnectionFactory
- __OBJC_METACLASS_RO_$_CCDonateRequest
- __OBJC_METACLASS_RO_$_CCDonateRequestManager
- __OBJC_METACLASS_RO_$_CCDonateRequestQueueNode
- __OBJC_PROTOCOL_$_CCDonateService
- __OBJC_PROTOCOL_$_CCDonateServiceClient
- __OBJC_PROTOCOL_$_CCDonateServiceProvider
- __OBJC_PROTOCOL_$_CCDonateServiceServer
- __ZSt28__throw_bad_array_new_lengthB8ne200100v
- ___105-[CCDifferentialUpdater updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:]_block_invoke
- ___117-[CCDonateConnection remoteUpdateFromDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:completion:]_block_invoke
- ___117-[CCDonateConnection remoteUpdateFromDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:completion:]_block_invoke_2
- ___123-[CCSetVersionedMergeable _donateRemoteUpdateWithType:fromPeerDeviceUUID:peerDeviceSite:relayedDeviceSites:mergeableDelta:]_block_invoke
- ___25-[CCDonateRequest handle]_block_invoke
- ___28-[CCDonateConnection resume]_block_invoke
- ___29-[CCDonateConnection isAlive]_block_invoke
- ___29-[CCDonateConnection timeout]_block_invoke
- ___32-[CCDonateRequestManager resume]_block_invoke
- ___33-[CCDonateRequestManager suspend]_block_invoke
- ___38-[CCDonateConnection abortSetDonation]_block_invoke
- ___38-[CCDonateConnection rejectConnection]_block_invoke
- ___39-[CCDifferentialUpdater waitForCommit:]_block_invoke
- ___40-[CCDonateRequestManager submitRequest:]_block_invoke
- ___42-[CCDifferentialUpdater _deleteStaleItems]_block_invoke
- ___42-[CCDonateRequestManager completeRequest:]_block_invoke
- ___44-[CCDonateRequestManager _handleNextRequest]_block_invoke
- ___60-[CCDonateConnection removeSourceItemIdentifier:completion:]_block_invoke
- ___60-[CCDonateConnection removeSourceItemIdentifier:completion:]_block_invoke_2
- ___67-[CCDonateConnection addItemsWithContents:metaContents:completion:]_block_invoke
- ___67-[CCDonateConnection addItemsWithContents:metaContents:completion:]_block_invoke_2
- ___73-[CCDonateConnection endSetDonationWithOptions:revisionToken:completion:]_block_invoke
- ___73-[CCDonateConnection endSetDonationWithOptions:revisionToken:completion:]_block_invoke_2
- ___84+[CCDifferentialUpdater updaterForSet:withRequest:setWriter:changeNotifier:timeout:]_block_invoke
- ____sharedQueue_block_invoke
- ___block_descriptor_112_e8_32s40s48s56s64s72s80bs88r96r_e49_B24?0"NSObject<CCDatabaseReadWriteAccess>"8^Q16l
- ___block_descriptor_112_e8_32s40s48s56s64s72s80bs88r96r_e5_v8?0l
- ___block_descriptor_40_e8_32s_e18_B16?0"NSNumber"8l
- ___block_descriptor_44_e8_32s_e5_v8?0l
- ___block_descriptor_48_e8_32s40r_e5_v8?0l
- ___block_descriptor_48_e8_32s40r_e8_v12?0B8l
- ___block_descriptor_48_e8_32s40s_e32_v24?0"CCProvenanceRecord"8^B16l
- ___block_descriptor_56_e8_32s40s48bs_e5_v8?0l
- ___block_descriptor_56_e8_32s40s48r_e30_v40?0{_NSRange=QQ}8C24C28^B32l
- ___block_descriptor_56_e8_32s40s48r_e8_v12?0B8l
- ___block_descriptor_64_e8_32s40s48s56bs_e5_v8?0l
- ___block_descriptor_64_e8_32s40s48s56r_e28_v32?0"CKAtomProxy"8Q16^B24l
- ___block_descriptor_66_e8_32s40s48bs56r_e5_v8?0l
- ___block_descriptor_72_e8_32s40s48s56s64r_e41_v24?0"CKDistributedSiteIdentifier"8^B16l
- ___block_descriptor_73_e8_32s40s48s56s64bs_e45_v24?0"CCRemoteCRDTSetDonation"8"NSError"16l
- ___block_descriptor_82_e8_32s40s48s56s64s72bs_e5_v8?0l
- ___copy_helper_block_e8_32s40s48b56r
- ___copy_helper_block_e8_32s40s48r
- ___copy_helper_block_e8_32s40s48s56b
- ___copy_helper_block_e8_32s40s48s56r
- ___copy_helper_block_e8_32s40s48s56s64r
- ___copy_helper_block_e8_32s40s48s56s64s72b
- ___copy_helper_block_e8_32s40s48s56s64s72s80b88r96r
- ___destroy_helper_block_e8_32s40s48r
- ___destroy_helper_block_e8_32s40s48s56r
- ___destroy_helper_block_e8_32s40s48s56s64r
- ___destroy_helper_block_e8_32s40s48s56s64s72s80s88r96r
- __block_literal_global.100
- __block_literal_global.102
- __block_literal_global.98
- __os_signpost_emit_with_name_impl
- __recursivelyWaitForTransactionProgress
- __sharedQueue
- _objc_exception_throw
- _objc_msgSend$_beginTransaction
- _objc_msgSend$_cleanupDonation:
- _objc_msgSend$_cleanupRequestState
- _objc_msgSend$_clearSetTombstoneStatus
- _objc_msgSend$_complete:
- _objc_msgSend$_connectionTypeString
- _objc_msgSend$_deleteStaleItems
- _objc_msgSend$_dequeue
- _objc_msgSend$_diffUpdateItemsWithContents:metaContents:
- _objc_msgSend$_endTransaction
- _objc_msgSend$_enqueue:
- _objc_msgSend$_finishWithRevisionToken:designateAsFullSet:
- _objc_msgSend$_handleNextRequest
- _objc_msgSend$_interrupt
- _objc_msgSend$_isActiveRequestId:
- _objc_msgSend$_setupDonateConnectionWithItemType:
- _objc_msgSend$_tombstoneSet
- _objc_msgSend$abortSetDonation
- _objc_msgSend$accessAssertion
- _objc_msgSend$addItemsWithContents:metaContents:
- _objc_msgSend$addItemsWithContents:metaContents:completion:
- _objc_msgSend$addUnmodifiedSourceItemIdHash:
- _objc_msgSend$allowsAccessToSetStoreUpdateServiceForSet:
- _objc_msgSend$beginSetDonationWithItemType:encodedDescriptors:sourceVersion:sourceValidity:options:completion:
- _objc_msgSend$completeRequest:
- _objc_msgSend$contentSequenceNumber
- _objc_msgSend$deleteAllLocalInstances
- _objc_msgSend$deleteContentRecordsNoLongerReferencedByAnyProvenanceRecord
- _objc_msgSend$deleteSourceItemIdHash:
- _objc_msgSend$descriptionOfProcessAndUseCase
- _objc_msgSend$endSetDonationWithOptions:revisionToken:completion:
- _objc_msgSend$enumerateAllSets:withOptions:setIdentifiers:descriptors:startAfterSet:usingBlock:
- _objc_msgSend$enumerateProvenanceRecordsForStateVector:withType:selectAtomsInState:skipOverAtomsInState:deviceMapping:error:usingBlock:
- _objc_msgSend$enumerateUnmodifiedLocalInstancesUsingBlock:
- _objc_msgSend$exceptionWithName:reason:userInfo:
- _objc_msgSend$expireRemoteDeviceUUID:
- _objc_msgSend$finishAndDetectDelta:updateRevisionToken:isFullSet:
- _objc_msgSend$finishUpdateWithRevisionToken:designateAsFullSet:
- _objc_msgSend$handle
- _objc_msgSend$hasUnmodifiedSourceItemIdHash:
- _objc_msgSend$incrementalErrorCode
- _objc_msgSend$initWithConnection:manager:itemType:encodedDescriptors:personaIdentifier:sourceVersion:sourceValidity:options:accessAssertion:
- _objc_msgSend$initWithQueue:process:connection:writeAccess:donateConnectionFactory:
- _objc_msgSend$initWithQueue:rapportManager:readAccess:donateServiceProvider:localDeviceUUID:
- _objc_msgSend$initWithRequestManager:
- _objc_msgSend$initWithRequestManager:xpcConnection:
- _objc_msgSend$initWithSet:readAccess:donateServiceProvider:mergeableDeltasFileURL:
- _objc_msgSend$initWithSet:request:setWriter:database:changeNotifier:completion:
- _objc_msgSend$initWithWriteAccess:changeNotifier:donationTimeout:
- _objc_msgSend$initWithWriteAccess:changeNotifier:timeout:
- _objc_msgSend$insertContent:contentHash:sequenceNumber:onDeviceRowId:
- _objc_msgSend$insertItemWithSourceItemIdHash:instanceHash:contentHash:metaContent:content:isDuplicate:
- _objc_msgSend$isAlive
- _objc_msgSend$isEqualToDonateRequest:
- _objc_msgSend$isXPC
- _objc_msgSend$modifiedRowCount
- _objc_msgSend$next
- _objc_msgSend$notifyChangeToSet:
- _objc_msgSend$numberWithUnsignedInt:
- _objc_msgSend$numberWithUnsignedLongLong:
- _objc_msgSend$registerRemoteDeviceSite:peerDeviceUUID:isRelayed:hasDeltas:returningRowId:
- _objc_msgSend$reject
- _objc_msgSend$rejectConnection
- _objc_msgSend$remoteCRDTSetDonationWithItemType:descriptors:serviceProvider:completion:
- _objc_msgSend$remoteUpdateFromDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:completion:
- _objc_msgSend$remoteUpdateFromDeviceUUID:withType:mergeableDelta:peerDeviceSite:relayedDeviceSites:
- _objc_msgSend$removeSourceItemIdentifier:
- _objc_msgSend$removeSourceItemIdentifier:completion:
- _objc_msgSend$requestAccessToResource:withMode:error:
- _objc_msgSend$selectAllDeviceRecords
- _objc_msgSend$selectProvenanceWithContentSequenceNumber:onDeviceRowId:outProvenanceRowId:
- _objc_msgSend$selectSourceItemIdHash:outLocalInstanceRowId:outProvenanceRowId:outInstanceHash:outContentHash:outContentSequenceNumber:isDuplicate:
- _objc_msgSend$setDidCommit:
- _objc_msgSend$setNext:
- _objc_msgSend$setRequest:
- _objc_msgSend$setWriterForSet:accessAssertion:
- _objc_msgSend$sharedInstance
- _objc_msgSend$sharedItemProvenanceUpdatedCount
- _objc_msgSend$stringByAppendingString:
- _objc_msgSend$submitDatabaseTransactionUsingBlock:
- _objc_msgSend$submitRequest:
- _objc_msgSend$terminateWithType:
- _objc_msgSend$timeout
- _objc_msgSend$tombstoneContentSequenceNumbersInRange:forDeviceRowId:
- _objc_msgSend$unmodifiedItemCount
- _objc_msgSend$updateContent:andMetaContent:localInstanceRowId:priorProvenanceRowId:contentHash:instanceHash:isDuplicate:
- _objc_msgSend$updateMetaContent:localInstanceRowId:provenanceRowId:priorInstanceHash:instanceHash:contentHash:contentSequenceNumber:isDuplicate:
- _objc_msgSend$updateRemoteDeviceUUID:options:mergeableDelta:peerDeviceSite:relayedDeviceSites:
- _objc_msgSend$updateType
- _objc_msgSend$updaterFactory
- _objc_msgSend$updaterForDonateRequest:toDatabase:
- _objc_msgSend$updaterForSet:withRequest:
- _objc_msgSend$updaterForSet:withRequest:setWriter:changeNotifier:timeout:
- _objc_msgSend$waitForCommit:
- _objc_msgSend$writeOnlyInstanceForSet:donateServiceProvider:
- _objc_retainAutoreleaseReturnValue
- _objc_setProperty_nonatomic_copy
- _os_signpost_enabled
- _os_signpost_id_generate
- _recursivelyWaitForTransactionProgress.cold.1
- _requestCount
- _sharedQueue.cold.1
- _sharedQueue.onceToken
- _sharedQueue.sharedQueue
- _topDonatorsClientConfig

```

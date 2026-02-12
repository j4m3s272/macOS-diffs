## EmailDaemon

> `/System/Library/PrivateFrameworks/EmailDaemon.framework/Versions/A/EmailDaemon`

```diff

-3864.300.41.1.7
-  __TEXT.__text: 0x2ab604
-  __TEXT.__auth_stubs: 0x24e0
-  __TEXT.__objc_methlist: 0x131bc
-  __TEXT.__const: 0x374c
-  __TEXT.__gcc_except_tab: 0x4f340
-  __TEXT.__cstring: 0x264aa
-  __TEXT.__oslogstring: 0x19fc4
+3864.400.21.0.0
+  __TEXT.__text: 0x2ac708
+  __TEXT.__auth_stubs: 0x2550
+  __TEXT.__objc_methlist: 0x131d4
+  __TEXT.__const: 0x375c
+  __TEXT.__gcc_except_tab: 0x4f3a0
+  __TEXT.__cstring: 0x265fa
+  __TEXT.__oslogstring: 0x1a034
   __TEXT.__dlopen_cstrs: 0x3bc
   __TEXT.__ustring: 0x22
   __TEXT.__constg_swiftt: 0xb28
-  __TEXT.__swift5_typeref: 0xe09
+  __TEXT.__swift5_typeref: 0xe41
   __TEXT.__swift5_builtin: 0xa0
   __TEXT.__swift5_reflstr: 0xcef
   __TEXT.__swift5_fieldmd: 0x10c0
   __TEXT.__swift5_assocty: 0x138
   __TEXT.__swift5_proto: 0x250
   __TEXT.__swift5_types: 0x138
-  __TEXT.__swift5_capture: 0x424
+  __TEXT.__swift5_capture: 0x460
   __TEXT.__swift_as_entry: 0x18
   __TEXT.__swift_as_ret: 0x1c
   __TEXT.__swift5_mpenum: 0x10
-  __TEXT.__unwind_info: 0x109d0
+  __TEXT.__unwind_info: 0x10a08
   __TEXT.__eh_frame: 0xd60
-  __TEXT.__objc_classname: 0x2c42
-  __TEXT.__objc_methname: 0x37ae7
+  __TEXT.__objc_classname: 0x2c68
+  __TEXT.__objc_methname: 0x37af8
   __TEXT.__objc_methtype: 0x795a
   __TEXT.__objc_stubs: 0x25040
-  __DATA_CONST.__got: 0x1b78
+  __DATA_CONST.__got: 0x1ba8
   __DATA_CONST.__const: 0x1ad8
-  __DATA_CONST.__objc_classlist: 0x940
+  __DATA_CONST.__objc_classlist: 0x948
   __DATA_CONST.__objc_catlist: 0x50
   __DATA_CONST.__objc_protolist: 0x3f8
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_protorefs: 0xe8
   __DATA_CONST.__objc_superrefs: 0x5f8
   __DATA_CONST.__objc_arraydata: 0x590
-  __AUTH_CONST.__auth_got: 0x1280
-  __AUTH_CONST.__auth_ptr: 0x3b0
-  __AUTH_CONST.__const: 0xe328
-  __AUTH_CONST.__cfstring: 0xfd60
-  __AUTH_CONST.__objc_const: 0x219b0
+  __AUTH_CONST.__auth_got: 0x12b8
+  __AUTH_CONST.__auth_ptr: 0x3c0
+  __AUTH_CONST.__const: 0xe418
+  __AUTH_CONST.__cfstring: 0xfda0
+  __AUTH_CONST.__objc_const: 0x21ac0
   __AUTH_CONST.__objc_intobj: 0x8d0
   __AUTH_CONST.__objc_arrayobj: 0x258
   __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH_CONST.__objc_doubleobj: 0x40
-  __AUTH.__objc_data: 0xfb0
+  __AUTH.__objc_data: 0x1000
   __AUTH.__data: 0x528
   __DATA.__objc_ivar: 0x1490
-  __DATA.__data: 0x3788
+  __DATA.__data: 0x37b8
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0x43d0
   __DATA.__common: 0x38
   __DATA_DIRTY.__objc_data: 0x5010
-  __DATA_DIRTY.__data: 0xc08
+  __DATA_DIRTY.__data: 0xc28
   __DATA_DIRTY.__bss: 0x1620
   __DATA_DIRTY.__common: 0x40
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 3FB2F5CF-418E-3E16-B89A-461AF238AAB2
-  Functions: 10789
-  Symbols:   25813
+  UUID: 77D1B008-D945-38F2-A91C-1DF7EA7CF4D3
+  Functions: 10808
+  Symbols:   25834
   CStrings:  0
 
Symbols:
+ +[EDAddMessagesIsUrgentIndexUpgradeStep runWithConnection:error:]
+ _OBJC_CLASS_$_EDAddMessagesIsUrgentIndexUpgradeStep
+ _OBJC_CLASS_$_OS_dispatch_queue
+ _OBJC_METACLASS_$_EDAddMessagesIsUrgentIndexUpgradeStep
+ __103-[EDMessagePersistence _predicatesSeparatedByMailboxOrAccountForAndPredicate:containsMailboxPredicate:]_block_invoke.538
+ __115-[EDMessagePersistence _iteratePersistedMessagesMatchingQuery:limit:cancelationToken:requireProtectedData:handler:]_block_invoke.510
+ __45-[EDBIMIManager _downloadAndVerifyIndicators]_block_invoke.110
+ __45-[EDBIMIManager _downloadAndVerifyIndicators]_block_invoke.114
+ __46-[EDBIMIManager _verifyIndicator:failingOpen:]_block_invoke.137
+ __46-[EDMessagePersistence setGeneratedSummaries:]_block_invoke.811
+ __46-[EDMessagePersistence setGeneratedSummaries:]_block_invoke_2.815
+ __67-[EDMessagePersistence _checkCachedMetadataRowLimitWithConnection:]_block_invoke.672
+ __67-[EDMessagePersistence _checkCachedMetadataRowLimitWithConnection:]_block_invoke.679
+ __69-[EDMessagePersistence messageObjectIDsForSearchableItemIdentifiers:]_block_invoke.826
+ __70-[EDMessagePersistence _setCachedMetadataJSON:forKey:globalMessageID:]_block_invoke.661
+ __75-[EDMessagePersistence messagesForMessageObjectIDs:missedMessageObjectIDs:]_block_invoke.602
+ __75-[EDMessagePersistence messagesForMessageObjectIDs:missedMessageObjectIDs:]_block_invoke.610
+ __75-[EDMessagePersistence messagesForMessageObjectIDs:missedMessageObjectIDs:]_block_invoke.616
+ __75-[EDMessagePersistence persistedMessagesForObjectIDs:requireProtectedData:]_block_invoke.566
+ __76-[EDMessagePersistence messageObjectIDCriterionExpressionForPredicateValue:]_block_invoke.451
+ __82-[EDMessagePersistence persistedMessagesMatchingQuery:limit:requireProtectedData:]_block_invoke.506
+ __85-[EDMessagePersistence _iterateMessagesMatchingQuery:limit:cancelationToken:handler:]_block_invoke.472
+ __89-[EDMessagePersistence updateDisplayDateForPersistedMessages:displayDate:changeIsRemote:]_block_invoke.794
+ __OBJC_$_CLASS_METHODS_EDAddMessagesIsUrgentIndexUpgradeStep
+ __OBJC_$_PROP_LIST_EDAddMessagesIsUrgentIndexUpgradeStep
+ __OBJC_CLASS_PROTOCOLS_$_EDAddMessagesIsUrgentIndexUpgradeStep
+ __OBJC_CLASS_RO_$_EDAddMessagesIsUrgentIndexUpgradeStep
+ __OBJC_METACLASS_RO_$_EDAddMessagesIsUrgentIndexUpgradeStep
+ __block_literal_global.113
+ __block_literal_global.533
+ __block_literal_global.569
+ __block_literal_global.577
+ __block_literal_global.597
+ __block_literal_global.599
+ __block_literal_global.613
+ __block_literal_global.622
+ __block_literal_global.657
+ __block_literal_global.663
+ __block_literal_global.681
+ __block_literal_global.732
+ __block_literal_global.762
+ __block_literal_global.764
+ __block_literal_global.772
+ __block_literal_global.774
+ __block_literal_global.787
+ __block_literal_global.793
+ __block_literal_global.797
+ __block_literal_global.810
+ __block_literal_global.814
+ __block_literal_global.823
+ _objc_msgSend$operationQueueSchedulerWithMaxConcurrentOperationCount:qualityOfService:
+ _symbolic Say_____G 8Dispatch0A13WorkItemFlagsV
+ _symbolic Say_____G So17OS_dispatch_queueC8DispatchE10AttributesV
+ _symbolic So29EDIMAPTimeToDownloadAnalyticsC
+ block_copy_helper.15
+ block_copy_helper.21
+ block_copy_helper.28
+ block_copy_helper.38
+ block_copy_helper.44
+ block_copy_helper.51
+ block_copy_helper.6
+ block_descriptor.17
+ block_descriptor.23
+ block_descriptor.30
+ block_descriptor.40
+ block_descriptor.46
+ block_descriptor.53
+ block_descriptor.8
+ block_destroy_helper.16
+ block_destroy_helper.22
+ block_destroy_helper.29
+ block_destroy_helper.39
+ block_destroy_helper.45
+ block_destroy_helper.52
+ block_destroy_helper.7
- -[EDCachingMailboxPredictor predictMailboxIDsForMessages:limit:].cold.1
- -[EDCachingMailboxPredictor predictMailboxIDsForMessages:limit:].cold.2
- __103-[EDMessagePersistence _predicatesSeparatedByMailboxOrAccountForAndPredicate:containsMailboxPredicate:]_block_invoke.535
- __115-[EDMessagePersistence _iteratePersistedMessagesMatchingQuery:limit:cancelationToken:requireProtectedData:handler:]_block_invoke.507
- __45-[EDBIMIManager _downloadAndVerifyIndicators]_block_invoke.109
- __45-[EDBIMIManager _downloadAndVerifyIndicators]_block_invoke.113
- __46-[EDBIMIManager _verifyIndicator:failingOpen:]_block_invoke.136
- __46-[EDMessagePersistence setGeneratedSummaries:]_block_invoke.808
- __46-[EDMessagePersistence setGeneratedSummaries:]_block_invoke_2.812
- __67-[EDMessagePersistence _checkCachedMetadataRowLimitWithConnection:]_block_invoke.669
- __67-[EDMessagePersistence _checkCachedMetadataRowLimitWithConnection:]_block_invoke.676
- __69-[EDMessagePersistence messageObjectIDsForSearchableItemIdentifiers:]_block_invoke.823
- __70-[EDMessagePersistence _setCachedMetadataJSON:forKey:globalMessageID:]_block_invoke.658
- __75-[EDMessagePersistence messagesForMessageObjectIDs:missedMessageObjectIDs:]_block_invoke.599
- __75-[EDMessagePersistence messagesForMessageObjectIDs:missedMessageObjectIDs:]_block_invoke.607
- __75-[EDMessagePersistence messagesForMessageObjectIDs:missedMessageObjectIDs:]_block_invoke.613
- __75-[EDMessagePersistence persistedMessagesForObjectIDs:requireProtectedData:]_block_invoke.563
- __76-[EDMessagePersistence messageObjectIDCriterionExpressionForPredicateValue:]_block_invoke.448
- __82-[EDMessagePersistence persistedMessagesMatchingQuery:limit:requireProtectedData:]_block_invoke.503
- __85-[EDMessagePersistence _iterateMessagesMatchingQuery:limit:cancelationToken:handler:]_block_invoke.469
- __89-[EDMessagePersistence updateDisplayDateForPersistedMessages:displayDate:changeIsRemote:]_block_invoke.791
- __block_literal_global.451
- __block_literal_global.527
- __block_literal_global.566
- __block_literal_global.574
- __block_literal_global.594
- __block_literal_global.596
- __block_literal_global.610
- __block_literal_global.616
- __block_literal_global.654
- __block_literal_global.660
- __block_literal_global.678
- __block_literal_global.729
- __block_literal_global.759
- __block_literal_global.761
- __block_literal_global.769
- __block_literal_global.771
- __block_literal_global.781
- __block_literal_global.790
- __block_literal_global.794
- __block_literal_global.804
- __block_literal_global.811
- __block_literal_global.820
- _objc_msgSend$operationQueueSchedulerWithMaxConcurrentOperationCount:
- block_copy_helper.33
- block_copy_helper.9
- block_descriptor.11
- block_descriptor.35
- block_destroy_helper.10
- block_destroy_helper.34

```

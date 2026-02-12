## CoreTelephony

> `/System/Library/Frameworks/CoreTelephony.framework/Versions/A/CoreTelephony`

```diff

-13091.0.0.0.0
-  __TEXT.__text: 0x142c0c
-  __TEXT.__auth_stubs: 0x14c0
-  __TEXT.__objc_methlist: 0x13804
-  __TEXT.__cstring: 0x19301
-  __TEXT.__const: 0xf78
-  __TEXT.__gcc_except_tab: 0x14b2c
-  __TEXT.__oslogstring: 0x33b0
+13114.0.0.0.0
+  __TEXT.__text: 0x149ac8
+  __TEXT.__auth_stubs: 0x1540
+  __TEXT.__objc_methlist: 0x13854
+  __TEXT.__cstring: 0x193d6
+  __TEXT.__const: 0xf8a
+  __TEXT.__gcc_except_tab: 0x15eec
+  __TEXT.__oslogstring: 0x3491
   __TEXT.__swift5_typeref: 0x17
   __TEXT.__unwind_info: 0x9488
   __TEXT.__objc_classname: 0x3ef1
-  __TEXT.__objc_methname: 0x1abba
+  __TEXT.__objc_methname: 0x1acf1
   __TEXT.__objc_methtype: 0x65f2
-  __TEXT.__objc_stubs: 0x10dc0
+  __TEXT.__objc_stubs: 0x10e80
   __DATA_CONST.__got: 0x828
-  __DATA_CONST.__const: 0x4928
+  __DATA_CONST.__const: 0x4958
   __DATA_CONST.__objc_classlist: 0xe88
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x218
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5cb0
+  __DATA_CONST.__objc_selrefs: 0x5ce0
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0xeb8
   __DATA_CONST.__objc_arraydata: 0x20
-  __AUTH_CONST.__auth_got: 0xa78
+  __AUTH_CONST.__auth_got: 0xab8
   __AUTH_CONST.__auth_ptr: 0x28
-  __AUTH_CONST.__const: 0x3208
-  __AUTH_CONST.__cfstring: 0x17a00
-  __AUTH_CONST.__objc_const: 0x21880
+  __AUTH_CONST.__const: 0x3258
+  __AUTH_CONST.__cfstring: 0x17a80
+  __AUTH_CONST.__objc_const: 0x218e0
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_intobj: 0x18
-  __AUTH.__objc_data: 0x7080
-  __DATA.__objc_ivar: 0xe04
+  __AUTH.__objc_data: 0x6fe0
+  __DATA.__objc_ivar: 0xe0c
   __DATA.__data: 0x1ce0
-  __DATA.__bss: 0x159
+  __DATA.__bss: 0x169
   __DATA.__common: 0x10
-  __DATA_DIRTY.__objc_data: 0x20d0
+  __DATA_DIRTY.__objc_data: 0x2170
   __DATA_DIRTY.__data: 0x90
   __DATA_DIRTY.__bss: 0x12f0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
-  UUID: E468FD69-D645-3691-9E89-24B023CDE7A1
-  Functions: 8407
-  Symbols:   20494
+  UUID: B93E0C47-EBCF-3B94-AEBE-87DEB30B06EC
+  Functions: 8419
+  Symbols:   20528
   CStrings:  0
 
Symbols:
+ -[CTDataConnectionAgentData initAgentDataFromCellularInternetPath]
+ -[CTLazuliFileCryptoMaterial isEqualToCTLazuliFileCryptoMaterial:]
+ -[CTLazuliFileCryptoMaterial originalFileSizeInBytes]
+ -[CTLazuliFileCryptoMaterial setOriginalFileSizeInBytes:]
+ -[CTLazuliSecurity initWithReflection:]
+ -[CTLazuliSecurity isEqualToCTLazuliSecurity:]
+ -[CTLazuliSystemConfiguration networkAttributionBundleID]
+ -[CTLazuliSystemConfiguration setNetworkAttributionBundleID:]
+ CTLogCellMonitor.cold.1
+ CTLogCellMonitor.logger
+ CTLogCellMonitor.once
+ GCC_except_table315
+ GCC_except_table363
+ GCC_except_table366
+ GCC_except_table385
+ GCC_except_table412
+ GCC_except_table413
+ GCC_except_table442
+ GCC_except_table443
+ GCC_except_table456
+ GCC_except_table457
+ GCC_except_table458
+ GCC_except_table473
+ GCC_except_table475
+ GCC_except_table485
+ GCC_except_table486
+ GCC_except_table487
+ GCC_except_table498
+ GCC_except_table499
+ GCC_except_table500
+ GCC_except_table508
+ GCC_except_table509
+ GCC_except_table510
+ GCC_except_table518
+ GCC_except_table519
+ GCC_except_table520
+ GCC_except_table557
+ GCC_except_table558
+ GCC_except_table559
+ GCC_except_table560
+ GCC_except_table561
+ GCC_except_table570
+ GCC_except_table571
+ GCC_except_table572
+ GCC_except_table573
+ GCC_except_table574
+ GCC_except_table587
+ GCC_except_table588
+ GCC_except_table590
+ GCC_except_table598
+ GCC_except_table599
+ GCC_except_table600
+ GCC_except_table601
+ GCC_except_table602
+ GCC_except_table615
+ GCC_except_table616
+ GCC_except_table617
+ GCC_except_table618
+ GCC_except_table619
+ GCC_except_table638
+ GCC_except_table639
+ GCC_except_table640
+ GCC_except_table648
+ GCC_except_table649
+ GCC_except_table650
+ GCC_except_table651
+ GCC_except_table652
+ GCC_except_table660
+ GCC_except_table661
+ GCC_except_table662
+ GCC_except_table663
+ GCC_except_table664
+ GCC_except_table673
+ GCC_except_table674
+ GCC_except_table675
+ GCC_except_table676
+ GCC_except_table677
+ GCC_except_table686
+ GCC_except_table687
+ GCC_except_table688
+ GCC_except_table689
+ GCC_except_table690
+ GCC_except_table711
+ GCC_except_table715
+ GCC_except_table761
+ GCC_except_table763
+ GCC_except_table767
+ GCC_except_table772
+ GCC_except_table777
+ GCC_except_table784
+ GCC_except_table786
+ GCC_except_table788
+ GCC_except_table802
+ GCC_except_table804
+ GCC_except_table806
+ GCC_except_table814
+ GCC_except_table816
+ GCC_except_table819
+ GCC_except_table820
+ GCC_except_table824
+ GCC_except_table829
+ GCC_except_table830
+ GCC_except_table834
+ OBJC_IVAR_$_CTLazuliFileCryptoMaterial._originalFileSizeInBytes
+ OBJC_IVAR_$_CTLazuliSystemConfiguration._networkAttributionBundleID
+ _CTLogCellMonitor
+ _ZNK13CTServerState21sendNotification_syncE7CTEventPK10__CFStringPK14__CFDictionary.cold.4
+ _ZZN8dispatch5asyncIZ41-[CoreTelephonyClientMux removeDelegate:]E3$_2EEvP16dispatch_queue_sNSt3__110unique_ptrIT_NS4_14default_deleteIS6_EEEEENUlPvE_8__invokeESA_.cold.1
+ __CTServerConnectionCopyFaceTimeSatelliteUsagePolicy
+ __Z34encode_CTLazuliFileCryptoAlgorithmRKN6Lazuli23CryptoMaterialAlgorithmE
+ __ZNSt3__110unique_ptrIZ33-[CoreTelephonyClientMux dealloc]E3$_0NS_14default_deleteIS1_EEED1B8nn200100Ev
+ __ZNSt3__110unique_ptrIZ41-[CoreTelephonyClientMux removeDelegate:]E3$_2NS_14default_deleteIS1_EEED1B8nn200100Ev
+ __ZNSt3__110unique_ptrIZ44-[CoreTelephonyClientMux addDelegate:queue:]E3$_1NS_14default_deleteIS1_EEED1B8nn200100Ev
+ __ZNSt3__110unique_ptrIZ50-[CoreTelephonyClientMux sink:handleNotification:]E3$_3NS_14default_deleteIS1_EEED1B8nn200100Ev
+ __ZNSt3__110unique_ptrIZ70-[CoreTelephonyClientMux _sendConnectionInterruptedNotification_sync:]E3$_6NS_14default_deleteIS1_EEED1B8nn200100Ev
+ __ZZ45-[CoreTelephonyClientMux _getAssertionTypeId]EN3$_88__invokeEPv
+ __ZZN8dispatch5asyncIZ33-[CoreTelephonyClientMux dealloc]E3$_0EEvP16dispatch_queue_sNSt3__110unique_ptrIT_NS4_14default_deleteIS6_EEEEENUlPvE_8__invokeESA_
+ __ZZN8dispatch5asyncIZ41-[CoreTelephonyClientMux removeDelegate:]E3$_2EEvP16dispatch_queue_sNSt3__110unique_ptrIT_NS4_14default_deleteIS6_EEEEENUlPvE_8__invokeESA_
+ __ZZN8dispatch5asyncIZ44-[CoreTelephonyClientMux addDelegate:queue:]E3$_1EEvP16dispatch_queue_sNSt3__110unique_ptrIT_NS4_14default_deleteIS6_EEEEENUlPvE_8__invokeESA_
+ __ZZN8dispatch5asyncIZ50-[CoreTelephonyClientMux sink:handleNotification:]E3$_3EEvP16dispatch_queue_sNSt3__110unique_ptrIT_NS4_14default_deleteIS6_EEEEENUlPvE_8__invokeESA_
+ __ZZN8dispatch5asyncIZ70-[CoreTelephonyClientMux _sendConnectionInterruptedNotification_sync:]E3$_6EEvP16dispatch_queue_sNSt3__110unique_ptrIT_NS4_14default_deleteIS6_EEEEENUlPvE_8__invokeESA_
+ __ZZZ45-[CoreTelephonyClientMux _getAssertionTypeId]ENK3$_8clEPvE27kCTAssertionConnectionClass
+ ___CTLogCellMonitor_block_invoke
+ ___ZZ41-[CoreTelephonyClientMux removeDelegate:]ENK3$_2clEv_block_invoke.cold.1
+ ___ZZ44-[CoreTelephonyClientMux addDelegate:queue:]ENK3$_1clEv_block_invoke.cold.1
+ ___ZZ59-[CoreTelephonyClientMux synchronousProxyWithErrorHandler:]ENK3$_5clEv_block_invoke.cold.1
+ ____CTServerConnectionCopyFaceTimeSatelliteUsagePolicy_block_invoke
+ ____ZN8dispatch9sync_implIZ54-[CoreTelephonyClientMux proxyWithQueue:errorHandler:]E3$_4EEvP16dispatch_queue_sOT_NSt3__117integral_constantIbLb1EEE_block_invoke
+ ____ZN8dispatch9sync_implIZ59-[CoreTelephonyClientMux synchronousProxyWithErrorHandler:]E3$_5EEvP16dispatch_queue_sOT_NSt3__117integral_constantIbLb1EEE_block_invoke
+ ____ZN8dispatch9sync_implIZ69-[CoreTelephonyClientMux removeAssertionForInvalidationNotification:]E3$_7EEvP16dispatch_queue_sOT_NSt3__117integral_constantIbLb1EEE_block_invoke
+ ____ZN8dispatch9sync_implIZ90-[CoreTelephonyClientMux registerBlockForInvalidationNotification:callbackQueue:callback:]E3$_9EEvP16dispatch_queue_sOT_NSt3__117integral_constantIbLb1EEE_block_invoke
+ ____ZZ41-[CoreTelephonyClientMux removeDelegate:]ENK3$_2clEv_block_invoke
+ ____ZZ44-[CoreTelephonyClientMux addDelegate:queue:]ENK3$_1clEv_block_invoke
+ ____ZZ59-[CoreTelephonyClientMux synchronousProxyWithErrorHandler:]ENK3$_5clEv_block_invoke
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_descriptor_tmp.62
+ __block_literal_global.64
+ _kCTSatelliteDataUsagePolicy
+ _nw_parameters_create
+ _nw_parameters_set_required_netagent_classes
+ _nw_path_create_evaluator_for_endpoint
+ _nw_path_evaluator_cancel
+ _nw_path_evaluator_copy_path
+ _nw_path_evaluator_start
+ _objc_msgSend$initAgentDataFromInternetPath:
+ _objc_msgSend$isEqualToCTLazuliFileCryptoMaterial:
+ _objc_msgSend$isEqualToCTLazuliSecurity:
+ _objc_msgSend$mutableCopy
+ _objc_msgSend$networkAttributionBundleID
+ _objc_msgSend$originalFileSizeInBytes
+ _objc_msgSend$setNetworkAttributionBundleID:
+ _objc_msgSend$setOriginalFileSizeInBytes:
+ _xpc_array_create
+ _xpc_array_set_string
- -[CTLazuliFileCryptoMaterial isEqualToFileCryptoMaterial:]
- -[CTLazuliSecurity isEqualToSecurityContext:]
- GCC_except_table316
- GCC_except_table349
- GCC_except_table364
- GCC_except_table393
- GCC_except_table405
- GCC_except_table406
- GCC_except_table407
- GCC_except_table434
- GCC_except_table435
- GCC_except_table436
- GCC_except_table450
- GCC_except_table451
- GCC_except_table466
- GCC_except_table467
- GCC_except_table468
- GCC_except_table478
- GCC_except_table480
- GCC_except_table491
- GCC_except_table492
- GCC_except_table493
- GCC_except_table501
- GCC_except_table502
- GCC_except_table503
- GCC_except_table511
- GCC_except_table512
- GCC_except_table513
- GCC_except_table550
- GCC_except_table551
- GCC_except_table552
- GCC_except_table553
- GCC_except_table554
- GCC_except_table563
- GCC_except_table564
- GCC_except_table565
- GCC_except_table566
- GCC_except_table567
- GCC_except_table580
- GCC_except_table581
- GCC_except_table582
- GCC_except_table583
- GCC_except_table592
- GCC_except_table593
- GCC_except_table594
- GCC_except_table595
- GCC_except_table608
- GCC_except_table609
- GCC_except_table610
- GCC_except_table611
- GCC_except_table612
- GCC_except_table631
- GCC_except_table632
- GCC_except_table633
- GCC_except_table634
- GCC_except_table635
- GCC_except_table643
- GCC_except_table644
- GCC_except_table645
- GCC_except_table653
- GCC_except_table654
- GCC_except_table655
- GCC_except_table656
- GCC_except_table657
- GCC_except_table666
- GCC_except_table667
- GCC_except_table668
- GCC_except_table669
- GCC_except_table670
- GCC_except_table679
- GCC_except_table680
- GCC_except_table681
- GCC_except_table682
- GCC_except_table683
- GCC_except_table706
- GCC_except_table710
- GCC_except_table756
- GCC_except_table758
- GCC_except_table762
- GCC_except_table765
- GCC_except_table766
- GCC_except_table778
- GCC_except_table780
- GCC_except_table782
- GCC_except_table794
- GCC_except_table795
- GCC_except_table797
- GCC_except_table798
- GCC_except_table799
- GCC_except_table800
- GCC_except_table809
- GCC_except_table810
- GCC_except_table813
- GCC_except_table823
- GCC_except_table827
- _ZZN8dispatch5asyncIZ41-[CoreTelephonyClientMux removeDelegate:]E3$_1EEvP16dispatch_queue_sNSt3__110unique_ptrIT_NS4_14default_deleteIS6_EEEEENUlPvE_8__invokeESA_.cold.1
- __Z21CTThrowingCastIfClassI24CTLazuliGroupChatSubjectEPT_P11objc_object
- __Z34encode_CTLazuliFileCryptoAlgorithmN6Lazuli23CryptoMaterialAlgorithmE
- __ZN6Lazuli11MessageTextD1Ev
- __ZN6Lazuli22MessageGeoLocationPushD1Ev
- __ZNSt3__110unique_ptrIZ41-[CoreTelephonyClientMux removeDelegate:]E3$_1NS_14default_deleteIS1_EEED1B8nn200100Ev
- __ZNSt3__110unique_ptrIZ44-[CoreTelephonyClientMux addDelegate:queue:]E3$_0NS_14default_deleteIS1_EEED1B8nn200100Ev
- __ZNSt3__110unique_ptrIZ50-[CoreTelephonyClientMux sink:handleNotification:]E3$_2NS_14default_deleteIS1_EEED1B8nn200100Ev
- __ZNSt3__110unique_ptrIZ70-[CoreTelephonyClientMux _sendConnectionInterruptedNotification_sync:]E3$_5NS_14default_deleteIS1_EEED1B8nn200100Ev
- __ZZ45-[CoreTelephonyClientMux _getAssertionTypeId]EN3$_78__invokeEPv
- __ZZN8dispatch5asyncIZ41-[CoreTelephonyClientMux removeDelegate:]E3$_1EEvP16dispatch_queue_sNSt3__110unique_ptrIT_NS4_14default_deleteIS6_EEEEENUlPvE_8__invokeESA_
- __ZZN8dispatch5asyncIZ44-[CoreTelephonyClientMux addDelegate:queue:]E3$_0EEvP16dispatch_queue_sNSt3__110unique_ptrIT_NS4_14default_deleteIS6_EEEEENUlPvE_8__invokeESA_
- __ZZN8dispatch5asyncIZ50-[CoreTelephonyClientMux sink:handleNotification:]E3$_2EEvP16dispatch_queue_sNSt3__110unique_ptrIT_NS4_14default_deleteIS6_EEEEENUlPvE_8__invokeESA_
- __ZZN8dispatch5asyncIZ70-[CoreTelephonyClientMux _sendConnectionInterruptedNotification_sync:]E3$_5EEvP16dispatch_queue_sNSt3__110unique_ptrIT_NS4_14default_deleteIS6_EEEEENUlPvE_8__invokeESA_
- __ZZZ45-[CoreTelephonyClientMux _getAssertionTypeId]ENK3$_7clEPvE27kCTAssertionConnectionClass
- ___ZZ41-[CoreTelephonyClientMux removeDelegate:]ENK3$_1clEv_block_invoke.cold.1
- ___ZZ44-[CoreTelephonyClientMux addDelegate:queue:]ENK3$_0clEv_block_invoke.cold.1
- ___ZZ59-[CoreTelephonyClientMux synchronousProxyWithErrorHandler:]ENK3$_4clEv_block_invoke.cold.1
- ____ZN8dispatch9sync_implIZ54-[CoreTelephonyClientMux proxyWithQueue:errorHandler:]E3$_3EEvP16dispatch_queue_sOT_NSt3__117integral_constantIbLb1EEE_block_invoke
- ____ZN8dispatch9sync_implIZ59-[CoreTelephonyClientMux synchronousProxyWithErrorHandler:]E3$_4EEvP16dispatch_queue_sOT_NSt3__117integral_constantIbLb1EEE_block_invoke
- ____ZN8dispatch9sync_implIZ69-[CoreTelephonyClientMux removeAssertionForInvalidationNotification:]E3$_6EEvP16dispatch_queue_sOT_NSt3__117integral_constantIbLb1EEE_block_invoke
- ____ZN8dispatch9sync_implIZ90-[CoreTelephonyClientMux registerBlockForInvalidationNotification:callbackQueue:callback:]E3$_8EEvP16dispatch_queue_sOT_NSt3__117integral_constantIbLb1EEE_block_invoke
- ____ZZ41-[CoreTelephonyClientMux removeDelegate:]ENK3$_1clEv_block_invoke
- ____ZZ44-[CoreTelephonyClientMux addDelegate:queue:]ENK3$_0clEv_block_invoke
- ____ZZ59-[CoreTelephonyClientMux synchronousProxyWithErrorHandler:]ENK3$_4clEv_block_invoke
- ___swift_instantiateConcreteTypeFromMangledName
- _objc_msgSend$isEqualToFileCryptoMaterial:
- _objc_msgSend$isEqualToSecurityContext:

```

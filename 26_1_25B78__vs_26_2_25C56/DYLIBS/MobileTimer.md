## MobileTimer

> `/System/Library/PrivateFrameworks/MobileTimer.framework/Versions/A/MobileTimer`

```diff

-2303.1.8.0.0
-  __TEXT.__text: 0xd3cac
-  __TEXT.__auth_stubs: 0x1520
-  __TEXT.__objc_methlist: 0x9d9c
-  __TEXT.__const: 0x12a0
-  __TEXT.__oslogstring: 0xa803
-  __TEXT.__cstring: 0x79b6
+2303.2.4.0.0
+  __TEXT.__text: 0xd7a50
+  __TEXT.__auth_stubs: 0x1610
+  __TEXT.__objc_methlist: 0x9f0c
+  __TEXT.__const: 0x14a0
+  __TEXT.__oslogstring: 0xa813
+  __TEXT.__cstring: 0x7b66
   __TEXT.__gcc_except_tab: 0xcb8
-  __TEXT.__dlopen_cstrs: 0x26f
+  __TEXT.__dlopen_cstrs: 0x219
   __TEXT.__ustring: 0x1a
-  __TEXT.__swift5_typeref: 0x828
-  __TEXT.__swift5_reflstr: 0x2ad
-  __TEXT.__swift5_assocty: 0xd8
-  __TEXT.__constg_swiftt: 0x508
-  __TEXT.__swift5_fieldmd: 0x334
-  __TEXT.__swift5_proto: 0x68
-  __TEXT.__swift5_types: 0x64
-  __TEXT.__swift5_capture: 0xc5c
-  __TEXT.__swift5_builtin: 0x28
-  __TEXT.__swift_as_entry: 0xb4
-  __TEXT.__swift_as_ret: 0xb8
-  __TEXT.__unwind_info: 0x34b8
-  __TEXT.__eh_frame: 0x2350
+  __TEXT.__swift5_typeref: 0x94a
+  __TEXT.__swift5_reflstr: 0x31d
+  __TEXT.__swift5_assocty: 0x108
+  __TEXT.__constg_swiftt: 0x5d0
+  __TEXT.__swift5_fieldmd: 0x3b8
+  __TEXT.__swift5_proto: 0x78
+  __TEXT.__swift5_types: 0x74
+  __TEXT.__swift5_capture: 0xd90
+  __TEXT.__swift5_builtin: 0x3c
+  __TEXT.__swift_as_entry: 0xd4
+  __TEXT.__swift_as_ret: 0xd4
+  __TEXT.__unwind_info: 0x3620
+  __TEXT.__eh_frame: 0x2590
   __TEXT.__objc_classname: 0x1111
-  __TEXT.__objc_methname: 0x11e36
-  __TEXT.__objc_methtype: 0x2f2e
-  __TEXT.__objc_stubs: 0xd380
-  __DATA_CONST.__got: 0x950
-  __DATA_CONST.__const: 0x1700
-  __DATA_CONST.__objc_classlist: 0x500
+  __TEXT.__objc_methname: 0x12087
+  __TEXT.__objc_methtype: 0x2f92
+  __TEXT.__objc_stubs: 0xd480
+  __DATA_CONST.__got: 0x980
+  __DATA_CONST.__const: 0x16f8
+  __DATA_CONST.__objc_classlist: 0x518
   __DATA_CONST.__objc_catlist: 0x88
   __DATA_CONST.__objc_protolist: 0x240
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x49e0
+  __DATA_CONST.__objc_selrefs: 0x4a78
   __DATA_CONST.__objc_protorefs: 0x80
   __DATA_CONST.__objc_superrefs: 0x318
   __DATA_CONST.__objc_arraydata: 0x10
-  __AUTH_CONST.__auth_got: 0xaa0
-  __AUTH_CONST.__auth_ptr: 0x270
-  __AUTH_CONST.__const: 0x55a0
-  __AUTH_CONST.__cfstring: 0x5c60
-  __AUTH_CONST.__objc_const: 0x1b540
+  __AUTH_CONST.__auth_got: 0xb18
+  __AUTH_CONST.__auth_ptr: 0x2a8
+  __AUTH_CONST.__const: 0x5920
+  __AUTH_CONST.__cfstring: 0x5c40
+  __AUTH_CONST.__objc_const: 0x1b7c0
   __AUTH_CONST.__objc_intobj: 0x198
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_floatobj: 0x10
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0x1a78
-  __AUTH.__data: 0xa0
-  __DATA.__objc_ivar: 0x6b4
-  __DATA.__data: 0x1c90
+  __AUTH.__objc_data: 0x1c10
+  __AUTH.__data: 0x190
+  __DATA.__objc_ivar: 0x6b8
+  __DATA.__data: 0x1d00
   __DATA.__common: 0x50
-  __DATA.__bss: 0xfd0
+  __DATA.__bss: 0x11d0
   __DATA_DIRTY.__objc_data: 0x1c58
   __DATA_DIRTY.__data: 0x370
   __DATA_DIRTY.__bss: 0x258

   - /System/Library/Frameworks/_LocationEssentials.framework/Versions/A/_LocationEssentials
   - /System/Library/PrivateFrameworks/AggregateDictionary.framework/Versions/A/AggregateDictionary
   - /System/Library/PrivateFrameworks/AppSupport.framework/Versions/A/AppSupport
+  - /System/Library/PrivateFrameworks/AsyncAlgorithmsInternal.framework/Versions/A/AsyncAlgorithmsInternal
   - /System/Library/PrivateFrameworks/BaseBoard.framework/Versions/A/BaseBoard
   - /System/Library/PrivateFrameworks/BiomeStreams.framework/Versions/A/BiomeStreams
   - /System/Library/PrivateFrameworks/BoardServices.framework/Versions/A/BoardServices

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 53079252-6535-36A8-9038-7B006CA613B6
-  Functions: 5061
-  Symbols:   9648
+  UUID: D0A4E2A7-C430-32C3-9222-8BB393A9DFA3
+  Functions: 5182
+  Symbols:   9719
   CStrings:  0
 
Symbols:
+ +[MTUtilities hasBeenUnlockedSinceBoot]
+ +[MTUtilities hasBeenUnlockedSinceBoot].cold.1
+ +[MTUtilities hasBeenUnlockedSinceBoot].cold.2
+ -[MTStopwatchManager eventCore]
+ -[MTStopwatchManager registerDeleteEventBlock:forObserver:]
+ -[MTStopwatchManager registerRefreshBlock:forObserver:]
+ -[MTStopwatchManager registerUpdateEventBlock:forObserver:]
+ -[MTStopwatchManager setEventCore:]
+ -[MTStopwatchManager unregisterObserver:]
+ -[MTStopwatchManagerExportedObject _didReceiveStopwatchServerReadyNotification:]
+ -[MTTimerDurationManager initWithPersistence:defaultsRestore:]
+ -[MTTimerStorage store_waitForPendingTasksWithCompletion:]
+ GCC_except_table94
+ MobileKeyBagLibrary.cold.1
+ OBJC_IVAR_$_MTStopwatchManager._eventCore
+ _MobileKeyBagLibrary
+ _OBJC_$_PROP_LIST_MTTimerStorage.373
+ _OBJC_CLASS_$_NSMapTable
+ _OBJC_CLASS_$__TtC11MobileTimer11ChannelCore
+ _OBJC_CLASS_$__TtC11MobileTimer12ChannelEvent
+ _OBJC_METACLASS_$__TtC11MobileTimer11ChannelCore
+ _OBJC_METACLASS_$__TtC11MobileTimer12ChannelEvent
+ __36-[MTStopwatchManager getStopwatches]_block_invoke.56
+ __52-[MTStopwatchManager didAddLap:forStopwatch:sender:]_block_invoke.63
+ __57-[MTStopwatchManager didClearAllLapsForStopwatch:sender:]_block_invoke.64
+ __CLASS_METHODS__TtC11MobileTimer12ChannelEvent
+ __DATA__TtC11MobileTimer11ChannelCore
+ __DATA__TtC11MobileTimer12ChannelEvent
+ __DATA__TtC11MobileTimerP33_11DD200D293CC9F5FDAB771F4826812915CallbackWrapper
+ __INSTANCE_METHODS__TtC11MobileTimer11ChannelCore
+ __INSTANCE_METHODS__TtC11MobileTimer12ChannelEvent
+ __IVARS__TtC11MobileTimer11ChannelCore
+ __IVARS__TtC11MobileTimer12ChannelEvent
+ __IVARS__TtC11MobileTimerP33_11DD200D293CC9F5FDAB771F4826812915CallbackWrapper
+ __METACLASS_DATA__TtC11MobileTimer11ChannelCore
+ __METACLASS_DATA__TtC11MobileTimer12ChannelEvent
+ __METACLASS_DATA__TtC11MobileTimerP33_11DD200D293CC9F5FDAB771F4826812915CallbackWrapper
+ __OBJC_$_CLASS_PROP_LIST_MTUtilities
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_MTStopwatchManagerProtocol
+ ___80-[MTStopwatchManagerExportedObject _didReceiveStopwatchServerReadyNotification:]_block_invoke
+ ___80-[MTStopwatchManagerExportedObject _didReceiveStopwatchServerReadyNotification:]_block_invoke_2
+ ___block_descriptor_73_e8_32s40s48s56s_e5_v8?0l
+ __block_literal_global.190
+ __block_literal_global.54
+ __swift_stdlib_reportUnimplementedInitializer
+ _associated conformance 11MobileTimer16ChannelEventNameOSHAASQ
+ _associated conformance 11MobileTimer16ChannelEventNameOs12CaseIterableAA8AllCasessADP_Sl
+ _objc_msgSend$eventCore
+ _objc_msgSend$initWithPersistence:defaultsRestore:
+ _objc_msgSend$name:
+ _objc_msgSend$refreshWithPayload:
+ _objc_msgSend$sendWithEvent:completionHandler:
+ _objc_msgSend$subscribeWithCallback:forObserver:eventName:
+ _objc_msgSend$unsubscribeWithObserver:
+ _objc_msgSend$waitForPendingTasksWithCompletion:
+ _swift_deletedMethodError
+ _symbolic $ss12CaseIterableP
+ _symbolic IeAgH_
+ _symbolic IeghH_
+ _symbolic Iegh_
+ _symbolic IeyB_
+ _symbolic IeyBh_
+ _symbolic SDyS2SGSg
+ _symbolic SDySSSo10NSMapTableCySo8NSObjectC_____GG 11MobileTimer15CallbackWrapper33_11DD200D293CC9F5FDAB771F48268129LLC
+ _symbolic Say_____G 11MobileTimer15CallbackWrapper33_11DD200D293CC9F5FDAB771F48268129LLC
+ _symbolic Say_____G 11MobileTimer16ChannelEventNameO
+ _symbolic Si
+ _symbolic So12NSDictionaryCSgIeyBy_
+ _symbolic _____ 11MobileTimer11ChannelCoreC
+ _symbolic _____ 11MobileTimer12ChannelEventC
+ _symbolic _____ 11MobileTimer15CallbackWrapper33_11DD200D293CC9F5FDAB771F48268129LLC
+ _symbolic _____ 11MobileTimer16ChannelEventNameO
+ _symbolic _____SgXw 11MobileTimer11ChannelCoreC
+ _symbolic _____SgXwz_Xx 11MobileTimer11ChannelCoreC
+ _symbolic _____ySSSo10NSMapTableCG s18_DictionaryStorageC
+ _symbolic _____y_____G 23AsyncAlgorithmsInternal0A7ChannelC 11MobileTimer0D5EventC
+ _symbolic _____y______G 23AsyncAlgorithmsInternal0A7ChannelC8IteratorV 11MobileTimer0D5EventC
+ _symbolic ySDyS2SGSgXB
+ block_copy_helper.20
+ block_copy_helper.570
+ block_copy_helper.581
+ block_copy_helper.593
+ block_copy_helper.605
+ block_copy_helper.617
+ block_copy_helper.629
+ block_copy_helper.641
+ block_copy_helper.653
+ block_copy_helper.665
+ block_copy_helper.677
+ block_copy_helper.689
+ block_copy_helper.701
+ block_copy_helper.713
+ block_copy_helper.725
+ block_copy_helper.737
+ block_copy_helper.749
+ block_copy_helper.761
+ block_copy_helper.773
+ block_copy_helper.785
+ block_copy_helper.797
+ block_copy_helper.814
+ block_descriptor.22
+ block_descriptor.572
+ block_descriptor.583
+ block_descriptor.595
+ block_descriptor.607
+ block_descriptor.619
+ block_descriptor.631
+ block_descriptor.643
+ block_descriptor.655
+ block_descriptor.667
+ block_descriptor.679
+ block_descriptor.691
+ block_descriptor.703
+ block_descriptor.715
+ block_descriptor.727
+ block_descriptor.739
+ block_descriptor.751
+ block_descriptor.763
+ block_descriptor.775
+ block_descriptor.787
+ block_descriptor.799
+ block_descriptor.816
+ block_destroy_helper.21
+ block_destroy_helper.571
+ block_destroy_helper.582
+ block_destroy_helper.594
+ block_destroy_helper.606
+ block_destroy_helper.618
+ block_destroy_helper.630
+ block_destroy_helper.642
+ block_destroy_helper.654
+ block_destroy_helper.666
+ block_destroy_helper.678
+ block_destroy_helper.690
+ block_destroy_helper.702
+ block_destroy_helper.714
+ block_destroy_helper.726
+ block_destroy_helper.738
+ block_destroy_helper.750
+ block_destroy_helper.762
+ block_destroy_helper.774
+ block_destroy_helper.786
+ block_destroy_helper.798
+ block_destroy_helper.815
+ objectdestroy.35Tm
- +[MTDeviceListener _latestKeyBagValueForHasBeenUnlockedSinceBoot].cold.1
- +[MTDeviceListener _latestKeyBagValueForHasBeenUnlockedSinceBoot].cold.2
- -[MTStopwatchManagerExportedObject _didReceiveTimerServerReadyNotification:]
- _OBJC_$_PROP_LIST_MTTimerStorage.372
- __36-[MTStopwatchManager getStopwatches]_block_invoke.55
- __52-[MTStopwatchManager didAddLap:forStopwatch:sender:]_block_invoke.62
- __57-[MTStopwatchManager didClearAllLapsForStopwatch:sender:]_block_invoke.63
- ___76-[MTStopwatchManagerExportedObject _didReceiveTimerServerReadyNotification:]_block_invoke
- ___block_descriptor_65_e8_32s40s48s_e5_v8?0l
- __block_literal_global.53
- __getMKBDeviceUnlockedSinceBootSymbolLoc_block_invoke.cold.1
- __getMKBGetDeviceLockStateSymbolLoc_block_invoke.cold.1
- block_copy_helper.556
- block_copy_helper.567
- block_copy_helper.579
- block_copy_helper.591
- block_copy_helper.603
- block_copy_helper.615
- block_copy_helper.627
- block_copy_helper.639
- block_copy_helper.651
- block_copy_helper.663
- block_copy_helper.675
- block_copy_helper.687
- block_copy_helper.699
- block_copy_helper.711
- block_copy_helper.723
- block_copy_helper.735
- block_copy_helper.747
- block_copy_helper.759
- block_copy_helper.771
- block_copy_helper.783
- block_copy_helper.800
- block_descriptor.558
- block_descriptor.569
- block_descriptor.581
- block_descriptor.593
- block_descriptor.605
- block_descriptor.617
- block_descriptor.629
- block_descriptor.641
- block_descriptor.653
- block_descriptor.665
- block_descriptor.677
- block_descriptor.689
- block_descriptor.701
- block_descriptor.713
- block_descriptor.725
- block_descriptor.737
- block_descriptor.749
- block_descriptor.761
- block_descriptor.773
- block_descriptor.785
- block_descriptor.802
- block_destroy_helper.557
- block_destroy_helper.568
- block_destroy_helper.580
- block_destroy_helper.592
- block_destroy_helper.604
- block_destroy_helper.616
- block_destroy_helper.628
- block_destroy_helper.640
- block_destroy_helper.652
- block_destroy_helper.664
- block_destroy_helper.676
- block_destroy_helper.688
- block_destroy_helper.700
- block_destroy_helper.712
- block_destroy_helper.724
- block_destroy_helper.736
- block_destroy_helper.748
- block_destroy_helper.760
- block_destroy_helper.772
- block_destroy_helper.784
- block_destroy_helper.801

```

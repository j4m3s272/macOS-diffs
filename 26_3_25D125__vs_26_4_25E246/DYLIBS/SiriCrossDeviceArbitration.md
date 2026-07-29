## SiriCrossDeviceArbitration

> `/System/Library/PrivateFrameworks/SiriCrossDeviceArbitration.framework/Versions/A/SiriCrossDeviceArbitration`

```diff

-3510.2.1.0.0
-  __TEXT.__text: 0x326b8
+3520.58.1.0.0
+  __TEXT.__text: 0x32654
   __TEXT.__auth_stubs: 0x660
-  __TEXT.__objc_methlist: 0x3154
+  __TEXT.__objc_methlist: 0x313c
+  __TEXT.__const: 0x1f4
   __TEXT.__dlopen_cstrs: 0xc2
-  __TEXT.__const: 0x1f0
-  __TEXT.__gcc_except_tab: 0x4a0
-  __TEXT.__oslogstring: 0x507c
-  __TEXT.__cstring: 0x5af7
-  __TEXT.__unwind_info: 0xcc0
+  __TEXT.__gcc_except_tab: 0x474
+  __TEXT.__cstring: 0x5afd
+  __TEXT.__oslogstring: 0x50d6
+  __TEXT.__unwind_info: 0xcc8
   __TEXT.__objc_classname: 0x62b
-  __TEXT.__objc_methname: 0x8064
-  __TEXT.__objc_methtype: 0x1907
-  __TEXT.__objc_stubs: 0x5f00
-  __DATA_CONST.__got: 0x300
-  __DATA_CONST.__const: 0x6b8
+  __TEXT.__objc_methname: 0x8074
+  __TEXT.__objc_methtype: 0x18ea
+  __TEXT.__objc_stubs: 0x5ec0
+  __DATA_CONST.__got: 0x308
+  __DATA_CONST.__const: 0x690
   __DATA_CONST.__objc_classlist: 0x158
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_arraydata: 0xa8
   __AUTH_CONST.__auth_got: 0x340
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0xf10
-  __AUTH_CONST.__cfstring: 0x2b80
+  __AUTH_CONST.__const: 0xec0
+  __AUTH_CONST.__cfstring: 0x2be0
   __AUTH_CONST.__objc_const: 0x5498
   __AUTH_CONST.__objc_intobj: 0x1e0
-  __AUTH_CONST.__objc_dictobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0xd8
+  __AUTH_CONST.__objc_dictobj: 0x78
   __AUTH.__objc_data: 0x140
   __DATA.__objc_ivar: 0x4f8
   __DATA.__data: 0x5d0

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/swift/libswiftAccelerate.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreLocation.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftMetal.dylib

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 0762F3C0-7649-3CDD-A2D0-01E9751CE2E3
-  Functions: 1232
-  Symbols:   3095
+  UUID: 0351A208-A73E-3AF0-AA7C-82BA4C0246F4
+  Functions: 1229
+  Symbols:   3085
   CStrings:  0
 
Symbols:
+ -[SCDACoordinator _decideElection]
+ -[SCDACoordinator _deviceShouldContinue]
+ -[SCDACoordinator _didThisDeviceWin]
+ -[SCDADevice overrideDeviceGroup:]
+ -[SCDAMonitor _resultsSeen:]
+ -[SCDAMonitor flushWaitingCompletionsWithDecision:]
+ -[SCDANotifyStatePublisher initWithName:queue:completion:]
+ GCC_except_table241
+ GCC_except_table251
+ GCC_except_table389
+ GCC_except_table406
+ GCC_except_table464
+ GCC_except_table468
+ GCC_except_table495
+ GCC_except_table543
+ GCC_except_table566
+ GCC_except_table587
+ GCC_except_table653
+ GCC_except_table705
+ GCC_except_table708
+ GCC_except_table723
+ GCC_except_table754
+ GCC_except_table860
+ GCC_except_table957
+ _OBJC_CLASS_$_NSSortDescriptor
+ __31-[SCDACoordinator _enterState:]_block_invoke.261
+ __36-[SCDACoordinator _advertiseTrigger]_block_invoke.354
+ __36-[SCDACoordinator _advertiseTrigger]_block_invoke.359
+ __36-[SCDACoordinator _advertiseTrigger]_block_invoke.360
+ __42-[SCDACoordinator _waitWiProx:andExecute:]_block_invoke.406
+ __51-[SCDACoordinator _endAdvertisingAnalyticsContext:]_block_invoke.198
+ __52-[SCDACoordinator _createWaitWiProxTimer:waitBlock:]_block_invoke.404
+ __89-[SCDACoordinator _advertiseWith:afterDelay:maxInterval:voiceTriggerLatency:thenExecute:]_block_invoke.369
+ __89-[SCDACoordinator _advertiseWith:afterDelay:maxInterval:voiceTriggerLatency:thenExecute:]_block_invoke.380
+ __Block_byref_object_copy_.1298
+ __Block_byref_object_copy_.1737
+ __Block_byref_object_copy_.858
+ __Block_byref_object_dispose_.1299
+ __Block_byref_object_dispose_.1738
+ __Block_byref_object_dispose_.859
+ __OBJC_$_INSTANCE_METHODS_SCDADevice
+ ___34-[SCDACoordinator _decideElection]_block_invoke
+ ___40-[SCDACoordinator _deviceShouldContinue]_block_invoke
+ ___51-[SCDAMonitor flushWaitingCompletionsWithDecision:]_block_invoke
+ ___58-[SCDANotifyStatePublisher initWithName:queue:completion:]_block_invoke
+ ___block_descriptor_32_e27_B32?0"SCDARecord"8Q16^B24l
+ __block_literal_global.1131
+ __block_literal_global.1170
+ __block_literal_global.1382
+ __block_literal_global.1642
+ __block_literal_global.1771
+ __block_literal_global.1910
+ __block_literal_global.249
+ __block_literal_global.251
+ __block_literal_global.2827
+ __block_literal_global.384
+ __block_literal_global.403
+ __block_literal_global.507
+ __block_literal_global.562
+ __block_literal_global.687
+ __block_literal_global.856
+ __block_literal_global.904
+ _objc_autorelease
+ _objc_msgSend$_decideElection
+ _objc_msgSend$_deviceShouldContinue
+ _objc_msgSend$_didThisDeviceWin
+ _objc_msgSend$_resultsSeen:
+ _objc_msgSend$indexOfObjectPassingTest:
+ _objc_msgSend$initWithName:queue:completion:
+ _objc_msgSend$objectAtIndexedSubscript:
+ _objc_msgSend$sortDescriptorWithKey:ascending:
+ _objc_msgSend$sortedArrayUsingDescriptors:
- -[SCDACoordinator _deviceShouldContinue:]
- -[SCDACoordinator _endAdvertisingWithDeviceProhibitions:]
- -[SCDACoordinator _shouldContinueFor:]
- -[SCDADevice(Internal) overrideDeviceGroup:]
- -[SCDAMonitor _resultSeenWithValue:]
- -[SCDANotifyStatePublisher _getState:withToken:]
- -[SCDANotifyStatePublisher _notifyWithState:]
- -[SCDANotifyStatePublisher _setState:withToken:]
- -[SCDANotifyStatePublisher publishStateWithBlock:]
- GCC_except_table1025
- GCC_except_table1048
- GCC_except_table1069
- GCC_except_table1135
- GCC_except_table237
- GCC_except_table244
- GCC_except_table36
- GCC_except_table502
- GCC_except_table65
- GCC_except_table655
- GCC_except_table762
- GCC_except_table765
- GCC_except_table875
- GCC_except_table890
- GCC_except_table950
- GCC_except_table954
- GCC_except_table981
- __31-[SCDACoordinator _enterState:]_block_invoke.258
- __36-[SCDACoordinator _advertiseTrigger]_block_invoke.352
- __36-[SCDACoordinator _advertiseTrigger]_block_invoke.357
- __36-[SCDACoordinator _advertiseTrigger]_block_invoke.358
- __42-[SCDACoordinator _waitWiProx:andExecute:]_block_invoke.396
- __51-[SCDACoordinator _endAdvertisingAnalyticsContext:]_block_invoke.195
- __52-[SCDACoordinator _createWaitWiProxTimer:waitBlock:]_block_invoke.394
- __89-[SCDACoordinator _advertiseWith:afterDelay:maxInterval:voiceTriggerLatency:thenExecute:]_block_invoke.367
- __89-[SCDACoordinator _advertiseWith:afterDelay:maxInterval:voiceTriggerLatency:thenExecute:]_block_invoke.378
- __Block_byref_object_copy_.1120
- __Block_byref_object_copy_.1704
- __Block_byref_object_copy_.2380
- __Block_byref_object_dispose_.1121
- __Block_byref_object_dispose_.1705
- __Block_byref_object_dispose_.2381
- __OBJC_$_INSTANCE_METHODS_SCDADevice(Internal)
- ___34-[SCDACoordinator _sortedReplies:]_block_invoke
- ___34-[SCDACoordinator _sortedReplies:]_block_invoke_2
- ___41-[SCDACoordinator _deviceShouldContinue:]_block_invoke
- ___47-[SCDANotifyStatePublisher initWithName:queue:]_block_invoke
- ___50-[SCDANotifyStatePublisher publishStateWithBlock:]_block_invoke
- ___57-[SCDACoordinator _endAdvertisingWithDeviceProhibitions:]_block_invoke
- ___block_descriptor_32_e11_q24?0816l
- ___block_descriptor_32_e15_v32?08Q16^B24l
- ___block_descriptor_48_e8_32s40s_e27_v32?0"SCDARecord"8Q16^B24l
- __block_literal_global.1079
- __block_literal_global.1141
- __block_literal_global.1177
- __block_literal_global.1204
- __block_literal_global.1244
- __block_literal_global.1571
- __block_literal_global.1781
- __block_literal_global.2369
- __block_literal_global.246
- __block_literal_global.248
- __block_literal_global.2725
- __block_literal_global.382
- __block_literal_global.385
- __block_literal_global.393
- __block_literal_global.454
- __block_literal_global.520
- __block_literal_global.791
- __swift_FORCE_LOAD_$_swiftCoreLocation
- __swift_FORCE_LOAD_$_swiftCoreLocation_$_SiriCrossDeviceArbitration
- _objc_msgSend$_deviceShouldContinue:
- _objc_msgSend$_endAdvertisingWithDeviceProhibitions:
- _objc_msgSend$_getState:withToken:
- _objc_msgSend$_notifyWithState:
- _objc_msgSend$_resultSeenWithValue:
- _objc_msgSend$_setState:withToken:
- _objc_msgSend$_shouldContinueFor:
- _objc_msgSend$addObjectsFromArray:
- _objc_msgSend$isMyriadMetricsMessage:
- _objc_msgSend$sharedInstance
- _objc_msgSend$sortedArrayUsingComparator:
- _objc_retainAutoreleaseReturnValue

```

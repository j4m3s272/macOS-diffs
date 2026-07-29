## AirPlayReceiver

> `/System/Library/PrivateFrameworks/AirPlayReceiver.framework/Versions/A/AirPlayReceiver`

```diff

-935.7.1.0.0
-  __TEXT.__text: 0xd9f80
+940.23.1.0.0
+  __TEXT.__text: 0xe050c
   __TEXT.__auth_stubs: 0x3540
   __TEXT.__objc_methlist: 0x924
-  __TEXT.__const: 0xd375
+  __TEXT.__const: 0xd155
   __TEXT.__dlopen_cstrs: 0xad
-  __TEXT.__gcc_except_tab: 0x724
-  __TEXT.__cstring: 0x2a0c3
-  __TEXT.__unwind_info: 0x1108
+  __TEXT.__gcc_except_tab: 0x720
+  __TEXT.__cstring: 0x2a15c
+  __TEXT.__unwind_info: 0x1130
   __TEXT.__objc_classname: 0x12c
   __TEXT.__objc_methname: 0x1f66
   __TEXT.__objc_methtype: 0x1561
   __TEXT.__objc_stubs: 0x2000
   __DATA_CONST.__got: 0x760
-  __DATA_CONST.__const: 0x16e0
+  __DATA_CONST.__const: 0x16f0
   __DATA_CONST.__objc_classlist: 0x50
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_superrefs: 0x38
   __DATA_CONST.__objc_arraydata: 0x10
   __AUTH_CONST.__auth_got: 0x1ab0
-  __AUTH_CONST.__const: 0x4d80
-  __AUTH_CONST.__cfstring: 0xa540
+  __AUTH_CONST.__const: 0x4af0
+  __AUTH_CONST.__cfstring: 0xa560
   __AUTH_CONST.__objc_const: 0x1358
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0x1e0
   __DATA.__objc_ivar: 0x150
-  __DATA.__data: 0x16fb0
-  __DATA.__bss: 0xe38
+  __DATA.__data: 0x16fa0
+  __DATA.__bss: 0xec8
   __DATA_DIRTY.__objc_data: 0x140
   __DATA_DIRTY.__data: 0x5b0
   __DATA_DIRTY.__bss: 0x210

   - /System/Library/PrivateFrameworks/WiFiPeerToPeer.framework/Versions/A/WiFiPeerToPeer
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 80126E7D-3F09-3B3D-82DA-95A380180CD3
-  Functions: 1310
-  Symbols:   3419
+  UUID: 860E030E-01AC-30E5-A217-AA937CD4EC93
+  Functions: 1323
+  Symbols:   3424
   CStrings:  0
 
Symbols:
+ APReceiverRequestProcessorCopyProperty.3523
+ APReceiverRequestProcessorCopyProperty.6517
+ APReceiverRequestProcessorCopyProperty.7001
+ APReceiverRequestProcessorSetProperty.4047
+ CMBaseObjectNotificationBarrier.2906
+ _Finalize.2131
+ _Finalize.5787
+ _GetTypeID.5784
+ __block_descriptor_tmp.171.5685
+ __block_descriptor_tmp.2046
+ __block_descriptor_tmp.2837
+ __block_descriptor_tmp.29.2881
+ __block_descriptor_tmp.2900
+ __block_descriptor_tmp.3052
+ __block_descriptor_tmp.3266
+ __block_descriptor_tmp.3382
+ __block_descriptor_tmp.3518
+ __block_descriptor_tmp.4845
+ __block_descriptor_tmp.49.3405
+ __block_descriptor_tmp.5368
+ __block_descriptor_tmp.5557
+ __block_descriptor_tmp.6496
+ __block_descriptor_tmp.6590
+ __block_descriptor_tmp.6920
+ __block_descriptor_tmp.75
+ __block_literal_global.1337
+ __block_literal_global.1841
+ __block_literal_global.2169
+ __block_literal_global.242
+ __block_literal_global.2835
+ __block_literal_global.3264
+ __block_literal_global.3380
+ __block_literal_global.453
+ __block_literal_global.5109
+ __block_literal_global.5306
+ __block_literal_global.5366
+ __block_literal_global.6574
+ __block_literal_global.6918
+ _abort
+ _mmap
+ _munmap
+ _sched_yield
+ _sysconf
+ audioSession_audioDecoderDecodeCallback.5647
+ audioSession_audioDecoderDecodeFrame.5634
+ audioSession_handleMediaDataControlRequest.3278
+ audioSession_handleMediaDataControlRequest.5525
+ audioSession_log.5658
+ audioSession_networkThread.5668
+ audioSession_performPeriodicTasks.5663
+ audioSession_sessionLock.5561
+ audioSession_sessionUnlock.5563
+ gAirTunesRelativeTimeOffset.5688
+ kAPRRemoteControlSessionMediaRemoteVTable.2874
+ kAPRRemoteControlSessionMediaRemote_Class.2891
+ kAPRRemoteControlSessionSession_BaseClassWrapper.2904
- APReceiverRequestProcessorCopyProperty.3514
- APReceiverRequestProcessorCopyProperty.6506
- APReceiverRequestProcessorCopyProperty.6990
- APReceiverRequestProcessorSetProperty.4044
- CMBaseObjectNotificationBarrier.2897
- _Finalize.2127
- _Finalize.5767
- _GetTypeID.5764
- __block_descriptor_tmp.171.5665
- __block_descriptor_tmp.2042
- __block_descriptor_tmp.2827
- __block_descriptor_tmp.2891
- __block_descriptor_tmp.29.2872
- __block_descriptor_tmp.3043
- __block_descriptor_tmp.3257
- __block_descriptor_tmp.3373
- __block_descriptor_tmp.3509
- __block_descriptor_tmp.4827
- __block_descriptor_tmp.49.3396
- __block_descriptor_tmp.5348
- __block_descriptor_tmp.5537
- __block_descriptor_tmp.6485
- __block_descriptor_tmp.6579
- __block_descriptor_tmp.6909
- __block_descriptor_tmp.76
- __block_literal_global.1334
- __block_literal_global.1836
- __block_literal_global.2165
- __block_literal_global.237
- __block_literal_global.2825
- __block_literal_global.3255
- __block_literal_global.3371
- __block_literal_global.455
- __block_literal_global.5091
- __block_literal_global.5286
- __block_literal_global.5346
- __block_literal_global.6563
- __block_literal_global.6907
- audioSession_audioDecoderDecodeCallback.5627
- audioSession_audioDecoderDecodeFrame.5614
- audioSession_handleMediaDataControlRequest.3269
- audioSession_handleMediaDataControlRequest.5505
- audioSession_log.5638
- audioSession_networkThread.5648
- audioSession_performPeriodicTasks.5643
- audioSession_sessionLock.5541
- audioSession_sessionUnlock.5543
- gAirTunesRelativeTimeOffset.5668
- kAPRRemoteControlSessionMediaRemoteVTable.2865
- kAPRRemoteControlSessionMediaRemote_Class.2882
- kAPRRemoteControlSessionSession_BaseClassWrapper.2895

```

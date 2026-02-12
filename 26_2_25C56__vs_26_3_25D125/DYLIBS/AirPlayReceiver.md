## AirPlayReceiver

> `/System/Library/PrivateFrameworks/AirPlayReceiver.framework/Versions/A/AirPlayReceiver`

```diff

-925.5.1.0.0
-  __TEXT.__text: 0xd9e4c
-  __TEXT.__auth_stubs: 0x3530
-  __TEXT.__objc_methlist: 0x914
+935.7.1.0.0
+  __TEXT.__text: 0xd9f80
+  __TEXT.__auth_stubs: 0x3540
+  __TEXT.__objc_methlist: 0x924
   __TEXT.__const: 0xd375
   __TEXT.__dlopen_cstrs: 0xad
   __TEXT.__gcc_except_tab: 0x724
   __TEXT.__cstring: 0x2a0c3
-  __TEXT.__unwind_info: 0x10f8
+  __TEXT.__unwind_info: 0x1108
   __TEXT.__objc_classname: 0x12c
-  __TEXT.__objc_methname: 0x1efc
-  __TEXT.__objc_methtype: 0x1551
-  __TEXT.__objc_stubs: 0x1f80
-  __DATA_CONST.__got: 0x758
+  __TEXT.__objc_methname: 0x1f66
+  __TEXT.__objc_methtype: 0x1561
+  __TEXT.__objc_stubs: 0x2000
+  __DATA_CONST.__got: 0x760
   __DATA_CONST.__const: 0x16e0
   __DATA_CONST.__objc_classlist: 0x50
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x920
+  __DATA_CONST.__objc_selrefs: 0x940
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x38
   __DATA_CONST.__objc_arraydata: 0x10
-  __AUTH_CONST.__auth_got: 0x1aa8
+  __AUTH_CONST.__auth_got: 0x1ab0
   __AUTH_CONST.__const: 0x4d80
   __AUTH_CONST.__cfstring: 0xa540
   __AUTH_CONST.__objc_const: 0x1358

   - /System/Library/PrivateFrameworks/WiFiPeerToPeer.framework/Versions/A/WiFiPeerToPeer
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: DD142134-547E-3A13-AD4C-49B51EE211E4
-  Functions: 1306
-  Symbols:   3409
+  UUID: 80126E7D-3F09-3B3D-82DA-95A380180CD3
+  Functions: 1310
+  Symbols:   3419
   CStrings:  0
 
Symbols:
+ -[AirPlayReceiverMediaRemoteHelper _addDataTransferBlockOperation:withCompletion:]
+ APReceiverRequestProcessorCopyProperty.3514
+ APReceiverRequestProcessorCopyProperty.6506
+ APReceiverRequestProcessorCopyProperty.6990
+ APReceiverRequestProcessorSetProperty.4044
+ CMBaseObjectNotificationBarrier.2897
+ GCC_except_table1044
+ GCC_except_table105
+ GCC_except_table1052
+ GCC_except_table1054
+ GCC_except_table111
+ GCC_except_table113
+ GCC_except_table118
+ GCC_except_table119
+ GCC_except_table127
+ GCC_except_table130
+ GCC_except_table135
+ GCC_except_table144
+ GCC_except_table152
+ GCC_except_table161
+ GCC_except_table162
+ GCC_except_table179
+ GCC_except_table190
+ GCC_except_table208
+ GCC_except_table214
+ GCC_except_table219
+ GCC_except_table391
+ GCC_except_table434
+ GCC_except_table455
+ GCC_except_table49
+ GCC_except_table511
+ GCC_except_table518
+ GCC_except_table526
+ GCC_except_table58
+ GCC_except_table63
+ GCC_except_table68
+ GCC_except_table70
+ GCC_except_table72
+ GCC_except_table74
+ GCC_except_table81
+ GCC_except_table85
+ GCC_except_table918
+ GCC_except_table937
+ GCC_except_table96
+ GCC_except_table97
+ GCC_except_table992
+ _FigDeferCFRelease
+ _Finalize.2127
+ _Finalize.5767
+ _GetTypeID.5764
+ _OBJC_CLASS_$_NSBlockOperation
+ __72-[AirPlayReceiverMediaRemoteHelper setMRNowPlayingInfo:withMergePolicy:]_block_invoke.43
+ __73-[AirPlayReceiverMediaRemoteHelper handleMediaRemoteCommand:withOptions:]_block_invoke.50
+ __Block_byref_object_copy_.162
+ __Block_byref_object_dispose_.163
+ ___58-[AirPlayReceiverMediaRemoteHelper setMRNowPlayingClient:]_block_invoke_2
+ ___59-[AirPlayReceiverMediaRemoteHelper setMRSupportedCommands:]_block_invoke_2
+ __block_descriptor_tmp.171.5665
+ __block_descriptor_tmp.2042
+ __block_descriptor_tmp.2827
+ __block_descriptor_tmp.2891
+ __block_descriptor_tmp.29.2872
+ __block_descriptor_tmp.3043
+ __block_descriptor_tmp.3257
+ __block_descriptor_tmp.3373
+ __block_descriptor_tmp.3509
+ __block_descriptor_tmp.425
+ __block_descriptor_tmp.4827
+ __block_descriptor_tmp.49.3396
+ __block_descriptor_tmp.5348
+ __block_descriptor_tmp.5537
+ __block_descriptor_tmp.6485
+ __block_descriptor_tmp.6579
+ __block_descriptor_tmp.6909
+ __block_literal_global.1334
+ __block_literal_global.152
+ __block_literal_global.161
+ __block_literal_global.1836
+ __block_literal_global.2165
+ __block_literal_global.228
+ __block_literal_global.2825
+ __block_literal_global.3255
+ __block_literal_global.3371
+ __block_literal_global.422
+ __block_literal_global.455
+ __block_literal_global.5091
+ __block_literal_global.5286
+ __block_literal_global.5346
+ __block_literal_global.6563
+ __block_literal_global.6907
+ _objc_msgSend$_addDataTransferBlockOperation:withCompletion:
+ _objc_msgSend$addOperation:
+ _objc_msgSend$blockOperationWithBlock:
+ _objc_msgSend$setCompletionBlock:
+ audioSession_audioDecoderDecodeCallback.5627
+ audioSession_audioDecoderDecodeFrame.5614
+ audioSession_handleMediaDataControlRequest.3269
+ audioSession_handleMediaDataControlRequest.5505
+ audioSession_log.5638
+ audioSession_networkThread.5648
+ audioSession_performPeriodicTasks.5643
+ audioSession_sessionLock.5541
+ audioSession_sessionUnlock.5543
+ gAirTunesRelativeTimeOffset.5668
+ kAPRRemoteControlSessionMediaRemoteVTable.2865
+ kAPRRemoteControlSessionMediaRemote_Class.2882
+ kAPRRemoteControlSessionSession_BaseClassWrapper.2895
- APReceiverRequestProcessorCopyProperty.3496
- APReceiverRequestProcessorCopyProperty.6488
- APReceiverRequestProcessorCopyProperty.6972
- APReceiverRequestProcessorSetProperty.4024
- CMBaseObjectNotificationBarrier.2879
- GCC_except_table101
- GCC_except_table1040
- GCC_except_table1048
- GCC_except_table1050
- GCC_except_table106
- GCC_except_table110
- GCC_except_table115
- GCC_except_table116
- GCC_except_table121
- GCC_except_table126
- GCC_except_table131
- GCC_except_table132
- GCC_except_table148
- GCC_except_table157
- GCC_except_table158
- GCC_except_table175
- GCC_except_table186
- GCC_except_table204
- GCC_except_table210
- GCC_except_table211
- GCC_except_table387
- GCC_except_table430
- GCC_except_table45
- GCC_except_table451
- GCC_except_table503
- GCC_except_table514
- GCC_except_table522
- GCC_except_table57
- GCC_except_table62
- GCC_except_table67
- GCC_except_table69
- GCC_except_table71
- GCC_except_table73
- GCC_except_table77
- GCC_except_table83
- GCC_except_table914
- GCC_except_table933
- GCC_except_table94
- GCC_except_table95
- GCC_except_table984
- _Finalize.2097
- _Finalize.5747
- _GetTypeID.5744
- __73-[AirPlayReceiverMediaRemoteHelper handleMediaRemoteCommand:withOptions:]_block_invoke.49
- __Block_byref_object_copy_.165
- __Block_byref_object_dispose_.166
- __block_descriptor_tmp.171.5645
- __block_descriptor_tmp.2014
- __block_descriptor_tmp.2809
- __block_descriptor_tmp.2873
- __block_descriptor_tmp.29.2854
- __block_descriptor_tmp.3025
- __block_descriptor_tmp.3239
- __block_descriptor_tmp.3355
- __block_descriptor_tmp.3491
- __block_descriptor_tmp.414
- __block_descriptor_tmp.4807
- __block_descriptor_tmp.49.3378
- __block_descriptor_tmp.5328
- __block_descriptor_tmp.5517
- __block_descriptor_tmp.6467
- __block_descriptor_tmp.6561
- __block_descriptor_tmp.6891
- __block_literal_global.1331
- __block_literal_global.148
- __block_literal_global.157
- __block_literal_global.1808
- __block_literal_global.2135
- __block_literal_global.224
- __block_literal_global.2807
- __block_literal_global.3237
- __block_literal_global.3353
- __block_literal_global.411
- __block_literal_global.449
- __block_literal_global.5071
- __block_literal_global.5266
- __block_literal_global.5326
- __block_literal_global.6545
- __block_literal_global.6889
- audioSession_audioDecoderDecodeCallback.5607
- audioSession_audioDecoderDecodeFrame.5594
- audioSession_handleMediaDataControlRequest.3251
- audioSession_handleMediaDataControlRequest.5485
- audioSession_log.5618
- audioSession_networkThread.5628
- audioSession_performPeriodicTasks.5623
- audioSession_sessionLock.5521
- audioSession_sessionUnlock.5523
- gAirTunesRelativeTimeOffset.5648
- kAPRRemoteControlSessionMediaRemoteVTable.2847
- kAPRRemoteControlSessionMediaRemote_Class.2864
- kAPRRemoteControlSessionSession_BaseClassWrapper.2877

```

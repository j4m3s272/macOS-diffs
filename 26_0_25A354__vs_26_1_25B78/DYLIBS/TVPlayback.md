## TVPlayback

> `/System/Library/PrivateFrameworks/TVPlayback.framework/Versions/A/TVPlayback`

```diff

-598.0.1.0.0
-  __TEXT.__text: 0x62738
+598.10.2.0.0
+  __TEXT.__text: 0x63f34
   __TEXT.__auth_stubs: 0x630
-  __TEXT.__objc_methlist: 0x5598
+  __TEXT.__objc_methlist: 0x5608
   __TEXT.__const: 0x238
-  __TEXT.__cstring: 0x6457
-  __TEXT.__oslogstring: 0x47d2
-  __TEXT.__gcc_except_tab: 0x223c
-  __TEXT.__unwind_info: 0x14b8
+  __TEXT.__cstring: 0x64ac
+  __TEXT.__oslogstring: 0x4824
+  __TEXT.__gcc_except_tab: 0x2350
+  __TEXT.__unwind_info: 0x14d0
   __TEXT.__objc_classname: 0x70b
-  __TEXT.__objc_methname: 0x10ad6
+  __TEXT.__objc_methname: 0x10c82
   __TEXT.__objc_methtype: 0x2023
-  __TEXT.__objc_stubs: 0xa320
+  __TEXT.__objc_stubs: 0xa460
   __DATA_CONST.__got: 0x6d8
   __DATA_CONST.__const: 0xca8
   __DATA_CONST.__objc_classlist: 0x1c8
   __DATA_CONST.__objc_catlist: 0x80
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x38e8
+  __DATA_CONST.__objc_selrefs: 0x3930
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x150
   __DATA_CONST.__objc_arraydata: 0x10
   __AUTH_CONST.__auth_got: 0x328
-  __AUTH_CONST.__const: 0x1d10
-  __AUTH_CONST.__cfstring: 0x6320
-  __AUTH_CONST.__objc_const: 0x83a0
+  __AUTH_CONST.__const: 0x1d30
+  __AUTH_CONST.__cfstring: 0x6380
+  __AUTH_CONST.__objc_const: 0x8460
   __AUTH_CONST.__objc_intobj: 0x4e0
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH.__objc_data: 0x780
-  __DATA.__objc_ivar: 0x658
+  __DATA.__objc_ivar: 0x668
   __DATA.__data: 0x8c0
-  __DATA.__bss: 0xc0
+  __DATA.__bss: 0xc8
   __DATA_DIRTY.__objc_data: 0xa50
-  __DATA_DIRTY.__bss: 0x1c8
+  __DATA_DIRTY.__bss: 0x1d0
   __DATA_DIRTY.__common: 0x8
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 3C8096C8-D373-38A5-BC4A-C0EAAA31BFCC
-  Functions: 2033
-  Symbols:   5393
+  UUID: 9D3246CF-4608-3574-90CC-4B5C860F55EE
+  Functions: 2051
+  Symbols:   5428
   CStrings:  0
 
Symbols:
+ -[TVPPlayer _statesThatReturnSeekTime]
+ -[TVPPlayer _statesThatReturnSeekTime].cold.1
+ -[TVPPlayer dateBeingSeekedTo]
+ -[TVPPlayer playbackDateAtStartOfSeek]
+ -[TVPPlayer setDateBeingSeekedTo:]
+ -[TVPPlayer setPlaybackDateAtStartOfSeek:]
+ -[TVPPlayer setTimeAtStartOfSeek:]
+ -[TVPPlayer setTimeBeingSeekedTo:]
+ -[TVPPlayer timeAtStartOfSeek]
+ -[TVPPlayer timeBeingSeekedTo]
+ GCC_except_table228
+ GCC_except_table232
+ GCC_except_table234
+ GCC_except_table239
+ GCC_except_table245
+ GCC_except_table247
+ GCC_except_table294
+ GCC_except_table326
+ GCC_except_table338
+ GCC_except_table365
+ GCC_except_table369
+ GCC_except_table386
+ GCC_except_table410
+ GCC_except_table417
+ GCC_except_table418
+ GCC_except_table422
+ GCC_except_table423
+ GCC_except_table433
+ GCC_except_table434
+ GCC_except_table440
+ GCC_except_table444
+ GCC_except_table449
+ GCC_except_table453
+ GCC_except_table458
+ GCC_except_table466
+ GCC_except_table468
+ GCC_except_table470
+ GCC_except_table497
+ GCC_except_table499
+ GCC_except_table508
+ GCC_except_table517
+ GCC_except_table519
+ GCC_except_table522
+ GCC_except_table527
+ GCC_except_table537
+ GCC_except_table545
+ GCC_except_table548
+ GCC_except_table560
+ GCC_except_table562
+ GCC_except_table565
+ GCC_except_table569
+ GCC_except_table731
+ OBJC_IVAR_$_TVPPlayer._dateBeingSeekedTo
+ OBJC_IVAR_$_TVPPlayer._playbackDateAtStartOfSeek
+ OBJC_IVAR_$_TVPPlayer._timeAtStartOfSeek
+ OBJC_IVAR_$_TVPPlayer._timeBeingSeekedTo
+ __23-[TVPPlayer invalidate]_block_invoke.401
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1009
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1010
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1011
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1015
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1020
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1021
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1036
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1043
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1050
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1055
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1061
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1071
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1075
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.754
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.760
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.766
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.770
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.774
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.778
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.782
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.784
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.787
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.803
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.806
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.806.cold.1
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.815
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.821
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.828
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.829
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.837
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.838
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.845
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.846
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.847
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.853
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.854
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.855
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.861
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.863
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.869
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.873
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.876
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.890
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.896
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.912
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.913
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.917
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.922
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.927
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.934
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.936
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.937
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.940
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.943
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.949
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.955
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.960
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.964
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.968
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.970
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.975
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.979
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.989
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.990
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.991
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.993
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.995
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1008
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1012
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1016
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1022
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1037
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1044
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1051
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1056
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1076
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.755
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.761
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.788
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.810
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.886
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.891
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.918
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.942
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.944
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.956
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.961
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.965
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.969
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.971
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.992
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.997
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1013
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1017
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1023
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1038
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1045
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1052
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1057
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1079
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.789
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.811
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.887
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.892
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.908
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.966
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.972
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1014
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1024
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1039
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1046
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1060
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1060.cold.1
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1060.cold.2
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1060.cold.3
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1060.cold.4
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1080
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.812
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.893
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.967
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.973
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1025
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1040
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1047
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1081
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_6.1026
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_6.1048
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_7.1027
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_7.1049
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_8.1028
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_9.1029
+ __43-[TVPPlayer _currentPlayerItemDidChangeTo:]_block_invoke.606
+ __48-[TVPPlayer _updateVideoViewsWithAVQueuePlayer:]_block_invoke.663
+ __51-[TVPPlayer _integratedTimelineSnapshotsOutOfSync:]_block_invoke.617
+ __53-[TVPPlayer _addPeriodicTimeObserverToAVQueuePlayer:]_block_invoke.531
+ __56-[TVPPlayer changeToMediaAtIndex:reason:ignoreDelegate:]_block_invoke.429
+ __56-[TVPPlayer changeToMediaAtIndex:reason:ignoreDelegate:]_block_invoke.430
+ __58-[TVPPlayer _addPeriodicTimeObserverToIntegratedTimeline:]_block_invoke.534
+ __58-[TVPPlayer _addPeriodicTimeObserverToIntegratedTimeline:]_block_invoke_2.535
+ __58-[TVPPlayer changeMediaInDirection:reason:ignoreDelegate:]_block_invoke.418
+ __58-[TVPPlayer changeMediaInDirection:reason:ignoreDelegate:]_block_invoke.425
+ __60-[TVPPlayer observeValueForKeyPath:ofObject:change:context:]_block_invoke.412
+ ___38-[TVPPlayer _statesThatReturnSeekTime]_block_invoke
+ ___42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_15
+ ___block_descriptor_49_e8_32s40w_e5_v8?0l
+ __block_literal_global.1059
+ __block_literal_global.2059
+ __block_literal_global.232
+ __block_literal_global.435
+ __block_literal_global.438
+ __block_literal_global.620
+ __block_literal_global.638
+ __block_literal_global.640
+ __block_literal_global.642
+ __block_literal_global.946
+ _objc_msgSend$_statesThatReturnSeekTime
+ _objc_msgSend$dateBeingSeekedTo
+ _objc_msgSend$playbackDateAtStartOfSeek
+ _objc_msgSend$remainLoadingWhenSeekCompletes
+ _objc_msgSend$setDateBeingSeekedTo:
+ _objc_msgSend$setPlaybackDateAtStartOfSeek:
+ _objc_msgSend$setTimeAtStartOfSeek:
+ _objc_msgSend$setTimeBeingSeekedTo:
+ _objc_msgSend$timeAtStartOfSeek
+ _objc_msgSend$timeBeingSeekedTo
+ _statesThatReturnSeekTime.onceToken
+ _statesThatReturnSeekTime.states
- GCC_except_table227
- GCC_except_table230
- GCC_except_table233
- GCC_except_table237
- GCC_except_table243
- GCC_except_table246
- GCC_except_table293
- GCC_except_table323
- GCC_except_table335
- GCC_except_table362
- GCC_except_table366
- GCC_except_table383
- GCC_except_table407
- GCC_except_table414
- GCC_except_table415
- GCC_except_table419
- GCC_except_table420
- GCC_except_table424
- GCC_except_table425
- GCC_except_table437
- GCC_except_table441
- GCC_except_table446
- GCC_except_table450
- GCC_except_table455
- GCC_except_table463
- GCC_except_table465
- GCC_except_table467
- GCC_except_table491
- GCC_except_table493
- GCC_except_table496
- GCC_except_table511
- GCC_except_table513
- GCC_except_table516
- GCC_except_table521
- GCC_except_table525
- GCC_except_table539
- GCC_except_table542
- GCC_except_table550
- GCC_except_table552
- GCC_except_table555
- GCC_except_table559
- GCC_except_table713
- __23-[TVPPlayer invalidate]_block_invoke.392
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1002
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1008
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1017
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1023
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1038
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1044
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1054
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1058
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.743
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.749
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.755
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.759
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.763
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.767
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.771
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.773
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.776
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.792
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.795
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.795.cold.1
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.804
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.807
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.810
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.816
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.817
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.825
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.826
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.834
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.835
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.842
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.843
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.844
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.850
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.851
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.852
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.858
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.865
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.874
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.879
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.895
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.901
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.902
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.911
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.915
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.916
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.919
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.923
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.925
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.929
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.932
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.938
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.944
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.946
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.948
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.950
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.956
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.963
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.966
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.967
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.977
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.978
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.981
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.982
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.983
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.997
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.998
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1003
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1009
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1018
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1024
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1039
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1059
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.744
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.750
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.777
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.799
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.875
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.880
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.896
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.920
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.933
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.945
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.949
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.953
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.979
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.984
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.995
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.999
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1004
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1010
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1019
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1025
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1040
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1062
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.778
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.800
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.876
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.881
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.897
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.954
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.959
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.987
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1001
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1011
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1020
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1026
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1043
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1043.cold.1
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1043.cold.2
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1043.cold.3
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1043.cold.4
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1063
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.801
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.882
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.955
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.960
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1012
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1027
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1034
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1064
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_6.1013
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_6.1035
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_7.1014
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_8.1015
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_9.1016
- __43-[TVPPlayer _currentPlayerItemDidChangeTo:]_block_invoke.597
- __48-[TVPPlayer _updateVideoViewsWithAVQueuePlayer:]_block_invoke.652
- __51-[TVPPlayer _integratedTimelineSnapshotsOutOfSync:]_block_invoke.608
- __53-[TVPPlayer _addPeriodicTimeObserverToAVQueuePlayer:]_block_invoke.522
- __56-[TVPPlayer changeToMediaAtIndex:reason:ignoreDelegate:]_block_invoke.420
- __56-[TVPPlayer changeToMediaAtIndex:reason:ignoreDelegate:]_block_invoke.421
- __58-[TVPPlayer _addPeriodicTimeObserverToIntegratedTimeline:]_block_invoke.525
- __58-[TVPPlayer _addPeriodicTimeObserverToIntegratedTimeline:]_block_invoke_2.526
- __58-[TVPPlayer changeMediaInDirection:reason:ignoreDelegate:]_block_invoke.409
- __58-[TVPPlayer changeMediaInDirection:reason:ignoreDelegate:]_block_invoke.416
- __60-[TVPPlayer observeValueForKeyPath:ofObject:change:context:]_block_invoke.403
- ___block_descriptor_41_e8_32w_e5_v8?0l
- __block_literal_global.1042
- __block_literal_global.2021
- __block_literal_global.223
- __block_literal_global.426
- __block_literal_global.429
- __block_literal_global.611
- __block_literal_global.629
- __block_literal_global.631
- __block_literal_global.935

```

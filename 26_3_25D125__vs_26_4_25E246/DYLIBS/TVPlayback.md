## TVPlayback

> `/System/Library/PrivateFrameworks/TVPlayback.framework/Versions/A/TVPlayback`

```diff

-598.30.2.0.0
-  __TEXT.__text: 0x64f3c
+598.40.18.0.0
+  __TEXT.__text: 0x66c40
   __TEXT.__auth_stubs: 0x650
-  __TEXT.__objc_methlist: 0x56d0
-  __TEXT.__const: 0x238
-  __TEXT.__cstring: 0x64d6
-  __TEXT.__oslogstring: 0x4a37
-  __TEXT.__gcc_except_tab: 0x2354
-  __TEXT.__unwind_info: 0x1510
-  __TEXT.__objc_classname: 0x71e
-  __TEXT.__objc_methname: 0x10f1b
-  __TEXT.__objc_methtype: 0x2023
-  __TEXT.__objc_stubs: 0xa600
-  __DATA_CONST.__got: 0x6e0
-  __DATA_CONST.__const: 0xca8
-  __DATA_CONST.__objc_classlist: 0x1d0
+  __TEXT.__objc_methlist: 0x5668
+  __TEXT.__const: 0x228
+  __TEXT.__cstring: 0x64ba
+  __TEXT.__oslogstring: 0x4d09
+  __TEXT.__gcc_except_tab: 0x1ea0
+  __TEXT.__unwind_info: 0x18a8
+  __TEXT.__objc_classname: 0x711
+  __TEXT.__objc_methname: 0x10f9c
+  __TEXT.__objc_methtype: 0x2012
+  __TEXT.__objc_stubs: 0xa640
+  __DATA_CONST.__got: 0x6e8
+  __DATA_CONST.__const: 0xc88
+  __DATA_CONST.__objc_classlist: 0x1c8
   __DATA_CONST.__objc_catlist: 0x80
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x39a8
+  __DATA_CONST.__objc_selrefs: 0x39b8
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x158
+  __DATA_CONST.__objc_superrefs: 0x150
   __DATA_CONST.__objc_arraydata: 0x10
   __AUTH_CONST.__auth_got: 0x338
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x1d30
-  __AUTH_CONST.__cfstring: 0x63a0
-  __AUTH_CONST.__objc_const: 0x85b0
+  __AUTH_CONST.__const: 0x1d00
+  __AUTH_CONST.__cfstring: 0x6460
+  __AUTH_CONST.__objc_const: 0x84e0
   __AUTH_CONST.__objc_intobj: 0x4e0
   __AUTH_CONST.__objc_arrayobj: 0x30
-  __AUTH.__objc_data: 0x7d0
-  __DATA.__objc_ivar: 0x674
+  __AUTH.__objc_data: 0x780
+  __DATA.__objc_ivar: 0x670
   __DATA.__data: 0x8c8
-  __DATA.__bss: 0xd0
+  __DATA.__bss: 0xc8
   __DATA_DIRTY.__objc_data: 0xa50
-  __DATA_DIRTY.__bss: 0x1e8
+  __DATA_DIRTY.__bss: 0x1f0
   __DATA_DIRTY.__common: 0x8
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 98478E02-5E66-3BBF-A67E-A376B5CD7B5C
-  Functions: 2066
-  Symbols:   5476
+  UUID: 1D47ABF9-4D05-3CD6-908F-5F68856EEE59
+  Functions: 2062
+  Symbols:   5467
   CStrings:  0
 
Symbols:
+ +[TVPMediaItemLoader loaderForPlayerItem:]
+ -[TVPBoundaryTimeObserverInfo description]
+ -[TVPBoundaryTimeObserverInfo isForPrimaryPlayer]
+ -[TVPBoundaryTimeObserverInfo segmentRelativeTimes]
+ -[TVPBoundaryTimeObserverInfo setIsForPrimaryPlayer:]
+ -[TVPBoundaryTimeObserverInfo setSegmentRelativeTimes:]
+ -[TVPMediaItemLoader setWeakPlayerItemsHashTable:]
+ -[TVPMediaItemLoader weakPlayerItemsHashTable]
+ -[TVPPlayer _addCustomTimelineBoundaryTimeObserversWithSnapshot:]
+ -[TVPPlayer _removeCustomTimelineBoundaryTimeObservers]
+ -[TVPPlayer _updateCustomTimelineBoundaryObserversDueToCurrentSegmentChange:]
+ -[TVPPlayer _useCustomTimelineBoundaryTimeObserver]
+ -[TVPPlayer boundaryTimeObserverInfoArray]
+ -[TVPPlayer currentPlayerItemPreviousStatus]
+ -[TVPPlayer setBoundaryTimeObserverInfoArray:]
+ -[TVPPlayer setCurrentPlayerItemPreviousStatus:]
+ GCC_except_table106
+ GCC_except_table113
+ GCC_except_table120
+ GCC_except_table124
+ GCC_except_table137
+ GCC_except_table14
+ GCC_except_table143
+ GCC_except_table22
+ GCC_except_table240
+ GCC_except_table243
+ GCC_except_table247
+ GCC_except_table250
+ GCC_except_table253
+ GCC_except_table28
+ GCC_except_table391
+ GCC_except_table415
+ GCC_except_table422
+ GCC_except_table423
+ GCC_except_table427
+ GCC_except_table428
+ GCC_except_table432
+ GCC_except_table433
+ GCC_except_table436
+ GCC_except_table439
+ GCC_except_table445
+ GCC_except_table449
+ GCC_except_table45
+ GCC_except_table454
+ GCC_except_table458
+ GCC_except_table463
+ GCC_except_table471
+ GCC_except_table502
+ GCC_except_table507
+ GCC_except_table513
+ GCC_except_table522
+ GCC_except_table527
+ GCC_except_table532
+ GCC_except_table536
+ GCC_except_table542
+ GCC_except_table550
+ GCC_except_table553
+ GCC_except_table565
+ GCC_except_table570
+ GCC_except_table574
+ GCC_except_table58
+ GCC_except_table59
+ GCC_except_table66
+ GCC_except_table67
+ GCC_except_table68
+ GCC_except_table741
+ GCC_except_table80
+ GCC_except_table83
+ OBJC_IVAR_$_TVPBoundaryTimeObserverInfo._isForPrimaryPlayer
+ OBJC_IVAR_$_TVPBoundaryTimeObserverInfo._segmentRelativeTimes
+ OBJC_IVAR_$_TVPMediaItemLoader._weakPlayerItemsHashTable
+ OBJC_IVAR_$_TVPPlayer._boundaryTimeObserverInfoArray
+ OBJC_IVAR_$_TVPPlayer._currentPlayerItemPreviousStatus
+ _AVPlayerIntegratedTimelineSnapshotsOutOfSyncReasonCurrentSegmentChanged
+ _OUTLINED_FUNCTION_4
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ __23-[TVPPlayer invalidate]_block_invoke.426
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1002
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1003
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1006
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1007
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1016
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1017
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1020
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1021
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1022
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1034
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1036
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1037
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1038
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1042
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1047
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1048
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1057
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1063
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1070
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1077
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1082
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1088
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1098
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1102
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.779
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.791
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.795
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.799
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.803
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.807
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.812
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.828
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.831.cold.1
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.843
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.846
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.852
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.853
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.854
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.861
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.862
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.863
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.870
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.871
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.878
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.880
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.886
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.887
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.894
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.898
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.901
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.910
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.921
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.931
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.938
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.942
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.949
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.953
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.954
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.957
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.961
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.964
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.968
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.970
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.976
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.984
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.987
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.989
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.991
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.995
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1024
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1035
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1039
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1043
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1049
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1058
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1064
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1071
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1078
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1083
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1103
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.780
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.786
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.835
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.911
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.916
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.932
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.943
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.958
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.969
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.971
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.983
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.985
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.988
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.992
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.996
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.998
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1027
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1040
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1044
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1050
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1059
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1065
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1072
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1079
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1084
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1106
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.836
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.912
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.917
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.933
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.993
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.999
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1000
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1041
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1051
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1060
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1066
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1073
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1087
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1087.cold.1
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1087.cold.2
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1087.cold.3
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1087.cold.4
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1107
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.837
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.918
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.994
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1052
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1067
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1074
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1108
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_6.1053
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_6.1075
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_7.1054
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_7.1076
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_8.1055
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_9.1056
+ __43-[TVPPlayer _currentPlayerItemDidChangeTo:]_block_invoke.636
+ __48-[TVPPlayer _updateVideoViewsWithAVQueuePlayer:]_block_invoke.690
+ __51-[TVPPlayer _integratedTimelineSnapshotsOutOfSync:]_block_invoke.645
+ __56-[TVPPlayer changeToMediaAtIndex:reason:ignoreDelegate:]_block_invoke.454
+ __56-[TVPPlayer changeToMediaAtIndex:reason:ignoreDelegate:]_block_invoke.455
+ __58-[TVPPlayer _addPeriodicTimeObserverToIntegratedTimeline:]_block_invoke.567
+ __58-[TVPPlayer _addPeriodicTimeObserverToIntegratedTimeline:]_block_invoke_2.568
+ __58-[TVPPlayer changeMediaInDirection:reason:ignoreDelegate:]_block_invoke.443
+ __58-[TVPPlayer changeMediaInDirection:reason:ignoreDelegate:]_block_invoke.450
+ __60-[TVPPlayer observeValueForKeyPath:ofObject:change:context:]_block_invoke.437
+ ___51-[TVPPlayer _integratedTimelineSnapshotsOutOfSync:]_block_invoke_2
+ ___65-[TVPPlayer _addCustomTimelineBoundaryTimeObserversWithSnapshot:]_block_invoke
+ ___65-[TVPPlayer _addCustomTimelineBoundaryTimeObserversWithSnapshot:]_block_invoke_2
+ ___77-[TVPPlayer _updateCustomTimelineBoundaryObserversDueToCurrentSegmentChange:]_block_invoke
+ __block_literal_global.1086
+ __block_literal_global.2102
+ __block_literal_global.258
+ __block_literal_global.460
+ __block_literal_global.463
+ __block_literal_global.648
+ __block_literal_global.666
+ __block_literal_global.668
+ __block_literal_global.670
+ __block_literal_global.973
+ _dispatch_after
+ _dispatch_time
+ _objc_msgSend$_addCustomTimelineBoundaryTimeObserversWithSnapshot:
+ _objc_msgSend$_removeCustomTimelineBoundaryTimeObservers
+ _objc_msgSend$_updateCustomTimelineBoundaryObserversDueToCurrentSegmentChange:
+ _objc_msgSend$_useCustomTimelineBoundaryTimeObserver
+ _objc_msgSend$appendString:
+ _objc_msgSend$boundaryTimeObserverInfoArray
+ _objc_msgSend$initWithString:
+ _objc_msgSend$isForPrimaryPlayer
+ _objc_msgSend$loaderForPlayerItem:
+ _objc_msgSend$segmentRelativeTimes
+ _objc_msgSend$setBoundaryStyle:
+ _objc_msgSend$setCurrentPlayerItemPreviousStatus:
+ _objc_msgSend$setIsForPrimaryPlayer:
+ _objc_msgSend$setSegmentRelativeTimes:
+ _objc_msgSend$timeMapping
+ _objc_msgSend$weakPlayerItemsHashTable
- -[TVPPlayer _activePlayerItem]
- -[TVPPlayer _activePlayerTimeControlStatus]
- -[TVPPlayer _addBoundaryTimeObserversToAVQueuePlayer:]
- -[TVPPlayer _addPeriodicTimeObserverToAVQueuePlayer:]
- -[TVPPlayer _integratedTimelineEnabled]
- -[TVPPlayer _removeBoundaryTimeObserversFromAVQueuePlayer:]
- -[TVPPlayer _removePeriodicTimeObserverFromAVQueuePlayer:]
- -[TVPPlayerItem .cxx_destruct]
- -[TVPPlayerItem audioSelectionIsAutomatic]
- -[TVPPlayerItem dealloc]
- -[TVPPlayerItem initWithAsset:]
- -[TVPPlayerItem mediaItemLoader]
- -[TVPPlayerItem muted]
- -[TVPPlayerItem previousStatus]
- -[TVPPlayerItem savedManualAudioSelection]
- -[TVPPlayerItem scrubImageLoader]
- -[TVPPlayerItem selectMediaOption:inMediaSelectionGroup:]
- -[TVPPlayerItem selectMediaOptionAutomaticallyInMediaSelectionGroup:]
- -[TVPPlayerItem setAudioSelectionIsAutomatic:]
- -[TVPPlayerItem setMediaItemLoader:]
- -[TVPPlayerItem setMuted:]
- -[TVPPlayerItem setPreviousStatus:]
- -[TVPPlayerItem setSavedManualAudioSelection:]
- -[TVPPlayerItem setScrubImageLoader:]
- GCC_except_table105
- GCC_except_table112
- GCC_except_table119
- GCC_except_table123
- GCC_except_table132
- GCC_except_table138
- GCC_except_table235
- GCC_except_table238
- GCC_except_table239
- GCC_except_table245
- GCC_except_table251
- GCC_except_table252
- GCC_except_table254
- GCC_except_table29
- GCC_except_table393
- GCC_except_table417
- GCC_except_table424
- GCC_except_table425
- GCC_except_table429
- GCC_except_table43
- GCC_except_table430
- GCC_except_table434
- GCC_except_table437
- GCC_except_table440
- GCC_except_table441
- GCC_except_table447
- GCC_except_table451
- GCC_except_table456
- GCC_except_table460
- GCC_except_table465
- GCC_except_table477
- GCC_except_table506
- GCC_except_table509
- GCC_except_table515
- GCC_except_table526
- GCC_except_table529
- GCC_except_table534
- GCC_except_table538
- GCC_except_table54
- GCC_except_table544
- GCC_except_table552
- GCC_except_table555
- GCC_except_table569
- GCC_except_table57
- GCC_except_table572
- GCC_except_table576
- GCC_except_table62
- GCC_except_table63
- GCC_except_table65
- GCC_except_table739
- GCC_except_table79
- GCC_except_table82
- OBJC_IVAR_$_TVPPlayerItem._audioSelectionIsAutomatic
- OBJC_IVAR_$_TVPPlayerItem._mediaItemLoader
- OBJC_IVAR_$_TVPPlayerItem._muted
- OBJC_IVAR_$_TVPPlayerItem._previousStatus
- OBJC_IVAR_$_TVPPlayerItem._savedManualAudioSelection
- OBJC_IVAR_$_TVPPlayerItem._scrubImageLoader
- _OBJC_CLASS_$_TVPPlayerItem
- _OBJC_METACLASS_$_AVPlayerItem
- _OBJC_METACLASS_$_TVPPlayerItem
- __23-[TVPPlayer invalidate]_block_invoke.400
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1010
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1012
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1013
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1014
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1024
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1033
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1039
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1046
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1053
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1058
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1064
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1074
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1078
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.757
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.763
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.769
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.773
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.777
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.781
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.787
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.790
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.806
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.809.cold.1
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.818
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.821
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.824
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.830
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.832
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.839
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.841
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.848
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.849
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.850
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.856
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.857
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.858
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.864
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.865
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.866
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.876
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.893
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.899
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.909
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.916
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.920
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.925
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.929
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.930
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.933
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.939
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.940
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.943
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.944
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.946
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.952
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.955
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.958
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.960
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.965
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.971
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.973
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.978
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.983
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.992
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.993
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.994
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.996
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.998
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.999
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1000
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1011
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1015
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1025
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1034
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1040
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1047
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1054
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1059
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1079
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.758
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.764
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.791
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.889
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.894
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.910
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.921
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.934
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.945
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.947
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.959
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.961
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.964
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.968
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.972
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.974
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.995
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1003
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1016
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1020
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1026
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1035
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1041
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1048
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1055
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1060
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1082
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.792
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.890
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.895
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.911
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.969
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.975
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1017
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1027
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1036
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1042
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1049
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1063
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1063.cold.1
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1063.cold.2
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1063.cold.3
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1063.cold.4
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1083
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.815
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.896
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.970
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.976
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1028
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1043
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1050
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1084
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_6.1029
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_6.1051
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_7.1030
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_7.1052
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_8.1031
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_9.1032
- __43-[TVPPlayer _currentPlayerItemDidChangeTo:]_block_invoke.609
- __48-[TVPPlayer _updateVideoViewsWithAVQueuePlayer:]_block_invoke.666
- __51-[TVPPlayer _integratedTimelineSnapshotsOutOfSync:]_block_invoke.620
- __53-[TVPPlayer _addPeriodicTimeObserverToAVQueuePlayer:]_block_invoke.534
- __56-[TVPPlayer changeToMediaAtIndex:reason:ignoreDelegate:]_block_invoke.428
- __56-[TVPPlayer changeToMediaAtIndex:reason:ignoreDelegate:]_block_invoke.429
- __58-[TVPPlayer _addPeriodicTimeObserverToIntegratedTimeline:]_block_invoke.537
- __58-[TVPPlayer _addPeriodicTimeObserverToIntegratedTimeline:]_block_invoke_2.538
- __58-[TVPPlayer changeMediaInDirection:reason:ignoreDelegate:]_block_invoke.417
- __58-[TVPPlayer changeMediaInDirection:reason:ignoreDelegate:]_block_invoke.424
- __60-[TVPPlayer observeValueForKeyPath:ofObject:change:context:]_block_invoke.411
- __OBJC_$_INSTANCE_METHODS_TVPPlayerItem
- __OBJC_$_INSTANCE_VARIABLES_TVPPlayerItem
- __OBJC_$_PROP_LIST_TVPPlayerItem
- __OBJC_CLASS_RO_$_TVPPlayerItem
- __OBJC_METACLASS_RO_$_TVPPlayerItem
- ___53-[TVPPlayer _addHighFrequencyTimeObserverIfNecessary]_block_invoke_3
- ___53-[TVPPlayer _addPeriodicTimeObserverToAVQueuePlayer:]_block_invoke
- ___54-[TVPPlayer _addBoundaryTimeObserversToAVQueuePlayer:]_block_invoke
- ___54-[TVPPlayer _addBoundaryTimeObserversToAVQueuePlayer:]_block_invoke_2
- ___54-[TVPPlayer _addBoundaryTimeObserversToAVQueuePlayer:]_block_invoke_3
- ___59-[TVPPlayer _removeBoundaryTimeObserversFromAVQueuePlayer:]_block_invoke
- ___70-[TVPPlayer _notifyOfBoundaryCrossingBetweenPreviousTime:updatedTime:]_block_invoke
- ___block_descriptor_40_e8_32s_e52_v32?0"NSUUID"8"TVPBoundaryTimeObserverInfo"16^B24l
- ___block_descriptor_80_e52_v32?0"NSUUID"8"TVPBoundaryTimeObserverInfo"16^B24l
- __block_literal_global.1062
- __block_literal_global.2076
- __block_literal_global.231
- __block_literal_global.434
- __block_literal_global.437
- __block_literal_global.623
- __block_literal_global.641
- __block_literal_global.643
- __block_literal_global.645
- __block_literal_global.949
- __os_feature_enabled_impl
- _objc_msgSend$_activePlayerItem
- _objc_msgSend$_activePlayerTimeControlStatus
- _objc_msgSend$_addBoundaryTimeObserversToAVQueuePlayer:
- _objc_msgSend$_addPeriodicTimeObserverToAVQueuePlayer:
- _objc_msgSend$_integratedTimelineEnabled
- _objc_msgSend$_removeBoundaryTimeObserversFromAVQueuePlayer:
- _objc_msgSend$_removePeriodicTimeObserverFromAVQueuePlayer:
- _objc_msgSend$audioSelectionIsAutomatic
- _objc_msgSend$mediaItemLoader
- _objc_msgSend$savedManualAudioSelection
- _objc_msgSend$setAudioSelectionIsAutomatic:
- _objc_msgSend$setMediaItemLoader:
- _objc_msgSend$setPreviousStatus:
- _objc_msgSend$setSavedManualAudioSelection:
- _objc_retainAutoreleaseReturnValue

```

## TVPlayback

> `/System/Library/PrivateFrameworks/TVPlayback.framework/Versions/A/TVPlayback`

```diff

-598.10.2.0.0
-  __TEXT.__text: 0x63f34
-  __TEXT.__auth_stubs: 0x630
-  __TEXT.__objc_methlist: 0x5608
+598.20.2.0.0
+  __TEXT.__text: 0x64cb0
+  __TEXT.__auth_stubs: 0x650
+  __TEXT.__objc_methlist: 0x56d0
   __TEXT.__const: 0x238
-  __TEXT.__cstring: 0x64ac
-  __TEXT.__oslogstring: 0x4824
-  __TEXT.__gcc_except_tab: 0x2350
-  __TEXT.__unwind_info: 0x14d0
-  __TEXT.__objc_classname: 0x70b
-  __TEXT.__objc_methname: 0x10c82
+  __TEXT.__cstring: 0x64d6
+  __TEXT.__oslogstring: 0x4988
+  __TEXT.__gcc_except_tab: 0x2354
+  __TEXT.__unwind_info: 0x1510
+  __TEXT.__objc_classname: 0x71e
+  __TEXT.__objc_methname: 0x10f1b
   __TEXT.__objc_methtype: 0x2023
-  __TEXT.__objc_stubs: 0xa460
-  __DATA_CONST.__got: 0x6d8
+  __TEXT.__objc_stubs: 0xa600
+  __DATA_CONST.__got: 0x6e0
   __DATA_CONST.__const: 0xca8
-  __DATA_CONST.__objc_classlist: 0x1c8
+  __DATA_CONST.__objc_classlist: 0x1d0
   __DATA_CONST.__objc_catlist: 0x80
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3930
+  __DATA_CONST.__objc_selrefs: 0x39a8
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x150
+  __DATA_CONST.__objc_superrefs: 0x158
   __DATA_CONST.__objc_arraydata: 0x10
-  __AUTH_CONST.__auth_got: 0x328
+  __AUTH_CONST.__auth_got: 0x338
+  __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x1d30
-  __AUTH_CONST.__cfstring: 0x6380
-  __AUTH_CONST.__objc_const: 0x8460
+  __AUTH_CONST.__cfstring: 0x63a0
+  __AUTH_CONST.__objc_const: 0x85b0
   __AUTH_CONST.__objc_intobj: 0x4e0
   __AUTH_CONST.__objc_arrayobj: 0x30
-  __AUTH.__objc_data: 0x780
-  __DATA.__objc_ivar: 0x668
-  __DATA.__data: 0x8c0
-  __DATA.__bss: 0xc8
+  __AUTH.__objc_data: 0x7d0
+  __DATA.__objc_ivar: 0x674
+  __DATA.__data: 0x8c8
+  __DATA.__bss: 0xd0
   __DATA_DIRTY.__objc_data: 0xa50
-  __DATA_DIRTY.__bss: 0x1d0
+  __DATA_DIRTY.__bss: 0x1e8
   __DATA_DIRTY.__common: 0x8
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 9D3246CF-4608-3574-90CC-4B5C860F55EE
-  Functions: 2051
-  Symbols:   5428
+  UUID: 2C07CA66-0D9F-3EF1-8C2D-2798FE4FBEEE
+  Functions: 2066
+  Symbols:   5476
   CStrings:  0
 
Symbols:
+ +[TVPRoutingManager sharedInstance]
+ -[TVPPlayer _avResourcePriority:]
+ -[TVPPlayer _tvpResourcePriority:]
+ -[TVPPlayer _updateSynchronizationForAVQueuePlayer:synchronizationIdentifier:]
+ -[TVPPlayer _updateSynchronizationForAVQueuePlayer:synchronizationIdentifier:].cold.1
+ -[TVPPlayer networkResourcePriority]
+ -[TVPPlayer setNetworkResourcePriority:]
+ -[TVPPlayer setSynchronizationIdentifier:]
+ -[TVPPlayer synchronizationIdentifier]
+ -[TVPRoutingManager .cxx_destruct]
+ -[TVPRoutingManager _updatePlaybackArbiterWithPlayer:]
+ -[TVPRoutingManager observeValueForKeyPath:ofObject:change:context:]
+ -[TVPRoutingManager preferredPlayer]
+ -[TVPRoutingManager setPreferredPlayer:]
+ GCC_except_table132
+ GCC_except_table138
+ GCC_except_table235
+ GCC_except_table241
+ GCC_except_table246
+ GCC_except_table251
+ GCC_except_table252
+ GCC_except_table254
+ GCC_except_table301
+ GCC_except_table333
+ GCC_except_table345
+ GCC_except_table372
+ GCC_except_table376
+ GCC_except_table393
+ GCC_except_table424
+ GCC_except_table425
+ GCC_except_table429
+ GCC_except_table435
+ GCC_except_table437
+ GCC_except_table438
+ GCC_except_table441
+ GCC_except_table447
+ GCC_except_table451
+ GCC_except_table456
+ GCC_except_table460
+ GCC_except_table465
+ GCC_except_table473
+ GCC_except_table475
+ GCC_except_table477
+ GCC_except_table504
+ GCC_except_table506
+ GCC_except_table509
+ GCC_except_table515
+ GCC_except_table524
+ GCC_except_table526
+ GCC_except_table529
+ GCC_except_table534
+ GCC_except_table538
+ GCC_except_table544
+ GCC_except_table552
+ GCC_except_table555
+ GCC_except_table567
+ GCC_except_table572
+ GCC_except_table576
+ GCC_except_table739
+ OBJC_IVAR_$_TVPPlayer._networkResourcePriority
+ OBJC_IVAR_$_TVPPlayer._synchronizationIdentifier
+ OBJC_IVAR_$_TVPRoutingManager._preferredPlayer
+ _OBJC_CLASS_$_AVPlaybackCoordinationMedium
+ _OBJC_CLASS_$_AVRoutingPlaybackArbiter
+ _OBJC_CLASS_$_TVPRoutingManager
+ _OBJC_METACLASS_$_TVPRoutingManager
+ _PlayerKVOContext
+ __23-[TVPPlayer invalidate]_block_invoke.400
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1012
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1013
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1014
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1018
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1023
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1024
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1033
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1039
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1046
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1053
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1058
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1064
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1074
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1078
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.757
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.763
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.769
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.773
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.777
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.781
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.785
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.790
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.809
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.809.cold.1
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.824
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.830
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.831
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.832
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.839
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.840
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.841
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.848
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.849
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.850
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.856
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.857
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.858
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.864
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.865
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.866
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.872
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.879
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.888
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.893
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.899
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.909
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.915
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.916
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.920
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.925
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.929
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.933
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.939
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.944
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.946
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.958
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.963
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.965
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.967
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.971
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.973
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.978
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.982
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.983
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.992
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.997
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.998
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.999
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1000
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1011
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1015
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1019
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1025
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1034
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1040
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1047
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1054
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1059
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1079
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.758
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.764
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.791
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.813
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.889
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.894
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.910
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.921
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.934
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.945
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.947
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.959
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.964
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.968
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.972
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.974
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.995
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1003
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1016
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1020
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1026
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1035
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1041
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1048
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1055
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1060
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1082
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.792
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.814
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.890
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.895
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.911
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.969
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.975
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1017
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1027
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1036
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1042
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1049
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1063
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1063.cold.1
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1063.cold.2
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1063.cold.3
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1063.cold.4
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1083
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.815
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.896
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.970
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.976
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1028
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1043
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1050
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1084
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_6.1029
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_6.1051
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_7.1030
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_7.1052
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_8.1031
+ __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_9.1032
+ __43-[TVPPlayer _currentPlayerItemDidChangeTo:]_block_invoke.609
+ __48-[TVPPlayer _updateVideoViewsWithAVQueuePlayer:]_block_invoke.666
+ __51-[TVPPlayer _integratedTimelineSnapshotsOutOfSync:]_block_invoke.620
+ __53-[TVPPlayer _addPeriodicTimeObserverToAVQueuePlayer:]_block_invoke.534
+ __56-[TVPPlayer changeToMediaAtIndex:reason:ignoreDelegate:]_block_invoke.428
+ __58-[TVPPlayer _addPeriodicTimeObserverToIntegratedTimeline:]_block_invoke.537
+ __58-[TVPPlayer _addPeriodicTimeObserverToIntegratedTimeline:]_block_invoke_2.538
+ __58-[TVPPlayer changeMediaInDirection:reason:ignoreDelegate:]_block_invoke.417
+ __58-[TVPPlayer changeMediaInDirection:reason:ignoreDelegate:]_block_invoke.424
+ __60-[TVPPlayer observeValueForKeyPath:ofObject:change:context:]_block_invoke.411
+ __OBJC_$_CLASS_METHODS_TVPRoutingManager
+ __OBJC_$_INSTANCE_METHODS_TVPRoutingManager
+ __OBJC_$_INSTANCE_VARIABLES_TVPRoutingManager
+ __OBJC_$_PROP_LIST_TVPRoutingManager
+ __OBJC_CLASS_RO_$_TVPRoutingManager
+ __OBJC_METACLASS_RO_$_TVPRoutingManager
+ ___35+[TVPRoutingManager sharedInstance]_block_invoke
+ ___chkstk_darwin
+ __block_literal_global.1062
+ __block_literal_global.2076
+ __block_literal_global.231
+ __block_literal_global.434
+ __block_literal_global.437
+ __block_literal_global.623
+ __block_literal_global.641
+ __block_literal_global.643
+ __block_literal_global.645
+ __block_literal_global.949
+ _dispatch_queue_attr_make_with_autorelease_frequency
+ _dispatch_queue_attr_make_with_qos_class
+ _objc_msgSend$_avResourcePriority:
+ _objc_msgSend$_tvpResourcePriority:
+ _objc_msgSend$_updatePlaybackArbiterWithPlayer:
+ _objc_msgSend$_updateSynchronizationForAVQueuePlayer:synchronizationIdentifier:
+ _objc_msgSend$connectedPlaybackCoordinators
+ _objc_msgSend$coordinateUsingCoordinationMedium:error:
+ _objc_msgSend$networkResourcePriority
+ _objc_msgSend$playbackCoordinationMedium
+ _objc_msgSend$preferredPlayer
+ _objc_msgSend$setNetworkResourcePriority:
+ _objc_msgSend$setPreferredParticipantForExternalPlayback:
+ _objc_msgSend$setPreferredParticipantForNonMixableAudioRoutes:
+ _objc_msgSend$sharedRoutingPlaybackArbiter
+ _objc_msgSend$synchronizationIdentifier
+ _updateSynchronizationForAVQueuePlayer:synchronizationIdentifier:.coordinatorMediums
- GCC_except_table125
- GCC_except_table131
- GCC_except_table228
- GCC_except_table231
- GCC_except_table232
- GCC_except_table234
- GCC_except_table244
- GCC_except_table247
- GCC_except_table294
- GCC_except_table326
- GCC_except_table338
- GCC_except_table365
- GCC_except_table369
- GCC_except_table386
- GCC_except_table410
- GCC_except_table418
- GCC_except_table422
- GCC_except_table423
- GCC_except_table427
- GCC_except_table428
- GCC_except_table431
- GCC_except_table433
- GCC_except_table444
- GCC_except_table449
- GCC_except_table453
- GCC_except_table458
- GCC_except_table466
- GCC_except_table468
- GCC_except_table470
- GCC_except_table497
- GCC_except_table499
- GCC_except_table502
- GCC_except_table508
- GCC_except_table517
- GCC_except_table519
- GCC_except_table522
- GCC_except_table527
- GCC_except_table531
- GCC_except_table537
- GCC_except_table545
- GCC_except_table548
- GCC_except_table560
- GCC_except_table562
- GCC_except_table565
- GCC_except_table731
- _OBJC_CLASS_$_AVPlayer
- __23-[TVPPlayer invalidate]_block_invoke.401
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1007
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1009
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1011
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1015
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1020
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1021
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1030
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1036
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1043
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1050
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1055
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1061
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1071
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.1075
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.754
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.760
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.766
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.770
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.774
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.778
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.782
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.784
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.803
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.806.cold.1
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.815
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.827
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.828
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.829
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.836
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.837
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.838
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.845
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.846
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.847
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.853
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.854
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.855
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.861
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.862
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.863
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.869
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.873
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.885
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.890
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.896
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.906
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.912
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.913
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.917
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.922
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.926
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.927
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.934
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.936
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.941
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.949
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.957
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.962
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.964
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.968
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.970
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.975
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.976
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.980
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.989
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.990
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.991
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke.995
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1008
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1012
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1016
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1022
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1031
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1037
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1044
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1051
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1056
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.1076
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.755
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.761
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.788
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.810
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.886
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.891
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.907
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.918
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.931
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.942
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.944
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.956
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.958
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.965
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.969
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.971
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.992
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_2.997
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1000
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1013
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1017
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1023
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1032
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1038
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1045
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1052
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1057
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.1079
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.789
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.811
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.887
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.892
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.908
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.966
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_3.972
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1014
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1024
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1033
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1039
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1046
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1060
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1060.cold.1
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1060.cold.2
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1060.cold.3
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1060.cold.4
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.1080
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.812
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.893
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.967
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_4.973
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1025
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1040
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1047
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_5.1081
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_6.1026
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_6.1048
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_7.1027
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_7.1049
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_8.1028
- __42-[TVPPlayer _registerStateMachineHandlers]_block_invoke_9.1029
- __43-[TVPPlayer _currentPlayerItemDidChangeTo:]_block_invoke.606
- __48-[TVPPlayer _updateVideoViewsWithAVQueuePlayer:]_block_invoke.663
- __51-[TVPPlayer _integratedTimelineSnapshotsOutOfSync:]_block_invoke.617
- __53-[TVPPlayer _addPeriodicTimeObserverToAVQueuePlayer:]_block_invoke.531
- __56-[TVPPlayer changeToMediaAtIndex:reason:ignoreDelegate:]_block_invoke.430
- __58-[TVPPlayer _addPeriodicTimeObserverToIntegratedTimeline:]_block_invoke.534
- __58-[TVPPlayer _addPeriodicTimeObserverToIntegratedTimeline:]_block_invoke_2.535
- __58-[TVPPlayer changeMediaInDirection:reason:ignoreDelegate:]_block_invoke.418
- __58-[TVPPlayer changeMediaInDirection:reason:ignoreDelegate:]_block_invoke.425
- __60-[TVPPlayer observeValueForKeyPath:ofObject:change:context:]_block_invoke.412
- __block_literal_global.1059
- __block_literal_global.2059
- __block_literal_global.232
- __block_literal_global.435
- __block_literal_global.438
- __block_literal_global.620
- __block_literal_global.638
- __block_literal_global.640
- __block_literal_global.642
- __block_literal_global.946
- _objc_msgSend$setSupportsSharedNetworkCoordination:

```

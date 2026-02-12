## AVFCore

> `/System/Library/PrivateFrameworks/AVFCore.framework/Versions/A/AVFCore`

```diff

-2390.10.1.0.0
-  __TEXT.__text: 0x1ab7d8
-  __TEXT.__auth_stubs: 0x3900
-  __TEXT.__objc_methlist: 0x1afcc
-  __TEXT.__const: 0x1efc
-  __TEXT.__gcc_except_tab: 0x669c
-  __TEXT.__cstring: 0x24891
-  __TEXT.__oslogstring: 0x3b27
+2395.6.5.1.0
+  __TEXT.__text: 0x1ac634
+  __TEXT.__auth_stubs: 0x3980
+  __TEXT.__objc_methlist: 0x1b014
+  __TEXT.__const: 0x1f0c
+  __TEXT.__gcc_except_tab: 0x66dc
+  __TEXT.__cstring: 0x24a01
+  __TEXT.__oslogstring: 0x3e3a
   __TEXT.__ustring: 0x18
   __TEXT.__swift5_typeref: 0x422
   __TEXT.__constg_swiftt: 0x290

   __TEXT.__swift5_proto: 0x6c
   __TEXT.__swift5_types: 0x48
   __TEXT.__swift5_capture: 0x60
-  __TEXT.__unwind_info: 0x9230
+  __TEXT.__unwind_info: 0x9260
   __TEXT.__objc_classname: 0x5f4a
-  __TEXT.__objc_methname: 0x35ede
-  __TEXT.__objc_methtype: 0x9f63
-  __TEXT.__objc_stubs: 0x1fea0
-  __DATA_CONST.__got: 0x4508
+  __TEXT.__objc_methname: 0x36002
+  __TEXT.__objc_methtype: 0x9f95
+  __TEXT.__objc_stubs: 0x1ff80
+  __DATA_CONST.__got: 0x4510
   __DATA_CONST.__const: 0x3228
   __DATA_CONST.__objc_classlist: 0x11d0
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x1d0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xa9f0
+  __DATA_CONST.__objc_selrefs: 0xaa20
   __DATA_CONST.__objc_protorefs: 0x50
   __DATA_CONST.__objc_superrefs: 0xd20
   __DATA_CONST.__objc_arraydata: 0x300
-  __AUTH_CONST.__auth_got: 0x1c90
+  __AUTH_CONST.__auth_got: 0x1cd0
   __AUTH_CONST.__auth_ptr: 0x110
   __AUTH_CONST.__const: 0x3a50
-  __AUTH_CONST.__cfstring: 0x198e0
-  __AUTH_CONST.__objc_const: 0x30a28
+  __AUTH_CONST.__cfstring: 0x19940
+  __AUTH_CONST.__objc_const: 0x30a78
   __AUTH_CONST.__objc_intobj: 0x258
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_arrayobj: 0x348
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0x7c90
   __AUTH.__data: 0x1d8
-  __DATA.__objc_ivar: 0x2570
+  __DATA.__objc_ivar: 0x2578
   __DATA.__data: 0x1740
   __DATA.__crash_info: 0x148
   __DATA.__common: 0x160

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 1920E14F-17D0-3414-BB07-B9F58E5C4F4C
-  Functions: 11349
-  Symbols:   27634
+  UUID: 7A9C0F13-EFF2-3745-9416-CF3425E19749
+  Functions: 11360
+  Symbols:   27665
   CStrings:  0
 
Symbols:
+ -[AVPlaybackCoordinationMedium _lockedSeeksEnabled]
+ -[AVPlaybackCoordinationMedium attachVideoTargetsForSynchronization:videoTargets:]
+ -[AVPlaybackCoordinationMedium startCoordinatingVideoTargetsForSynchronization]
+ -[AVPlayer _attachVideoLayersAndTargetsToCoordinationMedium]
+ -[AVPlayer _setupVideoLayersAndTargetsForPresentationStateWithCoordinationMedium:]
+ -[AVPlayerPlaybackCoordinator localParticipantUUIDString]
+ GCC_except_table133
+ GCC_except_table159
+ GCC_except_table187
+ GCC_except_table201
+ GCC_except_table221
+ GCC_except_table226
+ GCC_except_table234
+ GCC_except_table385
+ GCC_except_table395
+ GCC_except_table403
+ GCC_except_table405
+ GCC_except_table422
+ GCC_except_table431
+ GCC_except_table432
+ GCC_except_table438
+ GCC_except_table445
+ GCC_except_table455
+ GCC_except_table464
+ GCC_except_table475
+ GCC_except_table480
+ GCC_except_table485
+ GCC_except_table487
+ GCC_except_table492
+ GCC_except_table497
+ GCC_except_table505
+ GCC_except_table510
+ GCC_except_table512
+ GCC_except_table514
+ GCC_except_table519
+ GCC_except_table525
+ GCC_except_table536
+ GCC_except_table566
+ GCC_except_table568
+ GCC_except_table576
+ GCC_except_table581
+ GCC_except_table590
+ GCC_except_table595
+ GCC_except_table597
+ GCC_except_table606
+ GCC_except_table617
+ GCC_except_table618
+ GCC_except_table622
+ GCC_except_table630
+ GCC_except_table632
+ GCC_except_table638
+ GCC_except_table649
+ GCC_except_table659
+ GCC_except_table661
+ GCC_except_table663
+ GCC_except_table678
+ GCC_except_table680
+ GCC_except_table682
+ GCC_except_table690
+ GCC_except_table697
+ GCC_except_table702
+ GCC_except_table725
+ GCC_except_table730
+ GCC_except_table735
+ GCC_except_table753
+ GCC_except_table88
+ OBJC_IVAR_$_AVHUDStringGenerator._currentDate
+ OBJC_IVAR_$_AVPlaybackCoordinationMedium._videoTargetsSynchronizer
+ _CMAudioFormatDescriptionGetRichestDecodableFormatAndChannelLayout
+ _FigParticipantStateDictionaryGetStateLoggingIdentifier
+ _FigTimelineStateDictionaryGetStateVideoTargetSynchronizationIdentifier
+ _FigVideoTargetConfigurationSynchronizerAbortCurrentSynchronization
+ _FigVideoTargetConfigurationSynchronizerCoordinateAndCopySynchronizationID
+ _FigVideoTargetConfigurationSynchronizerCopyCurrentSynchronizationID
+ _FigVideoTargetConfigurationSynchronizerCreate
+ _FigVideoTargetConfigurationSynchronizerUpdateTargets
+ __62-[AVPlayer(AVPlayerLocalCoplayback) setLocalCoplaybackVolume:]_block_invoke.1253
+ __91-[AVPlayer(AVPlayerRoutingPlaybackArbitrationSupport) _setNonMixableAudioPriorityInternal:]_block_invoke.1168
+ __91-[AVPlayer(AVPlayerTaggedBufferOutputSupport) setVideoOutput:withOwningTaggedBufferOutput:]_block_invoke.1094
+ ___57-[AVPlayerPlaybackCoordinator localParticipantUUIDString]_block_invoke
+ ___60-[AVPlayer _attachVideoLayersAndTargetsToCoordinationMedium]_block_invoke
+ ___79-[AVPlaybackCoordinationMedium startCoordinatingVideoTargetsForSynchronization]_block_invoke
+ ___82-[AVPlaybackCoordinationMedium attachVideoTargetsForSynchronization:videoTargets:]_block_invoke
+ __avplayer_fpNotificationCallback_block_invoke.1306
+ __avplayer_fpNotificationCallback_block_invoke.1307
+ __block_literal_global.1281
+ __block_literal_global.1375
+ _kFigPlaybackItemSetTimeOption_VideoTargetSynchronizationIdentifier
+ _objc_msgSend$_attachVideoLayersAndTargetsToCoordinationMedium
+ _objc_msgSend$_lockedSeeksEnabled
+ _objc_msgSend$_setupVideoLayersAndTargetsForPresentationStateWithCoordinationMedium:
+ _objc_msgSend$attachVideoTargetsForSynchronization:videoTargets:
+ _objc_msgSend$currentDate
+ _objc_msgSend$localParticipantUUIDString
+ _objc_msgSend$startCoordinatingVideoTargetsForSynchronization
- GCC_except_table148
- GCC_except_table152
- GCC_except_table199
- GCC_except_table213
- GCC_except_table224
- GCC_except_table392
- GCC_except_table417
- GCC_except_table419
- GCC_except_table426
- GCC_except_table428
- GCC_except_table433
- GCC_except_table435
- GCC_except_table439
- GCC_except_table463
- GCC_except_table477
- GCC_except_table482
- GCC_except_table484
- GCC_except_table499
- GCC_except_table504
- GCC_except_table509
- GCC_except_table511
- GCC_except_table513
- GCC_except_table522
- GCC_except_table533
- GCC_except_table541
- GCC_except_table545
- GCC_except_table565
- GCC_except_table569
- GCC_except_table573
- GCC_except_table578
- GCC_except_table580
- GCC_except_table582
- GCC_except_table587
- GCC_except_table592
- GCC_except_table594
- GCC_except_table596
- GCC_except_table612
- GCC_except_table614
- GCC_except_table635
- GCC_except_table643
- GCC_except_table650
- GCC_except_table656
- GCC_except_table658
- GCC_except_table670
- GCC_except_table672
- GCC_except_table679
- GCC_except_table687
- GCC_except_table689
- GCC_except_table699
- GCC_except_table732
- GCC_except_table734
- GCC_except_table739
- GCC_except_table750
- __62-[AVPlayer(AVPlayerLocalCoplayback) setLocalCoplaybackVolume:]_block_invoke.1251
- __91-[AVPlayer(AVPlayerRoutingPlaybackArbitrationSupport) _setNonMixableAudioPriorityInternal:]_block_invoke.1166
- __91-[AVPlayer(AVPlayerTaggedBufferOutputSupport) setVideoOutput:withOwningTaggedBufferOutput:]_block_invoke.1092
- __avplayer_fpNotificationCallback_block_invoke.1304
- __avplayer_fpNotificationCallback_block_invoke.1305
- __block_literal_global.1279
- __block_literal_global.1373

```

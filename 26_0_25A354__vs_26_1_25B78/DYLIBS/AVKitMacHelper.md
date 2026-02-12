## AVKitMacHelper

> `/System/Library/PrivateFrameworks/AVKitMacHelper.framework/Versions/A/AVKitMacHelper`

```diff

-1270.77.5.4.0
-  __TEXT.__text: 0x60da0
+1300.10.5.3.0
+  __TEXT.__text: 0x61e10
   __TEXT.__auth_stubs: 0xa80
-  __TEXT.__objc_methlist: 0x74e4
+  __TEXT.__objc_methlist: 0x7604
   __TEXT.__const: 0x340
-  __TEXT.__cstring: 0x4990
+  __TEXT.__cstring: 0x49e7
   __TEXT.__constg_swiftt: 0xa8
   __TEXT.__swift5_typeref: 0x32
   __TEXT.__swift5_fieldmd: 0x30
   __TEXT.__swift5_types: 0xc
-  __TEXT.__gcc_except_tab: 0x5b0
-  __TEXT.__oslogstring: 0x11d4
-  __TEXT.__unwind_info: 0x1620
-  __TEXT.__objc_classname: 0x114f
-  __TEXT.__objc_methname: 0x15284
-  __TEXT.__objc_methtype: 0x42bc
-  __TEXT.__objc_stubs: 0xde60
-  __DATA_CONST.__got: 0x698
+  __TEXT.__gcc_except_tab: 0x5c4
+  __TEXT.__oslogstring: 0x1205
+  __TEXT.__unwind_info: 0x1648
+  __TEXT.__objc_classname: 0x1170
+  __TEXT.__objc_methname: 0x155c2
+  __TEXT.__objc_methtype: 0x42ec
+  __TEXT.__objc_stubs: 0xe000
+  __DATA_CONST.__got: 0x6b0
   __DATA_CONST.__const: 0x420
-  __DATA_CONST.__objc_classlist: 0x318
+  __DATA_CONST.__objc_classlist: 0x320
   __DATA_CONST.__objc_catlist: 0x50
   __DATA_CONST.__objc_protolist: 0x1b8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4788
+  __DATA_CONST.__objc_selrefs: 0x4818
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x230
   __DATA_CONST.__objc_arraydata: 0x98
   __AUTH_CONST.__auth_got: 0x550
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0xfb0
-  __AUTH_CONST.__cfstring: 0x3c00
-  __AUTH_CONST.__objc_const: 0xd3a0
+  __AUTH_CONST.__const: 0x1000
+  __AUTH_CONST.__cfstring: 0x3c20
+  __AUTH_CONST.__objc_const: 0xd5e8
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_floatobj: 0x30
   __AUTH_CONST.__objc_doubleobj: 0x70
   __AUTH_CONST.__objc_intobj: 0xa8
-  __AUTH.__objc_data: 0x1f10
+  __AUTH.__objc_data: 0x1f60
   __AUTH.__data: 0xe8
-  __DATA.__objc_ivar: 0xad0
+  __DATA.__objc_ivar: 0xaf0
   __DATA.__data: 0x1580
   __DATA.__bss: 0x100
   __DATA_DIRTY.__objc_data: 0x50

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: D98C13EA-61D8-3D0D-8941-CE9B730ACAB2
-  Functions: 2161
-  Symbols:   6318
+  UUID: 925286AE-6F02-341C-A9D3-4E27F5F5E08C
+  Functions: 2183
+  Symbols:   6375
   CStrings:  0
 
Symbols:
+ +[AVPlayerControlsConfigurator defaultConfigurator]
+ +[AVPlayerControlsConfigurator floatingControlsConfigurator]
+ +[AVPlayerControlsConfigurator inlineControlsConfigurator]
+ +[NSColor(AVAdditions) avkit_floatingControlsSecondaryControlColor]
+ -[AVAuxiliaryControlsView buttonConfigurator]
+ -[AVAuxiliaryControlsView setButtonConfigurator:]
+ -[AVFloatingPlaybackControlsViewController controlsConfigurator]
+ -[AVFullscreenPlayerMacHelper _updateDynamicRangeIfNeeded]
+ -[AVFullscreenPlayerMacHelper preferredDisplayDynamicRange]
+ -[AVFullscreenPlayerMacHelper setPreferredDisplayDynamicRange:]
+ -[AVPlayerControlsConfigurator .cxx_destruct]
+ -[AVPlayerControlsConfigurator configureRoutePicker:]
+ -[AVPlayerControlsConfigurator configuredSymbolForImageName:]
+ -[AVPlayerControlsConfigurator fontStyle]
+ -[AVPlayerControlsConfigurator initWithTintColor:fontStyle:symbolScale:]
+ -[AVPlayerControlsConfigurator setFontStyle:]
+ -[AVPlayerControlsConfigurator setSymbolScale:]
+ -[AVPlayerControlsConfigurator setTintColor:]
+ -[AVPlayerControlsConfigurator symbolScale]
+ -[AVPlayerControlsConfigurator tintColor]
+ -[AVPlayerControlsViewController controlsConfigurator]
+ -[AVRoutePickerViewMacHelper _repositionPopoverIfShown]
+ -[AVVolumeControlSlider setVolumeButtonTintColor:]
+ -[AVVolumeControlSlider volumeButtonTintColor]
+ GCC_except_table1007
+ GCC_except_table1016
+ GCC_except_table1035
+ GCC_except_table1037
+ GCC_except_table1048
+ GCC_except_table1076
+ GCC_except_table1113
+ GCC_except_table1160
+ GCC_except_table1237
+ GCC_except_table1241
+ GCC_except_table1245
+ GCC_except_table1247
+ GCC_except_table1424
+ GCC_except_table1795
+ GCC_except_table1800
+ GCC_except_table1811
+ GCC_except_table1849
+ GCC_except_table1953
+ GCC_except_table2007
+ GCC_except_table2059
+ GCC_except_table2061
+ GCC_except_table2063
+ GCC_except_table2077
+ GCC_except_table372
+ GCC_except_table385
+ GCC_except_table391
+ GCC_except_table464
+ GCC_except_table533
+ GCC_except_table642
+ GCC_except_table996
+ OBJC_IVAR_$_AVAuxiliaryControlsView._buttonConfigurator
+ OBJC_IVAR_$_AVFullscreenPlayerMacHelper._preferredDisplayDynamicRange
+ OBJC_IVAR_$_AVPlayerControlsConfigurator._fontStyle
+ OBJC_IVAR_$_AVPlayerControlsConfigurator._symbolScale
+ OBJC_IVAR_$_AVPlayerControlsConfigurator._tintColor
+ OBJC_IVAR_$_AVPlayerControlsViewController._isScrubbingObservationToken
+ OBJC_IVAR_$_AVRoutePickerViewMacHelper._currentHostWindow
+ OBJC_IVAR_$_AVVolumeControlSlider._volumeButtonTintColor
+ _CADynamicRangeConstrainedHigh
+ _CADynamicRangeHigh
+ _CADynamicRangeStandard
+ _CommonInit.3132
+ _OBJC_$_PROP_LIST_AVFullscreenPlayerMacHelper.349
+ _OBJC_$_PROP_LIST_AVPictureInPictureControllerMacHelper.186
+ _OBJC_$_PROP_LIST_AVRoutePickerViewMacHelper.113
+ _OBJC_CLASS_$_AVPlayerControlsConfigurator
+ _OBJC_METACLASS_$_AVPlayerControlsConfigurator
+ __102-[AVFloatingPlaybackControlsViewController _animateViewsIfNeeded:toHiddenState:withCompletionHandler:]_block_invoke.33
+ __63-[AVAuxiliaryControlsView _updateMaxControlsShownCountFrom:to:]_block_invoke.29
+ __74-[AVPlayerControlsViewController updateRateForIntegerValue:scanDirection:]_block_invoke.78
+ __85-[AVFloatingPlaybackControlsViewController _updateAuxiliaryControlsViewStateIfNeeded]_block_invoke.35
+ __85-[AVFloatingPlaybackControlsViewController _updatePlaybackControlsVisibilityIfNeeded]_block_invoke.40
+ __OBJC_$_CLASS_METHODS_AVPlayerControlsConfigurator
+ __OBJC_$_INSTANCE_METHODS_AVPlayerControlsConfigurator
+ __OBJC_$_INSTANCE_VARIABLES_AVPlayerControlsConfigurator
+ __OBJC_$_PROP_LIST_AVPlayerControlsConfigurator
+ __OBJC_CLASS_RO_$_AVPlayerControlsConfigurator
+ __OBJC_METACLASS_RO_$_AVPlayerControlsConfigurator
+ __PROPERTIES_AVGlassVolumeSlider
+ ___77-[AVPlayerControlsViewController _updatePlayerControllerObservationsIfNeeded]_block_invoke_11
+ ___block_descriptor_40_e8_32w_e42_v44?0B8{CGRect={CGPoint=dd}{CGSize=dd}}12l
+ __block_literal_global.1066
+ __block_literal_global.11
+ __block_literal_global.1270
+ __block_literal_global.13
+ __block_literal_global.153
+ __block_literal_global.158
+ __block_literal_global.16.6973
+ __block_literal_global.163
+ __block_literal_global.182
+ __block_literal_global.188
+ __block_literal_global.193
+ __block_literal_global.198
+ __block_literal_global.203
+ __block_literal_global.208
+ __block_literal_global.213
+ __block_literal_global.218
+ __block_literal_global.223
+ __block_literal_global.2271
+ __block_literal_global.231
+ __block_literal_global.236
+ __block_literal_global.241
+ __block_literal_global.246
+ __block_literal_global.27
+ __block_literal_global.2918
+ __block_literal_global.3402
+ __block_literal_global.3600
+ __block_literal_global.3764
+ __block_literal_global.3971
+ __block_literal_global.4374
+ __block_literal_global.4649
+ __block_literal_global.4775
+ __block_literal_global.5044
+ __block_literal_global.5152
+ __block_literal_global.6171
+ __block_literal_global.6332
+ __block_literal_global.6439
+ __block_literal_global.661
+ __block_literal_global.6955
+ __block_literal_global.7
+ __block_literal_global.75
+ __block_literal_global.9
+ _highVolumeImage.createHighVolumeImageOnce.6165
+ _lowVolumeImage.createLowVolumeImageOnce.6168
+ _mediumVolumeImage.createMediumVolumeImageOnce.6167
+ _minVolumeImage.createMinVolumeImageOnce.6169
+ _mutedImage.createMutedImageOnce.6170
+ _objc_msgSend$_repositionPopoverIfShown
+ _objc_msgSend$avkit_floatingControlsSecondaryControlColor
+ _objc_msgSend$buttonConfigurator
+ _objc_msgSend$configureRoutePicker:
+ _objc_msgSend$configuredSymbolForImageName:
+ _objc_msgSend$constrainedHDREnabled
+ _objc_msgSend$controlsConfigurator
+ _objc_msgSend$defaultConfigurator
+ _objc_msgSend$floatingControlsConfigurator
+ _objc_msgSend$fontStyle
+ _objc_msgSend$initWithTintColor:fontStyle:symbolScale:
+ _objc_msgSend$isScrubbing
+ _objc_msgSend$setButtonConfigurator:
+ _objc_msgSend$setPreferredDynamicRange:
+ _objc_msgSend$setVolumeButtonTintColor:
+ _objc_msgSend$symbolScale
+ _objc_msgSend$tintColor
+ _objc_msgSend$volumeButtonTintColor
- -[AVFloatingPlaybackControlsViewController _setUpAuxiliaryControlsView]
- -[AVFloatingPlaybackControlsViewController _setUpAuxiliaryControls]
- -[AVFloatingPlaybackControlsViewController _setUpObservations]
- GCC_except_table1004
- GCC_except_table1013
- GCC_except_table1032
- GCC_except_table1034
- GCC_except_table1042
- GCC_except_table1073
- GCC_except_table1110
- GCC_except_table1157
- GCC_except_table1234
- GCC_except_table1238
- GCC_except_table1242
- GCC_except_table1244
- GCC_except_table1421
- GCC_except_table1774
- GCC_except_table1779
- GCC_except_table1790
- GCC_except_table1828
- GCC_except_table1932
- GCC_except_table1986
- GCC_except_table2040
- GCC_except_table2042
- GCC_except_table2056
- GCC_except_table371
- GCC_except_table384
- GCC_except_table390
- GCC_except_table462
- GCC_except_table529
- GCC_except_table640
- GCC_except_table993
- _CommonInit.3134
- _OBJC_$_PROP_LIST_AVFullscreenPlayerMacHelper.339
- _OBJC_$_PROP_LIST_AVPictureInPictureControllerMacHelper.184
- _OBJC_$_PROP_LIST_AVRoutePickerViewMacHelper.109
- __102-[AVFloatingPlaybackControlsViewController _animateViewsIfNeeded:toHiddenState:withCompletionHandler:]_block_invoke.32
- __63-[AVAuxiliaryControlsView _updateMaxControlsShownCountFrom:to:]_block_invoke.28
- __74-[AVPlayerControlsViewController updateRateForIntegerValue:scanDirection:]_block_invoke.77
- __85-[AVFloatingPlaybackControlsViewController _updateAuxiliaryControlsViewStateIfNeeded]_block_invoke.34
- __85-[AVFloatingPlaybackControlsViewController _updatePlaybackControlsVisibilityIfNeeded]_block_invoke.39
- __block_literal_global.10
- __block_literal_global.1056
- __block_literal_global.12.4093
- __block_literal_global.1253
- __block_literal_global.152
- __block_literal_global.157.5094
- __block_literal_global.16.6966
- __block_literal_global.162
- __block_literal_global.181
- __block_literal_global.187
- __block_literal_global.192
- __block_literal_global.197.505
- __block_literal_global.202
- __block_literal_global.207
- __block_literal_global.212
- __block_literal_global.217
- __block_literal_global.225
- __block_literal_global.2250
- __block_literal_global.230
- __block_literal_global.235
- __block_literal_global.240
- __block_literal_global.26
- __block_literal_global.2917
- __block_literal_global.3405
- __block_literal_global.3601
- __block_literal_global.3763
- __block_literal_global.3977
- __block_literal_global.4414
- __block_literal_global.4712
- __block_literal_global.4840
- __block_literal_global.5093
- __block_literal_global.5204
- __block_literal_global.6
- __block_literal_global.6167
- __block_literal_global.6328
- __block_literal_global.6434
- __block_literal_global.653
- __block_literal_global.6948
- __block_literal_global.75.4666
- __block_literal_global.8
- _highVolumeImage.createHighVolumeImageOnce.6161
- _lowVolumeImage.createLowVolumeImageOnce.6164
- _makeTimelineControl
- _mediumVolumeImage.createMediumVolumeImageOnce.6163
- _minVolumeImage.createMinVolumeImageOnce.6165
- _mutedImage.createMutedImageOnce.6166
- _objc_msgSend$_setUpAuxiliaryControls
- _objc_msgSend$_setUpAuxiliaryControlsView
- _objc_msgSend$_setUpObservations
- _objc_msgSend$_setUpPlaybackControls
- _objc_msgSend$leadingSliderControlsSpacing

```

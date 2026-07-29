## AVKitMacHelper

> `/System/Library/PrivateFrameworks/AVKitMacHelper.framework/Versions/A/AVKitMacHelper`

```diff

-1315.4.1.0.0
-  __TEXT.__text: 0x61e10
-  __TEXT.__auth_stubs: 0xa80
-  __TEXT.__objc_methlist: 0x7604
-  __TEXT.__const: 0x340
-  __TEXT.__cstring: 0x49e7
+1320.19.1.0.0
+  __TEXT.__text: 0x681a0
+  __TEXT.__auth_stubs: 0xdd0
+  __TEXT.__objc_methlist: 0x798c
+  __TEXT.__const: 0x370
+  __TEXT.__cstring: 0x4ca5
+  __TEXT.__swift5_typeref: 0xa0
+  __TEXT.__oslogstring: 0x13c3
+  __TEXT.__swift5_capture: 0x14
   __TEXT.__constg_swiftt: 0xa8
-  __TEXT.__swift5_typeref: 0x32
   __TEXT.__swift5_fieldmd: 0x30
   __TEXT.__swift5_types: 0xc
-  __TEXT.__gcc_except_tab: 0x5c4
-  __TEXT.__oslogstring: 0x1205
-  __TEXT.__unwind_info: 0x1648
-  __TEXT.__objc_classname: 0x1170
-  __TEXT.__objc_methname: 0x155c2
-  __TEXT.__objc_methtype: 0x42ec
-  __TEXT.__objc_stubs: 0xe000
-  __DATA_CONST.__got: 0x6b0
-  __DATA_CONST.__const: 0x420
-  __DATA_CONST.__objc_classlist: 0x320
+  __TEXT.__gcc_except_tab: 0x594
+  __TEXT.__unwind_info: 0x1970
+  __TEXT.__objc_classname: 0x12de
+  __TEXT.__objc_methname: 0x160c8
+  __TEXT.__objc_methtype: 0x46ca
+  __TEXT.__objc_stubs: 0xe520
+  __DATA_CONST.__got: 0x6f0
+  __DATA_CONST.__const: 0x440
+  __DATA_CONST.__objc_classlist: 0x328
   __DATA_CONST.__objc_catlist: 0x50
-  __DATA_CONST.__objc_protolist: 0x1b8
+  __DATA_CONST.__objc_protolist: 0x1f8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4818
-  __DATA_CONST.__objc_protorefs: 0x18
+  __DATA_CONST.__objc_selrefs: 0x4a28
+  __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x230
   __DATA_CONST.__objc_arraydata: 0x98
-  __AUTH_CONST.__auth_got: 0x550
-  __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x1000
-  __AUTH_CONST.__cfstring: 0x3c20
-  __AUTH_CONST.__objc_const: 0xd5e8
+  __AUTH_CONST.__auth_got: 0x6f8
+  __AUTH_CONST.__auth_ptr: 0x28
+  __AUTH_CONST.__const: 0x1098
+  __AUTH_CONST.__cfstring: 0x3ca0
+  __AUTH_CONST.__objc_const: 0xda10
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_floatobj: 0x30
   __AUTH_CONST.__objc_doubleobj: 0x70
   __AUTH_CONST.__objc_intobj: 0xa8
-  __AUTH.__objc_data: 0x1f60
-  __AUTH.__data: 0xe8
-  __DATA.__objc_ivar: 0xaf0
-  __DATA.__data: 0x1580
+  __AUTH.__objc_data: 0x1fd0
+  __AUTH.__data: 0x118
+  __DATA.__objc_ivar: 0xb0c
+  __DATA.__data: 0x1828
   __DATA.__bss: 0x100
+  __DATA.__common: 0xc0
   __DATA_DIRTY.__objc_data: 0x50
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/AVRouting.framework/Versions/A/AVRouting

   - /System/Library/Frameworks/CoreText.framework/Versions/A/CoreText
   - /System/Library/Frameworks/CoreVideo.framework/Versions/A/CoreVideo
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
+  - /System/Library/Frameworks/MediaAccessibility.framework/Versions/A/MediaAccessibility
   - /System/Library/Frameworks/QuartzCore.framework/Versions/A/QuartzCore
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/PrivateFrameworks/AVKitCore.framework/Versions/A/AVKitCore

   - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftQuartzCore.dylib
+  - /usr/lib/swift/libswiftSpatial.dylib
   - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: EE24AA0A-8DC9-36A4-93D6-EA470285E802
-  Functions: 2183
-  Symbols:   6375
+  UUID: A7FDEDB2-3A5B-3AB2-8921-552296625E94
+  Functions: 2290
+  Symbols:   6534
   CStrings:  0
 
Symbols:
+ -[AVDesktopPlayerViewContentView _playerLayer]
+ -[AVDesktopPlayerViewContentView playerControlsViewControllerHideMediaOptionPreview:]
+ -[AVDesktopPlayerViewContentView playerControlsViewControllerShowMediaOptionPreview:option:]
+ -[AVFullscreenPlayerMacHelper mediaOptionsController]
+ -[AVFullscreenPlayerMacHelper setMediaOptionsController:]
+ -[AVPlayerControlsViewController _hasLegibleMediaOptions]
+ -[AVPlayerControlsViewController _updateAudibleMediaSelectionButtonInclusionStateIfNeeded]
+ -[AVPlayerControlsViewController _updateLegibleMediaSelectionButtonInclusionStateIfNeeded]
+ -[AVPlayerControlsViewController audibleMediaSelectionButtonPressed:]
+ -[AVPlayerControlsViewController audibleMediaSelectionButton]
+ -[AVPlayerControlsViewController legibleMediaOptionsMenu]
+ -[AVPlayerControlsViewController legibleMediaSelectionButtonPressed:]
+ -[AVPlayerControlsViewController legibleMediaSelectionButton]
+ -[AVPlayerControlsViewController mediaOptionPreviewDelegate]
+ -[AVPlayerControlsViewController mediaOptionsController:didChangeMediaOptionsForType:subtype:]
+ -[AVPlayerControlsViewController mediaOptionsController:didChangeSelectedOption:withReason:]
+ -[AVPlayerControlsViewController mediaOptionsController]
+ -[AVPlayerControlsViewController mediaOptionsMenuBuilderDidFinishHover:]
+ -[AVPlayerControlsViewController mediaOptionsMenuBuilderDidHoverStyle:option:]
+ -[AVPlayerControlsViewController setAudibleMediaSelectionButton:]
+ -[AVPlayerControlsViewController setLegibleMediaSelectionButton:]
+ -[AVPlayerControlsViewController setMediaOptionPreviewDelegate:]
+ -[AVPlayerControlsViewController setMediaOptionsController:]
+ GCC_except_table1018
+ GCC_except_table1029
+ GCC_except_table1038
+ GCC_except_table1057
+ GCC_except_table1059
+ GCC_except_table1067
+ GCC_except_table1070
+ GCC_except_table1098
+ GCC_except_table1135
+ GCC_except_table1182
+ GCC_except_table1259
+ GCC_except_table1263
+ GCC_except_table1267
+ GCC_except_table1269
+ GCC_except_table1446
+ GCC_except_table1819
+ GCC_except_table1824
+ GCC_except_table1835
+ GCC_except_table1873
+ GCC_except_table1977
+ GCC_except_table2031
+ GCC_except_table2083
+ GCC_except_table2085
+ GCC_except_table2087
+ GCC_except_table2101
+ GCC_except_table298
+ GCC_except_table387
+ GCC_except_table403
+ GCC_except_table409
+ GCC_except_table483
+ GCC_except_table550
+ GCC_except_table552
+ GCC_except_table661
+ OBJC_IVAR_$_AVFullscreenPlayerMacHelper._mediaOptionsController
+ OBJC_IVAR_$_AVPlayerControlsViewController._audibleMediaSelectionButton
+ OBJC_IVAR_$_AVPlayerControlsViewController._hasAudibleContentObservationToken
+ OBJC_IVAR_$_AVPlayerControlsViewController._legibleMediaSelectionButton
+ OBJC_IVAR_$_AVPlayerControlsViewController._mediaOptionPreviewDelegate
+ OBJC_IVAR_$_AVPlayerControlsViewController._mediaOptionsController
+ OBJC_IVAR_$_AVPlayerControlsViewController._mediaOptionsMenuBuilder
+ _AVDesktopImageNameManageStyles
+ _CommonInit.3209
+ _MACaptionAppearanceCopyActiveProfileID
+ _MACaptionAppearanceCopyProfileName
+ _MAPreferencesOpenSettings
+ _OBJC_$_PROP_LIST_AVFullscreenPlayerMacHelper.358
+ _OBJC_CLASS_$_AVMediaOptionsMenuBuilder
+ _OBJC_CLASS_$_OS_dispatch_queue
+ _OBJC_METACLASS_$_AVMediaOptionsMenuBuilder
+ _PROTOCOLS_AVMediaOptionsMenuBuilder.2
+ __74-[AVPlayerControlsViewController updateRateForIntegerValue:scanDirection:]_block_invoke.79
+ __Block_copy
+ __Block_release
+ __DATA_AVMediaOptionsMenuBuilder
+ __INSTANCE_METHODS_AVMediaOptionsMenuBuilder
+ __IVARS_AVMediaOptionsMenuBuilder
+ __METACLASS_DATA_AVMediaOptionsMenuBuilder
+ __OBJC_$_PROP_LIST_MediaOptionSource
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_MediaOptionSource
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_AVMediaOptionsControllerDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_AVMediaOptionsMenuBuilderDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_AVPlayerControlsViewControllerMediaOptionPreviewDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_NSMenuDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_AVMediaOptionsControllerDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_AVMediaOptionsMenuBuilderDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_AVPlayerControlsViewControllerMediaOptionPreviewDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_MediaOptionSource
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSMenuDelegate
+ __OBJC_$_PROTOCOL_REFS_AVMediaOptionsControllerDelegate
+ __OBJC_$_PROTOCOL_REFS_AVMediaOptionsMenuBuilderDelegate
+ __OBJC_$_PROTOCOL_REFS_AVPlayerControlsViewControllerMediaOptionPreviewDelegate
+ __OBJC_$_PROTOCOL_REFS_MediaOptionSource
+ __OBJC_$_PROTOCOL_REFS_NSMenuDelegate
+ __OBJC_LABEL_PROTOCOL_$_AVMediaOptionsControllerDelegate
+ __OBJC_LABEL_PROTOCOL_$_AVMediaOptionsMenuBuilderDelegate
+ __OBJC_LABEL_PROTOCOL_$_AVPlayerControlsViewControllerMediaOptionPreviewDelegate
+ __OBJC_LABEL_PROTOCOL_$_MediaOptionSource
+ __OBJC_LABEL_PROTOCOL_$_NSMenuDelegate
+ __OBJC_PROTOCOL_$_AVMediaOptionsControllerDelegate
+ __OBJC_PROTOCOL_$_AVMediaOptionsMenuBuilderDelegate
+ __OBJC_PROTOCOL_$_AVPlayerControlsViewControllerMediaOptionPreviewDelegate
+ __OBJC_PROTOCOL_$_MediaOptionSource
+ __OBJC_PROTOCOL_$_NSMenuDelegate
+ __PROPERTIES_AVMediaOptionsMenuBuilder
+ __PROTOCOLS_AVMediaOptionsMenuBuilder
+ ___77-[AVPlayerControlsViewController _updatePlayerControllerObservationsIfNeeded]_block_invoke_12
+ ___swift_allocate_value_buffer
+ ___swift_destroy_boxed_opaque_existential_0
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ ___swift_project_value_buffer
+ __block_literal_global.1121
+ __block_literal_global.1335
+ __block_literal_global.154
+ __block_literal_global.159
+ __block_literal_global.16.7037
+ __block_literal_global.164
+ __block_literal_global.183
+ __block_literal_global.189
+ __block_literal_global.194
+ __block_literal_global.199
+ __block_literal_global.204
+ __block_literal_global.209
+ __block_literal_global.214
+ __block_literal_global.219
+ __block_literal_global.224
+ __block_literal_global.229
+ __block_literal_global.2347
+ __block_literal_global.237
+ __block_literal_global.242
+ __block_literal_global.247
+ __block_literal_global.252
+ __block_literal_global.2989
+ __block_literal_global.3477
+ __block_literal_global.3675
+ __block_literal_global.3839
+ __block_literal_global.4046
+ __block_literal_global.4171
+ __block_literal_global.4456
+ __block_literal_global.4726
+ __block_literal_global.4852
+ __block_literal_global.5109
+ __block_literal_global.5218
+ __block_literal_global.538
+ __block_literal_global.6235
+ __block_literal_global.6396
+ __block_literal_global.6503
+ __block_literal_global.695
+ __block_literal_global.7019
+ __swiftEmptyArrayStorage
+ __swiftImmortalRefCount
+ __swift_FORCE_LOAD_$_swiftSpatial
+ __swift_FORCE_LOAD_$_swiftSpatial_$_AVKitMacHelper
+ __swift_stdlib_malloc_size
+ __swift_stdlib_reportUnimplementedInitializer
+ _block_copy_helper
+ _block_descriptor
+ _block_destroy_helper
+ _flat unique So17MediaOptionSource_p
+ _highVolumeImage.createHighVolumeImageOnce.6229
+ _keypath_get_selector_includesStylesSubmenu
+ _lowVolumeImage.createLowVolumeImageOnce.6232
+ _malloc_size
+ _mediumVolumeImage.createMediumVolumeImageOnce.6231
+ _memcpy
+ _memmove
+ _minVolumeImage.createMinVolumeImageOnce.6233
+ _mutedImage.createMutedImageOnce.6234
+ _objc_msgSend$_playerLayer
+ _objc_msgSend$audibleMediaSelectionButton
+ _objc_msgSend$avkit_displayName
+ _objc_msgSend$avkit_identifier
+ _objc_msgSend$avkit_isAvailable
+ _objc_msgSend$buildMenuFor:
+ _objc_msgSend$buildMenuFor:includeOnOff:
+ _objc_msgSend$controlsStyle
+ _objc_msgSend$createLanguagesSubmenuFrom:
+ _objc_msgSend$createOnOffActionWithIsOn:
+ _objc_msgSend$createStylesSubmenuFrom:
+ _objc_msgSend$enablementStateForLegibleMediaOptions
+ _objc_msgSend$hidePreview
+ _objc_msgSend$identifier
+ _objc_msgSend$includesStylesSubmenu
+ _objc_msgSend$initWithMediaOptionsController:
+ _objc_msgSend$legibleMediaSelectionButton
+ _objc_msgSend$mediaOptionsForType:subtype:
+ _objc_msgSend$mediaOptionsMenuBuilderDidCloseMenu:
+ _objc_msgSend$mediaOptionsMenuBuilderDidFinishHover:
+ _objc_msgSend$mediaOptionsMenuBuilderDidHoverStyle:option:
+ _objc_msgSend$optionsFor:subtype:
+ _objc_msgSend$playerControlsViewControllerHideMediaOptionPreview:
+ _objc_msgSend$playerControlsViewControllerShowMediaOptionPreview:option:
+ _objc_msgSend$secondarySystemFillColor
+ _objc_msgSend$selectMediaOption:withReason:
+ _objc_msgSend$selectedOptionFor:subtype:
+ _objc_msgSend$selectedOptionForType:subtype:
+ _objc_msgSend$setAudibleMediaSelectionButton:
+ _objc_msgSend$setCaptionPreviewProfileID:position:text:
+ _objc_msgSend$setIdentifier:
+ _objc_msgSend$setIncludesStylesSubmenu:
+ _objc_msgSend$setLegibleMediaSelectionButton:
+ _objc_msgSend$setMediaOptionPreviewDelegate:
+ _objc_msgSend$setMediaOptionsController:
+ _objc_msgSend$setMediaSelectionEnabled:forType:withReason:
+ _objc_msgSend$setTintColor:
+ _objc_msgSend$showPreviewForStyleOption:
+ _objc_msgSend$stopShowingCaptionPreview
+ _objc_msgSend$submenu
+ _objc_msgSend$subtitleStylesMenuEnabled
+ _swift_allocObject
+ _swift_beginAccess
+ _swift_bridgeObjectRelease
+ _swift_bridgeObjectRetain
+ _swift_deallocObject
+ _swift_dynamicCast
+ _swift_getTypeByMangledNameInContext2
+ _swift_getTypeByMangledNameInContextInMetadataState2
+ _swift_getWitnessTable
+ _swift_isUniquelyReferenced_nonNull_native
+ _swift_once
+ _swift_retain
+ _swift_slowAlloc
+ _swift_slowDealloc
+ _swift_unknownObjectRelease
+ _swift_unknownObjectRetain
+ _swift_unknownObjectWeakAssign
+ _swift_unknownObjectWeakDestroy
+ _swift_unknownObjectWeakInit
+ _swift_unknownObjectWeakLoadStrong
+ _symbolic Say_____G 8Dispatch0A13WorkItemFlagsV
+ _symbolic So10NSMenuItemC
+ _symbolic So25AVMediaOptionsMenuBuilderC
+ _symbolic ______p So17MediaOptionSourceP
+ _symbolic _____y_____G s23_ContiguousArrayStorageC s5UInt8V
+ _symbolic ypSg
- GCC_except_table1007
- GCC_except_table1016
- GCC_except_table1035
- GCC_except_table1037
- GCC_except_table1045
- GCC_except_table1048
- GCC_except_table1076
- GCC_except_table1113
- GCC_except_table1160
- GCC_except_table1237
- GCC_except_table1241
- GCC_except_table1245
- GCC_except_table1247
- GCC_except_table1424
- GCC_except_table1795
- GCC_except_table1800
- GCC_except_table1811
- GCC_except_table1849
- GCC_except_table1953
- GCC_except_table2007
- GCC_except_table2059
- GCC_except_table2061
- GCC_except_table2063
- GCC_except_table2077
- GCC_except_table289
- GCC_except_table372
- GCC_except_table385
- GCC_except_table391
- GCC_except_table464
- GCC_except_table531
- GCC_except_table533
- GCC_except_table642
- GCC_except_table996
- _CommonInit.3132
- _OBJC_$_PROP_LIST_AVFullscreenPlayerMacHelper.349
- __74-[AVPlayerControlsViewController updateRateForIntegerValue:scanDirection:]_block_invoke.78
- __block_literal_global.1066
- __block_literal_global.1270
- __block_literal_global.153
- __block_literal_global.158
- __block_literal_global.16.6973
- __block_literal_global.163
- __block_literal_global.182
- __block_literal_global.188
- __block_literal_global.193
- __block_literal_global.198
- __block_literal_global.203
- __block_literal_global.208
- __block_literal_global.213
- __block_literal_global.218
- __block_literal_global.223
- __block_literal_global.2271
- __block_literal_global.231
- __block_literal_global.236
- __block_literal_global.241
- __block_literal_global.246
- __block_literal_global.2918
- __block_literal_global.3402
- __block_literal_global.3600
- __block_literal_global.3764
- __block_literal_global.3971
- __block_literal_global.4096
- __block_literal_global.4374
- __block_literal_global.4649
- __block_literal_global.4775
- __block_literal_global.5044
- __block_literal_global.5152
- __block_literal_global.539
- __block_literal_global.6171
- __block_literal_global.6332
- __block_literal_global.6439
- __block_literal_global.661
- __block_literal_global.6955
- _highVolumeImage.createHighVolumeImageOnce.6165
- _lowVolumeImage.createLowVolumeImageOnce.6168
- _mediumVolumeImage.createMediumVolumeImageOnce.6167
- _minVolumeImage.createMinVolumeImageOnce.6169
- _mutedImage.createMutedImageOnce.6170
- _objc_retainAutoreleaseReturnValue

```

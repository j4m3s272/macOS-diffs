## ImageKit

> `/System/Library/Frameworks/Quartz.framework/Versions/A/Frameworks/ImageKit.framework/Versions/A/ImageKit`

```diff

-1224.0.0.0.0
-  __TEXT.__text: 0x1750f4
-  __TEXT.__auth_stubs: 0x2b20
-  __TEXT.__objc_methlist: 0x20cbc
-  __TEXT.__cstring: 0x176aa
-  __TEXT.__gcc_except_tab: 0xe90
+1229.0.0.0.0
+  __TEXT.__text: 0x1762bc
+  __TEXT.__auth_stubs: 0x2b30
+  __TEXT.__objc_methlist: 0x20d6c
+  __TEXT.__cstring: 0x1770f
+  __TEXT.__gcc_except_tab: 0xe3c
   __TEXT.__const: 0x1b78
   __TEXT.__ustring: 0x9c
   __TEXT.__oslogstring: 0x3e
-  __TEXT.__unwind_info: 0x6920
+  __TEXT.__unwind_info: 0x6950
   __TEXT.__eh_frame: 0x38
-  __TEXT.__objc_classname: 0x2722
-  __TEXT.__objc_methname: 0x3ed09
-  __TEXT.__objc_methtype: 0x102c7
-  __TEXT.__objc_stubs: 0x361c0
+  __TEXT.__objc_classname: 0x2730
+  __TEXT.__objc_methname: 0x3f02d
+  __TEXT.__objc_methtype: 0x102e7
+  __TEXT.__objc_stubs: 0x36540
   __DATA_CONST.__got: 0x1bf0
   __DATA_CONST.__const: 0xcf0
   __DATA_CONST.__objc_classlist: 0xc20
   __DATA_CONST.__objc_catlist: 0xf8
   __DATA_CONST.__objc_protolist: 0x120
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x10ef0
+  __DATA_CONST.__objc_selrefs: 0x10fe0
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x9c0
-  __DATA_CONST.__objc_arraydata: 0x5d8
-  __AUTH_CONST.__auth_got: 0x15a8
+  __DATA_CONST.__objc_superrefs: 0x9c8
+  __DATA_CONST.__objc_arraydata: 0x5f8
+  __AUTH_CONST.__auth_got: 0x15b0
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x24d0
-  __AUTH_CONST.__cfstring: 0x16820
-  __AUTH_CONST.__objc_const: 0x32360
+  __AUTH_CONST.__const: 0x2490
+  __AUTH_CONST.__cfstring: 0x168e0
+  __AUTH_CONST.__objc_const: 0x31fc8
   __AUTH_CONST.__objc_intobj: 0x630
   __AUTH_CONST.__objc_doubleobj: 0x60
   __AUTH_CONST.__objc_floatobj: 0x170
   __AUTH_CONST.__objc_arrayobj: 0x3a8
-  __AUTH_CONST.__objc_dictobj: 0x50
+  __AUTH_CONST.__objc_dictobj: 0x78
   __AUTH.__objc_data: 0x7620
-  __DATA.__objc_ivar: 0x2794
+  __DATA.__objc_ivar: 0x2760
   __DATA.__data: 0x1068
   __DATA.__bss: 0x807a0
   __DATA.__common: 0x8c

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  UUID: D03031F0-9D7F-3761-A922-D5148708FC37
-  Functions: 11190
-  Symbols:   25899
+  UUID: 41413437-A36D-334F-BD16-EEE6C1BF5DE2
+  Functions: 11197
+  Symbols:   25915
   CStrings:  0
 
Symbols:
+ -[IKImageAnalysisManager delegate]
+ -[IKImageAnalysisManager imageAnalysisOverlay:updateMenu:forEvent:atPoint:]
+ -[IKImageAnalysisManager setDelegate:]
+ -[IKImageContentView _rotationCenter]
+ -[IKImageContentView _scrollPointAfterChangingSizeTo:]
+ -[IKImageContentView _setRotationAngle:centeredAroundImagePoint:]
+ -[IKImageContentView _setRotationAngleWithAnimation:duration:]
+ -[IKImageContentView ik_setRotationAngleCenteredInSafeArea:]
+ -[IKImageContentView ik_setRotationAngleWithAnimation:duration:]
+ -[IKImageView2 _showCheckerboardLayerAfterRotation]
+ -[IKImageView2 ik_didRotate]
+ -[IKImageView2 ik_setRotationAngleCenteredInSafeArea:]
+ -[IKImageView2 ik_setRotationAngleWithAnimation:duration:]
+ -[IKImageView2 ik_willRotateAnimated:setupCompletion:]
+ -[IKImageView2(IKImageAnalysisOverlayViewDelegate) imageAnalysisManagerAllowsCopyAndSharing:]
+ -[IKImageView2(IKImageAnalysisOverlayViewDelegate) setRotationAngle:centeredAroundImagePoint:]
+ -[IKImageView2(IKImageAnalysisOverlayViewDelegate) setRotationAngleWithAnimation:aroundImagePoint:duration:]
+ -[IKMetadataHandler formatArrayValue:forKey:]
+ -[IKMetadataHandler formatDictionaryValue:forKey:localizedKey:toArray:]
+ -[IKMetadataHandler formatNestedDictionary:withIndent:toArray:]
+ -[IKMetadataHandler formatNumberValue:]
+ -[IKMetadataHandler formatStringValue:]
+ -[IKMetadataHandler fractionString:]
+ -[IKMetadataHandler handleColorSpace:infoStr:key:]
+ -[IKMetadataHandler handleExifExposureTime:]
+ -[IKMetadataHandler handleExifShutterSpeedValue:]
+ -[IKMetadataHandler handleGPSAltitude:]
+ -[IKMetadataHandler handleGPSDateStamp:]
+ -[IKMetadataHandler handleGPSKey:data:metaData:]
+ -[IKMetadataHandler handleGPSLatitude:metaData:]
+ -[IKMetadataHandler handleGPSLongitude:metaData:]
+ -[IKMetadataHandler handleGPSSatellites:]
+ -[IKMetadataHandler handleGPSTimeStamp:]
+ -[IKMetadataHandler handleIPTCCaptionAbstract:localizedKey:toArray:]
+ -[IKMetadataHandler handleIPTCContributor:]
+ -[IKMetadataHandler handleIPTCCreatorContactInfo:toArray:]
+ -[IKMetadataHandler handleIPTCDateTime:format:useUTC:]
+ -[IKMetadataHandler handleIPTCDigitalSourceType:]
+ -[IKMetadataHandler handleIPTCKey:data:array:localizedKey:]
+ -[IKMetadataHandler handleISOSpeedRatings:]
+ -[IKMetadataHandler handleRegionsDict:localizedKey:toArray:]
+ -[IKMetadataHandler handleVersionStrings:]
+ -[IKMetadataHandler localizedArrayValues:]
+ -[IKMetadataHandler localizedVersionString:]
+ -[IKPTTabView updateConstraints]
+ -[IKPictureTaker layoutPanel]
+ GCC_except_table156
+ GCC_except_table158
+ GCC_except_table159
+ GCC_except_table164
+ GCC_except_table171
+ GCC_except_table209
+ GCC_except_table212
+ OBJC_IVAR_$_IKImageAnalysisManager._delegate
+ OBJC_IVAR_$_IKImageAnalysisManager._requestIDs
+ _OBJC_CLASS_$_IKPTTabView
+ _OBJC_METACLASS_$_IKPTTabView
+ _OBJC_METACLASS_$_NSTabView
+ __46-[IKImageContentView _loadBackgroundThumbnail]_block_invoke.186
+ __46-[IKImageContentView _loadBackgroundThumbnail]_block_invoke.189
+ __72-[IKImageContentView loadBlocksInScaledSourceRect:usingBlockCollection:]_block_invoke.175
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_NSArray_$_IKPictureTakerAdditions
+ __OBJC_$_INSTANCE_METHODS_IKImageView2(IKImageAnalysisOverlayViewDelegate)
+ __OBJC_$_INSTANCE_METHODS_IKPTTabView
+ __OBJC_CLASS_RO_$_IKPTTabView
+ __OBJC_METACLASS_RO_$_IKPTTabView
+ ___49-[IKImageContentView _rotateContent:aroundPoint:]_block_invoke
+ ___62-[IKImageContentView _setRotationAngleWithAnimation:duration:]_block_invoke
+ ___64-[IKImageContentView ik_setRotationAngleWithAnimation:duration:]_block_invoke
+ ___block_descriptor_104_e8_32o_e5_v8?0l
+ ___block_descriptor_56_e8_32o_e5_v8?0l
+ __block_literal_global.162
+ _objc_msgSend$_rotationCenter
+ _objc_msgSend$_scrollPointAfterChangingSizeTo:
+ _objc_msgSend$_setRotationAngle:centeredAroundImagePoint:
+ _objc_msgSend$_setRotationAngleWithAnimation:duration:
+ _objc_msgSend$analysisRequestID
+ _objc_msgSend$cancelRequestID:
+ _objc_msgSend$formatArrayValue:forKey:
+ _objc_msgSend$formatDictionaryValue:forKey:localizedKey:toArray:
+ _objc_msgSend$formatNestedDictionary:withIndent:toArray:
+ _objc_msgSend$formatNumberValue:
+ _objc_msgSend$formatStringValue:
+ _objc_msgSend$fractionString:
+ _objc_msgSend$handleColorSpace:infoStr:key:
+ _objc_msgSend$handleExifExposureTime:
+ _objc_msgSend$handleExifShutterSpeedValue:
+ _objc_msgSend$handleGPSAltitude:
+ _objc_msgSend$handleGPSDateStamp:
+ _objc_msgSend$handleGPSKey:data:metaData:
+ _objc_msgSend$handleGPSLatitude:metaData:
+ _objc_msgSend$handleGPSLongitude:metaData:
+ _objc_msgSend$handleGPSSatellites:
+ _objc_msgSend$handleGPSTimeStamp:
+ _objc_msgSend$handleIPTCCaptionAbstract:localizedKey:toArray:
+ _objc_msgSend$handleIPTCContributor:
+ _objc_msgSend$handleIPTCCreatorContactInfo:toArray:
+ _objc_msgSend$handleIPTCDateTime:format:useUTC:
+ _objc_msgSend$handleIPTCDigitalSourceType:
+ _objc_msgSend$handleIPTCKey:data:array:localizedKey:
+ _objc_msgSend$handleISOSpeedRatings:
+ _objc_msgSend$handleRegionsDict:localizedKey:toArray:
+ _objc_msgSend$handleVersionStrings:
+ _objc_msgSend$ik_didRotate
+ _objc_msgSend$ik_setRotationAngleCenteredInSafeArea:
+ _objc_msgSend$ik_setRotationAngleWithAnimation:duration:
+ _objc_msgSend$ik_willRotateAnimated:setupCompletion:
+ _objc_msgSend$imageAnalysisManagerAllowsCopyAndSharing:
+ _objc_msgSend$imageViewAllowsSharing:
+ _objc_msgSend$layoutPanel
+ _objc_msgSend$localizedArrayValues:
+ _objc_msgSend$localizedVersionString:
+ _objc_retainAutoreleaseReturnValue
- -[IKImageContentView _rotateContent:aroundPoint:contentDoesFill:]
- -[IKImageContentView _scrollPointAfterChangingSizeTo:offset:]
- -[IKImageContentView setRotationAngle:centeredAroundImagePoint:]
- -[IKImageContentView setRotationAngleWithAnimation:aroundImagePoint:duration:]
- -[IKImageView2 contentRotatingBy:aroundImagePoint:]
- -[IKImageView2 setRotationAngle:centeredAroundImagePoint:]
- -[IKImageView2 setRotationAngleWithAnimation:aroundImagePoint:duration:]
- -[IKImageView2 setupForRotationAnimationCenteredAroundImagePoint:]
- -[IKPictureTakerNibInterface awakeFromNib]
- -[IKPictureTakerNibInterface cameraButton]
- -[IKPictureTakerNibInterface cancelButton]
- -[IKPictureTakerNibInterface chooseButton]
- -[IKPictureTakerNibInterface countdownTabView]
- -[IKPictureTakerNibInterface countdownView]
- -[IKPictureTakerNibInterface delegate]
- -[IKPictureTakerNibInterface fxButton]
- -[IKPictureTakerNibInterface imageView]
- -[IKPictureTakerNibInterface largerButton]
- -[IKPictureTakerNibInterface layerSuperview]
- -[IKPictureTakerNibInterface pictureTakerForRecentPicturesButton:]
- -[IKPictureTakerNibInterface pictureTakerViewBox]
- -[IKPictureTakerNibInterface pictureTaker]
- -[IKPictureTakerNibInterface setButton]
- -[IKPictureTakerNibInterface setDelegate:]
- -[IKPictureTakerNibInterface setFxButtonsAreaInPanel:collapsed:]
- -[IKPictureTakerNibInterface setMode:options:]
- -[IKPictureTakerNibInterface slider]
- -[IKPictureTakerNibInterface smallerButton]
- -[NSArray(Metadata) localizedArrayValues]
- -[NSArray(Metadata) localizedVersionString]
- -[NSNumber(Metadata) fractionString]
- GCC_except_table152
- GCC_except_table154
- GCC_except_table155
- GCC_except_table160
- GCC_except_table167
- GCC_except_table205
- GCC_except_table208
- OBJC_IVAR_$_IKPictureTakerNibInterface._cameraButton
- OBJC_IVAR_$_IKPictureTakerNibInterface._cancelButton
- OBJC_IVAR_$_IKPictureTakerNibInterface._chooseButton
- OBJC_IVAR_$_IKPictureTakerNibInterface._countdownTabView
- OBJC_IVAR_$_IKPictureTakerNibInterface._countdownView
- OBJC_IVAR_$_IKPictureTakerNibInterface._delegate
- OBJC_IVAR_$_IKPictureTakerNibInterface._fxButton
- OBJC_IVAR_$_IKPictureTakerNibInterface._imageView
- OBJC_IVAR_$_IKPictureTakerNibInterface._largerButton
- OBJC_IVAR_$_IKPictureTakerNibInterface._layerSuperview
- OBJC_IVAR_$_IKPictureTakerNibInterface._pictureTakerViewBox
- OBJC_IVAR_$_IKPictureTakerNibInterface._setButton
- OBJC_IVAR_$_IKPictureTakerNibInterface._slider
- OBJC_IVAR_$_IKPictureTakerNibInterface._smallerButton
- OBJC_IVAR_$_IKPictureTakerNibInterface._verticalSeparator
- _OBJC_CLASS_$_IKPictureTakerNibInterface
- _OBJC_METACLASS_$_IKPictureTakerNibInterface
- __46-[IKImageContentView _loadBackgroundThumbnail]_block_invoke.182
- __46-[IKImageContentView _loadBackgroundThumbnail]_block_invoke.185
- __62-[IKMetadataHandler forInfoKey:addKey:fromDictionary:toArray:]_block_invoke.147
- __62-[IKMetadataHandler forInfoKey:addKey:fromDictionary:toArray:]_block_invoke.205
- __62-[IKMetadataHandler forInfoKey:addKey:fromDictionary:toArray:]_block_invoke.222
- __72-[IKImageContentView loadBlocksInScaledSourceRect:usingBlockCollection:]_block_invoke.171
- __OBJC_$_INSTANCE_METHODS_IKImageView2
- __OBJC_$_INSTANCE_METHODS_IKPictureTakerNibInterface
- __OBJC_$_INSTANCE_METHODS_NSArray(IKPictureTakerAdditions|Metadata)
- __OBJC_$_INSTANCE_METHODS_NSNumber(CIFilterUIViewCreationAddition|Metadata)
- __OBJC_$_INSTANCE_VARIABLES_IKPictureTakerNibInterface
- __OBJC_CLASS_PROTOCOLS_$_IKPictureTakerNibInterface
- __OBJC_CLASS_RO_$_IKPictureTakerNibInterface
- __OBJC_METACLASS_RO_$_IKPictureTakerNibInterface
- ___37-[IKMetadataHandler processMetaData:]_block_invoke
- ___41-[NSArray(Metadata) localizedArrayValues]_block_invoke
- ___43-[NSArray(Metadata) localizedVersionString]_block_invoke
- ___54-[IKImageAnalysisManager _updateWithInteractionTypes:]_block_invoke_2
- ___62-[IKMetadataHandler forInfoKey:addKey:fromDictionary:toArray:]_block_invoke
- ___78-[IKImageContentView setRotationAngleWithAnimation:aroundImagePoint:duration:]_block_invoke
- ___block_descriptor_105_e8_32o_e5_v8?0l
- ___block_descriptor_48_e8_32r40r_e29_v32?0"NSDictionary"8Q16^B24l
- ___block_descriptor_56_e8_32s40w_e5_v8?0l
- ___block_descriptor_64_e8_32o40o48o56o_e25_v32?0"NSString"8Q16^B24l
- _objc_msgSend$_rotateContent:aroundPoint:contentDoesFill:
- _objc_msgSend$_scrollPointAfterChangingSizeTo:offset:
- _objc_msgSend$cancelAllRequests
- _objc_msgSend$contentRotatingBy:aroundImagePoint:
- _objc_msgSend$fractionString
- _objc_msgSend$localizedArrayValues
- _objc_msgSend$localizedVersionString
- _objc_msgSend$nibInterfaceDidAwakeFromNib:
- _objc_msgSend$setBoundsSize:
- _objc_msgSend$setRotationAngle:centeredAroundImagePoint:
- _objc_msgSend$setRotationAngleWithAnimation:aroundImagePoint:duration:
- _objc_msgSend$setupForRotationAnimationCenteredAroundImagePoint:

```

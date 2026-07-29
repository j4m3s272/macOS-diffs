## SearchUI

> `/System/Library/PrivateFrameworks/SearchUI.framework/Versions/A/SearchUI`

```diff

-634.2.2.0.0
-  __TEXT.__text: 0xd9b9c
+634.4.7.0.0
+  __TEXT.__text: 0xdd290
   __TEXT.__auth_stubs: 0x24c0
-  __TEXT.__objc_methlist: 0xffe4
-  __TEXT.__const: 0x2bd4
-  __TEXT.__cstring: 0x4157
+  __TEXT.__objc_methlist: 0x1002c
+  __TEXT.__const: 0x2b94
+  __TEXT.__cstring: 0x32a3
   __TEXT.__oslogstring: 0x24fb
-  __TEXT.__gcc_except_tab: 0x7cc
+  __TEXT.__gcc_except_tab: 0x790
   __TEXT.__ustring: 0xb0
   __TEXT.__dlopen_cstrs: 0xb2
-  __TEXT.__constg_swiftt: 0x10cc
   __TEXT.__swift5_typeref: 0x227c
+  __TEXT.__constg_swiftt: 0x10cc
   __TEXT.__swift5_reflstr: 0x530
   __TEXT.__swift5_fieldmd: 0x734
   __TEXT.__swift5_builtin: 0x64
   __TEXT.__swift5_assocty: 0x248
-  __TEXT.__swift5_proto: 0xfc
+  __TEXT.__swift5_proto: 0x100
   __TEXT.__swift5_types: 0xc4
   __TEXT.__swift5_capture: 0x430
   __TEXT.__swift5_protos: 0x1c
   __TEXT.__swift_as_entry: 0xec
   __TEXT.__swift_as_ret: 0xd4
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x3b08
-  __TEXT.__eh_frame: 0x19bc
-  __TEXT.__objc_classname: 0x2aca
-  __TEXT.__objc_methname: 0x23d56
-  __TEXT.__objc_methtype: 0x5c31
-  __TEXT.__objc_stubs: 0x1bc80
+  __TEXT.__unwind_info: 0x4218
+  __TEXT.__eh_frame: 0x19f8
+  __TEXT.__objc_classname: 0x3037
+  __TEXT.__objc_methname: 0x244b5
+  __TEXT.__objc_methtype: 0x601f
+  __TEXT.__objc_stubs: 0x1c520
   __DATA_CONST.__got: 0x1dd0
-  __DATA_CONST.__const: 0x6d8
+  __DATA_CONST.__const: 0x6e0
   __DATA_CONST.__objc_classlist: 0x9f0
   __DATA_CONST.__objc_catlist: 0x400
   __DATA_CONST.__objc_protolist: 0x308
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x8898
+  __DATA_CONST.__objc_selrefs: 0x88a8
   __DATA_CONST.__objc_protorefs: 0x78
   __DATA_CONST.__objc_superrefs: 0x5f0
   __DATA_CONST.__objc_arraydata: 0xac0
   __AUTH_CONST.__auth_got: 0x1270
   __AUTH_CONST.__auth_ptr: 0x8f0
   __AUTH_CONST.__const: 0x3b98
-  __AUTH_CONST.__cfstring: 0x35c0
-  __AUTH_CONST.__objc_const: 0x1bb40
+  __AUTH_CONST.__cfstring: 0x3660
+  __AUTH_CONST.__objc_const: 0x1bb48
   __AUTH_CONST.__objc_intobj: 0x150
   __AUTH_CONST.__objc_arrayobj: 0x9c0
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0x3878
+  __AUTH.__objc_data: 0x3778
   __AUTH.__data: 0x320
   __DATA.__objc_ivar: 0xc1c
-  __DATA.__data: 0x2810
-  __DATA.__bss: 0xa48
+  __DATA.__data: 0x2798
+  __DATA.__bss: 0xac8
   __DATA.__common: 0xd8
-  __DATA_DIRTY.__objc_data: 0x3720
-  __DATA_DIRTY.__data: 0x9d8
+  __DATA_DIRTY.__objc_data: 0x3820
+  __DATA_DIRTY.__data: 0xa20
   __DATA_DIRTY.__bss: 0x1668
   __DATA_DIRTY.__common: 0x58
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio

   - /usr/lib/swift/libswiftCoreLocation.dylib
   - /usr/lib/swift/libswiftCoreMIDI.dylib
   - /usr/lib/swift/libswiftCoreMedia.dylib
-  - /usr/lib/swift/libswiftDarwin.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftIntents.dylib

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftObservation.dylib
   - /usr/lib/swift/libswiftQuartzCore.dylib
+  - /usr/lib/swift/libswiftQuickLookUI.dylib
   - /usr/lib/swift/libswiftSpatial.dylib
   - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftVideoToolbox.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: BE3E0583-C77B-3D3C-93DE-CF4275467ECC
-  Functions: 5963
-  Symbols:   13887
+  UUID: C14CA417-2D81-372C-B19E-A6694FE00AAE
+  Functions: 5980
+  Symbols:   13985
   CStrings:  0
 
Symbols:
+ +[SnippetUIUtilities performSFCommand:sourceView:rowModel:delegate:]
+ -[SearchUICollectionView selectIndexPathForEvent:scrollToVisible:]
+ -[SearchUIPhotosAlbumImage debugIdentifier]
+ -[SearchUIPhotosImage debugIdentifier]
+ -[SearchUIPhotosLibraryImage debugIdentifier]
+ -[SearchUIPhotosMemoryImage debugIdentifier]
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ _OUTLINED_FUNCTION_5
+ __43-[SearchUIPhotosLibraryImage rejectPerson:]_block_invoke.49
+ __43-[SearchUIPhotosLibraryImage rejectPerson:]_block_invoke.49.cold.1
+ ___block_descriptor_68_e8_32s40s48s56s_e5_v8?0l
+ __swift_FORCE_LOAD_$_swiftQuickLookUI
+ __swift_FORCE_LOAD_$_swiftQuickLookUI_$_SearchUI
+ _objc_autorelease
+ _objc_msgSend$_layoutSizeThatFits:fixedAxes:
+ _objc_msgSend$addAnimation:forKey:
+ _objc_msgSend$aeDesc
+ _objc_msgSend$animationWith:
+ _objc_msgSend$archive
+ _objc_msgSend$audioBuffer
+ _objc_msgSend$bitsPerChannel
+ _objc_msgSend$buttonColorForProminence:
+ _objc_msgSend$bytesPerFrame
+ _objc_msgSend$bytesPerPacket
+ _objc_msgSend$channelsPerFrame
+ _objc_msgSend$containerBoxViewWithArrangedSubviews:
+ _objc_msgSend$coreAnimation
+ _objc_msgSend$createViewControllersForButtons:buttonFont:isCompact:sourceView:rowModel:delegate:completionHandler:
+ _objc_msgSend$customViewForCardSection:withPlacement:
+ _objc_msgSend$debugIdentifier
+ _objc_msgSend$didEngageSection:
+ _objc_msgSend$duration
+ _objc_msgSend$emitInstrumentationEvent:delegate:
+ _objc_msgSend$entityIdentifer
+ _objc_msgSend$formatFlags
+ _objc_msgSend$formatID
+ _objc_msgSend$formatted_text
+ _objc_msgSend$framesPerPacket
+ _objc_msgSend$headerDelegate
+ _objc_msgSend$infoDictionary
+ _objc_msgSend$initWithContentRect:styleMask:backing:defer:
+ _objc_msgSend$initWithDescriptorType:data:
+ _objc_msgSend$initWithDouble:
+ _objc_msgSend$initWithHostedView:
+ _objc_msgSend$initWithPerceptualDuration:bounce:
+ _objc_msgSend$initWithResult:
+ _objc_msgSend$initWithSection:triggerEvent:
+ _objc_msgSend$isAppIntentsSupportEnabled
+ _objc_msgSend$isExpandedForSectionModel:
+ _objc_msgSend$isVisionOS
+ _objc_msgSend$moreResults
+ _objc_msgSend$moreResultsPunchout
+ _objc_msgSend$objectForKey:ofClass:
+ _objc_msgSend$opaqueSessionID
+ _objc_msgSend$performSFCommand:sourceView:rowModel:delegate:
+ _objc_msgSend$pop
+ _objc_msgSend$providerLogoWithCompletionHandler:
+ _objc_msgSend$providerNameWithCompletionHandler:
+ _objc_msgSend$push
+ _objc_msgSend$recycleCustomView:forCardSection:withPlacement:
+ _objc_msgSend$reportFeedback:queryId:delegate:
+ _objc_msgSend$reserved
+ _objc_msgSend$respondsToSelector:
+ _objc_msgSend$sampleRate
+ _objc_msgSend$scrollButtonDelegate
+ _objc_msgSend$scrollSection:direction:
+ _objc_msgSend$selectIndexPathForEvent:scrollToVisible:
+ _objc_msgSend$separatorColorForAppearance:
+ _objc_msgSend$setActive:error:
+ _objc_msgSend$setAnimations:
+ _objc_msgSend$setCategory:mode:options:error:
+ _objc_msgSend$setDuration:
+ _objc_msgSend$setFromValue:
+ _objc_msgSend$setHasShadow:
+ _objc_msgSend$setIsSelected:
+ _objc_msgSend$setKeyPath:
+ _objc_msgSend$setToValue:
+ _objc_msgSend$symbolImage
+ _objc_msgSend$text_1
+ _objc_msgSend$text_2
+ _objc_msgSend$text_3
+ _objc_msgSend$text_elements
+ _objc_msgSend$toggleExpansionForSectionModel:
+ _objc_msgSend$typeIdentifer
+ _objc_msgSend$unsignedIntValue
+ _swift_bridgeObjectRelease_n
+ objectdestroy.13Tm
- +[SnippetUIUtilities performSFCommand:rowModel:delegate:]
- __43-[SearchUIPhotosLibraryImage rejectPerson:]_block_invoke.45
- __43-[SearchUIPhotosLibraryImage rejectPerson:]_block_invoke.45.cold.1
- ___block_descriptor_67_e8_32s40s48s56s_e5_v8?0l
- _objc_msgSend$isXROS
- _objc_msgSend$setSelectionIndexPaths:

```

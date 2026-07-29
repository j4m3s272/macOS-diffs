## AVKitCore

> `/System/Library/PrivateFrameworks/AVKitCore.framework/Versions/A/AVKitCore`

```diff

-1315.4.1.0.0
-  __TEXT.__text: 0x38214
-  __TEXT.__auth_stubs: 0x940
-  __TEXT.__objc_methlist: 0x3af4
-  __TEXT.__const: 0x1d4
-  __TEXT.__gcc_except_tab: 0x938
-  __TEXT.__cstring: 0x371f
-  __TEXT.__oslogstring: 0x24fa
+1320.19.1.0.0
+  __TEXT.__text: 0x542fc
+  __TEXT.__auth_stubs: 0x1240
+  __TEXT.__objc_methlist: 0x3fe4
+  __TEXT.__const: 0xa14
+  __TEXT.__constg_swiftt: 0x194
+  __TEXT.__swift5_typeref: 0x332
+  __TEXT.__swift5_builtin: 0x78
+  __TEXT.__swift5_reflstr: 0x202
+  __TEXT.__swift5_assocty: 0xa8
+  __TEXT.__swift5_fieldmd: 0x118
+  __TEXT.__swift5_proto: 0x4c
+  __TEXT.__swift5_types: 0x20
+  __TEXT.__swift5_protos: 0x4
+  __TEXT.__swift5_capture: 0x27c
+  __TEXT.__oslogstring: 0x3033
+  __TEXT.__cstring: 0x3885
+  __TEXT.__swift_as_entry: 0x60
+  __TEXT.__swift_as_ret: 0x60
+  __TEXT.__gcc_except_tab: 0x8e4
   __TEXT.__dlopen_cstrs: 0xb0
-  __TEXT.__unwind_info: 0xf38
-  __TEXT.__objc_classname: 0x6e1
-  __TEXT.__objc_methname: 0xc8e1
-  __TEXT.__objc_methtype: 0x12a6
-  __TEXT.__objc_stubs: 0x8000
-  __DATA_CONST.__got: 0x5a0
-  __DATA_CONST.__const: 0x2f0
-  __DATA_CONST.__objc_classlist: 0x148
+  __TEXT.__unwind_info: 0x15b8
+  __TEXT.__eh_frame: 0xd80
+  __TEXT.__objc_classname: 0x72f
+  __TEXT.__objc_methname: 0xdd13
+  __TEXT.__objc_methtype: 0x144d
+  __TEXT.__objc_stubs: 0x8b80
+  __DATA_CONST.__got: 0x658
+  __DATA_CONST.__const: 0x388
+  __DATA_CONST.__objc_classlist: 0x158
   __DATA_CONST.__objc_catlist: 0x20
-  __DATA_CONST.__objc_protolist: 0x58
+  __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2cd0
+  __DATA_CONST.__objc_selrefs: 0x2ff0
+  __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x118
   __DATA_CONST.__objc_arraydata: 0x198
-  __AUTH_CONST.__auth_got: 0x4b0
-  __AUTH_CONST.__const: 0xf50
-  __AUTH_CONST.__cfstring: 0x23e0
-  __AUTH_CONST.__objc_const: 0x5cb0
+  __AUTH_CONST.__auth_got: 0x930
+  __AUTH_CONST.__auth_ptr: 0x128
+  __AUTH_CONST.__const: 0x17c8
+  __AUTH_CONST.__cfstring: 0x2420
+  __AUTH_CONST.__objc_const: 0x63e8
   __AUTH_CONST.__objc_doubleobj: 0x60
   __AUTH_CONST.__objc_intobj: 0xc0
   __AUTH_CONST.__objc_arrayobj: 0x168
   __AUTH_CONST.__objc_floatobj: 0x20
-  __AUTH.__objc_data: 0x870
-  __DATA.__objc_ivar: 0x558
-  __DATA.__data: 0x460
-  __DATA.__bss: 0x128
+  __AUTH.__objc_data: 0xa00
+  __AUTH.__data: 0x60
+  __DATA.__objc_ivar: 0x560
+  __DATA.__data: 0x778
+  __DATA.__bss: 0xac8
+  __DATA.__common: 0x28
   __DATA_DIRTY.__objc_data: 0x460
   __DATA_DIRTY.__bss: 0x98
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio

   - /usr/lib/libAccessibility.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 892F220B-6C7D-38AF-89F3-D5014D548FDC
-  Functions: 1425
-  Symbols:   3734
+  - /usr/lib/swift/libswiftAVFoundation.dylib
+  - /usr/lib/swift/libswiftCore.dylib
+  - /usr/lib/swift/libswiftCoreAudio.dylib
+  - /usr/lib/swift/libswiftCoreFoundation.dylib
+  - /usr/lib/swift/libswiftCoreImage.dylib
+  - /usr/lib/swift/libswiftCoreMIDI.dylib
+  - /usr/lib/swift/libswiftCoreMedia.dylib
+  - /usr/lib/swift/libswiftDispatch.dylib
+  - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftMetal.dylib
+  - /usr/lib/swift/libswiftOSLog.dylib
+  - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftQuartzCore.dylib
+  - /usr/lib/swift/libswiftSpatial.dylib
+  - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
+  - /usr/lib/swift/libswiftXPC.dylib
+  - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswift_Concurrency.dylib
+  - /usr/lib/swift/libswiftos.dylib
+  - /usr/lib/swift/libswiftsimd.dylib
+  UUID: E20E8573-0149-3FA1-98A8-5ED2BD812908
+  Functions: 1908
+  Symbols:   4085
   CStrings:  0
 
Symbols:
+ +[AVMediaSelectionOption(AVAdditions) avkit_onOption]
+ -[AVKitGlobalSettings isPodcastsApp]
+ -[AVKitGlobalSettings setSubtitleStylesMenuEnabled:]
+ -[AVKitGlobalSettings subtitleStylesMenuEnabled]
+ -[AVKitGlobalSettings subtitlesOnLanguageMismatchEnabled]
+ GCC_except_table1233
+ GCC_except_table1249
+ GCC_except_table1369
+ GCC_except_table1371
+ GCC_except_table1425
+ OBJC_IVAR_$_AVKitGlobalSettings._isPodcastsApp
+ OBJC_IVAR_$_AVKitGlobalSettings._subtitleStylesMenuEnabled
+ VisionKitCoreLibraryCore.frameworkLibrary.1786
+ _AVMediaCharacteristicIsMainProgramContent
+ _AVMediaCharacteristicLanguageTranslation
+ _MACaptionAppearanceCopyActiveProfileID
+ _MACaptionAppearanceCopyProfileIDs
+ _MACaptionAppearanceCopyProfileName
+ _MACaptionAppearanceSetActiveProfileID
+ _OBJC_CLASS_$_AVMediaOptionsController
+ _OBJC_CLASS_$_AVPlayerMediaSelectionCriteria
+ _OBJC_CLASS_$__TtC9AVKitCore11MediaOption
+ _OBJC_METACLASS_$_AVMediaOptionsController
+ _OBJC_METACLASS_$__TtC9AVKitCore11MediaOption
+ _PROTOCOLS__TtC9AVKitCore11MediaOption.2
+ __27-[AVKitGlobalSettings init]_block_invoke.109
+ __27-[AVKitGlobalSettings init]_block_invoke_2.110
+ __40-[AVPlayerController actuallySeekToTime]_block_invoke.399
+ __40-[AVPlayerController actuallySeekToTime]_block_invoke.400
+ __85-[AVPlayerController _prepareAssetForInspection:assetKeys:videoTrackKeys:completion:]_block_invoke.546
+ __AXSAutomaticSubtitlesShowWhenLanguageMismatch
+ __Block_copy
+ __Block_release
+ __DATA_AVMediaOptionsController
+ __DATA__TtC9AVKitCore11MediaOption
+ __INSTANCE_METHODS_AVMediaOptionsController
+ __INSTANCE_METHODS__TtC9AVKitCore11MediaOption
+ __IVARS_AVMediaOptionsController
+ __IVARS__TtC9AVKitCore11MediaOption
+ __METACLASS_DATA_AVMediaOptionsController
+ __METACLASS_DATA__TtC9AVKitCore11MediaOption
+ __OBJC_$_PROP_LIST_MediaOptionSource
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_MediaOptionSource
+ __OBJC_$_PROTOCOL_METHOD_TYPES_MediaOptionSource
+ __OBJC_$_PROTOCOL_REFS_MediaOptionSource
+ __OBJC_LABEL_PROTOCOL_$_MediaOptionSource
+ __OBJC_PROTOCOL_$_MediaOptionSource
+ __PROPERTIES_AVMediaOptionsController
+ __PROPERTIES__TtC9AVKitCore11MediaOption
+ __PROTOCOLS__TtC9AVKitCore11MediaOption
+ __VisionKitCoreLibraryCore_block_invoke.1787
+ ___53+[AVMediaSelectionOption(AVAdditions) avkit_onOption]_block_invoke
+ ___chkstk_darwin
+ ___swift_allocate_value_buffer
+ ___swift_async_entry_functlets
+ ___swift_async_ret_functlets
+ ___swift_destroy_boxed_opaque_existential_0
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ ___swift_memcpy1_1
+ ___swift_noop_void_return
+ ___swift_project_boxed_opaque_existential_0
+ ___swift_project_value_buffer
+ ___swift_reflection_version
+ __block_literal_global.1241
+ __block_literal_global.129
+ __block_literal_global.138.1238
+ __block_literal_global.1626
+ __block_literal_global.1706
+ __block_literal_global.2116
+ __block_literal_global.2278
+ __block_literal_global.2384
+ __block_literal_global.2519
+ __block_literal_global.4.1704
+ __block_literal_global.467
+ __block_literal_global.488
+ __getVKCImageAnalyzerClass_block_invoke.1785
+ __swiftEmptyArrayStorage
+ __swiftEmptyDictionarySingleton
+ __swiftEmptySetSingleton
+ __swiftImmortalRefCount
+ __swift_FORCE_LOAD_$_swiftAVFoundation
+ __swift_FORCE_LOAD_$_swiftAVFoundation_$_AVKitCore
+ __swift_FORCE_LOAD_$_swiftCoreAudio
+ __swift_FORCE_LOAD_$_swiftCoreAudio_$_AVKitCore
+ __swift_FORCE_LOAD_$_swiftCoreFoundation
+ __swift_FORCE_LOAD_$_swiftCoreFoundation_$_AVKitCore
+ __swift_FORCE_LOAD_$_swiftCoreImage
+ __swift_FORCE_LOAD_$_swiftCoreImage_$_AVKitCore
+ __swift_FORCE_LOAD_$_swiftCoreMIDI
+ __swift_FORCE_LOAD_$_swiftCoreMIDI_$_AVKitCore
+ __swift_FORCE_LOAD_$_swiftCoreMedia
+ __swift_FORCE_LOAD_$_swiftCoreMedia_$_AVKitCore
+ __swift_FORCE_LOAD_$_swiftDispatch
+ __swift_FORCE_LOAD_$_swiftDispatch_$_AVKitCore
+ __swift_FORCE_LOAD_$_swiftFoundation
+ __swift_FORCE_LOAD_$_swiftFoundation_$_AVKitCore
+ __swift_FORCE_LOAD_$_swiftIOKit
+ __swift_FORCE_LOAD_$_swiftIOKit_$_AVKitCore
+ __swift_FORCE_LOAD_$_swiftMetal
+ __swift_FORCE_LOAD_$_swiftMetal_$_AVKitCore
+ __swift_FORCE_LOAD_$_swiftOSLog
+ __swift_FORCE_LOAD_$_swiftOSLog_$_AVKitCore
+ __swift_FORCE_LOAD_$_swiftObjectiveC
+ __swift_FORCE_LOAD_$_swiftObjectiveC_$_AVKitCore
+ __swift_FORCE_LOAD_$_swiftQuartzCore
+ __swift_FORCE_LOAD_$_swiftQuartzCore_$_AVKitCore
+ __swift_FORCE_LOAD_$_swiftSpatial
+ __swift_FORCE_LOAD_$_swiftSpatial_$_AVKitCore
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers_$_AVKitCore
+ __swift_FORCE_LOAD_$_swiftXPC
+ __swift_FORCE_LOAD_$_swiftXPC_$_AVKitCore
+ __swift_FORCE_LOAD_$_swift_Builtin_float
+ __swift_FORCE_LOAD_$_swift_Builtin_float_$_AVKitCore
+ __swift_FORCE_LOAD_$_swiftos
+ __swift_FORCE_LOAD_$_swiftos_$_AVKitCore
+ __swift_FORCE_LOAD_$_swiftsimd
+ __swift_FORCE_LOAD_$_swiftsimd_$_AVKitCore
+ __swift_stdlib_bridgeErrorToNSError
+ __swift_stdlib_malloc_size
+ __swift_stdlib_reportUnimplementedInitializer
+ _associated conformance 9AVKitCore30MediaTrackOptionCharacteristicOSHAASQ
+ _associated conformance So21AVMediaCharacteristicaSHSCSQ
+ _associated conformance So21AVMediaCharacteristicas20_SwiftNewtypeWrapperSCSY
+ _associated conformance So21AVMediaCharacteristicas20_SwiftNewtypeWrapperSCs35_HasCustomAnyHashableRepresentation
+ _block_copy_helper
+ _block_descriptor
+ _block_destroy_helper
+ _bzero
+ _flat unique So17MediaOptionSource_p
+ _keypath_get_selector_currentItem
+ _keypath_get_selector_status
+ _malloc_size
+ _memcpy
+ _memmove
+ _objc_allocWithZone
+ _objc_msgSend$addObserver:selector:name:object:
+ _objc_msgSend$avkit_identifier
+ _objc_msgSend$avkit_isAvailable
+ _objc_msgSend$avkit_onOption
+ _objc_msgSend$avkit_subtype
+ _objc_msgSend$avkit_type
+ _objc_msgSend$cachedAudibleMediaSelectionOption
+ _objc_msgSend$cachedAudioGroup
+ _objc_msgSend$cachedLegibleGroup
+ _objc_msgSend$canDisableSubtitlesFor:
+ _objc_msgSend$canEnableSubtitlesFor:
+ _objc_msgSend$captionAppearanceDisplayTypeOverride
+ _objc_msgSend$captionAppearanceOptions
+ _objc_msgSend$clearMediaOptions
+ _objc_msgSend$clearMediaSelectionStorage
+ _objc_msgSend$clearTrackBasedMediaOptions
+ _objc_msgSend$configureInitialDisplayType
+ _objc_msgSend$currentAudioLanguageCode
+ _objc_msgSend$currentCaptionAppearanceOption
+ _objc_msgSend$currentItemObservation
+ _objc_msgSend$displayNameForLanguage:localeIdentifier:
+ _objc_msgSend$enableCaptionsForDataSource
+ _objc_msgSend$enableCaptionsForPlayer
+ _objc_msgSend$handleAssetChangeFor:completionHandler:
+ _objc_msgSend$handleCaptionAppearanceSelection:reason:
+ _objc_msgSend$handleLegibleSelectionFor:reason:
+ _objc_msgSend$handleMediaSelectionChangeForNonAutoCriteriaPlayer
+ _objc_msgSend$handleMediaSelectionChangeForPlayerWithAutoCriteria
+ _objc_msgSend$initWithInteger:
+ _objc_msgSend$initWithPreferredLanguages:preferredMediaCharacteristics:
+ _objc_msgSend$isEligibleForDSPBasedEnhancedDialogue
+ _objc_msgSend$languageToSelect
+ _objc_msgSend$lastProcessedItem
+ _objc_msgSend$legibleOptionsEnablementState
+ _objc_msgSend$legibleTrackOptions
+ _objc_msgSend$loadCaptionAppearanceOptions
+ _objc_msgSend$loadMediaSelectionGroupForMediaCharacteristic:completionHandler:
+ _objc_msgSend$mediaCaptionAppearanceMatching:
+ _objc_msgSend$mediaOptionFor:
+ _objc_msgSend$mediaOptionsController:didChangeLegibleMediaOptionTypeEnablementToState:
+ _objc_msgSend$mediaOptionsController:didChangeMediaOptionsForType:subtype:
+ _objc_msgSend$mediaOptionsController:didChangeSelectedOption:withReason:
+ _objc_msgSend$mediaOptionsController:willChangeSelectedOption:
+ _objc_msgSend$mediaRemoteIdentifier
+ _objc_msgSend$mediaSelectionDidChange
+ _objc_msgSend$mediaSelectionMayHaveChanged
+ _objc_msgSend$mediaSelectionOptionMatching:
+ _objc_msgSend$mostRecentLegibleLanguageCode
+ _objc_msgSend$optionLookup
+ _objc_msgSend$playerStatusObservation
+ _objc_msgSend$postMediaOptionsDidChangeNotificationWithOldValue:newValue:
+ _objc_msgSend$removeObserver:name:object:
+ _objc_msgSend$reprocessLegibleOptionsAfterRecentLanguageChangeWithCompletionHandler:
+ _objc_msgSend$respondsToSelector:
+ _objc_msgSend$saveMostRecentLegibleLanguageFor:
+ _objc_msgSend$selectInternalOptionFor:reason:
+ _objc_msgSend$selectLegibleMediaAutomaticallyWithCompletionHandler:
+ _objc_msgSend$selectLegibleMediaWithOption:completionHandler:
+ _objc_msgSend$selectMediaOption:withReason:
+ _objc_msgSend$selectWithMediaCaptionAppearanceOption:
+ _objc_msgSend$setAllowsLegibleFallbackForAllAudibleMediaSelections:
+ _objc_msgSend$setCachedAudibleMediaSelectionOption:
+ _objc_msgSend$setCachedAudioGroup:
+ _objc_msgSend$setCachedLegibleGroup:
+ _objc_msgSend$setCaptionAppearanceDisplayTypeOverride:
+ _objc_msgSend$setCaptionAppearanceOptions:
+ _objc_msgSend$setCurrentAudioLanguageCode:
+ _objc_msgSend$setCurrentCaptionAppearanceOption:
+ _objc_msgSend$setCurrentItemObservation:
+ _objc_msgSend$setLastProcessedItem:
+ _objc_msgSend$setLegibleFallbackMediaSelectionCriteria:
+ _objc_msgSend$setLegibleOptionsEnablementState:
+ _objc_msgSend$setLegibleTrackOptions:
+ _objc_msgSend$setMostRecentLegibleLanguageCode:
+ _objc_msgSend$setOptionLookup:
+ _objc_msgSend$setPlayerStatusObservation:
+ _objc_msgSend$setUserExplicitlyDisabledSubtitles:
+ _objc_msgSend$startObservations
+ _objc_msgSend$stopObservations
+ _objc_msgSend$subtitleStylesMenuEnabled
+ _objc_msgSend$subtitlesOnLanguageMismatchEnabled
+ _objc_msgSend$supplementalSubtitleDisplayOptionAllowsToggleFor:
+ _objc_msgSend$toggleCaptions:reason:
+ _objc_msgSend$turnOffLegibleOptionsWithCompletionHandler:
+ _objc_msgSend$updateCaptionAppearanceAccessibilityOptions
+ _objc_msgSend$updateCaptionAppearanceDisplayTypeOverride
+ _objc_msgSend$updateFromDataSource
+ _objc_msgSend$updateLanguageMismatchEnablementStateIfNeeded
+ _objc_msgSend$updateLegibleOptionSelectionAndEnablementStateIfNeeded
+ _objc_msgSend$updateMediaOptions
+ _objc_msgSend$updateOptionLookup
+ _objc_msgSend$updatePlayer:
+ _objc_msgSend$updateSelectedCaptionAppearanceAccessibilityOption
+ _objc_msgSend$userExplicitlyDisabledSubtitles
+ _swift_allocError
+ _swift_allocObject
+ _swift_arrayDestroy
+ _swift_arrayInitWithCopy
+ _swift_beginAccess
+ _swift_bridgeObjectRelease
+ _swift_bridgeObjectRelease_n
+ _swift_bridgeObjectRetain
+ _swift_bridgeObjectRetain_n
+ _swift_continuation_await
+ _swift_continuation_init
+ _swift_continuation_resume
+ _swift_continuation_throwingResume
+ _swift_continuation_throwingResumeWithError
+ _swift_deallocObject
+ _swift_deletedMethodError
+ _swift_dynamicCast
+ _swift_dynamicCastClass
+ _swift_dynamicCastObjCClass
+ _swift_endAccess
+ _swift_errorRelease
+ _swift_errorRetain
+ _swift_getForeignTypeMetadata
+ _swift_getKeyPath
+ _swift_getObjCClassMetadata
+ _swift_getObjectType
+ _swift_getTypeByMangledNameInContext2
+ _swift_getTypeByMangledNameInContextInMetadataState2
+ _swift_getWitnessTable
+ _swift_initStackObject
+ _swift_isUniquelyReferenced_nonNull_bridgeObject
+ _swift_isUniquelyReferenced_nonNull_native
+ _swift_once
+ _swift_release
+ _swift_retain
+ _swift_setDeallocating
+ _swift_slowAlloc
+ _swift_slowDealloc
+ _swift_task_alloc
+ _swift_task_create
+ _swift_task_dealloc
+ _swift_task_switch
+ _swift_unknownObjectRelease
+ _swift_unknownObjectRelease_n
+ _swift_unknownObjectRetain
+ _swift_unknownObjectRetain_n
+ _swift_unknownObjectWeakAssign
+ _swift_unknownObjectWeakDestroy
+ _swift_unknownObjectWeakInit
+ _swift_unknownObjectWeakLoadStrong
+ _swift_willThrow
+ _symbolic $s9AVKitCore22MediaTrackOptionSourceP
+ _symbolic $sSY
+ _symbolic $ss21_ObjectiveCBridgeableP
+ _symbolic IeAgH_
+ _symbolic IeghH_
+ _symbolic IeyB_
+ _symbolic SS
+ _symbolic SSSg
+ _symbolic SS_So8NSNumberCt
+ _symbolic SaySo22AVMediaSelectionOptionCG
+ _symbolic SaySo22AVMediaSelectionOptionCGIeAgHr_
+ _symbolic Say_____G 9AVKitCore11MediaOptionC
+ _symbolic Say_____G 9AVKitCore30MediaTrackOptionCharacteristicO
+ _symbolic Say______pG So17MediaOptionSourceP
+ _symbolic Sb
+ _symbolic ScA_pSg
+ _symbolic ScPSg
+ _symbolic SccySo21AVMediaSelectionGroupCSg______pG s5ErrorP
+ _symbolic Sccyyt_____G s5NeverO
+ _symbolic Si
+ _symbolic So12AVPlayerItemC
+ _symbolic So12AVPlayerItemCSg
+ _symbolic So21AVMediaSelectionGroupC
+ _symbolic So24AVMediaOptionsControllerC
+ _symbolic So24AVMediaOptionsControllerCSgXw
+ _symbolic So8AVPlayerC
+ _symbolic So8NSObjectC
+ _symbolic So8NSObjectCSg
+ _symbolic So8NSStringC
+ _symbolic _____ 9AVKitCore11MediaOptionC
+ _symbolic _____ 9AVKitCore30MediaTrackOptionCharacteristicO
+ _symbolic _____ So14AVPlayerStatusV
+ _symbolic _____ So15MediaOptionTypeV
+ _symbolic _____ So18MediaOptionSubtypeV
+ _symbolic _____ So21AVMediaCharacteristica
+ _symbolic _____ So22AVMediaSelectionReasonV
+ _symbolic _____ So30AVLegibleOptionEnablementStateV
+ _symbolic _____Sg 10Foundation6LocaleV
+ _symbolic _____Sg 10Foundation6LocaleV12LanguageCodeV
+ _symbolic ______p So17MediaOptionSourceP
+ _symbolic ______p s5ErrorP
+ _symbolic _____ySSG s11_SetStorageC
+ _symbolic _____ySSG s23_ContiguousArrayStorageC
+ _symbolic _____ySSSiG s18_DictionaryStorageC
+ _symbolic _____ySSSo8NSNumberCG s18_DictionaryStorageC
+ _symbolic _____ySS_So8NSNumberCtG s23_ContiguousArrayStorageC
+ _symbolic _____ySS_____G s18_DictionaryStorageC 9AVKitCore11MediaOptionC
+ _symbolic _____ySnySiGG s23_ContiguousArrayStorageC
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 9AVKitCore30MediaTrackOptionCharacteristicO
+ _symbolic _____y_____G s23_ContiguousArrayStorageC So21AVMediaCharacteristica
+ _symbolic _____y_____G s23_ContiguousArrayStorageC s5UInt8V
+ _symbolic _____y_____ypG s18_DictionaryStorageC s11AnyHashableV
+ _symbolic _____yyXlG s23_ContiguousArrayStorageC
+ _symbolic x
+ _symbolic ytIeAgHr_
+ _type_layout_string So21AVMediaCharacteristica
+ audit_stringVisionKitCore.1790
+ avkit_onOption.mediaSelectionOnOption
+ avkit_onOption.onceToken
+ block_copy_helper.111
+ block_copy_helper.118
+ block_copy_helper.125
+ block_copy_helper.132
+ block_copy_helper.139
+ block_copy_helper.157
+ block_copy_helper.160
+ block_copy_helper.179
+ block_copy_helper.39
+ block_copy_helper.57
+ block_copy_helper.74
+ block_descriptor.113
+ block_descriptor.120
+ block_descriptor.127
+ block_descriptor.134
+ block_descriptor.141
+ block_descriptor.159
+ block_descriptor.162
+ block_descriptor.181
+ block_descriptor.41
+ block_descriptor.59
+ block_descriptor.76
+ block_destroy_helper.112
+ block_destroy_helper.119
+ block_destroy_helper.126
+ block_destroy_helper.133
+ block_destroy_helper.140
+ block_destroy_helper.158
+ block_destroy_helper.161
+ block_destroy_helper.180
+ block_destroy_helper.40
+ block_destroy_helper.58
+ block_destroy_helper.75
+ getVKCImageAnalyzerClass.softClass.1784
+ objectdestroy.115Tm
+ objectdestroy.25Tm
+ objectdestroy.4Tm
+ objectdestroy.61Tm
+ objectdestroy.93Tm
- GCC_except_table1228
- GCC_except_table1243
- GCC_except_table1363
- GCC_except_table1365
- GCC_except_table1419
- VisionKitCoreLibraryCore.frameworkLibrary.1784
- _NSLocaleIdentifier
- __27-[AVKitGlobalSettings init]_block_invoke.103
- __27-[AVKitGlobalSettings init]_block_invoke_2.104
- __40-[AVPlayerController actuallySeekToTime]_block_invoke.401
- __40-[AVPlayerController actuallySeekToTime]_block_invoke.402
- __85-[AVPlayerController _prepareAssetForInspection:assetKeys:videoTrackKeys:completion:]_block_invoke.548
- __VisionKitCoreLibraryCore_block_invoke.1785
- __block_literal_global.120
- __block_literal_global.1240
- __block_literal_global.138.1237
- __block_literal_global.1621
- __block_literal_global.1694
- __block_literal_global.2120
- __block_literal_global.2282
- __block_literal_global.2387
- __block_literal_global.2522
- __block_literal_global.469
- __block_literal_global.490
- __getVKCImageAnalyzerClass_block_invoke.1783
- _objc_msgSend$displayNameForKey:value:
- _objc_msgSend$performSelector:
- audit_stringVisionKitCore.1788
- getVKCImageAnalyzerClass.softClass.1782

```

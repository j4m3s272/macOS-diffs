## AccessibilityUtilities

> `/System/Library/PrivateFrameworks/AccessibilityUtilities.framework/Versions/A/AccessibilityUtilities`

```diff

-3191.7.24.0.0
-  __TEXT.__text: 0x124df8
-  __TEXT.__auth_stubs: 0x3b30
-  __TEXT.__objc_methlist: 0xb908
-  __TEXT.__cstring: 0x17346
-  __TEXT.__const: 0x3564
-  __TEXT.__oslogstring: 0x4d66
-  __TEXT.__gcc_except_tab: 0xefc
+3191.25.1.0.0
+  __TEXT.__text: 0x1252b8
+  __TEXT.__auth_stubs: 0x3ee0
+  __TEXT.__objc_methlist: 0xb978
+  __TEXT.__cstring: 0x13fec
+  __TEXT.__const: 0x45c4
+  __TEXT.__oslogstring: 0x4e76
+  __TEXT.__gcc_except_tab: 0xe7c
   __TEXT.__dlopen_cstrs: 0x6ea
   __TEXT.__ustring: 0x68
-  __TEXT.__swift5_typeref: 0xe5e
-  __TEXT.__swift5_capture: 0xc08
-  __TEXT.__constg_swiftt: 0x5f8
-  __TEXT.__swift5_reflstr: 0x2502
-  __TEXT.__swift5_fieldmd: 0x1030
-  __TEXT.__swift5_builtin: 0x168
-  __TEXT.__swift5_assocty: 0x288
-  __TEXT.__swift5_proto: 0x1e8
-  __TEXT.__swift5_types: 0x94
-  __TEXT.__swift_as_entry: 0xe8
-  __TEXT.__swift_as_ret: 0x12c
-  __TEXT.__unwind_info: 0x4f88
-  __TEXT.__eh_frame: 0x3610
-  __TEXT.__objc_classname: 0xa52
-  __TEXT.__objc_methname: 0x21533
-  __TEXT.__objc_methtype: 0x27c4
-  __TEXT.__objc_stubs: 0xfd40
-  __DATA_CONST.__got: 0x1cc8
-  __DATA_CONST.__const: 0x20c0
-  __DATA_CONST.__objc_classlist: 0x350
+  __TEXT.__swift5_typeref: 0x123a
+  __TEXT.__swift5_capture: 0xc20
+  __TEXT.__constg_swiftt: 0x8e0
+  __TEXT.__swift5_reflstr: 0x27e2
+  __TEXT.__swift5_fieldmd: 0x1418
+  __TEXT.__swift5_builtin: 0x17c
+  __TEXT.__swift5_assocty: 0x360
+  __TEXT.__swift5_proto: 0x2e0
+  __TEXT.__swift5_types: 0xd4
+  __TEXT.__swift_as_entry: 0xf0
+  __TEXT.__swift_as_ret: 0x134
+  __TEXT.__unwind_info: 0x54b8
+  __TEXT.__eh_frame: 0x3e28
+  __TEXT.__objc_classname: 0xfa6
+  __TEXT.__objc_methname: 0x2428d
+  __TEXT.__objc_methtype: 0x29b3
+  __TEXT.__objc_stubs: 0x10180
+  __DATA_CONST.__got: 0x1d50
+  __DATA_CONST.__const: 0x20f8
+  __DATA_CONST.__objc_classlist: 0x368
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x98
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x7880
+  __DATA_CONST.__objc_selrefs: 0x78f0
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x240
   __DATA_CONST.__objc_arraydata: 0x540
-  __AUTH_CONST.__auth_got: 0x1da8
-  __AUTH_CONST.__auth_ptr: 0x5c0
-  __AUTH_CONST.__const: 0x4ff8
-  __AUTH_CONST.__cfstring: 0x101e0
-  __AUTH_CONST.__objc_const: 0xfff8
+  __AUTH_CONST.__auth_got: 0x1f80
+  __AUTH_CONST.__auth_ptr: 0x678
+  __AUTH_CONST.__const: 0x56e0
+  __AUTH_CONST.__cfstring: 0x10220
+  __AUTH_CONST.__objc_const: 0x10460
   __AUTH_CONST.__objc_intobj: 0x10f8
   __AUTH_CONST.__objc_arrayobj: 0x168
   __AUTH_CONST.__objc_dictobj: 0xc8
   __AUTH_CONST.__objc_doubleobj: 0x40
-  __AUTH.__objc_data: 0x1e30
-  __AUTH.__data: 0x2b0
-  __DATA.__objc_ivar: 0x910
-  __DATA.__data: 0x1ce0
-  __DATA.__bss: 0x3508
-  __DATA_DIRTY.__objc_data: 0x1050
-  __DATA_DIRTY.__data: 0x348
-  __DATA_DIRTY.__bss: 0x1110
+  __AUTH.__objc_data: 0x1c60
+  __AUTH.__data: 0x538
+  __DATA.__objc_ivar: 0x918
+  __DATA.__data: 0x1e70
+  __DATA.__bss: 0x5008
+  __DATA_DIRTY.__objc_data: 0x1220
+  __DATA_DIRTY.__data: 0x4e0
+  __DATA_DIRTY.__bss: 0x1510
   __DATA_DIRTY.__common: 0x20
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: A16289C8-C083-3AB1-B2CF-DBFFC9219F1B
-  Functions: 7730
-  Symbols:   11187
+  UUID: C1687FD0-610F-3A30-AB07-4DAF701C5115
+  Functions: 8021
+  Symbols:   11405
   CStrings:  0
 
Symbols:
+ -[AXEventProcessor initWithHIDTapIdentifier:HIDEventTapPriority:shouldMonitorHIDEventsOnly:shouldSeparateHIDStreamsBySenderID:systemEventTapIdentifier:systemEventTapPriority:]
+ -[AXEventProcessor setShouldSeparateHIDStreamsBySenderID:]
+ -[AXEventProcessor shouldSeparateHIDStreamsBySenderID]
+ -[AXEventTapManager installEventTap:identifier:type:skipDeviceMatching:shouldSeparateHIDStreamsBySenderID:filterEvents:matchingServiceHandler:]
+ -[AXEventTapPair setShouldSeparateHIDStreamsBySenderID:]
+ -[AXEventTapPair shouldSeparateHIDStreamsBySenderID]
+ -[AXSettings(AccessibilitySupportFacade) reduceHighlightingEffectsEnabled]
+ -[AXSettings(AccessibilitySupportFacade) setReduceHighlightingEffectsEnabled:]
+ -[AXSettings(LegacyImplementation) setVoiceOverTouchCurtain:]
+ -[AXSettings(LegacyImplementation) voiceOverTouchCurtain]
+ GCC_except_table1048
+ GCC_except_table1055
+ GCC_except_table14
+ GCC_except_table33
+ GCC_except_table38
+ OBJC_IVAR_$_AXEventProcessor._shouldSeparateHIDStreamsBySenderID
+ OBJC_IVAR_$_AXEventTapPair._shouldSeparateHIDStreamsBySenderID
+ _AXClockTimeStringForDateWithTimeZoneIncludingSeconds
+ _AXIsBeatsDevice
+ _AXSSIsAppleInternalBuild
+ _CFStringTransform
+ _NSURLCreationDateKey
+ _OBJC_CLASS_$_NSFileAccessIntent
+ _OBJC_CLASS_$_NSFileCoordinator
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ __55-[AXSettings(LegacyImplementation) voiceOverRotorItems]_block_invoke.1956
+ __61-[AXSettings(LegacyImplementation) resetAllVoiceOverSettings]_block_invoke.2085
+ __64+[AXTripleClickHelpers _localToggleAccessibilityShortcutOption:]_block_invoke.518
+ __64+[AXTripleClickHelpers _localToggleAccessibilityShortcutOption:]_block_invoke.522
+ __83-[AXSettings(LegacyImplementation) updateWithManagedAssetsRepresentation:forGuest:]_block_invoke.2091
+ __AXFallbackDeviceSizeMM_block_invoke.205
+ __AXFallbackDeviceSizeMM_block_invoke.205.cold.1
+ __AXSReduceHighlightingEffectsEnabled
+ __AXSSetReduceHighlightingEffectsEnabled
+ __DATA__TtC22AccessibilityUtilities25AXLiveOnCollectionManager
+ __DATA__TtCC22AccessibilityUtilities25AXLiveOnCollectionManagerP33_D8726E7DC8A860BC324A391CEA7FFF7624LiveOnCollectionSettings
+ __DATA__TtCE22AccessibilityUtilitiesCSo10AXSettings15LiveRecognition
+ __IVARS__TtC22AccessibilityUtilities25AXLiveOnCollectionManager
+ __IVARS__TtCC22AccessibilityUtilities25AXLiveOnCollectionManagerP33_D8726E7DC8A860BC324A391CEA7FFF7624LiveOnCollectionSettings
+ __IVARS__TtCE22AccessibilityUtilitiesCSo10AXSettings15LiveRecognition
+ __METACLASS_DATA__TtC22AccessibilityUtilities25AXLiveOnCollectionManager
+ __METACLASS_DATA__TtCC22AccessibilityUtilities25AXLiveOnCollectionManagerP33_D8726E7DC8A860BC324A391CEA7FFF7624LiveOnCollectionSettings
+ __METACLASS_DATA__TtCE22AccessibilityUtilitiesCSo10AXSettings15LiveRecognition
+ ___175-[AXEventProcessor initWithHIDTapIdentifier:HIDEventTapPriority:shouldMonitorHIDEventsOnly:shouldSeparateHIDStreamsBySenderID:systemEventTapIdentifier:systemEventTapPriority:]_block_invoke
+ ___swift_memcpy0_1
+ ___swift_memcpy112_8
+ ___swift_memcpy24_8
+ ___swift_memcpy88_8
+ __block_literal_global.109
+ __block_literal_global.117
+ __block_literal_global.125
+ __block_literal_global.128
+ __block_literal_global.134
+ __block_literal_global.139
+ __block_literal_global.146
+ __block_literal_global.148
+ __block_literal_global.166
+ __block_literal_global.178
+ __block_literal_global.1950
+ __block_literal_global.1962
+ __block_literal_global.199
+ __block_literal_global.2007
+ __block_literal_global.2027
+ __block_literal_global.2031
+ __block_literal_global.2051
+ __block_literal_global.2062
+ __block_literal_global.2064
+ __block_literal_global.207
+ __block_literal_global.209
+ __block_literal_global.211
+ __block_literal_global.213
+ __block_literal_global.346
+ __block_literal_global.370
+ __block_literal_global.375
+ __block_literal_global.380
+ __block_literal_global.382
+ __block_literal_global.383
+ __block_literal_global.384
+ __block_literal_global.393
+ __block_literal_global.398
+ __block_literal_global.403
+ __block_literal_global.408
+ __block_literal_global.413
+ __block_literal_global.418
+ __block_literal_global.425
+ __block_literal_global.428
+ __block_literal_global.430
+ __block_literal_global.433
+ __block_literal_global.435
+ __block_literal_global.4393
+ __block_literal_global.440
+ __block_literal_global.445
+ __block_literal_global.450
+ __block_literal_global.455
+ __block_literal_global.463
+ __block_literal_global.471
+ __block_literal_global.476
+ __block_literal_global.489
+ __block_literal_global.494
+ __block_literal_global.499
+ __block_literal_global.504
+ __block_literal_global.509
+ __block_literal_global.512
+ __block_literal_global.514
+ __block_literal_global.55
+ __block_literal_global.59
+ __block_literal_global.686
+ __block_literal_global.69
+ __block_literal_global.691
+ __block_literal_global.696
+ __block_literal_global.701
+ __block_literal_global.706
+ __block_literal_global.711
+ __block_literal_global.716
+ __block_literal_global.721
+ __block_literal_global.727
+ __block_literal_global.732
+ __block_literal_global.743
+ __block_literal_global.748
+ __block_literal_global.753
+ __block_literal_global.758
+ __block_literal_global.763
+ __block_literal_global.768
+ __block_literal_global.773
+ __block_literal_global.778
+ __block_literal_global.783
+ __block_literal_global.788
+ __block_literal_global.793
+ __block_literal_global.798
+ __block_literal_global.803
+ __block_literal_global.808
+ __block_literal_global.813
+ __block_literal_global.818
+ __block_literal_global.823
+ __block_literal_global.828
+ __block_literal_global.833
+ __block_literal_global.838
+ __block_literal_global.843
+ __block_literal_global.86
+ __block_literal_global.919
+ __block_literal_global.922
+ __swift_stdlib_bridgeErrorToNSError
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC04LivedE8Settings33_D8726E7DC8A860BC324A391CEA7FFF76LLC06AXCoreB0012AXObservableH0AA11Observation10Observable
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC04LivedE8Settings33_D8726E7DC8A860BC324A391CEA7FFF76LLC06AXCoreB0012AXObservableH0AaG18AXSelectorRoutable
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC04LivedE8Settings33_D8726E7DC8A860BC324A391CEA7FFF76LLC06AXCoreB018AXSelectorRoutableAaG13AXReflectable
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC06LoadedE4ItemVs12IdentifiableAA2IDsAFP_SH
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC0E4ItemV10CodingKeys33_D8726E7DC8A860BC324A391CEA7FFF76LLOSHAASQ
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC0E4ItemV10CodingKeys33_D8726E7DC8A860BC324A391CEA7FFF76LLOs0H3KeyAAs23CustomStringConvertible
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC0E4ItemV10CodingKeys33_D8726E7DC8A860BC324A391CEA7FFF76LLOs0H3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC0E4ItemVSHAASQ
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC0E4ItemVSLAASQ
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC0E4ItemVs12IdentifiableAA2IDsAFP_SH
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC0E7Context33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysOSHAASQ
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC0E7Context33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysOs0P3KeyAAs23CustomStringConvertible
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC0E7Context33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysOs0P3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC12UserFeedback33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysOSHAASQ
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC12UserFeedback33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysOs0Q3KeyAAs23CustomStringConvertible
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC12UserFeedback33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysOs0Q3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC14ExportMetadata33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysOSHAASQ
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC14ExportMetadata33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysOs0Q3KeyAAs23CustomStringConvertible
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC14ExportMetadata33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysOs0Q3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC5TopicOSHAASQ
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC5TopicOs12CaseIterableAA8AllCasessAFP_Sl
+ _associated conformance 22AccessibilityUtilities25AXLiveOnCollectionManagerC5TopicOs12IdentifiableAA2IDsAFP_SH
+ _associated conformance So10AXSettingsC22AccessibilityUtilitiesE15LiveRecognitionC06AXCoreC018AXSelectorRoutableAcF13AXReflectable
+ _associated conformance So10AXSettingsC22AccessibilityUtilitiesE15LiveRecognitionC06AXCoreC020AXObservableSettingsAC11Observation10Observable
+ _associated conformance So10AXSettingsC22AccessibilityUtilitiesE15LiveRecognitionC06AXCoreC020AXObservableSettingsAcF18AXSelectorRoutable
+ _associated conformance So10AXSettingsC22AccessibilityUtilitiesE22PreferredOneShotSourceOSHACSQ
+ _associated conformance So10AXSettingsC22AccessibilityUtilitiesE22PreferredOneShotSourceOs12IdentifiableAC2IDsAFP_SH
+ _associated conformance So16NSURLResourceKeyaSHSCSQ
+ _associated conformance So16NSURLResourceKeyas20_SwiftNewtypeWrapperSCSY
+ _associated conformance So16NSURLResourceKeyas20_SwiftNewtypeWrapperSCs35_HasCustomAnyHashableRepresentation
+ _block_copy_helper
+ _block_descriptor
+ _block_destroy_helper
+ _kCFStringTransformFullwidthHalfwidth
+ _objc_msgSend$URL
+ _objc_msgSend$URLsForDirectory:inDomains:
+ _objc_msgSend$contentsOfDirectoryAtURL:includingPropertiesForKeys:options:error:
+ _objc_msgSend$coordinateAccessWithIntents:queue:byAccessor:
+ _objc_msgSend$effects
+ _objc_msgSend$fileExistsAtPath:
+ _objc_msgSend$initWithBool:
+ _objc_msgSend$initWithDouble:
+ _objc_msgSend$initWithFloat:
+ _objc_msgSend$initWithHIDTapIdentifier:HIDEventTapPriority:shouldMonitorHIDEventsOnly:shouldSeparateHIDStreamsBySenderID:systemEventTapIdentifier:systemEventTapPriority:
+ _objc_msgSend$initWithInteger:
+ _objc_msgSend$initialize
+ _objc_msgSend$installEventTap:identifier:type:skipDeviceMatching:shouldSeparateHIDStreamsBySenderID:filterEvents:matchingServiceHandler:
+ _objc_msgSend$liveCaptionsTranscriberVersion
+ _objc_msgSend$liveSpeechVoiceIdentifierForKeyboardID:
+ _objc_msgSend$moveItemAtURL:toURL:error:
+ _objc_msgSend$pitch
+ _objc_msgSend$postInit
+ _objc_msgSend$readingIntentWithURL:options:
+ _objc_msgSend$selectedSpeechVoiceIdentifiersWithLanguageSource
+ _objc_msgSend$selection
+ _objc_msgSend$setCameraSwitch:
+ _objc_msgSend$setSelection:
+ _objc_msgSend$setShouldSeparateHIDStreamsBySenderID:
+ _objc_msgSend$setUserDefinedName:
+ _objc_msgSend$setVoiceOverEffectiveSpeakingRate:
+ _objc_msgSend$setVoiceOverEffectiveSpeakingVolume:
+ _objc_msgSend$setVoiceOverSpeakingRate:
+ _objc_msgSend$shouldSeparateHIDStreamsBySenderID
+ _objc_msgSend$userDefinedName
+ _objc_msgSend$voiceOverEffectiveSpeakingRate
+ _objc_msgSend$voiceOverEffectiveSpeakingVolume
+ _objc_msgSend$voiceOverSpeakingRate
+ _objc_msgSend$voiceSettings
+ _swift_bridgeObjectRelease_n
+ _swift_bridgeObjectRetain_n
+ _swift_defaultActor_deallocate
+ _swift_defaultActor_destroy
+ _swift_defaultActor_initialize
+ _swift_deletedAsyncMethodErrorTu
+ _symbolic $ss12CaseIterableP
+ _symbolic BD
+ _symbolic SDySS_____G 10Foundation4DataV
+ _symbolic SDy__________G 22AccessibilityUtilities25AXLiveOnCollectionManagerC5TopicO 10Foundation4DateV
+ _symbolic SS5label_SS5valuet
+ _symbolic SS5label_SS5valuetSg
+ _symbolic SS5label______9imageDatat 10Foundation4DataV
+ _symbolic SaySS5label_SS5valuetG
+ _symbolic SaySS5label______9imageDatatG 10Foundation4DataV
+ _symbolic Say_____G 10Foundation11JSONEncoderC16OutputFormattingV
+ _symbolic Say_____G 22AccessibilityUtilities25AXLiveOnCollectionManagerC5TopicO
+ _symbolic ScCy___________pG 10Foundation3URLV s5ErrorP
+ _symbolic So18NSFileAccessIntentC
+ _symbolic So8NSObjectCSg
+ _symbolic _____ 10Foundation3URLV
+ _symbolic _____ 10Foundation4DateV
+ _symbolic _____ 22AccessibilityUtilities25AXLiveOnCollectionManagerC
+ _symbolic _____ 22AccessibilityUtilities25AXLiveOnCollectionManagerC04LivedE8Settings33_D8726E7DC8A860BC324A391CEA7FFF76LLC
+ _symbolic _____ 22AccessibilityUtilities25AXLiveOnCollectionManagerC06LoadedE4ItemV
+ _symbolic _____ 22AccessibilityUtilities25AXLiveOnCollectionManagerC0E4ItemV
+ _symbolic _____ 22AccessibilityUtilities25AXLiveOnCollectionManagerC0E4ItemV10CodingKeys33_D8726E7DC8A860BC324A391CEA7FFF76LLO
+ _symbolic _____ 22AccessibilityUtilities25AXLiveOnCollectionManagerC0E7Context33_D8726E7DC8A860BC324A391CEA7FFF76LLV
+ _symbolic _____ 22AccessibilityUtilities25AXLiveOnCollectionManagerC0E7Context33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysO
+ _symbolic _____ 22AccessibilityUtilities25AXLiveOnCollectionManagerC12UserFeedback33_D8726E7DC8A860BC324A391CEA7FFF76LLV
+ _symbolic _____ 22AccessibilityUtilities25AXLiveOnCollectionManagerC12UserFeedback33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysO
+ _symbolic _____ 22AccessibilityUtilities25AXLiveOnCollectionManagerC14ExportMetadata33_D8726E7DC8A860BC324A391CEA7FFF76LLV
+ _symbolic _____ 22AccessibilityUtilities25AXLiveOnCollectionManagerC14ExportMetadata33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysO
+ _symbolic _____ 22AccessibilityUtilities25AXLiveOnCollectionManagerC5ErrorO
+ _symbolic _____ 22AccessibilityUtilities25AXLiveOnCollectionManagerC5TopicO
+ _symbolic _____ So10AXSettingsC22AccessibilityUtilitiesE15LiveRecognitionC
+ _symbolic _____ So10AXSettingsC22AccessibilityUtilitiesE22PreferredOneShotSourceO
+ _symbolic _____ So16NSURLResourceKeya
+ _symbolic _____Sg_ABt 12TextToSpeech15CoreSynthesizerC5VoiceV
+ _symbolic ___________t 22AccessibilityUtilities25AXLiveOnCollectionManagerC5TopicO 10Foundation4DateV
+ _symbolic ______pSg 15AXCoreUtilities17AXSettingProtocolP
+ _symbolic _____ySDy__________GG 15AXCoreUtilities15AXSettingRecordC 013AccessibilityB025AXLiveOnCollectionManagerC5TopicO 10Foundation4DateV
+ _symbolic _____ySDy__________GGSg 15AXCoreUtilities15AXSettingRecordC 013AccessibilityB025AXLiveOnCollectionManagerC5TopicO 10Foundation4DateV
+ _symbolic _____ySS5label_SS5valuetG s23_ContiguousArrayStorageC
+ _symbolic _____ySS5label______9imageDatatG s23_ContiguousArrayStorageC 10Foundation4DataV
+ _symbolic _____ySS_____G s18_DictionaryStorageC 10Foundation4DataV
+ _symbolic _____y_____G 15AXCoreUtilities15AXSettingRecordC So10AXSettingsC013AccessibilityB0E22PreferredOneShotSourceO
+ _symbolic _____y_____G s11_SetStorageC So16NSURLResourceKeya
+ _symbolic _____y_____G s22KeyedDecodingContainerV 22AccessibilityUtilities25AXLiveOnCollectionManagerC0H4ItemV10CodingKeys33_D8726E7DC8A860BC324A391CEA7FFF76LLO
+ _symbolic _____y_____G s22KeyedDecodingContainerV 22AccessibilityUtilities25AXLiveOnCollectionManagerC0H7Context33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysO
+ _symbolic _____y_____G s22KeyedDecodingContainerV 22AccessibilityUtilities25AXLiveOnCollectionManagerC12UserFeedback33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysO
+ _symbolic _____y_____G s22KeyedDecodingContainerV 22AccessibilityUtilities25AXLiveOnCollectionManagerC14ExportMetadata33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 22AccessibilityUtilities25AXLiveOnCollectionManagerC0H4ItemV10CodingKeys33_D8726E7DC8A860BC324A391CEA7FFF76LLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 22AccessibilityUtilities25AXLiveOnCollectionManagerC0H7Context33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 22AccessibilityUtilities25AXLiveOnCollectionManagerC12UserFeedback33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 22AccessibilityUtilities25AXLiveOnCollectionManagerC14ExportMetadata33_D8726E7DC8A860BC324A391CEA7FFF76LLV10CodingKeysO
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 10Foundation11JSONEncoderC16OutputFormattingV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 10Foundation3URLV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 22AccessibilityUtilities25AXLiveOnCollectionManagerC0H4ItemV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC So16NSURLResourceKeya
+ _symbolic _____y_____GSg 15AXCoreUtilities15AXSettingRecordC So10AXSettingsC013AccessibilityB0E22PreferredOneShotSourceO
+ _symbolic _____y__________G s18_DictionaryStorageC 22AccessibilityUtilities25AXLiveOnCollectionManagerC5TopicO 10Foundation4DateV
+ _type_layout_string 22AccessibilityUtilities25AXLiveOnCollectionManagerC0E7Context33_D8726E7DC8A860BC324A391CEA7FFF76LLV
+ _type_layout_string 22AccessibilityUtilities25AXLiveOnCollectionManagerC12UserFeedback33_D8726E7DC8A860BC324A391CEA7FFF76LLV
+ _type_layout_string 22AccessibilityUtilities25AXLiveOnCollectionManagerC14ExportMetadata33_D8726E7DC8A860BC324A391CEA7FFF76LLV
+ _type_layout_string 22AccessibilityUtilities25AXLiveOnCollectionManagerC5ErrorO
+ objectdestroy.58Tm
+ objectdestroy.79Tm
+ objectdestroy.83Tm
- -[AXEventRepresentation resetInitialTouchCountValueForHidStreamIdentifier:]
- GCC_except_table1046
- GCC_except_table1053
- GCC_except_table32
- GCC_except_table37
- GCC_except_table39
- _AXIsBeatsProductId
- _AX_CGPointInset
- __55-[AXSettings(LegacyImplementation) voiceOverRotorItems]_block_invoke.1914
- __61-[AXSettings(LegacyImplementation) resetAllVoiceOverSettings]_block_invoke.2043
- __64+[AXTripleClickHelpers _localToggleAccessibilityShortcutOption:]_block_invoke.479
- __64+[AXTripleClickHelpers _localToggleAccessibilityShortcutOption:]_block_invoke.483
- __83-[AXSettings(LegacyImplementation) updateWithManagedAssetsRepresentation:forGuest:]_block_invoke.2049
- __AXFallbackDeviceSizeMM_block_invoke.202
- __AXFallbackDeviceSizeMM_block_invoke.202.cold.1
- ___140-[AXEventProcessor initWithHIDTapIdentifier:HIDEventTapPriority:shouldMonitorHIDEventsOnly:systemEventTapIdentifier:systemEventTapPriority:]_block_invoke
- ___swift_mutable_project_boxed_opaque_existential_1
- __block_literal_global.106
- __block_literal_global.114
- __block_literal_global.122
- __block_literal_global.123
- __block_literal_global.131
- __block_literal_global.136
- __block_literal_global.140
- __block_literal_global.143
- __block_literal_global.160
- __block_literal_global.175
- __block_literal_global.1908
- __block_literal_global.1920
- __block_literal_global.196
- __block_literal_global.1965
- __block_literal_global.1985
- __block_literal_global.1989
- __block_literal_global.2009
- __block_literal_global.201
- __block_literal_global.2020
- __block_literal_global.2022
- __block_literal_global.206
- __block_literal_global.208
- __block_literal_global.210
- __block_literal_global.291
- __block_literal_global.297
- __block_literal_global.302
- __block_literal_global.307
- __block_literal_global.312
- __block_literal_global.317
- __block_literal_global.322
- __block_literal_global.334
- __block_literal_global.338
- __block_literal_global.343
- __block_literal_global.348
- __block_literal_global.358
- __block_literal_global.363
- __block_literal_global.368
- __block_literal_global.385
- __block_literal_global.389
- __block_literal_global.394
- __block_literal_global.395
- __block_literal_global.400
- __block_literal_global.405
- __block_literal_global.410
- __block_literal_global.415
- __block_literal_global.423
- __block_literal_global.431
- __block_literal_global.4344
- __block_literal_global.436
- __block_literal_global.441
- __block_literal_global.449
- __block_literal_global.454
- __block_literal_global.459
- __block_literal_global.464
- __block_literal_global.469
- __block_literal_global.473
- __block_literal_global.474
- __block_literal_global.482
- __block_literal_global.486
- __block_literal_global.491
- __block_literal_global.496
- __block_literal_global.501
- __block_literal_global.506
- __block_literal_global.511
- __block_literal_global.516
- __block_literal_global.52
- __block_literal_global.56
- __block_literal_global.66
- __block_literal_global.687
- __block_literal_global.692
- __block_literal_global.703
- __block_literal_global.709
- __block_literal_global.714
- __block_literal_global.719
- __block_literal_global.724
- __block_literal_global.729
- __block_literal_global.734
- __block_literal_global.739
- __block_literal_global.744
- __block_literal_global.749
- __block_literal_global.754
- __block_literal_global.759
- __block_literal_global.764
- __block_literal_global.769
- __block_literal_global.774
- __block_literal_global.779
- __block_literal_global.784
- __block_literal_global.789
- __block_literal_global.794
- __block_literal_global.799
- __block_literal_global.804
- __block_literal_global.83
- __block_literal_global.881
- __block_literal_global.884
- _keypath_setTm
- _swift_makeBoxUnique
- objectdestroy.57Tm
- objectdestroy.63Tm
- objectdestroy.78Tm
- objectdestroy.82Tm

```

## ScreenReader

> `/System/Library/PrivateFrameworks/ScreenReader.framework/Versions/A/ScreenReader`

```diff

-1004.7.1.0.0
-  __TEXT.__text: 0x2ce440
-  __TEXT.__auth_stubs: 0x3b30
-  __TEXT.__objc_methlist: 0x24f50
-  __TEXT.__const: 0x1378
+1005.4.6.2.0
+  __TEXT.__text: 0x2d2fb8
+  __TEXT.__auth_stubs: 0x3c50
+  __TEXT.__objc_methlist: 0x24f98
+  __TEXT.__const: 0x1610
   __TEXT.__gcc_except_tab: 0x30ec
-  __TEXT.__cstring: 0x21694
+  __TEXT.__cstring: 0x217a4
   __TEXT.__dlopen_cstrs: 0x58b
-  __TEXT.__oslogstring: 0xf66
+  __TEXT.__oslogstring: 0xff2
   __TEXT.__ustring: 0x48
-  __TEXT.__swift5_typeref: 0x54c
-  __TEXT.__swift5_capture: 0x3a8
-  __TEXT.__constg_swiftt: 0x498
-  __TEXT.__swift5_reflstr: 0x174
-  __TEXT.__swift5_fieldmd: 0x1c8
+  __TEXT.__swift5_typeref: 0x56e
+  __TEXT.__swift5_capture: 0x388
+  __TEXT.__constg_swiftt: 0x4e0
+  __TEXT.__swift5_reflstr: 0x194
+  __TEXT.__swift5_fieldmd: 0x1ec
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_proto: 0x20
   __TEXT.__swift5_types: 0x24

   __TEXT.__swift_as_ret: 0x7c
   __TEXT.__dof_SCRMapEle: 0x47e
   __TEXT.__dof_SCRSpeech: 0x21a
-  __TEXT.__unwind_info: 0x8980
-  __TEXT.__eh_frame: 0xe30
+  __TEXT.__unwind_info: 0x89f0
+  __TEXT.__eh_frame: 0xf00
   __TEXT.__objc_classname: 0x3361
-  __TEXT.__objc_methname: 0x54bb4
-  __TEXT.__objc_methtype: 0x8267
-  __TEXT.__objc_stubs: 0x3fd20
-  __DATA_CONST.__got: 0x1d58
-  __DATA_CONST.__const: 0x2178
+  __TEXT.__objc_methname: 0x54c50
+  __TEXT.__objc_methtype: 0x824d
+  __TEXT.__objc_stubs: 0x3fd80
+  __DATA_CONST.__got: 0x1d70
+  __DATA_CONST.__const: 0x2180
   __DATA_CONST.__objc_classlist: 0xd60
   __DATA_CONST.__objc_catlist: 0x78
   __DATA_CONST.__objc_protolist: 0x258
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x132b8
+  __DATA_CONST.__objc_selrefs: 0x132e0
   __DATA_CONST.__objc_protorefs: 0x58
   __DATA_CONST.__objc_superrefs: 0x9d0
-  __DATA_CONST.__objc_arraydata: 0x7d8
-  __AUTH_CONST.__auth_got: 0x1da8
-  __AUTH_CONST.__auth_ptr: 0x270
-  __AUTH_CONST.__const: 0x45a0
-  __AUTH_CONST.__cfstring: 0x251a0
-  __AUTH_CONST.__objc_const: 0x30b80
-  __AUTH_CONST.__objc_arrayobj: 0x1b0
+  __DATA_CONST.__objc_arraydata: 0x810
+  __AUTH_CONST.__auth_got: 0x1e38
+  __AUTH_CONST.__auth_ptr: 0x280
+  __AUTH_CONST.__const: 0x45c8
+  __AUTH_CONST.__cfstring: 0x25300
+  __AUTH_CONST.__objc_const: 0x30c50
+  __AUTH_CONST.__objc_arrayobj: 0x1c8
   __AUTH_CONST.__objc_intobj: 0x15a8
   __AUTH_CONST.__objc_doubleobj: 0xb0
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_floatobj: 0x10
   __AUTH.__objc_data: 0x8810
-  __AUTH.__data: 0x4b0
-  __DATA.__objc_ivar: 0x19b8
-  __DATA.__data: 0x2178
+  __AUTH.__data: 0x510
+  __DATA.__objc_ivar: 0x19c0
+  __DATA.__data: 0x21b0
   __DATA.__bss: 0x10d0
   __DATA.__common: 0xf8
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: F1F4AE1A-0D23-344E-BE83-835DAA43DB72
-  Functions: 13576
-  Symbols:   29544
+  UUID: 0A731A3A-0338-3108-97D3-6470F09F04EB
+  Functions: 13618
+  Symbols:   29568
   CStrings:  0
 
Symbols:
+ +[SCRDescriptionUtilities mathDescription:]
+ +[SCRLanguageUtilities languageCanonicalFormToGeneralLanguage:]
+ -[SCRAppStoreSection addItemDescriptionForInteractionToRequest:]
+ -[SCRElement isClickable]
+ -[SCRImage statusDescription]
+ -[SCROutputBrailleComponent _speakUntranslatedText:speakLiterally:wasDeleted:]
+ -[SCROutputPunctuationExpansion _replacementStringForSubstitutionString:repeatCount:speakWithCount:]
+ -[SCROutputPunctuationExpansion _spokenStringForIndentationResult:stringsFileName:domainIdentifier:punctuationSettings:]
+ -[SCROutputPunctuationExpansion _spokenStringForPunctuationResult:stringsFileName:domainIdentifier:punctuationSettings:locale:]
+ -[SCROutputPunctuationExpansion _spokenStringForUnalignedIndentation:stringsFileName:domainIdentifier:punctuationSettings:]
+ -[SCROutputPunctuationExpansion _spokenStringForWhitespaceResult:]
+ -[SCROutputQueue runnerFinish:outputIdentifier:runnerName:]
+ -[SCRVisualsManager lastDrawnCursorOptionsLock]
+ -[SCRVisualsManager lastDrawnCursorOptions]
+ -[SCRVisualsManager setLastDrawnCursorOptionsLock:]
+ GCC_except_table254
+ GCC_except_table33
+ GCC_except_table457
+ OBJC_IVAR_$_SCROutputManager._outputQueues
+ OBJC_IVAR_$_SCRVisualsManager._lastDrawnCursorOptionsLock
+ _AXESynthesizedEventSourceID
+ __60-[SCRElement _highlightForDirectInteractMode:inApplication:]_block_invoke.596
+ __60-[SCRElement _highlightForDirectInteractMode:inApplication:]_block_invoke_2.597
+ __63-[SCRTextField _registerSharedFocusUIElement:createdUIElement:]_block_invoke.61
+ __63-[SCRTextField _registerSharedFocusUIElement:createdUIElement:]_block_invoke_2.65
+ ____eventBrailleKeyboardInputDisabled_block_invoke
+ ___block_descriptor_112_e8_32s40s48s56s64s72s80r88r96r104r_e72_"NSString"40?0"SCROutputSubstitutionParserResult"8{_NSRange=QQ}16^B32l
+ ___block_descriptor_80_e8_32s40s48s56s64r72r_e55_v48?0"SCROutputAction"8Q16^B24^B32"NSMutableArray"40l
+ ___swift_allocate_value_buffer
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ ___swift_project_value_buffer
+ __block_literal_global.316
+ __block_literal_global.318
+ __block_literal_global.338
+ __block_literal_global.460
+ __block_literal_global.589
+ __block_literal_global.599
+ __block_literal_global.650
+ __block_literal_global.658
+ __block_literal_global.687
+ __block_literal_global.98
+ __eventBrailleConfigChanged
+ __os_signpost_emit_with_name_impl
+ _kSCRQueuedRequestContentCallback
+ _kSCRQueuedRequestNotification
+ _objc_msgSend$_accessibilityMathEquation
+ _objc_msgSend$_replacementStringForSubstitutionString:repeatCount:speakWithCount:
+ _objc_msgSend$_speakUntranslatedText:speakLiterally:wasDeleted:
+ _objc_msgSend$_spokenStringForIndentationResult:stringsFileName:domainIdentifier:punctuationSettings:
+ _objc_msgSend$_spokenStringForPunctuationResult:stringsFileName:domainIdentifier:punctuationSettings:locale:
+ _objc_msgSend$_spokenStringForUnalignedIndentation:stringsFileName:domainIdentifier:punctuationSettings:
+ _objc_msgSend$_spokenStringForWhitespaceResult:
+ _objc_msgSend$addNonInterruptibleQueueIdentifiers:
+ _objc_msgSend$canSpeakString:letterOnly:
+ _objc_msgSend$hasActiveNonSystemBrailleDevice
+ _objc_msgSend$languageCanonicalFormToGeneralLanguage:
+ _objc_msgSend$lastDrawnCursorOptions
+ _objc_msgSend$mathDescription:
+ _objc_msgSend$runnerFinish:outputIdentifier:runnerName:
+ _os_signpost_enabled
+ _os_signpost_id_make_with_pointer
+ _swift_bridgeObjectRelease_n
+ _swift_bridgeObjectRetain_n
+ _swift_slowAlloc
+ _swift_slowDealloc
+ _symbolic _____y_____G s23_ContiguousArrayStorageC s5UInt8V
+ _symbolic _____y_____ShySSGG s18_DictionaryStorageC s6UInt64V
+ block_copy_helper.31
+ block_copy_helper.41
+ block_copy_helper.51
+ block_copy_helper.73
+ block_copy_helper.78
+ block_copy_helper.81
+ block_descriptor.33
+ block_descriptor.43
+ block_descriptor.53
+ block_descriptor.75
+ block_descriptor.80
+ block_descriptor.83
+ block_destroy_helper.32
+ block_destroy_helper.42
+ block_destroy_helper.52
+ block_destroy_helper.74
+ block_destroy_helper.79
+ block_destroy_helper.82
+ objectdestroy.62Tm
- +[SCRLanguageUtilities LanguageCanonicalFormToGeneralLanguage:]
- +[SCRLanguageUtilities generalLanguageID:]
- +[SCRLanguageUtilities languageIDFromVoiceID:]
- -[SCRAppStoreCollectionItem addItemDescriptionForFallbackToRequest:]
- -[SCROutputBrailleComponent _speakUntranslatedText:speakLiterally:]
- -[SCROutputPunctuationExpansion _pitchBaseDeltaForAction:outputManager:]
- -[SCROutputPunctuationExpansion _replacementStringForSubstitutionString:repeatCount:speakWithCount:pitchBaseDelta:]
- -[SCROutputPunctuationExpansion _spokenStringForIndentationResult:stringsFileName:domainIdentifier:pitchBaseDelta:punctuationSettings:]
- -[SCROutputPunctuationExpansion _spokenStringForPunctuationResult:stringsFileName:domainIdentifier:pitchBaseDelta:punctuationSettings:locale:]
- -[SCROutputPunctuationExpansion _spokenStringForUnalignedIndentation:stringsFileName:domainIdentifier:pitchBaseDelta:punctuationSettings:]
- -[SCROutputPunctuationExpansion _spokenStringForWhitespaceResult:pitchBaseDelta:]
- -[SCRTextField isClickable]
- GCC_except_table253
- GCC_except_table456
- __60-[SCRElement _highlightForDirectInteractMode:inApplication:]_block_invoke.592
- __60-[SCRElement _highlightForDirectInteractMode:inApplication:]_block_invoke_2.593
- __63-[SCRTextField _registerSharedFocusUIElement:createdUIElement:]_block_invoke.60
- __63-[SCRTextField _registerSharedFocusUIElement:createdUIElement:]_block_invoke_2.64
- ___block_descriptor_116_e8_32s40s48s56s64s72s80r88r96r104r_e72_"NSString"40?0"SCROutputSubstitutionParserResult"8{_NSRange=QQ}16^B32l
- ___block_descriptor_88_e8_32s40s48s56s64s72r80r_e55_v48?0"SCROutputAction"8Q16^B24^B32"NSMutableArray"40l
- ___copy_helper_block_e8_32s40s48s56s64s72r80r
- ___destroy_helper_block_e8_32s40s48s56s64s72r80r
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.102
- __block_literal_global.104
- __block_literal_global.311
- __block_literal_global.315
- __block_literal_global.317
- __block_literal_global.337
- __block_literal_global.456
- __block_literal_global.585
- __block_literal_global.595
- __block_literal_global.604
- __block_literal_global.629
- __block_literal_global.649
- __block_literal_global.657
- __block_literal_global.686
- _kSCRVoiceMappingPitchBaseDeltaKey
- _objc_msgSend$LanguageCanonicalFormToGeneralLanguage:
- _objc_msgSend$_lastDrawnCursorOptions
- _objc_msgSend$_pitchBaseDeltaForAction:outputManager:
- _objc_msgSend$_replacementStringForSubstitutionString:repeatCount:speakWithCount:pitchBaseDelta:
- _objc_msgSend$_speakUntranslatedText:speakLiterally:
- _objc_msgSend$_spokenStringForIndentationResult:stringsFileName:domainIdentifier:pitchBaseDelta:punctuationSettings:
- _objc_msgSend$_spokenStringForPunctuationResult:stringsFileName:domainIdentifier:pitchBaseDelta:punctuationSettings:locale:
- _objc_msgSend$_spokenStringForUnalignedIndentation:stringsFileName:domainIdentifier:pitchBaseDelta:punctuationSettings:
- _objc_msgSend$_spokenStringForWhitespaceResult:pitchBaseDelta:
- _objc_msgSend$generalLanguageID:
- _objc_msgSend$voiceSelection
- block_copy_helper.25
- block_copy_helper.35
- block_copy_helper.71
- block_copy_helper.76
- block_copy_helper.79
- block_descriptor.27
- block_descriptor.37
- block_descriptor.73
- block_descriptor.78
- block_descriptor.81
- block_destroy_helper.26
- block_destroy_helper.36
- block_destroy_helper.72
- block_destroy_helper.77
- block_destroy_helper.80
- objectdestroy.60Tm

```

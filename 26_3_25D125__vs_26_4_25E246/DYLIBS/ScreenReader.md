## ScreenReader

> `/System/Library/PrivateFrameworks/ScreenReader.framework/Versions/A/ScreenReader`

```diff

-1005.4.19.0.0
-  __TEXT.__text: 0x2d2e14
+1005.17.0.0.0
+  __TEXT.__text: 0x2db050
   __TEXT.__auth_stubs: 0x3c50
-  __TEXT.__objc_methlist: 0x24fa0
-  __TEXT.__const: 0x1610
-  __TEXT.__gcc_except_tab: 0x30f8
-  __TEXT.__cstring: 0x21744
+  __TEXT.__objc_methlist: 0x25030
+  __TEXT.__const: 0x15e8
+  __TEXT.__gcc_except_tab: 0x2b94
+  __TEXT.__cstring: 0x20e24
   __TEXT.__dlopen_cstrs: 0x58b
-  __TEXT.__oslogstring: 0xff2
+  __TEXT.__oslogstring: 0xfc2
   __TEXT.__ustring: 0x48
-  __TEXT.__swift5_typeref: 0x56e
+  __TEXT.__swift5_typeref: 0x584
   __TEXT.__swift5_capture: 0x388
-  __TEXT.__constg_swiftt: 0x4e0
+  __TEXT.__constg_swiftt: 0x510
   __TEXT.__swift5_reflstr: 0x194
   __TEXT.__swift5_fieldmd: 0x1ec
   __TEXT.__swift5_builtin: 0x14

   __TEXT.__swift_as_ret: 0x7c
   __TEXT.__dof_SCRMapEle: 0x47e
   __TEXT.__dof_SCRSpeech: 0x21a
-  __TEXT.__unwind_info: 0x89f0
-  __TEXT.__eh_frame: 0xf00
-  __TEXT.__objc_classname: 0x3361
-  __TEXT.__objc_methname: 0x54c0b
-  __TEXT.__objc_methtype: 0x824d
-  __TEXT.__objc_stubs: 0x3fd00
-  __DATA_CONST.__got: 0x1d78
+  __TEXT.__unwind_info: 0x9308
+  __TEXT.__eh_frame: 0xe18
+  __TEXT.__objc_classname: 0x3531
+  __TEXT.__objc_methname: 0x55367
+  __TEXT.__objc_methtype: 0x83a7
+  __TEXT.__objc_stubs: 0x402a0
+  __DATA_CONST.__got: 0x1dc8
   __DATA_CONST.__const: 0x2180
   __DATA_CONST.__objc_classlist: 0xd60
   __DATA_CONST.__objc_catlist: 0x78
   __DATA_CONST.__objc_protolist: 0x258
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x132c8
+  __DATA_CONST.__objc_selrefs: 0x13340
   __DATA_CONST.__objc_protorefs: 0x58
-  __DATA_CONST.__objc_superrefs: 0x9d0
+  __DATA_CONST.__objc_superrefs: 0x9c8
   __DATA_CONST.__objc_arraydata: 0x810
   __AUTH_CONST.__auth_got: 0x1e38
   __AUTH_CONST.__auth_ptr: 0x288
   __AUTH_CONST.__const: 0x45c8
-  __AUTH_CONST.__cfstring: 0x25280
-  __AUTH_CONST.__objc_const: 0x30c50
+  __AUTH_CONST.__cfstring: 0x25300
+  __AUTH_CONST.__objc_const: 0x30c70
   __AUTH_CONST.__objc_arrayobj: 0x1c8
   __AUTH_CONST.__objc_intobj: 0x15a8
   __AUTH_CONST.__objc_doubleobj: 0xb0
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_floatobj: 0x10
-  __AUTH.__objc_data: 0x8810
+  __AUTH.__objc_data: 0x8840
   __AUTH.__data: 0x510
-  __DATA.__objc_ivar: 0x19c0
-  __DATA.__data: 0x21b0
+  __DATA.__objc_ivar: 0x19c4
+  __DATA.__data: 0x21c8
   __DATA.__bss: 0x10c0
   __DATA.__common: 0xf8
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 8D431D1D-9368-38E2-B6DC-4432C84A827E
-  Functions: 13619
-  Symbols:   29562
+  UUID: B444B6D4-A36E-39AC-A853-99DBF661A76A
+  Functions: 13662
+  Symbols:   29642
   CStrings:  0
 
Symbols:
+ +[SCRApplication setShowAnnouncementHighlights:]
+ +[SCRApplication showAnnouncementHighlights]
+ -[SCRApplication _drawAnnouncementHighlight:]
+ -[SCRApplication _restoreNormalCursorAfterAnnouncement]
+ -[SCRApplication cancelAnnouncementTimer]
+ -[SCRApplication lastHighlightedElement]
+ -[SCRApplication setLastHighlightedElement:]
+ -[SCRCUserDefaults(SCRCUserDefaultsNavigationConvenience) setShowAnnouncementHighlights:]
+ -[SCRCUserDefaults(SCRCUserDefaultsNavigationConvenience) showAnnouncementHighlights]
+ -[SCRFocusCursorDrawingOptions hasGlow]
+ -[SCRFocusCursorDrawingOptions setHasGlow:]
+ -[SCROutputBrailleComponent handleUserEventOccured]
+ -[SCRSpeechAttributeGuide _targetVoiceRotorID]
+ -[SCRTable addSummaryForRow:request:onlyWhenChanged:]
+ -[SCRTextElement _delayedEchoPopupSelectionChange:]
+ -[SCRWorkspace isInteractingWithSharedScreen]
+ -[SCRWorkspace setIsInteractingWithSharedScreen:]
+ -[SCRWorkspace setShowAnnouncementHighlights:]
+ -[SCRWorkspace showAnnouncementHighlights]
+ -[SCRWorkspace(SCRWorkspaceEventHandler) toggleShowAnnouncementHighlightsHandler:]
+ GCC_except_table160
+ GCC_except_table167
+ GCC_except_table208
+ GCC_except_table244
+ GCC_except_table264
+ GCC_except_table271
+ GCC_except_table275
+ GCC_except_table342
+ GCC_except_table41
+ GCC_except_table47
+ GCC_except_table51
+ GCC_except_table93
+ OBJC_IVAR_$_SCRApplication._announcementHighlightTimer
+ OBJC_IVAR_$_SCRApplication._lastHighlightedElement
+ OBJC_IVAR_$_SCRFocusCursorDrawingOptions._hasGlow
+ OBJC_IVAR_$_SCROutputBrailleComponent._activeNonSystemDisplayCount
+ _NSPasteboardTypeString
+ _OBJC_CLASS_$_NSPasteboard
+ _OBJC_CLASS_$_SCRO2DBrailleData
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ _PROTOCOLS_SCROutputCoreSpeechComponent.23
+ __112-[SCRWorkspace(SCRWorkspaceEventHandler) _windowAdjustmentUpDownEventHandler:increaseCommand:withShiftModifier:]_block_invoke.938
+ __112-[SCRWorkspace(SCRWorkspaceEventHandler) _windowAdjustmentUpDownEventHandler:increaseCommand:withShiftModifier:]_block_invoke_2.939
+ __115-[SCRWorkspace(SCRWorkspaceEventHandler) _windowAdjustmentLeftRightEventHandler:increaseCommand:withShiftModifier:]_block_invoke.942
+ __115-[SCRWorkspace(SCRWorkspaceEventHandler) _windowAdjustmentLeftRightEventHandler:increaseCommand:withShiftModifier:]_block_invoke_2.943
+ __41-[SCRApplication _announcementRequested:]_block_invoke.645
+ __53-[SCRWorkspace _appAndWindowDictionaryForWorkspaces:]_block_invoke.475
+ __74-[SCROutputBrailleComponent handleBrailleKeyboardInput:keyDown:chordOnly:]_block_invoke.383
+ __74-[SCROutputBrailleComponent handleBrailleKeyboardInput:keyDown:chordOnly:]_block_invoke.424
+ __block_literal_global.1251
+ __block_literal_global.1295
+ __block_literal_global.1426
+ __block_literal_global.193
+ __block_literal_global.204
+ __block_literal_global.315
+ __block_literal_global.317
+ __block_literal_global.337
+ __block_literal_global.386
+ __block_literal_global.439
+ __block_literal_global.442
+ __block_literal_global.471
+ __block_literal_global.556
+ __block_literal_global.609
+ __block_literal_global.634
+ __block_literal_global.654
+ __block_literal_global.662
+ __block_literal_global.691
+ __block_literal_global.710
+ __block_literal_global.920
+ __block_literal_global.975
+ _kSCRCUserDefaultsShowAnnouncementHighlights
+ _kSCROBrailleDisplayIsMultiLine
+ _objc_msgSend$_SpeechSynthesizerConsoleSerialDispatchQueue
+ _objc_msgSend$_drawAnnouncementHighlight:
+ _objc_msgSend$_targetVoiceRotorID
+ _objc_msgSend$addSummaryForRow:request:onlyWhenChanged:
+ _objc_msgSend$cancelAnnouncementTimer
+ _objc_msgSend$dispatchNext
+ _objc_msgSend$dispatchWithDelayed:
+ _objc_msgSend$enqueue:
+ _objc_msgSend$finalMapFeatureTypeString:isFocused:
+ _objc_msgSend$generalPasteboard
+ _objc_msgSend$getCategoryEnabled:
+ _objc_msgSend$getPitchForVoiceId:
+ _objc_msgSend$getRateForVoiceId:
+ _objc_msgSend$getShouldShortCircuitSpeechSynthesizer
+ _objc_msgSend$getVolumeForVoiceId:
+ _objc_msgSend$handleSpeechEventForAction:isSpeechEnabled:
+ _objc_msgSend$hasGlow
+ _objc_msgSend$initWithStrings:focusedIndex:truncateStrings:alignAtTop:
+ _objc_msgSend$isCharacterSupported:characterRange:
+ _objc_msgSend$isLiteralCharactersAction:
+ _objc_msgSend$isSpeakingRequest
+ _objc_msgSend$isTextAttributeAction:
+ _objc_msgSend$legacyPitchForLanguageID:
+ _objc_msgSend$legacyRateForLanguageID:
+ _objc_msgSend$legacySelectedLanguageID
+ _objc_msgSend$legacySpeechVoiceIDForLanguageID:
+ _objc_msgSend$legacyVolumeForLanguageID:
+ _objc_msgSend$localizedNFDString:locale:
+ _objc_msgSend$localizedStringForComposedCharacterString:prefix:locale:
+ _objc_msgSend$mapFeatureTypeString:
+ _objc_msgSend$relativePitchChange:key:
+ _objc_msgSend$removeJob:
+ _objc_msgSend$replaceMathCharactersInAction:
+ _objc_msgSend$replaceUnspeakableAction:
+ _objc_msgSend$replaceWithUserSubstitutions:
+ _objc_msgSend$setActions:
+ _objc_msgSend$setHasGlow:
+ _objc_msgSend$setIsInteractingWithSharedScreen:
+ _objc_msgSend$setIsSpeakingRequest:
+ _objc_msgSend$setLastHighlightedElement:
+ _objc_msgSend$setLegacySpeechCustomizedLanguageIDs:
+ _objc_msgSend$setLegacySpeechVoiceIDForLanguageID:value:
+ _objc_msgSend$setPitch:forVoiceId:
+ _objc_msgSend$setPlanarData:
+ _objc_msgSend$setPriority:
+ _objc_msgSend$setRate:forVoiceId:
+ _objc_msgSend$setScreenSharingVoiceRotorId:
+ _objc_msgSend$setShowAnnouncementHighlights:
+ _objc_msgSend$setVolume:forVoiceId:
+ _objc_msgSend$showAnnouncementHighlights
+ _objc_msgSend$speak:owner:
+ _objc_msgSend$stringForType:
+ _objc_msgSend$updatePunctuationSettings:
+ _objc_msgSend$voiceSelection
+ _symbolic _____Sg_ABt 10Foundation6LocaleV6RegionV
+ _symbolic ______pSg 15AXCoreUtilities17AXSettingProtocolP
+ block_copy_helper.10
+ block_copy_helper.20
+ block_copy_helper.32
+ block_copy_helper.42
+ block_copy_helper.52
+ block_copy_helper.74
+ block_copy_helper.79
+ block_copy_helper.82
+ block_descriptor.12
+ block_descriptor.22
+ block_descriptor.34
+ block_descriptor.44
+ block_descriptor.54
+ block_descriptor.76
+ block_descriptor.81
+ block_descriptor.84
+ block_destroy_helper.11
+ block_destroy_helper.21
+ block_destroy_helper.33
+ block_destroy_helper.43
+ block_destroy_helper.53
+ block_destroy_helper.75
+ block_destroy_helper.80
+ block_destroy_helper.83
+ objectdestroy.63Tm
- -[SCRSafariAddressSearchTextField _elementWasDestroyed:]
- -[SCRSafariAddressSearchTextField _handlePopupSelectionChange]
- -[SCRSafariAddressSearchTextField _inputInProgressWhilePopupIsDisplayed]
- -[SCRSafariAddressSearchTextField _lastSelectedElementText]
- -[SCRSafariAddressSearchTextField _lastSelectedIndex]
- -[SCRSafariAddressSearchTextField _outputSelection]
- -[SCRSafariAddressSearchTextField _popupSelectionDidChange:]
- -[SCRSafariAddressSearchTextField _selectedIndex]
- -[SCRSafariAddressSearchTextField keyboardHandler:request:]
- -[SCRSafariAddressSearchTextField set_inputInProgressWhilePopupIsDisplayed:]
- -[SCRSafariAddressSearchTextField set_lastSelectedElementText:]
- -[SCRSafariAddressSearchTextField set_lastSelectedIndex:]
- -[SCRSafariAutoSuggestionTable addSummaryForRow:request:]
- -[SCRTextElement _echoPopupSelectionChange]
- GCC_except_table152
- GCC_except_table165
- GCC_except_table204
- GCC_except_table243
- GCC_except_table263
- GCC_except_table270
- GCC_except_table274
- GCC_except_table338
- GCC_except_table40
- GCC_except_table91
- OBJC_IVAR_$_SCRSafariAddressSearchTextField.__inputInProgressWhilePopupIsDisplayed
- OBJC_IVAR_$_SCRSafariAddressSearchTextField.__lastSelectedElementText
- OBJC_IVAR_$_SCRSafariAddressSearchTextField.__lastSelectedIndex
- _PROTOCOLS_SCROutputCoreSpeechComponent.22
- __112-[SCRWorkspace(SCRWorkspaceEventHandler) _windowAdjustmentUpDownEventHandler:increaseCommand:withShiftModifier:]_block_invoke.933
- __112-[SCRWorkspace(SCRWorkspaceEventHandler) _windowAdjustmentUpDownEventHandler:increaseCommand:withShiftModifier:]_block_invoke_2.934
- __115-[SCRWorkspace(SCRWorkspaceEventHandler) _windowAdjustmentLeftRightEventHandler:increaseCommand:withShiftModifier:]_block_invoke.937
- __115-[SCRWorkspace(SCRWorkspaceEventHandler) _windowAdjustmentLeftRightEventHandler:increaseCommand:withShiftModifier:]_block_invoke_2.938
- __53-[SCRWorkspace _appAndWindowDictionaryForWorkspaces:]_block_invoke.474
- __74-[SCROutputBrailleComponent handleBrailleKeyboardInput:keyDown:chordOnly:]_block_invoke.382
- __74-[SCROutputBrailleComponent handleBrailleKeyboardInput:keyDown:chordOnly:]_block_invoke.423
- __block_literal_global.1246
- __block_literal_global.1284
- __block_literal_global.1415
- __block_literal_global.192
- __block_literal_global.203
- __block_literal_global.316
- __block_literal_global.318
- __block_literal_global.338
- __block_literal_global.384
- __block_literal_global.435
- __block_literal_global.438
- __block_literal_global.470
- __block_literal_global.555
- __block_literal_global.650
- __block_literal_global.658
- __block_literal_global.687
- __block_literal_global.698
- __block_literal_global.909
- __block_literal_global.964
- _kSCRCUserDefaultsVODisabledByManagedPreferences
- _malloc
- _objc_msgSend$_echoPopupSelectionChange
- _objc_msgSend$_inputInProgressWhilePopupIsDisplayed
- _objc_msgSend$_lastSelectedElementText
- _objc_msgSend$_lastSelectedIndex
- _objc_msgSend$_selectedIndex
- _objc_msgSend$_selectionHandler
- _objc_msgSend$set_inputInProgressWhilePopupIsDisplayed:
- _objc_msgSend$set_lastSelectedElementText:
- _objc_msgSend$set_lastSelectedIndex:
- block_copy_helper.19
- block_copy_helper.31
- block_copy_helper.41
- block_copy_helper.51
- block_copy_helper.73
- block_copy_helper.78
- block_copy_helper.81
- block_copy_helper.9
- block_descriptor.11
- block_descriptor.21
- block_descriptor.33
- block_descriptor.43
- block_descriptor.53
- block_descriptor.75
- block_descriptor.80
- block_descriptor.83
- block_destroy_helper.10
- block_destroy_helper.20
- block_destroy_helper.32
- block_destroy_helper.42
- block_destroy_helper.52
- block_destroy_helper.74
- block_destroy_helper.79
- block_destroy_helper.82
- objectdestroy.62Tm

```

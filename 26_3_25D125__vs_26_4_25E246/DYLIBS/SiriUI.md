## SiriUI

> `/System/Library/PrivateFrameworks/SiriUI.framework/Versions/A/SiriUI`

```diff

-3515.3.1.0.0
-  __TEXT.__text: 0xe545c
-  __TEXT.__auth_stubs: 0x20b0
-  __TEXT.__objc_methlist: 0x115e0
-  __TEXT.__const: 0x2324
-  __TEXT.__cstring: 0xe48b
-  __TEXT.__gcc_except_tab: 0x1538
-  __TEXT.__oslogstring: 0x6a78
+3520.76.2.14.1
+  __TEXT.__text: 0xe5c94
+  __TEXT.__auth_stubs: 0x20a0
+  __TEXT.__objc_methlist: 0x11728
+  __TEXT.__const: 0x23c4
+  __TEXT.__cstring: 0xd40b
+  __TEXT.__gcc_except_tab: 0x1478
+  __TEXT.__oslogstring: 0x6c1b
   __TEXT.__ustring: 0x2a
   __TEXT.__dlopen_cstrs: 0x4e
-  __TEXT.__swift5_typeref: 0x1652
+  __TEXT.__swift5_typeref: 0x1674
   __TEXT.__swift5_capture: 0x1e0
   __TEXT.__swift5_reflstr: 0x59d
   __TEXT.__swift5_assocty: 0x260

   __TEXT.__swift5_protos: 0x8
   __TEXT.__swift_as_entry: 0x8
   __TEXT.__swift_as_ret: 0x8
-  __TEXT.__unwind_info: 0x4070
-  __TEXT.__eh_frame: 0x5b4
-  __TEXT.__objc_classname: 0x200c
-  __TEXT.__objc_methname: 0x2d44d
-  __TEXT.__objc_methtype: 0x9bff
-  __TEXT.__objc_stubs: 0x1db80
-  __DATA_CONST.__got: 0x16d8
+  __TEXT.__unwind_info: 0x4248
+  __TEXT.__eh_frame: 0x5ac
+  __TEXT.__objc_classname: 0x24d5
+  __TEXT.__objc_methname: 0x2e2f1
+  __TEXT.__objc_methtype: 0x9ef4
+  __TEXT.__objc_stubs: 0x1e4e0
+  __DATA_CONST.__got: 0x1710
   __DATA_CONST.__const: 0x7c0
-  __DATA_CONST.__objc_classlist: 0x618
+  __DATA_CONST.__objc_classlist: 0x610
   __DATA_CONST.__objc_catlist: 0x180
-  __DATA_CONST.__objc_protolist: 0x3f8
+  __DATA_CONST.__objc_protolist: 0x3f0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xa5b8
+  __DATA_CONST.__objc_selrefs: 0xa698
   __DATA_CONST.__objc_protorefs: 0x88
-  __DATA_CONST.__objc_superrefs: 0x430
-  __DATA_CONST.__objc_arraydata: 0x1b8
-  __AUTH_CONST.__auth_got: 0x1068
-  __AUTH_CONST.__auth_ptr: 0x5a8
-  __AUTH_CONST.__const: 0x3618
-  __AUTH_CONST.__cfstring: 0x5fa0
-  __AUTH_CONST.__objc_const: 0x26b38
+  __DATA_CONST.__objc_superrefs: 0x428
+  __DATA_CONST.__objc_arraydata: 0x198
+  __AUTH_CONST.__auth_got: 0x1060
+  __AUTH_CONST.__auth_ptr: 0x5b0
+  __AUTH_CONST.__const: 0x3678
+  __AUTH_CONST.__cfstring: 0x5f20
+  __AUTH_CONST.__objc_const: 0x26bf0
   __AUTH_CONST.__objc_intobj: 0x138
   __AUTH_CONST.__objc_doubleobj: 0xd0
-  __AUTH_CONST.__objc_arrayobj: 0x1e0
+  __AUTH_CONST.__objc_arrayobj: 0x1b0
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH.__objc_data: 0x3178
+  __AUTH.__objc_data: 0x3128
   __AUTH.__data: 0x5e8
-  __DATA.__objc_ivar: 0xebc
-  __DATA.__data: 0x3388
+  __DATA.__objc_ivar: 0xec8
+  __DATA.__data: 0x3338
   __DATA.__objc_stublist: 0x8
   __DATA.__bss: 0x1798
   __DATA.__common: 0x4e0
   __DATA_DIRTY.__objc_data: 0x16f8
   __DATA_DIRTY.__data: 0x4b0
-  __DATA_DIRTY.__bss: 0x5c8
+  __DATA_DIRTY.__bss: 0x5c0
   __DATA_DIRTY.__common: 0x18
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: FFFDCCE7-2F88-3D9E-B948-3FCDEDCCC19D
-  Functions: 6387
-  Symbols:   14214
+  UUID: 7710A257-C41D-3711-9F0C-3BBD3C772C28
+  Functions: 6434
+  Symbols:   14384
   CStrings:  0
 
Symbols:
+ -[AFUISiriViewController siriViewWantsToTapPreferredButton:]
+ -[SVSSiriViewController _handlePreviousConversationRestoration:]
+ -[SVSSiriViewController sendKeyEventToResultsViewRemovingResponder:]
+ -[SVSSiriViewController shouldMoveSiriToWindowFromNCIfNecessaryWithCompletion:]
+ -[SVSSiriViewController updateStatusViewHeight:textViewHeight:]
+ -[SiriUISiriStatusView clearTextFieldQueryHistory]
+ -[SiriUISiriStatusView resetTextFieldHistoryNavigation]
+ -[SiriUISiriStatusView shouldMoveSiriToWindowFromNCIfNecessaryWithCompletion:]
+ -[SiriUISiriStatusView textInputFieldDidChangeForHistory:]
+ -[SiriUISiriView siriStatusViewWantsToTapPreferredButton:]
+ -[SiriUISystemAssistantExperiencePresentation _activeConversationDidChangeWithMiniSnippetModel:]
+ -[SiriUISystemAssistantExperiencePresentation previousConversationDidLoad:withMiniSnippetModel:]
+ -[SiriUISystemAssistantExperiencePresentation sendKeyEventToResultsViewRemovingResponder:]
+ -[SiriUISystemAssistantExperiencePresentation shouldMoveSiriToWindowFromNCIfNecessaryWithCompletion:]
+ -[SiriUISystemAssistantExperiencePresentation siriDidDeactivate]
+ -[SiriUISystemAssistantExperiencePresentation speechRecordingDidEndForRequest:onAVRecordRoute:]
+ -[SiriUISystemAssistantExperiencePresentation updateStatusViewHeight:textFieldHeight:]
+ -[SiriUISystemAssistantExperienceViewController _performSmartDialogUpdateAndResultAnimation:]
+ -[SiriUISystemAssistantExperienceViewController _performSmartDialogUpdateWithResultAnimationForFirstSnippet:]
+ -[SiriUISystemAssistantExperienceViewController _updateStatusViewHeight:textFieldHeight:presentingResult:]
+ -[SiriUISystemAssistantExperienceViewController didUpdateResultPresentationMode:]
+ -[SiriUISystemAssistantExperienceViewController dropletContentView:viewDidAppearForAceObject:]
+ -[SiriUISystemAssistantExperienceViewController performLatencyPillTransferToPEVLevelAnimation]
+ -[SiriUISystemAssistantExperienceViewController performLatencyPillTransferToPEVLevelAnimation].cold.1
+ -[SiriUISystemAssistantExperienceViewController performLatencyPillTransferToSnippetLevelAnimation]
+ -[SiriUISystemAssistantExperienceViewController performLatencyPillTransferToSnippetLevelAnimation].cold.1
+ -[SiriUISystemAssistantExperienceViewController sendKeyEventToResultsViewRemovingResponder:]
+ -[SiriUISystemAssistantExperienceViewController siriDidDeactivate]
+ -[SiriUISystemAssistantExperienceViewController startLatencyLightOnActivePill]
+ -[SiriUISystemAssistantExperienceViewController updateStatusViewHeight:textFieldHeight:]
+ -[SiriUITextInputField clearQueryHistory]
+ -[SiriUITextInputField moveToWindowedModeFromNCWithCompletion:]
+ -[SiriUITextInputField resetHistoryNavigation]
+ -[SiriUITextInputView clearHistory]
+ -[SiriUITextInputView initWithFrame:textContainer:]
+ -[SiriUITextInputView moveUp:]
+ -[SiriUITextInputView resetHistoryNavigation]
+ GCC_except_table106
+ GCC_except_table126
+ GCC_except_table133
+ GCC_except_table136
+ GCC_except_table139
+ GCC_except_table140
+ GCC_except_table143
+ GCC_except_table168
+ GCC_except_table183
+ GCC_except_table188
+ GCC_except_table192
+ GCC_except_table194
+ GCC_except_table197
+ GCC_except_table201
+ GCC_except_table205
+ GCC_except_table210
+ GCC_except_table224
+ GCC_except_table260
+ GCC_except_table277
+ GCC_except_table339
+ GCC_except_table64
+ GCC_except_table66
+ GCC_except_table77
+ GCC_except_table81
+ GCC_except_table84
+ GCC_except_table93
+ GCC_except_table95
+ OBJC_IVAR_$_AFUISiriSession._isDialogPhasePossiblyPartOfMultiTurnRequest
+ OBJC_IVAR_$_SiriUISiriStatusView._animationExecutor
+ OBJC_IVAR_$_SiriUITextInputView._history
+ OBJC_IVAR_$_SiriUITextInputView._isNavigatingHistory
+ OBJC_IVAR_$_SiriUITextInputView._preNavigationString
+ _NSBeep
+ _NSSelectorFromString
+ _OBJC_CLASS_$_SRUIFLatencyInformation
+ _OBJC_CLASS_$_SRUIFLightweightQueryHistory
+ _OBJC_CLASS_$_SRUIFNotificationsUIFeatureFlag
+ _OBJC_CLASS_$_SRUIFResponseFrameworkFeatureFlag
+ _OBJC_CLASS_$_SRUIFSearchUIFeatureFlag
+ _OBJC_CLASS_$_SRUIFSiriAssistantSuggestionsFeatureFlag
+ _OBJC_CLASS_$_SRUIFSiriFeatureFlag
+ _OBJC_CLASS_$_SRUIFSiriUIFeatureFlag
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ __101-[SiriUISystemAssistantExperienceViewController setupConversationStarterSuggestionViewsForAppSwitch:]_block_invoke.161
+ __112-[SiriUISystemAssistantExperienceViewController dropletContentWillUpdateLayout:withUpdatedContentSize:animated:]_block_invoke.61
+ __112-[SiriUISystemAssistantExperienceViewController dropletContentWillUpdateLayout:withUpdatedContentSize:animated:]_block_invoke.63
+ __112-[SiriUISystemAssistantExperienceViewController dropletContentWillUpdateLayout:withUpdatedContentSize:animated:]_block_invoke.68
+ __113-[SiriUISystemAssistantExperienceViewController _setUpConversationContinuerSuggestions:forRequestId:currentMode:]_block_invoke.34
+ __113-[SiriUISystemAssistantExperienceViewController _setUpConversationContinuerSuggestions:forRequestId:currentMode:]_block_invoke.39
+ __116-[SiriUISystemAssistantExperienceViewController _transitionSuggestionsWithExpansion:animated:withCompletionHandler:]_block_invoke.128
+ __116-[SiriUISystemAssistantExperienceViewController _transitionSuggestionsWithExpansion:animated:withCompletionHandler:]_block_invoke.134
+ __116-[SiriUISystemAssistantExperienceViewController _transitionSuggestionsWithExpansion:animated:withCompletionHandler:]_block_invoke_2.132
+ __199-[SVSSiriViewController _speakText:audioData:ignoreMuteSwitch:identifier:sessionId:provisionally:eligibleAfterDuration:canUseServerTTS:speakableUtteranceParser:preparation:completion:animationBlock:]_block_invoke.160
+ __39-[SiriUIStreamingTextView _updateText:]_block_invoke.82
+ __39-[SiriUIStreamingTextView _updateText:]_block_invoke.86
+ __39-[SiriUIStreamingTextView _updateText:]_block_invoke.91
+ __41+[SiriUIMediaPauser pauseWithClientLoop:]_block_invoke.45
+ __41+[SiriUIMediaPauser pauseWithClientLoop:]_block_invoke.47
+ __41+[SiriUIMediaPauser pauseWithClientLoop:]_block_invoke.52
+ __43-[SiriUISiriStatusView fadeTextAndMoveDown]_block_invoke.89
+ __48-[SiriUISnippetManager transcriptItemForObject:]_block_invoke.161
+ __48-[SiriUISnippetManager transcriptItemForObject:]_block_invoke.51
+ __48-[SiriUISnippetManager transcriptItemForObject:]_block_invoke.51.cold.1
+ __48-[SiriUISnippetManager transcriptItemForObject:]_block_invoke.51.cold.2
+ __54-[SiriUIDeleteSiriHistoryAlert _defaultButtonClicked:]_block_invoke.31
+ __54-[VTUITrainingViewController setCurrentTrainingState:]_block_invoke.61
+ __55-[AFUISiriSession assistantConnectionRequestWillStart:]_block_invoke.80
+ __56-[AFUISiriSession _handlePhotoPickerRequest:completion:]_block_invoke.138
+ __56-[AFUISiriSession _handlePhotoPickerRequest:completion:]_block_invoke.138.cold.1
+ __56-[AFUISiriSession _startRequestWithText:turnIdentifier:]_block_invoke.157
+ __60-[SiriUIAutoDismissalController watchClickOutsideOfContent:]_block_invoke.36
+ __60-[SiriUISiriView animateDismissalForTearDownWithCompletion:]_block_invoke.71
+ __62-[SVSSiriViewController siriSessionDidReceiveRepeatItCommand:]_block_invoke.353
+ __62-[VTUITrainingViewController _handleTrainingResultWithStatus:]_block_invoke.123
+ __62-[VTUITrainingViewController _handleTrainingResultWithStatus:]_block_invoke.124
+ __64-[SVSSiriViewController _handlePreviousConversationRestoration:]_block_invoke.cold.1
+ __67-[SiriUIBuddySummarizationController templateNextButtonActionBlock]_block_invoke.9
+ __71-[SiriUISystemAssistantExperienceViewController siriViewDidChangeText:]_block_invoke.139
+ __71-[SiriUISystemAssistantExperienceViewController siriViewDidChangeText:]_block_invoke_2.140
+ __72-[VTUITrainingViewController slideInText:prelude:afterDelay:completion:]_block_invoke.164
+ __73-[SiriUISystemAssistantExperienceViewController _performResultAnimation:]_block_invoke.76
+ __73-[SiriUISystemAssistantExperienceViewController _performResultAnimation:]_block_invoke.78
+ __73-[SiriUISystemAssistantExperienceViewController _performResultAnimation:]_block_invoke.83
+ __73-[SiriUISystemAssistantExperienceViewController _performResultAnimation:]_block_invoke_2.77
+ __73-[SiriUISystemAssistantExperienceViewController _performResultAnimation:]_block_invoke_2.80
+ __77-[SiriUISystemAssistantExperienceViewController performPillCollapseAnimation]_block_invoke.92
+ __77-[SiriUISystemAssistantExperienceViewController performPillCollapseAnimation]_block_invoke_2.93
+ __77-[SiriUISystemAssistantExperienceViewController setupSuggestionsViewProvider]_block_invoke.148
+ __77-[SiriUISystemAssistantExperienceViewController setupSuggestionsViewProvider]_block_invoke_2.151
+ __77-[SiriUISystemAssistantExperienceViewController setupSuggestionsViewProvider]_block_invoke_3.152
+ __81-[SiriUISystemAssistantExperienceViewController performSinglePillExpandAnimation]_block_invoke.101
+ __88-[AFUISiriSession _startRequestWithSuggestionText:turnIdentifier:suggestionRequestType:]_block_invoke.162
+ __90-[SVSSiriViewController _performAppPunchOutCommand:conversationItemIdentifier:completion:]_block_invoke.460
+ __90-[SVSSiriViewController _performAppPunchOutCommand:conversationItemIdentifier:completion:]_block_invoke_2.461
+ __96-[SiriUISystemAssistantExperienceViewController _transitionToSuggestions:withCompletionHandler:]_block_invoke.136
+ __96-[SiriUISystemAssistantExperienceViewController _transitionToSuggestions:withCompletionHandler:]_block_invoke_2.137
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_SiriSharedUIDropletContentDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_SiriSharedUISAEViewModelControllerDelegate
+ __OBJC_$_PROTOCOL_REFS_SiriSharedUIDropletContentDelegate
+ ___106-[SiriUISystemAssistantExperienceViewController _updateStatusViewHeight:textFieldHeight:presentingResult:]_block_invoke
+ ___109-[SiriUISystemAssistantExperienceViewController _performSmartDialogUpdateWithResultAnimationForFirstSnippet:]_block_invoke
+ ___109-[SiriUISystemAssistantExperienceViewController _performSmartDialogUpdateWithResultAnimationForFirstSnippet:]_block_invoke_2
+ ___64-[SVSSiriViewController _handlePreviousConversationRestoration:]_block_invoke
+ ___76-[SiriUISystemAssistantExperienceViewController presentLatencyPillAnimation]_block_invoke_4
+ ___76-[SiriUISystemAssistantExperienceViewController presentLatencyPillAnimation]_block_invoke_5
+ ___77-[SiriUISystemAssistantExperienceViewController setupSuggestionsViewProvider]_block_invoke_4
+ ___77-[SiriUISystemAssistantExperienceViewController setupSuggestionsViewProvider]_block_invoke_5
+ ___81-[SiriUISystemAssistantExperienceViewController didUpdateResultPresentationMode:]_block_invoke
+ ___block_descriptor_40_e8_32w_e18_v16?0"NSObject"8l
+ ___block_descriptor_56_e8_32r40r48w_e5_v8?0l
+ ___block_descriptor_56_e8_32s40r48w_e36_v24?0"AFConversation"8"NSError"16l
+ ___block_descriptor_72_e8_32s40s48s56r64w_e5_v8?0l
+ ___copy_helper_block_e8_32r40r48w
+ ___copy_helper_block_e8_32s40r48w
+ ___copy_helper_block_e8_32s40s48s56r64w
+ ___destroy_helper_block_e8_32r40r48w
+ ___destroy_helper_block_e8_32s40r48w
+ ___destroy_helper_block_e8_32s40s48s56r64w
+ __block_literal_global.100
+ __block_literal_global.103
+ __block_literal_global.115
+ __block_literal_global.128
+ __block_literal_global.143
+ __block_literal_global.145
+ __block_literal_global.150
+ __block_literal_global.171
+ __block_literal_global.174
+ __block_literal_global.181
+ __block_literal_global.184
+ __block_literal_global.188
+ __block_literal_global.32
+ __block_literal_global.40
+ __block_literal_global.459
+ __block_literal_global.51
+ __block_literal_global.57
+ __block_literal_global.68
+ __block_literal_global.73
+ __block_literal_global.78
+ __block_literal_global.82
+ __block_literal_global.88
+ __block_literal_global.90
+ __swift_dead_method_stub
+ _objc_msgSend$_activeConversationDidChangeWithMiniSnippetModel:
+ _objc_msgSend$_handlePreviousConversationRestoration:
+ _objc_msgSend$_performSmartDialogUpdateWithResultAnimationForFirstSnippet:
+ _objc_msgSend$_updateStatusViewHeight:textFieldHeight:presentingResult:
+ _objc_msgSend$addClip
+ _objc_msgSend$alternateButtonPressed
+ _objc_msgSend$bezierPathWithRoundedRect:xRadius:yRadius:
+ _objc_msgSend$breakOutToWindowedModeIfNecessaryWithCompletion:
+ _objc_msgSend$clearHistory
+ _objc_msgSend$clearQueryHistory
+ _objc_msgSend$closeViewOnCloseWithView:
+ _objc_msgSend$continueButtonPressed
+ _objc_msgSend$didFinishJoiningAFMWaitlist:
+ _objc_msgSend$drawAtPoint:
+ _objc_msgSend$finisheButtonPressed
+ _objc_msgSend$fontDescriptor
+ _objc_msgSend$fontDescriptorWithDesign:
+ _objc_msgSend$fontWithDescriptor:size:
+ _objc_msgSend$getNextQueryWithCurrentText:
+ _objc_msgSend$getPreviousQueryWithCurrentText:
+ _objc_msgSend$getTicketForFeature:completionHandler:
+ _objc_msgSend$getValue:size:
+ _objc_msgSend$gmAvailabilityDidUpdate:
+ _objc_msgSend$gmAvailabilityForSiriDidUpdate:
+ _objc_msgSend$gmsAvailabilityDidUpdate:
+ _objc_msgSend$initWithCoder:
+ _objc_msgSend$initWithConversation:miniSnippetModel:delegate:
+ _objc_msgSend$initWithFirstButtonTitle:secondButtonTitle:linkButtonTitle:
+ _objc_msgSend$initWithInteger:
+ _objc_msgSend$initWithPlayerItem:
+ _objc_msgSend$initWithPrimaryButtonTitle:secondaryButtonTitle:cancelButtonTitle:
+ _objc_msgSend$initWithTemplateView:firstButtonTitle:secondButtonTitle:linkButtonTitle:
+ _objc_msgSend$initWithTemplateView:primaryButtonTitle:secondaryButtonTitle:cancelButtonTitle:
+ _objc_msgSend$initWithUnsignedInteger:
+ _objc_msgSend$initWithWindow:
+ _objc_msgSend$isCollectionViewForSiriEnabled
+ _objc_msgSend$isCompletionDialogPhase
+ _objc_msgSend$isGreymatterOnboardingWithAppCategorizationEnabled
+ _objc_msgSend$isNetworkAvailable
+ _objc_msgSend$isPossiblyPartOfMultiTurnRequest
+ _objc_msgSend$isReadyForDisplay
+ _objc_msgSend$isSAEContinuersEnabled
+ _objc_msgSend$isSiriStateFeedbackEnabled
+ _objc_msgSend$isWindowedLaunchEnabled
+ _objc_msgSend$moveToWindowedModeFromNCWithCompletion:
+ _objc_msgSend$playImmediatelyAtRate:
+ _objc_msgSend$playerLayerWithPlayer:
+ _objc_msgSend$playerLooperWithPlayer:templateItem:
+ _objc_msgSend$previousConversationDidLoad:withMiniSnippetModel:
+ _objc_msgSend$removeFromSuperlayer
+ _objc_msgSend$reportConcernButtonTappedWithView:
+ _objc_msgSend$resetHistoryNavigation
+ _objc_msgSend$resetNavigation
+ _objc_msgSend$seekToTime:
+ _objc_msgSend$sendKeyEventToResultsViewRemovingResponder:
+ _objc_msgSend$setColor:
+ _objc_msgSend$setControlsEnabled:
+ _objc_msgSend$setPixelBufferAttributes:
+ _objc_msgSend$setPlatterSize:
+ _objc_msgSend$setResultPresentationModeWithoutAnimation:
+ _objc_msgSend$setResultWithResultView:resultSize:eligibleForLightEffects:
+ _objc_msgSend$setSelectedRange:
+ _objc_msgSend$setShape:
+ _objc_msgSend$setStatusViewHeight:
+ _objc_msgSend$setTemplateView:
+ _objc_msgSend$setTrainingController:
+ _objc_msgSend$setVideoGravity:
+ _objc_msgSend$shouldMoveSiriToWindowFromNCIfNecessaryWithCompletion:
+ _objc_msgSend$showWindow:
+ _objc_msgSend$siriAudioInputDeviceDidChange
+ _objc_msgSend$siriIconToggleButtonTappedWithView:
+ _objc_msgSend$siriViewWantsToTapPreferredButton:
+ _objc_msgSend$statusViewHeight
+ _objc_msgSend$storeQuery:
+ _objc_msgSend$tertiaryLabelColor
+ _objc_msgSend$textInputFieldDidChangeForHistory:
+ _objc_msgSend$trainingController
+ _objc_msgSend$updateStatusViewHeight:textFieldHeight:
+ _objc_msgSend$userSignedUpForGM
+ _objc_msgSend$valueWithBytes:objCType:
+ _objc_msgSend$videoDidReload
+ _objc_msgSend$videoPlayerView
+ _objc_msgSend$willRequestJoiningAFMWaitlist
+ _objc_msgSend$windowWithContentViewController:
+ _objc_msgSend$withBetaBadgeWithStr:fontSize:offset:weight:capsuleColor:textColor:
+ _swift_bridgeObjectRelease_n
+ _symbolic _____yAAy__________y_____GG_____G 7SwiftUI15ModifiedContentV AA4TextV AA30_EnvironmentKeyWritingModifierV AA0E9AlignmentO AA16_FlexFrameLayoutV
- -[SVSSiriViewController shouldMoveToWindowDuringLatency]
- -[SiriUIBuddyGMEnrollmentSplashView .cxx_destruct]
- -[SiriUIBuddyGMEnrollmentSplashView continueEnablesIntelligence]
- -[SiriUIBuddyGMEnrollmentSplashView initWithCSFAvailability:]
- -[SiriUIBuddyGMEnrollmentSplashView init]
- -[SiriUIBuddyGMEnrollmentSplashView viewWillDraw]
- -[SiriUISiriStatusView shouldMoveToWindowDuringLatency]
- -[SiriUISystemAssistantExperiencePresentation previousConversationDidLoad:]
- -[SiriUISystemAssistantExperiencePresentation shouldMoveToWindowDuringLatency]
- -[SiriUITextInputField moveToWindowedModeFromLatencyPill]
- -[SiriUITextInputView shouldChangeTextInRange:replacementString:]
- -[VTUITrainingViewController shouldAbortAnotherDeviceBetter:]
- -[VTUITrainingViewController shouldContinue:]
- GCC_except_table102
- GCC_except_table114
- GCC_except_table115
- GCC_except_table120
- GCC_except_table121
- GCC_except_table124
- GCC_except_table127
- GCC_except_table131
- GCC_except_table16
- GCC_except_table160
- GCC_except_table180
- GCC_except_table182
- GCC_except_table187
- GCC_except_table189
- GCC_except_table196
- GCC_except_table200
- GCC_except_table204
- GCC_except_table209
- GCC_except_table24
- GCC_except_table263
- GCC_except_table331
- GCC_except_table74
- GCC_except_table79
- GCC_except_table83
- GCC_except_table89
- GCC_except_table90
- OBJC_IVAR_$_SiriUIBuddyGMEnrollmentSplashView._viewModel
- OBJC_IVAR_$_VTUITrainingViewController._myriadCoordinator
- _AFIsChinaSKU
- _OBJC_CLASS_$_AFMyriadCoordinator
- _OBJC_CLASS_$_SiriUIBuddyGMEnrollmentSplashView
- _OBJC_METACLASS_$_OBTemplateView
- _OBJC_METACLASS_$_SiriUIBuddyGMEnrollmentSplashView
- __101-[SiriUISystemAssistantExperienceViewController setupConversationStarterSuggestionViewsForAppSwitch:]_block_invoke.162
- __112-[SiriUISystemAssistantExperienceViewController dropletContentWillUpdateLayout:withUpdatedContentSize:animated:]_block_invoke.62
- __112-[SiriUISystemAssistantExperienceViewController dropletContentWillUpdateLayout:withUpdatedContentSize:animated:]_block_invoke.64
- __112-[SiriUISystemAssistantExperienceViewController dropletContentWillUpdateLayout:withUpdatedContentSize:animated:]_block_invoke.69
- __113-[SiriUISystemAssistantExperienceViewController _setUpConversationContinuerSuggestions:forRequestId:currentMode:]_block_invoke.35
- __113-[SiriUISystemAssistantExperienceViewController _setUpConversationContinuerSuggestions:forRequestId:currentMode:]_block_invoke.40
- __116-[SiriUISystemAssistantExperienceViewController _transitionSuggestionsWithExpansion:animated:withCompletionHandler:]_block_invoke.124
- __116-[SiriUISystemAssistantExperienceViewController _transitionSuggestionsWithExpansion:animated:withCompletionHandler:]_block_invoke.126
- __116-[SiriUISystemAssistantExperienceViewController _transitionSuggestionsWithExpansion:animated:withCompletionHandler:]_block_invoke_2.127
- __199-[SVSSiriViewController _speakText:audioData:ignoreMuteSwitch:identifier:sessionId:provisionally:eligibleAfterDuration:canUseServerTTS:speakableUtteranceParser:preparation:completion:animationBlock:]_block_invoke.156
- __39-[SiriUIStreamingTextView _updateText:]_block_invoke.84
- __39-[SiriUIStreamingTextView _updateText:]_block_invoke.88
- __39-[SiriUIStreamingTextView _updateText:]_block_invoke.93
- __41+[SiriUIMediaPauser pauseWithClientLoop:]_block_invoke.46
- __41+[SiriUIMediaPauser pauseWithClientLoop:]_block_invoke.48
- __41+[SiriUIMediaPauser pauseWithClientLoop:]_block_invoke.53
- __43-[SiriUISiriStatusView fadeTextAndMoveDown]_block_invoke.90
- __48-[SVSSiriViewController initWithNibName:bundle:]_block_invoke.44.cold.1
- __48-[SiriUISnippetManager transcriptItemForObject:]_block_invoke.163
- __48-[SiriUISnippetManager transcriptItemForObject:]_block_invoke.53
- __48-[SiriUISnippetManager transcriptItemForObject:]_block_invoke.53.cold.1
- __48-[SiriUISnippetManager transcriptItemForObject:]_block_invoke.53.cold.2
- __54-[SiriUIDeleteSiriHistoryAlert _defaultButtonClicked:]_block_invoke.30
- __54-[VTUITrainingViewController setCurrentTrainingState:]_block_invoke.63
- __55-[AFUISiriSession assistantConnectionRequestWillStart:]_block_invoke.82
- __56-[AFUISiriSession _handlePhotoPickerRequest:completion:]_block_invoke.140
- __56-[AFUISiriSession _handlePhotoPickerRequest:completion:]_block_invoke.140.cold.1
- __56-[AFUISiriSession _startRequestWithText:turnIdentifier:]_block_invoke.159
- __60-[SiriUIAutoDismissalController watchClickOutsideOfContent:]_block_invoke.38
- __60-[SiriUISiriView animateDismissalForTearDownWithCompletion:]_block_invoke.73
- __62-[SVSSiriViewController siriSessionDidReceiveRepeatItCommand:]_block_invoke.349
- __62-[VTUITrainingViewController _handleTrainingResultWithStatus:]_block_invoke.125
- __62-[VTUITrainingViewController _handleTrainingResultWithStatus:]_block_invoke.126
- __67-[SiriUIBuddySummarizationController templateNextButtonActionBlock]_block_invoke.10
- __71-[SiriUISystemAssistantExperienceViewController siriViewDidChangeText:]_block_invoke.136
- __71-[SiriUISystemAssistantExperienceViewController siriViewDidChangeText:]_block_invoke_2.137
- __72-[VTUITrainingViewController slideInText:prelude:afterDelay:completion:]_block_invoke.166
- __73-[SiriUISystemAssistantExperienceViewController _performResultAnimation:]_block_invoke.77
- __73-[SiriUISystemAssistantExperienceViewController _performResultAnimation:]_block_invoke.79
- __73-[SiriUISystemAssistantExperienceViewController _performResultAnimation:]_block_invoke.84
- __73-[SiriUISystemAssistantExperienceViewController _performResultAnimation:]_block_invoke_2.78
- __73-[SiriUISystemAssistantExperienceViewController _performResultAnimation:]_block_invoke_2.81
- __77-[SiriUISystemAssistantExperienceViewController setupSuggestionsViewProvider]_block_invoke.145
- __77-[SiriUISystemAssistantExperienceViewController setupSuggestionsViewProvider]_block_invoke.152
- __77-[SiriUISystemAssistantExperienceViewController setupSuggestionsViewProvider]_block_invoke_2.148
- __77-[SiriUISystemAssistantExperienceViewController setupSuggestionsViewProvider]_block_invoke_2.156
- __77-[SiriUISystemAssistantExperienceViewController setupSuggestionsViewProvider]_block_invoke_3.149
- __81-[SiriUISystemAssistantExperienceViewController performSinglePillExpandAnimation]_block_invoke.97
- __88-[AFUISiriSession _startRequestWithSuggestionText:turnIdentifier:suggestionRequestType:]_block_invoke.164
- __90-[SVSSiriViewController _performAppPunchOutCommand:conversationItemIdentifier:completion:]_block_invoke.458
- __90-[SVSSiriViewController _performAppPunchOutCommand:conversationItemIdentifier:completion:]_block_invoke_2.459
- __96-[SiriUISystemAssistantExperienceViewController _transitionToSuggestions:withCompletionHandler:]_block_invoke.133
- __96-[SiriUISystemAssistantExperienceViewController _transitionToSuggestions:withCompletionHandler:]_block_invoke_2.134
- __OBJC_$_INSTANCE_METHODS_SiriUIBuddyGMEnrollmentSplashView
- __OBJC_$_INSTANCE_VARIABLES_SiriUIBuddyGMEnrollmentSplashView
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_AFMyriadDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_AFMyriadDelegate
- __OBJC_$_PROTOCOL_REFS_AFMyriadDelegate
- __OBJC_CLASS_RO_$_SiriUIBuddyGMEnrollmentSplashView
- __OBJC_LABEL_PROTOCOL_$_AFMyriadDelegate
- __OBJC_METACLASS_RO_$_SiriUIBuddyGMEnrollmentSplashView
- __OBJC_PROTOCOL_$_AFMyriadDelegate
- ___72-[SiriUISystemAssistantExperienceViewController _presentResultAnimation]_block_invoke
- ___72-[SiriUISystemAssistantExperienceViewController _presentResultAnimation]_block_invoke_2
- ___block_descriptor_40_e8_32w_e33_v16?0"AceObject<SAAceCommand>"8l
- ___block_descriptor_40_e8_32w_e36_v24?0"AFConversation"8"NSError"16l
- __block_literal_global.102
- __block_literal_global.105
- __block_literal_global.119
- __block_literal_global.130
- __block_literal_global.140
- __block_literal_global.142
- __block_literal_global.147
- __block_literal_global.164
- __block_literal_global.175
- __block_literal_global.176
- __block_literal_global.183
- __block_literal_global.185
- __block_literal_global.192
- __block_literal_global.33
- __block_literal_global.41
- __block_literal_global.457
- __block_literal_global.52
- __block_literal_global.58
- __block_literal_global.69
- __block_literal_global.71
- __block_literal_global.75
- __block_literal_global.80
- __block_literal_global.84
- __block_literal_global.93
- __os_feature_enabled_impl
- _malloc
- _objc_msgSend$attributedString
- _objc_msgSend$breakOutOnLatencyPill
- _objc_msgSend$isSCDAFrameworkEnabled
- _objc_msgSend$moveToWindowedModeFromLatencyPill
- _objc_msgSend$optInReady
- _objc_msgSend$previousConversationDidLoad:
- _objc_msgSend$removeItemsFollowingItemAtIndexPath:
- _objc_msgSend$selectedRanges
- _objc_msgSend$shouldMoveToWindowDuringLatency
- _objc_msgSend$sruif_setRecognitionWithCorrectedSpeech:

```

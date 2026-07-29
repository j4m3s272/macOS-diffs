## ManagedSettingsObjC

> `/System/Library/PrivateFrameworks/ManagedSettingsObjC.framework/Versions/A/ManagedSettingsObjC`

```diff

-266.80.2.0.0
-  __TEXT.__text: 0x2d380
-  __TEXT.__auth_stubs: 0x380
-  __TEXT.__objc_methlist: 0x3b94
+267.101.1.0.0
+  __TEXT.__text: 0x2fc98
+  __TEXT.__auth_stubs: 0x370
+  __TEXT.__objc_methlist: 0x3e74
   __TEXT.__const: 0xb0
-  __TEXT.__gcc_except_tab: 0x5c8
-  __TEXT.__cstring: 0x1026
+  __TEXT.__gcc_except_tab: 0x5d8
+  __TEXT.__cstring: 0x1246
   __TEXT.__oslogstring: 0x1717
   __TEXT.__unwind_info: 0xf40
   __TEXT.__objc_classname: 0xc19
-  __TEXT.__objc_methname: 0x6b84
-  __TEXT.__objc_methtype: 0x1107
-  __TEXT.__objc_stubs: 0x2520
+  __TEXT.__objc_methname: 0x7327
+  __TEXT.__objc_methtype: 0x110a
+  __TEXT.__objc_stubs: 0x2540
   __DATA_CONST.__got: 0x3b0
-  __DATA_CONST.__const: 0x488
+  __DATA_CONST.__const: 0x490
   __DATA_CONST.__objc_classlist: 0x350
   __DATA_CONST.__objc_protolist: 0xa0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1808
+  __DATA_CONST.__objc_selrefs: 0x19f8
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x208
-  __AUTH_CONST.__auth_got: 0x1d0
+  __AUTH_CONST.__auth_got: 0x1c8
   __AUTH_CONST.__const: 0x830
-  __AUTH_CONST.__cfstring: 0x1be0
-  __AUTH_CONST.__objc_const: 0x81c8
+  __AUTH_CONST.__cfstring: 0x1e80
+  __AUTH_CONST.__objc_const: 0x8478
   __AUTH_CONST.__objc_intobj: 0x198
   __AUTH.__objc_data: 0x230
-  __DATA.__objc_ivar: 0x300
+  __DATA.__objc_ivar: 0x304
   __DATA.__data: 0x780
-  __DATA.__bss: 0x5f8
+  __DATA.__bss: 0x738
   __DATA_DIRTY.__objc_data: 0x1ef0
   __DATA_DIRTY.__bss: 0x138
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 85526C02-16B7-3560-B832-50402FDFE967
-  Functions: 1348
-  Symbols:   3308
+  UUID: F0458BAE-C9A6-3828-B5C6-066728553236
+  Functions: 1439
+  Symbols:   3446
   CStrings:  0
 
Symbols:
+ +[MODeviceActivitySettingsGroup allowedDataClientMetadata]
+ +[MOIntelligenceSettingsGroup allowedExternalIntelligenceWorkspaceIDsMetadata]
+ +[MOIntelligenceSettingsGroup denyAppleIntelligenceReportMetadata]
+ +[MOIntelligenceSettingsGroup denyExternalIntelligenceIntegrationsSignInMetadata]
+ +[MOIntelligenceSettingsGroup denyMailSmartRepliesMetadata]
+ +[MOIntelligenceSettingsGroup denyMailSummaryMetadata]
+ +[MOIntelligenceSettingsGroup denyNotesTranscriptionMetadata]
+ +[MOIntelligenceSettingsGroup denyNotesTranscriptionSummaryMetadata]
+ +[MOIntelligenceSettingsGroup denyPersonalizedHandwritingResultsMetadata]
+ +[MOIntelligenceSettingsGroup denySpotlightInternetResultsMetadata]
+ +[MOIntelligenceSettingsGroup denyVisualIntelligenceSummaryMetadata]
+ +[MOIntelligenceSettingsGroup forceOnDeviceOnlyDictationMetadata]
+ +[MOIntelligenceSettingsGroup forceOnDeviceOnlyTranslationMetadata]
+ +[MOKeyboardSettingsGroup denyAutoCorrectionMetadata]
+ +[MOKeyboardSettingsGroup denyContinuousPathKeyboardMetadata]
+ +[MOKeyboardSettingsGroup denyDefinitionLookupMetadata]
+ +[MOKeyboardSettingsGroup denyKeyboardShortcutsMetadata]
+ +[MOKeyboardSettingsGroup denyPredictiveKeyboardMetadata]
+ +[MOKeyboardSettingsGroup denySpellCheckMetadata]
+ +[MOSiriSettingsGroup denySiriWhileLockedMetadata]
+ -[MODeviceActivitySettingsGroup allowedDataClient]
+ -[MODeviceActivitySettingsGroup setAllowedDataClient:]
+ -[MOIntelligenceSettingsGroup allowedExternalIntelligenceWorkspaceIDs]
+ -[MOIntelligenceSettingsGroup denyAppleIntelligenceReport]
+ -[MOIntelligenceSettingsGroup denyExternalIntelligenceIntegrationsSignIn]
+ -[MOIntelligenceSettingsGroup denyMailSmartReplies]
+ -[MOIntelligenceSettingsGroup denyMailSummary]
+ -[MOIntelligenceSettingsGroup denyNotesTranscriptionSummary]
+ -[MOIntelligenceSettingsGroup denyNotesTranscription]
+ -[MOIntelligenceSettingsGroup denyPersonalizedHandwritingResults]
+ -[MOIntelligenceSettingsGroup denySpotlightInternetResults]
+ -[MOIntelligenceSettingsGroup denyVisualIntelligenceSummary]
+ -[MOIntelligenceSettingsGroup forceOnDeviceOnlyDictation]
+ -[MOIntelligenceSettingsGroup forceOnDeviceOnlyTranslation]
+ -[MOIntelligenceSettingsGroup setAllowedExternalIntelligenceWorkspaceIDs:]
+ -[MOIntelligenceSettingsGroup setDenyAppleIntelligenceReport:]
+ -[MOIntelligenceSettingsGroup setDenyExternalIntelligenceIntegrationsSignIn:]
+ -[MOIntelligenceSettingsGroup setDenyMailSmartReplies:]
+ -[MOIntelligenceSettingsGroup setDenyMailSummary:]
+ -[MOIntelligenceSettingsGroup setDenyNotesTranscription:]
+ -[MOIntelligenceSettingsGroup setDenyNotesTranscriptionSummary:]
+ -[MOIntelligenceSettingsGroup setDenyPersonalizedHandwritingResults:]
+ -[MOIntelligenceSettingsGroup setDenySpotlightInternetResults:]
+ -[MOIntelligenceSettingsGroup setDenyVisualIntelligenceSummary:]
+ -[MOIntelligenceSettingsGroup setForceOnDeviceOnlyDictation:]
+ -[MOIntelligenceSettingsGroup setForceOnDeviceOnlyTranslation:]
+ -[MOKeyboardSettingsGroup denyAutoCorrection]
+ -[MOKeyboardSettingsGroup denyContinuousPathKeyboard]
+ -[MOKeyboardSettingsGroup denyDefinitionLookup]
+ -[MOKeyboardSettingsGroup denyKeyboardShortcuts]
+ -[MOKeyboardSettingsGroup denyPredictiveKeyboard]
+ -[MOKeyboardSettingsGroup denySpellCheck]
+ -[MOKeyboardSettingsGroup setDenyAutoCorrection:]
+ -[MOKeyboardSettingsGroup setDenyContinuousPathKeyboard:]
+ -[MOKeyboardSettingsGroup setDenyDefinitionLookup:]
+ -[MOKeyboardSettingsGroup setDenyKeyboardShortcuts:]
+ -[MOKeyboardSettingsGroup setDenyPredictiveKeyboard:]
+ -[MOKeyboardSettingsGroup setDenySpellCheck:]
+ -[MOShieldConfiguration initWithBackgroundColorData:backgroundEffectData:iconData:title:subtitle:primaryButtonLabel:primaryButtonColorData:secondaryButtonLabel:secondaryButtonSubmenuItems:]
+ -[MOShieldConfiguration secondaryButtonSubmenuItems]
+ -[MOSiriSettingsGroup denySiriWhileLocked]
+ -[MOSiriSettingsGroup setDenySiriWhileLocked:]
+ OBJC_IVAR_$_MOShieldConfiguration._secondaryButtonSubmenuItems
+ _MOCodingKeySecondaryButtonSubmenuItems
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_9
+ ___49+[MOKeyboardSettingsGroup denySpellCheckMetadata]_block_invoke
+ ___50+[MOSiriSettingsGroup denySiriWhileLockedMetadata]_block_invoke
+ ___53+[MOKeyboardSettingsGroup denyAutoCorrectionMetadata]_block_invoke
+ ___54+[MOIntelligenceSettingsGroup denyMailSummaryMetadata]_block_invoke
+ ___55+[MOKeyboardSettingsGroup denyDefinitionLookupMetadata]_block_invoke
+ ___56+[MOKeyboardSettingsGroup denyKeyboardShortcutsMetadata]_block_invoke
+ ___57+[MOKeyboardSettingsGroup denyPredictiveKeyboardMetadata]_block_invoke
+ ___58+[MODeviceActivitySettingsGroup allowedDataClientMetadata]_block_invoke
+ ___59+[MOIntelligenceSettingsGroup denyMailSmartRepliesMetadata]_block_invoke
+ ___61+[MOIntelligenceSettingsGroup denyNotesTranscriptionMetadata]_block_invoke
+ ___61+[MOKeyboardSettingsGroup denyContinuousPathKeyboardMetadata]_block_invoke
+ ___65+[MOIntelligenceSettingsGroup forceOnDeviceOnlyDictationMetadata]_block_invoke
+ ___66+[MOIntelligenceSettingsGroup denyAppleIntelligenceReportMetadata]_block_invoke
+ ___67+[MOIntelligenceSettingsGroup denySpotlightInternetResultsMetadata]_block_invoke
+ ___67+[MOIntelligenceSettingsGroup forceOnDeviceOnlyTranslationMetadata]_block_invoke
+ ___68+[MOIntelligenceSettingsGroup denyNotesTranscriptionSummaryMetadata]_block_invoke
+ ___68+[MOIntelligenceSettingsGroup denyVisualIntelligenceSummaryMetadata]_block_invoke
+ ___73+[MOIntelligenceSettingsGroup denyPersonalizedHandwritingResultsMetadata]_block_invoke
+ ___78+[MOIntelligenceSettingsGroup allowedExternalIntelligenceWorkspaceIDsMetadata]_block_invoke
+ ___81+[MOIntelligenceSettingsGroup denyExternalIntelligenceIntegrationsSignInMetadata]_block_invoke
+ _objc_msgSend$decodeArrayOfObjectsOfClass:forKey:
+ _objc_msgSend$initWithBackgroundColorData:backgroundEffectData:iconData:title:subtitle:primaryButtonLabel:primaryButtonColorData:secondaryButtonLabel:secondaryButtonSubmenuItems:
+ allowedDataClientMetadata.metadata
+ allowedDataClientMetadata.onceToken
+ allowedExternalIntelligenceWorkspaceIDsMetadata.metadata
+ allowedExternalIntelligenceWorkspaceIDsMetadata.onceToken
+ denyAppleIntelligenceReportMetadata.metadata
+ denyAppleIntelligenceReportMetadata.onceToken
+ denyAutoCorrectionMetadata.metadata
+ denyAutoCorrectionMetadata.onceToken
+ denyContinuousPathKeyboardMetadata.metadata
+ denyContinuousPathKeyboardMetadata.onceToken
+ denyDefinitionLookupMetadata.metadata
+ denyDefinitionLookupMetadata.onceToken
+ denyExternalIntelligenceIntegrationsSignInMetadata.metadata
+ denyExternalIntelligenceIntegrationsSignInMetadata.onceToken
+ denyKeyboardShortcutsMetadata.metadata
+ denyKeyboardShortcutsMetadata.onceToken
+ denyMailSmartRepliesMetadata.metadata
+ denyMailSmartRepliesMetadata.onceToken
+ denyMailSummaryMetadata.metadata
+ denyMailSummaryMetadata.onceToken
+ denyNotesTranscriptionMetadata.metadata
+ denyNotesTranscriptionMetadata.onceToken
+ denyNotesTranscriptionSummaryMetadata.metadata
+ denyNotesTranscriptionSummaryMetadata.onceToken
+ denyPersonalizedHandwritingResultsMetadata.metadata
+ denyPersonalizedHandwritingResultsMetadata.onceToken
+ denyPredictiveKeyboardMetadata.metadata
+ denyPredictiveKeyboardMetadata.onceToken
+ denySiriWhileLockedMetadata.metadata
+ denySiriWhileLockedMetadata.onceToken
+ denySpellCheckMetadata.metadata
+ denySpellCheckMetadata.onceToken
+ denySpotlightInternetResultsMetadata.metadata
+ denySpotlightInternetResultsMetadata.onceToken
+ denyVisualIntelligenceSummaryMetadata.metadata
+ denyVisualIntelligenceSummaryMetadata.onceToken
+ forceOnDeviceOnlyDictationMetadata.metadata
+ forceOnDeviceOnlyDictationMetadata.onceToken
+ forceOnDeviceOnlyTranslationMetadata.metadata
+ forceOnDeviceOnlyTranslationMetadata.onceToken
- -[MOShieldConfiguration initWithBackgroundColorData:backgroundEffectData:iconData:title:subtitle:primaryButtonLabel:primaryButtonColorData:secondaryButtonLabel:]
- _objc_msgSend$initWithBackgroundColorData:backgroundEffectData:iconData:title:subtitle:primaryButtonLabel:primaryButtonColorData:secondaryButtonLabel:
- _objc_retainAutoreleaseReturnValue

```

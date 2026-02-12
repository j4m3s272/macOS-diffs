## AppPredictionClient

> `/System/Library/PrivateFrameworks/AppPredictionClient.framework/Versions/A/AppPredictionClient`

```diff

-619.1.0.1.0
-  __TEXT.__text: 0x1ac3dc
+619.10.0.0.0
+  __TEXT.__text: 0x1af988
   __TEXT.__auth_stubs: 0xcf0
-  __TEXT.__objc_methlist: 0x18594
+  __TEXT.__objc_methlist: 0x187dc
   __TEXT.__const: 0x6f0
-  __TEXT.__cstring: 0x1b5a3
-  __TEXT.__oslogstring: 0x170cb
-  __TEXT.__gcc_except_tab: 0x1ee0
+  __TEXT.__cstring: 0x1b6b7
+  __TEXT.__oslogstring: 0x17221
+  __TEXT.__gcc_except_tab: 0x1ef8
   __TEXT.__dlopen_cstrs: 0x2cc
   __TEXT.__ustring: 0x18a
-  __TEXT.__unwind_info: 0x6500
-  __TEXT.__objc_classname: 0x38ec
-  __TEXT.__objc_methname: 0x33969
-  __TEXT.__objc_methtype: 0x650c
-  __TEXT.__objc_stubs: 0x1c660
-  __DATA_CONST.__got: 0x16a0
-  __DATA_CONST.__const: 0x3150
+  __TEXT.__unwind_info: 0x6560
+  __TEXT.__objc_classname: 0x38f2
+  __TEXT.__objc_methname: 0x33dd7
+  __TEXT.__objc_methtype: 0x6532
+  __TEXT.__objc_stubs: 0x1c880
+  __DATA_CONST.__got: 0x16c8
+  __DATA_CONST.__const: 0x3168
   __DATA_CONST.__objc_classlist: 0xdc8
   __DATA_CONST.__objc_catlist: 0x90
   __DATA_CONST.__objc_protolist: 0x238
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x9d58
+  __DATA_CONST.__objc_selrefs: 0x9e30
   __DATA_CONST.__objc_protorefs: 0x98
   __DATA_CONST.__objc_superrefs: 0xbf0
   __DATA_CONST.__objc_arraydata: 0xae0
   __AUTH_CONST.__auth_got: 0x688
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x6360
-  __AUTH_CONST.__cfstring: 0x150c0
-  __AUTH_CONST.__objc_const: 0x44280
+  __AUTH_CONST.__const: 0x63c0
+  __AUTH_CONST.__cfstring: 0x15180
+  __AUTH_CONST.__objc_const: 0x44460
   __AUTH_CONST.__objc_intobj: 0xa50
   __AUTH_CONST.__objc_arrayobj: 0x6a8
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_dictobj: 0x168
   __AUTH.__objc_data: 0x3bb0
-  __DATA.__objc_ivar: 0x1bf4
+  __DATA.__objc_ivar: 0x1c04
   __DATA.__data: 0x1aa0
-  __DATA.__bss: 0x310
+  __DATA.__bss: 0x318
   __DATA_DIRTY.__objc_data: 0x4e20
   __DATA_DIRTY.__data: 0x88
   __DATA_DIRTY.__bss: 0x2f8

   - /usr/lib/libarchive.2.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 451338D5-2626-3871-B8B8-61C0774E4328
-  Functions: 10625
-  Symbols:   23975
+  UUID: 9D4E7C03-C3D5-3374-AD39-88DE8C841C4D
+  Functions: 10682
+  Symbols:   24074
   CStrings:  0
 
Symbols:
+ +[ATXAppDisplayIdentifiers supportsAppWithRecord:].cold.6
+ +[ATXDefaultHomeScreenItemManager _descriptorsByFilteringDescriptors:disabledApps:excludedWidgetsWithIdentifiers:client:personaIdentifier:]
+ +[ATXDefaultHomeScreenItemProducerUtilities mergedDescriptorsFrom:withAdditional:]
+ -[ATXAction copyWithParameterAllowList:metadataProvider:].cold.2
+ -[ATXBackgroundSystemTask _didDeferForTestMode]
+ -[ATXBackgroundSystemTask _setDoneForTestMode]
+ -[ATXBackgroundSystemTask _setProgressUnitsForTestMode:]
+ -[ATXBackgroundSystemTask configuration]
+ -[ATXBackgroundSystemTask identifier]
+ -[ATXBackgroundSystemTask initForTestingWithIdentifier:configuration:]
+ -[ATXBackgroundSystemTask jobCreationTime]
+ -[ATXBackgroundSystemTask resultStatusForJob]
+ -[ATXBackgroundSystemTask resultStatus]
+ -[ATXBackgroundSystemTask setConfiguration:]
+ -[ATXBackgroundSystemTask setIdentifier:]
+ -[ATXBackgroundSystemTask setJobCreationTime:]
+ -[ATXBackgroundSystemTask setResultStatus:]
+ -[ATXDefaultHomeScreenItemManager _generateSmartStackWithDescriptorCacheFromRequest:error:]
+ -[ATXDefaultHomeScreenItemManager _generateSmartStackWithDescriptorCacheFromRequest:error:].cold.1
+ -[ATXDefaultHomeScreenItemManager _generateSmartStacksWithRequest:error:]
+ -[ATXDefaultHomeScreenItemManager generateItemsForWidgetGalleryWithRequest:error:]
+ -[ATXDefaultHomeScreenItemManager generateItemsForWidgetGalleryWithRequest:error:].cold.1
+ -[ATXDefaultHomeScreenItemManager generateItemsForWidgetGalleryWithRequest:error:].cold.2
+ -[ATXDefaultHomeScreenItemOnboardingStacksProducer _personalizedStacksForSize:requiredWidgetPersonalitiesPerStack:rankedWidgets:usedWidgetPersonalities:maxNumberOfWidgetsPerStack:denyListOfExtensions:]
+ -[ATXDefaultHomeScreenItemOnboardingStacksProducer generatedStacksWithRequest:]
+ -[ATXDefaultHomeScreenItemOnboardingStacksProducer initWithCandidateWidgets:cachedWidgetPersonalityToAppScore:personalityToDescriptorDictionary:adblDrainClassification:isiPad:isDayZeroExperience:shouldIncludeContactsWidget:cachedHasiCloudFamily:appLaunchCounts:isAmbient:]
+ -[ATXDefaultHomeScreenItemProducer generatedStacksWithRequest:]
+ -[ATXFakeModeEntityScorer rankedAppsForMode:options:]
+ -[ATXFakeModeEntityScorer rankedAppsForMode:options:reply:]
+ -[ATXFakeModeEntityScorer rankedContactsForMode:options:reply:]
+ -[ATXFakeModeEntityScorer rankedNotificationsForMode:options:]
+ -[ATXFakeModeEntityScorer rankedNotificationsForMode:options:reply:]
+ -[ATXFakeNotificationSettingsReader areHighlightsEnabled]
+ -[ATXFakeNotificationSettingsReader areSummariesEnabled]
+ -[ATXHomeScreenConfigCache _filePathForHomeScreenPageConfigWithClientIdentifier:]
+ -[ATXHomeScreenConfigCache loadHomeScreenAndTodayPageConfigurationsIncludingHidden:forClientWithIdentifier:error:]
+ -[ATXHomeScreenConfigCache loadHomeScreenAndTodayPageConfigurationsIncludingHidden:forClientWithIdentifier:error:].cold.1
+ -[ATXHomeScreenConfigCache loadHomeScreenPageConfigurationsIncludingHidden:forClientWithIdentifier:error:]
+ -[ATXHomeScreenConfigCache writeHomeScreenPageConfigurations:forClientWithIdentifier:error:]
+ -[ATXHomeScreenConfigCache writeHomeScreenPageConfigurations:forClientWithIdentifier:error:].cold.1
+ -[ATXHomeScreenSuggestionClient _writeHomeScreenPageConfigurations:forClientWithIdentifier:guardedData:completionHandler:]
+ -[ATXHomeScreenSuggestionClient _writeHomeScreenPageConfigurations:forClientWithIdentifier:guardedData:completionHandler:].cold.1
+ -[ATXHomeScreenSuggestionClient loadHomeScreenPageConfigurationsForClientWithIdentifier:completionHandler:]
+ -[ATXHomeScreenSuggestionClient setActivePersonaWithClientIdentifier:]
+ -[ATXHomeScreenSuggestionClient writeHomeScreenPageConfigurations:forClientWithIdentifier:completionHandler:]
+ -[ATXIntentStream _getIntentEventFromLinkActionRecord:source:bundleIdFilter:allowMissingTitles:].cold.11
+ -[ATXModeEntityScorer rankedAppsForMode:options:]
+ -[ATXModeEntityScorer rankedAppsForMode:options:reply:]
+ -[ATXModeEntityScorer rankedContactsForMode:options:reply:]
+ -[ATXModeEntityScorer rankedNotificationsForMode:options:]
+ -[ATXModeEntityScorer rankedNotificationsForMode:options:reply:]
+ -[ATXModeEntityScorerClient rankedAppsForMode:options:reply:]
+ -[ATXModeEntityScorerClient rankedAppsForMode:options:reply:].cold.1
+ -[ATXModeEntityScorerClient rankedAppsForMode:options:reply:].cold.2
+ -[ATXModeEntityScorerClient rankedContactsForMode:options:reply:]
+ -[ATXModeEntityScorerClient rankedContactsForMode:options:reply:].cold.1
+ -[ATXModeEntityScorerClient rankedContactsForMode:options:reply:].cold.2
+ -[ATXModeEntityScorerClient rankedNotificationsForMode:options:reply:]
+ -[ATXModeEntityScorerClient rankedNotificationsForMode:options:reply:].cold.1
+ -[ATXModeEntityScorerClient rankedNotificationsForMode:options:reply:].cold.2
+ -[ATXNotificationSettingsReader areHighlightsEnabled]
+ -[ATXNotificationSettingsReader areSummariesEnabled]
+ -[ATXWidgetClientIdentity description]
+ -[ATXWidgetClientIdentity stringForWidgetClient]
+ -[ATXWidgetSmartStackRequest setStackLayoutSize:]
+ -[ATXWidgetSmartStackRequest stackLayoutSize]
+ GCC_except_table105
+ GCC_except_table225
+ GCC_except_table37
+ GCC_except_table92
+ OBJC_IVAR_$_ATXBackgroundSystemTask._configuration
+ OBJC_IVAR_$_ATXBackgroundSystemTask._identifier
+ OBJC_IVAR_$_ATXBackgroundSystemTask._jobCreationTime
+ OBJC_IVAR_$_ATXBackgroundSystemTask._resultStatus
+ OBJC_IVAR_$_ATXHomeScreenSuggestionClientGuardedData.clientIdentifier
+ OBJC_IVAR_$_ATXWidgetSmartStackRequest._stackLayoutSize
+ _ATXBGSTDeferAfterSecondsKey
+ _ATXBGSTStatusDeferKey
+ _ATXBGSTStatusDoneKey
+ _ATXBGSTStatusRanForSecondsKey
+ __102-[ATXHomeScreenSuggestionClient _updateLoggerStacksToStackSuggestionsFromHomeScreenCachedSuggestions:]_block_invoke.166
+ __112-[ATXModeEntityScorer assignModeEntityScores:entityTypeIdentifier:entityIdentifier:score:modeConfigurationType:]_block_invoke.39
+ __112-[ATXModeEntityScorer assignModeEntityScores:entityTypeIdentifier:entityIdentifier:score:modeConfigurationType:]_block_invoke.39.cold.1
+ __113-[ATXModeEntityScorer modeEntityScoresFromCacheForModeEntityTypeIdentifier:modeIdentifier:modeConfigurationType:]_block_invoke.34
+ __113-[ATXModeEntityScorer modeEntityScoresFromCacheForModeEntityTypeIdentifier:modeIdentifier:modeConfigurationType:]_block_invoke.34.cold.1
+ __124-[ATXModeEntityScorerClient assignModeEntityScores:entityTypeIdentifier:entityIdentifier:score:modeConfigurationType:reply:]_block_invoke.114
+ __125-[ATXModeEntityScorerClient modeEntityScoresFromCacheForModeEntityTypeIdentifier:modeIdentifier:modeConfigurationType:reply:]_block_invoke.110
+ __126-[ATXDefaultHomeScreenItemManager fetchGalleryItemsForVariant:gridSize:supportedFamilies:personaIdentifier:completionHandler:]_block_invoke.57
+ __126-[ATXDefaultHomeScreenItemManager fetchGalleryItemsForVariant:gridSize:supportedFamilies:personaIdentifier:completionHandler:]_block_invoke.64
+ __126-[ATXDefaultHomeScreenItemManager fetchGalleryItemsForVariant:gridSize:supportedFamilies:personaIdentifier:completionHandler:]_block_invoke.67
+ __126-[ATXDefaultHomeScreenItemManager fetchGalleryItemsForVariant:gridSize:supportedFamilies:personaIdentifier:completionHandler:]_block_invoke.70
+ __139+[ATXDefaultHomeScreenItemManager _descriptorsByFilteringDescriptors:disabledApps:excludedWidgetsWithIdentifiers:client:personaIdentifier:]_block_invoke.cold.1
+ __139+[ATXDefaultHomeScreenItemManager _descriptorsByFilteringDescriptors:disabledApps:excludedWidgetsWithIdentifiers:client:personaIdentifier:]_block_invoke.cold.2
+ __139+[ATXDefaultHomeScreenItemManager _descriptorsByFilteringDescriptors:disabledApps:excludedWidgetsWithIdentifiers:client:personaIdentifier:]_block_invoke.cold.3
+ __161-[ATXHomeScreenSuggestionClient _replaceSuggestionWithId:fromSuggestionsArray:suggestionLayoutType:usedFallbackIndexSet:shouldSuggestionsBeDisjoint:guardedData:]_block_invoke.236
+ __178-[ATXHomeScreenSuggestionClient initWithHomeScreenConfigCache:engagementRecordManager:widgetDwellTracker:widgetDismissManager:uiCacheManager:actionPredictionClient:store:logger:]_block_invoke.90
+ __178-[ATXHomeScreenSuggestionClient initWithHomeScreenConfigCache:engagementRecordManager:widgetDwellTracker:widgetDismissManager:uiCacheManager:actionPredictionClient:store:logger:]_block_invoke.90.cold.1
+ __178-[ATXHomeScreenSuggestionClient initWithHomeScreenConfigCache:engagementRecordManager:widgetDwellTracker:widgetDismissManager:uiCacheManager:actionPredictionClient:store:logger:]_block_invoke.96
+ __178-[ATXHomeScreenSuggestionClient initWithHomeScreenConfigCache:engagementRecordManager:widgetDwellTracker:widgetDismissManager:uiCacheManager:actionPredictionClient:store:logger:]_block_invoke.96.cold.1
+ __178-[ATXHomeScreenSuggestionClient initWithHomeScreenConfigCache:engagementRecordManager:widgetDwellTracker:widgetDismissManager:uiCacheManager:actionPredictionClient:store:logger:]_block_invoke_2.91
+ __178-[ATXHomeScreenSuggestionClient initWithHomeScreenConfigCache:engagementRecordManager:widgetDwellTracker:widgetDismissManager:uiCacheManager:actionPredictionClient:store:logger:]_block_invoke_2.91.cold.1
+ __202-[ATXDefaultHomeScreenItemOnboardingStacksProducer _personalizedAmbientOnboardingStacksForSize:stack1RequiredWidgetPersonalities:stack2RequiredWidgetPersonalities:rankedWidgets:usedWidgetPersonalities:]_block_invoke.116
+ __248-[ATXDefaultHomeScreenItemOnboardingStacksProducer _personalizedOnboardingStackForSize:requiredWidgetPersonalities:conditionalWidgetPersonalities:fallbackWidgetPersonalities:rankedThirdPartyWidgets:usedWidgetPersonalities:shouldAdd3PWidgetToStack:]_block_invoke.128
+ __33-[ATXModeEntityScorerClient init]_block_invoke.69
+ __47-[ATXModeEntityScorer scoreNotifications:mode:]_block_invoke.25
+ __47-[ATXModeEntityScorer scoreNotifications:mode:]_block_invoke.25.cold.1
+ __49-[ATXModeEntityScorer rankedAppsForMode:options:]_block_invoke.23
+ __49-[ATXModeEntityScorer rankedAppsForMode:options:]_block_invoke.23.cold.1
+ __49-[ATXModeEntityScorer scoreAppsForDenyList:mode:]_block_invoke.57
+ __49-[ATXModeEntityScorer scoreAppsForDenyList:mode:]_block_invoke.57.cold.1
+ __50-[ATXModeEntityScorerClient scoreApps:mode:reply:]_block_invoke.91
+ __51-[ATXModeEntityScorer scoreUserNotifications:mode:]_block_invoke.24
+ __51-[ATXModeEntityScorer scoreUserNotifications:mode:]_block_invoke.24.cold.1
+ __52-[ATXModeEntityScorer rankedAppsForDenyListForMode:]_block_invoke.58
+ __52-[ATXModeEntityScorer rankedAppsForDenyListForMode:]_block_invoke.58.cold.1
+ __53-[ATXModeEntityScorer scoreContactsForDenyList:mode:]_block_invoke.59
+ __53-[ATXModeEntityScorer scoreContactsForDenyList:mode:]_block_invoke.59.cold.1
+ __53-[ATXModeEntityScorerClient rankedAppsForMode:reply:]_block_invoke.92
+ __54-[ATXModeEntityScorerClient scoreContacts:mode:reply:]_block_invoke.84
+ __55-[ATXModeEntityScorer rankedAppsForMode:options:reply:]_block_invoke.cold.1
+ __56-[ATXModeEntityScorerClient rankedWidgetsForMode:reply:]_block_invoke.94
+ __57-[ATXModeEntityScorer rankedAppsForNotificationsForMode:]_block_invoke.30
+ __57-[ATXModeEntityScorer rankedAppsForNotificationsForMode:]_block_invoke.30.cold.1
+ __57-[ATXModeEntityScorerClient rankedContactsForMode:reply:]_block_invoke.87
+ __58-[ATXModeEntityScorer rankedNotificationsForMode:options:]_block_invoke.28
+ __58-[ATXModeEntityScorer rankedNotificationsForMode:options:]_block_invoke.29
+ __58-[ATXModeEntityScorer rankedNotificationsForMode:options:]_block_invoke.29.cold.1
+ __58-[ATXModeEntityScorer rankedNotificationsForMode:options:]_block_invoke.cold.1
+ __59-[ATXModeEntityScorer rankedContactsForMode:options:reply:]_block_invoke.cold.1
+ __59-[ATXModeEntityScorerClient scoreNotifications:mode:reply:]_block_invoke.95
+ __61-[ATXModeEntityScorer rankedContactsForNotificationsForMode:]_block_invoke.31
+ __61-[ATXModeEntityScorer rankedContactsForNotificationsForMode:]_block_invoke.31.cold.1
+ __61-[ATXModeEntityScorerClient rankedAppsForMode:options:reply:]_block_invoke.93
+ __61-[ATXModeEntityScorerClient rankedAppsForMode:options:reply:]_block_invoke.cold.1
+ __61-[ATXModeEntityScorerClient scoreAppsForDenyList:mode:reply:]_block_invoke.103
+ __62-[ATXModeEntityScorerClient rankedNotificationsForMode:reply:]_block_invoke.96
+ __64-[ATXModeEntityScorer rankedContactsForDenyListForMode:options:]_block_invoke.60
+ __64-[ATXModeEntityScorer rankedContactsForDenyListForMode:options:]_block_invoke.60.cold.1
+ __64-[ATXModeEntityScorer rankedNotificationsForMode:options:reply:]_block_invoke.cold.1
+ __64-[ATXModeEntityScorerClient rankedAppsForDenyListForMode:reply:]_block_invoke.104
+ __65-[ATXModeEntityScorerClient rankedContactsForMode:options:reply:]_block_invoke.90
+ __65-[ATXModeEntityScorerClient rankedContactsForMode:options:reply:]_block_invoke.cold.1
+ __65-[ATXModeEntityScorerClient scoreContactsForDenyList:mode:reply:]_block_invoke.108
+ __68-[ATXHomeScreenSuggestionClient listener:shouldAcceptNewConnection:]_block_invoke.184
+ __69-[ATXModeEntityScorerClient rankedAppsForNotificationsForMode:reply:]_block_invoke.98
+ __70-[ATXModeEntityScorerClient rankedNotificationsForMode:options:reply:]_block_invoke.97
+ __70-[ATXModeEntityScorerClient rankedNotificationsForMode:options:reply:]_block_invoke.cold.1
+ __73-[ATXModeEntityScorerClient rankedContactsForNotificationsForMode:reply:]_block_invoke.99
+ __76-[ATXModeEntityScorerClient rankedContactsForDenyListForMode:options:reply:]_block_invoke.109
+ __79-[ATXDefaultHomeScreenItemOnboardingStacksProducer generatedStacksWithRequest:]_block_invoke.94
+ __79-[ATXDefaultHomeScreenItemOnboardingStacksProducer generatedStacksWithRequest:]_block_invoke.99
+ __85-[ATXDefaultHomeScreenItemOnboardingStacksProducer hasConfiguredHomeAccessoryControl]_block_invoke.149
+ __85-[ATXDefaultHomeScreenItemOnboardingStacksProducer hasConfiguredHomeAccessoryControl]_block_invoke.149.cold.1
+ __88-[ATXDefaultHomeScreenItemManager fetchWidgetGalleryItemsWithRequest:completionHandler:]_block_invoke.52
+ __98-[ATXHomeScreenSuggestionClient _replaceSuggestionWithId:shouldSuggestionsBeDisjoint:guardedData:]_block_invoke.233
+ ___106-[ATXHomeScreenConfigCache loadHomeScreenPageConfigurationsIncludingHidden:forClientWithIdentifier:error:]_block_invoke
+ ___107-[ATXHomeScreenSuggestionClient loadHomeScreenPageConfigurationsForClientWithIdentifier:completionHandler:]_block_invoke
+ ___109-[ATXHomeScreenSuggestionClient writeHomeScreenPageConfigurations:forClientWithIdentifier:completionHandler:]_block_invoke
+ ___122-[ATXHomeScreenSuggestionClient _writeHomeScreenPageConfigurations:forClientWithIdentifier:guardedData:completionHandler:]_block_invoke
+ ___139+[ATXDefaultHomeScreenItemManager _descriptorsByFilteringDescriptors:disabledApps:excludedWidgetsWithIdentifiers:client:personaIdentifier:]_block_invoke
+ ___201-[ATXDefaultHomeScreenItemOnboardingStacksProducer _personalizedStacksForSize:requiredWidgetPersonalitiesPerStack:rankedWidgets:usedWidgetPersonalities:maxNumberOfWidgetsPerStack:denyListOfExtensions:]_block_invoke
+ ___49-[ATXModeEntityScorer rankedAppsForMode:options:]_block_invoke
+ ___49-[ATXModeEntityScorer rankedAppsForMode:options:]_block_invoke_2
+ ___55-[ATXModeEntityScorer rankedAppsForMode:options:reply:]_block_invoke
+ ___58-[ATXModeEntityScorer rankedNotificationsForMode:options:]_block_invoke
+ ___59-[ATXModeEntityScorer rankedContactsForMode:options:reply:]_block_invoke
+ ___61-[ATXModeEntityScorerClient rankedAppsForMode:options:reply:]_block_invoke
+ ___64-[ATXModeEntityScorer rankedNotificationsForMode:options:reply:]_block_invoke
+ ___65-[ATXModeEntityScorerClient rankedContactsForMode:options:reply:]_block_invoke
+ ___70-[ATXModeEntityScorerClient rankedNotificationsForMode:options:reply:]_block_invoke
+ ___79-[ATXDefaultHomeScreenItemOnboardingStacksProducer generatedStacksWithRequest:]_block_invoke
+ ___block_descriptor_56_e8_32bs_e29_v24?0"NSArray"8"NSError"16l
+ ___block_descriptor_80_e8_32s40s48s56s_e29_B16?0"CHSWidgetDescriptor"8l
+ ___kCFBooleanFalse
+ __block_literal_global.115
+ __block_literal_global.118
+ __block_literal_global.139
+ __block_literal_global.148
+ __block_literal_global.183
+ __block_literal_global.186
+ __block_literal_global.197
+ __block_literal_global.222
+ __block_literal_global.224
+ __block_literal_global.226
+ __block_literal_global.572
+ _objc_msgSend$_descriptorsByFilteringDescriptors:disabledApps:excludedWidgetsWithIdentifiers:client:personaIdentifier:
+ _objc_msgSend$_didDeferForTestMode
+ _objc_msgSend$_filePathForHomeScreenPageConfigWithClientIdentifier:
+ _objc_msgSend$_generateSmartStackWithDescriptorCacheFromRequest:error:
+ _objc_msgSend$_generateSmartStacksWithRequest:error:
+ _objc_msgSend$_personalizedStacksForSize:requiredWidgetPersonalitiesPerStack:rankedWidgets:usedWidgetPersonalities:maxNumberOfWidgetsPerStack:denyListOfExtensions:
+ _objc_msgSend$_setDoneForTestMode
+ _objc_msgSend$_setProgressUnitsForTestMode:
+ _objc_msgSend$_writeHomeScreenPageConfigurations:forClientWithIdentifier:guardedData:completionHandler:
+ _objc_msgSend$effectiveContainerBundleIdentifier
+ _objc_msgSend$generateItemsForWidgetGalleryWithRequest:error:
+ _objc_msgSend$generatedStacksWithRequest:
+ _objc_msgSend$initWithCandidateWidgets:cachedWidgetPersonalityToAppScore:personalityToDescriptorDictionary:adblDrainClassification:isiPad:isDayZeroExperience:shouldIncludeContactsWidget:cachedHasiCloudFamily:appLaunchCounts:isAmbient:
+ _objc_msgSend$jobCreationTime
+ _objc_msgSend$loadHomeScreenAndTodayPageConfigurationsIncludingHidden:forClientWithIdentifier:error:
+ _objc_msgSend$loadHomeScreenPageConfigurationsIncludingHidden:forClientWithIdentifier:error:
+ _objc_msgSend$mergedDescriptorsFrom:withAdditional:
+ _objc_msgSend$prioritizationSetting
+ _objc_msgSend$rankedAppsForMode:options:reply:
+ _objc_msgSend$rankedContactsForMode:options:reply:
+ _objc_msgSend$rankedNotificationsForMode:options:
+ _objc_msgSend$rankedNotificationsForMode:options:reply:
+ _objc_msgSend$resolvedAction
+ _objc_msgSend$resultStatus
+ _objc_msgSend$setConfiguration:
+ _objc_msgSend$setJobCreationTime:
+ _objc_msgSend$setResultStatus:
+ _objc_msgSend$stringForWidgetClient
+ _objc_msgSend$summarizationSetting
+ _objc_msgSend$writeHomeScreenPageConfigurations:forClientWithIdentifier:error:
+ supportsAppWithRecord:.denyList
- +[ATXDefaultHomeScreenItemManager isCHSWidgetDescriptorAllowedForCarPlay:disabledApps:excludedWidgetsWithIdentifiers:]
- -[ATXDefaultHomeScreenItemManager _generateSmartStackForCarPlayWithDescriptorCacheFromRequest:error:]
- -[ATXDefaultHomeScreenItemManager _generateSmartStackForCarPlayWithDescriptorCacheFromRequest:error:].cold.1
- -[ATXDefaultHomeScreenItemManager _generateSmartStacksForCarPlayWithRequest:error:]
- -[ATXDefaultHomeScreenItemManager galleryItemsForCarPlayWithRequest:error:]
- -[ATXDefaultHomeScreenItemManager galleryItemsForCarPlayWithRequest:error:].cold.1
- -[ATXDefaultHomeScreenItemManager galleryItemsForCarPlayWithRequest:error:].cold.2
- -[ATXDefaultHomeScreenItemOnboardingStacksProducer _carPlayOnboardingStacks]
- -[ATXDefaultHomeScreenItemOnboardingStacksProducer _personalizedCarPlayOnboardingStacksForSize:requiredWidgetPersonalitiesPerStack:rankedWidgets:usedWidgetPersonalities:maxNumberOfWidgetsPerStack:denyListOfExtensions:]
- -[ATXDefaultHomeScreenItemOnboardingStacksProducer initWithCandidateWidgets:cachedWidgetPersonalityToAppScore:personalityToDescriptorDictionary:adblDrainClassification:isiPad:isDayZeroExperience:shouldIncludeContactsWidget:cachedHasiCloudFamily:appLaunchCounts:isAmbient:isCarPlay:]
- -[ATXDefaultHomeScreenItemOnboardingStacksProducer isCarPlay]
- -[ATXDefaultHomeScreenItemOnboardingStacksProducer setSmartStackRequest:]
- -[ATXDefaultHomeScreenItemOnboardingStacksProducer smartStackRequest]
- -[ATXDefaultHomeScreenItemProducer carPlayOnboardingStacks]
- -[ATXHomeScreenConfigCache _filePathForHomeScreenPageConfig]
- -[ATXHomeScreenConfigCache loadHomeScreenAndTodayPageConfigurationsIncludingHidden:error:].cold.1
- -[ATXHomeScreenConfigCache writeHomeScreenPageConfigurations:error:].cold.1
- -[ATXHomeScreenSuggestionClient _writeHomeScreenPageConfigurations:guardedData:completionHandler:]
- -[ATXHomeScreenSuggestionClient _writeHomeScreenPageConfigurations:guardedData:completionHandler:].cold.1
- GCC_except_table221
- GCC_except_table36
- GCC_except_table94
- OBJC_IVAR_$_ATXDefaultHomeScreenItemOnboardingStacksProducer._isCarPlay
- OBJC_IVAR_$_ATXDefaultHomeScreenItemOnboardingStacksProducer._smartStackRequest
- __102-[ATXHomeScreenSuggestionClient _updateLoggerStacksToStackSuggestionsFromHomeScreenCachedSuggestions:]_block_invoke.165
- __112-[ATXModeEntityScorer assignModeEntityScores:entityTypeIdentifier:entityIdentifier:score:modeConfigurationType:]_block_invoke.37
- __112-[ATXModeEntityScorer assignModeEntityScores:entityTypeIdentifier:entityIdentifier:score:modeConfigurationType:]_block_invoke.38.cold.1
- __113-[ATXModeEntityScorer modeEntityScoresFromCacheForModeEntityTypeIdentifier:modeIdentifier:modeConfigurationType:]_block_invoke.32
- __113-[ATXModeEntityScorer modeEntityScoresFromCacheForModeEntityTypeIdentifier:modeIdentifier:modeConfigurationType:]_block_invoke.33.cold.1
- __124-[ATXModeEntityScorerClient assignModeEntityScores:entityTypeIdentifier:entityIdentifier:score:modeConfigurationType:reply:]_block_invoke.105
- __125-[ATXModeEntityScorerClient modeEntityScoresFromCacheForModeEntityTypeIdentifier:modeIdentifier:modeConfigurationType:reply:]_block_invoke.101
- __126-[ATXDefaultHomeScreenItemManager fetchGalleryItemsForVariant:gridSize:supportedFamilies:personaIdentifier:completionHandler:]_block_invoke.55
- __126-[ATXDefaultHomeScreenItemManager fetchGalleryItemsForVariant:gridSize:supportedFamilies:personaIdentifier:completionHandler:]_block_invoke.62
- __126-[ATXDefaultHomeScreenItemManager fetchGalleryItemsForVariant:gridSize:supportedFamilies:personaIdentifier:completionHandler:]_block_invoke.65
- __126-[ATXDefaultHomeScreenItemManager fetchGalleryItemsForVariant:gridSize:supportedFamilies:personaIdentifier:completionHandler:]_block_invoke.68
- __161-[ATXHomeScreenSuggestionClient _replaceSuggestionWithId:fromSuggestionsArray:suggestionLayoutType:usedFallbackIndexSet:shouldSuggestionsBeDisjoint:guardedData:]_block_invoke.235
- __178-[ATXHomeScreenSuggestionClient initWithHomeScreenConfigCache:engagementRecordManager:widgetDwellTracker:widgetDismissManager:uiCacheManager:actionPredictionClient:store:logger:]_block_invoke.88
- __178-[ATXHomeScreenSuggestionClient initWithHomeScreenConfigCache:engagementRecordManager:widgetDwellTracker:widgetDismissManager:uiCacheManager:actionPredictionClient:store:logger:]_block_invoke.89.cold.1
- __178-[ATXHomeScreenSuggestionClient initWithHomeScreenConfigCache:engagementRecordManager:widgetDwellTracker:widgetDismissManager:uiCacheManager:actionPredictionClient:store:logger:]_block_invoke.94
- __178-[ATXHomeScreenSuggestionClient initWithHomeScreenConfigCache:engagementRecordManager:widgetDwellTracker:widgetDismissManager:uiCacheManager:actionPredictionClient:store:logger:]_block_invoke.94.cold.1
- __178-[ATXHomeScreenSuggestionClient initWithHomeScreenConfigCache:engagementRecordManager:widgetDwellTracker:widgetDismissManager:uiCacheManager:actionPredictionClient:store:logger:]_block_invoke_2.90
- __178-[ATXHomeScreenSuggestionClient initWithHomeScreenConfigCache:engagementRecordManager:widgetDwellTracker:widgetDismissManager:uiCacheManager:actionPredictionClient:store:logger:]_block_invoke_2.90.cold.1
- __202-[ATXDefaultHomeScreenItemOnboardingStacksProducer _personalizedAmbientOnboardingStacksForSize:stack1RequiredWidgetPersonalities:stack2RequiredWidgetPersonalities:rankedWidgets:usedWidgetPersonalities:]_block_invoke.112
- __248-[ATXDefaultHomeScreenItemOnboardingStacksProducer _personalizedOnboardingStackForSize:requiredWidgetPersonalities:conditionalWidgetPersonalities:fallbackWidgetPersonalities:rankedThirdPartyWidgets:usedWidgetPersonalities:shouldAdd3PWidgetToStack:]_block_invoke.124
- __33-[ATXModeEntityScorerClient init]_block_invoke.63
- __47-[ATXModeEntityScorer scoreNotifications:mode:]_block_invoke.24
- __47-[ATXModeEntityScorer scoreNotifications:mode:]_block_invoke.24.cold.1
- __49-[ATXModeEntityScorer scoreAppsForDenyList:mode:]_block_invoke.54
- __49-[ATXModeEntityScorer scoreAppsForDenyList:mode:]_block_invoke.54.cold.1
- __50-[ATXModeEntityScorer rankedNotificationsForMode:]_block_invoke.27
- __50-[ATXModeEntityScorer rankedNotificationsForMode:]_block_invoke.28
- __50-[ATXModeEntityScorer rankedNotificationsForMode:]_block_invoke.28.cold.1
- __50-[ATXModeEntityScorer rankedNotificationsForMode:]_block_invoke.cold.1
- __50-[ATXModeEntityScorerClient scoreApps:mode:reply:]_block_invoke.84
- __51-[ATXModeEntityScorer scoreUserNotifications:mode:]_block_invoke.23
- __51-[ATXModeEntityScorer scoreUserNotifications:mode:]_block_invoke.23.cold.1
- __52-[ATXModeEntityScorer rankedAppsForDenyListForMode:]_block_invoke.55
- __52-[ATXModeEntityScorer rankedAppsForDenyListForMode:]_block_invoke.55.cold.1
- __53-[ATXModeEntityScorer scoreContactsForDenyList:mode:]_block_invoke.56
- __53-[ATXModeEntityScorer scoreContactsForDenyList:mode:]_block_invoke.56.cold.1
- __53-[ATXModeEntityScorerClient rankedAppsForMode:reply:]_block_invoke.85
- __54-[ATXModeEntityScorerClient scoreContacts:mode:reply:]_block_invoke.78
- __56-[ATXModeEntityScorerClient rankedWidgetsForMode:reply:]_block_invoke.86
- __57-[ATXModeEntityScorer rankedAppsForNotificationsForMode:]_block_invoke.29
- __57-[ATXModeEntityScorer rankedAppsForNotificationsForMode:]_block_invoke.29.cold.1
- __57-[ATXModeEntityScorerClient rankedContactsForMode:reply:]_block_invoke.81
- __59-[ATXModeEntityScorerClient scoreNotifications:mode:reply:]_block_invoke.87
- __61-[ATXModeEntityScorer rankedContactsForNotificationsForMode:]_block_invoke.30
- __61-[ATXModeEntityScorer rankedContactsForNotificationsForMode:]_block_invoke.30.cold.1
- __61-[ATXModeEntityScorerClient scoreAppsForDenyList:mode:reply:]_block_invoke.94
- __62-[ATXModeEntityScorerClient rankedNotificationsForMode:reply:]_block_invoke.88
- __64-[ATXModeEntityScorer rankedContactsForDenyListForMode:options:]_block_invoke.57
- __64-[ATXModeEntityScorer rankedContactsForDenyListForMode:options:]_block_invoke.57.cold.1
- __64-[ATXModeEntityScorerClient rankedAppsForDenyListForMode:reply:]_block_invoke.95
- __65-[ATXModeEntityScorerClient scoreContactsForDenyList:mode:reply:]_block_invoke.99
- __68-[ATXHomeScreenSuggestionClient listener:shouldAcceptNewConnection:]_block_invoke.183
- __69-[ATXModeEntityScorerClient rankedAppsForNotificationsForMode:reply:]_block_invoke.89
- __73-[ATXModeEntityScorerClient rankedContactsForNotificationsForMode:reply:]_block_invoke.90
- __76-[ATXDefaultHomeScreenItemOnboardingStacksProducer _carPlayOnboardingStacks]_block_invoke.91
- __76-[ATXDefaultHomeScreenItemOnboardingStacksProducer _carPlayOnboardingStacks]_block_invoke.96
- __76-[ATXModeEntityScorerClient rankedContactsForDenyListForMode:options:reply:]_block_invoke.100
- __85-[ATXDefaultHomeScreenItemOnboardingStacksProducer hasConfiguredHomeAccessoryControl]_block_invoke.145
- __85-[ATXDefaultHomeScreenItemOnboardingStacksProducer hasConfiguredHomeAccessoryControl]_block_invoke.145.cold.1
- __88-[ATXDefaultHomeScreenItemManager fetchWidgetGalleryItemsWithRequest:completionHandler:]_block_invoke.49
- __98-[ATXHomeScreenSuggestionClient _replaceSuggestionWithId:shouldSuggestionsBeDisjoint:guardedData:]_block_invoke.232
- ___101-[ATXDefaultHomeScreenItemManager _generateSmartStackForCarPlayWithDescriptorCacheFromRequest:error:]_block_invoke
- ___218-[ATXDefaultHomeScreenItemOnboardingStacksProducer _personalizedCarPlayOnboardingStacksForSize:requiredWidgetPersonalitiesPerStack:rankedWidgets:usedWidgetPersonalities:maxNumberOfWidgetsPerStack:denyListOfExtensions:]_block_invoke
- ___50-[ATXModeEntityScorer rankedNotificationsForMode:]_block_invoke
- ___75-[ATXDefaultHomeScreenItemManager galleryItemsForCarPlayWithRequest:error:]_block_invoke
- ___76-[ATXDefaultHomeScreenItemOnboardingStacksProducer _carPlayOnboardingStacks]_block_invoke
- ___82-[ATXHomeScreenConfigCache loadHomeScreenPageConfigurationsIncludingHidden:error:]_block_invoke
- ___88-[ATXDefaultHomeScreenItemManager fetchWidgetGalleryItemsWithRequest:completionHandler:]_block_invoke_2
- ___98-[ATXHomeScreenSuggestionClient _writeHomeScreenPageConfigurations:guardedData:completionHandler:]_block_invoke
- __block_literal_global.105
- __block_literal_global.114
- __block_literal_global.123
- __block_literal_global.144
- __block_literal_global.170
- __block_literal_global.182
- __block_literal_global.185
- __block_literal_global.196
- __block_literal_global.221
- __block_literal_global.223
- __block_literal_global.225
- __block_literal_global.571
- _objc_msgSend$_carPlayOnboardingStacks
- _objc_msgSend$_filePathForHomeScreenPageConfig
- _objc_msgSend$_generateSmartStackForCarPlayWithDescriptorCacheFromRequest:error:
- _objc_msgSend$_generateSmartStacksForCarPlayWithRequest:error:
- _objc_msgSend$_personalizedCarPlayOnboardingStacksForSize:requiredWidgetPersonalitiesPerStack:rankedWidgets:usedWidgetPersonalities:maxNumberOfWidgetsPerStack:denyListOfExtensions:
- _objc_msgSend$_writeHomeScreenPageConfigurations:guardedData:completionHandler:
- _objc_msgSend$carPlayOnboardingStacks
- _objc_msgSend$galleryItemsForCarPlayWithRequest:error:
- _objc_msgSend$initWithCandidateWidgets:cachedWidgetPersonalityToAppScore:personalityToDescriptorDictionary:adblDrainClassification:isiPad:isDayZeroExperience:shouldIncludeContactsWidget:cachedHasiCloudFamily:appLaunchCounts:isAmbient:isCarPlay:
- _objc_msgSend$isCHSWidgetDescriptorAllowedForCarPlay:disabledApps:excludedWidgetsWithIdentifiers:
- _objc_msgSend$isCarPlay
- _objc_msgSend$setSmartStackRequest:
- _objc_msgSend$writeHomeScreenPageConfigurations:error:

```

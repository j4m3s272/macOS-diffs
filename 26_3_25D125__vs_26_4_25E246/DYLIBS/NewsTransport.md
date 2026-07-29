## NewsTransport

> `/System/Library/PrivateFrameworks/NewsTransport.framework/Versions/A/NewsTransport`

```diff

-5805.0.0.0.0
-  __TEXT.__text: 0x28778c
-  __TEXT.__auth_stubs: 0x390
-  __TEXT.__objc_methlist: 0x376ac
+5871.0.0.0.0
+  __TEXT.__text: 0x2a0af8
+  __TEXT.__auth_stubs: 0x380
+  __TEXT.__objc_methlist: 0x37c0c
   __TEXT.__const: 0x48
-  __TEXT.__cstring: 0x11d2a
-  __TEXT.__unwind_info: 0x4f18
-  __TEXT.__objc_classname: 0x26a7
-  __TEXT.__objc_methname: 0x557df
-  __TEXT.__objc_methtype: 0xcbd7
-  __TEXT.__objc_stubs: 0x91e0
-  __DATA_CONST.__got: 0x940
+  __TEXT.__cstring: 0x11e07
+  __TEXT.__unwind_info: 0x78f0
+  __TEXT.__objc_classname: 0x26e8
+  __TEXT.__objc_methname: 0x55d37
+  __TEXT.__objc_methtype: 0xcc61
+  __TEXT.__objc_stubs: 0x92a0
+  __DATA_CONST.__got: 0x958
   __DATA_CONST.__const: 0x72c8
-  __DATA_CONST.__objc_classlist: 0xb88
+  __DATA_CONST.__objc_classlist: 0xba0
   __DATA_CONST.__objc_protolist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x11510
-  __DATA_CONST.__objc_superrefs: 0xb88
-  __AUTH_CONST.__auth_got: 0x1d0
-  __AUTH_CONST.__cfstring: 0x16000
-  __AUTH_CONST.__objc_const: 0x4d8f0
-  __AUTH.__objc_data: 0x41c8
-  __DATA.__objc_ivar: 0x4010
+  __DATA_CONST.__objc_selrefs: 0x11620
+  __DATA_CONST.__objc_superrefs: 0xba0
+  __AUTH_CONST.__auth_got: 0x1c8
+  __AUTH_CONST.__cfstring: 0x16120
+  __AUTH_CONST.__objc_const: 0x4e118
+  __AUTH.__objc_data: 0x42b8
+  __DATA.__objc_ivar: 0x4074
   __DATA.__data: 0x60
   __DATA_DIRTY.__objc_data: 0x3188
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/PrivateFrameworks/ProtocolBuffer.framework/Versions/A/ProtocolBuffer
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: F694DD5E-11B7-32B5-B456-2D1A43DA284E
-  Functions: 18919
-  Symbols:   27285
+  UUID: 4CF2D67B-4988-3386-B5CF-A89FF10BD740
+  Functions: 19042
+  Symbols:   27456
   CStrings:  0
 
Symbols:
+ +[NTPBTodaySnapshot sectionsType]
+ +[NTPBTodaySnapshotSection itemsType]
+ -[NTPBArticleRecord hasLiveCoverageModifiedDate]
+ -[NTPBArticleRecord liveCoverageModifiedDate]
+ -[NTPBArticleRecord setLiveCoverageModifiedDate:]
+ -[NTPBArticleTopic hasIsEligibleForFeaturePromotion]
+ -[NTPBArticleTopic isEligibleForFeaturePromotion]
+ -[NTPBArticleTopic setHasIsEligibleForFeaturePromotion:]
+ -[NTPBArticleTopic setIsEligibleForFeaturePromotion:]
+ -[NTPBAsset etag]
+ -[NTPBAsset expiresAt]
+ -[NTPBAsset hasEtag]
+ -[NTPBAsset hasExpiresAt]
+ -[NTPBAsset setEtag:]
+ -[NTPBAsset setExpiresAt:]
+ -[NTPBForYouTodaySectionSpecificConfig hasStabilizeAcrossRefreshes]
+ -[NTPBForYouTodaySectionSpecificConfig setHasStabilizeAcrossRefreshes:]
+ -[NTPBForYouTodaySectionSpecificConfig setStabilizeAcrossRefreshes:]
+ -[NTPBForYouTodaySectionSpecificConfig stabilizeAcrossRefreshes]
+ -[NTPBPuzzleTypeRecord feedNavDarkModeImageURL]
+ -[NTPBPuzzleTypeRecord hasFeedNavDarkModeImageURL]
+ -[NTPBPuzzleTypeRecord setFeedNavDarkModeImageURL:]
+ -[NTPBReadingHistoryItem clusterID]
+ -[NTPBReadingHistoryItem hasClusterID]
+ -[NTPBReadingHistoryItem setClusterID:]
+ -[NTPBRecipeItem hasOrder]
+ -[NTPBRecipeItem order]
+ -[NTPBRecipeItem setHasOrder:]
+ -[NTPBRecipeItem setOrder:]
+ -[NTPBRecipeRecord hasRecipeRating]
+ -[NTPBRecipeRecord recipeRating]
+ -[NTPBRecipeRecord setRecipeRating:]
+ -[NTPBSportsEventRecord hasSportsLogoAltImageCompactURL]
+ -[NTPBSportsEventRecord hasSportsLogoAltImageLargeURL]
+ -[NTPBSportsEventRecord hasSportsLogoAltImageURL]
+ -[NTPBSportsEventRecord hasSportsLogoImageCompactURL]
+ -[NTPBSportsEventRecord hasSportsLogoImageLargeURL]
+ -[NTPBSportsEventRecord hasSportsLogoImageURL]
+ -[NTPBSportsEventRecord setSportsLogoAltImageCompactURL:]
+ -[NTPBSportsEventRecord setSportsLogoAltImageLargeURL:]
+ -[NTPBSportsEventRecord setSportsLogoAltImageURL:]
+ -[NTPBSportsEventRecord setSportsLogoImageCompactURL:]
+ -[NTPBSportsEventRecord setSportsLogoImageLargeURL:]
+ -[NTPBSportsEventRecord setSportsLogoImageURL:]
+ -[NTPBSportsEventRecord sportsLogoAltImageCompactURL]
+ -[NTPBSportsEventRecord sportsLogoAltImageLargeURL]
+ -[NTPBSportsEventRecord sportsLogoAltImageURL]
+ -[NTPBSportsEventRecord sportsLogoImageCompactURL]
+ -[NTPBSportsEventRecord sportsLogoImageLargeURL]
+ -[NTPBSportsEventRecord sportsLogoImageURL]
+ -[NTPBTagRecord feedNavDarkModeImageHQURL]
+ -[NTPBTagRecord feedNavDarkModeImageURL]
+ -[NTPBTagRecord hasFeedNavDarkModeImageHQURL]
+ -[NTPBTagRecord hasFeedNavDarkModeImageURL]
+ -[NTPBTagRecord setFeedNavDarkModeImageHQURL:]
+ -[NTPBTagRecord setFeedNavDarkModeImageURL:]
+ -[NTPBTagTodaySectionSpecificConfig hasStabilizeAcrossRefreshes]
+ -[NTPBTagTodaySectionSpecificConfig setHasStabilizeAcrossRefreshes:]
+ -[NTPBTagTodaySectionSpecificConfig setStabilizeAcrossRefreshes:]
+ -[NTPBTagTodaySectionSpecificConfig stabilizeAcrossRefreshes]
+ -[NTPBTodayResultOperationInfo hasLastEntrySnapshot]
+ -[NTPBTodayResultOperationInfo lastEntrySnapshot]
+ -[NTPBTodayResultOperationInfo setLastEntrySnapshot:]
+ -[NTPBTodaySnapshot .cxx_destruct]
+ -[NTPBTodaySnapshot addSections:]
+ -[NTPBTodaySnapshot clearSections]
+ -[NTPBTodaySnapshot copyWithZone:]
+ -[NTPBTodaySnapshot description]
+ -[NTPBTodaySnapshot dictionaryRepresentation]
+ -[NTPBTodaySnapshot hash]
+ -[NTPBTodaySnapshot isEqual:]
+ -[NTPBTodaySnapshot mergeFrom:]
+ -[NTPBTodaySnapshot readFrom:]
+ -[NTPBTodaySnapshot sectionsAtIndex:]
+ -[NTPBTodaySnapshot sectionsCount]
+ -[NTPBTodaySnapshot sections]
+ -[NTPBTodaySnapshot setSections:]
+ -[NTPBTodaySnapshot writeTo:]
+ -[NTPBTodaySnapshotItem .cxx_destruct]
+ -[NTPBTodaySnapshotItem copyWithZone:]
+ -[NTPBTodaySnapshotItem description]
+ -[NTPBTodaySnapshotItem dictionaryRepresentation]
+ -[NTPBTodaySnapshotItem hasIdentifier]
+ -[NTPBTodaySnapshotItem hash]
+ -[NTPBTodaySnapshotItem identifier]
+ -[NTPBTodaySnapshotItem isEqual:]
+ -[NTPBTodaySnapshotItem mergeFrom:]
+ -[NTPBTodaySnapshotItem readFrom:]
+ -[NTPBTodaySnapshotItem setIdentifier:]
+ -[NTPBTodaySnapshotItem writeTo:]
+ -[NTPBTodaySnapshotSection .cxx_destruct]
+ -[NTPBTodaySnapshotSection addItems:]
+ -[NTPBTodaySnapshotSection clearItems]
+ -[NTPBTodaySnapshotSection copyWithZone:]
+ -[NTPBTodaySnapshotSection description]
+ -[NTPBTodaySnapshotSection dictionaryRepresentation]
+ -[NTPBTodaySnapshotSection hasIdentifier]
+ -[NTPBTodaySnapshotSection hash]
+ -[NTPBTodaySnapshotSection identifier]
+ -[NTPBTodaySnapshotSection isEqual:]
+ -[NTPBTodaySnapshotSection itemsAtIndex:]
+ -[NTPBTodaySnapshotSection itemsCount]
+ -[NTPBTodaySnapshotSection items]
+ -[NTPBTodaySnapshotSection mergeFrom:]
+ -[NTPBTodaySnapshotSection readFrom:]
+ -[NTPBTodaySnapshotSection setIdentifier:]
+ -[NTPBTodaySnapshotSection setItems:]
+ -[NTPBTodaySnapshotSection writeTo:]
+ -[NTPBTodayWidgetConfig hasLiveCoverageActiveWindow]
+ -[NTPBTodayWidgetConfig liveCoverageActiveWindow]
+ -[NTPBTodayWidgetConfig setHasLiveCoverageActiveWindow:]
+ -[NTPBTodayWidgetConfig setLiveCoverageActiveWindow:]
+ OBJC_IVAR_$_NTPBArticleRecord._liveCoverageModifiedDate
+ OBJC_IVAR_$_NTPBArticleTopic._isEligibleForFeaturePromotion
+ OBJC_IVAR_$_NTPBAsset._etag
+ OBJC_IVAR_$_NTPBAsset._expiresAt
+ OBJC_IVAR_$_NTPBForYouTodaySectionSpecificConfig._stabilizeAcrossRefreshes
+ OBJC_IVAR_$_NTPBPuzzleTypeRecord._feedNavDarkModeImageURL
+ OBJC_IVAR_$_NTPBReadingHistoryItem._clusterID
+ OBJC_IVAR_$_NTPBRecipeItem._has
+ OBJC_IVAR_$_NTPBRecipeItem._order
+ OBJC_IVAR_$_NTPBRecipeRecord._recipeRating
+ OBJC_IVAR_$_NTPBSportsEventRecord._sportsLogoAltImageCompactURL
+ OBJC_IVAR_$_NTPBSportsEventRecord._sportsLogoAltImageLargeURL
+ OBJC_IVAR_$_NTPBSportsEventRecord._sportsLogoAltImageURL
+ OBJC_IVAR_$_NTPBSportsEventRecord._sportsLogoImageCompactURL
+ OBJC_IVAR_$_NTPBSportsEventRecord._sportsLogoImageLargeURL
+ OBJC_IVAR_$_NTPBSportsEventRecord._sportsLogoImageURL
+ OBJC_IVAR_$_NTPBTagRecord._feedNavDarkModeImageHQURL
+ OBJC_IVAR_$_NTPBTagRecord._feedNavDarkModeImageURL
+ OBJC_IVAR_$_NTPBTagTodaySectionSpecificConfig._stabilizeAcrossRefreshes
+ OBJC_IVAR_$_NTPBTodayResultOperationInfo._lastEntrySnapshot
+ OBJC_IVAR_$_NTPBTodaySnapshot._sections
+ OBJC_IVAR_$_NTPBTodaySnapshotItem._identifier
+ OBJC_IVAR_$_NTPBTodaySnapshotSection._identifier
+ OBJC_IVAR_$_NTPBTodaySnapshotSection._items
+ OBJC_IVAR_$_NTPBTodayWidgetConfig._liveCoverageActiveWindow
+ _NTPBTodaySnapshotItemReadFrom
+ _NTPBTodaySnapshotReadFrom
+ _NTPBTodaySnapshotSectionReadFrom
+ _OBJC_CLASS_$_NTPBTodaySnapshot
+ _OBJC_CLASS_$_NTPBTodaySnapshotItem
+ _OBJC_CLASS_$_NTPBTodaySnapshotSection
+ _OBJC_METACLASS_$_NTPBTodaySnapshot
+ _OBJC_METACLASS_$_NTPBTodaySnapshotItem
+ _OBJC_METACLASS_$_NTPBTodaySnapshotSection
+ __OBJC_$_CLASS_METHODS_NTPBTodaySnapshot
+ __OBJC_$_CLASS_METHODS_NTPBTodaySnapshotSection
+ __OBJC_$_INSTANCE_METHODS_NTPBTodaySnapshot
+ __OBJC_$_INSTANCE_METHODS_NTPBTodaySnapshotItem
+ __OBJC_$_INSTANCE_METHODS_NTPBTodaySnapshotSection
+ __OBJC_$_INSTANCE_VARIABLES_NTPBTodaySnapshot
+ __OBJC_$_INSTANCE_VARIABLES_NTPBTodaySnapshotItem
+ __OBJC_$_INSTANCE_VARIABLES_NTPBTodaySnapshotSection
+ __OBJC_$_PROP_LIST_NTPBTodaySnapshot
+ __OBJC_$_PROP_LIST_NTPBTodaySnapshotItem
+ __OBJC_$_PROP_LIST_NTPBTodaySnapshotSection
+ __OBJC_CLASS_PROTOCOLS_$_NTPBTodaySnapshot
+ __OBJC_CLASS_PROTOCOLS_$_NTPBTodaySnapshotItem
+ __OBJC_CLASS_PROTOCOLS_$_NTPBTodaySnapshotSection
+ __OBJC_CLASS_RO_$_NTPBTodaySnapshot
+ __OBJC_CLASS_RO_$_NTPBTodaySnapshotItem
+ __OBJC_CLASS_RO_$_NTPBTodaySnapshotSection
+ __OBJC_METACLASS_RO_$_NTPBTodaySnapshot
+ __OBJC_METACLASS_RO_$_NTPBTodaySnapshotItem
+ __OBJC_METACLASS_RO_$_NTPBTodaySnapshotSection
+ _objc_msgSend$addSections:
+ _objc_msgSend$setFeedNavDarkModeImageHQURL:
+ _objc_msgSend$setFeedNavDarkModeImageURL:
+ _objc_msgSend$setLastEntrySnapshot:
+ _objc_msgSend$setLiveCoverageModifiedDate:
+ _objc_msgSend$setRecipeRating:
- _objc_retainAutoreleaseReturnValue

```

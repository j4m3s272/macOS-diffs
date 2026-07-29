## ActionPredictionHeuristicsInternal

> `/System/Library/PrivateFrameworks/ActionPredictionHeuristicsInternal.framework/Versions/A/ActionPredictionHeuristicsInternal`

```diff

-619.19.0.0.0
-  __TEXT.__text: 0x43c4c
+627.11.0.0.0
+  __TEXT.__text: 0x436cc
   __TEXT.__auth_stubs: 0x710
-  __TEXT.__objc_methlist: 0x296c
+  __TEXT.__objc_methlist: 0x299c
   __TEXT.__const: 0x328
   __TEXT.__cstring: 0x3161
-  __TEXT.__gcc_except_tab: 0xe38
+  __TEXT.__gcc_except_tab: 0xe60
   __TEXT.__oslogstring: 0x6992
   __TEXT.__dlopen_cstrs: 0x1a0
-  __TEXT.__unwind_info: 0xe40
+  __TEXT.__unwind_info: 0x1000
   __TEXT.__objc_classname: 0xc7c
-  __TEXT.__objc_methname: 0x7788
-  __TEXT.__objc_methtype: 0x1191
-  __TEXT.__objc_stubs: 0x6a40
-  __DATA_CONST.__got: 0x860
+  __TEXT.__objc_methname: 0x79dc
+  __TEXT.__objc_methtype: 0x11f9
+  __TEXT.__objc_stubs: 0x6aa0
+  __DATA_CONST.__got: 0x868
   __DATA_CONST.__const: 0x430
   __DATA_CONST.__objc_classlist: 0x318
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1db0
+  __DATA_CONST.__objc_selrefs: 0x1dd8
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x228
   __DATA_CONST.__objc_arraydata: 0x120
   __AUTH_CONST.__auth_got: 0x398
   __AUTH_CONST.__const: 0x1280
   __AUTH_CONST.__cfstring: 0x3440
-  __AUTH_CONST.__objc_const: 0x9970
+  __AUTH_CONST.__objc_const: 0x99a0
   __AUTH_CONST.__objc_arrayobj: 0x1e0
   __AUTH_CONST.__objc_intobj: 0x90
   __AUTH.__objc_data: 0x690
-  __DATA.__objc_ivar: 0x2e0
+  __DATA.__objc_ivar: 0x2e4
   __DATA.__data: 0x340
-  __DATA.__bss: 0x300
+  __DATA.__bss: 0x2e0
   __DATA_DIRTY.__objc_data: 0x1860
   __DATA_DIRTY.__data: 0x40
-  __DATA_DIRTY.__bss: 0xe8
+  __DATA_DIRTY.__bss: 0x108
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreLocation.framework/Versions/A/CoreLocation

   - /System/Library/PrivateFrameworks/GeoServices.framework/Versions/A/GeoServices
   - /System/Library/PrivateFrameworks/IDS.framework/Versions/A/IDS
   - /System/Library/PrivateFrameworks/IntelligencePlatform.framework/Versions/A/IntelligencePlatform
+  - /System/Library/PrivateFrameworks/LinkServices.framework/Versions/A/LinkServices
   - /System/Library/PrivateFrameworks/MediaRemote.framework/Versions/A/MediaRemote
   - /System/Library/PrivateFrameworks/MobileTimer.framework/Versions/A/MobileTimer
   - /System/Library/PrivateFrameworks/PassKitCore.framework/Versions/A/PassKitCore

   - /System/Library/PrivateFrameworks/VoiceShortcutClient.framework/Versions/A/VoiceShortcutClient
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 3C97D77C-E509-347F-A4AC-85BFF03E2A3A
-  Functions: 1193
-  Symbols:   3791
+  UUID: 0A330550-1B27-305E-B4D6-9E591110C8D5
+  Functions: 1214
+  Symbols:   3841
   CStrings:  0
 
Symbols:
+ +[ATXContextHeuristicSuggestionProducer _suggestionWithAction:predictionReasons:localizedReason:score:dateInterval:allowedOnLockscreen:allowedOnHomeScreen:allowedOnSpotlight:shouldClearOnEngagement:]
+ +[ATXContextHeuristicSuggestionProducer _uiSpecWithTitle:subtitle:predictionReason:allowedOnLockscreen:allowedOnHomeScreen:allowedOnSpotlight:shouldClearOnEngagement:predictionReasons:dateInterval:]
+ +[ATXContextHeuristicSuggestionProducer groceryShoppingWithTitle:subtitle:heuristicName:predictionReasons:localizedReason:score:]
+ +[ATXContextHeuristicSuggestionProducer suggestionWithAction:predictionReasons:localizedReason:score:dateInterval:allowedOnLockscreen:allowedOnHomeScreen:allowedOnSpotlight:]
+ -[ATXHeuristicDevice relevantIntentProvider]
+ GCC_except_table31
+ GCC_except_table37
+ OBJC_IVAR_$_ATXHeuristicDevice._relevantIntentProvider
+ _OBJC_CLASS_$_LNRelevantIntentProvider
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ ___54-[ATXInformationHeuristicRefreshLocationTrigger _stop]_block_invoke
+ __block_literal_global.28
+ __block_literal_global.333
+ _objc_autorelease
+ _objc_msgSend$_suggestionWithAction:predictionReasons:localizedReason:score:dateInterval:allowedOnLockscreen:allowedOnHomeScreen:allowedOnSpotlight:shouldClearOnEngagement:
+ _objc_msgSend$_uiSpecWithTitle:subtitle:predictionReason:allowedOnLockscreen:allowedOnHomeScreen:allowedOnSpotlight:shouldClearOnEngagement:predictionReasons:dateInterval:
+ _objc_msgSend$atx_openShoppingExperienceActionWithTitle:subtitle:criteria:heuristicName:
+ _objc_msgSend$suggestionWithAction:predictionReasons:localizedReason:score:dateInterval:allowedOnLockscreen:allowedOnHomeScreen:allowedOnSpotlight:
- +[ATXContextHeuristicSuggestionProducer _uiSpecWithTitle:subtitle:predictionReason:shouldClearOnEngagement:predictionReasons:dateInterval:]
- GCC_except_table30
- GCC_except_table35
- __block_literal_global.25
- __block_literal_global.324
- _objc_msgSend$_uiSpecWithTitle:subtitle:predictionReason:shouldClearOnEngagement:predictionReasons:dateInterval:
- _objc_retainAutoreleaseReturnValue

```

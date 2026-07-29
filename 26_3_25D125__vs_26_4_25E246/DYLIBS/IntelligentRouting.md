## IntelligentRouting

> `/System/Library/PrivateFrameworks/IntelligentRouting.framework/Versions/A/IntelligentRouting`

```diff

-97.0.3.0.0
-  __TEXT.__text: 0xaf54
+123.0.2.0.3
+  __TEXT.__text: 0xdba4
   __TEXT.__auth_stubs: 0x230
-  __TEXT.__objc_methlist: 0x1104
+  __TEXT.__objc_methlist: 0x136c
   __TEXT.__const: 0x68
-  __TEXT.__cstring: 0xffb
+  __TEXT.__cstring: 0x13d2
   __TEXT.__gcc_except_tab: 0x80
-  __TEXT.__oslogstring: 0x9a1
-  __TEXT.__unwind_info: 0x348
-  __TEXT.__objc_classname: 0x169
-  __TEXT.__objc_methname: 0x1962
-  __TEXT.__objc_methtype: 0x48c
-  __TEXT.__objc_stubs: 0x10c0
-  __DATA_CONST.__got: 0xe0
-  __DATA_CONST.__const: 0x150
-  __DATA_CONST.__objc_classlist: 0x88
+  __TEXT.__oslogstring: 0xdbd
+  __TEXT.__unwind_info: 0x448
+  __TEXT.__objc_classname: 0x194
+  __TEXT.__objc_methname: 0x1e84
+  __TEXT.__objc_methtype: 0x5c4
+  __TEXT.__objc_stubs: 0x14c0
+  __DATA_CONST.__got: 0xf8
+  __DATA_CONST.__const: 0x2b8
+  __DATA_CONST.__objc_classlist: 0x98
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x658
+  __DATA_CONST.__objc_selrefs: 0x770
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x88
+  __DATA_CONST.__objc_superrefs: 0x98
   __AUTH_CONST.__auth_got: 0x128
-  __AUTH_CONST.__const: 0x140
-  __AUTH_CONST.__cfstring: 0x1240
-  __AUTH_CONST.__objc_const: 0x1a00
-  __AUTH.__objc_data: 0xa0
-  __DATA.__objc_ivar: 0xdc
+  __AUTH_CONST.__const: 0x170
+  __AUTH_CONST.__cfstring: 0x17a0
+  __AUTH_CONST.__objc_const: 0x1db0
+  __AUTH.__objc_data: 0x50
+  __DATA.__objc_ivar: 0x104
   __DATA.__data: 0x248
-  __DATA_DIRTY.__objc_data: 0x4b0
+  __DATA_DIRTY.__objc_data: 0x5a0
   __DATA_DIRTY.__bss: 0x8
   __DATA_DIRTY.__common: 0x18
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/PrivateFrameworks/IntelligentRoutingServices.framework/Versions/A/IntelligentRoutingServices
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: F57DB33E-1B53-3281-9AAB-D2A1D4AE2A08
-  Functions: 330
-  Symbols:   794
+  UUID: 1C938CBB-1CD4-3AD1-9B9B-402A06D58582
+  Functions: 390
+  Symbols:   954
   CStrings:  0
 
Symbols:
+ +[IRHomeSuggestion supportsSecureCoding]
+ +[IRHomeSuggestionTarget supportsSecureCoding]
+ +[IRSession classifyRoomName:accessoryNames:reply:]
+ +[IRSession terminateLLMServiceWithReply:]
+ -[IRContext homeSuggestions]
+ -[IRContext initWithCandidateResults:isBannerClassificationUnavailable:bundleIdentifier:homeSuggestions:]
+ -[IRContext initWithCandidateResults:isBannerClassificationUnavailable:bundleIdentifier:homeSuggestions:metadata:]
+ -[IRContext metadata]
+ -[IRHomeSuggestion .cxx_destruct]
+ -[IRHomeSuggestion accessoryServiceUUID]
+ -[IRHomeSuggestion copyWithZone:]
+ -[IRHomeSuggestion description]
+ -[IRHomeSuggestion encodeWithCoder:]
+ -[IRHomeSuggestion hash]
+ -[IRHomeSuggestion homeUUID]
+ -[IRHomeSuggestion initWithCoder:]
+ -[IRHomeSuggestion initWithType:targetUUID:targetName:accessoryServiceUUID:homeUUID:score:suggestionReason:]
+ -[IRHomeSuggestion initWithType:targetUUID:targetName:accessoryServiceUUID:homeUUID:score:suggestionReason:presentationMode:]
+ -[IRHomeSuggestion isEqual:]
+ -[IRHomeSuggestion presentationMode]
+ -[IRHomeSuggestion score]
+ -[IRHomeSuggestion setAccessoryServiceUUID:]
+ -[IRHomeSuggestion setHomeUUID:]
+ -[IRHomeSuggestion setPresentationMode:]
+ -[IRHomeSuggestion setScore:]
+ -[IRHomeSuggestion setSuggestionReason:]
+ -[IRHomeSuggestion setTargetName:]
+ -[IRHomeSuggestion setTargetUUID:]
+ -[IRHomeSuggestion setType:]
+ -[IRHomeSuggestion suggestionReason]
+ -[IRHomeSuggestion targetName]
+ -[IRHomeSuggestion targetUUID]
+ -[IRHomeSuggestion type]
+ -[IRHomeSuggestionTarget .cxx_destruct]
+ -[IRHomeSuggestionTarget copyWithZone:]
+ -[IRHomeSuggestionTarget description]
+ -[IRHomeSuggestionTarget encodeWithCoder:]
+ -[IRHomeSuggestionTarget hash]
+ -[IRHomeSuggestionTarget initWithCoder:]
+ -[IRHomeSuggestionTarget initWithTargetUUID:type:]
+ -[IRHomeSuggestionTarget isEqual:]
+ -[IRHomeSuggestionTarget setTargetUUID:]
+ -[IRHomeSuggestionTarget setType:]
+ -[IRHomeSuggestionTarget targetUUID]
+ -[IRHomeSuggestionTarget type]
+ -[IRSession _isEventValid:forSuggestionTarget:]
+ -[IRSession donateEvent:forSuggestionTarget:]
+ -[IRSession requestCurrentContextWithTargets:reply:]
+ -[IRSession requestCurrentContextWithTargets:reply:].cold.1
+ -[IRSession runWithConfiguration:].cold.2
+ GCC_except_table49
+ OBJC_IVAR_$_IRContext._homeSuggestions
+ OBJC_IVAR_$_IRContext._metadata
+ OBJC_IVAR_$_IRHomeSuggestion._accessoryServiceUUID
+ OBJC_IVAR_$_IRHomeSuggestion._homeUUID
+ OBJC_IVAR_$_IRHomeSuggestion._presentationMode
+ OBJC_IVAR_$_IRHomeSuggestion._score
+ OBJC_IVAR_$_IRHomeSuggestion._suggestionReason
+ OBJC_IVAR_$_IRHomeSuggestion._targetName
+ OBJC_IVAR_$_IRHomeSuggestion._targetUUID
+ OBJC_IVAR_$_IRHomeSuggestion._type
+ OBJC_IVAR_$_IRHomeSuggestionTarget._targetUUID
+ OBJC_IVAR_$_IRHomeSuggestionTarget._type
+ _IRBundleIdentifierAVKitRoutePickerViewService
+ _IRBundleIdentifierBlueAtlas
+ _IRBundleIdentifierControlCenter
+ _IRBundleIdentifierHome
+ _IRBundleIdentifierHomeIntegrationTests
+ _IRBundleIdentifierHomeKit
+ _IRBundleIdentifierHomeTestKitTests
+ _IRBundleIdentifierHomeUtil
+ _IRBundleIdentifierHomeWidgetInteractive
+ _IRBundleIdentifierHomeWidgetTV
+ _IRBundleIdentifierIntelligentRoutingClient
+ _IRBundleIdentifierIntelligentRoutingClientAppleTVControl
+ _IRBundleIdentifierIntelligentRoutingClientHome
+ _IRBundleIdentifierIntelligentRoutingClientMedia
+ _IRBundleIdentifierIntelligentRoutingHostTests
+ _IRBundleIdentifierIntelligentRoutingHostTestsAppleTVControl
+ _IRBundleIdentifierIntelligentRoutingHostTestsHome
+ _IRBundleIdentifierIntelligentRoutingHostTestsMedia
+ _IRBundleIdentifierMediaRemote
+ _IRBundleIdentifierMusic
+ _IRBundleIdentifierMusicUIService
+ _IRBundleIdentifierNanoHome
+ _IRBundleIdentifierNeighborhoodActivityConduitService
+ _IRBundleIdentifierRoverApp
+ _IRBundleIdentifierSiriAssistantService
+ _IRBundleIdentifierSpringboard
+ _IRBundleIdentifierTVRemote
+ _IRBundleIdentifierTVSystemUIService
+ _IRBundleIdentifierTelephonyUtilities
+ _IRContextMetadataIsMicroLocationMapValidKey
+ _IRContextMetadataIsMicroLocationPredictionValidKey
+ _IRContextMetadataIsPeripheralAvailableKey
+ _IRHomeSuggestionPresentationModeAuto
+ _IRHomeSuggestionPresentationModeExplicit
+ _IRHomeSuggestionPresentationModeImplicit
+ _IRHomeSuggestionPresentationModeUnknown
+ _IRHomeSuggestionReQueryNotification
+ _IRHomeSuggestionTypeToString
+ _OBJC_CLASS_$_IRHomeSuggestion
+ _OBJC_CLASS_$_IRHomeSuggestionTarget
+ _OBJC_METACLASS_$_IRHomeSuggestion
+ _OBJC_METACLASS_$_IRHomeSuggestionTarget
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ __17-[IRSession init]_block_invoke.15
+ __44-[IRSession requestCurrentContextWithReply:]_block_invoke.cold.1
+ __52-[IRSession requestCurrentContextWithTargets:reply:]_block_invoke.cold.1
+ __OBJC_$_CLASS_METHODS_IRHomeSuggestion
+ __OBJC_$_CLASS_METHODS_IRHomeSuggestionTarget
+ __OBJC_$_CLASS_PROP_LIST_IRHomeSuggestion
+ __OBJC_$_CLASS_PROP_LIST_IRHomeSuggestionTarget
+ __OBJC_$_INSTANCE_METHODS_IRHomeSuggestion
+ __OBJC_$_INSTANCE_METHODS_IRHomeSuggestionTarget
+ __OBJC_$_INSTANCE_VARIABLES_IRHomeSuggestion
+ __OBJC_$_INSTANCE_VARIABLES_IRHomeSuggestionTarget
+ __OBJC_$_PROP_LIST_IRHomeSuggestion
+ __OBJC_$_PROP_LIST_IRHomeSuggestionTarget
+ __OBJC_CLASS_PROTOCOLS_$_IRHomeSuggestion
+ __OBJC_CLASS_PROTOCOLS_$_IRHomeSuggestionTarget
+ __OBJC_CLASS_RO_$_IRHomeSuggestion
+ __OBJC_CLASS_RO_$_IRHomeSuggestionTarget
+ __OBJC_METACLASS_RO_$_IRHomeSuggestion
+ __OBJC_METACLASS_RO_$_IRHomeSuggestionTarget
+ ___42+[IRSession terminateLLMServiceWithReply:]_block_invoke
+ ___51+[IRSession classifyRoomName:accessoryNames:reply:]_block_invoke
+ ___52-[IRSession requestCurrentContextWithTargets:reply:]_block_invoke
+ ___block_descriptor_48_e8_32s40bs_e30_v24?0"NSString"8"NSError"16l
+ _objc_msgSend$_classifyRoomName:accessoryNames:reply:
+ _objc_msgSend$_donateEvent:forSuggestionTarget:
+ _objc_msgSend$_isEventValid:forSuggestionTarget:
+ _objc_msgSend$_requestCurrentContextWithTargets:reply:
+ _objc_msgSend$_terminateLLMServiceWithReply:
+ _objc_msgSend$accessoryServiceUUID
+ _objc_msgSend$array
+ _objc_msgSend$decodeDictionaryWithKeysOfClass:objectsOfClass:forKey:
+ _objc_msgSend$dictionary
+ _objc_msgSend$doubleValue
+ _objc_msgSend$homeSuggestions
+ _objc_msgSend$homeUUID
+ _objc_msgSend$initWithCandidateResults:isBannerClassificationUnavailable:bundleIdentifier:homeSuggestions:
+ _objc_msgSend$initWithCandidateResults:isBannerClassificationUnavailable:bundleIdentifier:homeSuggestions:metadata:
+ _objc_msgSend$initWithTargetUUID:type:
+ _objc_msgSend$initWithType:targetUUID:targetName:accessoryServiceUUID:homeUUID:score:suggestionReason:presentationMode:
+ _objc_msgSend$metadata
+ _objc_msgSend$numberWithDouble:
+ _objc_msgSend$numberWithUnsignedInteger:
+ _objc_msgSend$presentationMode
+ _objc_msgSend$score
+ _objc_msgSend$setAccessoryServiceUUID:
+ _objc_msgSend$setByAddingObject:
+ _objc_msgSend$setHomeUUID:
+ _objc_msgSend$setPresentationMode:
+ _objc_msgSend$setScore:
+ _objc_msgSend$setSuggestionReason:
+ _objc_msgSend$setTargetName:
+ _objc_msgSend$setTargetUUID:
+ _objc_msgSend$setType:
+ _objc_msgSend$suggestionReason
+ _objc_msgSend$targetName
+ _objc_msgSend$targetUUID
+ _objc_msgSend$type
- -[IRNode HKAccessoryUniqueIdentifier]
- -[IRNode HKRoomUniqueIdentifier]
- -[IRNode setHKAccessoryUniqueIdentifier:]
- -[IRNode setHKRoomUniqueIdentifier:]
- GCC_except_table41
- OBJC_IVAR_$_IRNode._HKAccessoryUniqueIdentifier
- OBJC_IVAR_$_IRNode._HKRoomUniqueIdentifier
- __17-[IRSession init]_block_invoke.12
- _objc_msgSend$HKAccessoryUniqueIdentifier
- _objc_msgSend$HKRoomUniqueIdentifier

```

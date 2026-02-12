## GameCenterFoundation

> `/System/Library/PrivateFrameworks/GameCenterFoundation.framework/Versions/A/GameCenterFoundation`

```diff

-820.1.14.0.0
-  __TEXT.__text: 0x17f288
+820.2.10.1.2
+  __TEXT.__text: 0x17f7e0
   __TEXT.__auth_stubs: 0x26b0
-  __TEXT.__objc_methlist: 0x1224c
-  __TEXT.__cstring: 0x1a093
-  __TEXT.__const: 0x63c8
-  __TEXT.__gcc_except_tab: 0x149c
-  __TEXT.__oslogstring: 0xd79b
+  __TEXT.__objc_methlist: 0x12314
+  __TEXT.__cstring: 0x1a2a3
+  __TEXT.__const: 0x6538
+  __TEXT.__gcc_except_tab: 0x14e8
+  __TEXT.__oslogstring: 0xd76b
   __TEXT.__ustring: 0x18
   __TEXT.__dlopen_cstrs: 0x58
-  __TEXT.__swift5_typeref: 0x1f20
+  __TEXT.__swift5_typeref: 0x1f72
   __TEXT.__swift5_capture: 0x8c0
-  __TEXT.__swift5_fieldmd: 0x16e8
-  __TEXT.__constg_swiftt: 0x1890
-  __TEXT.__swift5_reflstr: 0x10e3
+  __TEXT.__swift5_fieldmd: 0x171c
+  __TEXT.__constg_swiftt: 0x18b4
+  __TEXT.__swift5_reflstr: 0x1113
   __TEXT.__swift5_builtin: 0xf0
   __TEXT.__swift5_assocty: 0x258
   __TEXT.__swift5_protos: 0x28
-  __TEXT.__swift5_proto: 0x428
-  __TEXT.__swift5_types: 0x1ac
+  __TEXT.__swift5_proto: 0x43c
+  __TEXT.__swift5_types: 0x1b0
   __TEXT.__swift_as_entry: 0x190
   __TEXT.__swift_as_ret: 0x1dc
   __TEXT.__swift5_mpenum: 0x48
-  __TEXT.__unwind_info: 0x6588
-  __TEXT.__eh_frame: 0x55a8
-  __TEXT.__objc_classname: 0x1ebd
-  __TEXT.__objc_methname: 0x26e70
-  __TEXT.__objc_methtype: 0x63e8
-  __TEXT.__objc_stubs: 0x14c80
-  __DATA_CONST.__got: 0x1040
+  __TEXT.__unwind_info: 0x65b8
+  __TEXT.__eh_frame: 0x55b0
+  __TEXT.__objc_classname: 0x1ee2
+  __TEXT.__objc_methname: 0x271f2
+  __TEXT.__objc_methtype: 0x6436
+  __TEXT.__objc_stubs: 0x14d20
+  __DATA_CONST.__got: 0x1048
   __DATA_CONST.__const: 0x2a90
   __DATA_CONST.__objc_classlist: 0x818
   __DATA_CONST.__objc_catlist: 0x100
-  __DATA_CONST.__objc_protolist: 0x228
+  __DATA_CONST.__objc_protolist: 0x230
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x8468
+  __DATA_CONST.__objc_selrefs: 0x84d8
   __DATA_CONST.__objc_protorefs: 0x128
   __DATA_CONST.__objc_superrefs: 0x500
   __DATA_CONST.__objc_arraydata: 0x2a8
   __AUTH_CONST.__auth_got: 0x1368
   __AUTH_CONST.__auth_ptr: 0x648
-  __AUTH_CONST.__const: 0x9580
-  __AUTH_CONST.__cfstring: 0x115a0
-  __AUTH_CONST.__objc_const: 0x24a50
+  __AUTH_CONST.__const: 0x9680
+  __AUTH_CONST.__cfstring: 0x115e0
+  __AUTH_CONST.__objc_const: 0x24c40
   __AUTH_CONST.__objc_arrayobj: 0x150
   __AUTH_CONST.__objc_intobj: 0x2a0
   __AUTH_CONST.__objc_dictobj: 0x190
-  __AUTH.__objc_data: 0x2c58
+  __AUTH.__objc_data: 0x2ca8
   __AUTH.__data: 0x1158
-  __DATA.__objc_ivar: 0x1044
-  __DATA.__data: 0x3a20
-  __DATA.__bss: 0x81f0
+  __DATA.__objc_ivar: 0x1060
+  __DATA.__data: 0x3ae0
+  __DATA.__bss: 0x8470
   __DATA.__common: 0x20
-  __DATA_DIRTY.__objc_data: 0x2b78
+  __DATA_DIRTY.__objc_data: 0x2b28
   __DATA_DIRTY.__data: 0x518
-  __DATA_DIRTY.__bss: 0xb60
+  __DATA_DIRTY.__bss: 0xb50
   __DATA_DIRTY.__common: 0xb8
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/Combine.framework/Versions/A/Combine

   - /System/Library/PrivateFrameworks/AppleMediaServices.framework/Versions/A/AppleMediaServices
   - /System/Library/PrivateFrameworks/AtomicsInternal.framework/Versions/A/AtomicsInternal
   - /System/Library/PrivateFrameworks/AuthKit.framework/Versions/A/AuthKit
+  - /System/Library/PrivateFrameworks/BaseBoard.framework/Versions/A/BaseBoard
   - /System/Library/PrivateFrameworks/BoardServices.framework/Versions/A/BoardServices
   - /System/Library/PrivateFrameworks/CopresenceCore.framework/Versions/A/CopresenceCore
   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 110A3A51-0477-3F0C-B5D5-B8A9F6EB679E
-  Functions: 10914
-  Symbols:   17102
+  UUID: 3C5DF5FF-657C-37B2-838E-EB52E360703F
+  Functions: 10950
+  Symbols:   17156
   CStrings:  0
 
Symbols:
+ -[ACAccountStore(GameCenter) _gkRenewCredentialForUsername:replyQueue:completionHandler:]
+ -[GKAppMetadata initWithBundleID:adamID:platform:name:shortName:artwork:customIconArtwork:supportsGameCenter:supportsArcade:supportsGameController:isEligibleForGamesApp:supportedGameCenterFeatures:deviceFamilies:genreDisplayName:rawResponse:isVerifiedForAppleSiliconMac:runsOnIntel:isIOSBinaryMacOSCompatible:gameDisplayName:miniGamesDeepLink:isGameGenre:ageRating:gkGameGenres:sizeOnDeviceInBytes:]
+ -[GKAppMetadata isVerifiedForAppleSiliconMac]
+ -[GKAppMetadata runsOnIntel]
+ -[GKAppMetadata sizeOnDeviceInBytes]
+ -[GKCredentialRenewalInfo .cxx_destruct]
+ -[GKCredentialRenewalInfo attemptDate]
+ -[GKCredentialRenewalInfo error]
+ -[GKCredentialRenewalInfo initWithAttemptDate:error:]
+ -[GKCredentialRenewalInfo isExpiredWithTTL:]
+ -[GKInstallMetadata initWithBundleID:adamID:bundleShortVersion:name:shortName:estimatedInstallDate:supportsGameController:isArcade:platform:isHidden:metadataEligibility:applicationType:isBeta:sizeOnDeviceInBytes:persistentRecordID:]
+ -[GKInstallMetadata sizeOnDeviceInBytes]
+ -[GKLeaderboardInternal scoreFormat]
+ -[GKLeaderboardInternal scoreSingularSuffix]
+ -[GKLeaderboardInternal scoreSuffix]
+ -[GKLeaderboardInternal setScoreFormat:]
+ -[GKLeaderboardInternal setScoreSingularSuffix:]
+ -[GKLeaderboardInternal setScoreSuffix:]
+ -[GKMultiplayerGroupInternal games]
+ -[GKMultiplayerGroupInternal setGames:]
+ -[GKPlayerCredentialController activeRenewalGroup]
+ -[GKPlayerCredentialController lastRenewalAttemptInfo]
+ -[GKPlayerCredentialController setActiveRenewalGroup:]
+ -[GKPlayerCredentialController setLastRenewalAttemptInfo:]
+ OBJC_IVAR_$_GKAppMetadata._isVerifiedForAppleSiliconMac
+ OBJC_IVAR_$_GKAppMetadata._runsOnIntel
+ OBJC_IVAR_$_GKAppMetadata._sizeOnDeviceInBytes
+ OBJC_IVAR_$_GKCredentialRenewalInfo._attemptDate
+ OBJC_IVAR_$_GKCredentialRenewalInfo._error
+ OBJC_IVAR_$_GKInstallMetadata._sizeOnDeviceInBytes
+ OBJC_IVAR_$_GKLeaderboardInternal._scoreFormat
+ OBJC_IVAR_$_GKLeaderboardInternal._scoreSingularSuffix
+ OBJC_IVAR_$_GKLeaderboardInternal._scoreSuffix
+ OBJC_IVAR_$_GKMultiplayerGroupInternal._games
+ OBJC_IVAR_$_GKPlayerCredentialController._activeRenewalGroup
+ OBJC_IVAR_$_GKPlayerCredentialController._lastRenewalAttemptInfo
+ _OBJC_CLASS_$_BSAuditToken
+ _OBJC_CLASS_$_GKCredentialRenewalInfo
+ _OBJC_METACLASS_$_GKCredentialRenewalInfo
+ __36-[GKServiceProxy forwardInvocation:]_block_invoke.526
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke.537.cold.1
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke.538
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke.830
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.831
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.831.cold.1
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.831.cold.2
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.831.cold.3
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.831.cold.4
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.831.cold.5
+ __67-[GKServiceProxy replyToDuplicatesForRequest:withInvocation:queue:]_block_invoke.530
+ __81-[GKPlayerCredentialController renewCredentialForUsername:ttl:completionHandler:]_block_invoke_2.63
+ __89-[ACAccountStore(GameCenter) _gkRenewCredentialForUsername:replyQueue:completionHandler:]_block_invoke.120
+ __89-[ACAccountStore(GameCenter) _gkRenewCredentialForUsername:replyQueue:completionHandler:]_block_invoke.120.cold.1
+ __89-[ACAccountStore(GameCenter) _gkRenewCredentialForUsername:replyQueue:completionHandler:]_block_invoke.120.cold.2
+ __OBJC_$_INSTANCE_METHODS_GKCredentialRenewalInfo
+ __OBJC_$_INSTANCE_VARIABLES_GKCredentialRenewalInfo
+ __OBJC_$_PROP_LIST_GKCredentialRenewalInfo
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_PresentInGameBannerProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_PresentInGameBannerProtocol
+ __OBJC_$_PROTOCOL_REFS_PresentInGameBannerProtocol
+ __OBJC_CLASS_RO_$_GKCredentialRenewalInfo
+ __OBJC_LABEL_PROTOCOL_$_PresentInGameBannerProtocol
+ __OBJC_METACLASS_RO_$_GKCredentialRenewalInfo
+ __OBJC_PROTOCOL_$_PresentInGameBannerProtocol
+ ___81-[GKPlayerCredentialController renewCredentialForUsername:ttl:completionHandler:]_block_invoke_3
+ ___89-[ACAccountStore(GameCenter) _gkRenewCredentialForUsername:replyQueue:completionHandler:]_block_invoke
+ ___89-[ACAccountStore(GameCenter) _gkRenewCredentialForUsername:replyQueue:completionHandler:]_block_invoke_2
+ ___block_descriptor_48_e8_32bs40w_e5_v8?0l
+ ___block_descriptor_56_e8_32bs40bs48w_e17_v16?0"NSError"8l
+ ___block_descriptor_72_e8_32s40s48s56bs64w_e14_v16?0?<v?>8l
+ ___copy_helper_block_e8_32b40b48w
+ ___copy_helper_block_e8_32s40s48s56b64w
+ ___destroy_helper_block_e8_32s40s48s56s64w
+ __block_literal_global.200
+ __block_literal_global.284
+ __block_literal_global.292
+ __block_literal_global.312
+ _associated conformance 20GameCenterFoundation02InA10BannerDataV0E4TypeO34ChallengesScoreSubmittedCodingKeys33_D3335929E2949014425306FE59C27973LLOSHAASQ
+ _associated conformance 20GameCenterFoundation02InA10BannerDataV0E4TypeO34ChallengesScoreSubmittedCodingKeys33_D3335929E2949014425306FE59C27973LLOs0K3KeyAAs23CustomStringConvertible
+ _associated conformance 20GameCenterFoundation02InA10BannerDataV0E4TypeO34ChallengesScoreSubmittedCodingKeys33_D3335929E2949014425306FE59C27973LLOs0K3KeyAAs28CustomDebugStringConvertible
+ _objc_msgSend$_gkRenewCredentialForUsername:replyQueue:completionHandler:
+ _objc_msgSend$activeRenewalGroup
+ _objc_msgSend$attemptDate
+ _objc_msgSend$initWithAttemptDate:error:
+ _objc_msgSend$isExpiredWithTTL:
+ _objc_msgSend$lastRenewalAttemptInfo
+ _objc_msgSend$setActiveRenewalGroup:
+ _objc_msgSend$setLastRenewalAttemptInfo:
+ _symbolic SaySSG12challengeIDs_t
+ _symbolic _____ 20GameCenterFoundation02InA10BannerDataV0E4TypeO34ChallengesScoreSubmittedCodingKeys33_D3335929E2949014425306FE59C27973LLO
+ _symbolic _____y_____G s22KeyedDecodingContainerV 20GameCenterFoundation02InD10BannerDataV0H4TypeO34ChallengesScoreSubmittedCodingKeys33_D3335929E2949014425306FE59C27973LLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 20GameCenterFoundation02InD10BannerDataV0H4TypeO34ChallengesScoreSubmittedCodingKeys33_D3335929E2949014425306FE59C27973LLO
+ secureCodedPropertyKeys.onceToken.191
+ secureCodedPropertyKeys.onceToken.282
+ secureCodedPropertyKeys.onceToken.290
+ secureCodedPropertyKeys.onceToken.310
+ secureCodedPropertyKeys.sSecureCodedKeys.190
+ secureCodedPropertyKeys.sSecureCodedKeys.281
+ secureCodedPropertyKeys.sSecureCodedKeys.289
+ secureCodedPropertyKeys.sSecureCodedKeys.309
- +[GKGamePolicyApp secureCodedPropertyKeys]
- +[GKGamePolicyApp secureCodedPropertyKeys].cold.1
- -[ACAccountStore(GameCenter) _gkRenewCredentialForUsername:completionHandler:]
- -[GKAppMetadata initWithBundleID:adamID:platform:name:shortName:artwork:customIconArtwork:supportsGameCenter:supportsArcade:supportsGameController:isEligibleForGamesApp:supportedGameCenterFeatures:deviceFamilies:genreDisplayName:rawResponse:isIOSBinaryMacOSCompatible:gameDisplayName:miniGamesDeepLink:isGameGenre:ageRating:gkGameGenres:]
- -[GKGamePolicyApp .cxx_destruct]
- -[GKGamePolicyApp adamID]
- -[GKGamePolicyApp bundleID]
- -[GKGamePolicyApp initWithBundleID:adamID:isGame:]
- -[GKGamePolicyApp isGame]
- -[GKInstallMetadata initWithBundleID:adamID:bundleShortVersion:name:shortName:estimatedInstallDate:supportsGameController:isArcade:platform:isHidden:metadataEligibility:applicationType:isBeta:persistentRecordID:]
- -[GKPlayerCredentialController lastRenewalAttempt]
- -[GKPlayerCredentialController setLastRenewalAttempt:]
- OBJC_IVAR_$_GKDispatchGroup.result
- OBJC_IVAR_$_GKGamePolicyApp._adamID
- OBJC_IVAR_$_GKGamePolicyApp._bundleID
- OBJC_IVAR_$_GKGamePolicyApp._isGame
- OBJC_IVAR_$_GKPlayerCredentialController._lastRenewalAttempt
- _OBJC_CLASS_$_GKGamePolicyApp
- _OBJC_METACLASS_$_GKGamePolicyApp
- __36-[GKServiceProxy forwardInvocation:]_block_invoke.525
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke.536
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke.536.cold.1
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke.827
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.828
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.828.cold.1
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.828.cold.2
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.828.cold.3
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.828.cold.4
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.828.cold.5
- __67-[GKServiceProxy replyToDuplicatesForRequest:withInvocation:queue:]_block_invoke.529
- __78-[ACAccountStore(GameCenter) _gkRenewCredentialForUsername:completionHandler:]_block_invoke.120
- __78-[ACAccountStore(GameCenter) _gkRenewCredentialForUsername:completionHandler:]_block_invoke.120.cold.1
- __78-[ACAccountStore(GameCenter) _gkRenewCredentialForUsername:completionHandler:]_block_invoke.120.cold.2
- __OBJC_$_CLASS_METHODS_GKGamePolicyApp
- __OBJC_$_INSTANCE_METHODS_GKGamePolicyApp
- __OBJC_$_INSTANCE_VARIABLES_GKGamePolicyApp
- __OBJC_$_PROP_LIST_GKGamePolicyApp
- __OBJC_CLASS_RO_$_GKGamePolicyApp
- __OBJC_METACLASS_RO_$_GKGamePolicyApp
- ___42+[GKGamePolicyApp secureCodedPropertyKeys]_block_invoke
- ___78-[ACAccountStore(GameCenter) _gkRenewCredentialForUsername:completionHandler:]_block_invoke
- ___78-[ACAccountStore(GameCenter) _gkRenewCredentialForUsername:completionHandler:]_block_invoke_2
- __block_literal_global.172
- __block_literal_global.287
- _objc_msgSend$_gkRenewCredentialForUsername:completionHandler:
- _objc_msgSend$lastRenewalAttempt
- _objc_msgSend$setLastRenewalAttempt:
- secureCodedPropertyKeys.onceToken.170
- secureCodedPropertyKeys.onceToken.285
- secureCodedPropertyKeys.onceToken.295
- secureCodedPropertyKeys.sSecureCodedKeys.169
- secureCodedPropertyKeys.sSecureCodedKeys.284
- secureCodedPropertyKeys.sSecureCodedKeys.294

```

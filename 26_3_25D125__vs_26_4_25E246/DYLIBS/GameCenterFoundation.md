## GameCenterFoundation

> `/System/Library/PrivateFrameworks/GameCenterFoundation.framework/Versions/A/GameCenterFoundation`

```diff

-820.3.10.0.0
-  __TEXT.__text: 0x17fb40
-  __TEXT.__auth_stubs: 0x26c0
-  __TEXT.__objc_methlist: 0x12314
-  __TEXT.__cstring: 0x1a313
-  __TEXT.__const: 0x6538
-  __TEXT.__gcc_except_tab: 0x14e8
-  __TEXT.__oslogstring: 0xd7fb
+820.4.21.1.3
+  __TEXT.__text: 0x18daac
+  __TEXT.__auth_stubs: 0x2670
+  __TEXT.__objc_methlist: 0x123f4
+  __TEXT.__cstring: 0x18e40
+  __TEXT.__const: 0x65b8
+  __TEXT.__gcc_except_tab: 0x1448
+  __TEXT.__oslogstring: 0xd9db
   __TEXT.__ustring: 0x18
   __TEXT.__dlopen_cstrs: 0x58
-  __TEXT.__swift5_typeref: 0x1f72
+  __TEXT.__swift5_typeref: 0x1f7c
   __TEXT.__swift5_capture: 0x8c0
-  __TEXT.__swift5_fieldmd: 0x171c
-  __TEXT.__constg_swiftt: 0x18b4
-  __TEXT.__swift5_reflstr: 0x1113
+  __TEXT.__swift5_fieldmd: 0x1750
+  __TEXT.__constg_swiftt: 0x18d8
+  __TEXT.__swift5_reflstr: 0x1123
   __TEXT.__swift5_builtin: 0xf0
   __TEXT.__swift5_assocty: 0x258
   __TEXT.__swift5_protos: 0x28
-  __TEXT.__swift5_proto: 0x43c
-  __TEXT.__swift5_types: 0x1b0
+  __TEXT.__swift5_proto: 0x444
+  __TEXT.__swift5_types: 0x1b4
   __TEXT.__swift_as_entry: 0x190
   __TEXT.__swift_as_ret: 0x1dc
   __TEXT.__swift5_mpenum: 0x48
-  __TEXT.__unwind_info: 0x65b8
-  __TEXT.__eh_frame: 0x55b0
-  __TEXT.__objc_classname: 0x1ee2
-  __TEXT.__objc_methname: 0x271f2
-  __TEXT.__objc_methtype: 0x6436
-  __TEXT.__objc_stubs: 0x14d20
-  __DATA_CONST.__got: 0x1048
-  __DATA_CONST.__const: 0x2aa0
-  __DATA_CONST.__objc_classlist: 0x818
+  __TEXT.__unwind_info: 0x7308
+  __TEXT.__eh_frame: 0x5a88
+  __TEXT.__objc_classname: 0x259d
+  __TEXT.__objc_methname: 0x28755
+  __TEXT.__objc_methtype: 0x6b72
+  __TEXT.__objc_stubs: 0x15620
+  __DATA_CONST.__got: 0x1090
+  __DATA_CONST.__const: 0x2aa8
+  __DATA_CONST.__objc_classlist: 0x820
   __DATA_CONST.__objc_catlist: 0x100
   __DATA_CONST.__objc_protolist: 0x230
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x84d8
+  __DATA_CONST.__objc_selrefs: 0x8560
   __DATA_CONST.__objc_protorefs: 0x128
   __DATA_CONST.__objc_superrefs: 0x500
   __DATA_CONST.__objc_arraydata: 0x2a8
-  __AUTH_CONST.__auth_got: 0x1370
-  __AUTH_CONST.__auth_ptr: 0x648
-  __AUTH_CONST.__const: 0x9680
-  __AUTH_CONST.__cfstring: 0x11620
-  __AUTH_CONST.__objc_const: 0x24c40
+  __AUTH_CONST.__auth_got: 0x1348
+  __AUTH_CONST.__auth_ptr: 0x688
+  __AUTH_CONST.__const: 0x9708
+  __AUTH_CONST.__cfstring: 0x11740
+  __AUTH_CONST.__objc_const: 0x24e58
   __AUTH_CONST.__objc_arrayobj: 0x150
   __AUTH_CONST.__objc_intobj: 0x2a0
   __AUTH_CONST.__objc_dictobj: 0x190
-  __AUTH.__objc_data: 0x2ca8
-  __AUTH.__data: 0x1158
-  __DATA.__objc_ivar: 0x1060
-  __DATA.__data: 0x3af8
-  __DATA.__bss: 0x8470
+  __AUTH.__objc_data: 0x2c80
+  __AUTH.__data: 0x1128
+  __DATA.__objc_ivar: 0x1070
+  __DATA.__data: 0x3a68
+  __DATA.__bss: 0x84f0
   __DATA.__common: 0x20
-  __DATA_DIRTY.__objc_data: 0x2b28
-  __DATA_DIRTY.__data: 0x518
-  __DATA_DIRTY.__bss: 0xb50
+  __DATA_DIRTY.__objc_data: 0x2ba0
+  __DATA_DIRTY.__data: 0x5e8
+  __DATA_DIRTY.__bss: 0xbd0
   __DATA_DIRTY.__common: 0xb8
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/Combine.framework/Versions/A/Combine

   - /usr/lib/swift/libswiftCoreMIDI.dylib
   - /usr/lib/swift/libswiftCoreMedia.dylib
   - /usr/lib/swift/libswiftCoreMediaIO.dylib
-  - /usr/lib/swift/libswiftDarwin.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftIntents.dylib

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 89E92779-07BC-3437-BDBD-5884B019F0CF
-  Functions: 10955
-  Symbols:   17160
+  UUID: 7FDC2A85-ABBC-380F-B527-E1C4C70DDF6F
+  Functions: 11119
+  Symbols:   17576
   CStrings:  0
 
Symbols:
+ +[GKDaemonProxyTelemetry sendEvent:duration:]
+ -[ACAccountStore(GameCenter) _gkSaveCredential:completionHandler:].cold.4
+ -[GKDaemonProxy handleAMSRequest:selector:completion:delegateAction:]
+ -[GKDaemonProxy handleAMSRequest:selector:completion:delegateAction:].cold.1
+ -[GKDaemonProxy handleAMSRequest:selector:completion:delegateAction:].cold.2
+ -[GKDaemonProxy handleAMSRequest:selector:completion:delegateAction:].cold.3
+ -[GKDaemonProxy handleAMSRequest:selector:completion:delegateAction:].cold.4
+ -[GKDaemonProxy handleAuthenticationRequest:completion:]
+ -[GKDaemonProxy handleDialogRequest:completion:]
+ -[GKDaemonProxy handleEngagementRequest:completion:]
+ -[GKDispatchGroup .cxx_destruct]
+ -[GKInstallMetadata appStoreInstallDate]
+ -[GKInstallMetadata appStoreLastLaunchedDate]
+ -[GKInstallMetadata hasOptedOutOfKnowledgeGraph]
+ -[GKInstallMetadata initWithBundleID:adamID:bundleShortVersion:name:shortName:estimatedInstallDate:supportsGameController:isArcade:platform:isHidden:metadataEligibility:applicationType:isBeta:sizeOnDeviceInBytes:hasOptedOutOfKnowledgeGraph:appStoreInstallDate:appStoreLastLaunchedDate:persistentRecordID:]
+ -[GKPlayerCredential(Nullability) nullableDSID]
+ -[GKPlayerCredentialController accountManager]
+ -[GKPlayerCredentialController recoverDSIDForCredential:completionHandler:]
+ -[GKPlayerCredentialController recoverDSIDForCredential:completionHandler:].cold.1
+ -[GKPlayerCredentialController setAccountManager:]
+ GCC_except_table23
+ GCC_except_table257
+ GCC_except_table310
+ GCC_except_table37
+ OBJC_IVAR_$_GKInstallMetadata._appStoreInstallDate
+ OBJC_IVAR_$_GKInstallMetadata._appStoreLastLaunchedDate
+ OBJC_IVAR_$_GKInstallMetadata._hasOptedOutOfKnowledgeGraph
+ OBJC_IVAR_$_GKPlayerCredentialController._accountManager
+ _AnalyticsSendEventLazy
+ _OBJC_CLASS_$_AKAccountManager
+ _OBJC_CLASS_$_AMSAuthenticateRequest
+ _OBJC_CLASS_$_AMSAuthenticateResult
+ _OBJC_CLASS_$_AMSDialogRequest
+ _OBJC_CLASS_$_AMSDialogResult
+ _OBJC_CLASS_$_AMSEngagementRequest
+ _OBJC_CLASS_$_AMSEngagementResult
+ _OBJC_CLASS_$_GKDaemonProxyTelemetry
+ _OBJC_METACLASS_$_GKDaemonProxyTelemetry
+ _OUTLINED_FUNCTION_197
+ _OUTLINED_FUNCTION_198
+ _OUTLINED_FUNCTION_199
+ _OUTLINED_FUNCTION_200
+ _OUTLINED_FUNCTION_201
+ _OUTLINED_FUNCTION_202
+ _OUTLINED_FUNCTION_203
+ _OUTLINED_FUNCTION_204
+ _OUTLINED_FUNCTION_205
+ _OUTLINED_FUNCTION_206
+ _OUTLINED_FUNCTION_207
+ _OUTLINED_FUNCTION_208
+ _OUTLINED_FUNCTION_209
+ _OUTLINED_FUNCTION_210
+ _OUTLINED_FUNCTION_211
+ _OUTLINED_FUNCTION_212
+ _OUTLINED_FUNCTION_213
+ _OUTLINED_FUNCTION_214
+ _OUTLINED_FUNCTION_215
+ _OUTLINED_FUNCTION_216
+ _OUTLINED_FUNCTION_217
+ _OUTLINED_FUNCTION_218
+ _OUTLINED_FUNCTION_219
+ _OUTLINED_FUNCTION_220
+ _OUTLINED_FUNCTION_221
+ _OUTLINED_FUNCTION_222
+ _OUTLINED_FUNCTION_223
+ _OUTLINED_FUNCTION_224
+ _OUTLINED_FUNCTION_225
+ _OUTLINED_FUNCTION_226
+ _OUTLINED_FUNCTION_227
+ _OUTLINED_FUNCTION_228
+ _OUTLINED_FUNCTION_229
+ _OUTLINED_FUNCTION_230
+ _OUTLINED_FUNCTION_231
+ _OUTLINED_FUNCTION_232
+ _OUTLINED_FUNCTION_233
+ _OUTLINED_FUNCTION_234
+ _OUTLINED_FUNCTION_235
+ _OUTLINED_FUNCTION_236
+ _OUTLINED_FUNCTION_237
+ _OUTLINED_FUNCTION_238
+ _OUTLINED_FUNCTION_239
+ _OUTLINED_FUNCTION_240
+ _OUTLINED_FUNCTION_241
+ _OUTLINED_FUNCTION_242
+ _OUTLINED_FUNCTION_243
+ _OUTLINED_FUNCTION_244
+ _OUTLINED_FUNCTION_245
+ _OUTLINED_FUNCTION_246
+ _OUTLINED_FUNCTION_247
+ _OUTLINED_FUNCTION_248
+ _OUTLINED_FUNCTION_249
+ _OUTLINED_FUNCTION_250
+ _OUTLINED_FUNCTION_251
+ _OUTLINED_FUNCTION_252
+ _OUTLINED_FUNCTION_253
+ _OUTLINED_FUNCTION_254
+ _OUTLINED_FUNCTION_255
+ _OUTLINED_FUNCTION_256
+ _OUTLINED_FUNCTION_257
+ _OUTLINED_FUNCTION_258
+ _OUTLINED_FUNCTION_259
+ _OUTLINED_FUNCTION_260
+ _OUTLINED_FUNCTION_261
+ _OUTLINED_FUNCTION_262
+ _OUTLINED_FUNCTION_263
+ _OUTLINED_FUNCTION_264
+ _OUTLINED_FUNCTION_265
+ __27-[GKDispatchGroup perform:]_block_invoke.9
+ __27-[GKDispatchGroup perform:]_block_invoke.9.cold.1
+ __36-[GKServiceProxy forwardInvocation:]_block_invoke.550
+ __39-[GKDispatchGroup notifyOnQueue:block:]_block_invoke.14
+ __39-[GKDispatchGroup notifyOnQueue:block:]_block_invoke.14.cold.1
+ __39-[GKDispatchGroup notifyOnQueue:block:]_block_invoke.17
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke.560
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke.560.cold.1
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke.561
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke.855
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.856
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.856.cold.1
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.856.cold.2
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.856.cold.3
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.856.cold.4
+ __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.856.cold.5
+ __51-[GKPlayerCredentialController _transact:complete:]_block_invoke.44
+ __67-[GKServiceProxy replyToDuplicatesForRequest:withInvocation:queue:]_block_invoke.553
+ __71-[GKPlayerCredentialController setPrimaryCredential:completionHandler:]_block_invoke.52
+ __71-[GKPlayerCredentialController setPrimaryCredential:completionHandler:]_block_invoke.54
+ __71-[GKPlayerCredentialController setPrimaryCredential:completionHandler:]_block_invoke_2.53
+ __75-[GKPlayerCredentialController recoverDSIDForCredential:completionHandler:]_block_invoke.72
+ __75-[GKPlayerCredentialController recoverDSIDForCredential:completionHandler:]_block_invoke.cold.1
+ __75-[GKPlayerCredentialController recoverDSIDForCredential:completionHandler:]_block_invoke.cold.2
+ __75-[GKPlayerCredentialController recoverDSIDForCredential:completionHandler:]_block_invoke.cold.3
+ __81-[GKPlayerCredentialController renewCredentialForUsername:ttl:completionHandler:]_block_invoke_2.64
+ __83-[GKPlayerCredentialController replaceCredential:withCredential:completionHandler:]_block_invoke.61
+ __OBJC_$_CLASS_METHODS_GKDaemonProxyTelemetry
+ __OBJC_$_INSTANCE_METHODS_GKPlayerCredential(GKNillableShims|Nullability)
+ __OBJC_CLASS_RO_$_GKDaemonProxyTelemetry
+ __OBJC_METACLASS_RO_$_GKDaemonProxyTelemetry
+ ___45+[GKDaemonProxyTelemetry sendEvent:duration:]_block_invoke
+ ___48-[GKDaemonProxy handleDialogRequest:completion:]_block_invoke
+ ___52-[GKDaemonProxy handleEngagementRequest:completion:]_block_invoke
+ ___56-[GKDaemonProxy handleAuthenticationRequest:completion:]_block_invoke
+ ___75-[GKPlayerCredentialController recoverDSIDForCredential:completionHandler:]_block_invoke
+ ___block_descriptor_40_e8_32s_e63_v24?0"<GKDaemonProxyDataUpdateDelegate>"8?<v?"NSError">16l
+ ___block_descriptor_48_e8_32bs40bs_e5_v8?0l
+ ___block_descriptor_48_e8_32s40s_e19_"NSDictionary"8?0l
+ ___block_descriptor_52_e8_32s_e5_v8?0l
+ ___block_descriptor_56_e8_32s40r_e5_v8?0l
+ ___block_descriptor_61_e8_32s40bs_e5_v8?0l
+ ___block_descriptor_64_e8_32s40s48s56s_e43_v24?0"ACAccountStore"8?<v?"NSError">16l
+ __block_literal_global.210
+ __block_literal_global.239
+ __block_literal_global.26
+ __block_literal_global.287
+ _objc_msgSend$DSIDForAccount:
+ _objc_msgSend$__swift_objectForKeyedSubscript:
+ _objc_msgSend$__swift_setObject:forKeyedSubscript:
+ _objc_msgSend$_gkHasValidServerURLRequest
+ _objc_msgSend$_gkImageURLForSize:scale:
+ _objc_msgSend$accountManager
+ _objc_msgSend$accountType
+ _objc_msgSend$accountsWithAccountTypeIdentifier:
+ _objc_msgSend$addSuccessBlock:
+ _objc_msgSend$authKitAccountWithAltDSID:error:
+ _objc_msgSend$bundleURL
+ _objc_msgSend$compositeNameForFirstName:lastName:
+ _objc_msgSend$currentHost
+ _objc_msgSend$defaultTextModerator
+ _objc_msgSend$dictionaryForKey:
+ _objc_msgSend$elementType
+ _objc_msgSend$environmentForString:
+ _objc_msgSend$explanation
+ _objc_msgSend$fetchAppIconURLForBundleID:completionHandler:
+ _objc_msgSend$fetchImageForURL:gameKitDirectoryURLHint:completionHandler:
+ _objc_msgSend$fetchMetadataForGameKitDirectoryURL:completionHandler:
+ _objc_msgSend$forLocale:
+ _objc_msgSend$gameKitDirectoryServicePrivate
+ _objc_msgSend$gkSaveAccount:verify:withCompletion:
+ _objc_msgSend$handleAMSRequest:selector:completion:delegateAction:
+ _objc_msgSend$handleAuthenticationRequest:completion:
+ _objc_msgSend$handleDialogRequest:completion:
+ _objc_msgSend$handleEngagementRequest:completion:
+ _objc_msgSend$icons
+ _objc_msgSend$initWithBool:
+ _objc_msgSend$initWithDomain:code:userInfo:
+ _objc_msgSend$initWithDouble:
+ _objc_msgSend$initWithInteger:
+ _objc_msgSend$initWithLongLong:
+ _objc_msgSend$initWithTask:metrics:
+ _objc_msgSend$initWithUnit:
+ _objc_msgSend$initWithUnsignedInt:
+ _objc_msgSend$initialLimit
+ _objc_msgSend$inviteeCount
+ _objc_msgSend$isValid
+ _objc_msgSend$listGameKitDirectoriesForBundleID:completionHandler:
+ _objc_msgSend$loadURLEventPromiseWithContext:
+ _objc_msgSend$localeAgnosticTextModerator
+ _objc_msgSend$localizedName
+ _objc_msgSend$mainQueue
+ _objc_msgSend$minTimeBetweenAppearances
+ _objc_msgSend$monitorStatsUpdated:
+ _objc_msgSend$originalRequest
+ _objc_msgSend$recordLoadUrlMetrics:
+ _objc_msgSend$recordMultiplayerActivityMetrics:
+ _objc_msgSend$resetPeriod
+ _objc_msgSend$retryLimitHit
+ _objc_msgSend$revokePseudonym:completionHandler:
+ _objc_msgSend$scheduledTimerWithTimeInterval:repeats:block:
+ _objc_msgSend$sendEvent:duration:
+ _objc_msgSend$sendGroupActivityInviteTo:participantID:pushToken:
+ _objc_msgSend$sendPingTo:sequence:
+ _objc_msgSend$sendPongTo:sequence:
+ _objc_msgSend$setAppleIDWithDSID:inUse:forService:
+ _objc_msgSend$setForCurrentProcessAllowingPDF:
+ _objc_msgSend$setGkIsSynchronous:
+ _objc_msgSend$setLanguage:
+ _objc_msgSend$setString:
+ _objc_msgSend$sharedInstance
+ _objc_msgSend$sharedSession
+ _objc_msgSend$shortDebugName
+ _objc_msgSend$showSharePlayMatchDeclinedToJoinAlertWithReason:
+ _objc_msgSend$synchronousRemoteObjectProxyWithErrorHandler:
+ _objc_msgSend$threadDictionary
+ _objc_msgSend$totalPlayerCount
+ _objc_msgSend$transportDidUpdateWithInfo:
+ _objc_msgSend$underlyingDictionary
+ _swift_unknownObjectRelease_n
+ _symbolic _____ 20GameCenterFoundation23GKDaemonProxySignposterC7RPCData33_FDBD14FCC60716D0D1151526AC440726LLV
+ _symbolic _____ 2os23OSSignpostIntervalStateC
+ _symbolic _____Sg_ABt 10Foundation4DateV
+ _symbolic _____Sg_ABt 10Foundation6LocaleV
+ _symbolic _____ySo8NSObjectC_____G s17_NativeDictionaryV 20GameCenterFoundation23GKDaemonProxySignposterC7RPCData33_FDBD14FCC60716D0D1151526AC440726LLV
+ _type_layout_string 20GameCenterFoundation23GKDaemonProxySignposterC7RPCData33_FDBD14FCC60716D0D1151526AC440726LLV
+ block_copy_helper.106
+ block_copy_helper.178
+ block_copy_helper.201
+ block_copy_helper.75
+ block_copy_helper.89
+ block_descriptor.108
+ block_descriptor.180
+ block_descriptor.203
+ block_descriptor.77
+ block_descriptor.91
+ block_destroy_helper.107
+ block_destroy_helper.179
+ block_destroy_helper.202
+ block_destroy_helper.76
+ block_destroy_helper.90
+ objectdestroy.142Tm
+ objectdestroy.15Tm
+ objectdestroy.50Tm
+ objectdestroy.83Tm
+ objectdestroy.88Tm
+ secureCodedPropertyKeys.onceToken.285
+ secureCodedPropertyKeys.sSecureCodedKeys.284
- -[GKDispatchGroup dealloc]
- -[GKInstallMetadata initWithBundleID:adamID:bundleShortVersion:name:shortName:estimatedInstallDate:supportsGameController:isArcade:platform:isHidden:metadataEligibility:applicationType:isBeta:sizeOnDeviceInBytes:persistentRecordID:]
- GCC_except_table25
- GCC_except_table250
- GCC_except_table299
- __27-[GKDispatchGroup perform:]_block_invoke.11.cold.1
- __27-[GKDispatchGroup perform:]_block_invoke.13
- __36-[GKServiceProxy forwardInvocation:]_block_invoke.526
- __39-[GKDispatchGroup notifyOnQueue:block:]_block_invoke.16
- __39-[GKDispatchGroup notifyOnQueue:block:]_block_invoke.16.cold.1
- __39-[GKDispatchGroup notifyOnQueue:block:]_block_invoke.19
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke.537
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke.537.cold.1
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke.538
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke.830
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.831
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.831.cold.1
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.831.cold.2
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.831.cold.3
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.831.cold.4
- __47-[GKServiceProxy buildServiceLookupIfNecessary]_block_invoke_2.831.cold.5
- __51-[GKPlayerCredentialController _transact:complete:]_block_invoke.43
- __67-[GKServiceProxy replyToDuplicatesForRequest:withInvocation:queue:]_block_invoke.530
- __71-[GKPlayerCredentialController setPrimaryCredential:completionHandler:]_block_invoke.51
- __71-[GKPlayerCredentialController setPrimaryCredential:completionHandler:]_block_invoke.53
- __71-[GKPlayerCredentialController setPrimaryCredential:completionHandler:]_block_invoke_2.52
- __81-[GKPlayerCredentialController renewCredentialForUsername:ttl:completionHandler:]_block_invoke_2.63
- __83-[GKPlayerCredentialController replaceCredential:withCredential:completionHandler:]_block_invoke.60
- __OBJC_$_INSTANCE_METHODS_GKPlayerCredential(GKNillableShims)
- ___23-[GKDispatchGroup wait]_block_invoke
- ___block_descriptor_48_e8_32b40b_e5_v8?0l
- ___block_descriptor_52_e8_32o_e5_v8?0l
- ___block_descriptor_56_e8_32o40o48b_e14_v16?0?<v?>8l
- ___block_descriptor_56_e8_32o40o48b_e5_v8?0l
- ___block_descriptor_56_e8_32o40r_e5_v8?0l
- ___block_descriptor_61_e8_32o40b_e5_v8?0l
- ___block_descriptor_64_e8_32o40o48o56b_e5_v8?0l
- ___copy_helper_block_e8_32o40o48b
- ___copy_helper_block_e8_32o40o48o56b
- ___copy_helper_block_e8_32o40r
- ___destroy_helper_block_e8_32b40b
- ___destroy_helper_block_e8_32o40o48b
- ___destroy_helper_block_e8_32o40o48o56b
- ___destroy_helper_block_e8_32o40r
- __block_literal_global.200
- __block_literal_global.220
- __block_literal_global.25
- __block_literal_global.284
- _objc_retainAutoreleaseReturnValue
- _symbolic _____ySo8NSObjectC_____G s17_NativeDictionaryV 2os23OSSignpostIntervalStateC
- _symbolic _____ySo8NSObjectC_____G s18_DictionaryStorageC 2os23OSSignpostIntervalStateC
- block_copy_helper.104
- block_copy_helper.189
- block_copy_helper.212
- block_copy_helper.73
- block_copy_helper.87
- block_descriptor.106
- block_descriptor.191
- block_descriptor.214
- block_descriptor.75
- block_descriptor.89
- block_destroy_helper.105
- block_destroy_helper.190
- block_destroy_helper.213
- block_destroy_helper.74
- block_destroy_helper.88
- objectdestroy.14Tm
- objectdestroy.164Tm
- objectdestroy.49Tm
- objectdestroy.94Tm
- objectdestroy.99Tm
- secureCodedPropertyKeys.onceToken.282
- secureCodedPropertyKeys.sSecureCodedKeys.281

```

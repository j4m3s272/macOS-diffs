## ShazamCore

> `/System/Library/PrivateFrameworks/ShazamCore.framework/Versions/A/ShazamCore`

```diff

-426.1.3.0.0
-  __TEXT.__text: 0xdc78
-  __TEXT.__auth_stubs: 0x660
-  __TEXT.__objc_methlist: 0x1090
-  __TEXT.__const: 0xf0
-  __TEXT.__cstring: 0xdbc
-  __TEXT.__oslogstring: 0x577
-  __TEXT.__gcc_except_tab: 0x108
-  __TEXT.__swift5_typeref: 0x60
+426.4.38.0.0
+  __TEXT.__text: 0x186b0
+  __TEXT.__auth_stubs: 0xb90
+  __TEXT.__objc_methlist: 0x136c
+  __TEXT.__const: 0x1454
+  __TEXT.__gcc_except_tab: 0x1ac
+  __TEXT.__oslogstring: 0xaa3
+  __TEXT.__cstring: 0x1102
+  __TEXT.__swift5_typeref: 0x3b2
   __TEXT.__swift5_capture: 0x5c
   __TEXT.__swift_as_entry: 0x14
   __TEXT.__swift_as_ret: 0x14
-  __TEXT.__unwind_info: 0x4a8
-  __TEXT.__eh_frame: 0x280
-  __TEXT.__objc_classname: 0x235
-  __TEXT.__objc_methname: 0x2df8
-  __TEXT.__objc_methtype: 0x59e
-  __TEXT.__objc_stubs: 0x1e40
-  __DATA_CONST.__got: 0x1e0
-  __DATA_CONST.__const: 0x208
-  __DATA_CONST.__objc_classlist: 0xe8
+  __TEXT.__swift5_fieldmd: 0x334
+  __TEXT.__constg_swiftt: 0x310
+  __TEXT.__swift5_reflstr: 0xa8
+  __TEXT.__swift5_builtin: 0x14
+  __TEXT.__swift5_mpenum: 0x8
+  __TEXT.__swift5_protos: 0x4
+  __TEXT.__swift5_proto: 0x128
+  __TEXT.__swift5_types: 0x54
+  __TEXT.__unwind_info: 0x8b0
+  __TEXT.__eh_frame: 0x688
+  __TEXT.__objc_classname: 0x34e
+  __TEXT.__objc_methname: 0x32ff
+  __TEXT.__objc_methtype: 0x75c
+  __TEXT.__objc_stubs: 0x24e0
+  __DATA_CONST.__got: 0x2e8
+  __DATA_CONST.__const: 0x230
+  __DATA_CONST.__objc_classlist: 0x128
   __DATA_CONST.__objc_catlist: 0x10
-  __DATA_CONST.__objc_protolist: 0x18
+  __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xb40
-  __DATA_CONST.__objc_superrefs: 0xa8
-  __AUTH_CONST.__auth_got: 0x340
-  __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x5d8
-  __AUTH_CONST.__cfstring: 0x10e0
-  __AUTH_CONST.__objc_const: 0x21b8
-  __AUTH.__objc_data: 0x750
+  __DATA_CONST.__objc_selrefs: 0xd00
+  __DATA_CONST.__objc_superrefs: 0xe0
+  __AUTH_CONST.__auth_got: 0x5d8
+  __AUTH_CONST.__auth_ptr: 0x178
+  __AUTH_CONST.__const: 0x1178
+  __AUTH_CONST.__cfstring: 0x12a0
+  __AUTH_CONST.__objc_const: 0x2930
+  __AUTH.__objc_data: 0x9d0
   __AUTH.__data: 0x28
-  __DATA.__objc_ivar: 0xf4
-  __DATA.__data: 0x140
+  __DATA.__objc_ivar: 0x10c
+  __DATA.__data: 0x550
+  __DATA.__bss: 0x2500
+  __DATA.__common: 0x18
   __DATA_DIRTY.__objc_data: 0x1e0
   __DATA_DIRTY.__bss: 0x30
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/Frameworks/UniformTypeIdentifiers.framework/Versions/A/UniformTypeIdentifiers
   - /System/Library/PrivateFrameworks/AppleMediaServices.framework/Versions/A/AppleMediaServices
   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
+  - /System/Library/PrivateFrameworks/FeatureFlags.framework/Versions/A/FeatureFlags
   - /System/Library/PrivateFrameworks/TCC.framework/Versions/A/TCC
   - /usr/lib/libAppleArchive.dylib
   - /usr/lib/libSystem.B.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 907C92BD-AA31-3A1C-AC9D-2DB248FB0FA6
-  Functions: 402
-  Symbols:   1134
+  UUID: 06D8A120-DE6A-3D65-BFD1-32B79EAFA3B1
+  Functions: 775
+  Symbols:   1490
   CStrings:  0
 
Symbols:
+ +[SHEntitlements disableShazamLibraryCloudKitAccess]
+ +[SHNetworkDownloadUtilities cachedFileURLWithFilename:type:]
+ +[SHNetworkDownloadUtilities downloadDirectory]
+ +[SHNetworkDownloadUtilities renameDownloadedFile:withFilename:usingType:error:]
+ -[SHAMSEndpointRequester .cxx_destruct]
+ -[SHAMSEndpointRequester buildEncoderForSession:clientType:clientIdentifier:]
+ -[SHAMSEndpointRequester clientIdentifier]
+ -[SHAMSEndpointRequester clientType]
+ -[SHAMSEndpointRequester encoder]
+ -[SHAMSEndpointRequester handleResultData:forResponse:callback:error:]
+ -[SHAMSEndpointRequester initWithClientIdentifier:clientType:]
+ -[SHAMSEndpointRequester invalidate]
+ -[SHAMSEndpointRequester isTokenFailureError:]
+ -[SHAMSEndpointRequester performDownloadRequest:filename:fileType:reply:]
+ -[SHAMSEndpointRequester performRequest:withReply:]
+ -[SHAMSEndpointRequester sessionConfiguration]
+ -[SHAMSEndpointRequester session]
+ -[SHAMSEndpointRequester setClientIdentifier:]
+ -[SHAMSEndpointRequester setClientType:]
+ -[SHAMSEndpointRequester setSession:]
+ -[SHAMSPaginatedEndpointRequester .cxx_destruct]
+ -[SHAMSPaginatedEndpointRequester endpointRequester]
+ -[SHAMSPaginatedEndpointRequester initWithClientIdentifier:clientType:]
+ -[SHAMSPaginatedEndpointRequester invalidate]
+ -[SHAMSPaginatedEndpointRequester performRequests:completionHandler:]
+ -[SHAMSPaginatedEndpointRequester setEndpointRequester:]
+ -[SHAnnouncementsBagConfiguration .cxx_destruct]
+ -[SHAnnouncementsBagConfiguration configuration]
+ -[SHAnnouncementsBagConfiguration initWithConfiguration:languageCode:]
+ -[SHAnnouncementsBagConfiguration languageCode]
+ -[SHAnnouncementsBagConfiguration trackPageEndpoint]
+ -[SHAnnouncementsRequester .cxx_destruct]
+ -[SHAnnouncementsRequester endpointURLWithHost:path:languageCode:storefront:]
+ -[SHAnnouncementsRequester initWithRemoteConfiguration:]
+ -[SHAnnouncementsRequester initWithRemoteConfiguration:storefrontProvider:]
+ -[SHAnnouncementsRequester remoteConfiguration]
+ -[SHAnnouncementsRequester setStorefrontProvider:]
+ -[SHAnnouncementsRequester storefrontProvider]
+ -[SHAnnouncementsRequester trackPageEndpointWithCompletion:]
+ -[SHCampaignTokens campaignGroup]
+ -[SHCampaignTokens initWithConfiguration:defaultConfigurationValues:]
+ -[SHCampaignTokens providerToken]
+ -[SHMusicalFeaturesBagConfiguration setAmsPromise:]
+ -[SHMusicalFeaturesBagConfiguration setConfiguration:]
+ -[SHNetworkDownloadResponse .cxx_destruct]
+ -[SHNetworkDownloadResponse downloadedFileLocation]
+ -[SHNetworkDownloadResponse error]
+ -[SHNetworkDownloadResponse initWithDownloadedFileLocation:urlResponse:error:]
+ -[SHNetworkDownloadResponse urlResponse]
+ -[SHNetworkResponse .cxx_destruct]
+ -[SHNetworkResponse data]
+ -[SHNetworkResponse error]
+ -[SHNetworkResponse initWithData:urlResponse:error:]
+ -[SHNetworkResponse urlResponse]
+ -[SHOffers campaignPreviewUpsellActionText]
+ -[SHOffers campaignPreviewUpsellSubtitle]
+ -[SHOffers campaignPreviewUpsellTitle]
+ -[SHOffers defaultPreviewUpsellActionText]
+ -[SHOffers defaultPreviewUpsellSubtitle]
+ -[SHOffers defaultPreviewUpsellTitle]
+ -[SHOffers previewUpsellActionForOfferNamed:bundleID:]
+ -[SHOffers previewUpsellSubtitleForOfferNamed:bundleID:]
+ -[SHOffers previewUpsellTitleForOfferNamed:bundleID:]
+ -[SHRematchBagConfiguration .cxx_destruct]
+ -[SHRematchBagConfiguration amsPromise]
+ -[SHRematchBagConfiguration configuration]
+ -[SHRematchBagConfiguration initWithConfiguration:]
+ -[SHRematchBagConfiguration initWithPromise:]
+ -[SHRematchBagConfiguration isEnabledForClientIdentifier:]
+ -[SHRematchBagConfiguration setAmsPromise:]
+ -[SHRematchBagConfiguration setConfiguration:]
+ -[SHRemoteConfiguration announcementsBagConfigurationWithCompletion:]
+ -[SHRemoteConfiguration cachedDictionaryForKey:]
+ -[SHRemoteConfiguration cachedMusicalFeaturesBagConfiguration]
+ -[SHRemoteConfiguration cachedRematchBagConfiguration]
+ -[SHRemoteConfiguration rematchBagConfigurationWithCompletion:]
+ -[SHRemoteConfiguration rematchBagConfigurationWithPromise]
+ GCC_except_table4
+ GCC_except_table9
+ OBJC_IVAR_$_SHAMSEndpointRequester._clientIdentifier
+ OBJC_IVAR_$_SHAMSEndpointRequester._clientType
+ OBJC_IVAR_$_SHAMSEndpointRequester._encoder
+ OBJC_IVAR_$_SHAMSEndpointRequester._session
+ OBJC_IVAR_$_SHAMSPaginatedEndpointRequester._endpointRequester
+ OBJC_IVAR_$_SHAnnouncementsBagConfiguration._configuration
+ OBJC_IVAR_$_SHAnnouncementsBagConfiguration._languageCode
+ OBJC_IVAR_$_SHAnnouncementsRequester._remoteConfiguration
+ OBJC_IVAR_$_SHAnnouncementsRequester._storefrontProvider
+ OBJC_IVAR_$_SHCampaignTokens._campaignGroup
+ OBJC_IVAR_$_SHCampaignTokens._providerToken
+ OBJC_IVAR_$_SHNetworkDownloadResponse._downloadedFileLocation
+ OBJC_IVAR_$_SHNetworkDownloadResponse._error
+ OBJC_IVAR_$_SHNetworkDownloadResponse._urlResponse
+ OBJC_IVAR_$_SHNetworkResponse._data
+ OBJC_IVAR_$_SHNetworkResponse._error
+ OBJC_IVAR_$_SHNetworkResponse._urlResponse
+ OBJC_IVAR_$_SHRematchBagConfiguration._amsPromise
+ OBJC_IVAR_$_SHRematchBagConfiguration._configuration
+ _AMSErrorDomain
+ _NSSearchPathForDirectoriesInDomains
+ _NSTemporaryDirectory
+ _OBJC_CLASS_$_AMSMediaProtocolHandler
+ _OBJC_CLASS_$_AMSMediaRequestEncoder
+ _OBJC_CLASS_$_AMSMediaTokenService
+ _OBJC_CLASS_$_AMSURLSession
+ _OBJC_CLASS_$_NSMutableArray
+ _OBJC_CLASS_$_NSNull
+ _OBJC_CLASS_$_NSProcessInfo
+ _OBJC_CLASS_$_NSURLSessionConfiguration
+ _OBJC_CLASS_$_SHAMSEndpointRequester
+ _OBJC_CLASS_$_SHAMSPaginatedEndpointRequester
+ _OBJC_CLASS_$_SHAnnouncementsBagConfiguration
+ _OBJC_CLASS_$_SHAnnouncementsRequester
+ _OBJC_CLASS_$_SHNetworkDownloadResponse
+ _OBJC_CLASS_$_SHNetworkDownloadUtilities
+ _OBJC_CLASS_$_SHNetworkResponse
+ _OBJC_CLASS_$_SHRematchBagConfiguration
+ _OBJC_METACLASS_$_SHAMSEndpointRequester
+ _OBJC_METACLASS_$_SHAMSPaginatedEndpointRequester
+ _OBJC_METACLASS_$_SHAnnouncementsBagConfiguration
+ _OBJC_METACLASS_$_SHAnnouncementsRequester
+ _OBJC_METACLASS_$_SHNetworkDownloadResponse
+ _OBJC_METACLASS_$_SHNetworkDownloadUtilities
+ _OBJC_METACLASS_$_SHNetworkResponse
+ _OBJC_METACLASS_$_SHRematchBagConfiguration
+ _SHAnalyticsPayloadTypeKey
+ _TCCAccessSetForBundleId
+ __45-[SHRematchBagConfiguration initWithPromise:]_block_invoke.2
+ __51-[SHAMSEndpointRequester performRequest:withReply:]_block_invoke.5
+ __53-[SHMusicalFeaturesBagConfiguration initWithPromise:]_block_invoke.11
+ __53-[SHRemoteConfiguration campaignTokenWithCompletion:]_block_invoke.65
+ __69-[SHAMSPaginatedEndpointRequester performRequests:completionHandler:]_block_invoke.7
+ __69-[SHRemoteConfiguration announcementsBagConfigurationWithCompletion:]_block_invoke.82
+ __73-[SHAMSEndpointRequester performDownloadRequest:filename:fileType:reply:]_block_invoke.11
+ __OBJC_$_CLASS_METHODS_SHEntitlements
+ __OBJC_$_CLASS_METHODS_SHNetworkDownloadUtilities
+ __OBJC_$_INSTANCE_METHODS_SHAMSEndpointRequester
+ __OBJC_$_INSTANCE_METHODS_SHAMSPaginatedEndpointRequester
+ __OBJC_$_INSTANCE_METHODS_SHAnnouncementsBagConfiguration
+ __OBJC_$_INSTANCE_METHODS_SHAnnouncementsRequester
+ __OBJC_$_INSTANCE_METHODS_SHNetworkDownloadResponse
+ __OBJC_$_INSTANCE_METHODS_SHNetworkResponse
+ __OBJC_$_INSTANCE_METHODS_SHRematchBagConfiguration
+ __OBJC_$_INSTANCE_VARIABLES_SHAMSEndpointRequester
+ __OBJC_$_INSTANCE_VARIABLES_SHAMSPaginatedEndpointRequester
+ __OBJC_$_INSTANCE_VARIABLES_SHAnnouncementsBagConfiguration
+ __OBJC_$_INSTANCE_VARIABLES_SHAnnouncementsRequester
+ __OBJC_$_INSTANCE_VARIABLES_SHNetworkDownloadResponse
+ __OBJC_$_INSTANCE_VARIABLES_SHNetworkResponse
+ __OBJC_$_INSTANCE_VARIABLES_SHRematchBagConfiguration
+ __OBJC_$_PROP_LIST_SHAMSEndpointRequester
+ __OBJC_$_PROP_LIST_SHAMSPaginatedEndpointRequester
+ __OBJC_$_PROP_LIST_SHAnnouncementsBagConfiguration
+ __OBJC_$_PROP_LIST_SHAnnouncementsRequester
+ __OBJC_$_PROP_LIST_SHNetworkDownloadResponse
+ __OBJC_$_PROP_LIST_SHNetworkResponse
+ __OBJC_$_PROP_LIST_SHRematchBagConfiguration
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_SHNetworkPaginatedRequester
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_SHNetworkRecognitionRequester
+ __OBJC_$_PROTOCOL_METHOD_TYPES_SHNetworkPaginatedRequester
+ __OBJC_$_PROTOCOL_METHOD_TYPES_SHNetworkRecognitionRequester
+ __OBJC_$_PROTOCOL_REFS_SHNetworkPaginatedRequester
+ __OBJC_$_PROTOCOL_REFS_SHNetworkRecognitionRequester
+ __OBJC_CLASS_PROTOCOLS_$_SHAMSEndpointRequester
+ __OBJC_CLASS_PROTOCOLS_$_SHAMSPaginatedEndpointRequester
+ __OBJC_CLASS_RO_$_SHAMSEndpointRequester
+ __OBJC_CLASS_RO_$_SHAMSPaginatedEndpointRequester
+ __OBJC_CLASS_RO_$_SHAnnouncementsBagConfiguration
+ __OBJC_CLASS_RO_$_SHAnnouncementsRequester
+ __OBJC_CLASS_RO_$_SHNetworkDownloadResponse
+ __OBJC_CLASS_RO_$_SHNetworkDownloadUtilities
+ __OBJC_CLASS_RO_$_SHNetworkResponse
+ __OBJC_CLASS_RO_$_SHRematchBagConfiguration
+ __OBJC_LABEL_PROTOCOL_$_SHNetworkPaginatedRequester
+ __OBJC_LABEL_PROTOCOL_$_SHNetworkRecognitionRequester
+ __OBJC_METACLASS_RO_$_SHAMSEndpointRequester
+ __OBJC_METACLASS_RO_$_SHAMSPaginatedEndpointRequester
+ __OBJC_METACLASS_RO_$_SHAnnouncementsBagConfiguration
+ __OBJC_METACLASS_RO_$_SHAnnouncementsRequester
+ __OBJC_METACLASS_RO_$_SHNetworkDownloadResponse
+ __OBJC_METACLASS_RO_$_SHNetworkDownloadUtilities
+ __OBJC_METACLASS_RO_$_SHNetworkResponse
+ __OBJC_METACLASS_RO_$_SHRematchBagConfiguration
+ __OBJC_PROTOCOL_$_SHNetworkPaginatedRequester
+ __OBJC_PROTOCOL_$_SHNetworkRecognitionRequester
+ ___45-[SHRematchBagConfiguration initWithPromise:]_block_invoke
+ ___48-[SHRemoteConfiguration cachedDictionaryForKey:]_block_invoke
+ ___51-[SHAMSEndpointRequester performRequest:withReply:]_block_invoke
+ ___56-[SHAnnouncementsRequester initWithRemoteConfiguration:]_block_invoke
+ ___60-[SHAnnouncementsRequester trackPageEndpointWithCompletion:]_block_invoke
+ ___60-[SHAnnouncementsRequester trackPageEndpointWithCompletion:]_block_invoke_2
+ ___60-[SHAnnouncementsRequester trackPageEndpointWithCompletion:]_block_invoke_3
+ ___63-[SHRemoteConfiguration rematchBagConfigurationWithCompletion:]_block_invoke
+ ___69-[SHAMSPaginatedEndpointRequester performRequests:completionHandler:]_block_invoke
+ ___69-[SHAMSPaginatedEndpointRequester performRequests:completionHandler:]_block_invoke_2
+ ___69-[SHRemoteConfiguration announcementsBagConfigurationWithCompletion:]_block_invoke
+ ___73-[SHAMSEndpointRequester performDownloadRequest:filename:fileType:reply:]_block_invoke
+ ___block_descriptor_32_e22_v16?0"NSDictionary"8l
+ ___block_descriptor_32_e25_v16?0?<v?"NSString">8l
+ ___block_descriptor_40_e8_32w_e17_v16?0"NSError"8l
+ ___block_descriptor_40_e8_32w_e22_v16?0"NSDictionary"8l
+ ___block_descriptor_48_e8_32bs40w_e28_v24?0"SHHost"8"NSError"16l
+ ___block_descriptor_48_e8_32bs40w_e34_v24?0"AMSURLResult"8"NSError"16l
+ ___block_descriptor_48_e8_32bs40w_e35_v24?0"AMSURLRequest"8"NSError"16l
+ ___block_descriptor_48_e8_32s40bs_e50_v24?0"SHDefaultConfigurationValues"8"NSError"16l
+ ___block_descriptor_48_e8_32s40bs_e5_v8?0l
+ ___block_descriptor_48_e8_32s40s_e5_v8?0l
+ ___block_descriptor_56_e8_32s40bs48w_e53_v24?0"SHAnnouncementsBagConfiguration"8"NSError"16l
+ ___block_descriptor_56_e8_32s40s48bs_e45_v32?0"NSURL"8"NSURLResponse"16"NSError"24l
+ ___block_descriptor_64_e8_32s40s48bs56w_e18_v16?0"NSString"8l
+ ___block_descriptor_64_e8_32s40s48bs56w_e35_v24?0"AMSURLRequest"8"NSError"16l
+ ___block_descriptor_64_e8_32s40s48s56s_e27_v16?0"SHNetworkResponse"8l
+ ___copy_helper_block_e8_32s40s48s56s
+ ___copy_helper_block_e8_32w
+ ___destroy_helper_block_e8_32s40s48s56s
+ ___destroy_helper_block_e8_32w
+ ___swift_allocate_value_buffer
+ ___swift_destroy_boxed_opaque_existential_1
+ ___swift_destroy_boxed_opaque_existential_1Tm
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_memcpy0_1
+ ___swift_memcpy16_8
+ ___swift_memcpy17_8
+ ___swift_memcpy1_1
+ ___swift_memcpy48_8
+ ___swift_noop_void_return
+ ___swift_project_boxed_opaque_existential_1Tm
+ ___swift_project_value_buffer
+ __block_literal_global.87
+ __swiftEmptyArrayStorage
+ __swiftImmortalRefCount
+ __swift_stdlib_bridgeErrorToNSError
+ __swift_stdlib_malloc_size
+ _associated conformance 10ShazamCore12FeatureFlagsOSHAASQ
+ _associated conformance 10ShazamCore21AnnouncementsResponseV0cD5ErrorO10Foundation09LocalizedE0AAs0E0
+ _associated conformance 10ShazamCore21AnnouncementsResponseV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOSHAASQ
+ _associated conformance 10ShazamCore21AnnouncementsResponseV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0E3KeyAAs23CustomStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0E3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV16ResultsContainerV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOSHAASQ
+ _associated conformance 10ShazamCore21AnnouncementsResponseV16ResultsContainerV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0G3KeyAAs23CustomStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV16ResultsContainerV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0G3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV17ResourceReferenceV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOSHAASQ
+ _associated conformance 10ShazamCore21AnnouncementsResponseV17ResourceReferenceV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0G3KeyAAs23CustomStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV17ResourceReferenceV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0G3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV18ResourcesContainerV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOSHAASQ
+ _associated conformance 10ShazamCore21AnnouncementsResponseV18ResourcesContainerV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0G3KeyAAs23CustomStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV18ResourcesContainerV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0G3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOSHAASQ
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0G3KeyAAs23CustomStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0G3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO14BoolCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOSHAASQ
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO14BoolCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0H3KeyAAs23CustomStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO14BoolCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0H3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO14NullCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0H3KeyAAs23CustomStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO14NullCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0H3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO15ArrayCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOSHAASQ
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO15ArrayCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0H3KeyAAs23CustomStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO15ArrayCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0H3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO16NumberCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOSHAASQ
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO16NumberCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0H3KeyAAs23CustomStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO16NumberCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0H3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO16ObjectCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOSHAASQ
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO16ObjectCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0H3KeyAAs23CustomStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO16ObjectCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0H3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO16StringCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOSHAASQ
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO16StringCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0H3KeyAAs011CustomDebugG11Convertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7AnyJSONO16StringCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0H3KeyAAs06CustomG11Convertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7RawJSONV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOSHAASQ
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7RawJSONV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0G3KeyAAs23CustomStringConvertible
+ _associated conformance 10ShazamCore21AnnouncementsResponseV7RawJSONV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLOs0G3KeyAAs28CustomDebugStringConvertible
+ _dispatch_group_create
+ _dispatch_group_enter
+ _dispatch_group_leave
+ _dispatch_group_notify
+ _dispatch_queue_create
+ _dispatch_semaphore_create
+ _dispatch_semaphore_signal
+ _dispatch_semaphore_wait
+ _dispatch_sync
+ _dispatch_time
+ _get_enum_tag_for_layout_string 10Foundation4DataV15_RepresentationO
+ _get_enum_tag_for_layout_string 10ShazamCore21AnnouncementsResponseV0cD5ErrorO
+ _get_enum_tag_for_layout_string 10ShazamCore21AnnouncementsResponseV7AnyJSONO
+ _kTCCServiceLiverpool
+ _malloc_size
+ _memcpy
+ _memmove
+ _objc_msgSend$URLByAppendingPathComponent:
+ _objc_msgSend$URLByAppendingPathComponent:conformingToType:
+ _objc_msgSend$addErrorBlock:
+ _objc_msgSend$addFinishBlock:
+ _objc_msgSend$announcementsBagConfigurationWithCompletion:
+ _objc_msgSend$arrayWithCapacity:
+ _objc_msgSend$buildEncoderForSession:clientType:clientIdentifier:
+ _objc_msgSend$cachedDictionaryForKey:
+ _objc_msgSend$cachedMusicalFeaturesBagConfiguration
+ _objc_msgSend$cachedRematchBagConfiguration
+ _objc_msgSend$cachedValuesForKeys:observationToken:updateHandler:
+ _objc_msgSend$campaignGroup
+ _objc_msgSend$clientIdentifier
+ _objc_msgSend$dataTaskPromiseWithRequest:
+ _objc_msgSend$defaultSessionConfiguration
+ _objc_msgSend$defaultValuesWithCompletion:
+ _objc_msgSend$downloadDirectory
+ _objc_msgSend$downloadTaskWithRequest:completionHandler:
+ _objc_msgSend$encoder
+ _objc_msgSend$endpointRequester
+ _objc_msgSend$endpointURLWithHost:path:languageCode:storefront:
+ _objc_msgSend$fileExistsAtPath:
+ _objc_msgSend$fileURLWithPath:
+ _objc_msgSend$firstObject
+ _objc_msgSend$globallyUniqueString
+ _objc_msgSend$handleResultData:forResponse:callback:error:
+ _objc_msgSend$init
+ _objc_msgSend$initWithClientIdentifier:bag:
+ _objc_msgSend$initWithClientIdentifier:clientType:
+ _objc_msgSend$initWithConfiguration:defaultConfigurationValues:
+ _objc_msgSend$initWithConfiguration:languageCode:
+ _objc_msgSend$initWithData:urlResponse:error:
+ _objc_msgSend$initWithDownloadedFileLocation:urlResponse:error:
+ _objc_msgSend$initWithRemoteConfiguration:storefrontProvider:
+ _objc_msgSend$initWithTokenService:
+ _objc_msgSend$initWithTokenService:bag:
+ _objc_msgSend$invalidate
+ _objc_msgSend$invalidateAndCancel
+ _objc_msgSend$isTokenFailureError:
+ _objc_msgSend$languageCode
+ _objc_msgSend$moveItemAtURL:toURL:error:
+ _objc_msgSend$performRequest:withReply:
+ _objc_msgSend$previewUpsellActionForOfferNamed:bundleID:
+ _objc_msgSend$previewUpsellSubtitleForOfferNamed:bundleID:
+ _objc_msgSend$previewUpsellTitleForOfferNamed:bundleID:
+ _objc_msgSend$processInfo
+ _objc_msgSend$providerToken
+ _objc_msgSend$remoteConfiguration
+ _objc_msgSend$removeItemAtURL:error:
+ _objc_msgSend$removeObserverWithToken:
+ _objc_msgSend$renameDownloadedFile:withFilename:usingType:error:
+ _objc_msgSend$requestByEncodingRequest:parameters:
+ _objc_msgSend$response
+ _objc_msgSend$session
+ _objc_msgSend$sessionConfiguration
+ _objc_msgSend$setAmsPromise:
+ _objc_msgSend$setClientType:
+ _objc_msgSend$setConfiguration:
+ _objc_msgSend$setDiscretionary:
+ _objc_msgSend$setProtocolHandler:
+ _objc_msgSend$setSession:
+ _objc_msgSend$setTimeoutIntervalForRequest:
+ _objc_msgSend$setWaitsForConnectivity:
+ _objc_msgSend$setWithObject:
+ _objc_msgSend$storefrontProvider
+ _objc_msgSend$trackPageEndpoint
+ _objc_msgSend$uninitializedToken
+ _objc_retainBlock
+ _objc_setProperty_atomic_copy
+ _swift_allocError
+ _swift_arrayDestroy
+ _swift_arrayInitWithCopy
+ _swift_bridgeObjectRetain
+ _swift_cvw_assignWithCopy
+ _swift_cvw_assignWithTake
+ _swift_cvw_destroy
+ _swift_cvw_enumFn_getEnumTag
+ _swift_cvw_initWithCopy
+ _swift_cvw_initializeBufferWithCopyOfBuffer
+ _swift_errorRetain
+ _swift_getTypeByMangledNameInContextInMetadataState2
+ _swift_isUniquelyReferenced_nonNull_native
+ _swift_once
+ _swift_slowAlloc
+ _swift_slowDealloc
+ _swift_willThrow
+ _symbolic $s10ShazamCore29AnnouncementsResponseResourceP
+ _symbolic SDySSSDySS_____GG 10ShazamCore21AnnouncementsResponseV7RawJSONV
+ _symbolic SDySSSay_____GG 10ShazamCore21AnnouncementsResponseV17ResourceReferenceV
+ _symbolic SDySS_____G 10ShazamCore21AnnouncementsResponseV7AnyJSONO
+ _symbolic SDySS_____G 10ShazamCore21AnnouncementsResponseV7RawJSONV
+ _symbolic SDySSypG
+ _symbolic SS
+ _symbolic SSSg
+ _symbolic Say_____G 10ShazamCore21AnnouncementsResponseV17ResourceReferenceV
+ _symbolic Say_____G 10ShazamCore21AnnouncementsResponseV7AnyJSONO
+ _symbolic SayypG
+ _symbolic Sb
+ _symbolic Sd
+ _symbolic So8NSObjectCSg
+ _symbolic _____ 10Foundation4DataV
+ _symbolic _____ 10ShazamCore12FeatureFlagsO
+ _symbolic _____ 10ShazamCore16_FeatureFlagsKeyV
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV0cD5ErrorO
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV16ResultsContainerV
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV16ResultsContainerV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV17ResourceReferenceV
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV17ResourceReferenceV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV18ResourcesContainerV
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV18ResourcesContainerV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV7AnyJSONO
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV7AnyJSONO10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV7AnyJSONO14BoolCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV7AnyJSONO14NullCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV7AnyJSONO15ArrayCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV7AnyJSONO16NumberCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV7AnyJSONO16ObjectCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV7AnyJSONO16StringCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV7RawJSONV
+ _symbolic _____ 10ShazamCore21AnnouncementsResponseV7RawJSONV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____ySSG s23_ContiguousArrayStorageC
+ _symbolic _____ySSypG s18_DictionaryStorageC
+ _symbolic _____y_____G s22KeyedDecodingContainerV 10ShazamCore21AnnouncementsResponseV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____y_____G s22KeyedDecodingContainerV 10ShazamCore21AnnouncementsResponseV17ResourceReferenceV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 10ShazamCore21AnnouncementsResponseV07ResultsC0V10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 10ShazamCore21AnnouncementsResponseV09ResourcesC0V10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 10ShazamCore21AnnouncementsResponseV17ResourceReferenceV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 10ShazamCore21AnnouncementsResponseV7AnyJSONO10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 10ShazamCore21AnnouncementsResponseV7AnyJSONO14BoolCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 10ShazamCore21AnnouncementsResponseV7AnyJSONO14NullCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 10ShazamCore21AnnouncementsResponseV7AnyJSONO15ArrayCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 10ShazamCore21AnnouncementsResponseV7AnyJSONO16NumberCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 10ShazamCore21AnnouncementsResponseV7AnyJSONO16ObjectCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 10ShazamCore21AnnouncementsResponseV7AnyJSONO16StringCodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 10ShazamCore21AnnouncementsResponseV7RawJSONV10CodingKeys33_24416F8B5A8CBE27877FFEFDBAE95ECFLLO
+ _symbolic _____y_____G s23_ContiguousArrayStorageC s5UInt8V
+ _symbolic _____yypG s23_ContiguousArrayStorageC
+ _symbolic x
+ _symbolic ypXmT______t s13DecodingErrorO7ContextV
+ _type_layout_string 10ShazamCore16_FeatureFlagsKeyV
+ _type_layout_string 10ShazamCore21AnnouncementsResponseV
+ _type_layout_string 10ShazamCore21AnnouncementsResponseV0cD5ErrorO
+ _type_layout_string 10ShazamCore21AnnouncementsResponseV16ResultsContainerV
+ _type_layout_string 10ShazamCore21AnnouncementsResponseV17ResourceReferenceV
+ _type_layout_string 10ShazamCore21AnnouncementsResponseV7AnyJSONO
+ _type_layout_string 10ShazamCore21AnnouncementsResponseV7RawJSONV
- -[SHCampaignTokens initWithConfiguration:]
- -[SHDefaultConfigurationValues liveAudioMinimumRecordingDuration]
- -[SHRemoteConfiguration cacheValuesBagValue]
- -[SHRemoteConfiguration campaignTokenBagValue]
- -[SHRemoteConfiguration defaultValuesBagValue]
- -[SHRemoteConfiguration endpointsBagValue]
- -[SHRemoteConfiguration externalHostBagValue]
- -[SHRemoteConfiguration featureFlagsBagValue]
- -[SHRemoteConfiguration hapticsEndpointsBagValue]
- -[SHRemoteConfiguration internalHostBagValue]
- -[SHRemoteConfiguration languageTagBagValue]
- -[SHRemoteConfiguration musicalFeaturesBagConfigurationValue]
- -[SHRemoteConfiguration populateRemoteConfiguration]
- -[SHRemoteConfiguration recorderConfigurationBagValue]
- -[SHRemoteConfiguration setCacheValuesBagValue:]
- -[SHRemoteConfiguration setCampaignTokenBagValue:]
- -[SHRemoteConfiguration setDefaultValuesBagValue:]
- -[SHRemoteConfiguration setEndpointsBagValue:]
- -[SHRemoteConfiguration setExternalHostBagValue:]
- -[SHRemoteConfiguration setFeatureFlagsBagValue:]
- -[SHRemoteConfiguration setHapticsEndpointsBagValue:]
- -[SHRemoteConfiguration setInternalHostBagValue:]
- -[SHRemoteConfiguration setLanguageTagBagValue:]
- -[SHRemoteConfiguration setMusicalFeaturesBagConfigurationValue:]
- -[SHRemoteConfiguration setRecorderConfigurationBagValue:]
- -[SHRemoteConfiguration setShazamAMPConfigurationAPIEndpointsBagValue:]
- -[SHRemoteConfiguration setShazamOfferAPIHostsBagValue:]
- -[SHRemoteConfiguration shazamAMPConfigurationAPIEndpointsBagValue]
- -[SHRemoteConfiguration shazamOfferAPIHostsBagValue]
- GCC_except_table19
- GCC_except_table28
- OBJC_IVAR_$_SHRemoteConfiguration._cacheValuesBagValue
- OBJC_IVAR_$_SHRemoteConfiguration._campaignTokenBagValue
- OBJC_IVAR_$_SHRemoteConfiguration._defaultValuesBagValue
- OBJC_IVAR_$_SHRemoteConfiguration._endpointsBagValue
- OBJC_IVAR_$_SHRemoteConfiguration._externalHostBagValue
- OBJC_IVAR_$_SHRemoteConfiguration._featureFlagsBagValue
- OBJC_IVAR_$_SHRemoteConfiguration._hapticsEndpointsBagValue
- OBJC_IVAR_$_SHRemoteConfiguration._internalHostBagValue
- OBJC_IVAR_$_SHRemoteConfiguration._languageTagBagValue
- OBJC_IVAR_$_SHRemoteConfiguration._musicalFeaturesBagConfigurationValue
- OBJC_IVAR_$_SHRemoteConfiguration._recorderConfigurationBagValue
- OBJC_IVAR_$_SHRemoteConfiguration._shazamAMPConfigurationAPIEndpointsBagValue
- OBJC_IVAR_$_SHRemoteConfiguration._shazamOfferAPIHostsBagValue
- ___52-[SHRemoteConfiguration populateRemoteConfiguration]_block_invoke
- ___52-[SHRemoteConfiguration populateRemoteConfiguration]_block_invoke_10
- ___52-[SHRemoteConfiguration populateRemoteConfiguration]_block_invoke_11
- ___52-[SHRemoteConfiguration populateRemoteConfiguration]_block_invoke_2
- ___52-[SHRemoteConfiguration populateRemoteConfiguration]_block_invoke_3
- ___52-[SHRemoteConfiguration populateRemoteConfiguration]_block_invoke_4
- ___52-[SHRemoteConfiguration populateRemoteConfiguration]_block_invoke_5
- ___52-[SHRemoteConfiguration populateRemoteConfiguration]_block_invoke_6
- ___52-[SHRemoteConfiguration populateRemoteConfiguration]_block_invoke_7
- ___52-[SHRemoteConfiguration populateRemoteConfiguration]_block_invoke_8
- ___52-[SHRemoteConfiguration populateRemoteConfiguration]_block_invoke_9
- ___block_descriptor_32_e23_v28?08B16"NSError"20l
- ___block_descriptor_48_e8_32bs40w_e23_v28?08B16"NSError"20l
- __block_literal_global.52
- __block_literal_global.54
- __block_literal_global.56
- __block_literal_global.58
- __block_literal_global.60
- __block_literal_global.62
- __block_literal_global.64
- __block_literal_global.66
- __block_literal_global.68
- __block_literal_global.70
- __block_literal_global.72
- _objc_msgSend$cacheValuesBagValue
- _objc_msgSend$campaignTokenBagValue
- _objc_msgSend$defaultValuesBagValue
- _objc_msgSend$endpointsBagValue
- _objc_msgSend$externalHostBagValue
- _objc_msgSend$featureFlagsBagValue
- _objc_msgSend$hapticsEndpointsBagValue
- _objc_msgSend$internalHostBagValue
- _objc_msgSend$languageTagBagValue
- _objc_msgSend$musicalFeaturesBagConfigurationValue
- _objc_msgSend$objectForKey:
- _objc_msgSend$recorderConfigurationBagValue
- _objc_msgSend$shazamAMPConfigurationAPIEndpointsBagValue
- _objc_msgSend$shazamOfferAPIHostsBagValue
- _objc_retainAutoreleaseReturnValue

```

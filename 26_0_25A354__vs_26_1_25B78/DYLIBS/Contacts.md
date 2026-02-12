## Contacts

> `/System/Library/Frameworks/Contacts.framework/Versions/A/Contacts`

```diff

-3804.100.1.1.1
-  __TEXT.__text: 0x1ceddc
-  __TEXT.__auth_stubs: 0x2170
-  __TEXT.__objc_methlist: 0x1aa88
-  __TEXT.__const: 0x20f8
-  __TEXT.__gcc_except_tab: 0x2e60
-  __TEXT.__cstring: 0xd032
+3804.200.81.0.0
+  __TEXT.__text: 0x1d2d10
+  __TEXT.__auth_stubs: 0x2220
+  __TEXT.__objc_methlist: 0x1acf8
+  __TEXT.__const: 0x24d0
+  __TEXT.__gcc_except_tab: 0x2eb4
+  __TEXT.__cstring: 0xd1d2
   __TEXT.__dlopen_cstrs: 0x998
-  __TEXT.__oslogstring: 0xb46a
+  __TEXT.__oslogstring: 0xb9ea
   __TEXT.__ustring: 0xe
   __TEXT.__constg_swiftt: 0xdc4
   __TEXT.__swift5_typeref: 0xea1

   __TEXT.__swift5_capture: 0x5d4
   __TEXT.__swift_as_entry: 0x68
   __TEXT.__swift_as_ret: 0x5c
-  __TEXT.__unwind_info: 0x7cb0
-  __TEXT.__eh_frame: 0x25b8
-  __TEXT.__objc_classname: 0x4358
-  __TEXT.__objc_methname: 0x2b99e
-  __TEXT.__objc_methtype: 0x4fab
-  __TEXT.__objc_stubs: 0x1fd20
-  __DATA_CONST.__got: 0x19e8
+  __TEXT.__unwind_info: 0x7d58
+  __TEXT.__eh_frame: 0x2548
+  __TEXT.__objc_classname: 0x43bc
+  __TEXT.__objc_methname: 0x2c1d8
+  __TEXT.__objc_methtype: 0x5036
+  __TEXT.__objc_stubs: 0x20460
+  __DATA_CONST.__got: 0x1a20
   __DATA_CONST.__const: 0x2bb8
-  __DATA_CONST.__objc_classlist: 0x10d8
-  __DATA_CONST.__objc_catlist: 0x58
+  __DATA_CONST.__objc_classlist: 0x10f0
+  __DATA_CONST.__objc_catlist: 0x60
   __DATA_CONST.__objc_protolist: 0x328
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x9d78
+  __DATA_CONST.__objc_selrefs: 0x9f88
   __DATA_CONST.__objc_protorefs: 0xe8
-  __DATA_CONST.__objc_superrefs: 0x948
+  __DATA_CONST.__objc_superrefs: 0x960
   __DATA_CONST.__objc_arraydata: 0x340
-  __AUTH_CONST.__auth_got: 0x10c8
+  __AUTH_CONST.__auth_got: 0x1120
   __AUTH_CONST.__auth_ptr: 0x408
-  __AUTH_CONST.__const: 0xaf38
-  __AUTH_CONST.__cfstring: 0xdd00
-  __AUTH_CONST.__objc_const: 0x2af48
+  __AUTH_CONST.__const: 0xb038
+  __AUTH_CONST.__cfstring: 0xdf40
+  __AUTH_CONST.__objc_const: 0x2b3b0
   __AUTH_CONST.__objc_intobj: 0x5d0
   __AUTH_CONST.__objc_arrayobj: 0x1e0
   __AUTH_CONST.__objc_dictobj: 0x230
-  __AUTH.__objc_data: 0x5390
+  __AUTH.__objc_data: 0x5430
   __AUTH.__data: 0x630
-  __DATA.__objc_ivar: 0x1184
+  __DATA.__objc_ivar: 0x11b0
   __DATA.__data: 0x2e50
-  __DATA.__bss: 0x26d0
+  __DATA.__bss: 0x26b0
   __DATA.__common: 0x78
-  __DATA_DIRTY.__objc_data: 0x6018
-  __DATA_DIRTY.__data: 0x60
-  __DATA_DIRTY.__bss: 0xe10
+  __DATA_DIRTY.__objc_data: 0x6068
+  __DATA_DIRTY.__data: 0x58
+  __DATA_DIRTY.__bss: 0xe80
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/ClassKit.framework/Versions/A/ClassKit
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit
   - /System/Library/Frameworks/CoreData.framework/Versions/A/CoreData
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics
+  - /System/Library/Frameworks/CoreImage.framework/Versions/A/CoreImage
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/CryptoKit.framework/Versions/A/CryptoKit
   - /System/Library/Frameworks/ExtensionFoundation.framework/Versions/A/ExtensionFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO
+  - /System/Library/Frameworks/Metal.framework/Versions/A/Metal
   - /System/Library/Frameworks/Vision.framework/Versions/A/Vision
   - /System/Library/PrivateFrameworks/AppleLDAP.framework/Versions/A/AppleLDAP
   - /System/Library/PrivateFrameworks/ContactsFoundation.framework/Versions/A/ContactsFoundation

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 80217978-C578-3EC8-A6EE-8224CD9CF9A4
-  Functions: 12400
-  Symbols:   25045
+  UUID: D9BA37EB-92E3-3700-9D26-267D133A7A77
+  Functions: 12473
+  Symbols:   25250
   CStrings:  0
 
Symbols:
+ +[CNAggregateContactStore log]
+ +[CNAggregateContactStore log].cold.1
+ +[CNContact(Predicates_Private) predicateForContactsWithExternalIdentifiers:]
+ +[CNCoreImageDerivedColorGenerator defaultGrayColors]
+ +[CNCoreImageDerivedColorGenerator encodedDataFromColors:]
+ +[CNCoreImageDerivedColorGenerator scheduler]
+ +[CNCoreImageDerivedColorGenerator scheduler].cold.1
+ +[CNExternalIdentifierContactPredicate supportsSecureCoding]
+ +[FastMetalColorSampler sharedPipelineStateForDevice:]
+ +[FastMetalColorSampler sharedPipelineStateForDevice:].cold.1
+ -[CIImage(Helpers) imageByScalingToFit:]
+ -[CNCDContactSaveExecutor setMeContact:].cold.1
+ -[CNContactPoster initWithIdentifier:posterData:posterMetadata:watchPosterData:lastUsedDate:]
+ -[CNContactProviderSupportManager clientLoggingIdentifier]
+ -[CNCoreImageDerivedColorGenerator .cxx_destruct]
+ -[CNCoreImageDerivedColorGenerator fetchColorsForImage:]
+ -[CNCoreImageDerivedColorGenerator fetchColorsForImage:].cold.1
+ -[CNCoreImageDerivedColorGenerator fetchColorsForImage:].cold.2
+ -[CNCoreImageDerivedColorGenerator fetchColorsForImage:].cold.3
+ -[CNCoreImageDerivedColorGenerator init]
+ -[CNExternalIdentifierContactPredicate .cxx_destruct]
+ -[CNExternalIdentifierContactPredicate description]
+ -[CNExternalIdentifierContactPredicate encodeWithCoder:]
+ -[CNExternalIdentifierContactPredicate externalIdentifiers]
+ -[CNExternalIdentifierContactPredicate hash]
+ -[CNExternalIdentifierContactPredicate initWithCoder:]
+ -[CNExternalIdentifierContactPredicate initWithExternalIdentifiers:]
+ -[CNExternalIdentifierContactPredicate isEqual:]
+ -[CNExternalIdentifierContactPredicate(CoreData) _inputsAreValid]
+ -[CNExternalIdentifierContactPredicate(CoreData) cn_coreDataPredicate]
+ -[CNFavoritesSyncStore setWantsRetryAfterMessageFailure:]
+ -[CNFavoritesSyncStore wantsRetryAfterMessageFailure]
+ -[CNMockFavoritesLogger failedToReadRemoteFavorites:willRetry:]
+ -[CNMockFavoritesLogger failedToWriteRemoteFavorites:willRetry:]
+ -[CNSaveRequest clientLoggingIdentifier]
+ -[CNSaveRequest setClientLoggingIdentifier:]
+ -[CNSaveRequest setShouldFaultOnPossibleDataLoss:]
+ -[CNSaveRequest shouldFaultOnPossibleDataLoss]
+ -[FastMetalColorSampler .cxx_destruct]
+ -[FastMetalColorSampler bufferCapacity]
+ -[FastMetalColorSampler ciContext]
+ -[FastMetalColorSampler commandQueue]
+ -[FastMetalColorSampler createTextureFromCIImage:]
+ -[FastMetalColorSampler device]
+ -[FastMetalColorSampler init]
+ -[FastMetalColorSampler pipelineState]
+ -[FastMetalColorSampler reusableOutputBuffer]
+ -[FastMetalColorSampler sampleColors:sampleCount:]
+ -[FastMetalColorSampler setBufferCapacity:]
+ -[FastMetalColorSampler setCiContext:]
+ -[FastMetalColorSampler setCommandQueue:]
+ -[FastMetalColorSampler setDevice:]
+ -[FastMetalColorSampler setPipelineState:]
+ -[FastMetalColorSampler setReusableOutputBuffer:]
+ -[FastMetalColorSampler setupMetal]
+ -[FastMetalColorSampler setupMetal].cold.1
+ -[FastMetalColorSampler setupMetal].cold.2
+ -[FastMetalColorSampler setupMetal].cold.3
+ -[_CNFavoritesLogger failedToReadRemoteFavorites:willRetry:]
+ -[_CNFavoritesLogger failedToReadRemoteFavorites:willRetry:].cold.1
+ -[_CNFavoritesLogger failedToWriteRemoteFavorites:willRetry:]
+ -[_CNFavoritesLogger failedToWriteRemoteFavorites:willRetry:].cold.1
+ GCC_except_table90
+ OBJC_IVAR_$_CNContactProviderSupportManager._clientLoggingIdentifier
+ OBJC_IVAR_$_CNCoreImageDerivedColorGenerator.colorSampler
+ OBJC_IVAR_$_CNExternalIdentifierContactPredicate._externalIdentifiers
+ OBJC_IVAR_$_CNFavoritesSyncStore._wantsRetryAfterMessageFailure
+ OBJC_IVAR_$_CNSaveRequest._clientLoggingIdentifier
+ OBJC_IVAR_$_CNSaveRequest._shouldFaultOnPossibleDataLoss
+ OBJC_IVAR_$_FastMetalColorSampler._bufferCapacity
+ OBJC_IVAR_$_FastMetalColorSampler._ciContext
+ OBJC_IVAR_$_FastMetalColorSampler._commandQueue
+ OBJC_IVAR_$_FastMetalColorSampler._device
+ OBJC_IVAR_$_FastMetalColorSampler._pipelineState
+ OBJC_IVAR_$_FastMetalColorSampler._reusableOutputBuffer
+ _CGAffineTransformMakeScale
+ _CGColorCreate
+ _CGColorGetColorSpace
+ _CGColorGetComponents
+ _CGColorGetNumberOfComponents
+ _CGColorRelease
+ _CGColorSpaceCopyName
+ _CGRectIsInfinite
+ _MTLCreateSystemDefaultDevice
+ _OBJC_CLASS_$_CIContext
+ _OBJC_CLASS_$_CIFilter
+ _OBJC_CLASS_$_CIImage
+ _OBJC_CLASS_$_CNBugCapture
+ _OBJC_CLASS_$_CNCoreImageDerivedColorGenerator
+ _OBJC_CLASS_$_CNExternalIdentifierContactPredicate
+ _OBJC_CLASS_$_FastMetalColorSampler
+ _OBJC_CLASS_$_MTLTextureDescriptor
+ _OBJC_CLASS_$_VNGenerateObjectnessBasedSaliencyImageRequest
+ _OBJC_METACLASS_$_CNCoreImageDerivedColorGenerator
+ _OBJC_METACLASS_$_CNExternalIdentifierContactPredicate
+ _OBJC_METACLASS_$_FastMetalColorSampler
+ __24-[CNFavoritesEntry hash]_block_invoke.114
+ __48-[CNExternalIdentifierContactPredicate isEqual:]_block_invoke.9
+ __54+[FastMetalColorSampler sharedPipelineStateForDevice:]_block_invoke.200
+ __54+[FastMetalColorSampler sharedPipelineStateForDevice:]_block_invoke.201
+ __54+[FastMetalColorSampler sharedPipelineStateForDevice:]_block_invoke.201.cold.1
+ __54+[FastMetalColorSampler sharedPipelineStateForDevice:]_block_invoke.201.cold.2
+ __54+[FastMetalColorSampler sharedPipelineStateForDevice:]_block_invoke.201.cold.3
+ __54+[FastMetalColorSampler sharedPipelineStateForDevice:]_block_invoke.201.cold.4
+ __66-[CNAggregateContactStore enumeratorForContactFetchRequest:error:]_block_invoke.94
+ __66-[CNAggregateContactStore enumeratorForContactFetchRequest:error:]_block_invoke.99
+ __77-[CNAggregateContactStore executeFetchRequest:progressiveResults:completion:]_block_invoke.85
+ __77-[CNAggregateContactStore executeFetchRequest:progressiveResults:completion:]_block_invoke.89
+ __78-[CNAggregateContactStore unifiedContactsMatchingPredicate:keysToFetch:error:]_block_invoke.32
+ __78-[CNAggregateContactStore unifiedContactsMatchingPredicate:keysToFetch:error:]_block_invoke.34
+ __88-[CNAggregateContactStore enumerateNonUnifiedContactsWithFetchRequest:error:usingBlock:]_block_invoke.73
+ __90-[CNAggregateContactStore enumerateContactsAndMatchInfoWithFetchRequest:error:usingBlock:]_block_invoke.49
+ __90-[CNAggregateContactStore enumerateContactsAndMatchInfoWithFetchRequest:error:usingBlock:]_block_invoke.52
+ __90-[CNAggregateContactStore enumerateContactsAndMatchInfoWithFetchRequest:error:usingBlock:]_block_invoke.54
+ __90-[CNAggregateContactStore enumerateContactsAndMatchInfoWithFetchRequest:error:usingBlock:]_block_invoke.62
+ __OBJC_$_CATEGORY_CIImage_$_Helpers
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_CIImage_$_Helpers
+ __OBJC_$_CLASS_METHODS_CNAggregateContactStore
+ __OBJC_$_CLASS_METHODS_CNCoreImageDerivedColorGenerator
+ __OBJC_$_CLASS_METHODS_CNExternalIdentifierContactPredicate
+ __OBJC_$_CLASS_METHODS_FastMetalColorSampler
+ __OBJC_$_INSTANCE_METHODS_CNCoreImageDerivedColorGenerator
+ __OBJC_$_INSTANCE_METHODS_CNExternalIdentifierContactPredicate(CoreData)
+ __OBJC_$_INSTANCE_METHODS_FastMetalColorSampler
+ __OBJC_$_INSTANCE_VARIABLES_CNCoreImageDerivedColorGenerator
+ __OBJC_$_INSTANCE_VARIABLES_CNExternalIdentifierContactPredicate
+ __OBJC_$_INSTANCE_VARIABLES_FastMetalColorSampler
+ __OBJC_$_PROP_LIST_FastMetalColorSampler
+ __OBJC_CLASS_PROTOCOLS_$_CNExternalIdentifierContactPredicate(CoreData)
+ __OBJC_CLASS_RO_$_CNCoreImageDerivedColorGenerator
+ __OBJC_CLASS_RO_$_CNExternalIdentifierContactPredicate
+ __OBJC_CLASS_RO_$_FastMetalColorSampler
+ __OBJC_METACLASS_RO_$_CNCoreImageDerivedColorGenerator
+ __OBJC_METACLASS_RO_$_CNExternalIdentifierContactPredicate
+ __OBJC_METACLASS_RO_$_FastMetalColorSampler
+ ___30+[CNAggregateContactStore log]_block_invoke
+ ___44-[CNExternalIdentifierContactPredicate hash]_block_invoke
+ ___45+[CNCoreImageDerivedColorGenerator scheduler]_block_invoke
+ ___48-[CNExternalIdentifierContactPredicate isEqual:]_block_invoke
+ ___48-[CNExternalIdentifierContactPredicate isEqual:]_block_invoke_2
+ ___54+[FastMetalColorSampler sharedPipelineStateForDevice:]_block_invoke
+ ___65-[CNExternalIdentifierContactPredicate(CoreData) _inputsAreValid]_block_invoke
+ ___background_color_os_log_block_invoke
+ ___block_descriptor_56_e8_32s40s48r_e42_v24?0"CNMutableContact"8"ABCDContact"16l
+ ___block_descriptor_64_e8_32s40s48r_e5_v8?0l
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.120
+ __block_literal_global.123
+ __block_literal_global.197
+ __block_literal_global.258
+ __block_literal_global.41
+ __block_literal_global.62
+ __block_literal_global.64
+ __block_literal_global.66
+ __block_literal_global.69
+ __block_literal_global.75
+ __block_literal_global.91
+ __dispatch_queue_attr_concurrent
+ _background_color_os_log
+ _dispatch_barrier_sync
+ _objc_msgSend$bufferCapacity
+ _objc_msgSend$ciContext
+ _objc_msgSend$clientLoggingIdentifier
+ _objc_msgSend$colorThresholdFilter
+ _objc_msgSend$commandBuffer
+ _objc_msgSend$commandQueue
+ _objc_msgSend$commit
+ _objc_msgSend$computeCommandEncoder
+ _objc_msgSend$contents
+ _objc_msgSend$contextWithMTLDevice:
+ _objc_msgSend$createTextureFromCIImage:
+ _objc_msgSend$defaultGrayColors
+ _objc_msgSend$device
+ _objc_msgSend$dispatchThreadgroups:threadsPerThreadgroup:
+ _objc_msgSend$endEncoding
+ _objc_msgSend$extent
+ _objc_msgSend$externalIdentifiers
+ _objc_msgSend$failedToReadRemoteFavorites:willRetry:
+ _objc_msgSend$failedToWriteRemoteFavorites:willRetry:
+ _objc_msgSend$imageByApplyingFilter:withInputParameters:
+ _objc_msgSend$imageByApplyingTransform:
+ _objc_msgSend$imageByCroppingToRect:
+ _objc_msgSend$imageByScalingToFit:
+ _objc_msgSend$imageWithCVPixelBuffer:
+ _objc_msgSend$initWithCIImage:options:
+ _objc_msgSend$initWithExternalIdentifiers:
+ _objc_msgSend$initWithIdentifier:posterData:posterMetadata:watchPosterData:lastUsedDate:
+ _objc_msgSend$maskToAlphaFilter
+ _objc_msgSend$newBufferWithLength:options:
+ _objc_msgSend$newCommandQueue
+ _objc_msgSend$newComputePipelineStateWithFunction:error:
+ _objc_msgSend$newDefaultLibraryWithBundle:error:
+ _objc_msgSend$newFunctionWithName:
+ _objc_msgSend$newTextureWithDescriptor:
+ _objc_msgSend$outputImage
+ _objc_msgSend$pipelineState
+ _objc_msgSend$pixelBuffer
+ _objc_msgSend$registryID
+ _objc_msgSend$render:toMTLTexture:commandBuffer:bounds:colorSpace:
+ _objc_msgSend$reportBugWithDomain:type:subType:name:value:
+ _objc_msgSend$reusableOutputBuffer
+ _objc_msgSend$sampleColors:sampleCount:
+ _objc_msgSend$serialDispatchQueueSchedulerWithName:
+ _objc_msgSend$setBackgroundImage:
+ _objc_msgSend$setBuffer:offset:atIndex:
+ _objc_msgSend$setBufferCapacity:
+ _objc_msgSend$setCiContext:
+ _objc_msgSend$setCommandQueue:
+ _objc_msgSend$setComputePipelineState:
+ _objc_msgSend$setDevice:
+ _objc_msgSend$setInputImage:
+ _objc_msgSend$setPipelineState:
+ _objc_msgSend$setReusableOutputBuffer:
+ _objc_msgSend$setTexture:atIndex:
+ _objc_msgSend$setThreshold:
+ _objc_msgSend$setUsage:
+ _objc_msgSend$setupMetal
+ _objc_msgSend$sharedPipelineStateForDevice:
+ _objc_msgSend$sourceOutCompositingFilter
+ _objc_msgSend$texture2DDescriptorWithPixelFormat:width:height:mipmapped:
+ _objc_msgSend$waitUntilCompleted
+ _objc_msgSend$wantsRetryAfterMessageFailure
+ _os_signpost_id_make_with_pointer
+ background_color_os_log.cn_once_object_0
+ background_color_os_log.cn_once_token_0
+ background_color_os_log.cold.1
+ scheduler.cn_once_object_3
+ scheduler.cn_once_token_3
+ sharedPipelineStateForDevice:.cacheQueue
+ sharedPipelineStateForDevice:.onceToken
+ sharedPipelineStateForDevice:.pipelineCache
- -[CNContactPoster initWithIdentifier:posterData:posterMetadata:lastUsedDate:]
- -[CNContactProviderSupportManager clientBundleIdentifier]
- -[CNMockFavoritesLogger failedToReadRemoteFavorites:]
- -[CNMockFavoritesLogger failedToWriteRemoteFavorites:]
- -[_CNFavoritesLogger failedToReadRemoteFavorites:]
- -[_CNFavoritesLogger failedToReadRemoteFavorites:].cold.1
- -[_CNFavoritesLogger failedToWriteRemoteFavorites:]
- -[_CNFavoritesLogger failedToWriteRemoteFavorites:].cold.1
- GCC_except_table113
- GCC_except_table54
- GCC_except_table88
- GCC_except_table92
- OBJC_IVAR_$_CNContactProviderSupportManager._clientBundleIdentifier
- __24-[CNFavoritesEntry hash]_block_invoke.101
- __66-[CNAggregateContactStore enumeratorForContactFetchRequest:error:]_block_invoke.91
- __66-[CNAggregateContactStore enumeratorForContactFetchRequest:error:]_block_invoke.96
- __77-[CNAggregateContactStore executeFetchRequest:progressiveResults:completion:]_block_invoke.82
- __77-[CNAggregateContactStore executeFetchRequest:progressiveResults:completion:]_block_invoke.86
- __78-[CNAggregateContactStore unifiedContactsMatchingPredicate:keysToFetch:error:]_block_invoke.28
- __78-[CNAggregateContactStore unifiedContactsMatchingPredicate:keysToFetch:error:]_block_invoke.30
- __88-[CNAggregateContactStore enumerateNonUnifiedContactsWithFetchRequest:error:usingBlock:]_block_invoke.67
- __90-[CNAggregateContactStore enumerateContactsAndMatchInfoWithFetchRequest:error:usingBlock:]_block_invoke.45
- __90-[CNAggregateContactStore enumerateContactsAndMatchInfoWithFetchRequest:error:usingBlock:]_block_invoke.48
- __90-[CNAggregateContactStore enumerateContactsAndMatchInfoWithFetchRequest:error:usingBlock:]_block_invoke.50
- __90-[CNAggregateContactStore enumerateContactsAndMatchInfoWithFetchRequest:error:usingBlock:]_block_invoke.59
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.330
- __block_literal_global.72
- __block_literal_global.88
- __block_literal_global.98
- _objc_msgSend$clientBundleIdentifier
- _objc_msgSend$failedToReadRemoteFavorites:
- _objc_msgSend$failedToWriteRemoteFavorites:
- _objc_msgSend$initWithIdentifier:posterData:posterMetadata:lastUsedDate:

```

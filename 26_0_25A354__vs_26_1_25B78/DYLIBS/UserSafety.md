## UserSafety

> `/System/Library/PrivateFrameworks/UserSafety.framework/Versions/A/UserSafety`

```diff

-125.0.3.1.0
-  __TEXT.__text: 0x4058
-  __TEXT.__auth_stubs: 0x1f0
-  __TEXT.__objc_methlist: 0x2d0
-  __TEXT.__const: 0x78
-  __TEXT.__gcc_except_tab: 0x18c
-  __TEXT.__cstring: 0x2a2
-  __TEXT.__oslogstring: 0x229
-  __TEXT.__dlopen_cstrs: 0x68
-  __TEXT.__unwind_info: 0x1d0
-  __TEXT.__objc_classname: 0x80
-  __TEXT.__objc_methname: 0xb0a
-  __TEXT.__objc_methtype: 0x1c9
-  __TEXT.__objc_stubs: 0x800
-  __DATA_CONST.__got: 0xa0
-  __DATA_CONST.__const: 0x68
-  __DATA_CONST.__objc_classlist: 0x30
+130.1.1.0.0
+  __TEXT.__text: 0x1ce4
+  __TEXT.__auth_stubs: 0x140
+  __TEXT.__objc_methlist: 0x210
+  __TEXT.__const: 0x40
+  __TEXT.__cstring: 0xf7
+  __TEXT.__unwind_info: 0x100
+  __TEXT.__objc_classname: 0x68
+  __TEXT.__objc_methname: 0x6bd
+  __TEXT.__objc_methtype: 0x1a6
+  __TEXT.__objc_stubs: 0x560
+  __DATA_CONST.__got: 0x90
+  __DATA_CONST.__const: 0x30
+  __DATA_CONST.__objc_classlist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2a8
-  __DATA_CONST.__objc_superrefs: 0x18
-  __AUTH_CONST.__auth_got: 0x108
-  __AUTH_CONST.__const: 0x190
-  __AUTH_CONST.__cfstring: 0x100
-  __AUTH_CONST.__objc_const: 0x448
-  __DATA.__objc_ivar: 0x14
+  __DATA_CONST.__objc_selrefs: 0x1d0
+  __DATA_CONST.__objc_superrefs: 0x10
+  __AUTH_CONST.__auth_got: 0xa8
+  __AUTH_CONST.__const: 0x100
+  __AUTH_CONST.__cfstring: 0x60
+  __AUTH_CONST.__objc_const: 0x378
+  __DATA.__objc_ivar: 0x10
   __DATA.__data: 0x18
-  __DATA.__bss: 0x30
-  __DATA_DIRTY.__objc_data: 0x1e0
+  __DATA.__bss: 0x10
+  __DATA_DIRTY.__objc_data: 0x190
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/Frameworks/SensitiveContentAnalysis.framework/Versions/A/SensitiveContentAnalysis
   - /System/Library/PrivateFrameworks/BiomeLibrary.framework/Versions/A/BiomeLibrary
   - /System/Library/PrivateFrameworks/ManagedSettingsObjC.framework/Versions/A/ManagedSettingsObjC
-  - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 22E027DC-B8EB-3B1E-ABDE-935ACA7BCB33
-  Functions: 107
-  Symbols:   301
+  UUID: 79B06599-E750-3BA3-8B06-19291C0E5C82
+  Functions: 60
+  Symbols:   195
   CStrings:  0
 
Symbols:
- -[USMediaAnalysisService .cxx_destruct]
- -[USMediaAnalysisService _newImageClassificationRequest]
- -[USMediaAnalysisService _newVideoClassificationRequest]
- -[USMediaAnalysisService _processMADResults:requestID:error:request:]
- -[USMediaAnalysisService _processMADResults:requestID:error:request:].cold.1
- -[USMediaAnalysisService _processMADResults:requestID:error:request:].cold.2
- -[USMediaAnalysisService _processMADResults:requestID:error:request:].cold.3
- -[USMediaAnalysisService _processMADResults:requestID:error:videoRequest:]
- -[USMediaAnalysisService _processMADResults:requestID:error:videoRequest:].cold.1
- -[USMediaAnalysisService _processMADResults:requestID:error:videoRequest:].cold.2
- -[USMediaAnalysisService _processMADResults:requestID:error:videoRequest:].cold.3
- -[USMediaAnalysisService dealloc]
- -[USMediaAnalysisService initWithMADService:]
- -[USMediaAnalysisService init]
- -[USMediaAnalysisService isSensitiveCGImage:withOrientation:completionHandler:]
- -[USMediaAnalysisService isSensitiveImage:completionHandler:]
- -[USMediaAnalysisService isSensitiveImageWithLocalIdentifier:fromPhotoLibraryWithURL:completionHandler:]
- -[USMediaAnalysisService isSensitiveVideoFile:useBlastdoor:progressHandler:completionHandler:]
- -[USMediaAnalysisService isSensitiveVideoWithLocalIdentifier:fromPhotoLibraryWithURL:progressHandler:completionHandler:]
- -[USMediaAnalysisService service]
- -[USMediaAnalysisService setService:]
- GCC_except_table0
- GCC_except_table11
- GCC_except_table16
- GCC_except_table18
- GCC_except_table23
- GCC_except_table24
- GCC_except_table3
- GCC_except_table9
- MediaAnalysisServicesLibraryCore.frameworkLibrary
- OBJC_IVAR_$_USMediaAnalysisService._service
- _MediaAnalysisServicesLibrary
- _OBJC_CLASS_$_SCAnalytics
- _OBJC_CLASS_$_USMediaAnalysisService
- _OBJC_METACLASS_$_USMediaAnalysisService
- _OUTLINED_FUNCTION_0
- _OUTLINED_FUNCTION_1
- _OUTLINED_FUNCTION_2
- _OUTLINED_FUNCTION_3
- _OUTLINED_FUNCTION_4
- __94-[USMediaAnalysisService isSensitiveVideoFile:useBlastdoor:progressHandler:completionHandler:]_block_invoke.7
- __Block_object_dispose
- __OBJC_$_INSTANCE_METHODS_USMediaAnalysisService
- __OBJC_$_INSTANCE_VARIABLES_USMediaAnalysisService
- __OBJC_$_PROP_LIST_USMediaAnalysisService
- __OBJC_CLASS_RO_$_USMediaAnalysisService
- __OBJC_METACLASS_RO_$_USMediaAnalysisService
- __Unwind_Resume
- ___104-[USMediaAnalysisService isSensitiveImageWithLocalIdentifier:fromPhotoLibraryWithURL:completionHandler:]_block_invoke
- ___120-[USMediaAnalysisService isSensitiveVideoWithLocalIdentifier:fromPhotoLibraryWithURL:progressHandler:completionHandler:]_block_invoke
- ___120-[USMediaAnalysisService isSensitiveVideoWithLocalIdentifier:fromPhotoLibraryWithURL:progressHandler:completionHandler:]_block_invoke_2
- ___61-[USMediaAnalysisService isSensitiveImage:completionHandler:]_block_invoke
- ___79-[USMediaAnalysisService isSensitiveCGImage:withOrientation:completionHandler:]_block_invoke
- ___94-[USMediaAnalysisService isSensitiveVideoFile:useBlastdoor:progressHandler:completionHandler:]_block_invoke
- ___Block_byref_object_copy_
- ___Block_byref_object_dispose_
- ___MediaAnalysisServicesLibraryCore_block_invoke
- ___block_descriptor_40_e5_v8?0l
- ___block_descriptor_40_e8_32r_e5_v8?0l
- ___block_descriptor_48_e8_32s40bs_e11_v20?0i8d12l
- ___block_descriptor_56_e8_32s40bs48r_e20_v20?0i8"NSError"12l
- ___copy_helper_block_e8_32r
- ___copy_helper_block_e8_32s40b48r
- ___destroy_helper_block_e8_32r
- ___destroy_helper_block_e8_32s40s48r
- ___getMADImageSafetyClassificationRequestClass_block_invoke
- ___getMADServiceClass_block_invoke
- ___getMADVideoSafetyClassificationRequestClass_block_invoke
- ___objc_personality_v0
- __getMADImageSafetyClassificationRequestClass_block_invoke.cold.1
- __getMADServiceClass_block_invoke.cold.1
- __getMADVideoSafetyClassificationRequestClass_block_invoke.cold.1
- __os_log_error_impl
- __os_log_impl
- __sl_dlopen
- _abort_report_np
- _audit_stringMediaAnalysisServices
- _free
- _objc_alloc_init
- _objc_getClass
- _objc_msgSend$_newImageClassificationRequest
- _objc_msgSend$_newVideoClassificationRequest
- _objc_msgSend$_processMADResults:requestID:error:request:
- _objc_msgSend$_processMADResults:requestID:error:videoRequest:
- _objc_msgSend$arrayWithObjects:count:
- _objc_msgSend$cancelAllRequests
- _objc_msgSend$client
- _objc_msgSend$collectMediaAnalysisServiceEvent::
- _objc_msgSend$count
- _objc_msgSend$error
- _objc_msgSend$firstObject
- _objc_msgSend$initWithMADService:
- _objc_msgSend$performRequests:assetLocalIdentifier:photoLibraryURL:progressHandler:completionHandler:
- _objc_msgSend$performRequests:onAssetWithLocalIdentifier:fromPhotoLibraryWithURL:completionHandler:
- _objc_msgSend$performRequests:onCGImage:withOrientation:andIdentifier:completionHandler:
- _objc_msgSend$performRequests:onImageURL:withIdentifier:completionHandler:
- _objc_msgSend$performRequests:videoURL:identifier:progressHandler:completionHandler:
- _objc_msgSend$results
- _objc_msgSend$service
- _objc_msgSend$setRequiresBlastdoor:
- _objc_msgSend$sharedInstance
- _objc_retainAutorelease
- _os_log_type_enabled
- getMADImageSafetyClassificationRequestClass.softClass
- getMADServiceClass.softClass
- getMADVideoSafetyClassificationRequestClass.softClass

```

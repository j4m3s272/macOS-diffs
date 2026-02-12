## NotesSupport

> `/System/Library/PrivateFrameworks/NotesSupport.framework/Versions/A/NotesSupport`

```diff

-3146.1.2.0.0
-  __TEXT.__text: 0x5150c
-  __TEXT.__auth_stubs: 0x1930
-  __TEXT.__objc_methlist: 0x3c5c
-  __TEXT.__const: 0x686
-  __TEXT.__cstring: 0x3e08
+3146.41.14.0.0
+  __TEXT.__text: 0x50d2c
+  __TEXT.__auth_stubs: 0x1970
+  __TEXT.__delay_helper: 0x27c
+  __TEXT.__objc_methlist: 0x3c64
+  __TEXT.__const: 0x6e6
+  __TEXT.__cstring: 0x3d92
   __TEXT.__oslogstring: 0x3755
-  __TEXT.__gcc_except_tab: 0xfd8
-  __TEXT.__dlopen_cstrs: 0x143
+  __TEXT.__gcc_except_tab: 0xfb0
   __TEXT.__ustring: 0x18
   __TEXT.__constg_swiftt: 0x1c4
-  __TEXT.__swift5_typeref: 0x180
+  __TEXT.__swift5_typeref: 0x188
   __TEXT.__swift5_builtin: 0x28
   __TEXT.__swift5_reflstr: 0xbb
   __TEXT.__swift5_fieldmd: 0x158

   __TEXT.__swift5_capture: 0xd4
   __TEXT.__swift_as_entry: 0x30
   __TEXT.__swift_as_ret: 0x30
-  __TEXT.__unwind_info: 0x19f0
+  __TEXT.__unwind_info: 0x19e0
   __TEXT.__eh_frame: 0x6c8
   __TEXT.__objc_classname: 0x533
-  __TEXT.__objc_methname: 0xac56
+  __TEXT.__objc_methname: 0xacf1
   __TEXT.__objc_methtype: 0x10ba
   __TEXT.__objc_stubs: 0x7d80
-  __DATA_CONST.__got: 0x780
-  __DATA_CONST.__const: 0x878
-  __DATA_CONST.__objc_classlist: 0x1d8
+  __DATA_CONST.__got: 0x7a8
+  __DATA_CONST.__const: 0x820
+  __DATA_CONST.__objc_classlist: 0x1d0
   __DATA_CONST.__objc_catlist: 0x128
   __DATA_CONST.__objc_protolist: 0x50
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2da8
+  __DATA_CONST.__objc_selrefs: 0x2dc0
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0xf8
   __DATA_CONST.__objc_arraydata: 0x178
-  __AUTH_CONST.__auth_got: 0xcb0
-  __AUTH_CONST.__auth_ptr: 0xd0
+  __AUTH_CONST.__auth_got: 0xcd0
+  __AUTH_CONST.__auth_ptr: 0xd8
   __AUTH_CONST.__const: 0x1af8
-  __AUTH_CONST.__cfstring: 0x3ec0
-  __AUTH_CONST.__objc_const: 0x56c8
+  __AUTH_CONST.__cfstring: 0x3ee0
+  __AUTH_CONST.__objc_const: 0x56c0
   __AUTH_CONST.__objc_intobj: 0x1b0
   __AUTH_CONST.__objc_arrayobj: 0x108
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH.__objc_data: 0x108
-  __AUTH.__data: 0x218
-  __DATA.__objc_ivar: 0x1f8
-  __DATA.__data: 0x488
-  __DATA.__bss: 0x580
+  __AUTH.__objc_data: 0x98
+  __AUTH.__data: 0x1f0
+  __DATA.__objc_ivar: 0x1fc
+  __DATA.__data: 0x4d0
+  __DATA.__bss: 0x550
   __DATA.__common: 0x8
   __DATA_DIRTY.__objc_data: 0x1158
-  __DATA_DIRTY.__data: 0x1c8
-  __DATA_DIRTY.__bss: 0x380
+  __DATA_DIRTY.__data: 0x18c
+  __DATA_DIRTY.__bss: 0x360
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit

   - /System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO
   - /System/Library/Frameworks/LocalAuthentication.framework/Versions/A/LocalAuthentication
   - /System/Library/Frameworks/Metal.framework/Versions/A/Metal
+  - /System/Library/Frameworks/Photos.framework/Versions/A/Photos
   - /System/Library/Frameworks/QuartzCore.framework/Versions/A/QuartzCore
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/Frameworks/Speech.framework/Versions/A/Speech

   - /System/Library/PrivateFrameworks/GenerativeModels.framework/Versions/A/GenerativeModels
   - /System/Library/PrivateFrameworks/GeoServices.framework/Versions/A/GeoServices
   - /System/Library/PrivateFrameworks/IMFoundation.framework/Versions/A/IMFoundation
+  - /System/Library/PrivateFrameworks/OSEligibility.framework/Versions/A/OSEligibility
   - /System/Library/PrivateFrameworks/RTCReporting.framework/Versions/A/RTCReporting
-  - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
+  - /System/Library/PrivateFrameworks/Synapse.framework/Versions/A/Synapse
   - /System/Library/PrivateFrameworks/TelephonyUtilities.framework/Versions/A/TelephonyUtilities
+  - /System/Library/PrivateFrameworks/UserManagement.framework/Versions/A/UserManagement
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libarchive.2.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 4CBC88BC-5F06-3AE9-8C7F-97A27919414C
-  Functions: 2292
-  Symbols:   5032
+  UUID: 92212E2A-B583-3084-BD3D-F6C8886B9FDD
+  Functions: 2274
+  Symbols:   5014
   CStrings:  0
 
Symbols:
+ -[ICSearchIndexer isActivelyReindexing]
+ -[ICSearchIndexer setActivelyReindexing:]
+ -[NSAttributedString(IC) ic_allRangesContainingAttribute:]
+ -[NSAttributedString(IC) ic_containsAttribute:]
+ GCC_except_table113
+ GCC_except_table114
+ GCC_except_table124
+ GCC_except_table27
+ GCC_except_table39
+ GCC_except_table41
+ GCC_except_table49
+ OBJC_IVAR_$_ICSearchIndexer._activelyReindexing
+ _ICReindexRequestedNotification
+ _OBJC_CLASS_$_PHPhotoLibrary
+ _OBJC_CLASS_$_SYItemIndexingManager
+ _OBJC_CLASS_$_UMUserManager
+ _OBJC_CLASS_$_UMUserPersonaAttributes
+ __33-[ICSearchIndexer processChanges]_block_invoke.17
+ __65-[ICSearchIndexer cancelIndexingOperationsWithCompletionHandler:]_block_invoke.24
+ __65-[ICSearchIndexer cancelIndexingOperationsWithCompletionHandler:]_block_invoke.24.cold.1
+ __66-[ICSearchIndexer finishRemainingOperationsWithCompletionHandler:]_block_invoke.27
+ __66-[ICSearchIndexer finishRemainingOperationsWithCompletionHandler:]_block_invoke.27.cold.1
+ __66-[ICSearchIndexer finishRemainingOperationsWithCompletionHandler:]_block_invoke.31
+ __70-[ICSearchIndexer reindexAllSearchableItemsInIndex:completionHandler:]_block_invoke.53
+ __70-[ICSearchIndexer reindexAllSearchableItemsInIndex:completionHandler:]_block_invoke.54
+ __70-[ICSearchIndexer reindexAllSearchableItemsInIndex:completionHandler:]_block_invoke.54.cold.1
+ __84-[ICSearchIndexer reindexSearchableItemsWithObjectIDURIs:inIndex:completionHandler:]_block_invoke.58
+ __84-[ICSearchIndexer reindexSearchableItemsWithObjectIDURIs:inIndex:completionHandler:]_block_invoke.58.cold.1
+ ___58-[NSAttributedString(IC) ic_allRangesContainingAttribute:]_block_invoke
+ ___block_descriptor_40_ea8_32s_e27_v40?08{_NSRange=QQ}16^B32l
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.248
+ __block_literal_global.257
+ __block_literal_global.33
+ __block_literal_global.37
+ __block_literal_global.47
+ __block_literal_global.64
+ __block_literal_global.75
+ _dlopenHelper$Photos
+ _dlopenHelper$Synapse
+ _dlopenHelper$UserManagement
+ _dlopenHelperFlag$Photos
+ _dlopenHelperFlag$Synapse
+ _dlopenHelperFlag$UserManagement
+ _gotLoadHelper_x8$_OBJC_CLASS_$_PHPhotoLibrary
+ _gotLoadHelper_x8$_OBJC_CLASS_$_SYItemIndexingManager
+ _gotLoadHelper_x8$_OBJC_CLASS_$_UMUserManager
+ _gotLoadHelper_x8$_OBJC_CLASS_$_UMUserPersonaAttributes
+ _objc_msgSend$ic_containsAttribute:inRange:
+ _swift_errorRelease
+ _symbolic _____Sg 13OSEligibility0A6ResultV
- GCC_except_table111
- GCC_except_table112
- GCC_except_table122
- GCC_except_table25
- GCC_except_table31
- GCC_except_table33
- GCC_except_table53
- PhotosLibraryCore.frameworkLibrary
- SynapseLibraryCore.frameworkLibrary
- UserManagementLibraryCore.frameworkLibrary
- _OBJC_CLASS_$_ICInternalSettingsVisionOSPaperKitSupport
- _OBJC_METACLASS_$_ICInternalSettingsVisionOSPaperKitSupport
- _UserManagementLibrary
- __33-[ICSearchIndexer processChanges]_block_invoke.16
- __65-[ICSearchIndexer cancelIndexingOperationsWithCompletionHandler:]_block_invoke.21
- __65-[ICSearchIndexer cancelIndexingOperationsWithCompletionHandler:]_block_invoke.21.cold.1
- __66-[ICSearchIndexer finishRemainingOperationsWithCompletionHandler:]_block_invoke.24
- __66-[ICSearchIndexer finishRemainingOperationsWithCompletionHandler:]_block_invoke.24.cold.1
- __66-[ICSearchIndexer finishRemainingOperationsWithCompletionHandler:]_block_invoke.28
- __70-[ICSearchIndexer reindexAllSearchableItemsInIndex:completionHandler:]_block_invoke.50
- __70-[ICSearchIndexer reindexAllSearchableItemsInIndex:completionHandler:]_block_invoke.51
- __70-[ICSearchIndexer reindexAllSearchableItemsInIndex:completionHandler:]_block_invoke.51.cold.1
- __84-[ICSearchIndexer reindexSearchableItemsWithObjectIDURIs:inIndex:completionHandler:]_block_invoke.55
- __84-[ICSearchIndexer reindexSearchableItemsWithObjectIDURIs:inIndex:completionHandler:]_block_invoke.55.cold.1
- __CLASS_METHODS_ICInternalSettingsVisionOSPaperKitSupport
- __DATA_ICInternalSettingsVisionOSPaperKitSupport
- __INSTANCE_METHODS_ICInternalSettingsVisionOSPaperKitSupport
- __METACLASS_DATA_ICInternalSettingsVisionOSPaperKitSupport
- ___PhotosLibraryCore_block_invoke
- ___SynapseLibraryCore_block_invoke
- ___UserManagementLibraryCore_block_invoke
- ___block_descriptor_40_e8_32r_e5_v8?0l
- ___getPHPhotoLibraryClass_block_invoke
- ___getSYItemIndexingManagerClass_block_invoke
- ___getUMUserManagerClass_block_invoke
- ___getUMUserPersonaAttributesClass_block_invoke
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.249
- __block_literal_global.258
- __block_literal_global.27
- __block_literal_global.44
- __block_literal_global.62
- __block_literal_global.68
- __block_literal_global.73
- __getPHPhotoLibraryClass_block_invoke.cold.1
- __getSYItemIndexingManagerClass_block_invoke.cold.1
- __getUMUserManagerClass_block_invoke.cold.1
- __getUMUserPersonaAttributesClass_block_invoke.cold.1
- __sl_dlopen
- _abort_report_np
- _audit_stringPhotos
- _audit_stringSynapse
- _audit_stringUserManagement
- _getPHPhotoLibraryClass
- _objc_getClass
- _objc_msgSend$isGenerationToolSupported
- getPHPhotoLibraryClass.softClass
- getSYItemIndexingManagerClass.softClass
- getUMUserManagerClass.softClass
- getUMUserPersonaAttributesClass.softClass

```

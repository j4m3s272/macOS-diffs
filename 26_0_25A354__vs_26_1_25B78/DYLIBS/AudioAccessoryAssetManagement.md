## AudioAccessoryAssetManagement

> `/System/Library/PrivateFrameworks/AudioAccessoryAssetManagement.framework/Versions/A/AudioAccessoryAssetManagement`

```diff

-30.59.0.3.0
-  __TEXT.__text: 0x2354
-  __TEXT.__auth_stubs: 0x1b0
-  __TEXT.__objc_methlist: 0x40c
+31.10.0.1.0
+  __TEXT.__text: 0x2918
+  __TEXT.__auth_stubs: 0x1a0
+  __TEXT.__objc_methlist: 0x440
   __TEXT.__const: 0x8
-  __TEXT.__cstring: 0xb11
-  __TEXT.__unwind_info: 0x128
-  __TEXT.__objc_classname: 0xf2
-  __TEXT.__objc_methname: 0xcfc
-  __TEXT.__objc_methtype: 0x640
-  __TEXT.__objc_stubs: 0x4e0
-  __DATA_CONST.__got: 0x58
+  __TEXT.__cstring: 0xd1d
+  __TEXT.__unwind_info: 0x140
+  __TEXT.__objc_classname: 0xf3
+  __TEXT.__objc_methname: 0xe68
+  __TEXT.__objc_methtype: 0x66d
+  __TEXT.__objc_stubs: 0x640
+  __DATA_CONST.__got: 0x90
   __DATA_CONST.__const: 0x80
   __DATA_CONST.__objc_classlist: 0x10
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2d8
+  __DATA_CONST.__objc_selrefs: 0x338
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x10
-  __AUTH_CONST.__auth_got: 0xe0
+  __AUTH_CONST.__auth_got: 0xd8
   __AUTH_CONST.__const: 0x1e0
-  __AUTH_CONST.__cfstring: 0xe0
-  __AUTH_CONST.__objc_const: 0x530
-  __DATA.__objc_ivar: 0x34
+  __AUTH_CONST.__cfstring: 0x160
+  __AUTH_CONST.__objc_const: 0x578
+  __DATA.__objc_ivar: 0x3c
   __DATA.__data: 0x240
   __DATA.__bss: 0x10
   __DATA_DIRTY.__objc_data: 0xa0

   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/SystemConfiguration.framework/Versions/A/SystemConfiguration
   - /System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils
+  - /System/Library/PrivateFrameworks/RunningBoardServices.framework/Versions/A/RunningBoardServices
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: C2B20F33-F569-36D3-A324-9D51C3E1385B
-  Functions: 84
-  Symbols:   246
+  UUID: 895E70C6-790D-338C-BD57-4774184992FD
+  Functions: 94
+  Symbols:   275
   CStrings:  0
 
Symbols:
+ -[AudioAccessoryAssetManagementClient _invalidateXPCServiceAssertion]
+ -[AudioAccessoryAssetManagementClient _takeXPCServiceAssertion]
+ -[AudioAccessoryAssetManagementClient _takeXPCServiceAssertion].cold.1
+ -[AudioAccessoryAssetManagementClient _takeXPCServiceAssertion].cold.2
+ -[AudioAccessoryAssetManagementClient _takeXPCServiceAssertion].cold.3
+ -[AudioAccessoryAssetManagementClient _takeXPCServiceAssertion].cold.4
+ -[AudioAccessoryAssetManagementClient _takeXPCServiceAssertion].cold.5
+ -[AudioAccessoryAssetManagementClient _takeXPCServiceAssertion].cold.6
+ -[AudioAccessoryAssetManagementClient pidOfDownloadTranslationAssetsXPCService:]
+ -[AudioAccessoryAssetManagementClient pidOfDownloadTranslationAssetsXPCService:].cold.1
+ OBJC_IVAR_$_AudioAccessoryAssetManagementClient._downloadTranslationAssetsPid
+ OBJC_IVAR_$_AudioAccessoryAssetManagementClient._processAssertion
+ _OBJC_CLASS_$_NSBundle
+ _OBJC_CLASS_$_RBSAssertion
+ _OBJC_CLASS_$_RBSDomainAttribute
+ _OBJC_CLASS_$_RBSProcessHandle
+ _OBJC_CLASS_$_RBSProcessIdentifier
+ _OBJC_CLASS_$_RBSTarget
+ ___block_descriptor_48_e8_32s40bs_e17_v16?0"NSError"8l
+ ___copy_helper_block_e8_32s40b
+ ___stack_chk_fail
+ ___stack_chk_guard
+ __block_literal_global.157
+ __block_literal_global.161
+ __block_literal_global.45
+ __block_literal_global.51
+ __block_literal_global.54
+ _objc_msgSend$_invalidateXPCServiceAssertion
+ _objc_msgSend$_takeXPCServiceAssertion
+ _objc_msgSend$acquireWithError:
+ _objc_msgSend$arrayWithObjects:count:
+ _objc_msgSend$attributeWithDomain:name:
+ _objc_msgSend$bundleIdentifier
+ _objc_msgSend$downloadTranslationAssets:localeIdentifiers:useCellular:showDownloadCompleteNotification:bundleIdentifier:completion:
+ _objc_msgSend$handleForIdentifier:error:
+ _objc_msgSend$identifierWithPid:
+ _objc_msgSend$initWithExplanation:target:attributes:
+ _objc_msgSend$isValid
+ _objc_msgSend$mainBundle
+ _objc_msgSend$targetWithProcessIdentifier:
- __121-[AudioAccessoryAssetManagementClient downloadTranslationAssets:useCellular:showDownloadCompleteNotification:completion:]_block_invoke_2.11
- ___block_descriptor_56_e8_32s40s48bs_e17_v16?0"NSError"8l
- __block_literal_global.133
- __block_literal_global.137
- __block_literal_global.25
- __block_literal_global.30
- __block_literal_global.33
- _dispatch_after
- _dispatch_time
- _objc_msgSend$_killConnection:
- _objc_msgSend$downloadTranslationAssets:localeIdentifiers:useCellular:showDownloadCompleteNotification:completion:

```

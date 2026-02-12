## FeedbackCore

> `/System/iOSSupport/System/Library/PrivateFrameworks/FeedbackCore.framework/Versions/A/FeedbackCore`

```diff

-191.8.1.0.0
-  __TEXT.__text: 0x14293c
+191.13.0.0.0
+  __TEXT.__text: 0x14339c
   __TEXT.__auth_stubs: 0x2c60
-  __TEXT.__objc_methlist: 0xb5f8
-  __TEXT.__const: 0x3684
-  __TEXT.__cstring: 0xc425
-  __TEXT.__oslogstring: 0xa246
+  __TEXT.__objc_methlist: 0xb660
+  __TEXT.__const: 0x3694
+  __TEXT.__cstring: 0xc465
+  __TEXT.__oslogstring: 0xa276
   __TEXT.__gcc_except_tab: 0x1c7c
   __TEXT.__ustring: 0xe6
   __TEXT.__constg_swiftt: 0x1cf0

   __TEXT.__swift5_assocty: 0x2a0
   __TEXT.__swift5_proto: 0x158
   __TEXT.__swift5_types: 0x13c
-  __TEXT.__swift5_capture: 0xcec
+  __TEXT.__swift5_capture: 0xd08
   __TEXT.__swift5_protos: 0x8
-  __TEXT.__unwind_info: 0x4b70
+  __TEXT.__unwind_info: 0x4b98
   __TEXT.__eh_frame: 0x1590
-  __TEXT.__objc_classname: 0x11e1
-  __TEXT.__objc_methname: 0x1d0b3
+  __TEXT.__objc_classname: 0x11e2
+  __TEXT.__objc_methname: 0x1d15c
   __TEXT.__objc_methtype: 0x3dc8
-  __TEXT.__objc_stubs: 0x14c20
-  __DATA_CONST.__got: 0x11a8
+  __TEXT.__objc_stubs: 0x14c80
+  __DATA_CONST.__got: 0x11b0
   __DATA_CONST.__const: 0x3f90
-  __DATA_CONST.__objc_classlist: 0x538
+  __DATA_CONST.__objc_classlist: 0x540
   __DATA_CONST.__objc_catlist: 0xc0
   __DATA_CONST.__objc_protolist: 0x238
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x7540
+  __DATA_CONST.__objc_selrefs: 0x7560
   __DATA_CONST.__objc_protorefs: 0x98
   __DATA_CONST.__objc_superrefs: 0x288
   __DATA_CONST.__objc_arraydata: 0x4d0
   __AUTH_CONST.__auth_got: 0x1640
   __AUTH_CONST.__auth_ptr: 0x880
-  __AUTH_CONST.__const: 0x4700
-  __AUTH_CONST.__cfstring: 0x8ee0
-  __AUTH_CONST.__objc_const: 0x1d598
+  __AUTH_CONST.__const: 0x4778
+  __AUTH_CONST.__cfstring: 0x8f00
+  __AUTH_CONST.__objc_const: 0x1d648
   __AUTH_CONST.__objc_intobj: 0x2e8
   __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH_CONST.__objc_arrayobj: 0x498
-  __AUTH.__objc_data: 0x4e58
-  __AUTH.__data: 0xd50
-  __DATA.__objc_ivar: 0x700
-  __DATA.__data: 0x2ce0
+  __AUTH.__objc_data: 0x4ec8
+  __AUTH.__data: 0xd70
+  __DATA.__objc_ivar: 0x704
+  __DATA.__data: 0x2cf0
   __DATA.__objc_stublist: 0x8
   __DATA.__bss: 0x2ff8
   __DATA.__common: 0x158

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 6A354836-5DEE-3D37-9E17-2B19E69E1A37
-  Functions: 7304
-  Symbols:   11511
+  UUID: 5224DC33-1032-3830-9AF0-4B7B3175D181
+  Functions: 7321
+  Symbols:   11531
   CStrings:  0
 
Symbols:
+ +[FBKLoginManager hasSignedInSystemAccount]
+ -[FBKDeviceDiagnosticsController deConsentTextsForGatheringAttachments]
+ OBJC_IVAR_$_FBKDeviceDiagnosticsController._deConsentTextsForGatheringAttachments
+ _OBJC_CLASS_$_FBKConsentAlertStrings
+ _OBJC_METACLASS_$_FBKConsentAlertStrings
+ __39-[FBKBugFormTableViewController submit]_block_invoke.253
+ __39-[FBKBugFormTableViewController submit]_block_invoke.253.cold.1
+ __39-[FBKBugFormTableViewController submit]_block_invoke.260
+ __42-[FBKBugFormTableViewController legalText]_block_invoke.295
+ __57-[FBKLoginManager loginWithAppleConnectToken:completion:]_block_invoke.91
+ __71-[FBKLoginManager _loginWithUsername:authenticationResults:completion:]_block_invoke.90
+ __75-[FBKBugFormTableViewController alertControllerForDismissWithLaunchAction:]_block_invoke.312
+ __89-[FBKLoginManager autoLoginWithUserID:userName:deviceToken:usesSystemAccount:completion:]_block_invoke.88
+ __89-[FBKLoginManager autoLoginWithUserID:userName:deviceToken:usesSystemAccount:completion:]_block_invoke_2.89
+ __CLASS_METHODS_FBKConsentAlertStrings
+ __CLASS_PROPERTIES_FBKConsentAlertStrings
+ __DATA_FBKConsentAlertStrings
+ __INSTANCE_METHODS_FBKConsentAlertStrings
+ __METACLASS_DATA_FBKConsentAlertStrings
+ __OBJC_$_CLASS_METHODS_FBKLoginManager
+ __block_literal_global.212
+ __block_literal_global.293
+ __block_literal_global.297
+ __block_literal_global.316
+ __block_literal_global.94
+ _objc_msgSend$alertTitle
+ _objc_msgSend$cancelActionTitle
+ _objc_msgSend$submitActionTitle
+ legalText.onceToken.294
- __39-[FBKBugFormTableViewController submit]_block_invoke.255
- __39-[FBKBugFormTableViewController submit]_block_invoke.255.cold.1
- __39-[FBKBugFormTableViewController submit]_block_invoke.264
- __42-[FBKBugFormTableViewController legalText]_block_invoke.297
- __57-[FBKLoginManager loginWithAppleConnectToken:completion:]_block_invoke.85
- __71-[FBKLoginManager _loginWithUsername:authenticationResults:completion:]_block_invoke.84
- __75-[FBKBugFormTableViewController alertControllerForDismissWithLaunchAction:]_block_invoke.316
- __89-[FBKLoginManager autoLoginWithUserID:userName:deviceToken:usesSystemAccount:completion:]_block_invoke.82
- __89-[FBKLoginManager autoLoginWithUserID:userName:deviceToken:usesSystemAccount:completion:]_block_invoke_2.83
- __block_literal_global.205
- __block_literal_global.295
- __block_literal_global.299
- __block_literal_global.318
- __block_literal_global.88
- legalText.onceToken.296

```

## CMContinuityCaptureCore

> `/System/Library/PrivateFrameworks/CMContinuityCaptureCore.framework/Versions/A/CMContinuityCaptureCore`

```diff

-665.81.8.0.0
-  __TEXT.__text: 0x8ae18
+665.101.3.0.0
+  __TEXT.__text: 0x8b3e0
   __TEXT.__auth_stubs: 0xd70
-  __TEXT.__objc_methlist: 0x4c4c
-  __TEXT.__const: 0x368
-  __TEXT.__cstring: 0x761c
-  __TEXT.__gcc_except_tab: 0x2df8
-  __TEXT.__oslogstring: 0xa2e9
-  __TEXT.__unwind_info: 0x1fc0
+  __TEXT.__objc_methlist: 0x4c64
+  __TEXT.__const: 0x370
+  __TEXT.__cstring: 0x7628
+  __TEXT.__gcc_except_tab: 0x2e14
+  __TEXT.__oslogstring: 0xa3ee
+  __TEXT.__unwind_info: 0x2098
   __TEXT.__objc_classname: 0xc2b
-  __TEXT.__objc_methname: 0xbb26
-  __TEXT.__objc_methtype: 0x2668
-  __TEXT.__objc_stubs: 0x8aa0
-  __DATA_CONST.__got: 0x638
+  __TEXT.__objc_methname: 0xbbf9
+  __TEXT.__objc_methtype: 0x2677
+  __TEXT.__objc_stubs: 0x8b60
+  __DATA_CONST.__got: 0x640
   __DATA_CONST.__const: 0x8d0
   __DATA_CONST.__objc_classlist: 0x198
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x118
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2800
+  __DATA_CONST.__objc_selrefs: 0x2830
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x198
   __DATA_CONST.__objc_arraydata: 0x78
   __AUTH_CONST.__auth_got: 0x6c8
   __AUTH_CONST.__const: 0x20d0
-  __AUTH_CONST.__cfstring: 0x4720
-  __AUTH_CONST.__objc_const: 0x8a58
+  __AUTH_CONST.__cfstring: 0x4760
+  __AUTH_CONST.__objc_const: 0x8a78
   __AUTH_CONST.__objc_intobj: 0x468
   __AUTH_CONST.__objc_arrayobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_doubleobj: 0x40
   __AUTH.__objc_data: 0xb90
-  __DATA.__objc_ivar: 0x7d0
+  __DATA.__objc_ivar: 0x7d4
   __DATA.__data: 0xd60
   __DATA.__common: 0x40
   __DATA.__bss: 0xa0

   - /System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils
   - /System/Library/PrivateFrameworks/HID.framework/Versions/A/HID
   - /System/Library/PrivateFrameworks/MobileKeyBag.framework/Versions/A/MobileKeyBag
+  - /System/Library/PrivateFrameworks/ModelManagerServices.framework/Versions/A/ModelManagerServices
   - /System/Library/PrivateFrameworks/PowerLog.framework/Versions/A/PowerLog
   - /System/Library/PrivateFrameworks/RTCReporting.framework/Versions/A/RTCReporting
   - /System/Library/PrivateFrameworks/Rapport.framework/Versions/A/Rapport

   - /System/Library/PrivateFrameworks/TelephonyUtilities.framework/Versions/A/TelephonyUtilities
   - /System/Library/PrivateFrameworks/TimeSync.framework/Versions/A/TimeSync
   - /System/Library/PrivateFrameworks/WiFiPeerToPeer.framework/Versions/A/WiFiPeerToPeer
+  - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 3E69392D-0F20-383B-A2B2-FACEC06BADF9
-  Functions: 2237
-  Symbols:   5589
+  UUID: 33A40CC9-4BE1-377B-8E6F-F98D5F5A9715
+  Functions: 2250
+  Symbols:   5622
   CStrings:  0
 
Symbols:
+ -[CMContinuityCaptureVideoStream _disableBackgroundAIInferenceIfNecessary]
+ -[CMContinuityCaptureVideoStream _disableBackgroundAIInferenceIfNecessary].cold.1
+ -[CMContinuityCaptureVideoStream _enableBackgroundAIInferenceIfNecessary]
+ OBJC_IVAR_$_CMContinuityCaptureVideoStream._modelManagerAssertion
+ _FigCaptureGetModelSpecificName
+ _OBJC_CLASS_$_MMAssertion
+ __74-[CMContinuityCaptureVideoStream _disableBackgroundAIInferenceIfNecessary]_block_invoke.cold.1
+ ___73-[CMContinuityCaptureVideoStream _enableBackgroundAIInferenceIfNecessary]_block_invoke
+ ___74-[CMContinuityCaptureVideoStream _disableBackgroundAIInferenceIfNecessary]_block_invoke
+ _cmccs_isModelManagerAssertionAllowed
+ _objc_msgSend$_disableBackgroundAIInferenceIfNecessary
+ _objc_msgSend$_enableBackgroundAIInferenceIfNecessary
+ _objc_msgSend$acquireWithCompletionHandler:
+ _objc_msgSend$initWithPolicy:description:
+ _objc_msgSend$invalidateWithCompletionHandler:
+ _objc_msgSend$uppercaseString
- _OUTLINED_FUNCTION_28
- _OUTLINED_FUNCTION_29
- _objc_retainAutoreleaseReturnValue

```

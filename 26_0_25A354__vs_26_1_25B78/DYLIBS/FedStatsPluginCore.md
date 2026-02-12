## FedStatsPluginCore

> `/System/Library/PrivateFrameworks/FedStatsPluginCore.framework/Versions/A/FedStatsPluginCore`

```diff

-53.0.0.0.0
-  __TEXT.__text: 0x115dc
+60.0.0.0.0
+  __TEXT.__text: 0x114f0
   __TEXT.__auth_stubs: 0x260
-  __TEXT.__objc_methlist: 0xc3c
+  __TEXT.__objc_methlist: 0xc44
   __TEXT.__const: 0xb0
-  __TEXT.__cstring: 0x20c9
+  __TEXT.__cstring: 0x20d8
   __TEXT.__gcc_except_tab: 0x2c
-  __TEXT.__oslogstring: 0x1136
-  __TEXT.__unwind_info: 0x2f0
+  __TEXT.__oslogstring: 0x1176
+  __TEXT.__unwind_info: 0x2f8
   __TEXT.__objc_classname: 0x3ef
-  __TEXT.__objc_methname: 0x2594
+  __TEXT.__objc_methname: 0x2590
   __TEXT.__objc_methtype: 0x37a
-  __TEXT.__objc_stubs: 0x2080
-  __DATA_CONST.__got: 0x288
+  __TEXT.__objc_stubs: 0x20a0
+  __DATA_CONST.__got: 0x290
   __DATA_CONST.__const: 0xf0
   __DATA_CONST.__objc_classlist: 0xf8
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x980
+  __DATA_CONST.__objc_selrefs: 0x988
   __DATA_CONST.__objc_superrefs: 0xa0
   __DATA_CONST.__objc_arraydata: 0x138
   __AUTH_CONST.__auth_got: 0x140
-  __AUTH_CONST.__const: 0x260
-  __AUTH_CONST.__cfstring: 0x2740
+  __AUTH_CONST.__const: 0x240
+  __AUTH_CONST.__cfstring: 0x2780
   __AUTH_CONST.__objc_const: 0x1f68
   __AUTH_CONST.__objc_arrayobj: 0xc0
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_intobj: 0x18
-  __AUTH.__objc_data: 0x9b0
+  __AUTH.__objc_data: 0x988
   __DATA.__objc_ivar: 0xc8
   __DATA.__data: 0x140
-  __DATA.__bss: 0xb0
+  __DATA.__bss: 0xa8
+  __DATA_DIRTY.__objc_data: 0x28
+  __DATA_DIRTY.__bss: 0x8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreLocation.framework/Versions/A/CoreLocation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Intents.framework/Versions/A/Intents
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
+  - /System/Library/Frameworks/SensitiveContentAnalysis.framework/Versions/A/SensitiveContentAnalysis
   - /System/Library/PrivateFrameworks/BiomeFoundation.framework/Versions/A/BiomeFoundation
   - /System/Library/PrivateFrameworks/BiomeLibrary.framework/Versions/A/BiomeLibrary
   - /System/Library/PrivateFrameworks/BiomeStreams.framework/Versions/A/BiomeStreams

   - /System/Library/PrivateFrameworks/Trial.framework/Versions/A/Trial
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: E3CB68AA-93C1-3D4F-960C-7BD6F20B7457
-  Functions: 304
-  Symbols:   1027
+  UUID: 11C440B6-BF8C-3BDD-815E-739E75FDF889
+  Functions: 305
+  Symbols:   1029
   CStrings:  0
 
Symbols:
+ +[FedStatsPluginCoreConsentCheck checkConsentConfigurationItem:].cold.8
+ +[FedStatsPluginCoreConsentCheckHelper checkCommSafety]
+ _OBJC_CLASS_$_SCAnalyticsConsent
+ __block_literal_global.54
+ __block_literal_global.56
+ __block_literal_global.61
+ __block_literal_global.66
+ __block_literal_global.71
+ _objc_msgSend$checkCommSafety
+ _objc_msgSend$isEnabled
+ sharedInstance.onceToken.380
- ___35-[FedStatsPluginSQL initWithError:]_block_invoke_8
- __block_literal_global.57
- __block_literal_global.62
- __block_literal_global.64
- __block_literal_global.69
- __block_literal_global.74
- __block_literal_global.78
- _objc_msgSend$isThirdPartyAllowedUseCaseID:
- sharedInstance.onceToken.374

```

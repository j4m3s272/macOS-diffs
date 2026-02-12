## HearingModeService_Private

> `/System/Library/PrivateFrameworks/HearingModeService_Private.framework/Versions/A/HearingModeService_Private`

```diff

-30.59.0.3.0
-  __TEXT.__text: 0x14884
+31.10.0.1.0
+  __TEXT.__text: 0x14a48
   __TEXT.__auth_stubs: 0x2f0
-  __TEXT.__objc_methlist: 0xc54
+  __TEXT.__objc_methlist: 0xc64
   __TEXT.__const: 0x86
   __TEXT.__gcc_except_tab: 0x514
-  __TEXT.__cstring: 0x4f47
+  __TEXT.__cstring: 0x5012
   __TEXT.__unwind_info: 0x5f8
   __TEXT.__objc_classname: 0x14d
-  __TEXT.__objc_methname: 0x3615
+  __TEXT.__objc_methname: 0x3679
   __TEXT.__objc_methtype: 0x8ef
-  __TEXT.__objc_stubs: 0x3120
-  __DATA_CONST.__got: 0x1e8
+  __TEXT.__objc_stubs: 0x31a0
+  __DATA_CONST.__got: 0x1f8
   __DATA_CONST.__const: 0x1f0
   __DATA_CONST.__objc_classlist: 0x38
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xe78
+  __DATA_CONST.__objc_selrefs: 0xe98
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x30
   __AUTH_CONST.__auth_got: 0x188

   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/HealthKit.framework/Versions/A/HealthKit
+  - /System/Library/Frameworks/UniformTypeIdentifiers.framework/Versions/A/UniformTypeIdentifiers
   - /System/Library/Frameworks/UserNotifications.framework/Versions/A/UserNotifications
   - /System/Library/PrivateFrameworks/AudioAccessoryServices.framework/Versions/A/AudioAccessoryServices
   - /System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils

   - /System/Library/PrivateFrameworks/ToneLibrary.framework/Versions/A/ToneLibrary
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 843C69BE-748B-30AE-8974-2BC6FF5B6E39
-  Functions: 457
-  Symbols:   1206
+  UUID: 72F1BAD4-9C41-3A4A-B63A-182EABCEBDEE
+  Functions: 460
+  Symbols:   1215
   CStrings:  0
 
Symbols:
+ -[HMOcclusionNotification _deviceIconForProductID:]
+ -[HMOcclusionNotification _deviceIconForProductID:].cold.1
+ -[HMOcclusionNotification _deviceIconForProductID:].cold.2
+ -[HMOcclusionNotification _iconTypeForProductID:]
+ _OBJC_CLASS_$_UNNotificationIcon
+ _OBJC_CLASS_$_UTType
+ _objc_msgSend$_deviceIconForProductID:
+ _objc_msgSend$_iconTypeForProductID:
+ _objc_msgSend$_typeWithBluetoothProductID:vendorID:
+ _objc_msgSend$iconForSystemImageNamed:
+ _objc_msgSend$iconWithUTI:
+ _objc_msgSend$setIcon:
- -[HMOcclusionNotification _getSystemIconName:]
- _objc_msgSend$_getSystemIconName:
- _objc_msgSend$setIconName:

```

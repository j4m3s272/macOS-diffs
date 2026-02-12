## com.apple.AmbientDisplayAgent

> `/System/Library/PrivateFrameworks/AmbientDisplay.framework/Versions/A/XPCServices/com.apple.AmbientDisplayAgent.xpc/Contents/MacOS/com.apple.AmbientDisplayAgent`

```diff

-149.0.0.0.0
-  __TEXT.__text: 0x43a4
-  __TEXT.__auth_stubs: 0xaa0
-  __TEXT.__objc_stubs: 0x1c0
-  __TEXT.__objc_methlist: 0x8c
-  __TEXT.__cstring: 0x3301
-  __TEXT.__objc_methname: 0x203
-  __TEXT.__objc_classname: 0xf
-  __TEXT.__objc_methtype: 0x97
-  __TEXT.__const: 0x1e0
+150.0.0.0.0
+  __TEXT.__text: 0x5164
+  __TEXT.__auth_stubs: 0xb80
+  __TEXT.__objc_stubs: 0x3c0
+  __TEXT.__objc_methlist: 0x1ac
+  __TEXT.__cstring: 0x3f43
+  __TEXT.__objc_methname: 0x6d5
+  __TEXT.__objc_classname: 0x22
+  __TEXT.__objc_methtype: 0xec
+  __TEXT.__const: 0x1e8
   __TEXT.__oslogstring: 0x14
-  __TEXT.__unwind_info: 0x148
-  __DATA_CONST.__auth_got: 0x558
-  __DATA_CONST.__got: 0x88
-  __DATA_CONST.__const: 0x3c0
-  __DATA_CONST.__cfstring: 0x180
-  __DATA_CONST.__objc_classlist: 0x8
+  __TEXT.__unwind_info: 0x180
+  __DATA_CONST.__auth_got: 0x5c8
+  __DATA_CONST.__got: 0x98
+  __DATA_CONST.__const: 0x3f8
+  __DATA_CONST.__cfstring: 0x280
+  __DATA_CONST.__objc_classlist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_superrefs: 0x8
-  __DATA.__objc_const: 0x198
-  __DATA.__objc_selrefs: 0x80
-  __DATA.__objc_ivar: 0x20
-  __DATA.__objc_data: 0x50
+  __DATA_CONST.__objc_superrefs: 0x10
+  __DATA_CONST.__objc_arraydata: 0x48
+  __DATA_CONST.__objc_arrayobj: 0x30
+  __DATA.__objc_const: 0x448
+  __DATA.__objc_selrefs: 0x180
+  __DATA.__objc_ivar: 0x54
+  __DATA.__objc_data: 0xa0
   __DATA.__data: 0xc8
   __DATA.__bss: 0x131
   __DATA.__common: 0x10

   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/PrivateFrameworks/AmbientDisplay.framework/Versions/A/AmbientDisplay
+  - /System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness
   - /System/Library/PrivateFrameworks/DisplayServices.framework/Versions/A/DisplayServices
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: E591EC32-78B3-3712-90A9-578C831ABCC9
-  Functions: 67
-  Symbols:   221
+  UUID: 2069C274-A626-3C55-95D7-8B953422D987
+  Functions: 96
+  Symbols:   248
   CStrings:  0
 
Symbols:
+ OBJC_IVAR_$_BrightnessModule._displayID
+ OBJC_IVAR_$_BrightnessModule._dsClient
+ OBJC_IVAR_$_BrightnessModule._hasALSCompensation
+ OBJC_IVAR_$_BrightnessModule._hasALSReset
+ OBJC_IVAR_$_BrightnessModule._observer
+ _AMBDsetCompensationStateAsync
+ _DisplayServicesCanResetAmbientLight
+ _DisplayServicesGetBrightness
+ _DisplayServicesGetBrightnessIncrement
+ _DisplayServicesHasAmbientLightCompensation
+ _DisplayServicesIsBuiltInDisplay
+ _DisplayServicesRegisterForNotification
+ _DisplayServicesSetBrightnessWithType
+ _DisplayServicesUnregisterForNotification
+ _OBJC_CLASS_$_BrightnessModule
+ _OBJC_CLASS_$_DisplayServicesClient
+ _OBJC_CLASS_$_NSConstantArray
+ _OBJC_CLASS_$_NSNumber
+ _OBJC_METACLASS_$_BrightnessModule
+ _ambientBrightnessChangedCallBack
+ _ambientResetChangedCallBack
+ _compensationEnableable
+ _displayUSBHotplugCallBack
+ _objc_alloc_init
+ _objc_opt_class
+ _objc_opt_isKindOfClass
+ _objc_retainAutorelease
+ _objc_storeStrong
+ _setCompensationStateAndRelatedWork
- _canEnableCompensation
- _setCompensationState

```

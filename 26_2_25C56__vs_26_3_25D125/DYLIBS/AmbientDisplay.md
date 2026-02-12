## AmbientDisplay

> `/System/Library/PrivateFrameworks/AmbientDisplay.framework/Versions/A/AmbientDisplay`

```diff

-149.0.0.0.0
-  __TEXT.__text: 0x1c4f8
-  __TEXT.__auth_stubs: 0xba0
-  __TEXT.__objc_methlist: 0x46c
+150.0.0.0.0
+  __TEXT.__text: 0x1d31c
+  __TEXT.__auth_stubs: 0xc30
+  __TEXT.__objc_methlist: 0x5a4
   __TEXT.__const: 0x908
-  __TEXT.__cstring: 0xcf07
+  __TEXT.__cstring: 0xdbf9
   __TEXT.__gcc_except_tab: 0x18c
   __TEXT.__oslogstring: 0x14
-  __TEXT.__unwind_info: 0x7b8
-  __TEXT.__objc_classname: 0x21
-  __TEXT.__objc_methname: 0xeaf
-  __TEXT.__objc_methtype: 0x29d
-  __TEXT.__objc_stubs: 0xc40
-  __DATA_CONST.__got: 0x168
+  __TEXT.__unwind_info: 0x7e8
+  __TEXT.__objc_classname: 0x34
+  __TEXT.__objc_methname: 0x13b1
+  __TEXT.__objc_methtype: 0x2f7
+  __TEXT.__objc_stubs: 0xec0
+  __DATA_CONST.__got: 0x178
   __DATA_CONST.__const: 0x170
-  __DATA_CONST.__objc_classlist: 0x10
+  __DATA_CONST.__objc_classlist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x370
-  __DATA_CONST.__objc_superrefs: 0x8
-  __DATA_CONST.__objc_arraydata: 0x50
-  __AUTH_CONST.__auth_got: 0x5e8
-  __AUTH_CONST.__const: 0x2a0
-  __AUTH_CONST.__cfstring: 0x5c0
-  __AUTH_CONST.__objc_const: 0x8b0
+  __DATA_CONST.__objc_selrefs: 0x478
+  __DATA_CONST.__objc_superrefs: 0x10
+  __DATA_CONST.__objc_arraydata: 0x98
+  __AUTH_CONST.__auth_got: 0x630
+  __AUTH_CONST.__const: 0x270
+  __AUTH_CONST.__cfstring: 0x6c0
+  __AUTH_CONST.__objc_const: 0xba0
+  __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH.__objc_data: 0xa0
-  __DATA.__objc_ivar: 0xf0
+  __AUTH.__objc_data: 0xf0
+  __DATA.__objc_ivar: 0x12c
   __DATA.__data: 0x120
   __DATA.__common: 0x10
   __DATA.__bss: 0x171

   - /System/Library/Frameworks/CoreVideo.framework/Versions/A/CoreVideo
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
+  - /System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness
   - /System/Library/PrivateFrameworks/DisplayServices.framework/Versions/A/DisplayServices
   - /System/Library/PrivateFrameworks/IOPresentment.framework/Versions/A/IOPresentment
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 4D28F4FF-31A3-3C1B-8C6F-F98A80D33DF3
-  Functions: 560
-  Symbols:   1052
+  UUID: C8D45D4F-5FE8-35C9-B80E-BF9E6758B3B5
+  Functions: 589
+  Symbols:   1132
   CStrings:  0
 
Symbols:
+ -[BrightnessModule .cxx_destruct]
+ -[BrightnessModule _getAutoBrightnessAvailable]
+ -[BrightnessModule _getAutoBrightnessForcedDisabledState]
+ -[BrightnessModule _getBrightnessIncrement]
+ -[BrightnessModule _getBrightnessLockedState]
+ -[BrightnessModule _getBrightnessSetting]
+ -[BrightnessModule _pollToRefreshAutoBrightnessEnabled]
+ -[BrightnessModule activate]
+ -[BrightnessModule autoBrightnessEnabledState]
+ -[BrightnessModule autoBrightnessIsAvailable]
+ -[BrightnessModule autoBrightnessIsForcedDisabled]
+ -[BrightnessModule autoBrightnessState]
+ -[BrightnessModule brightnessIncrement]
+ -[BrightnessModule brightnessIsLocked]
+ -[BrightnessModule brightnessModuleRegisterForNotifications:]
+ -[BrightnessModule brightnessModuleUnregisterForNotifications:]
+ -[BrightnessModule brightnessSetting]
+ -[BrightnessModule deactivate]
+ -[BrightnessModule dealloc]
+ -[BrightnessModule displayIsBuiltIn]
+ -[BrightnessModule initBrightnessModuleWithDisplayID:]
+ -[BrightnessModule setAutoBrightnessEnabledState:]
+ -[BrightnessModule setBrightnessSetting:]
+ -[DeviceGammaContext overridesSearched]
+ -[DeviceGammaContext setCompensationState:]
+ -[DeviceGammaContext setupBrightnessModule]
+ OBJC_IVAR_$_BrightnessModule._autoBrightnessEnabledState
+ OBJC_IVAR_$_BrightnessModule._autoBrightnessIsAvailable
+ OBJC_IVAR_$_BrightnessModule._autoBrightnessIsForcedDisabled
+ OBJC_IVAR_$_BrightnessModule._brightnessIncrement
+ OBJC_IVAR_$_BrightnessModule._brightnessIsLocked
+ OBJC_IVAR_$_BrightnessModule._builtIn
+ OBJC_IVAR_$_BrightnessModule._currentBrightness
+ OBJC_IVAR_$_BrightnessModule._displayID
+ OBJC_IVAR_$_BrightnessModule._dsClient
+ OBJC_IVAR_$_BrightnessModule._hasALSCompensation
+ OBJC_IVAR_$_BrightnessModule._hasALSReset
+ OBJC_IVAR_$_BrightnessModule._observer
+ OBJC_IVAR_$_BrightnessModule._smallestBrightnessIncrement
+ OBJC_IVAR_$_DeviceGammaContext.brightnessModule
+ OBJC_IVAR_$_DeviceGammaContext.overridesSearched
+ _AMBDsetCompensationStateAsync
+ _AMBDwake
+ _DisplayServicesCanResetAmbientLight
+ _DisplayServicesGetBrightness
+ _DisplayServicesGetBrightnessIncrement
+ _DisplayServicesRegisterForNotification
+ _DisplayServicesSetBrightnessWithType
+ _DisplayServicesUnregisterForNotification
+ _OBJC_CLASS_$_BrightnessModule
+ _OBJC_CLASS_$_DisplayServicesClient
+ _OBJC_METACLASS_$_BrightnessModule
+ __OBJC_$_INSTANCE_METHODS_BrightnessModule
+ __OBJC_$_INSTANCE_VARIABLES_BrightnessModule
+ __OBJC_$_PROP_LIST_BrightnessModule
+ __OBJC_CLASS_RO_$_BrightnessModule
+ __OBJC_METACLASS_RO_$_BrightnessModule
+ ___28-[BrightnessModule activate]_block_invoke
+ ___block_descriptor_40_e8_32s_e24_v32?0"NSString"8Q1624l
+ __block_descriptor_tmp.150
+ __block_descriptor_tmp.158
+ _ambientBrightnessChangedCallBack
+ _ambientResetChangedCallBack
+ _compensationEnableable
+ _displayUSBHotplugCallBack
+ _objc_alloc_init
+ _objc_msgSend$_getAutoBrightnessAvailable
+ _objc_msgSend$_getAutoBrightnessForcedDisabledState
+ _objc_msgSend$_getBrightnessIncrement
+ _objc_msgSend$_getBrightnessLockedState
+ _objc_msgSend$_getBrightnessSetting
+ _objc_msgSend$_pollToRefreshAutoBrightnessEnabled
+ _objc_msgSend$activate
+ _objc_msgSend$boolValue
+ _objc_msgSend$brightnessModuleRegisterForNotifications:
+ _objc_msgSend$copyPropertyForKey:andDisplay:
+ _objc_msgSend$description
+ _objc_msgSend$floatValue
+ _objc_msgSend$initBrightnessModuleWithDisplayID:
+ _objc_msgSend$isEqualToString:
+ _objc_msgSend$overridesSearched
+ _objc_msgSend$registerDisplayNotificationCallbackBlock:
+ _objc_msgSend$registerNotificationForKeys:andDisplay:
+ _objc_msgSend$setCompensationState:
+ _objc_msgSend$setupBrightnessModule
+ _objc_msgSend$unregisterDisplayNotificationBlock
+ _objc_msgSend$unregisterNotificationForKeys:andDisplay:
+ _objc_opt_class
+ _objc_opt_isKindOfClass
+ _objc_storeStrong
- -[DeviceGammaContext enableCompensation:]
- _DisplayServicesAmbientLightCompensationEnabled
- __AMBDapplyIntentionFromPreferencesForDisplayID_block_invoke.98
- ___AMBDapplyIntentionFromPreferencesForDisplayID_block_invoke
- __block_descriptor_tmp.101
- __block_descriptor_tmp.121
- __block_descriptor_tmp.162
- __block_descriptor_tmp.170
- _canEnableCompensation
- _objc_msgSend$enableCompensation:

```

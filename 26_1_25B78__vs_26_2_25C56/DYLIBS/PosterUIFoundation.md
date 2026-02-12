## PosterUIFoundation

> `/System/iOSSupport/System/Library/PrivateFrameworks/PosterUIFoundation.framework/Versions/A/PosterUIFoundation`

```diff

-304.1.3.400.0
-  __TEXT.__text: 0x8fe1c
+304.2.6.0.0
+  __TEXT.__text: 0x91818
   __TEXT.__auth_stubs: 0x1b80
-  __TEXT.__objc_methlist: 0xa544
-  __TEXT.__const: 0xc24
+  __TEXT.__objc_methlist: 0xa8e4
+  __TEXT.__const: 0xc04
   __TEXT.__oslogstring: 0x36d1
-  __TEXT.__cstring: 0x5d82
+  __TEXT.__cstring: 0x6032
   __TEXT.__gcc_except_tab: 0x1624
   __TEXT.__dlopen_cstrs: 0x152
   __TEXT.__swift5_typeref: 0x502

   __TEXT.__swift5_proto: 0x24
   __TEXT.__swift5_types: 0x24
   __TEXT.__swift5_capture: 0x10
-  __TEXT.__unwind_info: 0x26e8
-  __TEXT.__objc_classname: 0x1749
-  __TEXT.__objc_methname: 0x18c97
-  __TEXT.__objc_methtype: 0x3e29
-  __TEXT.__objc_stubs: 0x10e00
-  __DATA_CONST.__got: 0xde0
-  __DATA_CONST.__const: 0x2658
-  __DATA_CONST.__objc_classlist: 0x4b8
+  __TEXT.__unwind_info: 0x2710
+  __TEXT.__objc_classname: 0x1813
+  __TEXT.__objc_methname: 0x19305
+  __TEXT.__objc_methtype: 0x3e83
+  __TEXT.__objc_stubs: 0x11600
+  __DATA_CONST.__got: 0xe20
+  __DATA_CONST.__const: 0x2648
+  __DATA_CONST.__objc_classlist: 0x4e8
   __DATA_CONST.__objc_catlist: 0xc0
-  __DATA_CONST.__objc_protolist: 0x1b8
+  __DATA_CONST.__objc_protolist: 0x1c0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x55d8
+  __DATA_CONST.__objc_selrefs: 0x5810
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0x3f0
+  __DATA_CONST.__objc_superrefs: 0x410
   __DATA_CONST.__objc_arraydata: 0x1b0
   __AUTH_CONST.__auth_got: 0xdd0
-  __AUTH_CONST.__auth_ptr: 0x1c0
+  __AUTH_CONST.__auth_ptr: 0x1c8
   __AUTH_CONST.__const: 0xf80
-  __AUTH_CONST.__cfstring: 0x6840
-  __AUTH_CONST.__objc_const: 0x1d928
+  __AUTH_CONST.__cfstring: 0x70c0
+  __AUTH_CONST.__objc_const: 0x1e580
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_intobj: 0x318
   __AUTH_CONST.__objc_doubleobj: 0x2b0
   __AUTH_CONST.__objc_arrayobj: 0xa8
-  __AUTH_CONST.__objc_floatobj: 0x20
-  __AUTH.__objc_data: 0x2190
+  __AUTH.__objc_data: 0x2370
   __AUTH.__data: 0x110
-  __DATA.__objc_ivar: 0xb68
-  __DATA.__data: 0x16c0
+  __DATA.__objc_ivar: 0xbd4
+  __DATA.__data: 0x1720
   __DATA.__bss: 0x7f0
   __DATA.__common: 0x18
   __DATA_DIRTY.__objc_data: 0xd70

   - /System/Library/PrivateFrameworks/MaterialKit.framework/Versions/A/MaterialKit
   - /System/Library/PrivateFrameworks/PosterFoundation.framework/Versions/A/PosterFoundation
   - /System/Library/PrivateFrameworks/PosterFuturesKit.framework/Versions/A/PosterFuturesKit
+  - /System/Library/PrivateFrameworks/PrototypeTools.framework/Versions/A/PrototypeTools
   - /System/Library/PrivateFrameworks/RunningBoardServices.framework/Versions/A/RunningBoardServices
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /System/Library/PrivateFrameworks/UIKitServices.framework/Versions/A/UIKitServices

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 184334A0-348D-387F-A7AC-4590D0AAFA78
-  Functions: 3878
-  Symbols:   10159
+  UUID: EDFA410F-8DF4-3E55-9C2A-310822624B3C
+  Functions: 3945
+  Symbols:   10375
   CStrings:  0
 
Symbols:
+ +[PUIIconTintingLuminanceSettings settingsControllerModule]
+ +[PUIIconTintingSettings settingsControllerModule]
+ +[PUIPosterDomain domainGroupName]
+ +[PUIPosterDomain domainName]
+ +[PUIPosterDomain rootSettingsClass]
+ +[PUIPosterDomain rootSettings]
+ +[PUIPosterPrototypeSettings settingsControllerModule]
+ +[_PUIStyleBrightnessClampingColorTransformer transformedColorForColor:]
+ +[_PUIStyleIdentityColorTransformer transformedColorForColor:]
+ -[PUIIconTintingLuminanceSettings maxBrightness]
+ -[PUIIconTintingLuminanceSettings maxLuminance]
+ -[PUIIconTintingLuminanceSettings minBrightness]
+ -[PUIIconTintingLuminanceSettings minLuminance]
+ -[PUIIconTintingLuminanceSettings setDefaultValues]
+ -[PUIIconTintingLuminanceSettings setMaxBrightness:]
+ -[PUIIconTintingLuminanceSettings setMaxLuminance:]
+ -[PUIIconTintingLuminanceSettings setMinBrightness:]
+ -[PUIIconTintingLuminanceSettings setMinLuminance:]
+ -[PUIIconTintingSettings blueB]
+ -[PUIIconTintingSettings blueG]
+ -[PUIIconTintingSettings blueR]
+ -[PUIIconTintingSettings cyanB]
+ -[PUIIconTintingSettings cyanG]
+ -[PUIIconTintingSettings cyanR]
+ -[PUIIconTintingSettings greenB]
+ -[PUIIconTintingSettings greenG]
+ -[PUIIconTintingSettings greenR]
+ -[PUIIconTintingSettings purpleB]
+ -[PUIIconTintingSettings purpleG]
+ -[PUIIconTintingSettings purpleR]
+ -[PUIIconTintingSettings red2B]
+ -[PUIIconTintingSettings red2G]
+ -[PUIIconTintingSettings red2R]
+ -[PUIIconTintingSettings redB]
+ -[PUIIconTintingSettings redG]
+ -[PUIIconTintingSettings redR]
+ -[PUIIconTintingSettings setBlueB:]
+ -[PUIIconTintingSettings setBlueG:]
+ -[PUIIconTintingSettings setBlueR:]
+ -[PUIIconTintingSettings setCyanB:]
+ -[PUIIconTintingSettings setCyanG:]
+ -[PUIIconTintingSettings setCyanR:]
+ -[PUIIconTintingSettings setDefaultValues]
+ -[PUIIconTintingSettings setGreenB:]
+ -[PUIIconTintingSettings setGreenG:]
+ -[PUIIconTintingSettings setGreenR:]
+ -[PUIIconTintingSettings setPurpleB:]
+ -[PUIIconTintingSettings setPurpleG:]
+ -[PUIIconTintingSettings setPurpleR:]
+ -[PUIIconTintingSettings setRed2B:]
+ -[PUIIconTintingSettings setRed2G:]
+ -[PUIIconTintingSettings setRed2R:]
+ -[PUIIconTintingSettings setRedB:]
+ -[PUIIconTintingSettings setRedG:]
+ -[PUIIconTintingSettings setRedR:]
+ -[PUIIconTintingSettings setYellowB:]
+ -[PUIIconTintingSettings setYellowG:]
+ -[PUIIconTintingSettings setYellowR:]
+ -[PUIIconTintingSettings yellowB]
+ -[PUIIconTintingSettings yellowG]
+ -[PUIIconTintingSettings yellowR]
+ -[PUIPosterPrototypeSettings .cxx_destruct]
+ -[PUIPosterPrototypeSettings iconTintingLuminanceSettings]
+ -[PUIPosterPrototypeSettings iconTintingSettings]
+ -[PUIPosterPrototypeSettings setDefaultValues]
+ -[PUIPosterPrototypeSettings setIconTintingLuminanceSettings:]
+ -[PUIPosterPrototypeSettings setIconTintingSettings:]
+ OBJC_IVAR_$_PUIIconTintingLuminanceSettings._maxBrightness
+ OBJC_IVAR_$_PUIIconTintingLuminanceSettings._maxLuminance
+ OBJC_IVAR_$_PUIIconTintingLuminanceSettings._minBrightness
+ OBJC_IVAR_$_PUIIconTintingLuminanceSettings._minLuminance
+ OBJC_IVAR_$_PUIIconTintingSettings._blueB
+ OBJC_IVAR_$_PUIIconTintingSettings._blueG
+ OBJC_IVAR_$_PUIIconTintingSettings._blueR
+ OBJC_IVAR_$_PUIIconTintingSettings._cyanB
+ OBJC_IVAR_$_PUIIconTintingSettings._cyanG
+ OBJC_IVAR_$_PUIIconTintingSettings._cyanR
+ OBJC_IVAR_$_PUIIconTintingSettings._greenB
+ OBJC_IVAR_$_PUIIconTintingSettings._greenG
+ OBJC_IVAR_$_PUIIconTintingSettings._greenR
+ OBJC_IVAR_$_PUIIconTintingSettings._purpleB
+ OBJC_IVAR_$_PUIIconTintingSettings._purpleG
+ OBJC_IVAR_$_PUIIconTintingSettings._purpleR
+ OBJC_IVAR_$_PUIIconTintingSettings._red2B
+ OBJC_IVAR_$_PUIIconTintingSettings._red2G
+ OBJC_IVAR_$_PUIIconTintingSettings._red2R
+ OBJC_IVAR_$_PUIIconTintingSettings._redB
+ OBJC_IVAR_$_PUIIconTintingSettings._redG
+ OBJC_IVAR_$_PUIIconTintingSettings._redR
+ OBJC_IVAR_$_PUIIconTintingSettings._yellowB
+ OBJC_IVAR_$_PUIIconTintingSettings._yellowG
+ OBJC_IVAR_$_PUIIconTintingSettings._yellowR
+ OBJC_IVAR_$_PUIPosterPrototypeSettings._iconTintingLuminanceSettings
+ OBJC_IVAR_$_PUIPosterPrototypeSettings._iconTintingSettings
+ _OBJC_CLASS_$_PTButtonRow
+ _OBJC_CLASS_$_PTDomain
+ _OBJC_CLASS_$_PTDrillDownRow
+ _OBJC_CLASS_$_PTEditFloatRow
+ _OBJC_CLASS_$_PTModule
+ _OBJC_CLASS_$_PTRestoreDefaultSettingsRowAction
+ _OBJC_CLASS_$_PTSettings
+ _OBJC_CLASS_$_PUIIconTintingLuminanceSettings
+ _OBJC_CLASS_$_PUIIconTintingSettings
+ _OBJC_CLASS_$_PUIPosterDomain
+ _OBJC_CLASS_$_PUIPosterPrototypeSettings
+ _OBJC_CLASS_$__PUIStyleBrightnessClampingColorTransformer
+ _OBJC_CLASS_$__PUIStyleIdentityColorTransformer
+ _OBJC_METACLASS_$_PTDomain
+ _OBJC_METACLASS_$_PTSettings
+ _OBJC_METACLASS_$_PUIIconTintingLuminanceSettings
+ _OBJC_METACLASS_$_PUIIconTintingSettings
+ _OBJC_METACLASS_$_PUIPosterDomain
+ _OBJC_METACLASS_$_PUIPosterPrototypeSettings
+ _OBJC_METACLASS_$__PUIStyleBrightnessClampingColorTransformer
+ _OBJC_METACLASS_$__PUIStyleIdentityColorTransformer
+ __OBJC_$_CLASS_METHODS_PUIIconTintingLuminanceSettings
+ __OBJC_$_CLASS_METHODS_PUIIconTintingSettings
+ __OBJC_$_CLASS_METHODS_PUIPosterDomain
+ __OBJC_$_CLASS_METHODS_PUIPosterPrototypeSettings
+ __OBJC_$_CLASS_METHODS__PUIStyleBrightnessClampingColorTransformer
+ __OBJC_$_CLASS_METHODS__PUIStyleIdentityColorTransformer
+ __OBJC_$_INSTANCE_METHODS_PUIIconTintingLuminanceSettings
+ __OBJC_$_INSTANCE_METHODS_PUIIconTintingSettings
+ __OBJC_$_INSTANCE_METHODS_PUIPosterPrototypeSettings
+ __OBJC_$_INSTANCE_VARIABLES_PUIIconTintingLuminanceSettings
+ __OBJC_$_INSTANCE_VARIABLES_PUIIconTintingSettings
+ __OBJC_$_INSTANCE_VARIABLES_PUIPosterPrototypeSettings
+ __OBJC_$_PROP_LIST_PUIIconTintingLuminanceSettings
+ __OBJC_$_PROP_LIST_PUIIconTintingSettings
+ __OBJC_$_PROP_LIST_PUIPosterPrototypeSettings
+ __OBJC_$_PROP_LIST__PUIStyleBrightnessClampingColorTransformer
+ __OBJC_$_PROP_LIST__PUIStyleIdentityColorTransformer
+ __OBJC_$_PROTOCOL_CLASS_METHODS__PUIStyleColorTransformer
+ __OBJC_$_PROTOCOL_METHOD_TYPES__PUIStyleColorTransformer
+ __OBJC_$_PROTOCOL_REFS__PUIStyleColorTransformer
+ __OBJC_CLASS_PROTOCOLS_$__PUIStyleBrightnessClampingColorTransformer
+ __OBJC_CLASS_PROTOCOLS_$__PUIStyleIdentityColorTransformer
+ __OBJC_CLASS_RO_$_PUIIconTintingLuminanceSettings
+ __OBJC_CLASS_RO_$_PUIIconTintingSettings
+ __OBJC_CLASS_RO_$_PUIPosterDomain
+ __OBJC_CLASS_RO_$_PUIPosterPrototypeSettings
+ __OBJC_CLASS_RO_$__PUIStyleBrightnessClampingColorTransformer
+ __OBJC_CLASS_RO_$__PUIStyleIdentityColorTransformer
+ __OBJC_LABEL_PROTOCOL_$__PUIStyleColorTransformer
+ __OBJC_METACLASS_RO_$_PUIIconTintingLuminanceSettings
+ __OBJC_METACLASS_RO_$_PUIIconTintingSettings
+ __OBJC_METACLASS_RO_$_PUIPosterDomain
+ __OBJC_METACLASS_RO_$_PUIPosterPrototypeSettings
+ __OBJC_METACLASS_RO_$__PUIStyleBrightnessClampingColorTransformer
+ __OBJC_METACLASS_RO_$__PUIStyleIdentityColorTransformer
+ __OBJC_PROTOCOL_$__PUIStyleColorTransformer
+ __block_literal_global.314
+ _objc_msgSend$action
+ _objc_msgSend$between:and:
+ _objc_msgSend$blueB
+ _objc_msgSend$blueG
+ _objc_msgSend$blueR
+ _objc_msgSend$cyanB
+ _objc_msgSend$cyanG
+ _objc_msgSend$cyanR
+ _objc_msgSend$greenB
+ _objc_msgSend$greenG
+ _objc_msgSend$greenR
+ _objc_msgSend$iconTintingLuminanceSettings
+ _objc_msgSend$iconTintingSettings
+ _objc_msgSend$maxBrightness
+ _objc_msgSend$maxLuminance
+ _objc_msgSend$minBrightness
+ _objc_msgSend$minLuminance
+ _objc_msgSend$moduleWithTitle:contents:
+ _objc_msgSend$precision:
+ _objc_msgSend$purpleB
+ _objc_msgSend$purpleG
+ _objc_msgSend$purpleR
+ _objc_msgSend$red2B
+ _objc_msgSend$red2G
+ _objc_msgSend$red2R
+ _objc_msgSend$redB
+ _objc_msgSend$redG
+ _objc_msgSend$redR
+ _objc_msgSend$rootSettings
+ _objc_msgSend$rowWithTitle:action:
+ _objc_msgSend$rowWithTitle:childSettingsKeyPath:
+ _objc_msgSend$rowWithTitle:valueKeyPath:
+ _objc_msgSend$sectionWithRows:
+ _objc_msgSend$sectionWithRows:title:
+ _objc_msgSend$setBlueB:
+ _objc_msgSend$setBlueG:
+ _objc_msgSend$setBlueR:
+ _objc_msgSend$setCyanB:
+ _objc_msgSend$setCyanG:
+ _objc_msgSend$setCyanR:
+ _objc_msgSend$setGreenB:
+ _objc_msgSend$setGreenG:
+ _objc_msgSend$setGreenR:
+ _objc_msgSend$setInterpolations:
+ _objc_msgSend$setMaxBrightness:
+ _objc_msgSend$setMaxLuminance:
+ _objc_msgSend$setMinBrightness:
+ _objc_msgSend$setMinLuminance:
+ _objc_msgSend$setPurpleB:
+ _objc_msgSend$setPurpleG:
+ _objc_msgSend$setPurpleR:
+ _objc_msgSend$setRed2B:
+ _objc_msgSend$setRed2G:
+ _objc_msgSend$setRed2R:
+ _objc_msgSend$setRedB:
+ _objc_msgSend$setRedG:
+ _objc_msgSend$setRedR:
+ _objc_msgSend$setYellowB:
+ _objc_msgSend$setYellowG:
+ _objc_msgSend$setYellowR:
+ _objc_msgSend$transformedColorForColor:
+ _objc_msgSend$yellowB
+ _objc_msgSend$yellowG
+ _objc_msgSend$yellowR
- _OBJC_CLASS_$_NSConstantFloatNumber
- __block_literal_global.18
- __block_literal_global.313
- _kDefaultMaxLuminanceValue
- _kDefaultMinLuminanceValue

```

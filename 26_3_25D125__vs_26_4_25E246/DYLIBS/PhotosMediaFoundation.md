## PhotosMediaFoundation

> `/System/iOSSupport/System/Library/PrivateFrameworks/PhotosMediaFoundation.framework/Versions/A/PhotosMediaFoundation`

```diff

-831.0.104.0.0
-  __TEXT.__text: 0x1eb8
-  __TEXT.__auth_stubs: 0x3f0
-  __TEXT.__objc_methlist: 0x2b4
+841.0.101.0.0
+  __TEXT.__text: 0x21a4
+  __TEXT.__auth_stubs: 0x3b0
+  __TEXT.__objc_methlist: 0x2cc
   __TEXT.__swift5_typeref: 0x2b
   __TEXT.__const: 0xb8
   __TEXT.__swift5_reflstr: 0x9

   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_proto: 0x8
   __TEXT.__swift5_types: 0x4
-  __TEXT.__gcc_except_tab: 0x98
-  __TEXT.__cstring: 0x2a7
+  __TEXT.__gcc_except_tab: 0xa4
+  __TEXT.__cstring: 0x2d3
   __TEXT.__oslogstring: 0x1a2
   __TEXT.__unwind_info: 0x150
   __TEXT.__objc_classname: 0x149
-  __TEXT.__objc_methname: 0x73e
+  __TEXT.__objc_methname: 0x7c5
   __TEXT.__objc_methtype: 0x242
-  __TEXT.__objc_stubs: 0x560
-  __DATA_CONST.__got: 0x98
-  __DATA_CONST.__const: 0x1e8
+  __TEXT.__objc_stubs: 0x5e0
+  __DATA_CONST.__got: 0xa0
+  __DATA_CONST.__const: 0x260
   __DATA_CONST.__objc_classlist: 0x28
-  __DATA_CONST.__objc_catlist: 0x8
+  __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1b0
+  __DATA_CONST.__objc_selrefs: 0x1d8
   __DATA_CONST.__objc_superrefs: 0x20
-  __AUTH_CONST.__auth_got: 0x208
+  __AUTH_CONST.__auth_got: 0x1e8
   __AUTH_CONST.__auth_ptr: 0x30
   __AUTH_CONST.__const: 0xd8
   __AUTH_CONST.__cfstring: 0x180
-  __AUTH_CONST.__objc_const: 0x690
+  __AUTH_CONST.__objc_const: 0x6d0
   __AUTH.__objc_data: 0x50
   __DATA.__objc_ivar: 0x34
   __DATA.__data: 0x198

   - /System/Library/PrivateFrameworks/PhotoLibraryServicesCore.framework/Versions/A/PhotoLibraryServicesCore
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
+  - /usr/lib/swift/libswiftAVFoundation.dylib
   - /usr/lib/swift/libswiftCore.dylib
+  - /usr/lib/swift/libswiftCoreAudio.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
+  - /usr/lib/swift/libswiftCoreImage.dylib
+  - /usr/lib/swift/libswiftCoreMIDI.dylib
+  - /usr/lib/swift/libswiftCoreMedia.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftMetal.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftQuartzCore.dylib
+  - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
-  UUID: A052D99E-9AD6-3C7B-AAE4-F30C5DEE123B
-  Functions: 65
-  Symbols:   308
+  - /usr/lib/swift/libswiftos.dylib
+  - /usr/lib/swift/libswiftsimd.dylib
+  UUID: DD4C3581-1B14-3A51-A08E-4ACEF5E2C355
+  Functions: 67
+  Symbols:   335
   CStrings:  0
 
Symbols:
+ -[AVPlayerItem(PhotosMediaFoundation) queryHasCaptionsWithCompletion:]
+ _AVMediaCharacteristicLegible
+ _OBJC_CLASS_$_AVPlayerItem
+ __OBJC_$_CATEGORY_AVPlayerItem_$_PhotosMediaFoundation
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_AVPlayerItem_$_PhotosMediaFoundation
+ ___70-[AVPlayerItem(PhotosMediaFoundation) queryHasCaptionsWithCompletion:]_block_invoke
+ ___block_descriptor_40_e8_32bs_e43_v24?0"AVMediaSelectionGroup"8"NSError"16ls32l8
+ __swift_FORCE_LOAD_$_swiftAVFoundation
+ __swift_FORCE_LOAD_$_swiftAVFoundation_$_PhotosMediaFoundation
+ __swift_FORCE_LOAD_$_swiftCoreAudio
+ __swift_FORCE_LOAD_$_swiftCoreAudio_$_PhotosMediaFoundation
+ __swift_FORCE_LOAD_$_swiftCoreImage
+ __swift_FORCE_LOAD_$_swiftCoreImage_$_PhotosMediaFoundation
+ __swift_FORCE_LOAD_$_swiftCoreMIDI
+ __swift_FORCE_LOAD_$_swiftCoreMIDI_$_PhotosMediaFoundation
+ __swift_FORCE_LOAD_$_swiftCoreMedia
+ __swift_FORCE_LOAD_$_swiftCoreMedia_$_PhotosMediaFoundation
+ __swift_FORCE_LOAD_$_swiftMetal
+ __swift_FORCE_LOAD_$_swiftMetal_$_PhotosMediaFoundation
+ __swift_FORCE_LOAD_$_swiftQuartzCore
+ __swift_FORCE_LOAD_$_swiftQuartzCore_$_PhotosMediaFoundation
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers_$_PhotosMediaFoundation
+ __swift_FORCE_LOAD_$_swiftos
+ __swift_FORCE_LOAD_$_swiftos_$_PhotosMediaFoundation
+ __swift_FORCE_LOAD_$_swiftsimd
+ __swift_FORCE_LOAD_$_swiftsimd_$_PhotosMediaFoundation
+ _objc_msgSend$asset
+ _objc_msgSend$hasMediaCharacteristic:
+ _objc_msgSend$loadMediaSelectionGroupForMediaCharacteristic:completionHandler:
+ _objc_msgSend$options
+ _objc_retain_x23
+ _objc_retain_x24
+ _objc_retain_x26
- _objc_claimAutoreleasedReturnValue
- _objc_retain
- _objc_retainAutoreleaseReturnValue
- _objc_retain_x1
- _objc_retain_x2
- _objc_retain_x3
- _objc_retain_x8

```

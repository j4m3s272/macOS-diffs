## diagnosticspushd

> `/usr/libexec/diagnosticspushd`

```diff

-24.0.0.0.0
-  __TEXT.__text: 0xd70c
-  __TEXT.__auth_stubs: 0x960
-  __TEXT.__objc_stubs: 0x60
+27.0.0.0.0
+  __TEXT.__text: 0xebd8
+  __TEXT.__auth_stubs: 0x9c0
+  __TEXT.__objc_stubs: 0x480
   __TEXT.__objc_methlist: 0x24c
-  __TEXT.__const: 0x1020
+  __TEXT.__const: 0x1030
   __TEXT.__oslogstring: 0x46d
-  __TEXT.__cstring: 0x478
-  __TEXT.__objc_methname: 0x5fd
+  __TEXT.__objc_classname: 0x108
+  __TEXT.__objc_methname: 0x6b0
+  __TEXT.__objc_methtype: 0x418
   __TEXT.__constg_swiftt: 0x330
-  __TEXT.__swift5_typeref: 0x30b
+  __TEXT.__swift5_typeref: 0x329
   __TEXT.__swift5_reflstr: 0x1cb
-  __TEXT.__swift5_fieldmd: 0x3e8
+  __TEXT.__swift5_fieldmd: 0x3f4
+  __TEXT.__cstring: 0x241
+  __TEXT.__swift5_capture: 0x88
   __TEXT.__swift5_types: 0x58
-  __TEXT.__objc_classname: 0x1f
-  __TEXT.__objc_methtype: 0x342
   __TEXT.__swift5_assocty: 0xd8
   __TEXT.__swift5_proto: 0xe4
-  __TEXT.__swift5_capture: 0x70
   __TEXT.__swift_as_entry: 0xc
   __TEXT.__swift_as_ret: 0x14
-  __TEXT.__unwind_info: 0x4c0
-  __TEXT.__eh_frame: 0x610
-  __DATA_CONST.__auth_got: 0x4b8
-  __DATA_CONST.__got: 0x148
-  __DATA_CONST.__auth_ptr: 0x140
-  __DATA_CONST.__const: 0xe38
+  __TEXT.__unwind_info: 0x4b8
+  __TEXT.__eh_frame: 0x5e8
+  __DATA_CONST.__auth_got: 0x4e8
+  __DATA_CONST.__got: 0x160
+  __DATA_CONST.__auth_ptr: 0x168
+  __DATA_CONST.__const: 0xe69
   __DATA_CONST.__objc_classlist: 0x30
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x10
-  __DATA.__objc_const: 0x538
-  __DATA.__objc_selrefs: 0x218
-  __DATA.__objc_data: 0x178
-  __DATA.__data: 0x6d0
+  __DATA.__objc_const: 0x558
+  __DATA.__objc_selrefs: 0x230
+  __DATA.__objc_data: 0x180
+  __DATA.__data: 0x6f0
   __DATA.__common: 0x90
   __DATA.__bss: 0x1c80
+  - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
+  - /System/Library/Frameworks/Combine.framework/Versions/A/Combine
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  - /usr/lib/swift/libswiftCompression.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreAudio.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
+  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftCoreMIDI.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftMetal.dylib
+  - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftQuartzCore.dylib
+  - /usr/lib/swift/libswiftSpatial.dylib
   - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: A7BB5C61-20D4-3F47-AFB7-E727C328366B
-  Functions: 397
-  Symbols:   259
+  UUID: 24E535D6-A115-3A2D-8B98-9D5197E845E2
+  Functions: 399
+  Symbols:   273
   CStrings:  0
 
Symbols:
+ _$s10Foundation12NotificationV8userInfoSDys11AnyHashableVypGSgvg
+ _$s7Combine14AnyCancellableCMn
+ _$s7Combine9PublisherPAAs5NeverO7FailureRtzrlE4sink12receiveValueAA14AnyCancellableCy6OutputQzc_tF
+ _$sSo20NSNotificationCenterC10FoundationE9PublisherV7CombineAdCMc
+ _$sSo20NSNotificationCenterC10FoundationE9PublisherVMa
+ _$sSo20NSNotificationCenterC10FoundationE9publisher3for6objectAbCE9PublisherVSo0A4Namea_yXlSgtF
+ _$ss11AnyHashableV13_rawHashValue4seedS2i_tF
+ _$ss11AnyHashableV2eeoiySbAB_ABtFZ
+ _$ss11AnyHashableVyABxcSHRzlufC
+ _NSWorkspaceDidLaunchApplicationNotification
+ _OBJC_CLASS_$_NSWorkspace
+ __swift_FORCE_LOAD_$_swiftCoreImage
+ __swift_FORCE_LOAD_$_swiftOSLog
+ __swift_FORCE_LOAD_$_swiftSpatial
+ _swift_bridgeObjectRelease_n
- __swift_FORCE_LOAD_$_swiftCompression

```

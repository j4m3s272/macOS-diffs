## LoginUIKit

> `/System/Library/PrivateFrameworks/LoginUIKit.framework/Versions/A/LoginUIKit`

```diff

-398.1.4.0.0
-  __TEXT.__text: 0xa12d4
-  __TEXT.__auth_stubs: 0x2140
-  __TEXT.__objc_methlist: 0xa3d0
-  __TEXT.__const: 0x10f6
-  __TEXT.__cstring: 0x93fd
-  __TEXT.__gcc_except_tab: 0x10f0
+398.4.1.0.0
+  __TEXT.__text: 0xa331c
+  __TEXT.__auth_stubs: 0x2200
+  __TEXT.__objc_methlist: 0xa408
+  __TEXT.__const: 0x1116
+  __TEXT.__cstring: 0x8f9d
+  __TEXT.__gcc_except_tab: 0xe58
   __TEXT.__dlopen_cstrs: 0x2e4
   __TEXT.__ustring: 0x3a
-  __TEXT.__oslogstring: 0x5d1
+  __TEXT.__oslogstring: 0x5f1
   __TEXT.__swift5_typeref: 0x4ae
   __TEXT.__constg_swiftt: 0x3f8
   __TEXT.__swift5_builtin: 0x14

   __TEXT.__swift5_reflstr: 0xdd
   __TEXT.__swift5_assocty: 0x48
   __TEXT.__swift5_proto: 0x24
-  __TEXT.__unwind_info: 0x2a38
-  __TEXT.__eh_frame: 0xca8
-  __TEXT.__objc_classname: 0x12d1
-  __TEXT.__objc_methname: 0x16029
-  __TEXT.__objc_methtype: 0x2ddb
-  __TEXT.__objc_stubs: 0xf3e0
-  __DATA_CONST.__got: 0x1138
+  __TEXT.__unwind_info: 0x2a60
+  __TEXT.__eh_frame: 0xcb0
+  __TEXT.__objc_classname: 0x13da
+  __TEXT.__objc_methname: 0x162f0
+  __TEXT.__objc_methtype: 0x2f21
+  __TEXT.__objc_stubs: 0xf7a0
+  __DATA_CONST.__got: 0x1148
   __DATA_CONST.__const: 0x880
   __DATA_CONST.__objc_classlist: 0x598
   __DATA_CONST.__objc_catlist: 0x60
   __DATA_CONST.__objc_protolist: 0xf0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5ac0
+  __DATA_CONST.__objc_selrefs: 0x5af0
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x4d0
   __DATA_CONST.__objc_arraydata: 0x198
-  __AUTH_CONST.__auth_got: 0x10b0
-  __AUTH_CONST.__auth_ptr: 0x1e8
-  __AUTH_CONST.__const: 0x1fa8
+  __AUTH_CONST.__auth_got: 0x1110
+  __AUTH_CONST.__auth_ptr: 0x1f0
+  __AUTH_CONST.__const: 0x1fe8
   __AUTH_CONST.__cfstring: 0x81a0
-  __AUTH_CONST.__objc_const: 0x102c8
+  __AUTH_CONST.__objc_const: 0x102f8
   __AUTH_CONST.__objc_intobj: 0x198
   __AUTH_CONST.__objc_arrayobj: 0x1b0
   __AUTH_CONST.__objc_doubleobj: 0x80
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0x3598
   __AUTH.__data: 0x368
-  __DATA.__objc_ivar: 0xa94
-  __DATA.__data: 0xed8
+  __DATA.__objc_ivar: 0xa98
+  __DATA.__data: 0xee0
   __DATA.__bss: 0xaf0
-  __DATA.__common: 0xb0
+  __DATA.__common: 0xc8
   __DATA_DIRTY.__objc_data: 0x378
   __DATA_DIRTY.__data: 0x28
   __DATA_DIRTY.__bss: 0x48

   - /System/Library/Frameworks/QuartzCore.framework/Versions/A/QuartzCore
   - /System/Library/Frameworks/SwiftUI.framework/Versions/A/SwiftUI
   - /System/Library/Frameworks/UniformTypeIdentifiers.framework/Versions/A/UniformTypeIdentifiers
+  - /System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils
   - /System/Library/PrivateFrameworks/CoreWLANKit.framework/Versions/A/CoreWLANKit
   - /System/Library/PrivateFrameworks/DiskManagement.framework/Versions/A/DiskManagement
   - /System/Library/PrivateFrameworks/IOMobileFramebuffer.framework/Versions/A/IOMobileFramebuffer

   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 9F821C1C-E354-37C7-A50E-CF84C2711684
-  Functions: 4181
-  Symbols:   9327
+  UUID: 94066A9F-89B5-322D-B92C-24D63D514031
+  Functions: 4219
+  Symbols:   9400
   CStrings:  0
 
Symbols:
+ -[LUI2UserCollectionViewController _beginWatchForUserAttributeChanges]
+ -[LUI2UserCollectionViewController _endWatchForUserAttributeChanges]
+ -[LUI2UserCollectionViewController _userUpdated:]
+ -[LUI2UserCollectionViewController setWatchingForUserAttributeChanges:]
+ -[LUI2UserCollectionViewController watchingForUserAttributeChanges]
+ GCC_except_table123
+ GCC_except_table62
+ OBJC_IVAR_$_LUI2UserCollectionViewController._watchingForUserAttributeChanges
+ _IsAppleInternalBuild
+ _MGCopyMultipleAnswers
+ _OUTLINED_FUNCTION_60
+ _OUTLINED_FUNCTION_61
+ _OUTLINED_FUNCTION_62
+ _OUTLINED_FUNCTION_63
+ _OUTLINED_FUNCTION_64
+ __43-[LUI2UserCollectionViewController dealloc]_block_invoke.279
+ __MergedGlobals
+ ___49-[LUI2UserCollectionViewController _userUpdated:]_block_invoke
+ _objc_claimAutoreleasedReturnValue
+ _objc_msgSend$_beginWatchForUserAttributeChanges
+ _objc_msgSend$_endWatchForUserAttributeChanges
+ _objc_msgSend$apfsVolumeGroupUUID
+ _objc_msgSend$container
+ _objc_msgSend$destinationOfSymbolicLinkAtPath:error:
+ _objc_msgSend$diskForPath:
+ _objc_msgSend$fileExistsAtPath:
+ _objc_msgSend$getAPFSVolumeRole
+ _objc_msgSend$init
+ _objc_msgSend$initWithDisplayID:style:
+ _objc_msgSend$initWithDomain:code:userInfo:
+ _objc_msgSend$initWithType:
+ _objc_msgSend$layoutSublayers
+ _objc_msgSend$localizedDescription
+ _objc_msgSend$mountPoint
+ _objc_msgSend$remoteContextWithOptions:
+ _objc_msgSend$setAllowsGroupBlending:
+ _objc_msgSend$setColorSpace:
+ _objc_msgSend$setConstraints:
+ _objc_msgSend$setContentFilters:
+ _objc_msgSend$setHidesSourceLayer:
+ _objc_msgSend$setMatchesPosition:
+ _objc_msgSend$setNeedsLayout
+ _objc_msgSend$setScale:
+ _objc_msgSend$setSourceLayer:
+ _objc_msgSend$setWindowServerAware:
+ _objc_msgSend$sharedManager
+ _objc_msgSend$valueForKey:
+ _objc_msgSend$valueWithCAColorMatrix:
+ _objc_msgSend$volumes
+ _swift_bridgeObjectRelease_n
- GCC_except_table119
- __43-[LUI2UserCollectionViewController dealloc]_block_invoke.275
- _objc_retainAutoreleaseReturnValue

```

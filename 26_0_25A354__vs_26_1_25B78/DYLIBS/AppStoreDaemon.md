## AppStoreDaemon

> `/System/Library/PrivateFrameworks/AppStoreDaemon.framework/Versions/A/AppStoreDaemon`

```diff

-12.0.68.1.2
-  __TEXT.__text: 0x5cd5c
+12.1.17.0.0
+  __TEXT.__text: 0x5d1b4
   __TEXT.__auth_stubs: 0x6f0
-  __TEXT.__objc_methlist: 0x8c8c
+  __TEXT.__objc_methlist: 0x8ce4
   __TEXT.__const: 0x1c8
-  __TEXT.__cstring: 0xf557
+  __TEXT.__cstring: 0xf55a
   __TEXT.__swift5_typeref: 0xe
   __TEXT.__constg_swiftt: 0x28
   __TEXT.__swift5_reflstr: 0x21
   __TEXT.__swift5_fieldmd: 0x28
   __TEXT.__swift5_proto: 0xc
   __TEXT.__swift5_types: 0x4
-  __TEXT.__gcc_except_tab: 0xbb0
+  __TEXT.__gcc_except_tab: 0xbb4
   __TEXT.__oslogstring: 0x299c
-  __TEXT.__unwind_info: 0x1ba8
+  __TEXT.__unwind_info: 0x1bb8
   __TEXT.__objc_classname: 0x13b1
-  __TEXT.__objc_methname: 0x11681
-  __TEXT.__objc_methtype: 0x2c98
-  __TEXT.__objc_stubs: 0x5ce0
+  __TEXT.__objc_methname: 0x11827
+  __TEXT.__objc_methtype: 0x2cf9
+  __TEXT.__objc_stubs: 0x5d20
   __DATA_CONST.__got: 0x410
-  __DATA_CONST.__const: 0x3b8
+  __DATA_CONST.__const: 0x3b0
   __DATA_CONST.__objc_classlist: 0x510
   __DATA_CONST.__objc_catlist: 0x50
   __DATA_CONST.__objc_protolist: 0x160
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3948
+  __DATA_CONST.__objc_selrefs: 0x3970
   __DATA_CONST.__objc_protorefs: 0xc8
   __DATA_CONST.__objc_superrefs: 0x280
   __DATA_CONST.__objc_arraydata: 0x30
   __AUTH_CONST.__auth_got: 0x388
   __AUTH_CONST.__auth_ptr: 0x58
-  __AUTH_CONST.__const: 0x2130
-  __AUTH_CONST.__cfstring: 0x4300
-  __AUTH_CONST.__objc_const: 0x12610
+  __AUTH_CONST.__const: 0x2160
+  __AUTH_CONST.__cfstring: 0x4320
+  __AUTH_CONST.__objc_const: 0x12678
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH.__objc_data: 0x14f0
-  __DATA.__objc_ivar: 0xc48
+  __DATA.__objc_ivar: 0xc50
   __DATA.__data: 0x1098
   __DATA.__bss: 0x188
   __DATA_DIRTY.__objc_ivar: 0x8c

   - /usr/lib/swift/libswiftCompression.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftMetal.dylib

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 67F99603-4EC4-3744-8C71-755686AD079A
-  Functions: 3425
-  Symbols:   7038
+  UUID: 64F0F728-776D-38E4-BE14-628B3FB246A8
+  Functions: 3433
+  Symbols:   7049
   CStrings:  0
 
Symbols:
+ +[ASDBackgroundAssets didReachAssetPackTerminalPhaseForStoreItemIdentifier:bundleIdentifier:assetPackIdentifier:assetPackVersion:internalBeta:terminalPhase:error:completionHandler:]
+ -[ASDAppReviewAppMetadata setVolumeID:]
+ -[ASDAppReviewAppMetadata volumeID]
+ -[ASDServiceBroker getBackgroundAssetsServiceWithCompletionHandler:]
+ -[ASDTestFlightAppMetadata setVolumeID:]
+ -[ASDTestFlightAppMetadata volumeID]
+ GCC_except_table21
+ GCC_except_table26
+ GCC_except_table29
+ GCC_except_table39
+ GCC_except_table51
+ GCC_except_table56
+ GCC_except_table61
+ GCC_except_table70
+ GCC_except_table75
+ GCC_except_table78
+ GCC_except_table81
+ OBJC_IVAR_$_ASDAppReviewAppMetadata._volumeID
+ OBJC_IVAR_$_ASDTestFlightAppMetadata._volumeID
+ __102+[ASDBackgroundAssets testFlightDownloadManifestRequestForStoreItemIdentifier:bundleIdentifier:error:]_block_invoke.10
+ __56-[ASDServiceBroker getBackgroundAssetsServiceWithError:]_block_invoke.145
+ ___181+[ASDBackgroundAssets didReachAssetPackTerminalPhaseForStoreItemIdentifier:bundleIdentifier:assetPackIdentifier:assetPackVersion:internalBeta:terminalPhase:error:completionHandler:]_block_invoke
+ ___68-[ASDServiceBroker getBackgroundAssetsServiceWithCompletionHandler:]_block_invoke
+ ___block_descriptor_89_e8_32s40s48s56s64s72bs_e78_v24?0"<ASDBackgroundAssetsServiceProtocol><NSXPCProxyCreating>"8"NSError"16l
+ _objc_msgSend$didReachAssetPackTerminalPhaseForStoreItemIdentifier:bundleIdentifier:assetPackIdentifier:assetPackVersion:internalBeta:terminalPhase:error:replyHandler:
+ _objc_msgSend$getBackgroundAssetsServiceWithCompletionHandler:
- GCC_except_table19
- GCC_except_table27
- GCC_except_table32
- GCC_except_table54
- GCC_except_table59
- GCC_except_table68
- GCC_except_table73
- GCC_except_table76
- GCC_except_table79
- __102+[ASDBackgroundAssets testFlightDownloadManifestRequestForStoreItemIdentifier:bundleIdentifier:error:]_block_invoke.5
- __56-[ASDServiceBroker getBackgroundAssetsServiceWithError:]_block_invoke.144
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_AppStoreDaemon

```

## SetupAssistantSupportUI

> `/System/Library/PrivateFrameworks/SetupAssistantSupportUI.framework/Versions/A/SetupAssistantSupportUI`

```diff

-545.405.0.0.0
-  __TEXT.__text: 0x4f3f4
-  __TEXT.__auth_stubs: 0x1a60
-  __TEXT.__objc_methlist: 0x1754
-  __TEXT.__const: 0x3604
-  __TEXT.__cstring: 0x2811
-  __TEXT.__oslogstring: 0xb49
-  __TEXT.__swift5_typeref: 0x1e31
-  __TEXT.__constg_swiftt: 0x244c
-  __TEXT.__swift5_reflstr: 0x1371
-  __TEXT.__swift5_fieldmd: 0x152c
+549.0.0.0.0
+  __TEXT.__text: 0x56330
+  __TEXT.__auth_stubs: 0x1ae0
+  __TEXT.__objc_methlist: 0x178c
+  __TEXT.__const: 0x3ad4
+  __TEXT.__cstring: 0x2951
+  __TEXT.__oslogstring: 0xe73
+  __TEXT.__swift5_typeref: 0x1e7b
+  __TEXT.__constg_swiftt: 0x2484
+  __TEXT.__swift5_reflstr: 0x13b1
+  __TEXT.__swift5_fieldmd: 0x1568
   __TEXT.__swift5_proto: 0x1c4
   __TEXT.__swift5_types: 0x18c
   __TEXT.__swift5_assocty: 0x2a0
   __TEXT.__swift5_builtin: 0x1e0
-  __TEXT.__swift5_capture: 0x458
+  __TEXT.__swift5_capture: 0x4cc
   __TEXT.__swift_as_entry: 0x54
   __TEXT.__swift_as_ret: 0x64
   __TEXT.__swift5_protos: 0x38
   __TEXT.__swift5_mpenum: 0x1c
-  __TEXT.__unwind_info: 0x16e0
-  __TEXT.__eh_frame: 0x1128
+  __TEXT.__unwind_info: 0x1750
+  __TEXT.__eh_frame: 0x10f8
   __TEXT.__objc_classname: 0x175
-  __TEXT.__objc_methname: 0x3f3c
-  __TEXT.__objc_methtype: 0x1d55
-  __TEXT.__objc_stubs: 0x12c0
-  __DATA_CONST.__got: 0x508
-  __DATA_CONST.__const: 0x1a0
+  __TEXT.__objc_methname: 0x4034
+  __TEXT.__objc_methtype: 0x1d7c
+  __TEXT.__objc_stubs: 0x1320
+  __DATA_CONST.__got: 0x528
+  __DATA_CONST.__const: 0x1b0
   __DATA_CONST.__objc_classlist: 0x190
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0xb0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1370
+  __DATA_CONST.__objc_selrefs: 0x13b0
   __DATA_CONST.__objc_protorefs: 0x58
   __DATA_CONST.__objc_superrefs: 0x28
   __DATA_CONST.__objc_arraydata: 0x120
-  __AUTH_CONST.__auth_got: 0xd38
-  __AUTH_CONST.__auth_ptr: 0x718
-  __AUTH_CONST.__const: 0x37e0
-  __AUTH_CONST.__cfstring: 0x8e0
-  __AUTH_CONST.__objc_const: 0x74a8
+  __AUTH_CONST.__auth_got: 0xd78
+  __AUTH_CONST.__auth_ptr: 0x720
+  __AUTH_CONST.__const: 0x3980
+  __AUTH_CONST.__cfstring: 0x900
+  __AUTH_CONST.__objc_const: 0x7558
   __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH.__objc_data: 0x10f0
-  __AUTH.__data: 0x2300
-  __DATA.__objc_ivar: 0x80
-  __DATA.__data: 0xda8
-  __DATA.__bss: 0x3400
+  __AUTH.__objc_data: 0x10d8
+  __AUTH.__data: 0x2358
+  __DATA.__objc_ivar: 0x84
+  __DATA.__data: 0xde0
+  __DATA.__bss: 0x3420
   __DATA.__common: 0x108
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/AVKit.framework/Versions/A/AVKit

   - /System/Library/Frameworks/CoreMedia.framework/Versions/A/CoreMedia
   - /System/Library/Frameworks/DeveloperToolsSupport.framework/Versions/A/DeveloperToolsSupport
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
+  - /System/Library/Frameworks/MediaPlayer.framework/Versions/A/MediaPlayer
   - /System/Library/Frameworks/Metal.framework/Versions/A/Metal
   - /System/Library/Frameworks/MetalKit.framework/Versions/A/MetalKit
   - /System/Library/Frameworks/MetalPerformanceShaders.framework/Versions/A/MetalPerformanceShaders
   - /System/Library/Frameworks/QuartzCore.framework/Versions/A/QuartzCore
   - /System/Library/Frameworks/SwiftUI.framework/Versions/A/SwiftUI
   - /System/Library/PrivateFrameworks/FeatureFlags.framework/Versions/A/FeatureFlags
+  - /System/Library/PrivateFrameworks/MediaRemote.framework/Versions/A/MediaRemote
   - /System/Library/PrivateFrameworks/MobileAsset.framework/Versions/A/MobileAsset
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 7A5EE87E-6769-3D4F-874B-D5AF224184A8
-  Functions: 2163
-  Symbols:   1513
+  UUID: 156F908A-D72C-3395-9C6B-A5AE99FDA626
+  Functions: 2227
+  Symbols:   1545
   CStrings:  0
 
Symbols:
+ -[SASWelcomeView animatedOut]
+ -[SASWelcomeView setAnimatedOut:]
+ -[SASWelcomeView showSpinner:withCompletion:]
+ OBJC_IVAR_$_SASWelcomeView._animatedOut
+ _MRMediaRemoteSetCanBeNowPlayingApplication
+ _OBJC_CLASS_$_MPNowPlayingInfoCenter
+ _OBJC_CLASS_$_MTLFunctionConstantValues
+ __28-[SASWelcomeView animateOut]_block_invoke.13
+ __28-[SASWelcomeView animateOut]_block_invoke.17
+ __45-[SASWelcomeView showSpinner:withCompletion:]_block_invoke.43
+ __45-[SASWelcomeView showSpinner:withCompletion:]_block_invoke.46
+ __56-[SASWelcomeView setButtonLabelString:writingDirection:]_block_invoke.50
+ __Block_object_assign
+ ___36-[SASWelcomeView removeEventMonitor]_block_invoke
+ ___45-[SASWelcomeView showSpinner:withCompletion:]_block_invoke
+ ___56-[SASWelcomeView setButtonLabelString:writingDirection:]_block_invoke_2
+ ___block_descriptor_48_e8_32s40s_e5_v8?0l
+ ___block_descriptor_56_e8_32s40bs_e5_v8?0l
+ ___block_descriptor_57_e8_32s40bs_e5_v8?0l
+ ___copy_helper_block_e8_32s40b
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ ___swift_memcpy96_16
+ _dispatch_async
+ _objc_msgSend$animatedOut
+ _objc_msgSend$setAnimatedOut:
+ _objc_msgSend$showSpinner:withCompletion:
+ _objc_retainBlock
+ _symbolic _____Sg 10Foundation10MorphologyV17GrammaticalGenderO
+ _symbolic _____SgycSg 10Foundation10MorphologyV17GrammaticalGenderO
+ _symbolic ______p So10MTLTextureP
+ _symbolic ______pSg23backgroundPipelineState_AB04fadebC0AB04textbC0t So22MTLRenderPipelineStateP
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 10Foundation3URLV
+ block_copy_helper.132
+ block_copy_helper.138
+ block_copy_helper.144
+ block_copy_helper.17
+ block_copy_helper.31
+ block_copy_helper.34
+ block_copy_helper.48
+ block_copy_helper.50
+ block_copy_helper.53
+ block_copy_helper.55
+ block_copy_helper.68
+ block_copy_helper.82
+ block_descriptor.134
+ block_descriptor.140
+ block_descriptor.146
+ block_descriptor.19
+ block_descriptor.33
+ block_descriptor.36
+ block_descriptor.50
+ block_descriptor.52
+ block_descriptor.55
+ block_descriptor.57
+ block_descriptor.70
+ block_descriptor.84
+ block_destroy_helper.133
+ block_destroy_helper.139
+ block_destroy_helper.145
+ block_destroy_helper.18
+ block_destroy_helper.32
+ block_destroy_helper.35
+ block_destroy_helper.49
+ block_destroy_helper.51
+ block_destroy_helper.54
+ block_destroy_helper.56
+ block_destroy_helper.69
+ block_destroy_helper.83
+ objectdestroy.25Tm
+ objectdestroy.73Tm
+ objectdestroy.8Tm
- __28-[SASWelcomeView animateOut]_block_invoke.10
- __28-[SASWelcomeView animateOut]_block_invoke.14
- __30-[SASWelcomeView showSpinner:]_block_invoke.43
- __30-[SASWelcomeView showSpinner:]_block_invoke.46
- __56-[SASWelcomeView setButtonLabelString:writingDirection:]_block_invoke.51
- ___30-[SASWelcomeView showSpinner:]_block_invoke
- ___block_descriptor_48_e8_32s_e5_v8?0l
- ___block_descriptor_49_e8_32s_e5_v8?0l
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- ___swift_memcpy80_16
- _dispatch_semaphore_create
- _swift_unknownObjectRetain_n
- _symbolic So21OS_dispatch_semaphoreC
- block_copy_helper.141
- block_copy_helper.33
- block_copy_helper.40
- block_copy_helper.60
- block_descriptor.143
- block_descriptor.35
- block_descriptor.42
- block_descriptor.62
- block_destroy_helper.142
- block_destroy_helper.34
- block_destroy_helper.41
- block_destroy_helper.61
- objectdestroy.31Tm
- objectdestroy.46Tm

```

## PosterLegibilityKit

> `/System/iOSSupport/System/Library/PrivateFrameworks/PosterLegibilityKit.framework/Versions/A/PosterLegibilityKit`

```diff

-304.3.7.0.0
-  __TEXT.__text: 0x1a6cc
-  __TEXT.__auth_stubs: 0xba0
-  __TEXT.__objc_methlist: 0x1ba4
-  __TEXT.__const: 0x310
-  __TEXT.__cstring: 0xf29
-  __TEXT.__oslogstring: 0xe4a
-  __TEXT.__gcc_except_tab: 0x704
-  __TEXT.__unwind_info: 0x890
+304.4.14.0.0
+  __TEXT.__text: 0x1b75c
+  __TEXT.__auth_stubs: 0xb50
+  __TEXT.__objc_methlist: 0x1bec
+  __TEXT.__const: 0x328
+  __TEXT.__cstring: 0xfb5
+  __TEXT.__oslogstring: 0xf93
+  __TEXT.__gcc_except_tab: 0x70c
+  __TEXT.__unwind_info: 0x8d8
   __TEXT.__objc_classname: 0x4fb
-  __TEXT.__objc_methname: 0x480e
-  __TEXT.__objc_methtype: 0xd0f
-  __TEXT.__objc_stubs: 0x3820
-  __DATA_CONST.__got: 0x328
+  __TEXT.__objc_methname: 0x49bb
+  __TEXT.__objc_methtype: 0xd84
+  __TEXT.__objc_stubs: 0x3900
+  __DATA_CONST.__got: 0x338
   __DATA_CONST.__const: 0x8a0
   __DATA_CONST.__objc_classlist: 0x100
   __DATA_CONST.__objc_catlist: 0x50
   __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x11a0
+  __DATA_CONST.__objc_selrefs: 0x11f8
   __DATA_CONST.__objc_superrefs: 0xe8
-  __AUTH_CONST.__auth_got: 0x5e0
+  __AUTH_CONST.__auth_got: 0x5b8
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x280
-  __AUTH_CONST.__cfstring: 0x1140
-  __AUTH_CONST.__objc_const: 0x4ed8
-  __AUTH_CONST.__objc_intobj: 0x30
+  __AUTH_CONST.__const: 0x2e0
+  __AUTH_CONST.__cfstring: 0x11a0
+  __AUTH_CONST.__objc_const: 0x4f98
+  __AUTH_CONST.__objc_intobj: 0x48
   __AUTH.__objc_data: 0x230
-  __DATA.__objc_ivar: 0x214
+  __DATA.__objc_ivar: 0x224
   __DATA.__data: 0x540
-  __DATA.__bss: 0x110
+  __DATA.__bss: 0x140
   __DATA_DIRTY.__objc_data: 0x7d0
   __DATA_DIRTY.__bss: 0x90
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 343B3B30-0BCB-3AF6-A748-30EA0DB05482
-  Functions: 662
-  Symbols:   2097
+  UUID: E54BFE2C-C1ED-3031-B942-5FC88BCFD0B8
+  Functions: 687
+  Symbols:   2143
   CStrings:  0
 
Symbols:
+ -[PLKCachedImageGenerator imageFutureForObject:persistenceOptions:context:].cold.1
+ -[PLKCachedImageGenerator prewarmObjects:context:].cold.1
+ -[PLKCachedImageGenerator removeImagesForCacheKeys:].cold.1
+ -[PLKLegibilityImageRenderer setUsesContentAlignmentRectInsets:]
+ -[PLKLegibilityImageRenderer usesContentAlignmentRectInsets]
+ -[PLKLegibilityView alignmentMode]
+ -[PLKLegibilityView setAlignmentMode:]
+ -[PLKLegibilityView setShadowAlignmentInsets:]
+ -[PLKLegibilityView shadowAlignmentInsets]
+ GCC_except_table24
+ GCC_except_table26
+ GCC_except_table48
+ OBJC_IVAR_$_PLKCachedImageGenerator._prewarmInProgressFlag
+ OBJC_IVAR_$_PLKLegibilityImageRenderer._usesContentAlignmentRectInsets
+ OBJC_IVAR_$_PLKLegibilityView._alignmentMode
+ OBJC_IVAR_$_PLKLegibilityView._shadowAlignmentInsets
+ _NSStringFromUIEdgeInsets
+ _OBJC_CLASS_$_BSAtomicFlag
+ _OUTLINED_FUNCTION_8
+ _UIEdgeInsetsZero
+ __120+[PLKCachedLegibilityContentDataSource attributedStringContentDataSourceForMaxSize:scale:cacheProvider:metricsProvider:]_block_invoke.111
+ __50-[PLKCachedImageGenerator prewarmObjects:context:]_block_invoke.41
+ __50-[PLKCachedImageGenerator prewarmObjects:context:]_block_invoke.45
+ __52-[PLKCachedImageGenerator removeImagesForCacheKeys:]_block_invoke.48
+ __OBJC_$_INSTANCE_VARIABLES_PLKLegibilityImageRenderer
+ __OBJC_$_PROP_LIST_PLKLegibilityImageRenderer
+ ____imageFutureContinuationScheduler_block_invoke
+ ____prewarmContinuationScheduler_block_invoke
+ ____removeContinuationScheduler_block_invoke
+ ___block_descriptor_48_e8_32s40w_e21_"<PFTFuture>"16?08ls32l8w40l8
+ ___block_descriptor_88_e8_32s40s48s56s64bs72r_e9_16?0^8ls32l8s40l8s48l8s56l8s64l8r72l8
+ ___block_descriptor_97_e8_32s40s48s56s64s72bs80w_e29_"PFTFuture"16?0"NSString"8ls32l8s40l8s48l8s72l8s56l8w80l8s64l8
+ __block_literal_global.145
+ __block_literal_global.150
+ __block_literal_global.98
+ __prewarmContinuationScheduler
+ _imageFutureContinuationScheduler.onceToken
+ _imageFutureContinuationScheduler.scheduler
+ _objc_msgSend$alignmentRectInsets
+ _objc_msgSend$flatMap:
+ _objc_msgSend$initWithFlag:
+ _objc_msgSend$initWithFrame:
+ _objc_msgSend$serialDispatchQueueSchedulerWithName:
+ _objc_msgSend$setDefaultPersistenceOptions:
+ _objc_msgSend$setFlag:
+ _objc_msgSend$setNeedsLayout
+ _prewarmContinuationScheduler.cold.1
+ _prewarmContinuationScheduler.onceToken
+ _prewarmContinuationScheduler.scheduler
+ _removeContinuationScheduler.onceToken
+ _removeContinuationScheduler.scheduler
- GCC_except_table23
- GCC_except_table25
- __120+[PLKCachedLegibilityContentDataSource attributedStringContentDataSourceForMaxSize:scale:cacheProvider:metricsProvider:]_block_invoke.112
- __50-[PLKCachedImageGenerator prewarmObjects:context:]_block_invoke.39
- __50-[PLKCachedImageGenerator prewarmObjects:context:]_block_invoke.43
- __52-[PLKCachedImageGenerator removeImagesForCacheKeys:]_block_invoke.46
- ___block_descriptor_40_e8_32s_e21_"<PFTFuture>"16?08ls32l8
- ___block_descriptor_88_e8_32s40s48s56s64s72bs80r_e9_16?0^8ls32l8s40l8s48l8s56l8s64l8s72l8r80l8
- ___block_descriptor_97_e8_32s40s48s56s64s72s80bs88w_e29_"PFTFuture"16?0"NSString"8ls32l8s40l8s48l8s56l8s80l8s64l8w88l8s72l8
- __block_literal_global.99
- _objc_claimAutoreleasedReturnValue
- _objc_msgSend$globalAsyncScheduler
- _objc_release_x10
- _objc_retainAutoreleaseReturnValue
- _objc_retain_x3
- _objc_retain_x4
- _objc_retain_x5

```

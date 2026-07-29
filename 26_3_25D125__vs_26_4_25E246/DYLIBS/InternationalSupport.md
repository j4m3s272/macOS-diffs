## InternationalSupport

> `/System/Library/PrivateFrameworks/InternationalSupport.framework/Versions/A/InternationalSupport`

```diff

-114.0.0.0.0
-  __TEXT.__text: 0x79b4
-  __TEXT.__auth_stubs: 0x440
-  __TEXT.__objc_methlist: 0x4cc
-  __TEXT.__const: 0x182
-  __TEXT.__cstring: 0x1e7d
+114.4.1.0.0
+  __TEXT.__text: 0x954c
+  __TEXT.__auth_stubs: 0x490
+  __TEXT.__objc_methlist: 0x59c
+  __TEXT.__const: 0x19a
+  __TEXT.__cstring: 0x1f80
   __TEXT.__ustring: 0x2f9ab8
-  __TEXT.__oslogstring: 0x2f0
+  __TEXT.__oslogstring: 0x3fc
   __TEXT.__swift5_typeref: 0x29
   __TEXT.__constg_swiftt: 0x2c
   __TEXT.__swift5_builtin: 0x14

   __TEXT.__swift5_assocty: 0x18
   __TEXT.__swift5_proto: 0xc
   __TEXT.__swift5_types: 0x4
-  __TEXT.__unwind_info: 0x1e8
-  __TEXT.__objc_classname: 0x5a
-  __TEXT.__objc_methname: 0x12b6
-  __TEXT.__objc_methtype: 0x1bb
-  __TEXT.__objc_stubs: 0x1060
-  __DATA_CONST.__got: 0xe0
+  __TEXT.__unwind_info: 0x290
+  __TEXT.__objc_classname: 0x75
+  __TEXT.__objc_methname: 0x15da
+  __TEXT.__objc_methtype: 0x201
+  __TEXT.__objc_stubs: 0xfc0
+  __DATA_CONST.__got: 0xe8
   __DATA_CONST.__const: 0x118
   __DATA_CONST.__objc_classlist: 0x18
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x568
+  __DATA_CONST.__objc_selrefs: 0x5f8
   __DATA_CONST.__objc_superrefs: 0x10
   __DATA_CONST.__objc_arraydata: 0x1aa2a8
-  __AUTH_CONST.__auth_got: 0x228
+  __AUTH_CONST.__auth_got: 0x250
   __AUTH_CONST.__auth_ptr: 0x70
-  __AUTH_CONST.__const: 0x148
+  __AUTH_CONST.__const: 0x268
   __AUTH_CONST.__cfstring: 0x68f5e0
-  __AUTH_CONST.__objc_const: 0x4d8
+  __AUTH_CONST.__objc_const: 0x5f8
   __AUTH_CONST.__objc_dictobj: 0x2cb0
   __AUTH_CONST.__objc_arrayobj: 0x1d28
   __AUTH_CONST.__objc_doubleobj: 0x350
   __AUTH_CONST.__objc_intobj: 0x30
   __AUTH.__objc_data: 0xa0
-  __DATA.__objc_ivar: 0x2c
+  __DATA.__objc_ivar: 0x44
   __DATA.__data: 0x18
   __DATA.__bss: 0x1f0
   __DATA_DIRTY.__objc_data: 0x50

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
-  UUID: B9E80437-F125-31D8-B254-6565474D41B9
-  Functions: 134
-  Symbols:   450
+  UUID: 526A16B3-FD9E-3265-8437-D98395B61A62
+  Functions: 183
+  Symbols:   512
   CStrings:  0
 
Symbols:
+ -[ISLanguageCarousel _callRegionDetectionCompletionHandler]
+ -[ISLanguageCarousel _guessedRegion]
+ -[ISLanguageCarousel _rankedItems:usePreferredLanguages:guessedRegion:]
+ -[ISLanguageCarousel _reloadQueue]
+ -[ISLanguageCarousel _startRegionDetectionIfNeeded]
+ -[ISLanguageCarousel dealloc]
+ -[ISLanguageCarousel dispatchQueue]
+ -[ISLanguageCarousel guessedRegionOverride]
+ -[ISLanguageCarousel initWithItems:regionDetectionCompletionHandler:]
+ -[ISLanguageCarousel regionDetectionComplete]
+ -[ISLanguageCarousel regionDetectionCompletionHandler]
+ -[ISLanguageCarousel regionDetectionStarted]
+ -[ISLanguageCarousel serialQueue]
+ -[ISLanguageCarousel setDispatchQueue:]
+ -[ISLanguageCarousel setGuessedRegionOverride:]
+ -[ISLanguageCarousel setRegionDetectionComplete:]
+ -[ISLanguageCarousel setRegionDetectionCompletionHandler:]
+ -[ISLanguageCarousel setRegionDetectionStarted:]
+ -[ISLanguageCarousel setSerialQueue:]
+ OBJC_IVAR_$_ISLanguageCarousel._dispatchQueue
+ OBJC_IVAR_$_ISLanguageCarousel._guessedRegionOverride
+ OBJC_IVAR_$_ISLanguageCarousel._regionDetectionComplete
+ OBJC_IVAR_$_ISLanguageCarousel._regionDetectionCompletionHandler
+ OBJC_IVAR_$_ISLanguageCarousel._regionDetectionStarted
+ OBJC_IVAR_$_ISLanguageCarousel._serialQueue
+ __Block_byref_object_copy_.18
+ __Block_byref_object_dispose_.19
+ __Block_object_dispose
+ ___27-[ISLanguageCarousel cycle]_block_invoke
+ ___27-[ISLanguageCarousel items]_block_invoke
+ ___30-[ISLanguageCarousel allItems]_block_invoke
+ ___30-[ISLanguageCarousel nextItem]_block_invoke
+ ___31-[ISLanguageCarousel randomize]_block_invoke
+ ___31-[ISLanguageCarousel setCycle:]_block_invoke
+ ___31-[ISLanguageCarousel setItems:]_block_invoke
+ ___33-[ISLanguageCarousel reloadQueue]_block_invoke
+ ___35-[ISLanguageCarousel dispatchQueue]_block_invoke
+ ___35-[ISLanguageCarousel setRandomize:]_block_invoke
+ ___37-[ISLanguageCarousel mergeDuplicates]_block_invoke
+ ___39-[ISLanguageCarousel setDispatchQueue:]_block_invoke
+ ___40-[ISLanguageCarousel weightedRepetition]_block_invoke
+ ___41-[ISLanguageCarousel setMergeDuplicates:]_block_invoke
+ ___43-[ISLanguageCarousel guessedRegionOverride]_block_invoke
+ ___44-[ISLanguageCarousel setWeightedRepetition:]_block_invoke
+ ___46-[ISLanguageCarousel rankingUsesGuessedRegion]_block_invoke
+ ___47-[ISLanguageCarousel setGuessedRegionOverride:]_block_invoke
+ ___50-[ISLanguageCarousel setRankingUsesGuessedRegion:]_block_invoke
+ ___51-[ISLanguageCarousel rankingUsesPreferredLanguages]_block_invoke
+ ___54-[ISLanguageCarousel regionDetectionCompletionHandler]_block_invoke
+ ___55-[ISLanguageCarousel setRankingUsesPreferredLanguages:]_block_invoke
+ ___58-[ISLanguageCarousel setRegionDetectionCompletionHandler:]_block_invoke
+ ___59-[ISLanguageCarousel _callRegionDetectionCompletionHandler]_block_invoke
+ ___Block_byref_object_copy_
+ ___Block_byref_object_dispose_
+ ___block_descriptor_40_e8_32bs_e5_v8?0l
+ ___block_descriptor_40_e8_32s_e5_v8?0l
+ ___block_descriptor_41_e8_32s_e5_v8?0l
+ ___block_descriptor_48_e8_32s40bs_e5_v8?0l
+ ___block_descriptor_48_e8_32s40r_e5_v8?0l
+ ___block_descriptor_48_e8_32s40s_e5_v8?0l
+ ___copy_helper_block_e8_32b
+ ___copy_helper_block_e8_32s40r
+ ___copy_helper_block_e8_32s40s
+ ___destroy_helper_block_e8_32s40r
+ __dispatch_main_q
+ _dispatch_assert_queue$V2
+ _dispatch_async
+ _dispatch_queue_create
+ _dispatch_sync
+ _objc_msgSend$_callRegionDetectionCompletionHandler
+ _objc_msgSend$_guessedRegion
+ _objc_msgSend$_reloadQueue
+ _objc_msgSend$_startRegionDetectionIfNeeded
+ _objc_msgSend$copy
+ _objc_msgSend$initWithItems:
+ _objc_retainBlock
- +[ISLanguageCarousel _rankedItems:usePreferredLanguages:guessedRegion:]
- +[ISLanguageCarousel guessedRegion]
- _objc_msgSend$cycle
- _objc_msgSend$guessedRegion
- _objc_msgSend$items
- _objc_msgSend$mergeDuplicates
- _objc_msgSend$randomize
- _objc_msgSend$rankingUsesGuessedRegion
- _objc_msgSend$rankingUsesPreferredLanguages
- _objc_msgSend$setCycle:
- _objc_msgSend$setItems:
- _objc_msgSend$setWeightedRepetition:
- _objc_msgSend$weightedRepetition
- _objc_retainAutoreleaseReturnValue

```

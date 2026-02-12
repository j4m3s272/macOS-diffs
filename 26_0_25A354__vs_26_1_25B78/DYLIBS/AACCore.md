## AACCore

> `/System/Library/PrivateFrameworks/AACCore.framework/Versions/A/AACCore`

```diff

-19.0.0.0.0
-  __TEXT.__text: 0x10530
+25.41.2.0.0
+  __TEXT.__text: 0x10fb4
   __TEXT.__auth_stubs: 0x3d0
-  __TEXT.__objc_methlist: 0x14cc
+  __TEXT.__objc_methlist: 0x15b4
   __TEXT.__const: 0xe0
-  __TEXT.__cstring: 0x102e
+  __TEXT.__cstring: 0x1149
   __TEXT.__oslogstring: 0x5c3
   __TEXT.__gcc_except_tab: 0x1bc
-  __TEXT.__unwind_info: 0x558
-  __TEXT.__objc_classname: 0x8a2
-  __TEXT.__objc_methname: 0x28fa
-  __TEXT.__objc_methtype: 0x7f7
-  __TEXT.__objc_stubs: 0x1c00
+  __TEXT.__unwind_info: 0x588
+  __TEXT.__objc_classname: 0x8c3
+  __TEXT.__objc_methname: 0x2c2c
+  __TEXT.__objc_methtype: 0x80c
+  __TEXT.__objc_stubs: 0x1d80
   __DATA_CONST.__got: 0x1d0
   __DATA_CONST.__const: 0x128
-  __DATA_CONST.__objc_classlist: 0x1a8
+  __DATA_CONST.__objc_classlist: 0x1b0
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0xd0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x988
+  __DATA_CONST.__objc_selrefs: 0xa00
   __DATA_CONST.__objc_protorefs: 0x30
-  __DATA_CONST.__objc_superrefs: 0x110
+  __DATA_CONST.__objc_superrefs: 0x118
   __AUTH_CONST.__auth_got: 0x1f8
   __AUTH_CONST.__const: 0x600
-  __AUTH_CONST.__cfstring: 0xf60
-  __AUTH_CONST.__objc_const: 0x3c00
-  __AUTH.__objc_data: 0xd70
-  __DATA.__objc_ivar: 0x1d4
+  __AUTH_CONST.__cfstring: 0x1040
+  __AUTH_CONST.__objc_const: 0x3e08
+  __AUTH.__objc_data: 0xdc0
+  __DATA.__objc_ivar: 0x1f0
   __DATA.__data: 0x9f0
   __DATA.__bss: 0x20
   __DATA_DIRTY.__objc_data: 0x320

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 1EEDEE4A-EEB0-3440-A834-4585C09E8090
-  Functions: 519
-  Symbols:   1556
+  UUID: 214C9176-C681-3F30-B67F-E1D9BC929579
+  Functions: 546
+  Symbols:   1609
   CStrings:  0
 
Symbols:
+ -[AEAssessmentState allowsAccessibilityKeyboard]
+ -[AEAssessmentState allowsAccessibilityLiveCaptions]
+ -[AEAssessmentState allowsAccessibilityReader]
+ -[AEAssessmentState allowsScreenshots]
+ -[AEAssessmentState setAllowsAccessibilityKeyboard:]
+ -[AEAssessmentState setAllowsAccessibilityLiveCaptions:]
+ -[AEAssessmentState setAllowsAccessibilityReader:]
+ -[AEAssessmentState setAllowsScreenshots:]
+ -[AECompositeAssessmentStateReader .cxx_destruct]
+ -[AECompositeAssessmentStateReader dealloc]
+ -[AECompositeAssessmentStateReader initWithFileBackedReader:accessibilityServerReader:]
+ -[AECompositeAssessmentStateReader isActive]
+ -[AECompositeAssessmentStateReader observeValueForKeyPath:ofObject:change:context:]
+ -[AECompositeAssessmentStateReader setActive:]
+ -[AELifecycleEventHandlingProxy _handleEventWantsStartWindowContentCaptureWithCompletion:]
+ -[AELifecycleEventHandlingProxy _handleEventWantsStopWindowContentCaptureWithCompletion:]
+ -[AELifecycleEventHandlingProxy handleEventWantsStartWindowContentCaptureWithCompletion:]
+ -[AELifecycleEventHandlingProxy handleEventWantsStopWindowContentCaptureWithCompletion:]
+ -[AEPreferences disableSystemHotKeys]
+ OBJC_IVAR_$_AEAssessmentState._allowsAccessibilityKeyboard
+ OBJC_IVAR_$_AEAssessmentState._allowsAccessibilityLiveCaptions
+ OBJC_IVAR_$_AEAssessmentState._allowsAccessibilityReader
+ OBJC_IVAR_$_AEAssessmentState._allowsScreenshots
+ OBJC_IVAR_$_AECompositeAssessmentStateReader._accessibilityServerReader
+ OBJC_IVAR_$_AECompositeAssessmentStateReader._active
+ OBJC_IVAR_$_AECompositeAssessmentStateReader._fileBackedReader
+ _OBJC_CLASS_$_AECompositeAssessmentStateReader
+ _OBJC_METACLASS_$_AECompositeAssessmentStateReader
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_9
+ __OBJC_$_INSTANCE_METHODS_AECompositeAssessmentStateReader
+ __OBJC_$_INSTANCE_VARIABLES_AECompositeAssessmentStateReader
+ __OBJC_$_PROP_LIST_AECompositeAssessmentStateReader
+ __OBJC_CLASS_PROTOCOLS_$_AECompositeAssessmentStateReader
+ __OBJC_CLASS_RO_$_AECompositeAssessmentStateReader
+ __OBJC_METACLASS_RO_$_AECompositeAssessmentStateReader
+ ___88-[AELifecycleEventHandlingProxy handleEventWantsStopWindowContentCaptureWithCompletion:]_block_invoke
+ ___88-[AELifecycleEventHandlingProxy handleEventWantsStopWindowContentCaptureWithCompletion:]_block_invoke_2
+ ___89-[AELifecycleEventHandlingProxy _handleEventWantsStopWindowContentCaptureWithCompletion:]_block_invoke
+ ___89-[AELifecycleEventHandlingProxy handleEventWantsStartWindowContentCaptureWithCompletion:]_block_invoke
+ ___89-[AELifecycleEventHandlingProxy handleEventWantsStartWindowContentCaptureWithCompletion:]_block_invoke_2
+ ___90-[AELifecycleEventHandlingProxy _handleEventWantsStartWindowContentCaptureWithCompletion:]_block_invoke
+ _objc_msgSend$addObserver:forKeyPath:options:context:
+ _objc_msgSend$allowsAccessibilityKeyboard
+ _objc_msgSend$allowsAccessibilityLiveCaptions
+ _objc_msgSend$allowsAccessibilityReader
+ _objc_msgSend$allowsScreenshots
+ _objc_msgSend$handleEventWantsStartWindowContentCaptureWithCompletion:
+ _objc_msgSend$handleEventWantsStopWindowContentCaptureWithCompletion:
+ _objc_msgSend$removeObserver:forKeyPath:context:
+ _objc_msgSend$setAllowsAccessibilityKeyboard:
+ _objc_msgSend$setAllowsAccessibilityLiveCaptions:
+ _objc_msgSend$setAllowsAccessibilityReader:
+ _objc_msgSend$setAllowsScreenshots:

```

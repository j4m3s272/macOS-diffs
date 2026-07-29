## CalendarUI

> `/System/Library/PrivateFrameworks/CalendarUI.framework/Versions/A/CalendarUI`

```diff

-1233.2.1.0.0
-  __TEXT.__text: 0xfb54c
+1233.4.5.0.0
+  __TEXT.__text: 0xfcec8
   __TEXT.__auth_stubs: 0xa20
-  __TEXT.__objc_methlist: 0x13d28
+  __TEXT.__objc_methlist: 0x13de0
   __TEXT.__const: 0x736
   __TEXT.__cstring: 0x775a
-  __TEXT.__gcc_except_tab: 0x1194
+  __TEXT.__gcc_except_tab: 0x114c
   __TEXT.__oslogstring: 0x1cb5
-  __TEXT.__ustring: 0x468
+  __TEXT.__ustring: 0x47e
   __TEXT.__constg_swiftt: 0x6c
   __TEXT.__swift5_typeref: 0xc
   __TEXT.__swift5_fieldmd: 0x20
   __TEXT.__swift5_types: 0x8
-  __TEXT.__unwind_info: 0x3868
-  __TEXT.__eh_frame: 0x50
-  __TEXT.__objc_classname: 0x21aa
-  __TEXT.__objc_methname: 0x2db9d
-  __TEXT.__objc_methtype: 0x57fe
-  __TEXT.__objc_stubs: 0x24800
+  __TEXT.__unwind_info: 0x3db8
+  __TEXT.__objc_classname: 0x21fa
+  __TEXT.__objc_methname: 0x2dd99
+  __TEXT.__objc_methtype: 0x5827
+  __TEXT.__objc_stubs: 0x24980
   __DATA_CONST.__got: 0x13b8
   __DATA_CONST.__const: 0x5f8
   __DATA_CONST.__objc_classlist: 0x870
   __DATA_CONST.__objc_catlist: 0xa0
   __DATA_CONST.__objc_protolist: 0x250
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xb360
+  __DATA_CONST.__objc_selrefs: 0xb3d8
   __DATA_CONST.__objc_superrefs: 0x688
   __DATA_CONST.__objc_arraydata: 0x398
   __AUTH_CONST.__auth_got: 0x520
-  __AUTH_CONST.__const: 0x21f0
-  __AUTH_CONST.__cfstring: 0x9e80
-  __AUTH_CONST.__objc_const: 0x1c9e0
+  __AUTH_CONST.__const: 0x2280
+  __AUTH_CONST.__cfstring: 0x9ec0
+  __AUTH_CONST.__objc_const: 0x1cad8
   __AUTH_CONST.__objc_intobj: 0x648
   __AUTH_CONST.__objc_floatobj: 0x30
   __AUTH_CONST.__objc_dictobj: 0x208

   __AUTH_CONST.__objc_arrayobj: 0x90
   __AUTH.__objc_data: 0x2710
   __AUTH.__data: 0x98
-  __DATA.__objc_ivar: 0x13a4
+  __DATA.__objc_ivar: 0x13b4
   __DATA.__data: 0x1c68
   __DATA.__bss: 0x2c0
   __DATA.__common: 0x10

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 2249526B-1A9B-3D86-9F93-6E55F0779352
-  Functions: 6305
-  Symbols:   15845
+  UUID: F9D9EA5F-BC77-3B12-B045-8E72E88F4C38
+  Functions: 6336
+  Symbols:   15909
   CStrings:  0
 
Symbols:
+ +[EKUINoteGadget expandURL]
+ -[CalUIResizingTextField detectLinksInString:insertingIsolates:completion:]
+ -[CalUIResizingTextField setAttributedStringValueIfLinksHaveChanged:]
+ -[CalUIResizingTextField setSelectedRange:]
+ -[CalUIResizingTextField updateStringDuringEditing:]
+ -[CalUIResizingTextField updateStringValue:updateEvenIfEditing:]
+ -[EKUIConferenceURLGadget prioritizedURLForDisplay]
+ -[EKUINoteGadget .cxx_destruct]
+ -[EKUINoteGadget clickedOnLink:atIndex:]
+ -[EKUINoteGadget setObject:]
+ -[EKUINoteGadget shouldTrimNotes]
+ -[EKUINoteGadget updateTrimmedNotes]
+ -[EKUIVirtualConference initWithURL:forGadget:]
+ -[EKUIVirtualConference initWithURL:forGadget:representsEventURL:]
+ -[EKUIVirtualConference representsEventURL]
+ -[EKUIVirtualConference setRepresentsEventURL:]
+ GCC_except_table34
+ OBJC_IVAR_$_EKUINoteGadget._currentlyDisplayedCompleteNotes
+ OBJC_IVAR_$_EKUINoteGadget._expanded
+ OBJC_IVAR_$_EKUINoteGadget._lastDisplayedEvent
+ OBJC_IVAR_$_EKUINoteGadget._showingAllNotes
+ OBJC_IVAR_$_EKUIVirtualConference._representsEventURL
+ _CUIKGetAttributedStringForEventDetailWithURL
+ _OUTLINED_FUNCTION_4
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ __69-[CalUIResizingTextField setAttributedStringValueIfLinksHaveChanged:]_block_invoke.144
+ __OBJC_$_INSTANCE_VARIABLES_EKUINoteGadget
+ __OBJC_$_PROP_LIST_EKUINoteGadget
+ __OBJC_CLASS_PROTOCOLS_$_EKUINoteGadget
+ ___36-[EKUINoteGadget updateTrimmedNotes]_block_invoke
+ ___69-[CalUIResizingTextField setAttributedStringValueIfLinksHaveChanged:]_block_invoke
+ ___69-[CalUIResizingTextField setAttributedStringValueIfLinksHaveChanged:]_block_invoke_2
+ ___75-[CalUIResizingTextField detectLinksInString:insertingIsolates:completion:]_block_invoke
+ ___75-[CalUIResizingTextField detectLinksInString:insertingIsolates:completion:]_block_invoke_2
+ ___block_descriptor_48_e8_32s40bs_e5_v8?0l
+ ___block_descriptor_48_e8_32s40s_e28_v16?0"NSAttributedString"8l
+ ___block_descriptor_56_e8_32s40s48s_e28_v16?0"NSAttributedString"8l
+ ___block_descriptor_57_e8_32s40s48bs_e5_v8?0l
+ __block_literal_global.174
+ __block_literal_global.44
+ _objc_msgSend$actionDelegate
+ _objc_msgSend$detectLinksInString:insertingIsolates:completion:
+ _objc_msgSend$expandURL
+ _objc_msgSend$initWithURL:forGadget:representsEventURL:
+ _objc_msgSend$prioritizedURLForDisplay
+ _objc_msgSend$rangeOfComposedCharacterSequenceAtIndex:
+ _objc_msgSend$setActionDelegate:
+ _objc_msgSend$setAttributedStringValueIfLinksHaveChanged:
+ _objc_msgSend$shouldTrimNotes
+ _objc_msgSend$substringToIndex:
+ _objc_msgSend$updateStringDuringEditing:
+ _objc_msgSend$updateStringValue:updateEvenIfEditing:
+ _objc_msgSend$updateTrimmedNotes
- -[EKUIVirtualConference initWithURL:displayURL:forGadget:]
- GCC_except_table31
- OBJC_IVAR_$_EKUIVirtualConference._displayurl
- __37-[CalUIResizingTextField updateLinks]_block_invoke.140
- __37-[CalUIResizingTextField updateLinks]_block_invoke.142
- __37-[CalUIResizingTextField updateLinks]_block_invoke_2.143
- ___37-[CalUIResizingTextField updateLinks]_block_invoke_2
- ___block_descriptor_57_e8_32s40s48s_e5_v8?0l
- __block_literal_global.168
- __block_literal_global.27
- _objc_msgSend$initWithURL:displayURL:forGadget:
- _objc_retainAutoreleaseReturnValue

```

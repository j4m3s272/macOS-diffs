## EventKitUI

> `/System/iOSSupport/System/Library/Frameworks/EventKitUI.framework/Versions/A/EventKitUI`

```diff

-1529.0.0.0.0
-  __TEXT.__text: 0x1d07b4
+1529.1.9.0.0
+  __TEXT.__text: 0x1d21bc
   __TEXT.__auth_stubs: 0x2240
-  __TEXT.__objc_methlist: 0x1ebf4
-  __TEXT.__const: 0x25b4
-  __TEXT.__cstring: 0xd3f1
+  __TEXT.__objc_methlist: 0x1ecfc
+  __TEXT.__const: 0x2854
+  __TEXT.__cstring: 0xd421
   __TEXT.__oslogstring: 0x751d
-  __TEXT.__gcc_except_tab: 0x42a0
+  __TEXT.__gcc_except_tab: 0x42b0
   __TEXT.__ustring: 0x862
   __TEXT.__dlopen_cstrs: 0x226
   __TEXT.__constg_swiftt: 0x1870

   __TEXT.__swift5_proto: 0xe4
   __TEXT.__swift_as_entry: 0x10
   __TEXT.__swift_as_ret: 0x10
-  __TEXT.__unwind_info: 0x74d0
+  __TEXT.__unwind_info: 0x74f8
   __TEXT.__eh_frame: 0x5d0
-  __TEXT.__objc_classname: 0x4160
-  __TEXT.__objc_methname: 0x444aa
-  __TEXT.__objc_methtype: 0xbdd7
-  __TEXT.__objc_stubs: 0x30de0
-  __DATA_CONST.__got: 0x1838
+  __TEXT.__objc_classname: 0x4170
+  __TEXT.__objc_methname: 0x446d7
+  __TEXT.__objc_methtype: 0xbe69
+  __TEXT.__objc_stubs: 0x30f20
+  __DATA_CONST.__got: 0x1840
   __DATA_CONST.__const: 0x44f8
   __DATA_CONST.__objc_classlist: 0xc48
   __DATA_CONST.__objc_catlist: 0x78
-  __DATA_CONST.__objc_protolist: 0x5f0
+  __DATA_CONST.__objc_protolist: 0x5f8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xf1c8
+  __DATA_CONST.__objc_selrefs: 0xf240
   __DATA_CONST.__objc_protorefs: 0xd8
   __DATA_CONST.__objc_superrefs: 0x8a8
   __DATA_CONST.__objc_arraydata: 0x1b8
   __AUTH_CONST.__auth_got: 0x1130
   __AUTH_CONST.__auth_ptr: 0x300
   __AUTH_CONST.__const: 0x27a8
-  __AUTH_CONST.__cfstring: 0xab20
-  __AUTH_CONST.__objc_const: 0x30050
+  __AUTH_CONST.__cfstring: 0xab40
+  __AUTH_CONST.__objc_const: 0x30118
   __AUTH_CONST.__objc_arrayobj: 0x1e0
-  __AUTH_CONST.__objc_intobj: 0x468
+  __AUTH_CONST.__objc_intobj: 0x480
   __AUTH_CONST.__objc_doubleobj: 0x70
   __AUTH_CONST.__objc_dictobj: 0xc8
   __AUTH_CONST.__objc_floatobj: 0x10
   __AUTH.__objc_data: 0x7af8
   __AUTH.__data: 0xbc8
-  __DATA.__objc_ivar: 0x250c
-  __DATA.__data: 0x4920
+  __DATA.__objc_ivar: 0x2518
+  __DATA.__data: 0x4980
   __DATA.__bss: 0x15e0
   __DATA.__common: 0x218
   __DATA_DIRTY.__objc_data: 0x13b0

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: CFD3549C-94E1-37AB-A4D6-4B3998758D1F
-  Functions: 11677
-  Symbols:   24642
+  UUID: D4285CA5-2583-3B17-98BB-73F4BE8AB4E6
+  Functions: 11689
+  Symbols:   24676
   CStrings:  0
 
Symbols:
+ +[EKEventDetailTextCell maxHeight]
+ +[EKUIEventStatusButtonsView _estimatedTotalButtonWidthForTitles:attributes:]
+ -[EKAddHolidayCalendarEditor viewWillLayoutSubviews]
+ -[EKDayOccurrenceView displayLayer:]
+ -[EKDayOccurrenceView editContextMenuPresented]
+ -[EKDayOccurrenceView requestContent:completion:]
+ -[EKDayOccurrenceView synchronouslyRenderContentOnNextDisplay]
+ -[EKDayView setTrailingMargin:]
+ -[EKDayView trailingMargin]
+ -[EKDayViewContentItem synchronouslyRenderContentOnNextDisplay]
+ -[EKDayViewWithGutters _updateTopLabelsContainerHeight]
+ -[EKEventDetailAttendeesCellModel blockListCacheUpdated:]
+ -[EKEventDetailAttendeesCellModel collectAndResetBlockedParticipants:]
+ -[EKUIEventStatusButtonsView _configureButton:forAction:isLargeSize:totalButtonWidth:]
+ -[EKUIEventStatusButtonsView _shouldCheckForLowSpaceInsets]
+ -[EKUIEventStatusButtonsView _shouldUseLowSpaceContentInsetsForTotalButtonWidth:]
+ GCC_except_table109
+ GCC_except_table120
+ GCC_except_table126
+ GCC_except_table128
+ GCC_except_table134
+ GCC_except_table138
+ GCC_except_table140
+ GCC_except_table142
+ GCC_except_table144
+ GCC_except_table148
+ GCC_except_table150
+ GCC_except_table155
+ GCC_except_table203
+ GCC_except_table74
+ GCC_except_table90
+ OBJC_IVAR_$_EKDayOccurrenceView._needSynchronousRender
+ OBJC_IVAR_$_EKDayView._trailingMargin
+ OBJC_IVAR_$_EKDayViewContentItem._synchronouslyRenderContentOnNextDisplay
+ _CalBlockListCacheUpdatedNotification
+ __OBJC_$_CLASS_METHODS_EKEventDetailTextCell
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_CALayerDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CALayerDelegate
+ __OBJC_$_PROTOCOL_REFS_CALayerDelegate
+ __OBJC_LABEL_PROTOCOL_$_CALayerDelegate
+ __OBJC_PROTOCOL_$_CALayerDelegate
+ ___49-[EKDayOccurrenceView requestContent:completion:]_block_invoke
+ ___86-[EKUIEventStatusButtonsView _configureButton:forAction:isLargeSize:totalButtonWidth:]_block_invoke
+ ___block_descriptor_56_e8_32s40s48r_e12_v24?0Q8^B16ls32l8s40l8r48l8
+ ___block_descriptor_64_e8_32s40s48s56r_e47_v32?0"NSIndexSet"8"NSIndexSet"16"NSError"24ls32l8s40l8s48l8r56l8
+ ___block_descriptor_64_e8_32s40w_e18_v16?0"UIButton"8lw40l8s32l8
+ ___block_descriptor_67_e8_32s40s48s_e8_v12?0B8ls32l8s40l8s48l8
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.279
+ __block_literal_global.293
+ _objc_msgSend$_configureButton:forAction:isLargeSize:totalButtonWidth:
+ _objc_msgSend$_estimatedTotalButtonWidthForTitles:attributes:
+ _objc_msgSend$_shouldCheckForLowSpaceInsets
+ _objc_msgSend$_shouldUseLowSpaceContentInsetsForTotalButtonWidth:
+ _objc_msgSend$_updateTopLabelsContainerHeight
+ _objc_msgSend$batchCachedEmails:phoneNumbers:completionHandler:
+ _objc_msgSend$collectAndResetBlockedParticipants:
+ _objc_msgSend$dayViewControllerShouldDrawTodaySynchronously:
+ _objc_msgSend$initWithBarButtonSystemItem:menu:
+ _objc_msgSend$requestContent:completion:
+ _objc_msgSend$setTrailingMargin:
+ _objc_msgSend$synchronouslyRenderContentOnNextDisplay
+ _objc_msgSend$trailingMargin
- -[EKUIEventStatusButtonsView _configureButton:forAction:isLargeSize:]
- -[EKUIEventStatusButtonsView _newButtonForAction:]
- GCC_except_table108
- GCC_except_table119
- GCC_except_table125
- GCC_except_table127
- GCC_except_table133
- GCC_except_table137
- GCC_except_table139
- GCC_except_table141
- GCC_except_table143
- GCC_except_table145
- GCC_except_table149
- GCC_except_table153
- GCC_except_table156
- GCC_except_table202
- GCC_except_table71
- GCC_except_table86
- GCC_except_table98
- ___57-[EKDayOccurrenceView requestContentIfNeeded:completion:]_block_invoke
- ___69-[EKUIEventStatusButtonsView _configureButton:forAction:isLargeSize:]_block_invoke
- ___block_descriptor_48_e8_32s40w_e52_v24?0"<UITraitEnvironment>"8"UITraitCollection"16lw40l8s32l8
- ___block_descriptor_56_e8_32s40s48r_e47_v32?0"NSIndexSet"8"NSIndexSet"16"NSError"24ls32l8s40l8r48l8
- ___block_descriptor_64_e8_32s40s48w_e18_v16?0"UIButton"8lw48l8s32l8s40l8
- ___block_descriptor_66_e8_32s40s48s_e8_v12?0B8ls32l8s40l8s48l8
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.277
- __block_literal_global.291
- _objc_msgSend$_configureButton:forAction:isLargeSize:
- _objc_msgSend$batchLookupEmails:phoneNumbers:completionHandler:
- _objc_msgSend$dayViewControllerShouldDrawSynchronously:

```

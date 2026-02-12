## AXRuntime

> `/System/Library/PrivateFrameworks/AXRuntime.framework/Versions/A/AXRuntime`

```diff

-3190.3.0.0.0
-  __TEXT.__text: 0x43ab8
+3191.7.9.0.0
+  __TEXT.__text: 0x43c00
   __TEXT.__auth_stubs: 0x1190
-  __TEXT.__objc_methlist: 0x3138
-  __TEXT.__const: 0x420
-  __TEXT.__cstring: 0x555e
+  __TEXT.__objc_methlist: 0x3220
+  __TEXT.__const: 0x430
+  __TEXT.__cstring: 0x560d
   __TEXT.__oslogstring: 0xe81
   __TEXT.__gcc_except_tab: 0x6a0
   __TEXT.__ustring: 0x4
   __TEXT.__dlopen_cstrs: 0xbb
   __TEXT.__unwind_info: 0x10f8
   __TEXT.__objc_classname: 0x2d3
-  __TEXT.__objc_methname: 0x6e18
-  __TEXT.__objc_methtype: 0x119b
-  __TEXT.__objc_stubs: 0x4e60
+  __TEXT.__objc_methname: 0x72c9
+  __TEXT.__objc_methtype: 0x120a
+  __TEXT.__objc_stubs: 0x4e80
   __DATA_CONST.__got: 0x2a0
   __DATA_CONST.__const: 0x828
   __DATA_CONST.__objc_classlist: 0xc0
   __DATA_CONST.__objc_catlist: 0x48
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1eb8
+  __DATA_CONST.__objc_selrefs: 0x1f50
   __DATA_CONST.__objc_superrefs: 0x98
   __DATA_CONST.__objc_arraydata: 0xb8
   __AUTH_CONST.__auth_got: 0x8d8
   __AUTH_CONST.__auth_ptr: 0x38
   __AUTH_CONST.__const: 0x1340
-  __AUTH_CONST.__cfstring: 0x4cc0
-  __AUTH_CONST.__objc_const: 0x31f0
+  __AUTH_CONST.__cfstring: 0x4d60
+  __AUTH_CONST.__objc_const: 0x3370
   __AUTH_CONST.__objc_intobj: 0x1560
   __AUTH_CONST.__objc_arrayobj: 0x78
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH.__objc_data: 0x4b0
-  __DATA.__objc_ivar: 0x1cc
-  __DATA.__data: 0x820
+  __DATA.__objc_ivar: 0x1ec
+  __DATA.__data: 0x848
   __DATA.__bss: 0x198
   __DATA.__common: 0x20
   __DATA_DIRTY.__objc_data: 0x2d0

   - /usr/lib/libAccessibility.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 928BB516-F0EB-348A-B162-EA1A6A0DAB6A
-  Functions: 1571
-  Symbols:   3672
+  UUID: B022845A-267D-31F3-8689-AE56185FD6C0
+  Functions: 1590
+  Symbols:   3705
   CStrings:  0
 
Symbols:
+ +[AXElement elementAtCoordinate:withVisualPadding:allowSameProcess:]
+ +[AXElement elementAtCoordinate:withVisualPadding:displayID:allowSameProcess:]
+ +[AXUIElement uiElementAtCoordinate:displayId:allowSameProcess:]
+ +[AXUIElement uiElementAtCoordinate:forApplication:contextId:displayId:allowSameProcess:]
+ -[AXElementFetcher fetchEventAlertAppearedDelay]
+ -[AXElementFetcher fetchEventAppTransitionDelay]
+ -[AXElementFetcher fetchEventDefaultDelay]
+ -[AXElementFetcher fetchEventLayoutChangeDelay]
+ -[AXElementFetcher fetchEventOrientationChangeDelay]
+ -[AXElementFetcher fetchEventScreenChangeDelay]
+ -[AXElementFetcher fetchEventScrolledByPageDelay]
+ -[AXElementFetcher fetchEventUserRequestedDelay]
+ -[AXElementFetcher setFetchEventAlertAppearedDelay:]
+ -[AXElementFetcher setFetchEventAppTransitionDelay:]
+ -[AXElementFetcher setFetchEventDefaultDelay:]
+ -[AXElementFetcher setFetchEventLayoutChangeDelay:]
+ -[AXElementFetcher setFetchEventOrientationChangeDelay:]
+ -[AXElementFetcher setFetchEventScreenChangeDelay:]
+ -[AXElementFetcher setFetchEventScrolledByPageDelay:]
+ -[AXElementFetcher setFetchEventUserRequestedDelay:]
+ GCC_except_table252
+ GCC_except_table55
+ GCC_except_table68
+ OBJC_IVAR_$_AXElementFetcher._fetchEventAlertAppearedDelay
+ OBJC_IVAR_$_AXElementFetcher._fetchEventAppTransitionDelay
+ OBJC_IVAR_$_AXElementFetcher._fetchEventDefaultDelay
+ OBJC_IVAR_$_AXElementFetcher._fetchEventLayoutChangeDelay
+ OBJC_IVAR_$_AXElementFetcher._fetchEventOrientationChangeDelay
+ OBJC_IVAR_$_AXElementFetcher._fetchEventScreenChangeDelay
+ OBJC_IVAR_$_AXElementFetcher._fetchEventScrolledByPageDelay
+ OBJC_IVAR_$_AXElementFetcher._fetchEventUserRequestedDelay
+ __block_literal_global.564
+ _kAXAnnouncementTypeWindowingStashedSound
+ _kAXAnnouncementTypeWindowingUnstashedSound
+ _kAXScreenChangeMenuBar
+ _kAXValueChangeUserInfoKeyIsHoverTypingOnly
+ _kAXValueHoverTypingInputFrame
+ _objc_msgSend$elementAtCoordinate:withVisualPadding:displayID:allowSameProcess:
+ _objc_msgSend$uiElementAtCoordinate:displayId:allowSameProcess:
+ _objc_msgSend$uiElementAtCoordinate:forApplication:contextId:displayId:allowSameProcess:
- +[AXUIElement uiElementAtCoordinate:forApplication:contextId:displayId:]
- GCC_except_table250
- GCC_except_table31
- GCC_except_table66
- __block_literal_global.549
- _objc_msgSend$elementAtCoordinate:withVisualPadding:displayID:
- _objc_msgSend$uiElementAtCoordinate:forApplication:contextId:displayId:

```

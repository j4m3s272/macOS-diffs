## VideosUICore

> `/System/Library/PrivateFrameworks/VideosUICore.framework/Versions/A/VideosUICore`

```diff

-1061.30.15.0.1
-  __TEXT.__text: 0x335e8
-  __TEXT.__auth_stubs: 0x8b0
-  __TEXT.__objc_methlist: 0x5244
-  __TEXT.__const: 0x198
-  __TEXT.__cstring: 0x2d37
-  __TEXT.__oslogstring: 0xc1e
-  __TEXT.__gcc_except_tab: 0x700
+1061.40.60.0.0
+  __TEXT.__text: 0x35488
+  __TEXT.__auth_stubs: 0x8c0
+  __TEXT.__objc_methlist: 0x531c
+  __TEXT.__const: 0x1a0
+  __TEXT.__cstring: 0x2f11
+  __TEXT.__oslogstring: 0xc4b
+  __TEXT.__gcc_except_tab: 0x684
   __TEXT.__ustring: 0x6a
-  __TEXT.__unwind_info: 0xf90
-  __TEXT.__objc_classname: 0x9df
-  __TEXT.__objc_methname: 0xddb9
-  __TEXT.__objc_methtype: 0x1bcd
-  __TEXT.__objc_stubs: 0x88e0
-  __DATA_CONST.__got: 0x658
-  __DATA_CONST.__const: 0xea0
+  __TEXT.__unwind_info: 0x11a0
+  __TEXT.__objc_classname: 0x9e0
+  __TEXT.__objc_methname: 0xe081
+  __TEXT.__objc_methtype: 0x1c14
+  __TEXT.__objc_stubs: 0x8920
+  __DATA_CONST.__got: 0x670
+  __DATA_CONST.__const: 0xeb8
   __DATA_CONST.__objc_classlist: 0x290
   __DATA_CONST.__objc_catlist: 0xb0
   __DATA_CONST.__objc_protolist: 0x80
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3600
+  __DATA_CONST.__objc_selrefs: 0x3670
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x1c8
   __DATA_CONST.__objc_arraydata: 0x20
-  __AUTH_CONST.__auth_got: 0x468
-  __AUTH_CONST.__const: 0x1080
-  __AUTH_CONST.__cfstring: 0x57a0
-  __AUTH_CONST.__objc_const: 0x89d0
+  __AUTH_CONST.__auth_got: 0x470
+  __AUTH_CONST.__const: 0x10a0
+  __AUTH_CONST.__cfstring: 0x5a00
+  __AUTH_CONST.__objc_const: 0x8ae8
   __AUTH_CONST.__objc_intobj: 0x2e8
   __AUTH_CONST.__objc_doubleobj: 0xc0
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH.__objc_data: 0xbe0
-  __DATA.__objc_ivar: 0x5a4
-  __DATA.__data: 0x6c0
-  __DATA.__bss: 0x70
+  __DATA.__objc_ivar: 0x5b8
+  __DATA.__data: 0x6c8
+  __DATA.__bss: 0x88
   __DATA_DIRTY.__objc_data: 0xdc0
-  __DATA_DIRTY.__data: 0x10
+  __DATA_DIRTY.__data: 0x8
   __DATA_DIRTY.__bss: 0x1d8
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/ApplicationServices.framework/Versions/A/ApplicationServices

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: B5ED10D7-C6A0-3AD1-B2FD-55A837504CE2
-  Functions: 1803
-  Symbols:   4661
+  UUID: 0BBD38FA-A04C-31B5-97A6-35CC12245F65
+  Functions: 1825
+  Symbols:   4701
   CStrings:  0
 
Symbols:
+ +[VUIDevice isPhoneOrPad]
+ +[VUIImageFactory URLFromSource:extension:p3Specifier:cropCode:imageSize:displayScaleIsPointMultiplier:centerGrowth:focusSizeIncrease:displayScale:]
+ +[VUIImageFactory URLFromSource:extension:p3Specifier:cropCode:imageSize:displayScaleIsPointMultiplier:centerGrowth:focusSizeIncrease:displayScale:].cold.1
+ -[NSViewController(VUIControllerPresenter) presentedViewController]
+ -[NSViewController(VideosUICore) setVuiSkipsAccessibilityFocusNotification:]
+ -[NSViewController(VideosUICore) vuiSkipsAccessibilityFocusNotification]
+ -[VUIDebugDefaults closeSynchronizedStreamsOnBroadcastEnd]
+ -[VUIDebugDefaults dealloc]
+ -[VUIDebugDefaults requireLSPPToRemoveFromMultiview]
+ -[VUIDebugDefaults setCloseSynchronizedStreamsOnBroadcastEnd:]
+ -[VUIDebugDefaults setRequireLSPPToRemoveFromMultiview:]
+ -[VUIDebugDefaults userDefaultsDidChange:]
+ -[VUIDefaultNSViewControllerPresentationAnimator adjustModalWidthForWindow:]
+ -[VUIDefaultNSViewControllerPresentationAnimator windowDidResize:]
+ -[VUIFeatureManager osFeatureFlagsJSON].cold.1
+ -[VUIImage uiImageWithScale:]
+ -[VUINoClickThroughView accessibilityChildren]
+ -[VUIRemoteImageDescriptor displayScale]
+ -[VUIRemoteImageDescriptor setDisplayScale:]
+ GCC_except_table17
+ GCC_except_table68
+ OBJC_IVAR_$_VUIDebugDefaults._closeSynchronizedStreamsOnBroadcastEnd
+ OBJC_IVAR_$_VUIDebugDefaults._requireLSPPToRemoveFromMultiview
+ OBJC_IVAR_$_VUIDefaultNSViewControllerPresentationAnimator._desiredModalWidth
+ OBJC_IVAR_$_VUIDefaultNSViewControllerPresentationAnimator._presentedViewController
+ OBJC_IVAR_$_VUIRemoteImageDescriptor._displayScale
+ URLFromSource:extension:p3Specifier:cropCode:imageSize:displayScaleIsPointMultiplier:centerGrowth:focusSizeIncrease:displayScale:.mainScreenDisplayScale
+ URLFromSource:extension:p3Specifier:cropCode:imageSize:displayScaleIsPointMultiplier:centerGrowth:focusSizeIncrease:displayScale:.onceToken
+ _NSAccessibilityFocusedUIElementChangedNotification
+ _NSAccessibilityGroupRole
+ _NSAccessibilityPostNotification
+ _NSAccessibilityUnignoredChildren
+ _NSUserDefaultsDidChangeNotification
+ _NSWindowDidResizeNotification
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ _VUIDefaultsCloseSynchronizedStreamsOnBroadcastEnd
+ _VUIDefaultsIsTapToRadarEnabled
+ _VUIDefaultsRequireLSPPToRemoveFromMultiview
+ _VUISkipsAccessibilityFocusNotificationKey
+ __105-[VUIDefaultNSViewControllerPresentationAnimator animatePresentationOfViewController:fromViewController:]_block_invoke.6
+ __105-[VUIDefaultNSViewControllerPresentationAnimator animatePresentationOfViewController:fromViewController:]_block_invoke.8
+ ___148+[VUIImageFactory URLFromSource:extension:p3Specifier:cropCode:imageSize:displayScaleIsPointMultiplier:centerGrowth:focusSizeIncrease:displayScale:]_block_invoke
+ ___39-[VUIFeatureManager osFeatureFlagsJSON]_block_invoke
+ ___76-[VUIDefaultNSViewControllerPresentationAnimator adjustModalWidthForWindow:]_block_invoke
+ __block_literal_global.78
+ _objc_msgSend$URLFromSource:extension:p3Specifier:cropCode:imageSize:displayScaleIsPointMultiplier:centerGrowth:focusSizeIncrease:displayScale:
+ _objc_msgSend$adjustModalWidthForWindow:
+ _objc_msgSend$vuiSkipsAccessibilityFocusNotification
+ osFeatureFlagsJSON.sparkleEnabledDefaultsValue
+ osFeatureFlagsJSON.sparkleOnceToken
- +[VUIImageFactory URLFromSource:extension:p3Specifier:cropCode:imageSize:displayScaleIsPointMultiplier:centerGrowth:focusSizeIncrease:].cold.1
- GCC_except_table16
- GCC_except_table66
- URLFromSource:extension:p3Specifier:cropCode:imageSize:displayScaleIsPointMultiplier:centerGrowth:focusSizeIncrease:.onceToken
- URLFromSource:extension:p3Specifier:cropCode:imageSize:displayScaleIsPointMultiplier:centerGrowth:focusSizeIncrease:.sPointMultiplier
- _NSAccessibilityWindowRole
- __105-[VUIDefaultNSViewControllerPresentationAnimator animatePresentationOfViewController:fromViewController:]_block_invoke.3
- __105-[VUIDefaultNSViewControllerPresentationAnimator animatePresentationOfViewController:fromViewController:]_block_invoke.5
- ___135+[VUIImageFactory URLFromSource:extension:p3Specifier:cropCode:imageSize:displayScaleIsPointMultiplier:centerGrowth:focusSizeIncrease:]_block_invoke
- ___90+[VUIPagePerformanceController postNotificationForImageProxy:withLoadingStatus:withError:]_block_invoke
- _objc_msgSend$URLFromSource:extension:p3Specifier:cropCode:imageSize:displayScaleIsPointMultiplier:centerGrowth:focusSizeIncrease:
- _objc_retainAutoreleaseReturnValue

```

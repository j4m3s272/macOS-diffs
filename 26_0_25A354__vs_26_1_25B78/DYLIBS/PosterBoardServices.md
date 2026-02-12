## PosterBoardServices

> `/System/iOSSupport/System/Library/PrivateFrameworks/PosterBoardServices.framework/Versions/A/PosterBoardServices`

```diff

-290.0.0.0.0
-  __TEXT.__text: 0x467a8
-  __TEXT.__auth_stubs: 0xa50
-  __TEXT.__objc_methlist: 0x373c
-  __TEXT.__const: 0x150
-  __TEXT.__cstring: 0x4518
-  __TEXT.__gcc_except_tab: 0x788
-  __TEXT.__oslogstring: 0x282b
-  __TEXT.__dlopen_cstrs: 0x203
-  __TEXT.__unwind_info: 0xf00
-  __TEXT.__objc_classname: 0x855
-  __TEXT.__objc_methname: 0x99cd
-  __TEXT.__objc_methtype: 0x1a10
-  __TEXT.__objc_stubs: 0x5380
-  __DATA_CONST.__got: 0x410
-  __DATA_CONST.__const: 0x1078
-  __DATA_CONST.__objc_classlist: 0x200
+304.1.3.400.0
+  __TEXT.__text: 0x48a94
+  __TEXT.__auth_stubs: 0xaf0
+  __TEXT.__objc_methlist: 0x391c
+  __TEXT.__const: 0x140
+  __TEXT.__cstring: 0x4739
+  __TEXT.__gcc_except_tab: 0x90c
+  __TEXT.__oslogstring: 0x2867
+  __TEXT.__dlopen_cstrs: 0x244
+  __TEXT.__unwind_info: 0xf98
+  __TEXT.__objc_classname: 0x874
+  __TEXT.__objc_methname: 0x9e49
+  __TEXT.__objc_methtype: 0x1ac0
+  __TEXT.__objc_stubs: 0x55c0
+  __DATA_CONST.__got: 0x438
+  __DATA_CONST.__const: 0x1128
+  __DATA_CONST.__objc_classlist: 0x210
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1c78
+  __DATA_CONST.__objc_selrefs: 0x1d58
   __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0x1b8
-  __AUTH_CONST.__auth_got: 0x538
+  __DATA_CONST.__objc_superrefs: 0x1c8
+  __AUTH_CONST.__auth_got: 0x588
   __AUTH_CONST.__const: 0x340
-  __AUTH_CONST.__cfstring: 0x3380
-  __AUTH_CONST.__objc_const: 0xb528
+  __AUTH_CONST.__cfstring: 0x3680
+  __AUTH_CONST.__objc_const: 0xbd68
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0xaf0
-  __DATA.__objc_ivar: 0x3e8
+  __AUTH.__objc_data: 0xb90
+  __DATA.__objc_ivar: 0x414
   __DATA.__data: 0x5c0
-  __DATA.__bss: 0x78
+  __DATA.__bss: 0x98
   __DATA_DIRTY.__objc_data: 0x910
   __DATA_DIRTY.__bss: 0x88
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libarchive.2.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 4D4372DC-BF8B-3E57-A94E-12770A7D4362
-  Functions: 1596
-  Symbols:   3954
+  UUID: 3CDC632F-E544-3F0E-85FB-CCFCF4C42B30
+  Functions: 1647
+  Symbols:   4090
   CStrings:  0
 
Symbols:
+ +[PRSDisplayInfo supportsBSXPCSecureCoding]
+ +[PRSDisplayInfo supportsSecureCoding]
+ +[PRSHostContext hostContextWithCompletion:]
+ +[PRSHostContext new]
+ +[PRSHostContext supportsBSXPCSecureCoding]
+ +[PRSHostContext supportsSecureCoding]
+ -[PRSDisplayInfo .cxx_destruct]
+ -[PRSDisplayInfo bounds]
+ -[PRSDisplayInfo description]
+ -[PRSDisplayInfo encodeWithBSXPCCoder:]
+ -[PRSDisplayInfo encodeWithCoder:]
+ -[PRSDisplayInfo hardwareIdentifier]
+ -[PRSDisplayInfo hash]
+ -[PRSDisplayInfo initWithBSXPCCoder:]
+ -[PRSDisplayInfo initWithCoder:]
+ -[PRSDisplayInfo initWithHardwareIdentifier:interfaceOrientation:bounds:pointScale:isMainDisplay:]
+ -[PRSDisplayInfo initWithHardwareIdentifier:interfaceOrientation:bounds:pointScale:isMainDisplay:].cold.1
+ -[PRSDisplayInfo interfaceOrientation]
+ -[PRSDisplayInfo isEqual:]
+ -[PRSDisplayInfo isMainDisplay]
+ -[PRSDisplayInfo pointScale]
+ -[PRSHostContext .cxx_destruct]
+ -[PRSHostContext auditToken]
+ -[PRSHostContext connectedDisplays]
+ -[PRSHostContext description]
+ -[PRSHostContext encodeWithBSXPCCoder:]
+ -[PRSHostContext encodeWithCoder:]
+ -[PRSHostContext hash]
+ -[PRSHostContext hostApplicationIdentifier]
+ -[PRSHostContext initWithAuditToken:primaryDisplay:connectedDisplays:hostApplicationIdentifier:userInterfaceStyle:]
+ -[PRSHostContext initWithBSXPCCoder:]
+ -[PRSHostContext initWithCoder:]
+ -[PRSHostContext init]
+ -[PRSHostContext isEqual:]
+ -[PRSHostContext primaryDisplayInfo]
+ -[PRSHostContext userInterfaceStyle]
+ -[PRSPosterSnapshotRequest hostContext]
+ -[PRSPosterSnapshotRequest setHostContext:]
+ -[PRSServer overnightUpdate:completion:]
+ -[PRSServer prewarm:completion:]
+ OBJC_IVAR_$_PRSDisplayInfo._bounds
+ OBJC_IVAR_$_PRSDisplayInfo._hardwareIdentifier
+ OBJC_IVAR_$_PRSDisplayInfo._interfaceOrientation
+ OBJC_IVAR_$_PRSDisplayInfo._isMainDisplay
+ OBJC_IVAR_$_PRSDisplayInfo._pointScale
+ OBJC_IVAR_$_PRSHostContext._auditToken
+ OBJC_IVAR_$_PRSHostContext._connectedDisplays
+ OBJC_IVAR_$_PRSHostContext._hostApplicationIdentifier
+ OBJC_IVAR_$_PRSHostContext._primaryDisplayInfo
+ OBJC_IVAR_$_PRSHostContext._userInterfaceStyle
+ OBJC_IVAR_$_PRSPosterSnapshotRequest._hostContext
+ UIKitLibrary.cold.1
+ _BSDispatchMain
+ _BSDispatchQueueAssertMain
+ _BSInterfaceOrientationIsValid
+ _BSRectFromValue
+ _BSValueWithRect
+ _CFDataGetLength
+ _CGRectEqualToRect
+ _OBJC_CLASS_$_BSAuditToken
+ _OBJC_CLASS_$_NSValue
+ _OBJC_CLASS_$_PRSDisplayInfo
+ _OBJC_CLASS_$_PRSHostContext
+ _OBJC_EHTYPE_$_NSException
+ _OBJC_METACLASS_$_PRSDisplayInfo
+ _OBJC_METACLASS_$_PRSHostContext
+ _UIKitLibrary
+ __112-[PRSExternalSystemService updateHomeScreenImageForLockScreenPoster:withImageAtURL:selectLockPoster:completion:]_block_invoke.65
+ __112-[PRSExternalSystemService updateHomeScreenImageForLockScreenPoster:withImageAtURL:selectLockPoster:completion:]_block_invoke.65.cold.1
+ __36-[PRSService prewarmWithCompletion:]_block_invoke_2.cold.1
+ __44-[PRSService overnightUpdateWithCompletion:]_block_invoke_2.cold.1
+ __57-[PRSService fetchPosterSnapshotsWithRequest:completion:]_block_invoke_2.cold.1
+ __64-[PRSService _selectConfigurationAndRefreshSnapshot:completion:]_block_invoke.140
+ __64-[PRSService _selectConfigurationAndRefreshSnapshot:completion:]_block_invoke.140.cold.1
+ __77-[PRSService createAndSelectLegacyPosterConfigurationIfNeededWithCompletion:]_block_invoke.138
+ __97-[PRSExternalSystemService resetLockScreenWallpapersToImageAtURL:homeScreenWallpaper:completion:]_block_invoke.104.cold.1
+ __97-[PRSExternalSystemService resetLockScreenWallpapersToImageAtURL:homeScreenWallpaper:completion:]_block_invoke.105
+ __97-[PRSExternalSystemService resetLockScreenWallpapersToImageAtURL:homeScreenWallpaper:completion:]_block_invoke.108
+ __97-[PRSExternalSystemService resetLockScreenWallpapersToImageAtURL:homeScreenWallpaper:completion:]_block_invoke.110
+ __97-[PRSExternalSystemService resetLockScreenWallpapersToImageAtURL:homeScreenWallpaper:completion:]_block_invoke.110.cold.1
+ __97-[PRSExternalSystemService resetLockScreenWallpapersToImageAtURL:homeScreenWallpaper:completion:]_block_invoke.99
+ __97-[PRSExternalSystemService resetLockScreenWallpapersToImageAtURL:homeScreenWallpaper:completion:]_block_invoke.99.cold.1
+ __OBJC_$_CLASS_METHODS_PRSDisplayInfo
+ __OBJC_$_CLASS_METHODS_PRSHostContext
+ __OBJC_$_CLASS_PROP_LIST_PRSDisplayInfo
+ __OBJC_$_CLASS_PROP_LIST_PRSHostContext
+ __OBJC_$_INSTANCE_METHODS_PRSDisplayInfo
+ __OBJC_$_INSTANCE_METHODS_PRSHostContext
+ __OBJC_$_INSTANCE_VARIABLES_PRSDisplayInfo
+ __OBJC_$_INSTANCE_VARIABLES_PRSHostContext
+ __OBJC_$_PROP_LIST_PRSDisplayInfo
+ __OBJC_$_PROP_LIST_PRSHostContext
+ __OBJC_CLASS_PROTOCOLS_$_PRSDisplayInfo
+ __OBJC_CLASS_PROTOCOLS_$_PRSHostContext
+ __OBJC_CLASS_RO_$_PRSDisplayInfo
+ __OBJC_CLASS_RO_$_PRSHostContext
+ __OBJC_METACLASS_RO_$_PRSDisplayInfo
+ __OBJC_METACLASS_RO_$_PRSHostContext
+ ___36-[PRSService prewarmWithCompletion:]_block_invoke_2
+ ___44+[PRSHostContext hostContextWithCompletion:]_block_invoke
+ ___44-[PRSService overnightUpdateWithCompletion:]_block_invoke_2
+ ___57-[PRSService fetchPosterSnapshotsWithRequest:completion:]_block_invoke_2
+ ___block_descriptor_40_e8_32bs_e5_v8?0ls32l8
+ ___block_descriptor_49_e8_32s40bs_e56_v32?0"PRSPosterConfiguration"8"NSArray"16"NSError"24ls40l8s32l8
+ ___block_descriptor_64_e8_32s40s48bs_e24_v16?0"PRSHostContext"8ls32l8s40l8s48l8
+ ___getUIApplicationClass_block_invoke
+ ___getUIScreenClass_block_invoke
+ ___getUIWindowSceneClass_block_invoke
+ __getUIApplicationClass_block_invoke.cold.1
+ __getUIScreenClass_block_invoke.cold.1
+ __getUIWindowSceneClass_block_invoke.cold.1
+ _objc_begin_catch
+ _objc_end_catch
+ _objc_msgSend$appendBool:withName:ifEqualTo:
+ _objc_msgSend$appendFloat:withName:
+ _objc_msgSend$appendInt64:withName:
+ _objc_msgSend$appendRect:withName:
+ _objc_msgSend$bounds
+ _objc_msgSend$bundleID
+ _objc_msgSend$connectedScenes
+ _objc_msgSend$displayConfiguration
+ _objc_msgSend$hardwareIdentifier
+ _objc_msgSend$hostContextWithCompletion:
+ _objc_msgSend$initWithAuditToken:primaryDisplay:connectedDisplays:hostApplicationIdentifier:userInterfaceStyle:
+ _objc_msgSend$initWithHardwareIdentifier:interfaceOrientation:bounds:pointScale:isMainDisplay:
+ _objc_msgSend$interfaceOrientation
+ _objc_msgSend$isMainDisplay
+ _objc_msgSend$overnightUpdate:completion:
+ _objc_msgSend$performSelector:
+ _objc_msgSend$prewarm:completion:
+ _objc_msgSend$server:overnightUpdate:completion:
+ _objc_msgSend$server:prewarm:completion:
+ _objc_msgSend$setHostContext:
+ _objc_msgSend$tokenForCurrentProcess
+ _objc_msgSend$valueForKey:
+ _objc_opt_respondsToSelector
+ getUIApplicationClass.softClass
+ getUIScreenClass.softClass
+ getUIWindowSceneClass.softClass
- -[PRSServer overnightUpdateWithCompletion:]
- -[PRSServer prewarmWithCompletion:]
- __112-[PRSExternalSystemService updateHomeScreenImageForLockScreenPoster:withImageAtURL:selectLockPoster:completion:]_block_invoke.64
- __112-[PRSExternalSystemService updateHomeScreenImageForLockScreenPoster:withImageAtURL:selectLockPoster:completion:]_block_invoke.64.cold.1
- __36-[PRSService prewarmWithCompletion:]_block_invoke.cold.1
- __44-[PRSService overnightUpdateWithCompletion:]_block_invoke.cold.1
- __57-[PRSService fetchPosterSnapshotsWithRequest:completion:]_block_invoke.cold.1
- __64-[PRSService _selectConfigurationAndRefreshSnapshot:completion:]_block_invoke.138
- __64-[PRSService _selectConfigurationAndRefreshSnapshot:completion:]_block_invoke.138.cold.1
- __77-[PRSService createAndSelectLegacyPosterConfigurationIfNeededWithCompletion:]_block_invoke.134
- __97-[PRSExternalSystemService resetLockScreenWallpapersToImageAtURL:homeScreenWallpaper:completion:]_block_invoke.101
- __97-[PRSExternalSystemService resetLockScreenWallpapersToImageAtURL:homeScreenWallpaper:completion:]_block_invoke.102.cold.1
- __97-[PRSExternalSystemService resetLockScreenWallpapersToImageAtURL:homeScreenWallpaper:completion:]_block_invoke.107
- __97-[PRSExternalSystemService resetLockScreenWallpapersToImageAtURL:homeScreenWallpaper:completion:]_block_invoke.109
- __97-[PRSExternalSystemService resetLockScreenWallpapersToImageAtURL:homeScreenWallpaper:completion:]_block_invoke.109.cold.1
- __97-[PRSExternalSystemService resetLockScreenWallpapersToImageAtURL:homeScreenWallpaper:completion:]_block_invoke.98
- __97-[PRSExternalSystemService resetLockScreenWallpapersToImageAtURL:homeScreenWallpaper:completion:]_block_invoke.98.cold.1
- _objc_msgSend$overnightUpdateWithCompletion:
- _objc_msgSend$prewarmWithCompletion:
- _objc_msgSend$server:overnightUpdateWithCompletion:
- _objc_msgSend$server:prewarmWithCompletion:

```

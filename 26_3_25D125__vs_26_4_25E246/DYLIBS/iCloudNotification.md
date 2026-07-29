## iCloudNotification

> `/System/Library/PrivateFrameworks/iCloudNotification.framework/Versions/A/iCloudNotification`

```diff

-301.23.3.2.0
-  __TEXT.__text: 0x5918
-  __TEXT.__auth_stubs: 0x200
-  __TEXT.__objc_methlist: 0x564
+301.23.4.7.0
+  __TEXT.__text: 0x62ac
+  __TEXT.__auth_stubs: 0x1f0
+  __TEXT.__objc_methlist: 0x5c4
   __TEXT.__const: 0x98
   __TEXT.__cstring: 0x61e
-  __TEXT.__oslogstring: 0x54a
-  __TEXT.__gcc_except_tab: 0x2a0
+  __TEXT.__oslogstring: 0x62d
+  __TEXT.__gcc_except_tab: 0x328
   __TEXT.__dlopen_cstrs: 0x54
-  __TEXT.__unwind_info: 0x248
+  __TEXT.__unwind_info: 0x2a8
   __TEXT.__objc_classname: 0x87
-  __TEXT.__objc_methname: 0x10c1
-  __TEXT.__objc_methtype: 0x8cd
-  __TEXT.__objc_stubs: 0x8e0
+  __TEXT.__objc_methname: 0x1170
+  __TEXT.__objc_methtype: 0x920
+  __TEXT.__objc_stubs: 0x960
   __DATA_CONST.__got: 0x98
   __DATA_CONST.__const: 0xc0
   __DATA_CONST.__objc_classlist: 0x20
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x458
+  __DATA_CONST.__objc_selrefs: 0x478
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x10
   __DATA_CONST.__objc_arraydata: 0x10
-  __AUTH_CONST.__auth_got: 0x110
+  __AUTH_CONST.__auth_got: 0x108
   __AUTH_CONST.__const: 0x310
   __AUTH_CONST.__cfstring: 0x420
-  __AUTH_CONST.__objc_const: 0x630
+  __AUTH_CONST.__objc_const: 0x650
   __AUTH_CONST.__objc_arrayobj: 0x30
   __DATA.__objc_ivar: 0x18
   __DATA.__data: 0x180

   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 5A9DEE5B-0915-31AC-86D1-1001F88B5FC8
-  Functions: 148
-  Symbols:   397
+  UUID: 0F6A87F0-3822-3347-9E2C-E30C9BC6FFDF
+  Functions: 168
+  Symbols:   425
   CStrings:  0
 
Symbols:
+ -[INDaemonConnection handleChatterboxURL:completion:]
+ -[INDaemonConnection handleChatterboxURL:completion:].cold.1
+ -[INDaemonConnection notifyAMSEngagementAppDidBecomeActiveWithCompletion:]
+ -[INDaemonConnection performAMSEngagementWithParameters:completion:]
+ -[INDaemonConnection performPostPurchaseTeardownWithCompletion:]
+ GCC_except_table62
+ GCC_except_table65
+ GCC_except_table68
+ GCC_except_table75
+ GCC_except_table86
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ __53-[INDaemonConnection handleChatterboxURL:completion:]_block_invoke.54
+ __53-[INDaemonConnection handleChatterboxURL:completion:]_block_invoke.cold.1
+ __64-[INDaemonConnection displayDelayedOfferWithContext:completion:]_block_invoke.51
+ __64-[INDaemonConnection performPostPurchaseTeardownWithCompletion:]_block_invoke.48
+ __64-[INDaemonConnection performPostPurchaseTeardownWithCompletion:]_block_invoke.cold.1
+ __68-[INDaemonConnection performAMSEngagementWithParameters:completion:]_block_invoke.46
+ __68-[INDaemonConnection performAMSEngagementWithParameters:completion:]_block_invoke.cold.1
+ __74-[INDaemonConnection notifyAMSEngagementAppDidBecomeActiveWithCompletion:]_block_invoke.47
+ __74-[INDaemonConnection notifyAMSEngagementAppDidBecomeActiveWithCompletion:]_block_invoke.cold.1
+ __85-[INDaemonConnection unregisterDeviceFromLoggedOutiCloudNotificationsWithCompletion:]_block_invoke.53
+ __89-[INDaemonConnection registerDeviceForLoggedOutiCloudNotificationsWithReason:completion:]_block_invoke.52
+ ___53-[INDaemonConnection handleChatterboxURL:completion:]_block_invoke
+ ___64-[INDaemonConnection performPostPurchaseTeardownWithCompletion:]_block_invoke
+ ___68-[INDaemonConnection performAMSEngagementWithParameters:completion:]_block_invoke
+ ___74-[INDaemonConnection notifyAMSEngagementAppDidBecomeActiveWithCompletion:]_block_invoke
+ _objc_msgSend$handleChatterboxURL:completion:
+ _objc_msgSend$notifyAMSEngagementAppDidBecomeActiveWithCompletion:
+ _objc_msgSend$performAMSEngagementWithParameters:completion:
+ _objc_msgSend$performPostPurchaseTeardownWithCompletion:
- GCC_except_table66
- __64-[INDaemonConnection displayDelayedOfferWithContext:completion:]_block_invoke.48
- __85-[INDaemonConnection unregisterDeviceFromLoggedOutiCloudNotificationsWithCompletion:]_block_invoke.50
- __89-[INDaemonConnection registerDeviceForLoggedOutiCloudNotificationsWithReason:completion:]_block_invoke.49
- _objc_retainAutoreleaseReturnValue

```

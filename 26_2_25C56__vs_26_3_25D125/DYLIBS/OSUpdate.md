## OSUpdate

> `/System/Library/PrivateFrameworks/OSUpdate.framework/Versions/A/OSUpdate`

```diff

-2219.61.2.0.0
-  __TEXT.__text: 0x9bd50
+2219.80.49.0.0
+  __TEXT.__text: 0x9bd34
   __TEXT.__auth_stubs: 0xba0
-  __TEXT.__objc_methlist: 0x774c
+  __TEXT.__objc_methlist: 0x775c
   __TEXT.__const: 0x1b1
   __TEXT.__cstring: 0x7e0d
-  __TEXT.__oslogstring: 0xd39d
-  __TEXT.__gcc_except_tab: 0x20ec
+  __TEXT.__oslogstring: 0xd39c
+  __TEXT.__gcc_except_tab: 0x20cc
   __TEXT.__ustring: 0xc
   __TEXT.__unwind_info: 0x1fa8
   __TEXT.__objc_classname: 0x8f8
-  __TEXT.__objc_methname: 0x16a5e
-  __TEXT.__objc_methtype: 0x2243
-  __TEXT.__objc_stubs: 0xf120
+  __TEXT.__objc_methname: 0x16a84
+  __TEXT.__objc_methtype: 0x224e
+  __TEXT.__objc_stubs: 0xf140
   __DATA_CONST.__got: 0xa38
   __DATA_CONST.__const: 0xd38
   __DATA_CONST.__objc_classlist: 0x258
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x80
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x49c8
+  __DATA_CONST.__objc_selrefs: 0x49d0
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x1b8
   __DATA_CONST.__objc_arraydata: 0x5f8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbootpolicy.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 059AF247-85CD-3D76-9184-2690DDD8F0B0
-  Functions: 3213
-  Symbols:   7573
+  UUID: AC420B2B-1A12-33D4-8548-C2DEDCB1438A
+  Functions: 3214
+  Symbols:   7575
   CStrings:  0
 
Symbols:
+ -[SUOSUShimController _wakeUpAndWaitForExternalUpdateClient]
+ -[SUOSUUpdateController waitForExternalUpdateClientWithTimeout:]
+ -[SUOSUUpdateController waitForExternalUpdateClientWithTimeout:].cold.1
+ -[SUOSUUpdateController waitForExternalUpdateClientWithTimeout:].cold.2
+ __123-[SUOSUShimController _startInstallingUpdatesRequiringNoPostInstallAction:inForeground:nowIsLater:mdmInitiated:completion:]_block_invoke.536
+ __63-[SUOSUShimController _installConfigDataUpdateWithProductKeys:]_block_invoke.545
+ __63-[SUOSUShimController _installConfigDataUpdateWithProductKeys:]_block_invoke.545.cold.1
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.508
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.518
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.520
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.521.cold.1
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.523
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.523.cold.1
+ __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.528
+ __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.563
+ __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.567
+ __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.570
+ __block_literal_global.511
+ __block_literal_global.530
+ _objc_msgSend$_wakeUpAndWaitForExternalUpdateClient
+ _objc_msgSend$waitForExternalUpdateClientWithTimeout:
- -[SUOSUUpdateController _waitForClientToRespondToExternalUpdate]
- -[SUOSUUpdateController _waitForClientToRespondToExternalUpdate].cold.1
- -[SUOSUUpdateController _waitForClientToRespondToExternalUpdate].cold.2
- __123-[SUOSUShimController _startInstallingUpdatesRequiringNoPostInstallAction:inForeground:nowIsLater:mdmInitiated:completion:]_block_invoke.537
- __63-[SUOSUShimController _installConfigDataUpdateWithProductKeys:]_block_invoke.546
- __63-[SUOSUShimController _installConfigDataUpdateWithProductKeys:]_block_invoke.546.cold.1
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.510
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.519
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.522
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.522.cold.1
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.524
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.524.cold.1
- __70-[SUOSUShimController _startInstallingUpdates:withWindow:withOptions:]_block_invoke.529
- __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.564
- __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.568
- __95-[SUOSUShimController _startRestartCountdownOperationForUpdates:options:downloadedAndPrepared:]_block_invoke.571
- __block_literal_global.512
- __block_literal_global.531
- _objc_msgSend$_waitForClientToRespondToExternalUpdate

```

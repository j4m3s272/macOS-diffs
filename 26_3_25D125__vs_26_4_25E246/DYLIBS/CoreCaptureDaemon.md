## CoreCaptureDaemon

> `/System/Library/PrivateFrameworks/CoreCaptureDaemon.framework/Versions/A/CoreCaptureDaemon`

```diff

-1307.6.0.0.0
-  __TEXT.__text: 0x46e98
-  __TEXT.__auth_stubs: 0x1270
+1315.13.0.0.0
+  __TEXT.__text: 0x47ddc
+  __TEXT.__auth_stubs: 0x12e0
   __TEXT.__const: 0x51e
-  __TEXT.__gcc_except_tab: 0x2b4
-  __TEXT.__oslogstring: 0x7c75
-  __TEXT.__cstring: 0x92b2
-  __TEXT.__unwind_info: 0x698
+  __TEXT.__gcc_except_tab: 0x2b8
+  __TEXT.__oslogstring: 0x7f66
+  __TEXT.__cstring: 0x961b
+  __TEXT.__unwind_info: 0x6c0
   __TEXT.__objc_classname: 0x1
-  __TEXT.__objc_methname: 0x9f
-  __TEXT.__objc_stubs: 0x100
+  __TEXT.__objc_methname: 0xe0
+  __TEXT.__objc_stubs: 0x140
   __DATA_CONST.__got: 0x168
-  __DATA_CONST.__const: 0x350
+  __DATA_CONST.__const: 0x310
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x40
-  __AUTH_CONST.__auth_got: 0x948
-  __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x11f0
-  __AUTH_CONST.__cfstring: 0xb20
+  __DATA_CONST.__objc_selrefs: 0x50
+  __AUTH_CONST.__auth_got: 0x980
+  __AUTH_CONST.__auth_ptr: 0x20
+  __AUTH_CONST.__const: 0x1250
+  __AUTH_CONST.__cfstring: 0xc00
   __DATA.__data: 0x1
   __DATA.__common: 0x1c
-  __DATA.__bss: 0x150
+  __DATA.__bss: 0x160
   __DATA_DIRTY.__common: 0x24
   __DATA_DIRTY.__bss: 0x18
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
+  - /System/Library/PrivateFrameworks/CacheDelete.framework/Versions/A/CacheDelete
   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /System/Library/PrivateFrameworks/CrashReporterSupport.framework/Versions/A/CrashReporterSupport
   - /System/Library/PrivateFrameworks/RemoteServiceDiscovery.framework/Versions/A/RemoteServiceDiscovery

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: AC8BF8A5-79CB-3F21-8022-DD653E54287D
-  Functions: 537
-  Symbols:   1057
+  UUID: 91B4E37F-A83B-324C-8242-A93F97673235
+  Functions: 546
+  Symbols:   1078
   CStrings:  0
 
Symbols:
+ GCC_except_table152
+ GCC_except_table210
+ GCC_except_table225
+ GCC_except_table272
+ GCC_except_table299
+ GCC_except_table399
+ GCC_except_table410
+ GCC_except_table411
+ GCC_except_table413
+ GCC_except_table415
+ GCC_except_table416
+ GCC_except_table476
+ GCC_except_table541
+ GCC_except_table61
+ GCC_except_table64
+ GCC_except_table70
+ GCC_except_table73
+ _CCCacheDeleteDisablePurgeNotification
+ _CCCacheDeleteEnablePurgeNotification
+ _CFArrayCreate
+ _CFArrayCreateCopy
+ _CacheDeleteEnumerateRemovedFilesInDirectories
+ _CacheDeleteInitPurgeMarker
+ _CacheDeleteRegisterPurgeNotification
+ __CCCacheDeleteEnablePurgeNotification_block_invoke.15
+ __ZL19processRemovedFilesPK9__CFArray
+ __ZL20monitoredDirectories
+ __ZL28purgeNotificationInitialized
+ __ZN11CCConfigure20getLogTapWithContextEP18CCConfigureContext
+ __ZN8CCDaemon23enablePurgeNotificationEv
+ __ZN8CCDaemon24disablePurgeNotificationEv
+ ___CCCacheDeleteDisablePurgeNotification_block_invoke
+ ___CCCacheDeleteEnablePurgeNotification_block_invoke
+ ___CCCacheDeleteEnablePurgeNotification_block_invoke_2
+ ___block_descriptor_32_e20_v16?0^{__CFArray=}8l
+ ___freeCCCommonResources_block_invoke
+ __block_descriptor_tmp.1274
+ __block_descriptor_tmp.169
+ __block_descriptor_tmp.1956
+ __block_descriptor_tmp.2108
+ __block_descriptor_tmp.23.1207
+ __block_descriptor_tmp.2382
+ __block_descriptor_tmp.2501
+ __block_descriptor_tmp.401
+ __block_descriptor_tmp.58
+ __block_descriptor_tmp.843
+ __block_literal_global.1162
+ __block_literal_global.13
+ __block_literal_global.135
+ __block_literal_global.1395
+ __block_literal_global.140
+ __block_literal_global.17
+ __block_literal_global.20
+ __block_literal_global.2322
+ __block_literal_global.63
+ __block_literal_global.838
+ _ffsctl
+ _objc_enumerationMutation
+ _objc_msgSend$countByEnumeratingWithState:objects:count:
+ _objc_msgSend$unsignedLongLongValue
+ _triggerStackshot
- GCC_except_table149
- GCC_except_table208
- GCC_except_table223
- GCC_except_table271
- GCC_except_table291
- GCC_except_table389
- GCC_except_table400
- GCC_except_table401
- GCC_except_table403
- GCC_except_table405
- GCC_except_table406
- GCC_except_table467
- GCC_except_table532
- GCC_except_table60
- GCC_except_table62
- GCC_except_table68
- GCC_except_table71
- ____ZN15CCPipeInterface13freeResourcesEv_block_invoke_2
- ____ZN5CCTap13freeResourcesEv_block_invoke
- ____ZN8CCLogTap11tapLoopImplEv_block_invoke
- __block_descriptor_tmp.1203
- __block_descriptor_tmp.14
- __block_descriptor_tmp.161
- __block_descriptor_tmp.1885
- __block_descriptor_tmp.1946
- __block_descriptor_tmp.2039
- __block_descriptor_tmp.2313
- __block_descriptor_tmp.2432
- __block_descriptor_tmp.26
- __block_descriptor_tmp.395
- __block_descriptor_tmp.54
- __block_descriptor_tmp.612
- __block_descriptor_tmp.828
- __block_literal_global.128
- __block_literal_global.133
- __block_literal_global.1353
- __block_literal_global.16
- __block_literal_global.1944
- __block_literal_global.2253
- __block_literal_global.822

```

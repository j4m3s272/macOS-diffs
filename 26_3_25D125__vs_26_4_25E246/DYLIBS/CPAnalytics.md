## CPAnalytics

> `/System/Library/PrivateFrameworks/CPAnalytics.framework/Versions/A/CPAnalytics`

```diff

-831.0.104.0.0
-  __TEXT.__text: 0x13b68
-  __TEXT.__auth_stubs: 0x430
-  __TEXT.__objc_methlist: 0x138c
-  __TEXT.__const: 0xd8
-  __TEXT.__gcc_except_tab: 0x174
-  __TEXT.__cstring: 0x1fc3
+841.0.101.0.0
+  __TEXT.__text: 0x14e38
+  __TEXT.__auth_stubs: 0x420
+  __TEXT.__objc_methlist: 0x141c
+  __TEXT.__const: 0x188
+  __TEXT.__gcc_except_tab: 0x160
+  __TEXT.__cstring: 0x2374
   __TEXT.__oslogstring: 0xfe7
-  __TEXT.__unwind_info: 0x4e8
+  __TEXT.__unwind_info: 0x560
   __TEXT.__objc_classname: 0x3c1
-  __TEXT.__objc_methname: 0x35f6
+  __TEXT.__objc_methname: 0x37c4
   __TEXT.__objc_methtype: 0x4c0
-  __TEXT.__objc_stubs: 0x2f20
-  __DATA_CONST.__got: 0x288
-  __DATA_CONST.__const: 0x6a0
+  __TEXT.__objc_stubs: 0x3120
+  __DATA_CONST.__got: 0x290
+  __DATA_CONST.__const: 0x6c8
   __DATA_CONST.__objc_classlist: 0xd8
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xd00
+  __DATA_CONST.__objc_selrefs: 0xd90
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0xb0
-  __DATA_CONST.__objc_arraydata: 0x20
-  __AUTH_CONST.__auth_got: 0x228
-  __AUTH_CONST.__const: 0x320
-  __AUTH_CONST.__cfstring: 0x2640
-  __AUTH_CONST.__objc_const: 0x25c0
-  __AUTH_CONST.__objc_intobj: 0x108
-  __AUTH_CONST.__objc_arrayobj: 0x18
-  __DATA.__objc_ivar: 0x120
+  __DATA_CONST.__objc_arraydata: 0x68
+  __AUTH_CONST.__auth_got: 0x220
+  __AUTH_CONST.__const: 0x350
+  __AUTH_CONST.__cfstring: 0x2b40
+  __AUTH_CONST.__objc_const: 0x2620
+  __AUTH_CONST.__objc_intobj: 0x3c0
+  __AUTH_CONST.__objc_arrayobj: 0x30
+  __DATA.__objc_ivar: 0x128
   __DATA.__data: 0x248
   __DATA.__bss: 0x19
   __DATA_DIRTY.__objc_data: 0x870

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/swift/libswiftDemangle.dylib
-  UUID: 3751361C-2E5D-3F51-B243-EE0351BF3ABF
-  Functions: 390
-  Symbols:   1469
+  UUID: CB7FC160-3FD0-3C3C-BB88-5AACE52482C2
+  Functions: 402
+  Symbols:   1506
   CStrings:  0
 
Symbols:
+ +[CPAnalyticsCoreAnalyticsHelper _librarySizeRangeEnum:]
+ +[CPAnalyticsCoreAnalyticsHelper _mediaAgeEnum:]
+ +[CPAnalyticsCoreAnalyticsHelper upgradePayload:sourceEvent:]
+ +[PhotosAnalyticsSystemPropertyProvider deviceFreeSpaceEnum:]
+ -[CPAnalyticsAppStateDestination _computeSessionFeatureUsedData:sourceEvent:]
+ -[CPAnalyticsAppStateDestination _sendSessionFeatureUsedEvent:]
+ -[CPAnalyticsAppStateDestination appLaunchSource]
+ -[CPAnalyticsAppStateDestination launchSource]
+ -[CPAnalyticsAppStateDestination setAppLaunchSource:]
+ -[CPAnalyticsAppStateDestination setLaunchSource:]
+ -[PhotosAnalyticsSystemPropertyProvider appLaunchSource]
+ GCC_except_table384
+ OBJC_IVAR_$_CPAnalyticsAppStateDestination._appLaunchSource
+ OBJC_IVAR_$_CPAnalyticsAppStateDestination._launchSource
+ _CPAnalyticsAppLaunchSource
+ _CPAnalyticsAppLaunchSourceEvent
+ _CPAnalyticsEventEditEntered
+ _CPAnalyticsEventFeatureUsed
+ _CPAnalyticsSystemPropertyAppLaunchSource
+ _OBJC_CLASS_$_NSUserDefaults
+ __31+[CPAnalytics startAppTracking]_block_invoke.168
+ __31+[CPAnalytics startAppTracking]_block_invoke.172
+ __31+[CPAnalytics startAppTracking]_block_invoke.173
+ __32+[CPAnalytics startViewTracking]_block_invoke.143
+ __51-[CPAnalyticsAppStateDestination updateWithConfig:]_block_invoke.55
+ __51-[CPAnalyticsAppStateDestination updateWithConfig:]_block_invoke.56
+ __51-[CPAnalyticsAppStateDestination updateWithConfig:]_block_invoke.57
+ __OBJC_$_CLASS_METHODS_PhotosAnalyticsSystemPropertyProvider
+ ___77-[CPAnalyticsAppStateDestination _computeSessionFeatureUsedData:sourceEvent:]_block_invoke
+ ___block_descriptor_40_e8_32s_e50_B24?0"CPAnalyticsEventCounter"8"NSDictionary"16l
+ __block_literal_global.1119
+ __block_literal_global.136
+ __block_literal_global.145
+ _objc_msgSend$_computeSessionFeatureUsedData:sourceEvent:
+ _objc_msgSend$_librarySizeRangeEnum:
+ _objc_msgSend$_mediaAgeEnum:
+ _objc_msgSend$_sendSessionFeatureUsedEvent:
+ _objc_msgSend$appLaunchSource
+ _objc_msgSend$deviceFreeSpaceEnum:
+ _objc_msgSend$filteredArrayUsingPredicate:
+ _objc_msgSend$integerForKey:
+ _objc_msgSend$mutableCopy
+ _objc_msgSend$predicateWithBlock:
+ _objc_msgSend$setAppLaunchSource:
+ _objc_msgSend$setWithObjects:
+ _objc_msgSend$standardUserDefaults
+ _objc_msgSend$stringValue
+ _objc_msgSend$synchronize
+ _objc_msgSend$upgradePayload:sourceEvent:
- GCC_except_table372
- __31+[CPAnalytics startAppTracking]_block_invoke.162
- __31+[CPAnalytics startAppTracking]_block_invoke.166
- __31+[CPAnalytics startAppTracking]_block_invoke.167
- __32+[CPAnalytics startViewTracking]_block_invoke.137
- __51-[CPAnalyticsAppStateDestination updateWithConfig:]_block_invoke.49
- __51-[CPAnalyticsAppStateDestination updateWithConfig:]_block_invoke.50
- __51-[CPAnalyticsAppStateDestination updateWithConfig:]_block_invoke.51
- __block_literal_global.1120
- __block_literal_global.130
- __block_literal_global.139
- _objc_retainAutoreleaseReturnValue

```

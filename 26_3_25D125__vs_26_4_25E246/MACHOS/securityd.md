## securityd

> `/usr/sbin/securityd`

```diff

-61901.80.25.0.0
-  __TEXT.__text: 0x704bc
-  __TEXT.__auth_stubs: 0x19b0
-  __TEXT.__objc_stubs: 0x1c0
+61901.101.4.0.0
+  __TEXT.__text: 0x6f320
+  __TEXT.__auth_stubs: 0x1a30
+  __TEXT.__objc_stubs: 0x3a0
   __TEXT.__init_offsets: 0x18
-  __TEXT.__objc_methlist: 0x20
-  __TEXT.__const: 0x2507
-  __TEXT.__gcc_except_tab: 0x8598
-  __TEXT.__cstring: 0x1c04
-  __TEXT.__oslogstring: 0x48b6
-  __TEXT.__objc_classname: 0x18
-  __TEXT.__objc_methtype: 0x65
-  __TEXT.__objc_methname: 0x126
+  __TEXT.__objc_methlist: 0x50
+  __TEXT.__const: 0x24f5
+  __TEXT.__gcc_except_tab: 0x8570
+  __TEXT.__cstring: 0x1ca3
+  __TEXT.__oslogstring: 0x4997
+  __TEXT.__objc_classname: 0x29
+  __TEXT.__objc_methname: 0x286
+  __TEXT.__objc_methtype: 0x7e
   __TEXT.__dof_security_: 0x466
-  __TEXT.__unwind_info: 0x25e0
-  __DATA_CONST.__auth_got: 0xcf0
-  __DATA_CONST.__got: 0x218
+  __TEXT.__unwind_info: 0x25e8
+  __DATA_CONST.__auth_got: 0xd30
+  __DATA_CONST.__got: 0x240
   __DATA_CONST.__auth_ptr: 0x20
-  __DATA_CONST.__const: 0x7560
-  __DATA_CONST.__cfstring: 0x6e0
+  __DATA_CONST.__const: 0x7590
+  __DATA_CONST.__cfstring: 0x840
+  __DATA_CONST.__objc_classlist: 0x8
   __DATA_CONST.__objc_protolist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA.__objc_const: 0x10
-  __DATA.__objc_selrefs: 0x70
+  __DATA_CONST.__objc_arraydata: 0x20
+  __DATA_CONST.__objc_arrayobj: 0x18
+  __DATA.__objc_const: 0xa0
+  __DATA.__objc_selrefs: 0xf0
+  __DATA.__objc_data: 0x50
   __DATA.__data: 0xb8
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0x420

   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/PrivateFrameworks/AppleKeyStore.framework/Versions/A/AppleKeyStore
+  - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /System/Library/PrivateFrameworks/CrashReporterSupport.framework/Versions/A/CrashReporterSupport
   - /System/Library/PrivateFrameworks/MessageSecurity.framework/Versions/A/MessageSecurity
   - /usr/lib/libDiagnosticMessagesClient.dylib

   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libxar.1.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 772ACACA-02A0-3866-BB39-5ED093A40E69
-  Functions: 1763
-  Symbols:   486
+  UUID: 1F15BABC-B2D9-34F2-AF44-93576458A8A8
+  Functions: 1768
+  Symbols:   503
   CStrings:  0
 
Symbols:
+ _AnalyticsSendEvent
+ _AnalyticsSendEventLazy
+ _CFBundleCopyBundleURL
+ _CFBundleCopyInfoDictionaryForURL
+ _NSURLNameKey
+ _OBJC_CLASS_$_NSBundle
+ _OBJC_CLASS_$_NSConstantArray
+ _OBJC_CLASS_$_NSDictionary
+ _OBJC_CLASS_$_NSObject
+ _OBJC_CLASS_$_NSString
+ _OBJC_CLASS_$_NSURL
+ _OBJC_METACLASS_$_NSObject
+ __CFBundleCreateWithExecutableURLIfLooksLikeBundle
+ __objc_empty_cache
+ _objc_autoreleaseReturnValue
+ _objc_opt_class
+ _objc_opt_isKindOfClass
+ _wmemchr
- _SecCoreAnalyticsSendLegacyKeychainUIEvent

```

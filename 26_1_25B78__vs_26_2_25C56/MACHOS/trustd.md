## trustd

> `/usr/libexec/trustd`

```diff

-61901.40.77.0.0
-  __TEXT.__text: 0x650e4
-  __TEXT.__auth_stubs: 0x2380
-  __TEXT.__objc_stubs: 0x2e20
-  __TEXT.__objc_methlist: 0xc2c
+61901.60.40.0.0
+  __TEXT.__text: 0x68860
+  __TEXT.__auth_stubs: 0x23e0
+  __TEXT.__objc_stubs: 0x2f40
+  __TEXT.__objc_methlist: 0xc5c
   __TEXT.__const: 0x5b52
-  __TEXT.__gcc_except_tab: 0xcbc
-  __TEXT.__cstring: 0x6583
-  __TEXT.__oslogstring: 0x5c16
+  __TEXT.__gcc_except_tab: 0xcc8
+  __TEXT.__cstring: 0x6d6f
+  __TEXT.__oslogstring: 0x6143
   __TEXT.__objc_classname: 0x194
-  __TEXT.__objc_methname: 0x2d22
+  __TEXT.__objc_methname: 0x2e0c
   __TEXT.__objc_methtype: 0xaf6
-  __TEXT.__info_plist: 0x66f
-  __TEXT.__unwind_info: 0x1090
-  __DATA_CONST.__auth_got: 0x11d0
-  __DATA_CONST.__got: 0x768
-  __DATA_CONST.__auth_ptr: 0x18
-  __DATA_CONST.__const: 0x5220
-  __DATA_CONST.__cfstring: 0x5de0
+  __TEXT.__info_plist: 0x66a
+  __TEXT.__unwind_info: 0x10d0
+  __DATA_CONST.__auth_got: 0x1200
+  __DATA_CONST.__got: 0x780
+  __DATA_CONST.__auth_ptr: 0x40
+  __DATA_CONST.__const: 0x5550
+  __DATA_CONST.__cfstring: 0x61a0
   __DATA_CONST.__objc_classlist: 0x70
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x28

   __DATA_CONST.__objc_arraydata: 0xe0
   __DATA_CONST.__objc_arrayobj: 0x48
   __DATA_CONST.__objc_dictobj: 0x190
-  __DATA.__objc_const: 0x14b0
-  __DATA.__objc_selrefs: 0xd38
-  __DATA.__objc_ivar: 0xbc
+  __DATA.__objc_const: 0x14e0
+  __DATA.__objc_selrefs: 0xd80
+  __DATA.__objc_ivar: 0xc0
   __DATA.__objc_data: 0x460
   __DATA.__data: 0x3f0
-  __DATA.__bss: 0x510
+  __DATA.__bss: 0x540
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/Frameworks/Network.framework/Versions/A/Network
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
+  - /System/Library/PrivateFrameworks/BiomeLibrary.framework/Versions/A/BiomeLibrary
+  - /System/Library/PrivateFrameworks/BiomeStreams.framework/Versions/A/BiomeStreams
   - /System/Library/PrivateFrameworks/CrashReporterSupport.framework/Versions/A/CrashReporterSupport
   - /System/Library/PrivateFrameworks/MSUDataAccessor.framework/Versions/A/MSUDataAccessor
   - /System/Library/PrivateFrameworks/MobileAsset.framework/Versions/A/MobileAsset
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
+  - /System/Library/PrivateFrameworks/SwiftCRLite.framework/Versions/A/SwiftCRLite
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libz.1.dylib
-  UUID: F9D166C9-A773-337A-9B6D-8358B341A382
-  Functions: 1335
-  Symbols:   821
+  UUID: 18BB9D1E-FE30-3932-A9B1-3A6855011A64
+  Functions: 1365
+  Symbols:   831
   CStrings:  0
 
Symbols:
+ _BiomeLibrary
+ _NSLog
+ _OBJC_CLASS_$_BMDeviceTLS
+ _OBJC_CLASS_$_BMSource
+ _OBJC_CLASS_$_BMStreamBase
+ _SecCRLiteCertStatus
+ _SecCRLiteCreate
+ _SecCRLiteDestroy
+ _SecCRLiteGetCoverageInfo
+ _SecCRLiteLoadFilter

```

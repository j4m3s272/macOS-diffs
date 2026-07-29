## betaenrollmentd

> `/usr/libexec/betaenrollmentd`

```diff

-120.1.0.0.0
-  __TEXT.__text: 0x64c
+123.3.0.0.0
+  __TEXT.__text: 0x580
   __TEXT.__auth_stubs: 0x130
   __TEXT.__objc_stubs: 0x40
   __TEXT.__const: 0x48
   __TEXT.__cstring: 0x2d
   __TEXT.__oslogstring: 0x190
-  __TEXT.__info_plist: 0x3b3
+  __TEXT.__info_plist: 0x3b8
   __TEXT.__objc_methname: 0x15
   __TEXT.__unwind_info: 0x70
   __DATA_CONST.__auth_got: 0xa0

   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA.__objc_selrefs: 0x10
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
+  - /System/Library/PrivateFrameworks/AppleSystemInfo.framework/Versions/A/AppleSystemInfo
   - /System/Library/PrivateFrameworks/Seeding.framework/Versions/A/Seeding
+  - /usr/lib/libMobileGestalt.dylib
+  - /usr/lib/libSMC.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: F5E7B0AF-082A-3E70-ACEC-58D3C1EDBAA9
-  Functions: 12
+  UUID: D3BF6AE7-316B-3BA5-B397-7C76820F3B9F
+  Functions: 15
   Symbols:   25
   CStrings:  0
 

```

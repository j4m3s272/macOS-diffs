## BlueTool

> `/usr/sbin/BlueTool`

```diff

-4.2.0.0.0
-  __TEXT.__text: 0x3618c
-  __TEXT.__auth_stubs: 0xb90
+5.14.0.0.0
+  __TEXT.__text: 0x360ac
+  __TEXT.__auth_stubs: 0xc20
   __TEXT.__objc_stubs: 0x2e0
-  __TEXT.__init_offsets: 0x16c
-  __TEXT.__const: 0x9d0
-  __TEXT.__cstring: 0x6eac
-  __TEXT.__oslogstring: 0x4467
+  __TEXT.__init_offsets: 0x170
+  __TEXT.__const: 0xa18
+  __TEXT.__cstring: 0x6f57
+  __TEXT.__oslogstring: 0x4638
   __TEXT.__objc_methname: 0x1c0
-  __TEXT.__unwind_info: 0x9b8
-  __DATA_CONST.__auth_got: 0x5d0
+  __TEXT.__unwind_info: 0xa20
+  __DATA_CONST.__auth_got: 0x618
   __DATA_CONST.__got: 0xd8
-  __DATA_CONST.__auth_ptr: 0x8
-  __DATA_CONST.__const: 0x6480
+  __DATA_CONST.__auth_ptr: 0x18
+  __DATA_CONST.__const: 0x6780
   __DATA_CONST.__cfstring: 0x520
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA.__objc_selrefs: 0xb8
   __DATA.__data: 0x990
-  __DATA.__bss: 0x151a
+  __DATA.__bss: 0x1522
   __DATA.__common: 0x4c2
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
+  - /System/Library/PrivateFrameworks/AirshipCentauriHelper.framework/Versions/A/AirshipCentauriHelper
+  - /System/Library/PrivateFrameworks/CentauriController.framework/Versions/A/CentauriController
   - /System/Library/PrivateFrameworks/CrashReporterSupport.framework/Versions/A/CrashReporterSupport
   - /usr/lib/libFDR.dylib
   - /usr/lib/libMobileGestalt.dylib

   - /usr/lib/libedit.3.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 354982AF-CEE1-35EA-986D-8FB3DB300724
-  Functions: 1798
-  Symbols:   218
+  UUID: BB3101DC-C523-342D-B0EA-2FB7A81A2F85
+  Functions: 1858
+  Symbols:   227
   CStrings:  0
 
Symbols:
+ _CentauriControllerCreateWithParameters
+ _CentauriControllerFree
+ _CentauriControllerReset
+ _airship_ch_interface_close
+ _airship_ch_interface_create
+ _airship_ch_interface_destroy
+ _airship_ch_interface_open
+ _airship_ch_interface_read
+ _airship_ch_interface_write

```

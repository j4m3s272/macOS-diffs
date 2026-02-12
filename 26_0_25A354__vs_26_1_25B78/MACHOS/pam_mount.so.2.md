## pam_mount.so.2

> `/usr/lib/pam/pam_mount.so.2`

```diff

-217.0.1.0.0
-  __TEXT.__text: 0x1ac0
-  __TEXT.__auth_stubs: 0x320
-  __TEXT.__cstring: 0x86a
+217.40.3.0.0
+  __TEXT.__text: 0x21dc
+  __TEXT.__auth_stubs: 0x3d0
+  __TEXT.__objc_stubs: 0xe0
+  __TEXT.__cstring: 0xbd8
   __TEXT.__const: 0x26
-  __TEXT.__unwind_info: 0xa0
-  __DATA_CONST.__auth_got: 0x190
-  __DATA_CONST.__got: 0x60
-  __DATA_CONST.__cfstring: 0xe0
+  __TEXT.__objc_methname: 0x7d
+  __TEXT.__unwind_info: 0xb8
+  __DATA_CONST.__auth_got: 0x1f0
+  __DATA_CONST.__got: 0x68
+  __DATA_CONST.__cfstring: 0x140
+  __DATA_CONST.__objc_imageinfo: 0x8
+  __DATA.__objc_selrefs: 0x38
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
+  - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/NetFS.framework/Versions/A/NetFS
   - /System/Library/Frameworks/OpenDirectory.framework/Versions/A/OpenDirectory
   - /usr/lib/libSystem.B.dylib
+  - /usr/lib/libobjc.A.dylib
   - /usr/lib/libpam.2.dylib
   - /usr/lib/libsandbox.1.dylib
-  UUID: EFF9A5FC-DAFB-33F9-8586-BAA38E20DBF7
-  Functions: 20
-  Symbols:   88
+  UUID: 412CE103-10D2-3215-9760-BE11A8D2DB36
+  Functions: 26
+  Symbols:   114
   CStrings:  0
 
Symbols:
+ _OBJC_CLASS_$_NSUUID
+ _close
+ _ftruncate
+ _memcpy
+ _memset_s
+ _mmap
+ _munmap
+ _objc_msgSend
+ _objc_msgSend$UTF8String
+ _objc_msgSend$UUID
+ _objc_msgSend$UUIDString
+ _objc_msgSend$componentsJoinedByString:
+ _objc_msgSend$componentsSeparatedByString:
+ _objc_msgSend$stringByAppendingString:
+ _objc_msgSend$substringToIndex:
+ _objc_release
+ _objc_retainAutorelease
+ _objc_retainAutoreleasedReturnValue
+ _pam_copy_secret_from_shm
+ _pam_copy_secret_with_fallback
+ _pam_safe_string_release
+ _pam_shm_cleanup
+ _pam_shm_read
+ _pam_shm_write
+ _shm_open
+ _shm_unlink
+ _strlen
- _pam_unsetenv

```

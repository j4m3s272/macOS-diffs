## pam_ntlm.so.2

> `/usr/lib/pam/pam_ntlm.so.2`

```diff

-217.0.1.0.0
-  __TEXT.__text: 0x17b0
-  __TEXT.__auth_stubs: 0x2a0
-  __TEXT.__cstring: 0x69f
+217.40.3.0.0
+  __TEXT.__text: 0x1eb8
+  __TEXT.__auth_stubs: 0x370
+  __TEXT.__objc_stubs: 0xe0
+  __TEXT.__cstring: 0xa1a
   __TEXT.__const: 0x1c
-  __TEXT.__unwind_info: 0xa0
-  __DATA_CONST.__auth_got: 0x150
-  __DATA_CONST.__got: 0x60
-  __DATA_CONST.__cfstring: 0x100
+  __TEXT.__objc_methname: 0x7d
+  __TEXT.__unwind_info: 0xb8
+  __DATA_CONST.__auth_got: 0x1c0
+  __DATA_CONST.__got: 0x68
+  __DATA_CONST.__cfstring: 0x160
+  __DATA_CONST.__objc_imageinfo: 0x8
+  __DATA.__objc_selrefs: 0x38
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
+  - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/GSS.framework/Versions/A/GSS
   - /System/Library/Frameworks/OpenDirectory.framework/Versions/A/OpenDirectory
   - /usr/lib/libSystem.B.dylib
+  - /usr/lib/libobjc.A.dylib
   - /usr/lib/libpam.2.dylib
-  UUID: 367ED142-EA72-39F3-A87C-15F191E44829
-  Functions: 21
-  Symbols:   80
+  UUID: C0191EBA-99FA-378B-AFED-950EE1046DA3
+  Functions: 27
+  Symbols:   108
   CStrings:  0
 
Symbols:
+ _OBJC_CLASS_$_NSUUID
+ _close
+ _ftruncate
+ _malloc_type_malloc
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

```

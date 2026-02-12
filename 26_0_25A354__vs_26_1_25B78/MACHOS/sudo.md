## sudo

> `/usr/bin/sudo`

```diff

-114.0.2.0.0
-  __TEXT.__text: 0x7045c
-  __TEXT.__auth_stubs: 0x1040
-  __TEXT.__init_offsets: 0x4
-  __TEXT.__cstring: 0x1561b
-  __TEXT.__const: 0xd2dc
-  __TEXT.__oslogstring: 0xae
-  __TEXT.__unwind_info: 0xd10
-  __DATA_CONST.__auth_got: 0x820
+114.40.5.0.0
+  __TEXT.__text: 0x7eda8
+  __TEXT.__auth_stubs: 0x1070
+  __TEXT.__cstring: 0x167c3
+  __TEXT.__const: 0xcd10
+  __TEXT.__oslogstring: 0x6d
+  __TEXT.__unwind_info: 0xd00
+  __DATA_CONST.__auth_got: 0x838
   __DATA_CONST.__got: 0x70
-  __DATA_CONST.__auth_ptr: 0x30
-  __DATA_CONST.__const: 0x3260
-  __AUTH_CONST.__interpose: 0x70
-  __DATA.__data: 0x3780
-  __DATA.__bss: 0x17ec
-  __DATA.__common: 0x3b0
+  __DATA_CONST.__auth_ptr: 0x38
+  __DATA_CONST.__const: 0x32c8
+  __DATA.__data: 0x3b90
+  __DATA.__bss: 0x1450
+  __DATA.__common: 0x1b0
   - /usr/lib/libEndpointSecuritySystem.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libpam.2.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 4326A7AC-4A66-3A99-BC31-27EBFAD6E674
-  Functions: 1273
-  Symbols:   277
+  UUID: B9AF424D-70E2-3F46-943B-858AFB743BA5
+  Functions: 1326
+  Symbols:   276
   CStrings:  0
 
Symbols:
+ _arc4random_uniform
+ _atoi
+ _pam_get_item
+ _realpath$DARWIN_EXTSN
+ _renameat
- __os_log_error_impl
- _execle
- _execlp
- _execvp
- _nanosleep
- _system

```

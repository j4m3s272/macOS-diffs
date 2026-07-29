## mod_mpm_event.so

> `/usr/libexec/apache2/mod_mpm_event.so`

```diff

-880.0.0.0.0
-  __TEXT.__text: 0xe0cc
-  __TEXT.__auth_stubs: 0xa20
-  __TEXT.__cstring: 0x21c9
+884.0.0.0.0
+  __TEXT.__text: 0xe204
+  __TEXT.__auth_stubs: 0xa10
+  __TEXT.__cstring: 0x228e
   __TEXT.__const: 0xc
   __TEXT.__unwind_info: 0xf8
-  __DATA_CONST.__auth_got: 0x510
+  __DATA_CONST.__auth_got: 0x508
   __DATA_CONST.__got: 0x60
   __DATA_CONST.__auth_ptr: 0x8
-  __DATA_CONST.__const: 0x290
+  __DATA_CONST.__const: 0x2b8
   __DATA.__data: 0x74
-  __DATA.__bss: 0x180
+  __DATA.__bss: 0x188
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libcrypto.46.dylib
   - /usr/lib/libssl.48.dylib
-  UUID: 44EC7377-780C-33CE-BDFF-364B1FD8DDAF
+  UUID: 365F141D-6DA9-3B9D-B4A8-660753F12D04
   Functions: 74
-  Symbols:   312
+  Symbols:   313
   CStrings:  0
 
Symbols:
+ _ap_set_listentcpdeferaccept
+ _waitio_q
- _apr_psprintf

```

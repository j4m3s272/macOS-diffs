## mod_proxy_fcgi.so

> `/usr/libexec/apache2/mod_proxy_fcgi.so`

```diff

-880.0.0.0.0
-  __TEXT.__text: 0x5d5c
-  __TEXT.__auth_stubs: 0x4d0
-  __TEXT.__cstring: 0x7ed
+884.0.0.0.0
+  __TEXT.__text: 0x6154
+  __TEXT.__auth_stubs: 0x4e0
+  __TEXT.__cstring: 0x81d
   __TEXT.__unwind_info: 0x78
-  __DATA_CONST.__auth_got: 0x268
+  __DATA_CONST.__auth_got: 0x270
   __DATA_CONST.__got: 0x18
   __DATA_CONST.__auth_ptr: 0x8
   __DATA_CONST.__const: 0x78

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libcrypto.46.dylib
   - /usr/lib/libssl.48.dylib
-  UUID: 01D098AF-B139-3D10-8AA1-C46EDFFDCFC8
+  UUID: 33E1309B-D323-391D-A323-8555F5803E66
   Functions: 16
-  Symbols:   99
+  Symbols:   100
   CStrings:  0
 
Symbols:
+ _ap_core_translate
+ _iscntrl
- _ap_scan_vchar_obstext

```

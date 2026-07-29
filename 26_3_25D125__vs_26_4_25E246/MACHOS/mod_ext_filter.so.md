## mod_ext_filter.so

> `/usr/libexec/apache2/mod_ext_filter.so`

```diff

-880.0.0.0.0
-  __TEXT.__text: 0x3d18
+884.0.0.0.0
+  __TEXT.__text: 0x3d1c
   __TEXT.__auth_stubs: 0x400
-  __TEXT.__cstring: 0x648
+  __TEXT.__cstring: 0x662
   __TEXT.__unwind_info: 0x70
   __DATA_CONST.__auth_got: 0x200
   __DATA_CONST.__got: 0x20

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libcrypto.46.dylib
   - /usr/lib/libssl.48.dylib
-  UUID: D89124AB-CFA0-3136-839E-B52BF23D9D24
+  UUID: 9237F18B-9286-396E-8176-F0A17E4CB74A
   Functions: 20
   Symbols:   92
   CStrings:  0
Symbols:
+ _ap_set_content_type_ex
- _ap_set_content_type

```

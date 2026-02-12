## libsystem_eligibility.dylib

> `/usr/lib/system/libsystem_eligibility.dylib`

```diff

-286.40.9.0.1
-  __TEXT.__text: 0x30f0
-  __TEXT.__auth_stubs: 0x2a0
-  __TEXT.__const: 0x4a8
-  __TEXT.__cstring: 0x2f68
-  __TEXT.__oslogstring: 0x2eb
-  __TEXT.__unwind_info: 0xb8
+286.60.23.0.0
+  __TEXT.__text: 0x41b8
+  __TEXT.__auth_stubs: 0x290
+  __TEXT.__const: 0x80
+  __TEXT.__cstring: 0x3f5a
+  __TEXT.__oslogstring: 0x3d6
+  __TEXT.__unwind_info: 0xc8
   __DATA_CONST.__got: 0x28
-  __DATA_CONST.__const: 0x890
-  __AUTH_CONST.__auth_got: 0x150
+  __DATA_CONST.__const: 0x5c8
+  __AUTH_CONST.__auth_got: 0x148
   __AUTH_CONST.__const: 0x70
   __DATA_DIRTY.__bss: 0x10
   - /usr/lib/system/libdispatch.dylib

   - /usr/lib/system/libsystem_malloc.dylib
   - /usr/lib/system/libsystem_trace.dylib
   - /usr/lib/system/libxpc.dylib
-  UUID: 9008D680-86FF-3811-923A-77087AE9FC8B
-  Functions: 25
-  Symbols:   81
+  UUID: 65295E08-697D-334C-8A97-B6FE0D9797A0
+  Functions: 28
+  Symbols:   82
   CStrings:  0
 
Symbols:
+ __block_descriptor_tmp.376
+ _os_eligibility_fetch_newest_policies
+ _os_eligibility_get_error_description
+ _xpc_array_set_string
- __block_descriptor_tmp.227
- _xpc_array_get_count
- _xpc_string_create

```

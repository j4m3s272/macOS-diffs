## cupsd

> `/usr/sbin/cupsd`

```diff

-522.0.0.0.0
-  __TEXT.__text: 0x4330c
-  __TEXT.__auth_stubs: 0x1f10
-  __TEXT.__cstring: 0x118fd
-  __TEXT.__const: 0x328
+522.1.0.0.0
+  __TEXT.__text: 0x42b24
+  __TEXT.__auth_stubs: 0x1f30
+  __TEXT.__cstring: 0x11443
+  __TEXT.__const: 0x330
+  __TEXT.__oslogstring: 0x24
   __TEXT.__unwind_info: 0x548
   __TEXT.__eh_frame: 0x40
-  __DATA_CONST.__auth_got: 0xf88
-  __DATA_CONST.__got: 0x118
+  __DATA_CONST.__auth_got: 0xf98
+  __DATA_CONST.__got: 0x120
   __DATA_CONST.__auth_ptr: 0x78
-  __DATA_CONST.__const: 0x1110
+  __DATA_CONST.__const: 0xdc0
   __DATA_CONST.__cfstring: 0xc0
   __DATA.__data: 0x224
   __DATA.__bss: 0x891

   - /usr/lib/libpam.2.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  UUID: F2600840-B7A0-34A9-BF08-30EAF665299F
-  Functions: 387
-  Symbols:   530
+  UUID: 0AB78EC8-09F6-327C-9041-26AF02E65095
+  Functions: 385
+  Symbols:   533
   CStrings:  0
 
Symbols:
+ __os_log_default
+ __os_log_impl
+ _os_log_type_enabled

```

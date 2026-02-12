## libsystem_malloc.dylib

> `/usr/lib/system/libsystem_malloc.dylib`

```diff

-792.1.1.0.0
-  __TEXT.__text: 0x3e63c
+792.41.1.0.0
+  __TEXT.__text: 0x3e68c
   __TEXT.__auth_stubs: 0x770
   __TEXT.__const: 0x5a3
-  __TEXT.__cstring: 0xa735
+  __TEXT.__cstring: 0xa73a
   __TEXT.__dof_magmalloc: 0xa96
-  __TEXT.__unwind_info: 0x938
+  __TEXT.__unwind_info: 0x940
   __TEXT.__eh_frame: 0x48
   __DATA_CONST.__got: 0xb0
   __DATA_CONST.__const: 0x828

   __DATA.__data: 0xe1
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0x214d
-  __DATA.__common: 0x84
+  __DATA.__common: 0x7c
   __DATA_DIRTY.__data: 0x28
   __DATA_DIRTY.__bss: 0xa9
   __DATA_DIRTY.__common: 0x20c

   - /usr/lib/system/libsystem_kernel.dylib
   - /usr/lib/system/libsystem_platform.dylib
   - /usr/lib/system/libsystem_pthread.dylib
-  UUID: 9DAE12FA-D761-3362-AFAC-978D7020F202
+  UUID: 8A4825B5-E480-3A53-B35B-B90DCB34EE46
   Functions: 869
-  Symbols:   1358
+  Symbols:   1360
   CStrings:  0
 
Symbols:
+ malloc_zone_register_while_locked.cold.1
+ malloc_zone_register_while_locked.cold.2

```

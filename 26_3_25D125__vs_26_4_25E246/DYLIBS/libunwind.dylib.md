## libunwind.dylib

> `/usr/lib/system/libunwind.dylib`

```diff

-1900.125.0.0.0
-  __TEXT.__text: 0x6948
-  __TEXT.__auth_stubs: 0x110
-  __TEXT.__cstring: 0xa7a
-  __TEXT.__unwind_info: 0x168
+2100.2.0.0.0
+  __TEXT.__text: 0x6c30
+  __TEXT.__auth_stubs: 0x100
+  __TEXT.__cstring: 0x9e4
+  __TEXT.__unwind_info: 0x158
   __DATA_CONST.__got: 0x10
   __DATA_CONST.__const: 0x310
-  __AUTH_CONST.__auth_got: 0x88
+  __AUTH_CONST.__auth_got: 0x80
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x90
   __DATA.__data: 0x1b0
   __DATA.__bss: 0x851
-  __DATA_DIRTY.__bss: 0x8
   - /usr/lib/system/libcompiler_rt.dylib
   - /usr/lib/system/libdyld.dylib
   - /usr/lib/system/libsystem_c.dylib
   - /usr/lib/system/libsystem_malloc.dylib
   - /usr/lib/system/libsystem_platform.dylib
   - /usr/lib/system/libsystem_pthread.dylib
-  UUID: 8DC5F6C2-CDA9-3B93-AC35-ED584D2C9550
-  Functions: 77
-  Symbols:   123
+  UUID: FB0518B9-DF0F-3A03-A74B-AF1B21C26F8B
+  Functions: 76
+  Symbols:   120
   CStrings:  0
 
Symbols:
+ __ZN9libunwind12UnwindCursorINS_17LocalAddressSpaceENS_15Registers_arm64EE23getInfoFromDwarfSectionERU9__ptrauthILj1ELb1ELj33537EEKyRKNS_18UnwindInfoSectionsEj
- __ZN9libunwind12UnwindCursorINS_17LocalAddressSpaceENS_15Registers_arm64EE23getInfoFromDwarfSectionEmRKNS_18UnwindInfoSectionsEj
- __ZZ29__unw_is_pointer_auth_enabledE4mode
- ___unw_is_pointer_auth_enabled
- _sysctlbyname

```

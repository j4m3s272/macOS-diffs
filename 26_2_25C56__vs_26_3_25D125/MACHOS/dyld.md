## dyld

> `/usr/lib/dyld`

```diff

-1335.0.0.0.0
-  __TEXT.__text: 0x8ae54
-  __TEXT.__const: 0x2430
+1340.0.0.0.0
+  __TEXT.__text: 0x8b56c
+  __TEXT.__const: 0x2470
   __TEXT.__cstring: 0x103af
-  __TEXT.__info_plist: 0x4e3
+  __TEXT.__info_plist: 0x4e4
   __TEXT.__unwind_info: 0x4a0
   __DATA_CONST.__auth_ptr: 0x80
-  __DATA_CONST.__const: 0x7780
+  __DATA_CONST.__const: 0x77c0
   __DATA.__data: 0x2f8
   __DATA.__crash_info: 0x148
   __DATA.__common: 0x8f0

   __DATA_DIRTY.__common: 0x18f4
   __TPRO_CONST.__data: 0x71
   __TPRO_CONST.__allocator: 0x20000
-  UUID: 0975AFBA-C46B-364C-BD84-A75DAA9E455A
-  Functions: 2840
-  Symbols:   3887
+  UUID: BC4DB5F4-1C64-3706-8006-73B78C3E1F1A
+  Functions: 2847
+  Symbols:   3897
   CStrings:  0
 
Symbols:
+ _ZZN5dyld412RuntimeLocks37withLoadersWriteLockAndProtectedStackIZZNS_4APIs11dlopen_fromEPKciPvENK3$_0clEvEUlvE0_EEvT_ENKUlvE_clEv.cold.1
+ __ZN3lsl6VectorINSt3__14pairIPKN5dyld46LoaderEPKcEEEC2IPS9_EET_SD_RNS_9AllocatorE
+ __ZN3lsl9Allocator10makeUniqueINS_6VectorIPKN5dyld46LoaderEEEJPS6_S8_RS0_EEENS_9UniquePtrIT_EEDpOT0_
+ __ZN3lsl9UniquePtrINS_6VectorINSt3__14pairIPKN5dyld46LoaderEPKcEEEEED2Ev
+ __ZN3lsl9UniquePtrINS_6VectorIPKN5dyld46LoaderEEEED2Ev
+ __ZNK5dyld46Loader23runInitializersBottomUpERNS_12RuntimeStateERN3lsl6VectorIPKS0_EES8_
+ __ZZN5dyld412RuntimeLocks37withLoadersWriteLockAndProtectedStackIZZNS_4APIs11dlopen_fromEPKciPvENK3$_0clEvEUlvE0_EEvT_ENKUlvE_clEv
+ ____ZN3lsl13MemoryManager18withProtectedStackIZZN5dyld412RuntimeLocks37withLoadersWriteLockAndProtectedStackIZZNS2_4APIs11dlopen_fromEPKciPvENK3$_0clEvEUlvE0_EEvT_ENKUlvE_clEvEUlvE_EEvSB__block_invoke
+ ____ZN3lsl13MemoryManager26withWritableMemoryInternalIZN5dyld412RuntimeLocks37withLoadersWriteLockAndProtectedStackIZZNS2_4APIs11dlopen_fromEPKciPvENK3$_0clEvEUlvE0_EEvT_EUlvE_EEvSB__block_invoke
+ __block_descriptor_tmp.254
+ __block_descriptor_tmp.307
+ __block_descriptor_tmp.310
+ __block_descriptor_tmp.327
+ __block_descriptor_tmp.331
- __ZNK5dyld46Loader23runInitializersBottomUpERNS_12RuntimeStateERN5dyld35ArrayIPKS0_EES8_
- __block_descriptor_tmp.252
- __block_descriptor_tmp.313
- __block_descriptor_tmp.322
- __block_descriptor_tmp.329
- __block_descriptor_tmp.335
- __block_descriptor_tmp.336

```

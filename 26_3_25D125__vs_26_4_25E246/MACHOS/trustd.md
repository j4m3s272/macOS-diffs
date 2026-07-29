## trustd

> `/usr/libexec/trustd`

```diff

-61901.80.25.0.0
-  __TEXT.__text: 0x68860
+61901.101.4.0.0
+  __TEXT.__text: 0x6c648
   __TEXT.__auth_stubs: 0x23e0
-  __TEXT.__objc_stubs: 0x2f40
-  __TEXT.__objc_methlist: 0xc5c
-  __TEXT.__const: 0x5b52
-  __TEXT.__gcc_except_tab: 0xcc8
-  __TEXT.__cstring: 0x6d6f
-  __TEXT.__oslogstring: 0x6143
-  __TEXT.__objc_classname: 0x194
-  __TEXT.__objc_methname: 0x2e0c
-  __TEXT.__objc_methtype: 0xaf6
-  __TEXT.__info_plist: 0x671
-  __TEXT.__unwind_info: 0x10d0
+  __TEXT.__objc_stubs: 0x3180
+  __TEXT.__objc_methlist: 0xd3c
+  __TEXT.__const: 0x5b82
+  __TEXT.__dlopen_cstrs: 0x54
+  __TEXT.__gcc_except_tab: 0xca8
+  __TEXT.__cstring: 0x6f9d
+  __TEXT.__oslogstring: 0x679d
+  __TEXT.__objc_classname: 0x1b1
+  __TEXT.__objc_methname: 0x3078
+  __TEXT.__objc_methtype: 0xc64
+  __TEXT.__info_plist: 0x670
+  __TEXT.__unwind_info: 0x1148
   __DATA_CONST.__auth_got: 0x1200
-  __DATA_CONST.__got: 0x780
-  __DATA_CONST.__auth_ptr: 0x40
-  __DATA_CONST.__const: 0x5550
-  __DATA_CONST.__cfstring: 0x61a0
-  __DATA_CONST.__objc_classlist: 0x70
+  __DATA_CONST.__got: 0x790
+  __DATA_CONST.__auth_ptr: 0x38
+  __DATA_CONST.__const: 0x5760
+  __DATA_CONST.__cfstring: 0x64c0
+  __DATA_CONST.__objc_classlist: 0x78
   __DATA_CONST.__objc_catlist: 0x18
-  __DATA_CONST.__objc_protolist: 0x28
+  __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x58
+  __DATA_CONST.__objc_superrefs: 0x60
   __DATA_CONST.__objc_intobj: 0x120
   __DATA_CONST.__objc_arraydata: 0xe0
   __DATA_CONST.__objc_arrayobj: 0x48
   __DATA_CONST.__objc_dictobj: 0x190
-  __DATA.__objc_const: 0x14e0
-  __DATA.__objc_selrefs: 0xd80
-  __DATA.__objc_ivar: 0xc0
-  __DATA.__objc_data: 0x460
-  __DATA.__data: 0x3f0
-  __DATA.__bss: 0x540
+  __DATA.__objc_const: 0x1710
+  __DATA.__objc_selrefs: 0xe00
+  __DATA.__objc_ivar: 0xd8
+  __DATA.__objc_data: 0x4b0
+  __DATA.__data: 0x450
+  __DATA.__bss: 0x560
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 169CF90C-8739-3B26-9A8B-1133A4A097F3
-  Functions: 1365
-  Symbols:   831
+  UUID: FACF7619-C759-3A88-B502-C08402C57A13
+  Functions: 1416
+  Symbols:   833
   CStrings:  0
 
Symbols:
+ _OBJC_CLASS_$_NSHashTable
+ __sl_dlopen
+ _abort_report_np
+ _clock_gettime_nsec_np
+ _dlerror
+ _dlsym
+ _kSecTrustInfoRevocationInfoKey
+ _objc_copyStruct
+ _os_unfair_lock_trylock
+ _xpc_dictionary_get_int64
- _SecCRLiteGetCoverageInfo
- _atol
- _objc_retainAutoreleaseReturnValue
- _pthread_mutex_destroy
- _pthread_mutex_init
- _pthread_mutexattr_destroy
- _pthread_mutexattr_init
- _pthread_mutexattr_setpolicy_np

```

## applekeystored

> `/usr/libexec/applekeystored`

```diff

-2155.80.2.0.0
-  __TEXT.__text: 0x32bbc
-  __TEXT.__auth_stubs: 0x1260
+2155.100.115.0.0
+  __TEXT.__text: 0x355cc
+  __TEXT.__auth_stubs: 0x1320
   __TEXT.__objc_stubs: 0xc0
-  __TEXT.__const: 0x1561
-  __TEXT.__oslogstring: 0x331b
-  __TEXT.__cstring: 0x3a90
+  __TEXT.__const: 0x1621
+  __TEXT.__oslogstring: 0x471d
+  __TEXT.__cstring: 0x4110
   __TEXT.__gcc_except_tab: 0x4c
   __TEXT.__swift5_entry: 0x8
   __TEXT.__swift5_typeref: 0x61

   __TEXT.__swift5_proto: 0x2c
   __TEXT.__swift5_types: 0xc
   __TEXT.__objc_methname: 0x6c
-  __TEXT.__unwind_info: 0x800
+  __TEXT.__unwind_info: 0x8f0
   __TEXT.__eh_frame: 0x70
-  __DATA_CONST.__auth_got: 0x940
-  __DATA_CONST.__got: 0xd0
+  __DATA_CONST.__auth_got: 0x9a0
+  __DATA_CONST.__got: 0x118
   __DATA_CONST.__auth_ptr: 0x158
-  __DATA_CONST.__const: 0x1d00
-  __DATA_CONST.__cfstring: 0x3c0
+  __DATA_CONST.__const: 0x1df8
+  __DATA_CONST.__cfstring: 0x480
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA.__objc_selrefs: 0x30
-  __DATA.__data: 0x812
+  __DATA.__data: 0x84a
   __DATA.__common: 0x40
-  __DATA.__bss: 0x6d5
+  __DATA.__bss: 0x6c8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit

   - /System/Library/PrivateFrameworks/MobileActivationMacOS.framework/Versions/A/MobileActivationMacOS
   - /System/Library/PrivateFrameworks/MobileKeyBag.framework/Versions/A/MobileKeyBag
   - /usr/lib/libSystem.B.dylib
+  - /usr/lib/libbootpolicy.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libodaccesstoken.dylib

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: BF081039-FA1B-3BB2-9C0C-200B32090C60
-  Functions: 1063
-  Symbols:   378
+  UUID: 9B32E3BD-C975-31E3-B1DE-8361DF19DCDB
+  Functions: 1286
+  Symbols:   399
   CStrings:  0
 
Symbols:
+ _APFSVolumeGetVEKState
+ _CFDataGetTypeID
+ _CFDictionaryCreateMutableCopy
+ _CFDictionaryGetValueIfPresent
+ _CFDictionaryRemoveValue
+ _CFPropertyListCreateData
+ _CFPropertyListCreateWithData
+ _CFRetain
+ _IOIteratorNext
+ _IORegistryEntryGetChildEntry
+ _IORegistryEntryGetChildIterator
+ _access
+ _aks_fv_apfs_get_blob_by_uuid
+ _aks_fv_owners_exist
+ _aks_verify_password_with_opts
+ _bootpolicy_default_policy_volume_path_value
+ _bootpolicy_default_sfr_manifest_path_value
+ _bootpolicy_update_local_policy_nonce_begin
+ _bootpolicy_update_local_policy_nonce_end
+ _bootpolicy_update_local_policy_nonce_reset
+ _fstat
+ _kAKSIdentityProperty_HasKEK
+ _kAKSIdentityProperty_HasKerberosSRP
+ _kAKSIdentityProperty_HasKeybag
+ _kAKSIdentityProperty_HasNTLM
+ _kAKSIdentityProperty_HasOTI
+ _kAKSIdentityProperty_HasScreenSharingSRP
+ _kCFAllocatorMalloc
+ _uuid_is_null
- ___strlcpy_chk
- _aks_fv_apfs_get_vek
- _faccessat
- _fstatat
- _openat
- _renameat
- _renameatx_np
- _unlinkat

```

## BrowserEngineCore

> `/System/Library/Frameworks/BrowserEngineCore.framework/Versions/A/BrowserEngineCore`

```diff

-7622.1.19.2.0
-  __TEXT.__text: 0x1124
-  __TEXT.__auth_stubs: 0x180
-  __TEXT.__objc_methlist: 0x4c
-  __TEXT.__const: 0x212
-  __TEXT.__cstring: 0x1b8
-  __TEXT.__swift5_typeref: 0x44
+7623.1.14.11.1
+  __TEXT.__text: 0x2040
+  __TEXT.__auth_stubs: 0x370
+  __TEXT.__objc_methlist: 0x7c
+  __TEXT.__const: 0x23a
+  __TEXT.__cstring: 0x352
+  __TEXT.__swift5_typeref: 0x66
   __TEXT.__swift5_reflstr: 0x38
   __TEXT.__swift5_assocty: 0x18
   __TEXT.__constg_swiftt: 0x9c

   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_proto: 0x10
   __TEXT.__swift5_types: 0x10
-  __TEXT.__unwind_info: 0xd0
+  __TEXT.__oslogstring: 0x92
+  __TEXT.__unwind_info: 0x120
+  __TEXT.__eh_frame: 0x40
   __TEXT.__objc_classname: 0x8
-  __TEXT.__objc_methname: 0x6c
-  __TEXT.__objc_methtype: 0x11
-  __TEXT.__objc_stubs: 0x40
-  __DATA_CONST.__got: 0x28
+  __TEXT.__objc_methname: 0x114
+  __TEXT.__objc_methtype: 0x2c
+  __TEXT.__objc_stubs: 0xc0
+  __DATA_CONST.__got: 0x68
   __DATA_CONST.__const: 0x88
   __DATA_CONST.__objc_classlist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x28
-  __AUTH_CONST.__auth_got: 0xc8
-  __AUTH_CONST.__auth_ptr: 0x78
+  __DATA_CONST.__objc_selrefs: 0x60
+  __AUTH_CONST.__auth_got: 0x1c0
+  __AUTH_CONST.__auth_ptr: 0x88
   __AUTH_CONST.__const: 0x1b0
-  __AUTH_CONST.__cfstring: 0xa0
+  __AUTH_CONST.__cfstring: 0x100
   __AUTH_CONST.__objc_const: 0xd8
   __AUTH.__objc_data: 0x100
   __AUTH.__data: 0x28
-  __DATA.__data: 0x38
+  __DATA.__data: 0x68
   __DATA.__bss: 0x230
+  __DATA.__common: 0x18
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
+  - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: EA940438-FAF9-3111-AD11-9F5029F825E6
-  Functions: 48
-  Symbols:   88
+  UUID: 122BAC1D-3445-3CCB-AF4A-B8339BCE2CD7
+  Functions: 70
+  Symbols:   139
   CStrings:  0
 
Symbols:
+ +[_BEUtil checkEligibility]
+ +[_BEUtil checkEligibility].cold.1
+ +[_BEUtil checkEligibility].cold.2
+ +[_BEUtil checkEligibility].cold.3
+ +[_BEUtil currentProcessIsPlatformBinary]
+ +[_BEUtil isDeveloperModeEnabled]
+ +[_BEUtil setEligibilityForTesting:]
+ _NSLocalizedDescriptionKey
+ _OBJC_CLASS_$_NSError
+ _OBJC_CLASS_$_NSException
+ _SecTaskCreateFromSelf
+ _SecTaskGetCodeSignStatus
+ ___assert_rtn
+ ___swift_allocate_value_buffer
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ ___swift_project_value_buffer
+ __os_log_error_impl
+ __os_log_impl
+ __swiftEmptyDictionarySingleton
+ _abort
+ _kCFAllocatorDefault
+ _objc_allocWithZone
+ _objc_msgSend$currentProcessIsPlatformBinary
+ _objc_msgSend$exceptionWithName:reason:userInfo:
+ _objc_msgSend$isDeveloperModeEnabled
+ _objc_msgSend$raise
+ _objc_release
+ _objc_retainAutoreleasedReturnValue
+ _os_eligibility_get_domain_answer
+ _os_log_create
+ _os_log_type_enabled
+ _os_unfair_lock_lock
+ _os_unfair_lock_unlock
+ _s_cachedEligibility
+ _s_cachedEligibilitySet
+ _s_eligibilityForTesting
+ _s_eligibilityForTestingSet
+ _s_eligibilityLock
+ _swift_beginAccess
+ _swift_endAccess
+ _swift_getTypeByMangledNameInContext2
+ _swift_initStackObject
+ _swift_retain
+ _swift_setDeallocating
+ _swift_slowAlloc
+ _swift_slowDealloc
+ _swift_willThrow
+ _symbolic SS_ypt
+ _symbolic _____ySS_yptG s23_ContiguousArrayStorageC
+ _symbolic _____ySSypG s18_DictionaryStorageC
+ _sysctlbyname

```

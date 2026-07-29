## ContactsFoundation

> `/System/Library/PrivateFrameworks/ContactsFoundation.framework/Versions/A/ContactsFoundation`

```diff

-1397.400.21.0.0
-  __TEXT.__text: 0x956a4
-  __TEXT.__auth_stubs: 0x1ad0
-  __TEXT.__objc_methlist: 0xa79c
-  __TEXT.__cstring: 0x6fc4
+1397.500.101.0.0
+  __TEXT.__text: 0x97c64
+  __TEXT.__auth_stubs: 0x1b20
+  __TEXT.__objc_methlist: 0xa7e4
+  __TEXT.__cstring: 0x6b94
   __TEXT.__const: 0x91c
-  __TEXT.__oslogstring: 0x2168
-  __TEXT.__gcc_except_tab: 0x1264
+  __TEXT.__oslogstring: 0x2228
+  __TEXT.__gcc_except_tab: 0x1244
   __TEXT.__ustring: 0x2e2
   __TEXT.__dlopen_cstrs: 0xb5
-  __TEXT.__swift5_typeref: 0x400
+  __TEXT.__swift5_typeref: 0x40c
   __TEXT.__constg_swiftt: 0x3f0
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_mpenum: 0x8

   __TEXT.__swift_as_entry: 0x30
   __TEXT.__swift_as_ret: 0x30
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__unwind_info: 0x3578
-  __TEXT.__eh_frame: 0x5e0
-  __TEXT.__objc_classname: 0x2553
-  __TEXT.__objc_methname: 0x12471
-  __TEXT.__objc_methtype: 0x2ef3
-  __TEXT.__objc_stubs: 0xd100
-  __DATA_CONST.__got: 0xe00
-  __DATA_CONST.__const: 0x1150
+  __TEXT.__unwind_info: 0x3778
+  __TEXT.__eh_frame: 0x530
+  __TEXT.__objc_classname: 0x2742
+  __TEXT.__objc_methname: 0x125a6
+  __TEXT.__objc_methtype: 0x3019
+  __TEXT.__objc_stubs: 0xd320
+  __DATA_CONST.__got: 0xe10
+  __DATA_CONST.__const: 0x1158
   __DATA_CONST.__objc_classlist: 0xa88
   __DATA_CONST.__objc_catlist: 0x98
   __DATA_CONST.__objc_protolist: 0x1f0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4a20
+  __DATA_CONST.__objc_selrefs: 0x4a30
   __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__objc_superrefs: 0x568
   __DATA_CONST.__objc_arraydata: 0x9c88
-  __AUTH_CONST.__auth_got: 0xd78
-  __AUTH_CONST.__auth_ptr: 0x178
-  __AUTH_CONST.__const: 0x5270
-  __AUTH_CONST.__cfstring: 0xac00
-  __AUTH_CONST.__objc_const: 0x15b60
+  __AUTH_CONST.__auth_got: 0xda0
+  __AUTH_CONST.__auth_ptr: 0x180
+  __AUTH_CONST.__const: 0x52c0
+  __AUTH_CONST.__cfstring: 0xac20
+  __AUTH_CONST.__objc_const: 0x15bb0
   __AUTH_CONST.__objc_dictobj: 0x2580
   __AUTH_CONST.__objc_intobj: 0xc0
   __AUTH_CONST.__objc_arrayobj: 0x60
-  __AUTH.__objc_data: 0x33a0
+  __AUTH.__objc_data: 0x30d0
   __AUTH.__data: 0x180
-  __DATA.__objc_ivar: 0x7b8
-  __DATA.__data: 0x19a0
-  __DATA.__bss: 0x5f0
+  __DATA.__objc_ivar: 0x7bc
+  __DATA.__data: 0x1980
+  __DATA.__bss: 0x5d0
   __DATA.__common: 0x8
-  __DATA_DIRTY.__objc_data: 0x3948
-  __DATA_DIRTY.__data: 0x278
-  __DATA_DIRTY.__bss: 0x590
+  __DATA_DIRTY.__objc_data: 0x3c18
+  __DATA_DIRTY.__data: 0x2b0
+  __DATA_DIRTY.__bss: 0x5c0
   __DATA_DIRTY.__common: 0x28
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: FA41D41E-94D4-35F6-812C-589B6AEAD7DC
-  Functions: 4765
-  Symbols:   10941
+  UUID: 8ACF2892-1B73-3452-BA06-E166299D6382
+  Functions: 4797
+  Symbols:   11027
   CStrings:  0
 
Symbols:
+ +[_CNQueueScheduler os_log]
+ +[_CNQueueScheduler os_log].cold.1
+ -[CNFoundationUserDefaults setShowContactPhotos:]
+ -[CNFoundationUserDefaults showContactPhotos]
+ OBJC_IVAR_$_CNFoundationUserDefaults.showContactPhotos
+ _CNDefaultsShowContactPhotosKey
+ _OBJC_$_PROP_LIST_CNFoundationUserDefaults.127
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ __62-[_CNQueueScheduler afterDelay:performBlock:qualityOfService:]_block_invoke.5
+ __62-[_CNQueueScheduler afterDelay:performBlock:qualityOfService:]_block_invoke.6
+ __OBJC_$_CLASS_METHODS__CNQueueScheduler
+ ___27+[_CNQueueScheduler os_log]_block_invoke
+ ___block_descriptor_72_e8_32s40s48s56s64bs_e5_v8?0l
+ ___copy_helper_block_e8_32s40s48s56s64b
+ ___destroy_helper_block_e8_32s40s48s56s64s
+ _dispatch_activate
+ _objc_claimAutoreleasedReturnValue
+ _objc_msgSend$bundleIdentifierForAuditToken:
+ _objc_msgSend$createSymmetricKeyIfNeededWithLabel:
+ _objc_msgSend$environment
+ _objc_msgSend$existingSymmetricKeyWithLabel:
+ _objc_msgSend$initWithDouble:
+ _objc_msgSend$initWithSchedulers:
+ _objc_msgSend$isKeychainEnabled
+ _objc_msgSend$keychainFacade
+ _objc_msgSend$pendingBlockCount
+ _objc_msgSend$processIdentifierForAuditToken:
+ _objc_msgSend$processNameForAuditToken:
+ _objc_msgSend$setBool:forKey:
+ _objc_msgSend$setValue:forKey:
+ _objc_msgSend$signatureWithDomain:type:subType:detectedProcess:triggerThresholdValues:
+ _objc_msgSend$snapshotWithSignature:duration:event:payload:reply:
+ _objc_msgSend$synchronousDataWithContentsOfURL:timeout:
+ _objc_msgSend$valueForKey:onCacheMiss:
+ _swift_bridgeObjectRelease_n
+ _swift_bridgeObjectRetain_n
+ _swift_release_n
+ _swift_retain_n
+ _symbolic _____Sg_ABt 9CryptoKit12SymmetricKeyV
- _OBJC_$_PROP_LIST_CNFoundationUserDefaults.119
- ___62-[_CNQueueScheduler afterDelay:performBlock:qualityOfService:]_block_invoke_2
- __block_literal_global.122
- _objc_retainAutoreleaseReturnValue

```

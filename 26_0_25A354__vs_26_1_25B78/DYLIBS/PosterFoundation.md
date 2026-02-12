## PosterFoundation

> `/System/Library/PrivateFrameworks/PosterFoundation.framework/Versions/A/PosterFoundation`

```diff

-290.0.0.0.0
-  __TEXT.__text: 0x49c6c
+304.1.3.400.0
+  __TEXT.__text: 0x4a700
   __TEXT.__auth_stubs: 0xe60
-  __TEXT.__objc_methlist: 0x3158
+  __TEXT.__objc_methlist: 0x3240
   __TEXT.__const: 0x19e
-  __TEXT.__cstring: 0x3cf9
-  __TEXT.__oslogstring: 0x30d1
-  __TEXT.__gcc_except_tab: 0x1104
-  __TEXT.__unwind_info: 0x1298
-  __TEXT.__objc_classname: 0x720
-  __TEXT.__objc_methname: 0x7496
-  __TEXT.__objc_methtype: 0x1273
-  __TEXT.__objc_stubs: 0x56c0
-  __DATA_CONST.__got: 0x4e8
-  __DATA_CONST.__const: 0x690
-  __DATA_CONST.__objc_classlist: 0x1a0
+  __TEXT.__cstring: 0x3d51
+  __TEXT.__oslogstring: 0x3142
+  __TEXT.__gcc_except_tab: 0x110c
+  __TEXT.__unwind_info: 0x12c8
+  __TEXT.__objc_classname: 0x72b
+  __TEXT.__objc_methname: 0x75d8
+  __TEXT.__objc_methtype: 0x12a3
+  __TEXT.__objc_stubs: 0x57a0
+  __DATA_CONST.__got: 0x500
+  __DATA_CONST.__const: 0x688
+  __DATA_CONST.__objc_classlist: 0x1a8
   __DATA_CONST.__objc_catlist: 0x78
   __DATA_CONST.__objc_protolist: 0xb0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1d80
+  __DATA_CONST.__objc_selrefs: 0x1dd0
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x178
+  __DATA_CONST.__objc_superrefs: 0x180
   __DATA_CONST.__objc_arraydata: 0x128
   __AUTH_CONST.__auth_got: 0x740
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x17f0
-  __AUTH_CONST.__cfstring: 0x3c20
-  __AUTH_CONST.__objc_const: 0x80f0
+  __AUTH_CONST.__const: 0x17d0
+  __AUTH_CONST.__cfstring: 0x3d00
+  __AUTH_CONST.__objc_const: 0x8260
   __AUTH_CONST.__objc_arrayobj: 0x78
   __AUTH_CONST.__objc_intobj: 0x60
-  __AUTH.__objc_data: 0x4b0
-  __DATA.__objc_ivar: 0x2dc
+  __AUTH.__objc_data: 0x500
+  __DATA.__objc_ivar: 0x2e8
   __DATA.__data: 0x850
-  __DATA.__bss: 0x98
+  __DATA.__bss: 0x90
   __DATA_DIRTY.__objc_data: 0xb90
   __DATA_DIRTY.__bss: 0x1f0
   __DATA_DIRTY.__common: 0xc

   - /usr/lib/swift/libswiftAccelerate.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftMetal.dylib

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: ACAEAD1D-7559-3F96-9694-E7FCCABCFB68
-  Functions: 1624
-  Symbols:   4007
+  UUID: 0D764DE4-E63A-3E5C-9714-B403DEFB2F43
+  Functions: 1645
+  Symbols:   4046
   CStrings:  0
 
Symbols:
+ +[PFFileSystemStagedURL commitStagedURLs:destinationURLsForSwap:stagingURLsForSwap:stagingURL:fileManager:error:].cold.1
+ +[PFLRUCache new]
+ -[PFFileSystemStagedURL commitDescription]
+ -[PFFileSystemStagedURL description]
+ -[PFFileSystemStagedURL initWithEndpoint:commitHandler:commitDescription:]
+ -[PFFileSystemStagedURL initWithEndpoint:commitHandler:commitDescription:].cold.1
+ -[PFFileSystemStagedURL initWithEndpoint:commitHandler:commitDescription:].cold.2
+ -[PFFileSystemStagedURL initWithEndpoint:commitHandler:commitDescription:].cold.3
+ -[PFLRUCache .cxx_destruct]
+ -[PFLRUCache _cleanup]
+ -[PFLRUCache _promoteObject:forKey:]
+ -[PFLRUCache capacity]
+ -[PFLRUCache copyWithZone:]
+ -[PFLRUCache count]
+ -[PFLRUCache initWithCapacity:]
+ -[PFLRUCache init]
+ -[PFLRUCache objectForKey:]
+ -[PFLRUCache objectForKey:ifNil:]
+ -[PFLRUCache removeAllObjects]
+ -[PFLRUCache removeObjectForKey:]
+ -[PFLRUCache setCapacity:]
+ -[PFLRUCache setObject:forKey:]
+ -[PFPosterArchiver _unarchiveWithHandler:manifest:error:].cold.12
+ -[PFPosterArchiver _unarchiveWithHandler:manifest:error:].cold.13
+ GCC_except_table5
+ GCC_except_table9
+ OBJC_IVAR_$_PFFileSystemStagedURL._commitDescription
+ OBJC_IVAR_$_PFLRUCache._capacity
+ OBJC_IVAR_$_PFLRUCache._storage
+ _OBJC_CLASS_$_BSMutableOrderedDictionary
+ _OBJC_CLASS_$_BSOrderedDictionaryKeyStrategy
+ _OBJC_CLASS_$_PFLRUCache
+ _OBJC_METACLASS_$_PFLRUCache
+ __57-[PFPosterArchiver _unarchiveWithHandler:manifest:error:]_block_invoke.65
+ __65-[PFPosterArchiver unarchivePathAppleArchiveData:manifest:error:]_block_invoke_2.cold.1
+ __OBJC_$_CLASS_METHODS_PFLRUCache
+ __OBJC_$_INSTANCE_METHODS_PFLRUCache
+ __OBJC_$_INSTANCE_VARIABLES_PFLRUCache
+ __OBJC_$_PROP_LIST_PFLRUCache
+ __OBJC_CLASS_PROTOCOLS_$_PFLRUCache
+ __OBJC_CLASS_RO_$_PFLRUCache
+ __OBJC_METACLASS_RO_$_PFLRUCache
+ ___27-[PFLRUCache copyWithZone:]_block_invoke
+ ___31-[PFOSUnfairLock performBlock:]_block_invoke
+ ___65-[PFPosterArchiver unarchivePathAppleArchiveData:manifest:error:]_block_invoke_2
+ ___block_descriptor_40_e8_32s_e15_v32?0816^B24l
+ __block_literal_global.28
+ _objc_msgSend$_cleanup
+ _objc_msgSend$_promoteObject:forKey:
+ _objc_msgSend$capacity
+ _objc_msgSend$initWithCapacity:keyOrderingStrategy:
+ _objc_msgSend$initWithEndpoint:commitHandler:commitDescription:
+ _objc_msgSend$pf_versionsURLForIdentifierURL:
+ _objc_msgSend$removeObjectAtIndex:
+ _objc_msgSend$sortByInsertionOrder
- -[PFFileSystemStagedURL initWithEndpoint:commitHandler:].cold.1
- -[PFFileSystemStagedURL initWithEndpoint:commitHandler:].cold.2
- GCC_except_table6
- PFBundleIdentifierRequiresMemoryHogAssertion.cold.1
- PFBundleIdentifierRequiresMemoryHogAssertion.onceToken
- __57-[PFPosterArchiver _unarchiveWithHandler:manifest:error:]_block_invoke.66
- __65-[PFPosterArchiver unarchivePathAppleArchiveData:manifest:error:]_block_invoke.52
- __PFBundleIdentifierRequiresMemoryHogAssertion_block_invoke.cold.1
- ___30-[PFDebounceFilter allowEvent]_block_invoke
- ___PFBundleIdentifierRequiresMemoryHogAssertion_block_invoke
- ___block_descriptor_48_e8_32s_e5_v8?0l
- __block_literal_global.31
- __block_literal_global.33
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_PosterFoundation
- _objc_msgSend$initWithEndpoint:commitHandler:

```

## PosterFoundation

> `/System/Library/PrivateFrameworks/PosterFoundation.framework/Versions/A/PosterFoundation`

```diff

-304.2.6.0.0
-  __TEXT.__text: 0x4a99c
-  __TEXT.__auth_stubs: 0xe70
-  __TEXT.__objc_methlist: 0x3268
-  __TEXT.__const: 0x19e
-  __TEXT.__cstring: 0x3ee0
-  __TEXT.__oslogstring: 0x3142
-  __TEXT.__gcc_except_tab: 0x110c
-  __TEXT.__unwind_info: 0x12e0
-  __TEXT.__objc_classname: 0x737
-  __TEXT.__objc_methname: 0x7633
-  __TEXT.__objc_methtype: 0x12a3
-  __TEXT.__objc_stubs: 0x57c0
+304.3.7.0.0
+  __TEXT.__text: 0x4bc90
+  __TEXT.__auth_stubs: 0xed0
+  __TEXT.__objc_methlist: 0x3330
+  __TEXT.__const: 0x1a6
+  __TEXT.__cstring: 0x3f78
+  __TEXT.__oslogstring: 0x3336
+  __TEXT.__gcc_except_tab: 0xeb8
+  __TEXT.__unwind_info: 0x12d0
+  __TEXT.__objc_classname: 0x757
+  __TEXT.__objc_methname: 0x7796
+  __TEXT.__objc_methtype: 0x1337
+  __TEXT.__objc_stubs: 0x5940
   __DATA_CONST.__got: 0x518
-  __DATA_CONST.__const: 0x690
-  __DATA_CONST.__objc_classlist: 0x1a8
+  __DATA_CONST.__const: 0x670
+  __DATA_CONST.__objc_classlist: 0x1b0
   __DATA_CONST.__objc_catlist: 0x80
   __DATA_CONST.__objc_protolist: 0xb0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1de8
+  __DATA_CONST.__objc_selrefs: 0x1e48
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x180
+  __DATA_CONST.__objc_superrefs: 0x188
   __DATA_CONST.__objc_arraydata: 0x180
-  __AUTH_CONST.__auth_got: 0x748
+  __AUTH_CONST.__auth_got: 0x778
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x1820
-  __AUTH_CONST.__cfstring: 0x3e00
-  __AUTH_CONST.__objc_const: 0x82b8
+  __AUTH_CONST.__const: 0x1850
+  __AUTH_CONST.__cfstring: 0x3f80
+  __AUTH_CONST.__objc_const: 0x8480
   __AUTH_CONST.__objc_arrayobj: 0x78
   __AUTH_CONST.__objc_intobj: 0x60
-  __AUTH.__objc_data: 0x500
-  __DATA.__objc_ivar: 0x2e8
+  __AUTH.__objc_data: 0x550
+  __DATA.__objc_ivar: 0x2f4
   __DATA.__data: 0x850
   __DATA.__bss: 0xa0
   __DATA_DIRTY.__objc_data: 0xb90

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 5A6C9E94-E1D9-3507-89EB-A6D34F61435C
-  Functions: 1651
-  Symbols:   4064
+  UUID: E59E0703-09AD-315F-A221-95F2611A76CA
+  Functions: 1672
+  Symbols:   4112
   CStrings:  0
 
Symbols:
+ +[PFPosterExtensionProvider newBundleIdentifierForOldBundleIdentifier:]
+ -[LSPropertyList(PosterFoundation) pf_hasPosterBundleIdentifierMigrationMetadata]
+ -[LSPropertyList(PosterFoundation) pf_oldBundleIdentifiersForPosterMigration]
+ -[NSURL(PosterFoundation) pf_sha256Hash]
+ -[PFPosterExtensionInstanceProvider _lock_decrementEntry:forKey:]
+ -[PFPosterExtensionInstanceProvider _lock_generateInstanceIdentifierForBundleIdentifier:reason:]
+ -[PFPosterExtensionInstanceProvider _lock_invalidateEntry:forKey:]
+ -[PFPosterExtensionInstanceProvider _stateCaptureDescription]
+ -[_PFPosterExtensionInstanceEntry .cxx_destruct]
+ -[_PFPosterExtensionInstanceEntry dealloc]
+ -[_PFPosterExtensionInstanceEntry decrementReferenceCount]
+ -[_PFPosterExtensionInstanceEntry decrementReferenceCount].cold.1
+ -[_PFPosterExtensionInstanceEntry incrementReferenceCount]
+ -[_PFPosterExtensionInstanceEntry incrementReferenceCount].cold.1
+ -[_PFPosterExtensionInstanceEntry initWithInstance:]
+ -[_PFPosterExtensionInstanceEntry instance]
+ -[_PFPosterExtensionInstanceEntry invalidate]
+ -[_PFPosterExtensionInstanceEntry isValid]
+ -[_PFPosterExtensionInstanceEntry referenceCount]
+ GCC_except_table59
+ GCC_except_table74
+ GCC_except_table92
+ OBJC_IVAR_$_PFPosterExtensionInstanceProvider._lock
+ OBJC_IVAR_$_PFPosterExtensionInstanceProvider._lock_entryForKey
+ OBJC_IVAR_$_PFPosterExtensionInstanceProvider._stateCaptureInvalidatable
+ OBJC_IVAR_$__PFPosterExtensionInstanceEntry._instance
+ OBJC_IVAR_$__PFPosterExtensionInstanceEntry._referenceCount
+ _BSLogAddStateCaptureBlock
+ _CC_SHA256_Final
+ _CC_SHA256_Init
+ _CC_SHA256_Update
+ _OBJC_CLASS_$__PFPosterExtensionInstanceEntry
+ _OBJC_METACLASS_$__PFPosterExtensionInstanceEntry
+ _PFServerPosterTypeIsDescriptor
+ __OBJC_$_INSTANCE_METHODS__PFPosterExtensionInstanceEntry
+ __OBJC_$_INSTANCE_VARIABLES__PFPosterExtensionInstanceEntry
+ __OBJC_$_PROP_LIST__PFPosterExtensionInstanceEntry
+ __OBJC_CLASS_PROTOCOLS_$__PFPosterExtensionInstanceEntry
+ __OBJC_CLASS_RO_$__PFPosterExtensionInstanceEntry
+ __OBJC_METACLASS_RO_$__PFPosterExtensionInstanceEntry
+ ___71+[PFPosterExtensionProvider newBundleIdentifierForOldBundleIdentifier:]_block_invoke
+ ___71-[PFPosterExtensionInstanceProvider initWithDefaultInstanceIdentifier:]_block_invoke
+ ___77-[LSPropertyList(PosterFoundation) pf_oldBundleIdentifiersForPosterMigration]_block_invoke
+ ___block_descriptor_40_e8_32w_e5_8?0l
+ ___block_descriptor_48_e8_32s40r_e44_v32?0"NSString"8"PFPosterExtension"16^B24l
+ __block_literal_global.176
+ _objc_msgSend$_lock_decrementEntry:forKey:
+ _objc_msgSend$_lock_generateInstanceIdentifierForBundleIdentifier:reason:
+ _objc_msgSend$_lock_invalidateEntry:forKey:
+ _objc_msgSend$_stateCaptureDescription
+ _objc_msgSend$bs_compactMap:
+ _objc_msgSend$decrementReferenceCount
+ _objc_msgSend$extensionsForIdentifier
+ _objc_msgSend$incrementReferenceCount
+ _objc_msgSend$initWithInstance:
+ _objc_msgSend$instance
+ _objc_msgSend$pf_hasPosterBundleIdentifierMigrationMetadata
+ _objc_msgSend$pf_oldBundleIdentifiersForPosterMigration
+ _objc_msgSend$readDataOfLength:
+ _objc_msgSend$referenceCount
+ _os_unfair_recursive_lock_lock_with_options
+ _os_unfair_recursive_lock_unlock
- -[PFPosterExtensionInstancePool _buildKeyForExtensionIdentifier:reason:]
- GCC_except_table65
- GCC_except_table68
- GCC_except_table69
- GCC_except_table72
- GCC_except_table77
- GCC_except_table79
- OBJC_IVAR_$_PFPosterExtensionInstanceProvider._extensionBundleIdentifierWithReasonToInstanceMap
- OBJC_IVAR_$_PFPosterExtensionInstanceProvider._extensionBundleInstanceToReasonMap
- _OBJC_CLASS_$_NSCountedSet
- ___43-[PFPosterExtensionInstanceProvider cancel]_block_invoke
- ___68-[PFPosterExtensionInstanceProvider extensionInstanceDidInvalidate:]_block_invoke
- ___block_descriptor_32_e42_v32?0"PFPosterExtensionInstance"8Q16^B24l
- ___block_descriptor_48_e8_32s40s_e52_v32?0"NSString"8"PFPosterExtensionInstance"16^B24l
- __block_literal_global.245
- __block_literal_global.29
- _objc_msgSend$_buildKeyForExtensionIdentifier:reason:
- _objc_msgSend$keyEnumerator

```

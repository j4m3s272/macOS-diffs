## EmailFoundation

> `/System/Library/PrivateFrameworks/EmailFoundation.framework/Versions/A/EmailFoundation`

```diff

-3864.200.81.1.6
-  __TEXT.__text: 0x6dd00
-  __TEXT.__auth_stubs: 0x1210
-  __TEXT.__objc_methlist: 0x668c
-  __TEXT.__gcc_except_tab: 0xc08c
-  __TEXT.__const: 0x1fa
-  __TEXT.__cstring: 0x43c7
+3864.300.41.1.7
+  __TEXT.__text: 0x70488
+  __TEXT.__auth_stubs: 0x13a0
+  __TEXT.__objc_methlist: 0x67fc
+  __TEXT.__gcc_except_tab: 0xc0dc
+  __TEXT.__const: 0x3f8
+  __TEXT.__cstring: 0x43a7
   __TEXT.__oslogstring: 0xb2c
   __TEXT.__ustring: 0x64
-  __TEXT.__swift5_typeref: 0xda
+  __TEXT.__swift5_typeref: 0x140
   __TEXT.__swift5_capture: 0xd0
-  __TEXT.__constg_swiftt: 0x128
-  __TEXT.__swift5_reflstr: 0x3d
-  __TEXT.__swift5_fieldmd: 0x7c
-  __TEXT.__swift5_builtin: 0x14
-  __TEXT.__swift5_types: 0x10
-  __TEXT.__unwind_info: 0x4a58
-  __TEXT.__eh_frame: 0xb8
-  __TEXT.__objc_classname: 0xe4c
-  __TEXT.__objc_methname: 0xc287
-  __TEXT.__objc_methtype: 0x1bb5
-  __TEXT.__objc_stubs: 0x8a80
-  __DATA_CONST.__got: 0x740
+  __TEXT.__constg_swiftt: 0x160
+  __TEXT.__swift5_reflstr: 0x52
+  __TEXT.__swift5_fieldmd: 0xcc
+  __TEXT.__swift5_builtin: 0x28
+  __TEXT.__swift5_types: 0x18
+  __TEXT.__swift5_mpenum: 0x8
+  __TEXT.__swift5_proto: 0x18
+  __TEXT.__unwind_info: 0x4b60
+  __TEXT.__eh_frame: 0x200
+  __TEXT.__objc_classname: 0xe76
+  __TEXT.__objc_methname: 0xc256
+  __TEXT.__objc_methtype: 0x1bf7
+  __TEXT.__objc_stubs: 0x8aa0
+  __DATA_CONST.__got: 0x780
   __DATA_CONST.__const: 0x7c8
-  __DATA_CONST.__objc_classlist: 0x448
+  __DATA_CONST.__objc_classlist: 0x450
   __DATA_CONST.__objc_catlist: 0x100
-  __DATA_CONST.__objc_protolist: 0x118
+  __DATA_CONST.__objc_protolist: 0x120
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x34c8
+  __DATA_CONST.__objc_selrefs: 0x34c0
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x390
+  __DATA_CONST.__objc_superrefs: 0x398
   __DATA_CONST.__objc_arraydata: 0x48
-  __AUTH_CONST.__auth_got: 0x920
-  __AUTH_CONST.__auth_ptr: 0x50
-  __AUTH_CONST.__const: 0x2c90
+  __AUTH_CONST.__auth_got: 0x9e8
+  __AUTH_CONST.__auth_ptr: 0xa8
+  __AUTH_CONST.__const: 0x2d70
   __AUTH_CONST.__cfstring: 0x50e0
-  __AUTH_CONST.__objc_const: 0xc290
+  __AUTH_CONST.__objc_const: 0xc4f8
   __AUTH_CONST.__objc_intobj: 0x150
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH.__objc_data: 0x550
-  __DATA.__objc_ivar: 0x520
-  __DATA.__data: 0xe40
+  __AUTH.__objc_data: 0x5a0
+  __DATA.__objc_ivar: 0x528
+  __DATA.__data: 0xee0
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0x198
+  __DATA.__bss: 0x4a0
   __DATA_DIRTY.__objc_data: 0x2580
   __DATA_DIRTY.__data: 0x90
   __DATA_DIRTY.__bss: 0x318

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 61799362-CB8A-3C6B-9A25-D2D40EF8CDFD
-  Functions: 2676
-  Symbols:   7542
+  UUID: 1EC75C9A-07E7-32BA-9D83-25C83E7E1E46
+  Functions: 2764
+  Symbols:   7624
   CStrings:  0
 
Symbols:
+ +[EFCancelationToken tokenWithCancelationBlock:]
+ +[EFCancelationToken tokenWithLabel:cancelationBlock:]
+ +[_EFCancelationTokenImpl _descriptionString]
+ +[_EFCancelationTokenImpl tokenWithCancelationBlock:]
+ +[_EFCancelationTokenImpl tokenWithLabel:cancelationBlock:]
+ -[EFCancelationToken .cxx_destruct]
+ -[EFCancelationToken addCancelable:]
+ -[EFCancelationToken addCancelationBlock:]
+ -[EFCancelationToken cancel]
+ -[EFCancelationToken initWithLabel:]
+ -[EFCancelationToken init]
+ -[EFCancelationToken invoke]
+ -[EFCancelationToken isCanceled]
+ -[EFCancelationToken label]
+ -[EFCancelationToken removeAllCancelationBlocks]
+ -[EFManualCancelationToken .cxx_destruct]
+ -[EFManualCancelationToken initWithLabel:]
+ -[EFManualCancelationToken init]
+ -[EFManualCancelationToken invoke]
+ -[EFManualCancelationToken label]
+ -[_EFCancelationTokenImpl addCancelable:]
+ -[_EFCancelationTokenImpl addCancelationBlock:]
+ -[_EFCancelationTokenImpl cancel]
+ -[_EFCancelationTokenImpl isCanceled]
+ -[_EFCancelationTokenImpl removeAllCancelationBlocks]
+ OBJC_IVAR_$_EFCancelationToken._impl
+ OBJC_IVAR_$_EFManualCancelationToken._impl
+ _AnalyticsSendEvent
+ _OBJC_CLASS_$__EFCancelationTokenImpl
+ _OBJC_METACLASS_$__EFCancelationTokenImpl
+ __OBJC_$_CLASS_METHODS_EFCancelationToken
+ __OBJC_$_CLASS_METHODS__EFCancelationTokenImpl
+ __OBJC_$_INSTANCE_METHODS__EFCancelationTokenImpl
+ __OBJC_$_INSTANCE_VARIABLES_EFCancelationToken
+ __OBJC_$_INSTANCE_VARIABLES_EFManualCancelationToken
+ __OBJC_$_PROP_LIST_EFCancelableToken
+ __OBJC_$_PROP_LIST_EFCancelationToken
+ __OBJC_$_PROP_LIST__EFCancelationTokenImpl
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_EFCancelableToken
+ __OBJC_$_PROTOCOL_METHOD_TYPES_EFCancelableToken
+ __OBJC_$_PROTOCOL_REFS_EFCancelableToken
+ __OBJC_CLASS_PROTOCOLS_$_EFCancelationToken
+ __OBJC_CLASS_PROTOCOLS_$__EFCancelationTokenImpl
+ __OBJC_CLASS_RO_$__EFCancelationTokenImpl
+ __OBJC_LABEL_PROTOCOL_$_EFCancelableToken
+ __OBJC_METACLASS_RO_$__EFCancelationTokenImpl
+ __OBJC_PROTOCOL_$_EFCancelableToken
+ ___41-[_EFCancelationTokenImpl addCancelable:]_block_invoke
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_memcpy17_8
+ ___swift_memcpy24_8
+ __swiftEmptyArrayStorage
+ __swift_stdlib_malloc_size
+ _associated conformance 15EmailFoundation5EventV5ValueOSHAASQ
+ _associated conformance 15EmailFoundation5EventVSHAASQ
+ _get_enum_tag_for_layout_string 15EmailFoundation5EventV5ValueO
+ _malloc_size
+ _memmove
+ _objc_msgSend$removeAllCancelationBlocks
+ _swift_arrayInitWithCopy
+ _swift_bridgeObjectRelease
+ _swift_bridgeObjectRetain
+ _swift_bridgeObjectRetain_n
+ _swift_cvw_assignWithCopy
+ _swift_cvw_assignWithTake
+ _swift_cvw_destroy
+ _swift_cvw_enumFn_getEnumTag
+ _swift_cvw_initWithCopy
+ _swift_cvw_initializeBufferWithCopyOfBuffer
+ _swift_getTypeByMangledNameInContextInMetadataState2
+ _swift_getWitnessTable
+ _swift_isUniquelyReferenced_nonNull_native
+ _symbolic SDySS_____G 15EmailFoundation5EventV5ValueO
+ _symbolic SS
+ _symbolic SaySSG
+ _symbolic Si
+ _symbolic _____ 15EmailFoundation5EventV
+ _symbolic _____ 15EmailFoundation5EventV5ValueO
+ _symbolic _____ySSG s23_ContiguousArrayStorageC
+ _symbolic _____ySSSo8NSObjectCG s18_DictionaryStorageC
+ _symbolic _____ySnySiGG s23_ContiguousArrayStorageC
+ _type_layout_string 15EmailFoundation5EventV
+ _type_layout_string 15EmailFoundation5EventV5ValueO
- +[EFManualCancelationToken _descriptionString]
- -[EFMutableOrderedDictionary indexWhereObjectWouldBeInserted:usingObjectComparator:]
- ___42-[EFManualCancelationToken addCancelable:]_block_invoke
- ___84-[EFMutableOrderedDictionary indexWhereObjectWouldBeInserted:usingObjectComparator:]_block_invoke
- ___block_descriptor_48_ea8_32s40bs_e37_q24?0"<NSCopying>"8"<NSCopying>"16l

```

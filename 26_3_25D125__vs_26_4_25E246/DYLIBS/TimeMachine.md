## TimeMachine

> `/System/Library/PrivateFrameworks/TimeMachine.framework/Versions/A/TimeMachine`

```diff

-2523.0.0.0.0
-  __TEXT.__text: 0xbd3fc
-  __TEXT.__auth_stubs: 0x2760
-  __TEXT.__objc_methlist: 0x57e8
-  __TEXT.__const: 0x3640
-  __TEXT.__gcc_except_tab: 0x1fc4
-  __TEXT.__cstring: 0xc5c3
+2535.0.0.0.0
+  __TEXT.__text: 0xbd5c8
+  __TEXT.__auth_stubs: 0x2730
+  __TEXT.__objc_methlist: 0x58f8
+  __TEXT.__const: 0x38a0
+  __TEXT.__gcc_except_tab: 0x1fc8
+  __TEXT.__cstring: 0xc5dd
   __TEXT.__ustring: 0x4
   __TEXT.__oslogstring: 0xb
   __TEXT.__dlopen_cstrs: 0xb0

   __TEXT.__swift_as_entry: 0x140
   __TEXT.__swift_as_ret: 0x148
   __TEXT.__swift5_protos: 0x10
-  __TEXT.__unwind_info: 0x2f70
-  __TEXT.__eh_frame: 0x3420
-  __TEXT.__objc_classname: 0x8cd
-  __TEXT.__objc_methname: 0xcc25
-  __TEXT.__objc_methtype: 0x231f
-  __TEXT.__objc_stubs: 0x9760
+  __TEXT.__unwind_info: 0x2fb0
+  __TEXT.__eh_frame: 0x345c
+  __TEXT.__objc_classname: 0x9c2
+  __TEXT.__objc_methname: 0xd025
+  __TEXT.__objc_methtype: 0x2401
+  __TEXT.__objc_stubs: 0x9900
   __DATA_CONST.__got: 0xb08
-  __DATA_CONST.__const: 0xa40
-  __DATA_CONST.__objc_classlist: 0x290
+  __DATA_CONST.__const: 0xa68
+  __DATA_CONST.__objc_classlist: 0x298
   __DATA_CONST.__objc_catlist: 0x70
-  __DATA_CONST.__objc_protolist: 0xd8
+  __DATA_CONST.__objc_protolist: 0xe0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3298
+  __DATA_CONST.__objc_selrefs: 0x32f8
   __DATA_CONST.__objc_protorefs: 0x20
-  __DATA_CONST.__objc_superrefs: 0x220
-  __DATA_CONST.__objc_arraydata: 0x108
-  __AUTH_CONST.__auth_got: 0x13c8
+  __DATA_CONST.__objc_superrefs: 0x228
+  __DATA_CONST.__objc_arraydata: 0xf8
+  __AUTH_CONST.__auth_got: 0x13b0
   __AUTH_CONST.__auth_ptr: 0x390
-  __AUTH_CONST.__const: 0x5840
-  __AUTH_CONST.__cfstring: 0x85c0
-  __AUTH_CONST.__objc_const: 0x8908
-  __AUTH_CONST.__objc_intobj: 0x270
-  __AUTH_CONST.__objc_arrayobj: 0x90
+  __AUTH_CONST.__const: 0x58d0
+  __AUTH_CONST.__cfstring: 0x82e0
+  __AUTH_CONST.__objc_const: 0x8af8
+  __AUTH_CONST.__objc_intobj: 0x258
+  __AUTH_CONST.__objc_arrayobj: 0x78
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH.__objc_data: 0xff8
+  __AUTH.__objc_data: 0x1048
   __AUTH.__data: 0x1f8
-  __DATA.__objc_ivar: 0x46c
-  __DATA.__data: 0x9218
-  __DATA.__bss: 0x3780
+  __DATA.__objc_ivar: 0x484
+  __DATA.__data: 0x9278
+  __DATA.__bss: 0x37b0
   __DATA.__common: 0x18
   __DATA_DIRTY.__objc_data: 0xab0
   __DATA_DIRTY.__data: 0x230
-  __DATA_DIRTY.__bss: 0x6f0
+  __DATA_DIRTY.__bss: 0x6e0
   __DATA_DIRTY.__common: 0x8
   - /System/Library/Frameworks/ApplicationServices.framework/Versions/A/ApplicationServices
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: C6365FA2-D8BE-3BEE-B4F3-4EE14BBDB05F
-  Functions: 3653
-  Symbols:   6042
+  UUID: B26AC117-9EBC-3327-88EA-73EF1F9CFC34
+  Functions: 3666
+  Symbols:   6106
   CStrings:  0
 
Symbols:
+ -[NSURL(TMAdditions) tm_fsync:]
+ -[TMAsyncDelegate .cxx_destruct]
+ -[TMAsyncDelegate dealloc]
+ -[TMAsyncDelegate dmAsyncFinishedForDisk:mainError:detailError:dictionary:]
+ -[TMAsyncDelegate dmAsyncMessageForDisk:string:dictionary:]
+ -[TMAsyncDelegate dmAsyncProgressForDisk:barberPole:percent:]
+ -[TMAsyncDelegate dmAsyncStartedForDisk:]
+ -[TMAsyncDelegate errorBlock]
+ -[TMAsyncDelegate finishBlock]
+ -[TMAsyncDelegate initWithManager:]
+ -[TMAsyncDelegate messageBlock]
+ -[TMAsyncDelegate progressBlock]
+ -[TMAsyncDelegate setErrorBlock:]
+ -[TMAsyncDelegate setFinishBlock:]
+ -[TMAsyncDelegate setMessageBlock:]
+ -[TMAsyncDelegate setProgressBlock:]
+ -[TMAsyncDelegate setStartBlock:]
+ -[TMAsyncDelegate startBlock]
+ -[TMDiskImage _setHostUUID:modelID:]
+ GCC_except_table44
+ GCC_except_table69
+ OBJC_IVAR_$_TMAsyncDelegate._errorBlock
+ OBJC_IVAR_$_TMAsyncDelegate._finishBlock
+ OBJC_IVAR_$_TMAsyncDelegate._manager
+ OBJC_IVAR_$_TMAsyncDelegate._messageBlock
+ OBJC_IVAR_$_TMAsyncDelegate._progressBlock
+ OBJC_IVAR_$_TMAsyncDelegate._startBlock
+ _OBJC_CLASS_$_DICreateASIFParams
+ _OBJC_CLASS_$_DICreateRAWParams
+ _OBJC_CLASS_$_DICreateUDSBParams
+ _OBJC_CLASS_$_TMAsyncDelegate
+ _OBJC_METACLASS_$_TMAsyncDelegate
+ _OUTLINED_FUNCTION_0
+ _OUTLINED_FUNCTION_1
+ _OUTLINED_FUNCTION_2
+ __33-[TMTestDisk constructFileSystem]_block_invoke.78
+ __44-[TMDiskImage _deviceNamesForDiskImagePath:]_block_invoke.113
+ __OBJC_$_INSTANCE_METHODS_TMAsyncDelegate
+ __OBJC_$_INSTANCE_VARIABLES_TMAsyncDelegate
+ __OBJC_$_PROP_LIST_TMAsyncDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_DMAsyncDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_DMAsyncDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_DMAsyncDelegate
+ __OBJC_CLASS_PROTOCOLS_$_TMAsyncDelegate
+ __OBJC_CLASS_RO_$_TMAsyncDelegate
+ __OBJC_LABEL_PROTOCOL_$_DMAsyncDelegate
+ __OBJC_METACLASS_RO_$_TMAsyncDelegate
+ __OBJC_PROTOCOL_$_DMAsyncDelegate
+ __ZNSt12length_errorC1B9nqe210106EPKc
+ __ZNSt3__119__allocate_at_leastB9nqe210106INS_9allocatorI14NodeCacheEntryEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS6_m
+ __ZNSt3__120__throw_length_errorB9nqe210106EPKc
+ __ZNSt3__16vectorI14NodeCacheEntryNS_9allocatorIS1_EEE11__vallocateB9nqe210106Em
+ __ZNSt3__16vectorI14NodeCacheEntryNS_9allocatorIS1_EEE16__init_with_sizeB9nqe210106IPS1_S6_EEvT_T0_m
+ __ZNSt3__16vectorI14NodeCacheEntryNS_9allocatorIS1_EEE18__assign_with_sizeB9nqe210106IPKS1_S7_EEvT_T0_l
+ __ZNSt3__16vectorI14NodeCacheEntryNS_9allocatorIS1_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorIcNS_9allocatorIcEEE11__vallocateB9nqe210106Em
+ __ZNSt3__16vectorIcNS_9allocatorIcEEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorIcNS_9allocatorIcEEEC2B9nqe210106Em
+ __ZSt28__throw_bad_array_new_lengthB9nqe210106v
+ ___33-[TMTestDisk constructFileSystem]_block_invoke
+ ___33-[TMTestDisk constructFileSystem]_block_invoke_2
+ ___block_descriptor_48_e8_32r40r_e48_v32?0^{__DADisk=}8"NSError"16"NSDictionary"24l
+ ___block_descriptor_48_e8_32s40r_e36_v24?0^{__DADisk=}8"NSDictionary"16l
+ ___block_descriptor_80_e8_32s40s48r56r64r72r_e19_v16?0"DMManager"8l
+ ___copy_helper_block_e8_32s40s48r56r64r72r
+ ___destroy_helper_block_e8_32s40s48r56r64r72r
+ __block_literal_global.126
+ _objc_msgSend$_setHostUUID:modelID:
+ _objc_msgSend$createBlankWithParams:error:
+ _objc_msgSend$errorBlock
+ _objc_msgSend$finishBlock
+ _objc_msgSend$imagePath
+ _objc_msgSend$imageType
+ _objc_msgSend$initWithBool:
+ _objc_msgSend$initWithDomain:code:userInfo:
+ _objc_msgSend$initWithLongLong:
+ _objc_msgSend$initWithURL:numBlocks:error:
+ _objc_msgSend$messageBlock
+ _objc_msgSend$progressBlock
+ _objc_msgSend$setErrorBlock:
+ _objc_msgSend$setExportedInterface:
+ _objc_msgSend$setExportedObject:
+ _objc_msgSend$setFinishBlock:
+ _objc_msgSend$setInterruptionHandler:
+ _objc_msgSend$setInvalidationHandler:
+ _objc_msgSend$startBlock
+ _objc_msgSend$tm_fsync:
- -[TMImageDisk _mountFileSystemAction]
- -[TMTestDisk _mountFileSystemAction]
- -[TMTestDisk constructAPFSContainer]
- _OBJC_CLASS_$_NSTask
- __44-[TMDiskImage _deviceNamesForDiskImagePath:]_block_invoke.110
- __ZNSt12length_errorC1B8ne200100EPKc
- __ZNSt3__119__allocate_at_leastB8ne200100INS_9allocatorI14NodeCacheEntryEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS6_m
- __ZNSt3__120__throw_length_errorB8ne200100EPKc
- __ZNSt3__16vectorI14NodeCacheEntryNS_9allocatorIS1_EEE11__vallocateB8ne200100Em
- __ZNSt3__16vectorI14NodeCacheEntryNS_9allocatorIS1_EEE16__init_with_sizeB8ne200100IPS1_S6_EEvT_T0_m
- __ZNSt3__16vectorI14NodeCacheEntryNS_9allocatorIS1_EEE18__assign_with_sizeB8ne200100IPKS1_S7_EEvT_T0_l
- __ZNSt3__16vectorI14NodeCacheEntryNS_9allocatorIS1_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorIcNS_9allocatorIcEEE11__vallocateB8ne200100Em
- __ZNSt3__16vectorIcNS_9allocatorIcEEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorIcNS_9allocatorIcEEEC2B8ne200100Em
- __ZSt28__throw_bad_array_new_lengthB8ne200100v
- __block_literal_global.123
- _malloc
- _objc_msgSend$__stdoutp
- _objc_msgSend$_mountFileSystemAction
- _objc_msgSend$constructAPFSContainer
- _objc_msgSend$launchedTaskWithLaunchPath:arguments:
- _objc_msgSend$runTask:
- _objc_msgSend$setArguments:
- _objc_msgSend$setLaunchPath:
- _objc_retainAutoreleaseReturnValue

```

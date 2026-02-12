## TimeMachine

> `/System/Library/PrivateFrameworks/TimeMachine.framework/Versions/A/TimeMachine`

```diff

-2514.2.0.0.0
-  __TEXT.__text: 0xb90e8
-  __TEXT.__auth_stubs: 0x26f0
-  __TEXT.__objc_methlist: 0x5820
-  __TEXT.__const: 0x3436
-  __TEXT.__cstring: 0xba4c
-  __TEXT.__gcc_except_tab: 0x1ea0
-  __TEXT.__dlopen_cstrs: 0xb0
+2517.1.0.0.0
+  __TEXT.__text: 0xbce80
+  __TEXT.__auth_stubs: 0x2750
+  __TEXT.__objc_methlist: 0x57e0
+  __TEXT.__const: 0x3640
+  __TEXT.__gcc_except_tab: 0x1fc4
+  __TEXT.__cstring: 0xc543
   __TEXT.__ustring: 0x4
   __TEXT.__oslogstring: 0xb
-  __TEXT.__swift5_typeref: 0x133e
-  __TEXT.__swift5_reflstr: 0xf5a
+  __TEXT.__dlopen_cstrs: 0xb0
+  __TEXT.__swift5_typeref: 0x133d
+  __TEXT.__swift5_capture: 0x644
+  __TEXT.__swift5_reflstr: 0xf47
   __TEXT.__swift5_assocty: 0x420
   __TEXT.__constg_swiftt: 0x1a58
   __TEXT.__swift5_fieldmd: 0x12c0
+  __TEXT.__swift5_builtin: 0x17c
+  __TEXT.__swift5_mpenum: 0xd8
   __TEXT.__swift5_proto: 0xfc
   __TEXT.__swift5_types: 0x17c
   __TEXT.__swift_as_entry: 0x140
   __TEXT.__swift_as_ret: 0x148
-  __TEXT.__swift5_capture: 0x644
-  __TEXT.__swift5_builtin: 0x17c
   __TEXT.__swift5_protos: 0x10
-  __TEXT.__swift5_mpenum: 0xd8
-  __TEXT.__unwind_info: 0x2f88
-  __TEXT.__eh_frame: 0x3508
+  __TEXT.__unwind_info: 0x2fa0
+  __TEXT.__eh_frame: 0x34e0
   __TEXT.__objc_classname: 0x8cd
-  __TEXT.__objc_methname: 0xcc76
-  __TEXT.__objc_methtype: 0x22f4
-  __TEXT.__objc_stubs: 0x97a0
-  __DATA_CONST.__got: 0xaf8
-  __DATA_CONST.__const: 0xa20
+  __TEXT.__objc_methname: 0xcbfe
+  __TEXT.__objc_methtype: 0x22e6
+  __TEXT.__objc_stubs: 0x9740
+  __DATA_CONST.__got: 0xb00
+  __DATA_CONST.__const: 0xa40
   __DATA_CONST.__objc_classlist: 0x290
   __DATA_CONST.__objc_catlist: 0x70
   __DATA_CONST.__objc_protolist: 0xd8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x32b0
+  __DATA_CONST.__objc_selrefs: 0x3290
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x220
   __DATA_CONST.__objc_arraydata: 0x108
-  __AUTH_CONST.__auth_got: 0x1390
+  __AUTH_CONST.__auth_got: 0x13c0
   __AUTH_CONST.__auth_ptr: 0x388
   __AUTH_CONST.__const: 0x5840
-  __AUTH_CONST.__cfstring: 0x8140
-  __AUTH_CONST.__objc_const: 0x8938
+  __AUTH_CONST.__cfstring: 0x8580
+  __AUTH_CONST.__objc_const: 0x8908
   __AUTH_CONST.__objc_intobj: 0x270
   __AUTH_CONST.__objc_arrayobj: 0x90
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0xff8
   __AUTH.__data: 0x1f8
-  __DATA.__objc_ivar: 0x470
-  __DATA.__data: 0x9198
+  __DATA.__objc_ivar: 0x46c
+  __DATA.__data: 0x9218
   __DATA.__bss: 0x3780
   __DATA.__common: 0x18
   __DATA_DIRTY.__objc_data: 0xab0
-  __DATA_DIRTY.__data: 0x2d8
+  __DATA_DIRTY.__data: 0x230
   __DATA_DIRTY.__bss: 0x6f0
   __DATA_DIRTY.__common: 0x8
   - /System/Library/Frameworks/ApplicationServices.framework/Versions/A/ApplicationServices

   - /System/Library/PrivateFrameworks/DiskImages.framework/Versions/A/DiskImages
   - /System/Library/PrivateFrameworks/DiskImages2.framework/Versions/A/DiskImages2
   - /System/Library/PrivateFrameworks/DiskManagement.framework/Versions/A/DiskManagement
+  - /System/Library/PrivateFrameworks/NetAuth.framework/Versions/A/NetAuth
   - /System/Library/PrivateFrameworks/ProtocolBuffer.framework/Versions/A/ProtocolBuffer
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libDiskUnlock.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: BB4FBF88-D727-3D32-9734-2083A2BD4C2A
-  Functions: 3661
-  Symbols:   6039
+  UUID: 1A1135CE-86CE-3920-B426-ED16581F7CEB
+  Functions: 3658
+  Symbols:   6038
   CStrings:  0
 
Symbols:
+ +[TMBackupStorage readAtURL:parent:error:]
+ GCC_except_table33
+ _NACloseSessionSync
+ _NAMountSync
+ _NAOpenSessionSync
+ _NSURLErrorDomain
+ _TMMountNetworkShare
+ __42-[TMSession _finishSessionWithCompletion:]_block_invoke.56
+ __48-[TMBackup deleteFromDiskWithCancelBlock:error:]_block_invoke.59
+ __56-[TMNodeCache _enumerateEntriesInFile:error:enumerator:]_block_invoke.42
+ __56-[TMReadOnlyBackup deleteFromDiskWithCancelBlock:error:]_block_invoke.62
+ __72+[TMSession(Finder) _backupPathRangesInPath:matchUnfinishedBackupPaths:]_block_invoke.68
+ __77+[TMBackup deleteBackupAtURL:bytesDeleted:willUnlinkBlock:cancelBlock:error:]_block_invoke.70
+ __77+[TMBackup deleteBackupAtURL:bytesDeleted:willUnlinkBlock:cancelBlock:error:]_block_invoke.79
+ __79-[TMNodeCache _enumerateEntriesForBackupStartDate:sourceUUID:error:enumerator:]_block_invoke.31
+ __81-[TMSession(Migration) latestVolumeStoreInfoEnumeratorForMachineStoreInfo:error:]_block_invoke.216
+ __OBJC_$_CATEGORY_NSError_$_TMDMErrors
+ __OBJC_$_CLASS_METHODS_NSError(TMDMErrors|TMAdditions|TMStructure|TMDiskArbiterAdditions|TMResult)
+ __OBJC_$_CLASS_METHODS_TMSession(Spotlight|Migration|Finder)
+ __OBJC_$_INSTANCE_METHODS_NSError(TMDMErrors|TMAdditions|TMStructure|TMDiskArbiterAdditions|TMResult)
+ __OBJC_$_INSTANCE_METHODS_TMSession(Spotlight|Migration|Finder)
+ ___42+[TMBackupStorage readAtURL:parent:error:]_block_invoke
+ ___block_descriptor_40_e46_"TMBackupStorage"24?0"TMBackupStorage"8^B16l
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.123
+ __block_literal_global.13
+ __block_literal_global.137
+ __block_literal_global.143
+ __block_literal_global.148
+ __block_literal_global.149
+ __block_literal_global.152
+ __block_literal_global.181
+ __block_literal_global.219
+ __block_literal_global.221
+ __block_literal_global.277
+ __block_literal_global.52
+ __block_literal_global.64
+ __block_literal_global.67
+ __block_literal_global.74
+ _fsync
+ _objc_exception_rethrow
+ _objc_msgSend$user
+ _objc_terminate
+ _type_layout_string So16os_unfair_lock_sV
- +[TMLogging logError:]
- +[TMLogging logInfo:]
- +[TMLogging logInfo:args:]
- -[TMAPFSMachineStore .cxx_destruct]
- -[TMAPFSMachineStore liveVolumeDisk]
- -[TMAPFSMachineStore prepareForReuse:]
- -[TMAPFSMachineStore setLiveVolumeDisk:]
- GCC_except_table64
- OBJC_IVAR_$_TMAPFSMachineStore._liveVolumeDisk
- __42-[TMSession _finishSessionWithCompletion:]_block_invoke.50
- __48-[TMBackup deleteFromDiskWithCancelBlock:error:]_block_invoke.53
- __56-[TMNodeCache _enumerateEntriesInFile:error:enumerator:]_block_invoke.36
- __56-[TMReadOnlyBackup deleteFromDiskWithCancelBlock:error:]_block_invoke.56
- __72+[TMSession(Finder) _backupPathRangesInPath:matchUnfinishedBackupPaths:]_block_invoke.62
- __77+[TMBackup deleteBackupAtURL:bytesDeleted:willUnlinkBlock:cancelBlock:error:]_block_invoke.64
- __77+[TMBackup deleteBackupAtURL:bytesDeleted:willUnlinkBlock:cancelBlock:error:]_block_invoke.73
- __79-[TMNodeCache _enumerateEntriesForBackupStartDate:sourceUUID:error:enumerator:]_block_invoke.25
- __81-[TMSession(Migration) latestVolumeStoreInfoEnumeratorForMachineStoreInfo:error:]_block_invoke.210
- __OBJC_$_CATEGORY_NSError_$_TMAdditions
- __OBJC_$_CLASS_METHODS_NSError(TMAdditions|TMResult|TMDiskArbiterAdditions|TMStructure|TMDMErrors)
- __OBJC_$_CLASS_METHODS_TMSession(Finder|Spotlight|Migration)
- __OBJC_$_INSTANCE_METHODS_NSError(TMAdditions|TMResult|TMDiskArbiterAdditions|TMStructure|TMDMErrors)
- __OBJC_$_INSTANCE_METHODS_TMSession(Finder|Spotlight|Migration)
- __OBJC_$_INSTANCE_VARIABLES_TMAPFSMachineStore
- ___38-[TMAPFSMachineStore prepareForReuse:]_block_invoke
- ___49-[TMAPFSMachineStore buildAtURL:parentURL:error:]_block_invoke
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.120
- __block_literal_global.131
- __block_literal_global.133
- __block_literal_global.142
- __block_literal_global.144
- __block_literal_global.147
- __block_literal_global.175
- __block_literal_global.213
- __block_literal_global.226
- __block_literal_global.270
- __block_literal_global.46
- __block_literal_global.58
- __block_literal_global.68
- _objc_msgSend$liveVolumeDisk
- _objc_msgSend$logError:
- _objc_msgSend$logInfo:
- _objc_msgSend$setLiveVolumeDisk:

```

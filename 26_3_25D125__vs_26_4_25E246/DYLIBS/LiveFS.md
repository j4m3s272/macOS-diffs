## LiveFS

> `/System/Library/PrivateFrameworks/LiveFS.framework/Versions/A/LiveFS`

```diff

-737.80.2.0.0
-  __TEXT.__text: 0x1f500
-  __TEXT.__auth_stubs: 0x620
-  __TEXT.__objc_methlist: 0x1f64
+737.101.2.0.0
+  __TEXT.__text: 0x1d4c4
+  __TEXT.__auth_stubs: 0x540
+  __TEXT.__objc_methlist: 0x1bb4
   __TEXT.__const: 0x130
-  __TEXT.__cstring: 0xf87
-  __TEXT.__oslogstring: 0x1415
-  __TEXT.__gcc_except_tab: 0xd10
-  __TEXT.__unwind_info: 0xa20
-  __TEXT.__objc_classname: 0x31c
-  __TEXT.__objc_methname: 0x4261
-  __TEXT.__objc_methtype: 0x2a22
-  __TEXT.__objc_stubs: 0x27a0
-  __DATA_CONST.__got: 0x180
-  __DATA_CONST.__const: 0xb0
-  __DATA_CONST.__objc_classlist: 0xc8
-  __DATA_CONST.__objc_protolist: 0x88
+  __TEXT.__cstring: 0xddb
+  __TEXT.__oslogstring: 0x13f9
+  __TEXT.__gcc_except_tab: 0xe44
+  __TEXT.__unwind_info: 0x968
+  __TEXT.__objc_classname: 0x2ee
+  __TEXT.__objc_methname: 0x3f88
+  __TEXT.__objc_methtype: 0x2861
+  __TEXT.__objc_stubs: 0x2900
+  __DATA_CONST.__got: 0x1a0
+  __DATA_CONST.__const: 0x70
+  __DATA_CONST.__objc_classlist: 0xb8
+  __DATA_CONST.__objc_protolist: 0x80
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1028
+  __DATA_CONST.__objc_selrefs: 0xf48
   __DATA_CONST.__objc_protorefs: 0x38
-  __DATA_CONST.__objc_superrefs: 0xa8
-  __AUTH_CONST.__auth_got: 0x320
-  __AUTH_CONST.__const: 0xf90
-  __AUTH_CONST.__cfstring: 0x760
-  __AUTH_CONST.__objc_const: 0x2a20
-  __AUTH.__objc_data: 0x690
-  __DATA.__objc_ivar: 0x1fc
-  __DATA.__data: 0x720
-  __DATA_DIRTY.__objc_data: 0x140
-  __DATA_DIRTY.__bss: 0x28
+  __DATA_CONST.__objc_superrefs: 0x78
+  __AUTH_CONST.__auth_got: 0x2b0
+  __AUTH_CONST.__const: 0xf80
+  __AUTH_CONST.__cfstring: 0x720
+  __AUTH_CONST.__objc_const: 0x24c0
+  __AUTH.__objc_data: 0x640
+  __DATA.__objc_ivar: 0x1a4
+  __DATA.__data: 0x6b8
+  __DATA_DIRTY.__objc_data: 0xf0
+  __DATA_DIRTY.__bss: 0x20
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
+  - /System/Library/Frameworks/FSKit.framework/Versions/A/FSKit
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 716178D1-7D7E-3D4F-8D11-4013AE49C259
-  Functions: 814
-  Symbols:   1868
+  UUID: 671BF289-4F33-3997-9623-597D6127A356
+  Functions: 735
+  Symbols:   1741
   CStrings:  0
 
Symbols:
+ +[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]
+ +[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:].cold.1
+ +[FSKitDiskArbHelper DAMountUserFSVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]
+ +[FSKitDiskArbHelper DAMountUserFSVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:].cold.1
+ +[FSKitDiskArbHelper DAMountUserFSVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:].cold.2
+ +[FSKitDiskArbHelper DAMountUserFSVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:].cold.3
+ +[FSKitDiskArbHelper DAMountUserFSVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:].cold.4
+ +[FSKitDiskArbHelper DAMountUserFSVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:].cold.5
+ +[FSKitDiskArbHelper DAMountUserFSVolume:deviceName:mountPoint:volumeName:mountOptions:]
+ +[FSKitDiskArbHelper getFileProviderID]
+ +[FSKitDiskArbHelper waitForPreviousTasksToComplete:client:]
+ +[stolenUSBLocalStorageClient newManager]
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:]
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.1
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.10
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.11
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.12
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.13
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.14
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.15
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.16
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.17
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.18
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.2
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.3
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.4
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.5
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.6
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.7
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.8
+ -[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:].cold.9
+ -[LiveFSAppleDouble reclaimAndRemoveFromCache]
+ -[LiveFSAppleDoubleManager AppleDoubleForPurpose:withBaseFile:named:inDirectory:].cold.1
+ -[LiveFSAppleDoubleManager AppleDoubleForPurpose:withBaseFile:named:inDirectory:].cold.2
+ -[LiveFSAppleDoubleManager addToCache:forKey:]
+ -[LiveFSAppleDoubleManager appleDoubleCacheLRUOrder]
+ -[LiveFSAppleDoubleManager appleDoubleCache]
+ -[LiveFSAppleDoubleManager cacheKeyForBaseFile:named:inDirectory:]
+ -[LiveFSAppleDoubleManager clearCache]
+ -[LiveFSAppleDoubleManager clearCache].cold.1
+ -[LiveFSAppleDoubleManager evictLRUIfNeeded]
+ -[LiveFSAppleDoubleManager getAppleDoubleFromCacheWithBaseFile:named:inDirectory:]
+ -[LiveFSAppleDoubleManager getFromCache:]
+ -[LiveFSAppleDoubleManager maxCacheSize]
+ -[LiveFSAppleDoubleManager removeFromCache:]
+ -[LiveFSAppleDoubleManager setAppleDoubleCache:]
+ -[LiveFSAppleDoubleManager setAppleDoubleCacheLRUOrder:]
+ -[LiveFSAppleDoubleManager setMaxCacheSize:]
+ -[LiveFSAppleDoubleManager updateLRUOrder:]
+ -[LiveFSClient setConnection:]
+ -[LiveFSMountClient setConnection:]
+ -[LiveFSServiceConnection connectedToFSKitd]
+ -[LiveFSServiceConnection setConnectedToFSKitd:]
+ -[stolenUSBLocalStorageClient loadVolumes:ofType:withError:]
+ -[stolenUSBLocalStorageClient loadVolumes:ofType:withError:].cold.1
+ GCC_except_table106
+ GCC_except_table109
+ GCC_except_table116
+ GCC_except_table127
+ GCC_except_table128
+ GCC_except_table140
+ GCC_except_table143
+ GCC_except_table146
+ GCC_except_table151
+ GCC_except_table193
+ GCC_except_table44
+ GCC_except_table53
+ GCC_except_table59
+ GCC_except_table66
+ GCC_except_table69
+ GCC_except_table76
+ GCC_except_table83
+ GCC_except_table86
+ OBJC_IVAR_$_LiveFSAppleDouble._emptyResourceFork
+ OBJC_IVAR_$_LiveFSAppleDoubleManager._appleDoubleCache
+ OBJC_IVAR_$_LiveFSAppleDoubleManager._appleDoubleCacheLRUOrder
+ OBJC_IVAR_$_LiveFSAppleDoubleManager._maxCacheSize
+ OBJC_IVAR_$_LiveFSServiceConnection._connectedToFSKitd
+ _FSTaskParameterConstantOptionReadOnly
+ _NSLog
+ _OBJC_CLASS_$_FSAuditToken
+ _OBJC_CLASS_$_FSBlockDeviceResource
+ _OBJC_CLASS_$_FSClient
+ _OBJC_CLASS_$_FSKitConstants
+ _OBJC_CLASS_$_FSKitDiskArbHelper
+ _OBJC_CLASS_$_FSModuleExtension
+ _OBJC_CLASS_$_FSPathURLResource
+ _OBJC_CLASS_$_FSServiceUserClient
+ _OBJC_CLASS_$_FSTaskOption
+ _OBJC_CLASS_$_FSTaskOptionsBundle
+ _OBJC_CLASS_$_FSUserClient
+ _OBJC_CLASS_$_NSCharacterSet
+ _OBJC_CLASS_$_stolenUSBLocalStorageClient
+ _OBJC_METACLASS_$_FSKitDiskArbHelper
+ _OBJC_METACLASS_$_FSServiceUserClient
+ _OBJC_METACLASS_$_FSUserClient
+ _OBJC_METACLASS_$_stolenUSBLocalStorageClient
+ _OUTLINED_FUNCTION_18
+ _OUTLINED_FUNCTION_19
+ _OUTLINED_FUNCTION_20
+ _OUTLINED_FUNCTION_21
+ __28-[LiveFSMountClient mounts:]_block_invoke.69
+ __29-[LiveFSAppleDouble openFile]_block_invoke.127
+ __29-[LiveFSAppleDouble openFile]_block_invoke_2.128
+ __31-[LiveFSAppleDouble createFile]_block_invoke.115
+ __31-[LiveFSAppleDouble createFile]_block_invoke_2.117
+ __33-[LiveFSAppleDouble loadADHeader]_block_invoke.140
+ __33-[LiveFSAppleDouble loadADHeader]_block_invoke.146
+ __33-[LiveFSAppleDouble loadADHeader]_block_invoke.153
+ __33-[LiveFSAppleDouble loadADHeader]_block_invoke_2.141
+ __33-[LiveFSAppleDouble loadADHeader]_block_invoke_2.147
+ __33-[LiveFSAppleDouble loadADHeader]_block_invoke_2.154
+ __39-[LiveFSMountClient unmountVolume:how:]_block_invoke.79
+ __39-[LiveFSMountClient unmountVolume:how:]_block_invoke.79.cold.1
+ __43-[LiveFSMountClient unmountVolumeByID:how:]_block_invoke.81
+ __43-[LiveFSMountClient unmountVolumeByID:how:]_block_invoke.81.cold.1
+ __48-[LiveFSAppleDouble setValue:forXattrNamed:how:]_block_invoke.169
+ __48-[LiveFSAppleDouble setValue:forXattrNamed:how:]_block_invoke.171
+ __48-[LiveFSAppleDouble setValue:forXattrNamed:how:]_block_invoke.173
+ __48-[LiveFSAppleDouble setValue:forXattrNamed:how:]_block_invoke.177
+ __48-[LiveFSAppleDouble setValue:forXattrNamed:how:]_block_invoke_2.170
+ __48-[LiveFSAppleDouble setValue:forXattrNamed:how:]_block_invoke_2.172
+ __48-[LiveFSAppleDouble setValue:forXattrNamed:how:]_block_invoke_2.174
+ __48-[LiveFSAppleDouble setValue:forXattrNamed:how:]_block_invoke_2.178
+ __57-[LiveFSAppleDouble shiftDataDownAtOffset:lengh:howMuch:]_block_invoke.193
+ __57-[LiveFSAppleDouble shiftDataDownAtOffset:lengh:howMuch:]_block_invoke_2.194
+ __57-[LiveFSAppleDoubleManager enumerateDirectory:intoArray:]_block_invoke.9
+ __57-[LiveFSAppleDoubleManager enumerateDirectory:intoArray:]_block_invoke.9.cold.1
+ __57-[LiveFSAppleDoubleManager enumerateDirectory:intoArray:]_block_invoke.9.cold.2
+ __57-[LiveFSAppleDoubleManager enumerateDirectory:intoArray:]_block_invoke.9.cold.3
+ __57-[LiveFSAppleDoubleManager enumerateDirectory:intoArray:]_block_invoke.9.cold.4
+ __57-[LiveFSAppleDoubleManager enumerateDirectory:intoArray:]_block_invoke.9.cold.5
+ __58-[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:]_block_invoke.179
+ __58-[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:]_block_invoke.181
+ __58-[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:]_block_invoke_2.180
+ __58-[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:]_block_invoke_2.182
+ __60+[FSKitDiskArbHelper waitForPreviousTasksToComplete:client:]_block_invoke.143
+ __60+[FSKitDiskArbHelper waitForPreviousTasksToComplete:client:]_block_invoke.146
+ __60+[FSKitDiskArbHelper waitForPreviousTasksToComplete:client:]_block_invoke_2.144
+ __60+[FSKitDiskArbHelper waitForPreviousTasksToComplete:client:]_block_invoke_2.150
+ __60-[LiveFSAppleDoubleManager scrubDirectoryNamed:inDirectory:]_block_invoke.12
+ __60-[LiveFSAppleDoubleManager scrubDirectoryNamed:inDirectory:]_block_invoke.15
+ __60-[LiveFSAppleDoubleManager scrubDirectoryNamed:inDirectory:]_block_invoke.21
+ __60-[LiveFSAppleDoubleManager scrubDirectoryNamed:inDirectory:]_block_invoke.21.cold.1
+ __60-[LiveFSAppleDoubleManager scrubDirectoryNamed:inDirectory:]_block_invoke.22
+ __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.161
+ __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.161.cold.1
+ __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.161.cold.2
+ __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.161.cold.3
+ __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.166
+ __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.166.cold.1
+ __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.166.cold.2
+ __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.167
+ __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.167.cold.1
+ __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.167.cold.2
+ __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.169
+ __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.169.cold.1
+ __98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke.cold.1
+ __OBJC_$_CLASS_METHODS_FSKitDiskArbHelper
+ __OBJC_$_CLASS_METHODS_stolenUSBLocalStorageClient
+ __OBJC_$_INSTANCE_METHODS_stolenUSBLocalStorageClient
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_FSMounter
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_LiveFSConnectionCoordination
+ __OBJC_$_PROTOCOL_METHOD_TYPES_FSMounter
+ __OBJC_$_PROTOCOL_REFS_LiveFSMounter
+ __OBJC_CLASS_RO_$_FSKitDiskArbHelper
+ __OBJC_CLASS_RO_$_stolenUSBLocalStorageClient
+ __OBJC_LABEL_PROTOCOL_$_FSMounter
+ __OBJC_METACLASS_RO_$_FSKitDiskArbHelper
+ __OBJC_METACLASS_RO_$_stolenUSBLocalStorageClient
+ __OBJC_PROTOCOL_$_FSMounter
+ ___58-[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:]_block_invoke
+ ___58-[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:]_block_invoke_2
+ ___58-[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:]_block_invoke_3
+ ___58-[LiveFSAppleDouble _removeXattrNamed:allowADFileRemoval:]_block_invoke_4
+ ___60+[FSKitDiskArbHelper waitForPreviousTasksToComplete:client:]_block_invoke
+ ___60+[FSKitDiskArbHelper waitForPreviousTasksToComplete:client:]_block_invoke_2
+ ___60-[stolenUSBLocalStorageClient loadVolumes:ofType:withError:]_block_invoke
+ ___60-[stolenUSBLocalStorageClient loadVolumes:ofType:withError:]_block_invoke_2
+ ___98+[FSKitDiskArbHelper DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:]_block_invoke
+ ___block_descriptor_148_e8_32s40s48s56s64s72s80s88s96r104r_e36_v32?0"FSVolumeDescription"8Q16^B24l
+ ___block_descriptor_40_e8_32r_e33_v36?0i8Q12"NSData"20"NSData"28l
+ ___block_descriptor_40_e8_32s_e17_v16?0"NSError"8l
+ ___block_descriptor_48_e8_32bs40r_e33_v36?0i8Q12"NSData"20"NSData"28l
+ ___block_descriptor_48_e8_32r40r_e29_v24?0"NSError"8"NSArray"16l
+ ___block_descriptor_48_e8_32s40r_e109_v108?0i8"NSData"12Q20"NSData"28Q36Q44"NSString"52B60"NSData"64Q72"NSString"80B88"NSData"92"NSData"100l
+ ___block_descriptor_48_e8_32s40r_e29_v24?0"NSArray"8"NSError"16l
+ ___block_descriptor_48_e8_32s40r_e30_v28?0i8"NSData"12"NSData"20l
+ ___block_descriptor_48_e8_32s40r_e33_v36?0i8Q12"NSData"20"NSData"28l
+ ___block_descriptor_48_e8_32s40r_e34_v32?0"FSTaskDescription"8Q16^B24l
+ ___block_descriptor_48_e8_32s40s_e17_v16?0"NSError"8l
+ ___block_descriptor_52_e8_32s40r_e33_v36?0i8Q12"NSData"20"NSData"28l
+ ___block_descriptor_56_e8_32s40r48r_e29_v24?0"NSArray"8"NSError"16l
+ ___block_descriptor_56_e8_32s40r48r_e30_v28?0i8"NSData"12"NSData"20l
+ ___block_descriptor_56_e8_32s40r48r_e33_v36?0i8Q12"NSData"20"NSData"28l
+ ___block_descriptor_56_e8_32s40r_e33_v36?0i8Q12"NSData"20"NSData"28l
+ ___block_descriptor_56_e8_32s40s48r_e17_v16?0"NSError"8l
+ ___block_descriptor_56_e8_32s40s48r_e30_v28?0i8"NSData"12"NSData"20l
+ ___block_descriptor_64_e8_32s40s48r56r_e30_v28?0i8"NSData"12"NSData"20l
+ ___block_descriptor_64_e8_32s40s48r56r_e39_v24?0"FSTaskDescription"8"NSError"16l
+ ___block_descriptor_88_e8_32s40s48s56s64s72bs_e109_v108?0i8"NSData"12Q20"NSData"28Q36Q44"NSString"52B60"NSData"64Q72"NSString"80B88"NSData"92"NSData"100l
+ ___copy_helper_block_e8_32s40s48s56s64s72s80s88s96r104r
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80s88s96r104r
+ _fs_errorForPOSIXError
+ _fskit_std_log
+ _objc_autoreleasePoolPop
+ _objc_autoreleasePoolPush
+ _objc_msgSend$AppleDoubleForPurpose:withBaseFile:named:inDirectory:
+ _objc_msgSend$DAMountFSKitVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:
+ _objc_msgSend$DAMountUserFSVolume:deviceName:mountPoint:volumeName:auditToken:mountOptions:
+ _objc_msgSend$_removeXattrNamed:allowADFileRemoval:
+ _objc_msgSend$activateVolume:shortName:options:auditToken:replyHandler:
+ _objc_msgSend$addDisk:fileSystemType:reply:
+ _objc_msgSend$addOption:
+ _objc_msgSend$addToCache:forKey:
+ _objc_msgSend$audit_token
+ _objc_msgSend$cacheKeyForBaseFile:named:inDirectory:
+ _objc_msgSend$characterSetWithCharactersInString:
+ _objc_msgSend$clearCache
+ _objc_msgSend$containsString:
+ _objc_msgSend$currentTasksSync:
+ _objc_msgSend$deactivateVolume:shortName:numericOptions:auditToken:replyHandler:
+ _objc_msgSend$description
+ _objc_msgSend$evictLRUIfNeeded
+ _objc_msgSend$fileURLWithPath:
+ _objc_msgSend$firstObject
+ _objc_msgSend$forgetVolume:withFlags:
+ _objc_msgSend$fskitdIsClient:
+ _objc_msgSend$fskitdLiveFSMachServiceName
+ _objc_msgSend$getFileProviderID
+ _objc_msgSend$getFromCache:
+ _objc_msgSend$getResourceID
+ _objc_msgSend$hasSuffix:
+ _objc_msgSend$invalidateFileNodesForConnection:terminateVolume:
+ _objc_msgSend$isEqual:
+ _objc_msgSend$loadResource:shortName:options:auditToken:replyHandler:
+ _objc_msgSend$loadVolumes:ofType:withError:
+ _objc_msgSend$maxCacheSize
+ _objc_msgSend$mountVolume:fileSystem:displayName:provider:domainError:on:how:options:auditToken:
+ _objc_msgSend$newClientForProvider:
+ _objc_msgSend$newConnectionForService:
+ _objc_msgSend$newManager
+ _objc_msgSend$option:value:
+ _objc_msgSend$orderedSet
+ _objc_msgSend$proxyResourceForBSDName:isWritable:
+ _objc_msgSend$purpose
+ _objc_msgSend$rangeOfCharacterFromSet:
+ _objc_msgSend$reclaimAndRemoveFromCache
+ _objc_msgSend$reclaimFile
+ _objc_msgSend$removeFromCache:
+ _objc_msgSend$secureResourceWithURL:readonly:
+ _objc_msgSend$setMaxCacheSize:
+ _objc_msgSend$setTaskUpdateHandler:replyHandler:
+ _objc_msgSend$sharedInstance
+ _objc_msgSend$string
+ _objc_msgSend$substringToIndex:
+ _objc_msgSend$taskID
+ _objc_msgSend$taskResource
+ _objc_msgSend$taskState
+ _objc_msgSend$token
+ _objc_msgSend$unloadResource:shortName:options:auditToken:replyHandler:
+ _objc_msgSend$updateLRUOrder:
+ _objc_msgSend$volumeID
+ _objc_msgSend$volumeName
+ _objc_msgSend$waitForPreviousTasksToComplete:client:
- +[LiveFSMachPort newByCopyingPort:]
- +[LiveFSMachPort supportsSecureCoding]
- +[LiveFSMemoryMap newWithPort:address:andSize:]
- +[LiveFSPathHelper helperWithMount:andPath:]
- +[LiveFSSharedMutableBuffer bufferWithCapacity:]
- +[LiveFSSharedMutableBuffer bufferWithLength:]
- +[LiveFSSharedMutableBuffer dataWithCapacity:]
- +[LiveFSSharedMutableBuffer dataWithLength:]
- +[LiveFSSharedMutableBuffer newByCopyingPort:]
- +[LiveFSSharedMutableBuffer supportsSecureCoding]
- +[LiveFSUserClient defaultClient]
- -[LiveFSAppleDouble removeXattrNamed:].cold.1
- -[LiveFSAppleDouble removeXattrNamed:].cold.10
- -[LiveFSAppleDouble removeXattrNamed:].cold.11
- -[LiveFSAppleDouble removeXattrNamed:].cold.12
- -[LiveFSAppleDouble removeXattrNamed:].cold.13
- -[LiveFSAppleDouble removeXattrNamed:].cold.14
- -[LiveFSAppleDouble removeXattrNamed:].cold.15
- -[LiveFSAppleDouble removeXattrNamed:].cold.16
- -[LiveFSAppleDouble removeXattrNamed:].cold.17
- -[LiveFSAppleDouble removeXattrNamed:].cold.18
- -[LiveFSAppleDouble removeXattrNamed:].cold.2
- -[LiveFSAppleDouble removeXattrNamed:].cold.3
- -[LiveFSAppleDouble removeXattrNamed:].cold.4
- -[LiveFSAppleDouble removeXattrNamed:].cold.5
- -[LiveFSAppleDouble removeXattrNamed:].cold.6
- -[LiveFSAppleDouble removeXattrNamed:].cold.7
- -[LiveFSAppleDouble removeXattrNamed:].cold.8
- -[LiveFSAppleDouble removeXattrNamed:].cold.9
- -[LiveFSMachPort classForCoder]
- -[LiveFSMachPort dealloc]
- -[LiveFSMachPort dealloc].cold.1
- -[LiveFSMachPort encodeWithCoder:]
- -[LiveFSMachPort initWithCoder:]
- -[LiveFSMachPort initWithCoder:].cold.1
- -[LiveFSMachPort initWithPort:]
- -[LiveFSMachPort init]
- -[LiveFSMachPort machPort]
- -[LiveFSMemoryMap address]
- -[LiveFSMemoryMap dealloc]
- -[LiveFSMemoryMap dealloc].cold.1
- -[LiveFSMemoryMap initWithPort:address:andSize:]
- -[LiveFSMemoryMap port]
- -[LiveFSMemoryMap setPort:]
- -[LiveFSMemoryMap size]
- -[LiveFSPathHelper .cxx_destruct]
- -[LiveFSPathHelper attributes]
- -[LiveFSPathHelper currentFileHandle]
- -[LiveFSPathHelper dealloc]
- -[LiveFSPathHelper error]
- -[LiveFSPathHelper fileHandle]
- -[LiveFSPathHelper finalizeWithErrno:]
- -[LiveFSPathHelper finalizeWithError:]
- -[LiveFSPathHelper initWithMount:andPath:]
- -[LiveFSPathHelper lookupNextComponent]
- -[LiveFSPathHelper lookupWithCompletionHandler:]
- -[LiveFSPathHelper peekFileHandle]
- -[LiveFSPathHelper popFileHandle]
- -[LiveFSPathHelper processLookupReplyWithResult:item:andAttributes:]
- -[LiveFSPathHelper processReadLinkReplyForLink:withResult:linkString:andAttributes:]
- -[LiveFSPathHelper pushFileHandle:attributes:]
- -[LiveFSPathHelper reclaimItem:withContinuation:]
- -[LiveFSPathHelper resolveSymlink:]
- -[LiveFSPathHelper resolveTrailingSymlink]
- -[LiveFSPathHelper setResolveTrailingSymlink:]
- -[LiveFSServiceUserClient clearMetaBlocks:ranges:rangesCount:wait:]
- -[LiveFSServiceUserClient clearMetaBlocks:ranges:rangesCount:wait:].cold.1
- -[LiveFSServiceUserClient clearMetaBlocks:ranges:rangesCount:wait:].cold.2
- -[LiveFSServiceUserClient closeFileDescriptorForKernel:]
- -[LiveFSServiceUserClient createVolumePort]
- -[LiveFSServiceUserClient flushMeta:wait:]
- -[LiveFSServiceUserClient flushMeta:wait:].cold.1
- -[LiveFSServiceUserClient flushMeta:wait:].cold.2
- -[LiveFSServiceUserClient getVolumePort]
- -[LiveFSServiceUserClient init]
- -[LiveFSServiceUserClient openFileDescriptorForKernel:flags:]
- -[LiveFSServiceUserClient purgeMetaBlocks:ranges:rangesCount:]
- -[LiveFSServiceUserClient purgeMetaBlocks:ranges:rangesCount:].cold.1
- -[LiveFSServiceUserClient purgeMetaBlocks:ranges:rangesCount:].cold.2
- -[LiveFSServiceUserClient readMeta:buffer:offset:length:]
- -[LiveFSServiceUserClient readMeta:buffer:offset:length:].cold.1
- -[LiveFSServiceUserClient readMeta:buffer:offset:length:].cold.2
- -[LiveFSServiceUserClient readMetaWithRA:buffer:offset:length:raList:raListCount:]
- -[LiveFSServiceUserClient readMetaWithRA:buffer:offset:length:raList:raListCount:].cold.1
- -[LiveFSServiceUserClient readMetaWithRA:buffer:offset:length:raList:raListCount:].cold.2
- -[LiveFSServiceUserClient writeMeta:buffer:offset:length:]
- -[LiveFSServiceUserClient writeMeta:buffer:offset:length:].cold.1
- -[LiveFSServiceUserClient writeMeta:buffer:offset:length:].cold.2
- -[LiveFSServiceUserClient writeMetaDelayed:buffer:offset:length:]
- -[LiveFSServiceUserClient writeMetaDelayed:buffer:offset:length:].cold.1
- -[LiveFSServiceUserClient writeMetaDelayed:buffer:offset:length:].cold.2
- -[LiveFSServiceUserClient writeMetaSubBlock:offset:length:subBlockBuffer:subBlockOffset:subBlockLength:]
- -[LiveFSServiceUserClient writeMetaSubBlock:offset:length:subBlockBuffer:subBlockOffset:subBlockLength:].cold.1
- -[LiveFSServiceUserClient writeMetaSubBlock:offset:length:subBlockBuffer:subBlockOffset:subBlockLength:].cold.2
- -[LiveFSServiceUserClient writeMetaSubBlock:offset:length:subBlockBuffer:subBlockOffset:subBlockLength:].cold.3
- -[LiveFSSharedMutableBuffer .cxx_destruct]
- -[LiveFSSharedMutableBuffer bytes]
- -[LiveFSSharedMutableBuffer capacity]
- -[LiveFSSharedMutableBuffer classForCoder]
- -[LiveFSSharedMutableBuffer createDispatchData]
- -[LiveFSSharedMutableBuffer createMappingAt:options:startingAtOffset:forLength:completionHandler:]
- -[LiveFSSharedMutableBuffer createMappingForVMAAt:options:startingAtOffset:forLength:completionHandler:]
- -[LiveFSSharedMutableBuffer dealloc]
- -[LiveFSSharedMutableBuffer dealloc].cold.1
- -[LiveFSSharedMutableBuffer detachBytes]
- -[LiveFSSharedMutableBuffer detachBytes].cold.1
- -[LiveFSSharedMutableBuffer encodeWithCoder:]
- -[LiveFSSharedMutableBuffer ensureMappedIOMD]
- -[LiveFSSharedMutableBuffer ensureMappedMB:]
- -[LiveFSSharedMutableBuffer ensureMappedMB:].cold.1
- -[LiveFSSharedMutableBuffer ensureMapped]
- -[LiveFSSharedMutableBuffer initWithCapacity:]
- -[LiveFSSharedMutableBuffer initWithCapacity:andLength:]
- -[LiveFSSharedMutableBuffer initWithCapacity:andLength:].cold.1
- -[LiveFSSharedMutableBuffer initWithCapacity:andLength:].cold.2
- -[LiveFSSharedMutableBuffer initWithCapacity:andLength:].cold.3
- -[LiveFSSharedMutableBuffer initWithCoder:]
- -[LiveFSSharedMutableBuffer initWithCoder:].cold.1
- -[LiveFSSharedMutableBuffer initWithCoder:].cold.2
- -[LiveFSSharedMutableBuffer initWithLength:]
- -[LiveFSSharedMutableBuffer initWithMachPort:capacity:length:wrapsIOWMD:]
- -[LiveFSSharedMutableBuffer isIOWMD]
- -[LiveFSSharedMutableBuffer length]
- -[LiveFSSharedMutableBuffer memMap]
- -[LiveFSSharedMutableBuffer mp]
- -[LiveFSSharedMutableBuffer mutableBytes]
- -[LiveFSSharedMutableBuffer setCapacity:]
- -[LiveFSSharedMutableBuffer setIsIOWMD:]
- -[LiveFSSharedMutableBuffer setLength:]
- -[LiveFSSharedMutableBuffer setMemMap:]
- -[LiveFSSharedMutableBuffer setMp:]
- -[LiveFSSharedMutableBuffer setVma:]
- -[LiveFSSharedMutableBuffer vma]
- -[LiveFSUserClient callStructMethod:inStruct:inSize:outStruct:outStructSize:]
- -[LiveFSUserClient checkUserClientPort]
- -[LiveFSUserClient configureUserClient:pid:pidversion:supportBlockResource:]
- -[LiveFSUserClient configureUserClient:pid:pidversion:supportBlockResource:].cold.1
- -[LiveFSUserClient dealloc]
- -[LiveFSUserClient getConnPort]
- -[LiveFSUserClient getUserClientPortForService:]
- -[LiveFSUserClient getUserClientPort]
- -[LiveFSUserClient init]
- -[LiveFSUserClient setMainMachPort:forDomain:]
- GCC_except_table101
- GCC_except_table113
- GCC_except_table114
- GCC_except_table123
- GCC_except_table126
- GCC_except_table129
- GCC_except_table132
- GCC_except_table176
- GCC_except_table23
- GCC_except_table28
- GCC_except_table47
- GCC_except_table51
- GCC_except_table54
- GCC_except_table68
- GCC_except_table71
- GCC_except_table78
- GCC_except_table96
- OBJC_IVAR_$_LiveFSMachPort._machPort
- OBJC_IVAR_$_LiveFSMemoryMap._address
- OBJC_IVAR_$_LiveFSMemoryMap._port
- OBJC_IVAR_$_LiveFSMemoryMap._size
- OBJC_IVAR_$_LiveFSPathHelper._attributes
- OBJC_IVAR_$_LiveFSPathHelper._error
- OBJC_IVAR_$_LiveFSPathHelper.attributeStack
- OBJC_IVAR_$_LiveFSPathHelper.completionHandler
- OBJC_IVAR_$_LiveFSPathHelper.currentPathComponent
- OBJC_IVAR_$_LiveFSPathHelper.fileHandleStack
- OBJC_IVAR_$_LiveFSPathHelper.fileHandleStackCount
- OBJC_IVAR_$_LiveFSPathHelper.lookupCompleted
- OBJC_IVAR_$_LiveFSPathHelper.lookupInProgress
- OBJC_IVAR_$_LiveFSPathHelper.numberOfSymlinks
- OBJC_IVAR_$_LiveFSPathHelper.ourMount
- OBJC_IVAR_$_LiveFSPathHelper.ourQueue
- OBJC_IVAR_$_LiveFSPathHelper.pathComponents
- OBJC_IVAR_$_LiveFSPathHelper.resolveTrailingSymlink
- OBJC_IVAR_$_LiveFSPathHelper.rootFileHandle
- OBJC_IVAR_$_LiveFSServiceUserClient.volumePort
- OBJC_IVAR_$_LiveFSSharedMutableBuffer._capacity
- OBJC_IVAR_$_LiveFSSharedMutableBuffer._isIOWMD
- OBJC_IVAR_$_LiveFSSharedMutableBuffer._length
- OBJC_IVAR_$_LiveFSSharedMutableBuffer._memMap
- OBJC_IVAR_$_LiveFSSharedMutableBuffer._mp
- OBJC_IVAR_$_LiveFSSharedMutableBuffer._vma
- OBJC_IVAR_$_LiveFSUserClient.ourPort
- _IOConnectCallStructMethod
- _IOConnectSetNotificationPort
- _IOServiceClose
- _IOServiceGetMatchingService
- _IOServiceMatching
- _IOServiceOpen
- _NSInvalidArgumentException
- _OBJC_CLASS_$_LiveFSMachPort
- _OBJC_CLASS_$_LiveFSMemoryMap
- _OBJC_CLASS_$_LiveFSPathHelper
- _OBJC_CLASS_$_LiveFSSharedMutableBuffer
- _OBJC_CLASS_$_NSXPCCoder
- _OBJC_METACLASS_$_LiveFSMachPort
- _OBJC_METACLASS_$_LiveFSMemoryMap
- _OBJC_METACLASS_$_LiveFSPathHelper
- _OBJC_METACLASS_$_LiveFSSharedMutableBuffer
- __28-[LiveFSMountClient mounts:]_block_invoke.68
- __29-[LiveFSAppleDouble openFile]_block_invoke.96
- __29-[LiveFSAppleDouble openFile]_block_invoke_2.97
- __31-[LiveFSAppleDouble createFile]_block_invoke.84
- __31-[LiveFSAppleDouble createFile]_block_invoke_2.86
- __33-[LiveFSAppleDouble loadADHeader]_block_invoke.108
- __33-[LiveFSAppleDouble loadADHeader]_block_invoke.110
- __33-[LiveFSAppleDouble loadADHeader]_block_invoke.114
- __33-[LiveFSAppleDouble loadADHeader]_block_invoke.121
- __33-[LiveFSAppleDouble loadADHeader]_block_invoke_2.109
- __33-[LiveFSAppleDouble loadADHeader]_block_invoke_2.111
- __33-[LiveFSAppleDouble loadADHeader]_block_invoke_2.115
- __33-[LiveFSAppleDouble loadADHeader]_block_invoke_2.122
- __38-[LiveFSAppleDouble removeXattrNamed:]_block_invoke.145
- __38-[LiveFSAppleDouble removeXattrNamed:]_block_invoke.147
- __38-[LiveFSAppleDouble removeXattrNamed:]_block_invoke_2.146
- __38-[LiveFSAppleDouble removeXattrNamed:]_block_invoke_2.148
- __39-[LiveFSMountClient unmountVolume:how:]_block_invoke.78
- __39-[LiveFSMountClient unmountVolume:how:]_block_invoke.78.cold.1
- __43-[LiveFSMountClient unmountVolumeByID:how:]_block_invoke.80
- __43-[LiveFSMountClient unmountVolumeByID:how:]_block_invoke.80.cold.1
- __48-[LiveFSAppleDouble setValue:forXattrNamed:how:]_block_invoke.135
- __48-[LiveFSAppleDouble setValue:forXattrNamed:how:]_block_invoke.137
- __48-[LiveFSAppleDouble setValue:forXattrNamed:how:]_block_invoke.139
- __48-[LiveFSAppleDouble setValue:forXattrNamed:how:]_block_invoke.143
- __48-[LiveFSAppleDouble setValue:forXattrNamed:how:]_block_invoke_2.136
- __48-[LiveFSAppleDouble setValue:forXattrNamed:how:]_block_invoke_2.138
- __48-[LiveFSAppleDouble setValue:forXattrNamed:how:]_block_invoke_2.140
- __48-[LiveFSAppleDouble setValue:forXattrNamed:how:]_block_invoke_2.144
- __57-[LiveFSAppleDouble shiftDataDownAtOffset:lengh:howMuch:]_block_invoke.159
- __57-[LiveFSAppleDouble shiftDataDownAtOffset:lengh:howMuch:]_block_invoke_2.160
- __57-[LiveFSAppleDoubleManager enumerateDirectory:intoArray:]_block_invoke.7
- __57-[LiveFSAppleDoubleManager enumerateDirectory:intoArray:]_block_invoke.7.cold.1
- __57-[LiveFSAppleDoubleManager enumerateDirectory:intoArray:]_block_invoke.7.cold.2
- __57-[LiveFSAppleDoubleManager enumerateDirectory:intoArray:]_block_invoke.7.cold.3
- __57-[LiveFSAppleDoubleManager enumerateDirectory:intoArray:]_block_invoke.7.cold.4
- __57-[LiveFSAppleDoubleManager enumerateDirectory:intoArray:]_block_invoke.7.cold.5
- __60-[LiveFSAppleDoubleManager scrubDirectoryNamed:inDirectory:]_block_invoke.10
- __60-[LiveFSAppleDoubleManager scrubDirectoryNamed:inDirectory:]_block_invoke.13
- __60-[LiveFSAppleDoubleManager scrubDirectoryNamed:inDirectory:]_block_invoke.19
- __60-[LiveFSAppleDoubleManager scrubDirectoryNamed:inDirectory:]_block_invoke.19.cold.1
- __60-[LiveFSAppleDoubleManager scrubDirectoryNamed:inDirectory:]_block_invoke.20
- __OBJC_$_CLASS_METHODS_LiveFSMachPort
- __OBJC_$_CLASS_METHODS_LiveFSMemoryMap
- __OBJC_$_CLASS_METHODS_LiveFSPathHelper
- __OBJC_$_CLASS_METHODS_LiveFSSharedMutableBuffer
- __OBJC_$_CLASS_METHODS_LiveFSUserClient
- __OBJC_$_CLASS_PROP_LIST_LiveFSMachPort
- __OBJC_$_CLASS_PROP_LIST_LiveFSSharedMutableBuffer
- __OBJC_$_CLASS_PROP_LIST_NSSecureCoding
- __OBJC_$_INSTANCE_METHODS_LiveFSMachPort
- __OBJC_$_INSTANCE_METHODS_LiveFSMemoryMap
- __OBJC_$_INSTANCE_METHODS_LiveFSPathHelper
- __OBJC_$_INSTANCE_METHODS_LiveFSServiceUserClient
- __OBJC_$_INSTANCE_METHODS_LiveFSSharedMutableBuffer
- __OBJC_$_INSTANCE_METHODS_LiveFSUserClient
- __OBJC_$_INSTANCE_VARIABLES_LiveFSMachPort
- __OBJC_$_INSTANCE_VARIABLES_LiveFSMemoryMap
- __OBJC_$_INSTANCE_VARIABLES_LiveFSPathHelper
- __OBJC_$_INSTANCE_VARIABLES_LiveFSServiceUserClient
- __OBJC_$_INSTANCE_VARIABLES_LiveFSSharedMutableBuffer
- __OBJC_$_INSTANCE_VARIABLES_LiveFSUserClient
- __OBJC_$_PROP_LIST_LiveFSMachPort
- __OBJC_$_PROP_LIST_LiveFSMemoryMap
- __OBJC_$_PROP_LIST_LiveFSPathHelper
- __OBJC_$_PROP_LIST_LiveFSSharedMutableBuffer
- __OBJC_$_PROTOCOL_CLASS_METHODS_NSSecureCoding
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_LiveFSMounter
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSCoding
- __OBJC_$_PROTOCOL_METHOD_TYPES_LiveFSMounter
- __OBJC_$_PROTOCOL_METHOD_TYPES_NSCoding
- __OBJC_$_PROTOCOL_METHOD_TYPES_NSSecureCoding
- __OBJC_$_PROTOCOL_REFS_NSSecureCoding
- __OBJC_CLASS_PROTOCOLS_$_LiveFSMachPort
- __OBJC_CLASS_PROTOCOLS_$_LiveFSSharedMutableBuffer
- __OBJC_CLASS_RO_$_LiveFSMachPort
- __OBJC_CLASS_RO_$_LiveFSMemoryMap
- __OBJC_CLASS_RO_$_LiveFSPathHelper
- __OBJC_CLASS_RO_$_LiveFSSharedMutableBuffer
- __OBJC_LABEL_PROTOCOL_$_NSCoding
- __OBJC_LABEL_PROTOCOL_$_NSSecureCoding
- __OBJC_METACLASS_RO_$_LiveFSMachPort
- __OBJC_METACLASS_RO_$_LiveFSMemoryMap
- __OBJC_METACLASS_RO_$_LiveFSPathHelper
- __OBJC_METACLASS_RO_$_LiveFSSharedMutableBuffer
- __OBJC_PROTOCOL_$_NSCoding
- __OBJC_PROTOCOL_$_NSSecureCoding
- ___27-[LiveFSPathHelper dealloc]_block_invoke
- ___30-[LiveFSPathHelper attributes]_block_invoke
- ___30-[LiveFSPathHelper attributes]_block_invoke_2
- ___35-[LiveFSPathHelper resolveSymlink:]_block_invoke
- ___35-[LiveFSPathHelper resolveSymlink:]_block_invoke_2
- ___37-[LiveFSVolumeClient updatesDoneFor:]_block_invoke
- ___38-[LiveFSAppleDouble removeXattrNamed:]_block_invoke
- ___38-[LiveFSAppleDouble removeXattrNamed:]_block_invoke_2
- ___38-[LiveFSAppleDouble removeXattrNamed:]_block_invoke_3
- ___38-[LiveFSAppleDouble removeXattrNamed:]_block_invoke_4
- ___39-[LiveFSPathHelper lookupNextComponent]_block_invoke
- ___39-[LiveFSPathHelper lookupNextComponent]_block_invoke_2
- ___39-[LiveFSPathHelper lookupNextComponent]_block_invoke_3
- ___45-[LiveFSSharedMutableBuffer ensureMappedIOMD]_block_invoke
- ___47-[LiveFSSharedMutableBuffer createDispatchData]_block_invoke
- ___48-[LiveFSPathHelper lookupWithCompletionHandler:]_block_invoke
- ___48-[LiveFSPathHelper lookupWithCompletionHandler:]_block_invoke_2
- ___49-[LiveFSPathHelper reclaimItem:withContinuation:]_block_invoke
- ___49-[LiveFSPathHelper reclaimItem:withContinuation:]_block_invoke_2
- ___68-[LiveFSPathHelper processLookupReplyWithResult:item:andAttributes:]_block_invoke
- ___84-[LiveFSPathHelper processReadLinkReplyForLink:withResult:linkString:andAttributes:]_block_invoke
- ___block_descriptor_32_e19_v20?0i8"NSData"12l
- ___block_descriptor_32_e53_v32?0"NSString"8"<LiveFSVolumeClientUpdate>"16^B24l
- ___block_descriptor_40_e8_32bs_e5_v8?0l
- ___block_descriptor_40_e8_32r_e22_v28?0i8Q12"NSData"20l
- ___block_descriptor_40_e8_32r_e5_v8?0l
- ___block_descriptor_40_e8_32s_e94_v72?0i8i12"NSString"16"NSData"24"NSString"32"NSData"40"NSString"48"NSData"56"NSData"64l
- ___block_descriptor_44_e8_32s_e5_v8?0l
- ___block_descriptor_48_e8_32bs40r_e22_v28?0i8Q12"NSData"20l
- ___block_descriptor_48_e8_32s40bs_e19_v20?0i8"NSData"12l
- ___block_descriptor_48_e8_32s40bs_e30_v24?0"NSString"8"NSError"16l
- ___block_descriptor_48_e8_32s40r_e22_v28?0i8Q12"NSData"20l
- ___block_descriptor_48_e8_32s40r_e28_v20?0i8"LiveFSMemoryMap"12l
- ___block_descriptor_48_e8_32s40r_e85_v92?0i8"NSData"12Q20"NSData"28Q36Q44"NSString"52B60Q64"NSString"72B80"NSData"84l
- ___block_descriptor_48_e8_32s40s_e32_v28?0i8"NSString"12"NSData"20l
- ___block_descriptor_52_e8_32s40r_e22_v28?0i8Q12"NSData"20l
- ___block_descriptor_56_e8_32s40r48r_e22_v28?0i8Q12"NSData"20l
- ___block_descriptor_56_e8_32s40r_e22_v28?0i8Q12"NSData"20l
- ___block_descriptor_56_e8_32s40s48r_e19_v20?0i8"NSData"12l
- ___block_descriptor_60_e8_32s40s48s_e5_v8?0l
- ___block_descriptor_64_e8_32s40s48r56r_e19_v20?0i8"NSData"12l
- ___block_descriptor_68_e8_32s40s48s56s_e5_v8?0l
- ___block_descriptor_88_e8_32s40s48s56s64s72bs_e85_v92?0i8"NSData"12Q20"NSData"28Q36Q44"NSString"52B60Q64"NSString"72B80"NSData"84l
- ___copy_helper_block_e8_32s40s48s
- ___copy_helper_block_e8_32s40s48s56s
- ___memcpy_chk
- ___strlcpy_chk
- __block_literal_global.69
- __xpc_type_mach_send
- _dispatch_data_create
- _gDefaultClient
- _kIOMasterPortDefault
- _mach_make_memory_entry_64
- _mach_port_deallocate
- _mach_port_mod_refs
- _mach_task_self_
- _mach_vm_map
- _objc_alloc_init
- _objc_msgSend$addObjectsFromArray:
- _objc_msgSend$address
- _objc_msgSend$callStructMethod:inStruct:inSize:outStruct:outStructSize:
- _objc_msgSend$checkUserClientPort
- _objc_msgSend$createMappingAt:options:startingAtOffset:forLength:completionHandler:
- _objc_msgSend$createMappingForVMAAt:options:startingAtOffset:forLength:completionHandler:
- _objc_msgSend$createVolumePort
- _objc_msgSend$currentFileHandle
- _objc_msgSend$decodeBoolForKey:
- _objc_msgSend$decodeIntegerForKey:
- _objc_msgSend$decodeXPCObjectOfType:forKey:
- _objc_msgSend$defaultClient
- _objc_msgSend$encodeBool:forKey:
- _objc_msgSend$encodeInteger:forKey:
- _objc_msgSend$encodeXPCObject:forKey:
- _objc_msgSend$ensureMapped
- _objc_msgSend$ensureMappedIOMD
- _objc_msgSend$ensureMappedMB:
- _objc_msgSend$finalizeWithErrno:
- _objc_msgSend$finalizeWithError:
- _objc_msgSend$getConnPort
- _objc_msgSend$getRootFileHandleWithError:
- _objc_msgSend$getUserClientPort
- _objc_msgSend$getUserClientPortForService:
- _objc_msgSend$initWithCapacity:
- _objc_msgSend$initWithCapacity:andLength:
- _objc_msgSend$initWithLength:
- _objc_msgSend$initWithMachPort:capacity:length:wrapsIOWMD:
- _objc_msgSend$initWithMount:andPath:
- _objc_msgSend$initWithPort:
- _objc_msgSend$initWithPort:address:andSize:
- _objc_msgSend$lengthOfBytesUsingEncoding:
- _objc_msgSend$lookupIn:name:usingFlags:requestID:reply:
- _objc_msgSend$lookupNextComponent
- _objc_msgSend$newWithPort:address:andSize:
- _objc_msgSend$orderedSetWithCapacity:
- _objc_msgSend$pathComponents
- _objc_msgSend$peekFileHandle
- _objc_msgSend$popFileHandle
- _objc_msgSend$processLookupReplyWithResult:item:andAttributes:
- _objc_msgSend$processReadLinkReplyForLink:withResult:linkString:andAttributes:
- _objc_msgSend$pushFileHandle:attributes:
- _objc_msgSend$reclaim:requestID:reply:
- _objc_msgSend$reclaimItem:withContinuation:
- _objc_msgSend$removeXattrNamed:
- _objc_msgSend$resolveSymlink:
- _objc_msgSend$size
- _objc_retainAutoreleaseReturnValue
- _vm_allocate
- _vm_deallocate
- _xpc_mach_send_copy_right
- _xpc_mach_send_create

```

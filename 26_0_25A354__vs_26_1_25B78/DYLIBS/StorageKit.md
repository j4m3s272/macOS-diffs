## StorageKit

> `/System/Library/PrivateFrameworks/StorageKit.framework/Versions/A/StorageKit`

```diff

-1024.1.1.0.0
-  __TEXT.__text: 0x50d00
+1024.40.8.0.0
+  __TEXT.__text: 0x50cf8
   __TEXT.__auth_stubs: 0xae0
-  __TEXT.__objc_methlist: 0x4dec
+  __TEXT.__objc_methlist: 0x4e0c
   __TEXT.__const: 0x12a
-  __TEXT.__oslogstring: 0x1a4e
-  __TEXT.__cstring: 0x574c
+  __TEXT.__oslogstring: 0x1ae8
+  __TEXT.__cstring: 0x57ac
   __TEXT.__gcc_except_tab: 0x1c50
   __TEXT.__swift5_typeref: 0x56
   __TEXT.__swift5_fieldmd: 0x30
   __TEXT.__constg_swiftt: 0x74
   __TEXT.__swift5_capture: 0x20
   __TEXT.__swift5_types: 0x8
-  __TEXT.__unwind_info: 0x1320
+  __TEXT.__unwind_info: 0x1318
   __TEXT.__objc_classname: 0x6d9
-  __TEXT.__objc_methname: 0xb2ad
-  __TEXT.__objc_methtype: 0x3209
-  __TEXT.__objc_stubs: 0x7fa0
+  __TEXT.__objc_methname: 0xb30e
+  __TEXT.__objc_methtype: 0x31d1
+  __TEXT.__objc_stubs: 0x7fe0
   __DATA_CONST.__got: 0x3b8
-  __DATA_CONST.__const: 0x238
+  __DATA_CONST.__const: 0x258
   __DATA_CONST.__objc_classlist: 0x240
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0xa0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2810
+  __DATA_CONST.__objc_selrefs: 0x2828
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x158
-  __DATA_CONST.__objc_arraydata: 0x1f0
+  __DATA_CONST.__objc_arraydata: 0x1e8
   __AUTH_CONST.__auth_got: 0x580
-  __AUTH_CONST.__const: 0x1108
-  __AUTH_CONST.__cfstring: 0x42e0
-  __AUTH_CONST.__objc_const: 0x94e8
+  __AUTH_CONST.__const: 0x10f8
+  __AUTH_CONST.__cfstring: 0x4300
+  __AUTH_CONST.__objc_const: 0x9518
   __AUTH_CONST.__objc_dictobj: 0x168
-  __AUTH_CONST.__objc_arrayobj: 0xf0
+  __AUTH_CONST.__objc_arrayobj: 0xd8
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH.__objc_data: 0x10d0
-  __DATA.__objc_ivar: 0x468
+  __DATA.__objc_ivar: 0x46c
   __DATA.__data: 0xba8
-  __DATA.__bss: 0x78
+  __DATA.__bss: 0x70
   __DATA_DIRTY.__objc_data: 0x678
   __DATA_DIRTY.__data: 0x68
-  __DATA_DIRTY.__bss: 0x70
+  __DATA_DIRTY.__bss: 0x78
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/Cocoa.framework/Versions/A/Cocoa
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
-  UUID: 5C850F88-48B3-3B30-93C1-FCB82E41F252
-  Functions: 1802
-  Symbols:   4457
+  UUID: 370CAB5C-B10A-3DD2-B496-F55E323236FE
+  Functions: 1804
+  Symbols:   4463
   CStrings:  0
 
Symbols:
+ -[SKHelperClient connectionDone]
+ -[SKHelperClient remoteObjectProxyWithSync:errorHandler:]
+ -[SKHelperClient setConnectionDone:]
+ GCC_except_table71
+ GCC_except_table73
+ GCC_except_table84
+ GCC_except_table86
+ OBJC_IVAR_$_SKHelperClient._connectionDone
+ __112-[SKHelperClient splitDisk:toSize:newDiskType:name:caseSensitive:password:handlingProgress:withCompletionBlock:]_block_invoke.189
+ __203-[SKHelperClient _addChildVolumeToAPFSContainer:dataVolume:systemVolume:name:caseSensitive:minSize:maxSize:password:passwordHint:apfsRole:unencryptedSystemVolume:uid:gid:progressBlock:completetionBlock:]_block_invoke.235
+ __50-[SKHelperClient syncAllDisksWithCompletionBlock:]_block_invoke.96
+ __52-[SKHelperClient renameDisk:to:withCompletionBlock:]_block_invoke.100
+ __57-[SKHelperClient remoteObjectProxyWithSync:errorHandler:]_block_invoke.152
+ __60-[SKHelperClient volumesForAPFSPS:blocking:completionBlock:]_block_invoke.130
+ __61-[SKHelperClient recacheDisk:options:blocking:callbackBlock:]_block_invoke.104
+ __61-[SKHelperClient recacheDisk:options:blocking:callbackBlock:]_block_invoke.105
+ __62-[SKHelperClient enablePermissionsOnDisk:withCompletionBlock:]_block_invoke.192
+ __62-[SKHelperClient wholeDiskForDisk:blocking:withCallbackBlock:]_block_invoke.112
+ __71-[SKHelperClient physicalStoresForAPFSVolume:blocking:completionBlock:]_block_invoke.123
+ __71-[SKHelperClient physicalStoresForAPFSVolume:blocking:completionBlock:]_block_invoke.126
+ __71-[SKHelperClient physicalStoresForAPFSVolume:blocking:completionBlock:]_block_invoke_2.124
+ __86-[SKHelperClient secureEraseDisk:withEraseLevel:handlingProgress:withCompletionBlock:]_block_invoke.188
+ ___57-[SKHelperClient remoteObjectProxyWithSync:errorHandler:]_block_invoke
+ ___block_descriptor_32_e17_v16?0"NSError"8l
+ __block_literal_global.151
+ __block_literal_global.184
+ __block_literal_global.84
+ _objc_msgSend$connectionDone
+ _objc_msgSend$remoteObjectProxyWithSync:errorHandler:
+ _objc_msgSend$setConnectionDone:
+ _objc_msgSend$setDaemonOptionsWithLanguage:authRef:reply:
- GCC_except_table78
- GCC_except_table89
- __112-[SKHelperClient splitDisk:toSize:newDiskType:name:caseSensitive:password:handlingProgress:withCompletionBlock:]_block_invoke.187
- __203-[SKHelperClient _addChildVolumeToAPFSContainer:dataVolume:systemVolume:name:caseSensitive:minSize:maxSize:password:passwordHint:apfsRole:unencryptedSystemVolume:uid:gid:progressBlock:completetionBlock:]_block_invoke.234
- __22-[SKHelperClient init]_block_invoke.87
- __50-[SKHelperClient syncAllDisksWithCompletionBlock:]_block_invoke.109
- __60-[SKHelperClient volumesForAPFSPS:blocking:completionBlock:]_block_invoke.146
- __61-[SKHelperClient recacheDisk:options:blocking:callbackBlock:]_block_invoke.120
- __61-[SKHelperClient recacheDisk:options:blocking:callbackBlock:]_block_invoke.121
- __62-[SKHelperClient enablePermissionsOnDisk:withCompletionBlock:]_block_invoke.190
- __62-[SKHelperClient wholeDiskForDisk:blocking:withCallbackBlock:]_block_invoke.128
- __71-[SKHelperClient physicalStoresForAPFSVolume:blocking:completionBlock:]_block_invoke.139
- __71-[SKHelperClient physicalStoresForAPFSVolume:blocking:completionBlock:]_block_invoke.142
- __71-[SKHelperClient physicalStoresForAPFSVolume:blocking:completionBlock:]_block_invoke_2.140
- __75-[SKHelperClient setDaemonOptionsWithLanguage:authRef:withCompletionBlock:]_block_invoke.113
- __86-[SKHelperClient secureEraseDisk:withEraseLevel:handlingProgress:withCompletionBlock:]_block_invoke.186
- ___22-[SKHelperClient init]_block_invoke
- ___52-[SKHelperClient renameDisk:to:withCompletionBlock:]_block_invoke_2
- ___block_descriptor_40_e8_32s_e8_v12?0B8l
- __block_literal_global.102
- __block_literal_global.90
- _objc_msgSend$setDaemonOptionsWithLanguage:authRef:withCompletionBlock:
- _objc_msgSend$setDaemonOptionsWithLanguage:authRef:withCompletionUUID:

```

## leaks

> `/usr/bin/leaks`

```diff

-64573.1.1.0.0
-  __TEXT.__text: 0x174e4
-  __TEXT.__auth_stubs: 0xcd0
-  __TEXT.__objc_stubs: 0x3260
+64575.37.1.0.0
+  __TEXT.__text: 0x14778
+  __TEXT.__auth_stubs: 0xba0
+  __TEXT.__objc_stubs: 0x3240
   __TEXT.__objc_methlist: 0x74c
-  __TEXT.__const: 0x138
-  __TEXT.__gcc_except_tab: 0xbdc
-  __TEXT.__cstring: 0x4f8b
-  __TEXT.__objc_methname: 0x3015
+  __TEXT.__const: 0x128
+  __TEXT.__gcc_except_tab: 0x988
+  __TEXT.__cstring: 0x4a23
+  __TEXT.__objc_methname: 0x2faa
   __TEXT.__objc_classname: 0x4f
   __TEXT.__objc_methtype: 0x256
-  __TEXT.__oslogstring: 0xef6
-  __TEXT.__info_plist: 0x472
-  __TEXT.__unwind_info: 0x488
-  __DATA_CONST.__auth_got: 0x678
-  __DATA_CONST.__got: 0x1f0
-  __DATA_CONST.__const: 0xe10
-  __DATA_CONST.__cfstring: 0x1920
+  __TEXT.__oslogstring: 0xd97
+  __TEXT.__info_plist: 0x477
+  __TEXT.__unwind_info: 0x4e0
+  __DATA_CONST.__auth_got: 0x5e0
+  __DATA_CONST.__got: 0x1d8
+  __DATA_CONST.__const: 0xbb0
+  __DATA_CONST.__cfstring: 0x1700
   __DATA_CONST.__objc_classlist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x18
   __DATA_CONST.__objc_intobj: 0x18
   __DATA.__objc_const: 0xff0
-  __DATA.__objc_selrefs: 0xce0
+  __DATA.__objc_selrefs: 0xcd8
   __DATA.__objc_ivar: 0x124
   __DATA.__objc_data: 0x140
   __DATA.__data: 0x18

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libxcselect.dylib
-  UUID: 6FB05284-9215-373D-B1CC-30B18B2C7933
-  Functions: 411
-  Symbols:   278
+  UUID: 2D612C8F-C0B2-356D-9B53-6F6729D0E075
+  Functions: 396
+  Symbols:   257
   CStrings:  0
 
Symbols:
+ _OBJC_CLASS_$_NSCharacterSet
+ _OBJC_CLASS_$_NSRegularExpression
+ _OBJC_CLASS_$_VMUReferenceTreeAnalyzer
+ _OBJC_CLASS_$_VMUTraceTreeAnalyzer
+ _VMUValidateTaskIsNotMinimalCorpse
+ _VMUVersionFromString
+ _VMUVersionStringFromPath
+ _task_resume2
+ _task_suspend2
- OBJC_IVAR_$_VMUVMRegion.dirty_size
- OBJC_IVAR_$_VMUVMRegion.purgable_vol_size
- OBJC_IVAR_$_VMUVMRegion.swapped_out_size
- _CSSymbolOwnerGetName
- _CSSymbolicatorCreateWithTaskFlagsAndNotification
- _CSSymbolicatorForeachSymbolOwnerAtTime
- _CSSymbolicatorGetSymbolOwnerWithNameAtTime
- _CSTaskIsDriverKit
- _OBJC_CLASS_$_NSDate
- _OBJC_CLASS_$_VMUCallTreeRoot
- _OBJC_CLASS_$_VMURangeArray
- _VMUGraphNodeIsRoot
- _VMUGraphNodeIsSpecialMallocNode
- _VMUSortIndexForLibraryPath
- _VMUWithRootNodeMarkingMap
- __dyld_process_info_create
- __dyld_process_info_release
- __os_log_debug_impl
- _csops_audittoken
- _csr_check
- _dispatch_after
- _dispatch_get_global_queue
- _fgetc
- _mach_vm_deallocate
- _memset_pattern4
- _objc_unsafeClaimAutoreleasedReturnValue
- _proc_pidinfo
- _task_generate_corpse
- _task_map_corpse_info_64
- _usleep

```

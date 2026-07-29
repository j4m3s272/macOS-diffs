## filtercalltree

> `/usr/bin/filtercalltree`

```diff

-64573.1.1.0.0
-  __TEXT.__text: 0x3dfc
-  __TEXT.__auth_stubs: 0x600
-  __TEXT.__objc_stubs: 0x740
-  __TEXT.__const: 0xb0
-  __TEXT.__gcc_except_tab: 0x180
-  __TEXT.__cstring: 0x100c
-  __TEXT.__oslogstring: 0x533
-  __TEXT.__objc_classname: 0x17
-  __TEXT.__info_plist: 0x47b
-  __TEXT.__objc_methname: 0x50c
-  __TEXT.__unwind_info: 0x130
-  __DATA_CONST.__auth_got: 0x310
-  __DATA_CONST.__got: 0xb0
-  __DATA_CONST.__const: 0x190
-  __DATA_CONST.__cfstring: 0x480
+64575.37.1.0.0
+  __TEXT.__text: 0x28b4
+  __TEXT.__auth_stubs: 0x430
+  __TEXT.__objc_stubs: 0x6c0
+  __TEXT.__const: 0x88
+  __TEXT.__gcc_except_tab: 0x158
+  __TEXT.__cstring: 0xa01
+  __TEXT.__oslogstring: 0x278
+  __TEXT.__objc_classname: 0x16
+  __TEXT.__objc_methname: 0x4e6
+  __TEXT.__info_plist: 0x480
+  __TEXT.__unwind_info: 0xf0
+  __DATA_CONST.__auth_got: 0x228
+  __DATA_CONST.__got: 0x98
+  __DATA_CONST.__const: 0x120
+  __DATA_CONST.__cfstring: 0x3a0
   __DATA_CONST.__objc_classlist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_classrefs: 0x30
+  __DATA_CONST.__objc_classrefs: 0x58
   __DATA_CONST.__objc_intobj: 0x18
   __DATA.__objc_const: 0x90
-  __DATA.__objc_selrefs: 0x1d0
+  __DATA.__objc_selrefs: 0x1b8
   __DATA.__objc_data: 0x50
   __DATA.__allow_alt_plat: 0x8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libxcselect.dylib
-  UUID: F96E39E8-834B-3783-8FE9-1224D72C439C
-  Functions: 54
-  Symbols:   132
+  UUID: 7488EFBD-303E-38F7-A4AB-E81B55CBBC82
+  Functions: 42
+  Symbols:   105
   CStrings:  0
 
Symbols:
+ _OBJC_CLASS_$_NSCharacterSet
+ _OBJC_CLASS_$_NSMutableSet
+ _OBJC_CLASS_$_NSRegularExpression
+ _VMUVersionFromString
+ _VMUVersionStringFromPath
- _CSSymbolOwnerGetName
- _CSSymbolicatorCreateWithTaskFlagsAndNotification
- _CSSymbolicatorForeachSymbolOwnerAtTime
- _CSSymbolicatorGetSymbolOwnerWithNameAtTime
- _CSTaskIsDriverKit
- _CSTaskIsSimulator
- _OBJC_CLASS_$_NSDate
- __dyld_process_info_create
- __dyld_process_info_release
- __os_log_debug_impl
- _abort
- _csops_audittoken
- _csr_check
- _dispatch_after
- _dispatch_get_global_queue
- _dispatch_time
- _fclose
- _fgetc
- _fopen
- _fwrite
- _geteuid
- _getppid
- _mach_vm_deallocate
- _objc_autoreleaseReturnValue
- _objc_storeStrong
- _pid_for_task
- _proc_pidinfo
- _sysctl
- _task_generate_corpse
- _task_info
- _task_map_corpse_info_64
- _usleep

```

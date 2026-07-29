## AppleDeviceQueryService

> `/System/Library/PrivateFrameworks/AppleDeviceQuerySupport.framework/Versions/A/XPCServices/AppleDeviceQueryService.xpc/Contents/MacOS/AppleDeviceQueryService`

```diff

-396.80.5.0.0
-  __TEXT.__text: 0x945c
-  __TEXT.__auth_stubs: 0x3d0
-  __TEXT.__objc_stubs: 0x1140
-  __TEXT.__objc_methlist: 0x658
-  __TEXT.__const: 0x68
-  __TEXT.__cstring: 0x4243
+408.100.18.0.0
+  __TEXT.__text: 0xc2f0
+  __TEXT.__auth_stubs: 0x6d0
+  __TEXT.__objc_stubs: 0x1120
+  __TEXT.__objc_methlist: 0x648
+  __TEXT.__const: 0x78
+  __TEXT.__cstring: 0x5436
   __TEXT.__objc_classname: 0xfc
-  __TEXT.__objc_methname: 0x111a
-  __TEXT.__objc_methtype: 0x39d
+  __TEXT.__objc_methname: 0x1115
+  __TEXT.__objc_methtype: 0x3b1
   __TEXT.__oslogstring: 0xb
-  __TEXT.__gcc_except_tab: 0x1a4
+  __TEXT.__gcc_except_tab: 0x214
   __TEXT.__dlopen_cstrs: 0x58
-  __TEXT.__unwind_info: 0x268
-  __DATA_CONST.__auth_got: 0x1f8
-  __DATA_CONST.__got: 0x100
-  __DATA_CONST.__const: 0x420
-  __DATA_CONST.__cfstring: 0x2d80
+  __TEXT.__unwind_info: 0x2d8
+  __DATA_CONST.__auth_got: 0x378
+  __DATA_CONST.__got: 0x118
+  __DATA_CONST.__auth_ptr: 0x10
+  __DATA_CONST.__const: 0x808
+  __DATA_CONST.__cfstring: 0x35e0
   __DATA_CONST.__objc_classlist: 0x38
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x28

   __DATA_CONST.__objc_arrayobj: 0x30
   __DATA_CONST.__objc_intobj: 0xf0
   __DATA.__objc_const: 0x990
-  __DATA.__objc_selrefs: 0x5a0
+  __DATA.__objc_selrefs: 0x598
   __DATA.__objc_ivar: 0x2c
   __DATA.__objc_data: 0x230
   __DATA.__data: 0xc00

   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
+  - /System/Library/PrivateFrameworks/CoreSymbolication.framework/Versions/A/CoreSymbolication
   - /System/Library/PrivateFrameworks/MSUDataAccessor.framework/Versions/A/MSUDataAccessor
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 7D9249A6-B2C2-3386-A224-87D238FDAFEC
-  Functions: 180
-  Symbols:   143
+  UUID: 5B8E5A73-8B3D-33AE-B729-8A69F262AA6D
+  Functions: 206
+  Symbols:   200
   CStrings:  0
 
Symbols:
+ _CSIsNull
+ _CSRegionGetName
+ _CSRegionGetRange
+ _CSRelease
+ _CSSymbolOwnerForeachSegment
+ _CSSymbolOwnerGetArchitecture
+ _CSSymbolOwnerGetCFUUIDBytes
+ _CSSymbolOwnerGetPath
+ _CSSymbolicatorCreateWithTask
+ _CSSymbolicatorForeachSymbolOwnerAtTime
+ _NDR_record
+ ___chkstk_darwin
+ ___error
+ __dispatch_source_type_mach_recv
+ _backtrace_from_fp
+ _backtrace_image_offsets
+ _backtrace_symbols
+ _basename
+ _catch_mach_exc_subsystem
+ _catch_mach_exception_raise_state_identity
+ _dispatch_async
+ _dispatch_mig_server
+ _dispatch_queue_create
+ _dispatch_resume
+ _dispatch_source_create
+ _dispatch_source_set_cancel_handler
+ _dispatch_source_set_event_handler
+ _dispatch_time
+ _exit
+ _mach_error_string
+ _mach_exc_server
+ _mach_exc_server_routine
+ _mach_port_allocate
+ _mach_port_deallocate
+ _mach_port_destruct
+ _mach_port_insert_right
+ _mach_task_self_
+ _mach_vm_read_overwrite
+ _malloc_type_calloc
+ _pid_for_task
+ _proc_pidinfo
+ _proc_pidpath
+ _registerCrashReporter
+ _sigaction
+ _snprintf
+ _strcmp
+ _strerror
+ _strncmp
+ _strncpy
+ _sysctl
+ _sysctlbyname
+ _sysctlnametomib
+ _task_set_exception_ports
+ _task_threads
+ _thread_get_state
+ _uuid_unparse
+ _uuid_unparse_lower
+ _vm_deallocate
- _objc_retainAutoreleaseReturnValue

```

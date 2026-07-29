## PSVR2HIDServicePlugin

> `/System/Library/HIDPlugins/ServicePlugins/PSVR2HIDServicePlugin.plugin/Contents/MacOS/PSVR2HIDServicePlugin`

```diff

-13.3.1.0.0
-  __TEXT.__text: 0xb330
-  __TEXT.__auth_stubs: 0x780
-  __TEXT.__objc_stubs: 0x13a0
-  __TEXT.__objc_methlist: 0xd64
-  __TEXT.__objc_classname: 0x2f3
-  __TEXT.__objc_methname: 0x21bd
-  __TEXT.__objc_methtype: 0xd6f
-  __TEXT.__cstring: 0x524
-  __TEXT.__const: 0xe5
-  __TEXT.__gcc_except_tab: 0x224
-  __TEXT.__oslogstring: 0xde9
-  __TEXT.__unwind_info: 0x350
-  __DATA_CONST.__auth_got: 0x3d8
-  __DATA_CONST.__got: 0xf8
-  __DATA_CONST.__const: 0x2b0
-  __DATA_CONST.__cfstring: 0x760
-  __DATA_CONST.__objc_classlist: 0x20
-  __DATA_CONST.__objc_protolist: 0xb0
+13.4.9.0.0
+  __TEXT.__text: 0x4e4c
+  __TEXT.__auth_stubs: 0x5a0
+  __TEXT.__objc_stubs: 0x580
+  __TEXT.__objc_methlist: 0x460
+  __TEXT.__const: 0x50
+  __TEXT.__gcc_except_tab: 0xbc
+  __TEXT.__cstring: 0x15d
+  __TEXT.__objc_methname: 0xa03
+  __TEXT.__oslogstring: 0x936
+  __TEXT.__objc_classname: 0xb4
+  __TEXT.__objc_methtype: 0x8ff
+  __TEXT.__unwind_info: 0x178
+  __DATA_CONST.__auth_got: 0x2e0
+  __DATA_CONST.__got: 0x88
+  __DATA_CONST.__const: 0xd0
+  __DATA_CONST.__cfstring: 0x140
+  __DATA_CONST.__objc_classlist: 0x8
+  __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_protorefs: 0x80
-  __DATA_CONST.__objc_superrefs: 0x20
-  __DATA_CONST.__objc_intobj: 0x78
+  __DATA_CONST.__objc_superrefs: 0x8
+  __DATA_CONST.__objc_intobj: 0x30
   __DATA_CONST.__objc_arraydata: 0x20
   __DATA_CONST.__objc_dictobj: 0x28
-  __DATA.__objc_const: 0x1dd0
-  __DATA.__objc_selrefs: 0x870
-  __DATA.__objc_ivar: 0x180
-  __DATA.__objc_data: 0x140
-  __DATA.__data: 0x840
-  __DATA.__bss: 0xa9
+  __DATA.__objc_const: 0x698
+  __DATA.__objc_selrefs: 0x2f0
+  __DATA.__objc_ivar: 0x74
+  __DATA.__objc_data: 0x50
+  __DATA.__data: 0x240
+  __DATA.__bss: 0x10
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/PrivateFrameworks/GameControllerFoundation.framework/Versions/A/GameControllerFoundation
+  - /System/Library/PrivateFrameworks/GameControllerIO.framework/Versions/A/GameControllerIO
   - /System/Library/PrivateFrameworks/HID.framework/Versions/A/HID
   - /usr/lib/libSystem.B.dylib
-  - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 74446A98-0B2D-36EC-A68C-D27D2781B684
-  Functions: 322
-  Symbols:   168
+  UUID: C29450F0-6B20-34F8-AF9B-DF8D189B8FA6
+  Functions: 94
+  Symbols:   119
   CStrings:  0
 
Symbols:
+ _GCDriverClientInterface
+ _GCDriverServerInterface
- _CFRetain
- _CFRunLoopAddSource
- _CFRunLoopGetCurrent
- _CFRunLoopRemoveSource
- _CFRunLoopRun
- _CFRunLoopStop
- _GCGenericDeviceDriverConfigurationServiceClientInterface
- _GCGenericDeviceDriverConfigurationServiceServerInterface
- _IOAllowPowerChange
- _IODeregisterForSystemPower
- _IOHIDEventCreateQuaternionOrientationEvent
- _IONotificationPortGetRunLoopSource
- _IOObjectCopyClass
- _IORegisterForSystemPower
- _OBJC_CLASS_$_HIDDevice
- _OBJC_CLASS_$_HIDUserDevice
- _OBJC_CLASS_$_NSData
- _OBJC_CLASS_$_NSMutableArray
- _OBJC_CLASS_$_NSMutableString
- _OBJC_CLASS_$_NSPredicate
- _OBJC_CLASS_$_NSString
- _OBJC_CLASS_$_NSThread
- _OBJC_CLASS_$_NSUserDefaults
- _OBJC_CLASS_$_NSXPCInterface
- _OBJC_CLASS_$__GCHapticEvent
- _OBJC_METACLASS_$__GCHapticEvent
- __Block_object_assign
- __Block_object_dispose
- ___gxx_personality_v0
- __dispatch_main_q
- __dispatch_source_type_timer
- __os_log_default
- _clock_gettime
- _dispatch_async
- _dispatch_queue_attr_make_with_qos_class
- _dispatch_queue_get_label
- _dispatch_resume
- _dispatch_source_cancel
- _dispatch_source_create
- _dispatch_source_set_event_handler
- _dispatch_source_set_timer
- _dispatch_walltime
- _free
- _hexStringFromByteArray
- _isPartnerSupportEnabled
- _kCFRunLoopCommonModes
- _mach_timebase_info
- _malloc_type_calloc
- _objc_alloc_init
- _objc_retainAutoreleaseReturnValue
- _objc_retainBlock

```

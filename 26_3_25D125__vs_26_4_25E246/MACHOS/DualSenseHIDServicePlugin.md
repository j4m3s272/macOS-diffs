## DualSenseHIDServicePlugin

> `/System/Library/HIDPlugins/ServicePlugins/DualSenseHIDServicePlugin.plugin/Contents/MacOS/DualSenseHIDServicePlugin`

```diff

-13.3.1.0.0
-  __TEXT.__text: 0xc528
-  __TEXT.__auth_stubs: 0x530
-  __TEXT.__objc_stubs: 0x17e0
-  __TEXT.__init_offsets: 0x4
-  __TEXT.__objc_methlist: 0xd84
-  __TEXT.__cstring: 0x7f8
-  __TEXT.__objc_classname: 0x2ee
-  __TEXT.__objc_methname: 0x26aa
-  __TEXT.__objc_methtype: 0x1377
-  __TEXT.__const: 0x570
-  __TEXT.__gcc_except_tab: 0x218
-  __TEXT.__oslogstring: 0xdc5
-  __TEXT.__unwind_info: 0x350
-  __DATA_CONST.__auth_got: 0x2b0
-  __DATA_CONST.__got: 0xd0
-  __DATA_CONST.__const: 0x450
-  __DATA_CONST.__cfstring: 0xdc0
-  __DATA_CONST.__objc_classlist: 0x20
-  __DATA_CONST.__objc_protolist: 0xb0
+13.4.9.0.0
+  __TEXT.__text: 0x617c
+  __TEXT.__auth_stubs: 0x230
+  __TEXT.__objc_stubs: 0x860
+  __TEXT.__objc_methlist: 0x474
+  __TEXT.__const: 0x4d0
+  __TEXT.__gcc_except_tab: 0xb8
+  __TEXT.__cstring: 0x3ee
+  __TEXT.__objc_methname: 0xf0b
+  __TEXT.__oslogstring: 0x815
+  __TEXT.__objc_classname: 0xa0
+  __TEXT.__objc_methtype: 0xa1d
+  __TEXT.__unwind_info: 0x188
+  __DATA_CONST.__auth_got: 0x128
+  __DATA_CONST.__got: 0x58
+  __DATA_CONST.__const: 0x240
+  __DATA_CONST.__cfstring: 0x780
+  __DATA_CONST.__objc_classlist: 0x8
+  __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_protorefs: 0x80
-  __DATA_CONST.__objc_superrefs: 0x20
-  __DATA_CONST.__objc_intobj: 0x48
-  __DATA.__objc_const: 0x1e28
-  __DATA.__objc_selrefs: 0x930
-  __DATA.__objc_ivar: 0x194
-  __DATA.__objc_data: 0x140
-  __DATA.__data: 0x840
-  __DATA.__bss: 0xb0
+  __DATA_CONST.__objc_superrefs: 0x8
+  __DATA.__objc_const: 0x720
+  __DATA.__objc_selrefs: 0x3c0
+  __DATA.__objc_ivar: 0x88
+  __DATA.__objc_data: 0x50
+  __DATA.__data: 0x1e0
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
-  UUID: F8541324-6E6B-3B34-BA77-A59705CDA302
-  Functions: 331
-  Symbols:   125
+  UUID: FD11EAE5-7600-3B6C-8927-D49E8C5CCF12
+  Functions: 104
+  Symbols:   57
   CStrings:  0
 
Symbols:
+ _OBJC_CLASS_$_GCGamepadHIDServicePlugin
+ _OBJC_CLASS_$_GCHapticMotor
+ _OBJC_METACLASS_$_GCGamepadHIDServicePlugin
- _CFRelease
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
- _IOHIDEventAppendEvent
- _IOHIDEventCreateQuaternionOrientationEvent
- _IOHIDEventCreateVendorDefinedEvent
- _IOHIDEventSetEventFlags
- _IOHIDEventSetIntegerValue
- _IONotificationPortDestroy
- _IONotificationPortGetRunLoopSource
- _IOObjectCopyClass
- _IOObjectRelease
- _IOObjectRetain
- _IORegisterForSystemPower
- _IORegistryEntryGetRegistryEntryID
- _IOServiceClose
- _NSStringFromClass
- _OBJC_CLASS_$_HIDDevice
- _OBJC_CLASS_$_HIDEvent
- _OBJC_CLASS_$_HIDUserDevice
- _OBJC_CLASS_$_NSConstantIntegerNumber
- _OBJC_CLASS_$_NSData
- _OBJC_CLASS_$_NSMutableArray
- _OBJC_CLASS_$_NSMutableDictionary
- _OBJC_CLASS_$_NSMutableString
- _OBJC_CLASS_$_NSObject
- _OBJC_CLASS_$_NSPredicate
- _OBJC_CLASS_$_NSThread
- _OBJC_CLASS_$_NSXPCConnection
- _OBJC_CLASS_$_NSXPCInterface
- _OBJC_CLASS_$__GCHapticEvent
- _OBJC_METACLASS_$__GCHapticEvent
- __Block_object_assign
- __Block_object_dispose
- ___gxx_personality_v0
- __dispatch_main_q
- __dispatch_source_type_timer
- __os_activity_create
- __os_activity_current
- __os_log_debug_impl
- __os_log_default
- _clock_gettime
- _dispatch_queue_attr_make_with_qos_class
- _dispatch_queue_create
- _dispatch_queue_get_label
- _dispatch_resume
- _dispatch_source_cancel
- _dispatch_source_create
- _dispatch_source_set_event_handler
- _dispatch_source_set_timer
- _dispatch_walltime
- _isPartnerSupportEnabled
- _kCFRunLoopCommonModes
- _mach_absolute_time
- _mach_timebase_info
- _objc_alloc_init
- _objc_enumerationMutation
- _objc_opt_new
- _objc_retainAutoreleaseReturnValue
- _objc_retainBlock
- _objc_storeWeak
- _os_activity_scope_enter
- _os_activity_scope_leave

```

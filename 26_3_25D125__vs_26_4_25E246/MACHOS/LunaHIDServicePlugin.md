## LunaHIDServicePlugin

> `/System/Library/HIDPlugins/ServicePlugins/LunaHIDServicePlugin.plugin/Contents/MacOS/LunaHIDServicePlugin`

```diff

-13.3.1.0.0
-  __TEXT.__text: 0x69e0
-  __TEXT.__auth_stubs: 0x500
-  __TEXT.__objc_stubs: 0x12e0
-  __TEXT.__init_offsets: 0x4
-  __TEXT.__objc_methlist: 0xbd4
-  __TEXT.__cstring: 0x4d3
-  __TEXT.__objc_classname: 0x2e3
-  __TEXT.__objc_methname: 0x2059
-  __TEXT.__objc_methtype: 0xcc2
-  __TEXT.__const: 0xd0
-  __TEXT.__gcc_except_tab: 0x188
-  __TEXT.__oslogstring: 0x5c7
-  __TEXT.__unwind_info: 0x280
-  __DATA_CONST.__auth_got: 0x298
-  __DATA_CONST.__got: 0xd0
-  __DATA_CONST.__const: 0x2b0
-  __DATA_CONST.__cfstring: 0x720
-  __DATA_CONST.__objc_classlist: 0x20
-  __DATA_CONST.__objc_protolist: 0xb0
+13.4.9.0.0
+  __TEXT.__text: 0x6b8
+  __TEXT.__auth_stubs: 0x120
+  __TEXT.__objc_stubs: 0x160
+  __TEXT.__objc_methlist: 0x20c
+  __TEXT.__const: 0x50
+  __TEXT.__gcc_except_tab: 0x28
+  __TEXT.__cstring: 0x7d
+  __TEXT.__objc_methname: 0x35b
+  __TEXT.__oslogstring: 0x17
+  __TEXT.__objc_classname: 0x2f
+  __TEXT.__objc_methtype: 0x24f
+  __TEXT.__unwind_info: 0x90
+  __DATA_CONST.__auth_got: 0xa0
+  __DATA_CONST.__got: 0x10
+  __DATA_CONST.__const: 0x70
+  __DATA_CONST.__cfstring: 0x60
+  __DATA_CONST.__objc_classlist: 0x8
+  __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_protorefs: 0x80
-  __DATA_CONST.__objc_superrefs: 0x20
-  __DATA_CONST.__objc_intobj: 0x48
-  __DATA.__objc_const: 0x1820
-  __DATA.__objc_selrefs: 0x830
-  __DATA.__objc_ivar: 0x10c
-  __DATA.__objc_data: 0x140
-  __DATA.__data: 0x840
-  __DATA.__bss: 0xb0
+  __DATA_CONST.__objc_superrefs: 0x8
+  __DATA.__objc_const: 0x250
+  __DATA.__objc_selrefs: 0x168
+  __DATA.__objc_data: 0x50
+  __DATA.__data: 0xc0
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
-  UUID: C2B00A43-A0FF-3186-985C-30CD9A6D1F56
-  Functions: 247
-  Symbols:   122
+  UUID: CDF460B9-A5E7-3A76-87B4-12688A15D517
+  Functions: 11
+  Symbols:   31
   CStrings:  0
 
Symbols:
+ _OBJC_CLASS_$_GCGamepadHIDServicePlugin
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
- _IORegistryEntrySearchCFProperty
- _IOServiceClose
- _NSStringFromClass
- _OBJC_CLASS_$_HIDDevice
- _OBJC_CLASS_$_HIDEvent
- _OBJC_CLASS_$_HIDUserDevice
- _OBJC_CLASS_$_NSArray
- _OBJC_CLASS_$_NSConstantIntegerNumber
- _OBJC_CLASS_$_NSData
- _OBJC_CLASS_$_NSDictionary
- _OBJC_CLASS_$_NSMutableArray
- _OBJC_CLASS_$_NSMutableDictionary
- _OBJC_CLASS_$_NSMutableString
- _OBJC_CLASS_$_NSNumber
- _OBJC_CLASS_$_NSObject
- _OBJC_CLASS_$_NSPredicate
- _OBJC_CLASS_$_NSString
- _OBJC_CLASS_$_NSThread
- _OBJC_CLASS_$_NSUserDefaults
- _OBJC_CLASS_$_NSXPCConnection
- _OBJC_CLASS_$_NSXPCInterface
- _OBJC_CLASS_$__GCHapticEvent
- _OBJC_METACLASS_$__GCHapticEvent
- __Block_object_assign
- __Block_object_dispose
- ___gxx_personality_v0
- ___kCFBooleanFalse
- ___kCFBooleanTrue
- ___stack_chk_fail
- ___stack_chk_guard
- __dispatch_main_q
- __dispatch_source_type_timer
- __os_activity_create
- __os_activity_current
- __os_log_debug_impl
- __os_log_default
- __os_log_error_impl
- _clock_gettime
- _dispatch_after
- _dispatch_async
- _dispatch_queue_attr_make_with_qos_class
- _dispatch_queue_create
- _dispatch_queue_get_label
- _dispatch_resume
- _dispatch_source_cancel
- _dispatch_source_create
- _dispatch_source_set_event_handler
- _dispatch_source_set_timer
- _dispatch_time
- _dispatch_walltime
- _free
- _hexStringFromByteArray
- _isPartnerSupportEnabled
- _kCFRunLoopCommonModes
- _mach_absolute_time
- _mach_timebase_info
- _malloc_type_calloc
- _objc_alloc
- _objc_alloc_init
- _objc_enumerationMutation
- _objc_opt_class
- _objc_opt_isKindOfClass
- _objc_opt_new
- _objc_retainAutoreleaseReturnValue
- _objc_retainBlock
- _objc_storeStrong
- _objc_storeWeak
- _os_activity_scope_enter
- _os_activity_scope_leave
- _os_variant_has_internal_diagnostics

```

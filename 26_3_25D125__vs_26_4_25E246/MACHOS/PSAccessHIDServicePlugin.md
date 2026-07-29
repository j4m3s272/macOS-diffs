## PSAccessHIDServicePlugin

> `/System/Library/HIDPlugins/ServicePlugins/PSAccessHIDServicePlugin.plugin/Contents/MacOS/PSAccessHIDServicePlugin`

```diff

-13.3.1.0.0
-  __TEXT.__text: 0x866c
-  __TEXT.__auth_stubs: 0x520
-  __TEXT.__objc_stubs: 0x1400
-  __TEXT.__objc_methlist: 0xc2c
-  __TEXT.__objc_classname: 0x2e7
-  __TEXT.__objc_methname: 0x2191
-  __TEXT.__objc_methtype: 0xdd6
-  __TEXT.__cstring: 0x603
-  __TEXT.__const: 0x105
-  __TEXT.__gcc_except_tab: 0x204
-  __TEXT.__oslogstring: 0x8b8
-  __TEXT.__unwind_info: 0x328
-  __DATA_CONST.__auth_got: 0x2a8
-  __DATA_CONST.__got: 0xe0
-  __DATA_CONST.__const: 0x3a0
-  __DATA_CONST.__cfstring: 0x7a0
-  __DATA_CONST.__objc_classlist: 0x20
-  __DATA_CONST.__objc_protolist: 0xb0
+13.4.9.0.0
+  __TEXT.__text: 0x22c4
+  __TEXT.__auth_stubs: 0x200
+  __TEXT.__objc_stubs: 0x320
+  __TEXT.__objc_methlist: 0x264
+  __TEXT.__const: 0x60
+  __TEXT.__gcc_except_tab: 0xa4
+  __TEXT.__cstring: 0x1c3
+  __TEXT.__objc_methname: 0x4e1
+  __TEXT.__oslogstring: 0x308
+  __TEXT.__objc_classname: 0x33
+  __TEXT.__objc_methtype: 0x363
+  __TEXT.__unwind_info: 0x138
+  __DATA_CONST.__auth_got: 0x110
+  __DATA_CONST.__got: 0x40
+  __DATA_CONST.__const: 0x1c0
+  __DATA_CONST.__cfstring: 0x120
+  __DATA_CONST.__objc_classlist: 0x8
+  __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_protorefs: 0x80
-  __DATA_CONST.__objc_superrefs: 0x20
-  __DATA_CONST.__objc_intobj: 0x48
-  __DATA.__objc_const: 0x1868
-  __DATA.__objc_selrefs: 0x878
-  __DATA.__objc_ivar: 0x114
-  __DATA.__objc_data: 0x140
-  __DATA.__data: 0x840
-  __DATA.__bss: 0xa9
+  __DATA_CONST.__objc_superrefs: 0x8
+  __DATA.__objc_const: 0x298
+  __DATA.__objc_selrefs: 0x1d0
+  __DATA.__objc_ivar: 0x8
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
-  UUID: 456A37C6-49AD-3A80-BAE0-1E9E7EE159C3
-  Functions: 279
-  Symbols:   126
+  UUID: E4577350-D8FD-39BA-8747-DD1A8970F157
+  Functions: 49
+  Symbols:   51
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
- _OBJC_CLASS_$_NSMutableArray
- _OBJC_CLASS_$_NSMutableDictionary
- _OBJC_CLASS_$_NSMutableString
- _OBJC_CLASS_$_NSNumber
- _OBJC_CLASS_$_NSObject
- _OBJC_CLASS_$_NSPredicate
- _OBJC_CLASS_$_NSThread
- _OBJC_CLASS_$_NSUserDefaults
- _OBJC_CLASS_$_NSXPCConnection
- _OBJC_CLASS_$_NSXPCInterface
- _OBJC_CLASS_$__GCHapticEvent
- _OBJC_METACLASS_$__GCHapticEvent
- __Block_object_dispose
- ___gxx_personality_v0
- ___kCFBooleanFalse
- ___kCFBooleanTrue
- __dispatch_main_q
- __dispatch_source_type_timer
- __os_log_default
- _clock_gettime
- _dispatch_after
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
- _hexStringFromByteArray
- _isPartnerSupportEnabled
- _kCFRunLoopCommonModes
- _mach_absolute_time
- _mach_timebase_info
- _objc_alloc_init
- _objc_enumerationMutation
- _objc_opt_class
- _objc_opt_isKindOfClass
- _objc_opt_new
- _objc_retainAutoreleaseReturnValue
- _objc_storeStrong
- _objc_storeWeak
- _os_variant_has_internal_diagnostics

```

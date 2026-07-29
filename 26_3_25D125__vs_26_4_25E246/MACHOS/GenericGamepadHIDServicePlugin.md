## GenericGamepadHIDServicePlugin

> `/System/Library/HIDPlugins/ServicePlugins/GenericGamepadHIDServicePlugin.plugin/Contents/MacOS/GenericGamepadHIDServicePlugin`

```diff

-13.3.1.0.0
-  __TEXT.__text: 0xfcb8
-  __TEXT.__auth_stubs: 0x600
-  __TEXT.__objc_stubs: 0x1da0
-  __TEXT.__init_offsets: 0x4
-  __TEXT.__objc_methlist: 0xd1c
-  __TEXT.__cstring: 0xe77
-  __TEXT.__objc_classname: 0x363
-  __TEXT.__objc_methname: 0x27ab
-  __TEXT.__objc_methtype: 0xe66
-  __TEXT.__const: 0x125
-  __TEXT.__gcc_except_tab: 0x5cc
-  __TEXT.__oslogstring: 0xa10
-  __TEXT.__unwind_info: 0x450
-  __DATA_CONST.__auth_got: 0x318
-  __DATA_CONST.__got: 0x1a0
-  __DATA_CONST.__const: 0x8c0
-  __DATA_CONST.__cfstring: 0xc20
-  __DATA_CONST.__objc_classlist: 0x20
-  __DATA_CONST.__objc_protolist: 0xc0
+13.4.9.0.0
+  __TEXT.__text: 0x9e8c
+  __TEXT.__auth_stubs: 0x380
+  __TEXT.__objc_stubs: 0xfa0
+  __TEXT.__objc_methlist: 0x354
+  __TEXT.__gcc_except_tab: 0x47c
+  __TEXT.__const: 0xa0
+  __TEXT.__cstring: 0xa2b
+  __TEXT.__oslogstring: 0x47e
+  __TEXT.__objc_methname: 0xe06
+  __TEXT.__objc_classname: 0xb3
+  __TEXT.__objc_methtype: 0x507
+  __TEXT.__unwind_info: 0x280
+  __DATA_CONST.__auth_got: 0x1d0
+  __DATA_CONST.__got: 0x118
+  __DATA_CONST.__const: 0x790
+  __DATA_CONST.__cfstring: 0x4e0
+  __DATA_CONST.__objc_classlist: 0x8
+  __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_protorefs: 0x80
-  __DATA_CONST.__objc_superrefs: 0x20
-  __DATA_CONST.__objc_intobj: 0x48
+  __DATA_CONST.__objc_superrefs: 0x8
   __DATA_CONST.__objc_arraydata: 0x8
   __DATA_CONST.__objc_arrayobj: 0x18
-  __DATA.__objc_const: 0x1a48
-  __DATA.__objc_selrefs: 0xab8
-  __DATA.__objc_ivar: 0x148
-  __DATA.__objc_data: 0x140
-  __DATA.__data: 0x900
-  __DATA.__bss: 0xa9
+  __DATA.__objc_const: 0x3f8
+  __DATA.__objc_selrefs: 0x538
+  __DATA.__objc_ivar: 0x2c
+  __DATA.__objc_data: 0x50
+  __DATA.__data: 0x180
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
-  UUID: 1021ACFB-174C-329A-AF49-88ABF66C8CDC
-  Functions: 390
-  Symbols:   165
+  UUID: E2BBF45B-1B49-3D6D-8B34-EF15A6C760E1
+  Functions: 174
+  Symbols:   103
   CStrings:  0
 
Symbols:
+ _OBJC_CLASS_$_GCGamepadHIDServicePlugin
+ _OBJC_CLASS_$_GCHapticMotor
+ _OBJC_METACLASS_$_GCGamepadHIDServicePlugin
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
- _IORegisterForSystemPower
- _IORegistryEntryGetRegistryEntryID
- _IORegistryEntrySearchCFProperty
- _IOServiceClose
- _OBJC_CLASS_$_HIDDevice
- _OBJC_CLASS_$_HIDEvent
- _OBJC_CLASS_$_HIDUserDevice
- _OBJC_CLASS_$_NSArray
- _OBJC_CLASS_$_NSAssertionHandler
- _OBJC_CLASS_$_NSConstantIntegerNumber
- _OBJC_CLASS_$_NSData
- _OBJC_CLASS_$_NSMutableString
- _OBJC_CLASS_$_NSObject
- _OBJC_CLASS_$_NSPredicate
- _OBJC_CLASS_$_NSThread
- _OBJC_CLASS_$_NSUserDefaults
- _OBJC_CLASS_$_NSXPCConnection
- _OBJC_CLASS_$_NSXPCInterface
- _OBJC_CLASS_$__GCHapticEvent
- _OBJC_METACLASS_$__GCHapticEvent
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
- _free
- _hexStringFromByteArray
- _isPartnerSupportEnabled
- _kCFRunLoopCommonModes
- _mach_timebase_info
- _malloc_type_calloc
- _objc_retainAutoreleaseReturnValue
- _objc_storeWeak
- _os_variant_has_internal_diagnostics

```

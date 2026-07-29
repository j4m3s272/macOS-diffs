## JoyConHIDServicePlugin

> `/System/Library/HIDPlugins/ServicePlugins/JoyConHIDServicePlugin.plugin/Contents/MacOS/JoyConHIDServicePlugin`

```diff

-13.3.1.0.0
-  __TEXT.__text: 0x17fd4
-  __TEXT.__auth_stubs: 0x580
-  __TEXT.__objc_stubs: 0x1a60
-  __TEXT.__init_offsets: 0x4
-  __TEXT.__objc_methlist: 0xddc
-  __TEXT.__cstring: 0xbc1
-  __TEXT.__objc_classname: 0x2ed
-  __TEXT.__objc_methname: 0x274a
-  __TEXT.__objc_methtype: 0x16e9
-  __TEXT.__const: 0x1dc
-  __TEXT.__gcc_except_tab: 0x1cc4
-  __TEXT.__oslogstring: 0x182d
-  __TEXT.__unwind_info: 0x990
-  __DATA_CONST.__auth_got: 0x2d8
-  __DATA_CONST.__got: 0x110
-  __DATA_CONST.__const: 0x7a8
-  __DATA_CONST.__cfstring: 0x1280
-  __DATA_CONST.__objc_classlist: 0x20
-  __DATA_CONST.__objc_protolist: 0xb0
+13.4.9.0.0
+  __TEXT.__text: 0x1195c
+  __TEXT.__auth_stubs: 0x320
+  __TEXT.__objc_stubs: 0xb60
+  __TEXT.__objc_methlist: 0x434
+  __TEXT.__gcc_except_tab: 0x1b3c
+  __TEXT.__const: 0x13c
+  __TEXT.__cstring: 0x7c1
+  __TEXT.__objc_methname: 0xe6f
+  __TEXT.__oslogstring: 0x127d
+  __TEXT.__objc_classname: 0x8c
+  __TEXT.__objc_methtype: 0xccb
+  __TEXT.__unwind_info: 0x798
+  __DATA_CONST.__auth_got: 0x1a0
+  __DATA_CONST.__got: 0xb8
+  __DATA_CONST.__const: 0x568
+  __DATA_CONST.__cfstring: 0xc60
+  __DATA_CONST.__objc_classlist: 0x8
+  __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_protorefs: 0x80
-  __DATA_CONST.__objc_superrefs: 0x20
-  __DATA_CONST.__objc_intobj: 0x48
-  __DATA.__objc_const: 0x1c20
-  __DATA.__objc_selrefs: 0x9c0
-  __DATA.__objc_ivar: 0x180
-  __DATA.__objc_data: 0x140
-  __DATA.__data: 0x840
-  __DATA.__bss: 0xa9
+  __DATA_CONST.__objc_superrefs: 0x8
+  __DATA.__objc_const: 0x618
+  __DATA.__objc_selrefs: 0x460
+  __DATA.__objc_ivar: 0x74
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
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: BD818AB6-C18C-34D6-95C8-B2EB163A22D1
-  Functions: 531
-  Symbols:   138
+  UUID: A1C9F895-50E7-357C-8302-AC302BFCFA33
+  Functions: 292
+  Symbols:   84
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
- _IORegistryEntrySearchCFProperty
- _IOServiceClose
- _NSStringFromClass
- _OBJC_CLASS_$_HIDDevice
- _OBJC_CLASS_$_HIDEvent
- _OBJC_CLASS_$_HIDUserDevice
- _OBJC_CLASS_$_NSConstantIntegerNumber
- _OBJC_CLASS_$_NSMutableString
- _OBJC_CLASS_$_NSObject
- _OBJC_CLASS_$_NSPredicate
- _OBJC_CLASS_$_NSThread
- _OBJC_CLASS_$_NSUserDefaults
- _OBJC_CLASS_$_NSXPCConnection
- _OBJC_CLASS_$_NSXPCInterface
- _OBJC_CLASS_$__GCHapticEvent
- _OBJC_METACLASS_$__GCHapticEvent
- ___objc_personality_v0
- __dispatch_main_q
- __os_log_default
- _clock_gettime
- _dispatch_queue_attr_make_with_qos_class
- _dispatch_queue_create
- _dispatch_queue_get_label
- _dispatch_walltime
- _hexStringFromByteArray
- _isPartnerSupportEnabled
- _kCFRunLoopCommonModes
- _mach_timebase_info
- _objc_alloc_init
- _objc_enumerationMutation
- _objc_opt_new
- _objc_retainAutoreleaseReturnValue
- _objc_storeWeak
- _os_variant_has_internal_diagnostics

```

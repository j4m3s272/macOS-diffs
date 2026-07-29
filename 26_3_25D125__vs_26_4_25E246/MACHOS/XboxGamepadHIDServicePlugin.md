## XboxGamepadHIDServicePlugin

> `/System/Library/HIDPlugins/ServicePlugins/XboxGamepadHIDServicePlugin.plugin/Contents/MacOS/XboxGamepadHIDServicePlugin`

```diff

-13.3.1.0.0
-  __TEXT.__text: 0x8b2c
-  __TEXT.__auth_stubs: 0x540
-  __TEXT.__objc_stubs: 0x14c0
-  __TEXT.__init_offsets: 0x4
-  __TEXT.__objc_methlist: 0xd34
-  __TEXT.__objc_classname: 0x393
-  __TEXT.__objc_methname: 0x223f
-  __TEXT.__objc_methtype: 0xce0
-  __TEXT.__cstring: 0x523
-  __TEXT.__const: 0x10c
-  __TEXT.__gcc_except_tab: 0x1d8
-  __TEXT.__oslogstring: 0x6fe
-  __TEXT.__unwind_info: 0x318
-  __DATA_CONST.__auth_got: 0x2b8
-  __DATA_CONST.__got: 0x100
-  __DATA_CONST.__const: 0x340
-  __DATA_CONST.__cfstring: 0x7c0
-  __DATA_CONST.__objc_classlist: 0x48
-  __DATA_CONST.__objc_protolist: 0xb0
+13.4.9.0.0
+  __TEXT.__text: 0x2874
+  __TEXT.__auth_stubs: 0x200
+  __TEXT.__objc_stubs: 0x420
+  __TEXT.__objc_methlist: 0x3a4
+  __TEXT.__const: 0x64
+  __TEXT.__gcc_except_tab: 0x78
+  __TEXT.__cstring: 0xd0
+  __TEXT.__objc_methname: 0x632
+  __TEXT.__oslogstring: 0x14e
+  __TEXT.__objc_classname: 0xdf
+  __TEXT.__objc_methtype: 0x28a
+  __TEXT.__unwind_info: 0x158
+  __DATA_CONST.__auth_got: 0x110
+  __DATA_CONST.__got: 0x78
+  __DATA_CONST.__const: 0x170
+  __DATA_CONST.__cfstring: 0x100
+  __DATA_CONST.__objc_classlist: 0x30
+  __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_protorefs: 0x80
-  __DATA_CONST.__objc_superrefs: 0x28
-  __DATA_CONST.__objc_intobj: 0x48
-  __DATA.__objc_const: 0x2630
-  __DATA.__objc_selrefs: 0x898
-  __DATA.__objc_ivar: 0x114
-  __DATA.__objc_data: 0x2d0
-  __DATA.__data: 0x840
-  __DATA.__bss: 0xb0
+  __DATA_CONST.__objc_superrefs: 0x10
+  __DATA.__objc_const: 0x1060
+  __DATA.__objc_selrefs: 0x238
+  __DATA.__objc_ivar: 0x8
+  __DATA.__objc_data: 0x1e0
+  __DATA.__data: 0xc0
+  __DATA.__bss: 0x30
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/PrivateFrameworks/GameControllerFoundation.framework/Versions/A/GameControllerFoundation
+  - /System/Library/PrivateFrameworks/GameControllerIO.framework/Versions/A/GameControllerIO
   - /System/Library/PrivateFrameworks/HID.framework/Versions/A/HID
   - /usr/lib/libSystem.B.dylib
-  - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: DE708DA0-A592-34E2-8ED5-AB7C422C766C
-  Functions: 291
-  Symbols:   128
+  UUID: 1536E410-5901-3ABB-B118-D75F2C36DC78
+  Functions: 67
+  Symbols:   55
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
- _OBJC_CLASS_$_NSData
- _OBJC_CLASS_$_NSMutableArray
- _OBJC_CLASS_$_NSMutableDictionary
- _OBJC_CLASS_$_NSMutableString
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
- __os_log_impl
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
- _mach_absolute_time
- _mach_timebase_info
- _malloc_type_calloc
- _objc_alloc_init
- _objc_enumerationMutation
- _objc_opt_new
- _objc_retainAutoreleaseReturnValue
- _objc_retainBlock
- _objc_storeStrong
- _objc_storeWeak
- _os_variant_has_internal_diagnostics

```

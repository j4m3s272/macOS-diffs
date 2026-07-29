## XboxOneHIDServicePlugin

> `/System/Library/HIDPlugins/ServicePlugins/XboxOneHIDServicePlugin.plugin/Contents/MacOS/XboxOneHIDServicePlugin`

```diff

-13.3.1.0.0
-  __TEXT.__text: 0x79f4
-  __TEXT.__auth_stubs: 0x500
-  __TEXT.__objc_stubs: 0x1440
-  __TEXT.__init_offsets: 0x4
-  __TEXT.__objc_methlist: 0xc4c
-  __TEXT.__objc_classname: 0x2e6
-  __TEXT.__objc_methname: 0x21ab
-  __TEXT.__objc_methtype: 0xd16
-  __TEXT.__cstring: 0x52d
-  __TEXT.__const: 0x108
-  __TEXT.__gcc_except_tab: 0x188
-  __TEXT.__oslogstring: 0x795
-  __TEXT.__unwind_info: 0x2a0
-  __DATA_CONST.__auth_got: 0x298
-  __DATA_CONST.__got: 0xd8
-  __DATA_CONST.__const: 0x2b0
-  __DATA_CONST.__cfstring: 0x820
-  __DATA_CONST.__objc_classlist: 0x20
-  __DATA_CONST.__objc_protolist: 0xb0
+13.4.9.0.0
+  __TEXT.__text: 0x16c4
+  __TEXT.__auth_stubs: 0x160
+  __TEXT.__objc_stubs: 0x3c0
+  __TEXT.__objc_methlist: 0x284
+  __TEXT.__const: 0x60
+  __TEXT.__gcc_except_tab: 0x28
+  __TEXT.__cstring: 0xe2
+  __TEXT.__oslogstring: 0x1e5
+  __TEXT.__objc_methname: 0x687
+  __TEXT.__objc_classname: 0x32
+  __TEXT.__objc_methtype: 0x2c5
+  __TEXT.__unwind_info: 0xb0
+  __DATA_CONST.__auth_got: 0xc0
+  __DATA_CONST.__got: 0x30
+  __DATA_CONST.__const: 0x70
+  __DATA_CONST.__cfstring: 0x1a0
+  __DATA_CONST.__objc_classlist: 0x8
+  __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_protorefs: 0x80
-  __DATA_CONST.__objc_superrefs: 0x20
-  __DATA_CONST.__objc_intobj: 0xd8
+  __DATA_CONST.__objc_superrefs: 0x8
+  __DATA_CONST.__objc_intobj: 0x90
   __DATA_CONST.__objc_arraydata: 0x80
   __DATA_CONST.__objc_dictobj: 0xa0
-  __DATA.__objc_const: 0x1928
-  __DATA.__objc_selrefs: 0x868
-  __DATA.__objc_ivar: 0x12c
-  __DATA.__objc_data: 0x140
-  __DATA.__data: 0x840
-  __DATA.__bss: 0xb0
+  __DATA.__objc_const: 0x358
+  __DATA.__objc_selrefs: 0x238
+  __DATA.__objc_ivar: 0x20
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
-  UUID: 90A92EF2-3891-3800-83C0-F63ADB04D361
-  Functions: 258
-  Symbols:   124
+  UUID: 9A3034A8-21D2-3FF4-BE90-A4C7B64607D3
+  Functions: 22
+  Symbols:   41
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
- __dispatch_main_q
- __dispatch_source_type_timer
- __os_activity_create
- __os_activity_current
- __os_log_debug_impl
- __os_log_default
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

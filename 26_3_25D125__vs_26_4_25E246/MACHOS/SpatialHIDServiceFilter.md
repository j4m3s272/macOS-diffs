## SpatialHIDServiceFilter

> `/System/Library/HIDPlugins/ServiceFilters/SpatialHIDServiceFilter.plugin/Contents/MacOS/SpatialHIDServiceFilter`

```diff

-13.3.1.0.0
-  __TEXT.__text: 0x9154
-  __TEXT.__auth_stubs: 0x540
-  __TEXT.__objc_stubs: 0x14c0
-  __TEXT.__objc_methlist: 0xda4
-  __TEXT.__objc_classname: 0x2fb
-  __TEXT.__objc_methname: 0x22bd
-  __TEXT.__objc_methtype: 0xe4b
-  __TEXT.__cstring: 0x532
-  __TEXT.__const: 0xdd
-  __TEXT.__gcc_except_tab: 0x1b8
-  __TEXT.__oslogstring: 0xe08
-  __TEXT.__unwind_info: 0x2d8
-  __DATA_CONST.__auth_got: 0x2b8
-  __DATA_CONST.__got: 0xd8
-  __DATA_CONST.__const: 0x2b0
-  __DATA_CONST.__cfstring: 0x800
-  __DATA_CONST.__objc_classlist: 0x20
-  __DATA_CONST.__objc_protolist: 0xb8
+13.4.9.0.0
+  __TEXT.__text: 0x2b60
+  __TEXT.__auth_stubs: 0x280
+  __TEXT.__objc_stubs: 0x540
+  __TEXT.__objc_methlist: 0x3d8
+  __TEXT.__const: 0x40
+  __TEXT.__gcc_except_tab: 0x58
+  __TEXT.__cstring: 0x10e
+  __TEXT.__oslogstring: 0x91c
+  __TEXT.__objc_methname: 0x81a
+  __TEXT.__objc_classname: 0x6e
+  __TEXT.__objc_methtype: 0x796
+  __TEXT.__unwind_info: 0x100
+  __DATA_CONST.__auth_got: 0x150
+  __DATA_CONST.__got: 0x58
+  __DATA_CONST.__const: 0xd0
+  __DATA_CONST.__cfstring: 0x120
+  __DATA_CONST.__objc_classlist: 0x8
+  __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_protorefs: 0x80
-  __DATA_CONST.__objc_superrefs: 0x20
-  __DATA_CONST.__objc_intobj: 0x150
+  __DATA_CONST.__objc_superrefs: 0x8
+  __DATA_CONST.__objc_intobj: 0x108
   __DATA_CONST.__objc_arraydata: 0x40
   __DATA_CONST.__objc_dictobj: 0x28
-  __DATA.__objc_const: 0x1af0
-  __DATA.__objc_selrefs: 0x8d8
-  __DATA.__objc_ivar: 0x150
-  __DATA.__objc_data: 0x140
-  __DATA.__data: 0x8a0
-  __DATA.__bss: 0xa9
+  __DATA.__objc_const: 0x510
+  __DATA.__objc_selrefs: 0x2d0
+  __DATA.__objc_ivar: 0x44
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
-  UUID: 20C5D45A-B8EC-31FF-85BB-845139DC8BFB
-  Functions: 310
-  Symbols:   128
+  UUID: 7A71569B-5030-3F7A-BD00-5C9E62D6C503
+  Functions: 79
+  Symbols:   63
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
- _IOHIDEventAppendEvent
- _IOHIDEventCreateQuaternionOrientationEvent
- _IOHIDEventCreateVendorDefinedEvent
- _IOHIDEventSetEventFlags
- _IOHIDEventSetIntegerValue
- _IONotificationPortDestroy
- _IONotificationPortGetRunLoopSource
- _IORegisterForSystemPower
- _IORegistryEntryCreateCFProperty
- _IORegistryEntrySearchCFProperty
- _IOServiceClose
- _NSStringFromClass
- _OBJC_CLASS_$_HIDEvent
- _OBJC_CLASS_$_HIDUserDevice
- _OBJC_CLASS_$_NSData
- _OBJC_CLASS_$_NSMutableDictionary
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
- ___kCFBooleanFalse
- __dispatch_main_q
- __dispatch_source_type_timer
- __os_log_default
- _clock_gettime
- _dispatch_async
- _dispatch_queue_attr_make_with_qos_class
- _dispatch_queue_create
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
- _kCFAllocatorDefault
- _kCFRunLoopCommonModes
- _kdebug_trace
- _mach_absolute_time
- _mach_timebase_info
- _malloc_type_calloc
- _objc_alloc_init
- _objc_enumerationMutation
- _objc_retainAutoreleaseReturnValue
- _objc_retainBlock
- _objc_storeWeak
- _os_variant_has_internal_diagnostics

```

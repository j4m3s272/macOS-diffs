## libramrod.dylib

> `/usr/lib/libramrod.dylib`

```diff

-3476.0.46.0.0
-  __TEXT.__text: 0xf4184
-  __TEXT.__auth_stubs: 0x2c20
+3476.40.39.0.0
+  __TEXT.__text: 0xf4964
+  __TEXT.__auth_stubs: 0x2ca0
   __TEXT.__objc_methlist: 0x1a74
-  __TEXT.__cstring: 0x2da37
-  __TEXT.__const: 0x956f0
-  __TEXT.__gcc_except_tab: 0xb50
+  __TEXT.__cstring: 0x2d5f7
+  __TEXT.__const: 0x956d0
+  __TEXT.__gcc_except_tab: 0xb60
   __TEXT.__oslogstring: 0x3bf6
-  __TEXT.__unwind_info: 0x1ed8
+  __TEXT.__unwind_info: 0x1f18
   __TEXT.__eh_frame: 0x488
   __TEXT.__objc_classname: 0x299
-  __TEXT.__objc_methname: 0x3f45
-  __TEXT.__objc_methtype: 0xd5f
-  __TEXT.__objc_stubs: 0x3860
+  __TEXT.__objc_methname: 0x3fa4
+  __TEXT.__objc_methtype: 0xd54
+  __TEXT.__objc_stubs: 0x38e0
   __DATA_CONST.__got: 0x338
   __DATA_CONST.__const: 0x25c8
   __DATA_CONST.__objc_classlist: 0xe0
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1270
-  __DATA_CONST.__objc_arraydata: 0x550
-  __AUTH_CONST.__auth_got: 0x1628
-  __AUTH_CONST.__auth_ptr: 0xe0
-  __AUTH_CONST.__const: 0x20b0
-  __AUTH_CONST.__cfstring: 0xc780
+  __DATA_CONST.__objc_selrefs: 0x1290
+  __DATA_CONST.__objc_arraydata: 0x560
+  __AUTH_CONST.__auth_got: 0x1668
+  __AUTH_CONST.__auth_ptr: 0x100
+  __AUTH_CONST.__const: 0x20c0
+  __AUTH_CONST.__cfstring: 0xc9c0
   __AUTH_CONST.__objc_const: 0x2568
-  __AUTH_CONST.__objc_dictobj: 0x190
-  __AUTH_CONST.__objc_intobj: 0x1c8
+  __AUTH_CONST.__objc_dictobj: 0x1b8
+  __AUTH_CONST.__objc_intobj: 0x1e0
   __AUTH_CONST.__objc_arrayobj: 0x90
   __AUTH.__objc_data: 0x8c0
   __AUTH.__data: 0x228
   __DATA.__objc_classrefs: 0x168
   __DATA.__objc_superrefs: 0xc0
   __DATA.__objc_ivar: 0x198
-  __DATA.__data: 0x2278
-  __DATA.__bss: 0x820
+  __DATA.__data: 0x2280
+  __DATA.__bss: 0x848
   __DATA.__common: 0x21
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libpartition2_dynamic.dylib
   - /usr/lib/libutil.dylib
   - /usr/lib/libz.1.dylib
-  UUID: CF06266A-7E10-3F20-AB68-4B5A49D408AA
-  Functions: 3016
-  Symbols:   1964
+  - /usr/lib/updaters/libAppleTypeCRetimerUpdater.dylib
+  UUID: 8C1F5700-5D97-3A15-88F4-5C8C07AB08C9
+  Functions: 3028
+  Symbols:   1978
   CStrings:  0
 
Symbols:
+ _AppleTypeCRetimerUARPUpdaterCreate
+ _AppleTypeCRetimerUARPUpdaterDFUCheck
+ _AppleTypeCRetimerUARPUpdaterReset
+ _AppleTypeCRetimerUpdaterCreate
+ _AppleTypeCRetimerUpdaterDFUCheck
+ _AppleTypeCRetimerUpdaterReset
+ _IOUSBDeviceControllerSendCommand
+ __ramrod_reset_usbcretimer_legacy
+ __ramrod_reset_usbcretimer_uarp
+ _bus_speed_in_mbps_for_socket
+ _dispatch_assert_queue$V2
+ _dispatch_queue_attr_make_initially_inactive
+ _dispatch_queue_attr_make_with_autorelease_frequency
+ _dispatch_queue_create_with_target$V2
+ _has_non_restore_bundle_overrides
+ _if_indextoname
+ _mktemp
+ _objc_getAssociatedObject
+ _objc_setAssociatedObject
+ _ramrod_execute_config_set_log_output
+ _ramrod_getsockopt_int
+ _ramrod_message_plist_append
+ _ramrod_reset_usbcretimer
+ _ramrod_send_data_array
+ _ramrod_socket_set_nopush
+ _sendmsg
+ _set_usb_forced_off_bus
+ _stash_USB_debug_log
+ _usb_speed_in_mbps_for_service
- _CFRunLoopRemoveSource
- _CFRunLoopRunInMode
- _CFShow
- _IONotificationPortDestroy
- _IONotificationPortGetRunLoopSource
- _IOUSBDeviceControllerCreate
- ___tolower
- __ramrod_device_has_usbcretimer_callback
- __ramrod_kickstart_usbcretimer
- __ramrod_kickstart_usbcretimer_uarp
- _copy_main_usb_controller
- _enable_usbmux_debug_logging
- _get_main_usb_connection_speed_in_mbps
- _ramrod_message_plist_send
- _send

```

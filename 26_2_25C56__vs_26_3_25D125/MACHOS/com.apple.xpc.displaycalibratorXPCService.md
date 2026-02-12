## com.apple.xpc.displaycalibratorXPCService

> `/System/Library/CoreServices/Pro Display Calibrator.app/Contents/XPCServices/com.apple.xpc.displaycalibratorXPCService.xpc/Contents/MacOS/com.apple.xpc.displaycalibratorXPCService`

```diff

-211.25.0.0.0
-  __TEXT.__text: 0x63bc
-  __TEXT.__auth_stubs: 0x520
-  __TEXT.__const: 0x64
+212.24.0.0.0
+  __TEXT.__text: 0x7afc
+  __TEXT.__auth_stubs: 0x560
+  __TEXT.__objc_stubs: 0x20
+  __TEXT.__const: 0x9e
   __TEXT.__oslogstring: 0x4f1
-  __TEXT.__cstring: 0x72c
-  __TEXT.__unwind_info: 0x138
-  __DATA_CONST.__auth_got: 0x290
-  __DATA_CONST.__got: 0x48
-  __DATA_CONST.__const: 0x190
-  __DATA_CONST.__cfstring: 0xe0
+  __TEXT.__cstring: 0xad4
+  __TEXT.__objc_methname: 0x16
+  __TEXT.__unwind_info: 0x190
+  __DATA_CONST.__auth_got: 0x2b8
+  __DATA_CONST.__got: 0x68
+  __DATA_CONST.__auth_ptr: 0x8
+  __DATA_CONST.__const: 0x328
+  __DATA_CONST.__cfstring: 0x100
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA.__bss: 0x78
+  __DATA.__objc_selrefs: 0x8
+  __DATA.__data: 0x10
+  __DATA.__bss: 0xb0
   __DATA.__common: 0x4
   - /System/Library/Frameworks/CoreDisplay.framework/Versions/A/CoreDisplay
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/PrivateFrameworks/AmbientDisplay.framework/Versions/A/AmbientDisplay
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 1CB5A3FD-86A8-3C8D-9318-ED780FD781B0
-  Functions: 141
-  Symbols:   154
+  UUID: 9526AA6D-3F24-3EC8-98E9-3B017FED3FB7
+  Functions: 170
+  Symbols:   176
   CStrings:  0
 
Symbols:
+ _DisplayHID_CreateDeviceForContainerID
+ _DisplayHID_GetCalibrationInfo
+ _DisplayHID_GetCalibrationMode
+ _DisplayHID_GetCalibrationStatus
+ _DisplayHID_GetCommandStatus
+ _DisplayHID_GetReport
+ _DisplayHID_RegisterCallback
+ _DisplayHID_SetCalibrationInfo
+ _DisplayHID_SetCalibrationMode
+ _DisplayHID_SetReport
+ _DisplayHID_SetReportWithTimeout
+ _DisplayHID_UnregisterCallback
+ _OBJC_CLASS_$_NSString
+ ___chkstk_darwin
+ ___stderrp
+ ___stdoutp
+ _dispatch_get_specific
+ _dispatch_queue_set_specific
+ _dispatch_release
+ _fprintf
+ _kIOMasterPortDefault
+ _objc_msgSend

```

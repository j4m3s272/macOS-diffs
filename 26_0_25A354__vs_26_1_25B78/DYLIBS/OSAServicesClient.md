## OSAServicesClient

> `/System/Library/PrivateFrameworks/OSAServicesClient.framework/Versions/A/OSAServicesClient`

```diff

-927.0.2.0.0
-  __TEXT.__text: 0x4748
-  __TEXT.__auth_stubs: 0x2b0
+927.40.4.0.0
+  __TEXT.__text: 0x4798
+  __TEXT.__auth_stubs: 0x2c0
   __TEXT.__objc_methlist: 0x680
   __TEXT.__const: 0x78
   __TEXT.__gcc_except_tab: 0x54

   __DATA_CONST.__objc_selrefs: 0x3b0
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x48
-  __AUTH_CONST.__auth_got: 0x168
+  __AUTH_CONST.__auth_got: 0x170
+  __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x340
   __AUTH_CONST.__cfstring: 0x320
   __AUTH_CONST.__objc_const: 0x1208
   __DATA.__objc_ivar: 0x5c
   __DATA.__data: 0x300
-  __DATA.__bss: 0x10
+  __DATA.__bss: 0x18
   __DATA_DIRTY.__objc_data: 0x2d0
   __DATA_DIRTY.__bss: 0x60
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
+  - /System/Library/PrivateFrameworks/DeviceRecovery.framework/Versions/A/DeviceRecovery
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 9EAD5B23-780F-3ACA-B8CF-E153D7BAC2AA
+  UUID: DF7C8B6A-E4C6-36A2-9A60-4353CB0E734C
   Functions: 147
-  Symbols:   490
+  Symbols:   492
   CStrings:  0
 
Symbols:
+ _DREIsRunningInDeviceRecoveryEnvironment
+ queryKey:.forceIPC

```

## NetAuth

> `/System/Library/PrivateFrameworks/NetAuth.framework/Versions/A/NetAuth`

```diff

-183.3.1.0.0
-  __TEXT.__text: 0xb5f0
-  __TEXT.__auth_stubs: 0x480
-  __TEXT.__cstring: 0x340
-  __TEXT.__const: 0x138
-  __TEXT.__unwind_info: 0x288
-  __DATA_CONST.__got: 0x60
+183.4.4.0.0
+  __TEXT.__text: 0xb0fc
+  __TEXT.__auth_stubs: 0x460
+  __TEXT.__cstring: 0x595
+  __TEXT.__const: 0x148
+  __TEXT.__unwind_info: 0x260
+  __DATA_CONST.__got: 0x68
   __DATA_CONST.__const: 0x540
-  __AUTH_CONST.__auth_got: 0x240
-  __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x718
-  __AUTH_CONST.__cfstring: 0x340
+  __AUTH_CONST.__auth_got: 0x230
+  __AUTH_CONST.__auth_ptr: 0x10
+  __AUTH_CONST.__const: 0x778
+  __AUTH_CONST.__cfstring: 0x540
   __DATA.__bss: 0x3bc
-  __DATA.__common: 0x28
+  __DATA.__common: 0x30
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/PrivateFrameworks/login.framework/Versions/A/Frameworks/loginsupport.framework/Versions/A/loginsupport
   - /usr/lib/libSystem.B.dylib
-  UUID: 1AEB3F84-0E3C-3EE1-8752-ECD2DCA06327
-  Functions: 232
-  Symbols:   436
+  UUID: C9B294F3-C37B-3729-9493-10DCBE2362A6
+  Functions: 216
+  Symbols:   422
   CStrings:  0
 
Symbols:
+ _CFDictionaryCreate
+ _NAAA_AccountUpdater_AlreadyUpdated
+ _NAAA_AccountUpdater_UpdateAccount
+ _NAAccountUpdated
+ _NAUA_VerifyMountPoint
+ _NAUpdateAccount
+ _NAVerifyMountPoint
+ ___NAVerifyMountPoint_block_invoke
+ ___NAVerifyMountPoint_block_invoke_2
+ __block_descriptor_tmp.30
+ __block_descriptor_tmp.33
+ __block_descriptor_tmp.46
+ _kCFTypeDictionaryKeyCallBacks
+ _kNADLFlagServerMarkers
- _CFURLCreateWithBytes
- _CFUUIDCreateFromUUIDBytes
- _DBLoggingStop
- _NAAA_reply_GetCredentials_CloseSession
- _NAAA_reply_GetCredentials_OpenSession
- _NAAA_reply_GetCredentials_ReportError
- _NAAA_reply_GetCredentials_ShowProgress
- _NAAA_reply_MountURL
- _NAAA_reply_MountURLCancel
- _NAAA_reply_Proxy_CloseSession
- _NAAA_reply_Proxy_EnumerateShares
- _NAAA_reply_Proxy_Mount
- _NAAA_reply_Proxy_OpenSession
- _NAConnectionGetTypeID
- _NADBLoggingControllerStop
- _NAUA_reply_AuthCredentialsGetCredentials
- _NAUA_reply_ChangePasswordGetCredentials
- _NAUA_reply_DisplayErrorInfo
- _NAUA_reply_GetGenericCredentials
- _NAUA_reply_GetInternetCredentials
- _NAUA_reply_GetKnownServerMarker
- _NAUA_reply_ProgressDisplay
- _NAUA_reply_SharePickerGetSelectedShares
- _NAUA_reply_ShouldConnectDisplayWithOptions
- _NAUA_reply_VolumePasswordGetCredentials
- _NAUUIDCreateFromBytes
- _URLCreateFromBytesAndLength

```

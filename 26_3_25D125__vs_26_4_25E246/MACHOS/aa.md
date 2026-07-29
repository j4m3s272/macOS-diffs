## aa

> `/usr/bin/aa`

```diff

-443.0.1.0.0
-  __TEXT.__text: 0x11300
-  __TEXT.__auth_stubs: 0xcc0
-  __TEXT.__cstring: 0x61d5
-  __TEXT.__const: 0xf8
+450.100.4.0.0
+  __TEXT.__text: 0x11704
+  __TEXT.__auth_stubs: 0xd80
+  __TEXT.__cstring: 0x64b1
+  __TEXT.__const: 0xd8
   __TEXT.__oslogstring: 0x31
-  __TEXT.__unwind_info: 0x270
-  __DATA_CONST.__auth_got: 0x660
+  __TEXT.__unwind_info: 0x2a8
+  __DATA_CONST.__auth_got: 0x6c0
   __DATA_CONST.__got: 0x40
   __DATA_CONST.__auth_ptr: 0x20
   __DATA_CONST.__const: 0x210
   __DATA.__bss: 0x1
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
+  - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /usr/lib/libAppleArchive.dylib
   - /usr/lib/libParallelCompression.dylib
   - /usr/lib/libSystem.B.dylib
-  UUID: 976C97AC-3966-3111-B9E2-6CC4629A3AC7
-  Functions: 154
-  Symbols:   215
+  UUID: 4C43F781-574B-3630-91A1-8ECBE2C00327
+  Functions: 191
+  Symbols:   227
   CStrings:  0
 
Symbols:
+ _AAExtractArchiveOutputStreamSetQuarantine
+ _CFDataCreate
+ _CFDataGetBytes
+ _CFDataGetLength
+ _CFErrorCopyDescription
+ _CFStringGetCString
+ _SecCertificateCopyKey
+ _SecCertificateCreateWithData
+ _SecKeyCopyExternalRepresentation
+ _SecPolicyCreateSSL
+ _SecTrustCreateWithCertificates
+ _SecTrustEvaluateWithError

```

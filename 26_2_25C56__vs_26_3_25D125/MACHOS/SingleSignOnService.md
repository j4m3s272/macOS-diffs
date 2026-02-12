## SingleSignOnService

> `/System/Library/PrivateFrameworks/ConfigurationProfiles.framework/XPCServices/SingleSignOnService.xpc/Contents/MacOS/SingleSignOnService`

```diff

-1881.60.2.0.0
-  __TEXT.__text: 0xc9dc
-  __TEXT.__auth_stubs: 0x6b0
-  __TEXT.__objc_stubs: 0xec0
+1881.80.2.0.0
+  __TEXT.__text: 0xef18
+  __TEXT.__auth_stubs: 0x860
+  __TEXT.__objc_stubs: 0xf00
   __TEXT.__objc_methlist: 0x74
-  __TEXT.__gcc_except_tab: 0x15cc
-  __TEXT.__cstring: 0x1f1c
+  __TEXT.__gcc_except_tab: 0x1be4
+  __TEXT.__cstring: 0x2649
   __TEXT.__const: 0x30
-  __TEXT.__objc_methname: 0x989
+  __TEXT.__objc_methname: 0x9a2
   __TEXT.__objc_classname: 0x2a
   __TEXT.__objc_methtype: 0x89
   __TEXT.__oslogstring: 0xe
-  __TEXT.__unwind_info: 0x4d0
-  __DATA_CONST.__auth_got: 0x370
-  __DATA_CONST.__got: 0x1a8
-  __DATA_CONST.__const: 0x500
-  __DATA_CONST.__cfstring: 0x2340
+  __TEXT.__unwind_info: 0x5b0
+  __DATA_CONST.__auth_got: 0x448
+  __DATA_CONST.__got: 0x218
+  __DATA_CONST.__const: 0x510
+  __DATA_CONST.__cfstring: 0x2960
   __DATA_CONST.__objc_classlist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x8
-  __DATA_CONST.__objc_arraydata: 0x1b0
-  __DATA_CONST.__objc_arrayobj: 0xc0
+  __DATA_CONST.__objc_arraydata: 0x200
+  __DATA_CONST.__objc_arrayobj: 0x108
+  __DATA_CONST.__objc_intobj: 0x18
   __DATA_CONST.__objc_dictobj: 0x28
   __DATA.__objc_const: 0x90
-  __DATA.__objc_selrefs: 0x3e0
+  __DATA.__objc_selrefs: 0x3f0
   __DATA.__objc_data: 0x50
   __DATA.__data: 0x5
   __DATA.__bss: 0x208

   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/PrivateFrameworks/AppSSO.framework/Versions/A/AppSSO
   - /System/Library/PrivateFrameworks/ConfigurationProfiles.framework/Versions/A/ConfigurationProfiles
+  - /System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: A9926468-F78A-3BBA-9282-0CACE1735DEC
-  Functions: 200
-  Symbols:   173
+  UUID: 084E2BDD-D0DE-39AD-8D99-1B7A2D6ABFD5
+  Functions: 231
+  Symbols:   215
   CStrings:  0
 
Symbols:
+ _CFArrayGetCount
+ _CFArrayGetTypeID
+ _CFArrayGetValueAtIndex
+ _CFDictionaryCreateMutable
+ _CFDictionaryGetValue
+ _CFDictionarySetValue
+ _CFEqual
+ _NSDataWithHex
+ _OBJC_CLASS_$_NSConstantIntegerNumber
+ _SecCertificateCopyKey
+ _SecCertificateCopyNormalizedIssuerSequence
+ _SecCertificateCopySerialNumberData
+ _SecCertificateCopySubjectSummary
+ _SecCertificateGetTypeID
+ _SecCopyErrorMessageString
+ _SecIdentityCopyCertificate
+ _SecIdentityCopyPrivateKey
+ _SecIdentityCreateWithCertificate
+ _SecIdentityGetTypeID
+ _SecItemCopyMatching
+ _SecItemImport
+ _SecKeyCopyAttributes
+ _SecKeyGetTypeID
+ _SecKeychainGetTypeID
+ _SecKeychainItemCopyFromPersistentReference
+ _SecKeychainItemCopyKeychain
+ _SecKeychainItemCreatePersistentReference
+ ___NSArray0__struct
+ _getuid
+ _kCFTypeDictionaryKeyCallBacks
+ _kCFTypeDictionaryValueCallBacks
+ _kSecAttrIssuer
+ _kSecAttrKeyType
+ _kSecAttrKeyTypeECSECPrimeRandom
+ _kSecAttrSerialNumber
+ _kSecClass
+ _kSecClassCertificate
+ _kSecMatchLimit
+ _kSecMatchLimitAll
+ _kSecMatchSearchList
+ _kSecReturnRef
+ _kSecUseKeychain

```

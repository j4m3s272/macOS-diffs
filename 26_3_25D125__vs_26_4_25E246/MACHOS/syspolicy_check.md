## syspolicy_check

> `/usr/bin/syspolicy_check`

```diff

-726.80.2.0.0
-  __TEXT.__text: 0x154d8
-  __TEXT.__auth_stubs: 0xca0
-  __TEXT.__objc_stubs: 0xfe0
-  __TEXT.__objc_methlist: 0x674
+726.100.65.0.0
+  __TEXT.__text: 0x15f08
+  __TEXT.__auth_stubs: 0xd30
+  __TEXT.__objc_stubs: 0x11e0
+  __TEXT.__objc_methlist: 0x68c
   __TEXT.__const: 0xae2
-  __TEXT.__cstring: 0x3b86
+  __TEXT.__cstring: 0x40f6
   __TEXT.__oslogstring: 0xabe
-  __TEXT.__gcc_except_tab: 0x2c0
-  __TEXT.__objc_methname: 0x16dd
-  __TEXT.__objc_classname: 0x9c
-  __TEXT.__objc_methtype: 0x232
+  __TEXT.__gcc_except_tab: 0x28c
+  __TEXT.__objc_methname: 0x17a8
+  __TEXT.__objc_classname: 0xa9
+  __TEXT.__objc_methtype: 0x241
   __TEXT.__swift5_typeref: 0x204
   __TEXT.__swift5_reflstr: 0x54
   __TEXT.__swift5_assocty: 0x18

   __TEXT.__swift5_proto: 0x74
   __TEXT.__swift5_types: 0x24
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__unwind_info: 0x4e0
+  __TEXT.__unwind_info: 0x530
   __TEXT.__eh_frame: 0x258
-  __DATA_CONST.__auth_got: 0x668
-  __DATA_CONST.__got: 0x320
+  __DATA_CONST.__auth_got: 0x6b0
+  __DATA_CONST.__got: 0x338
   __DATA_CONST.__auth_ptr: 0x188
-  __DATA_CONST.__const: 0x698
-  __DATA_CONST.__cfstring: 0x1e20
+  __DATA_CONST.__const: 0x6a0
+  __DATA_CONST.__cfstring: 0x2200
   __DATA_CONST.__objc_classlist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x30
   __DATA_CONST.__objc_intobj: 0x48
-  __DATA_CONST.__objc_arraydata: 0x3c8
+  __DATA_CONST.__objc_arraydata: 0x428
   __DATA_CONST.__objc_arrayobj: 0x138
+  __DATA_CONST.__objc_dictobj: 0xf0
   __DATA_CONST.__objc_dupclass: 0x40
-  __DATA_CONST.__objc_dictobj: 0xc8
   __DATA.__objc_const: 0x12b0
-  __DATA.__objc_selrefs: 0x640
+  __DATA.__objc_selrefs: 0x690
   __DATA.__objc_ivar: 0x11c
   __DATA.__objc_data: 0x430
   __DATA.__data: 0x328

   - /System/Library/PrivateFrameworks/yara.framework/Versions/A/yara
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
+  - /usr/lib/libbsm.0.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libmis.dylib
   - /usr/lib/libobjc.A.dylib

   - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftQuartzCore.dylib
+  - /usr/lib/swift/libswiftSpatial.dylib
   - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_DarwinFoundation2.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 87E28B33-1772-398F-A76E-B17A4E4F17FE
-  Functions: 467
-  Symbols:   384
+  UUID: E9695DC5-A6B0-3826-AE06-74B1B43C6B2E
+  Functions: 482
+  Symbols:   398
   CStrings:  0
 
Symbols:
+ _CFArrayGetCount
+ _CFArrayGetValueAtIndex
+ _CMSDecoderCopyContent
+ _CMSDecoderCreate
+ _CMSDecoderFinalizeMessage
+ _CMSDecoderUpdateMessage
+ _OBJC_CLASS_$_NSMutableString
+ _OBJC_CLASS_$_NSPropertyListSerialization
+ _SecCertificateCopyCommonName
+ _SecCertificateCopyData
+ _SecCertificateCopySerialNumberData
+ _SecCertificateCreateWithData
+ __swift_FORCE_LOAD_$_swiftSpatial
+ _kSecCodeInfoCertificates

```

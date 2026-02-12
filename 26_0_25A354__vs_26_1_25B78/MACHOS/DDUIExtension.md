## DDUIExtension

> `/System/Library/ExtensionKit/Extensions/DDUIExtension.appex/Contents/MacOS/DDUIExtension`

```diff

-2093.10.1.1.3
+2094.20.72.2.1
   __TEXT.__text: 0x29c
   __TEXT.__auth_stubs: 0x90
   __TEXT.__const: 0xd2

   __DATA_CONST.__auth_got: 0x48
   __DATA_CONST.__got: 0x20
   __DATA_CONST.__auth_ptr: 0x68
-  __DATA_CONST.__const: 0xb0
+  __DATA_CONST.__const: 0xb8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA.__data: 0x20
   __DATA.__bss: 0x100

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/swift/libswiftAccelerate.dylib
+  - /usr/lib/swift/libswiftCompression.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreAudio.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 42821BD6-8B7A-3593-AB7A-4510819F9CCD
+  UUID: 6B3CAC51-2D1F-39CD-BBB4-F9D884E9458D
   Functions: 12
-  Symbols:   28
+  Symbols:   29
   CStrings:  0
 
Symbols:
+ __swift_FORCE_LOAD_$_swiftCompression

```

## filevaultd

> `/usr/libexec/filevaultd`

```diff

-3.0.0.0.0
-  __TEXT.__text: 0x2988
-  __TEXT.__auth_stubs: 0x570
+8.40.1.0.0
+  __TEXT.__text: 0x29f8
+  __TEXT.__auth_stubs: 0x5a0
   __TEXT.__objc_methlist: 0x174
-  __TEXT.__const: 0x288
+  __TEXT.__const: 0x2b8
   __TEXT.__cstring: 0x1e5
   __TEXT.__swift5_entry: 0x8
   __TEXT.__constg_swiftt: 0x138

   __TEXT.__objc_classname: 0x1f
   __TEXT.__objc_methtype: 0xe9
   __TEXT.__unwind_info: 0x170
-  __TEXT.__eh_frame: 0xa8
-  __DATA_CONST.__auth_got: 0x2b8
+  __TEXT.__eh_frame: 0xb0
+  __DATA_CONST.__auth_got: 0x2d0
   __DATA_CONST.__got: 0x68
   __DATA_CONST.__auth_ptr: 0xe8
   __DATA_CONST.__const: 0x200

   __DATA.__data: 0x230
   __DATA.__common: 0x60
   __DATA.__bss: 0x280
+  - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/PrivateFrameworks/ArgumentParserInternal.framework/Versions/A/ArgumentParserInternal
   - /System/Library/PrivateFrameworks/BackgroundSystemTasks.framework/Versions/A/BackgroundSystemTasks

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswift_DarwinFoundation3.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 19F05CF6-A70A-342B-A550-D07B117BEE91
+  UUID: E05B0536-4FB1-3EE4-BBF0-6A41FDE339E4
   Functions: 89
-  Symbols:   150
+  Symbols:   153
   CStrings:  0
 
Symbols:
+ _$s6Darwin7SIG_DFLys5Int32VXCSgvg
+ _CFRunLoopRun
+ _signal
+ _swift_setDeallocating
- _dispatch_main

```

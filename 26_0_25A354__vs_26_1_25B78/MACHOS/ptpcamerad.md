## ptpcamerad

> `/usr/libexec/ptpcamerad`

```diff

-2019.0.0.0.0
-  __TEXT.__text: 0x2a6ec
-  __TEXT.__auth_stubs: 0x980
-  __TEXT.__objc_stubs: 0x3fe0
-  __TEXT.__objc_methlist: 0x26bc
-  __TEXT.__objc_methname: 0x5d88
-  __TEXT.__cstring: 0x5217
-  __TEXT.__objc_classname: 0x204
-  __TEXT.__objc_methtype: 0xa25
-  __TEXT.__const: 0x90
+2020.1.6.0.0
+  __TEXT.__text: 0x1f8c4
+  __TEXT.__auth_stubs: 0x940
+  __TEXT.__objc_stubs: 0x3a20
+  __TEXT.__objc_methlist: 0x171c
+  __TEXT.__const: 0x78
+  __TEXT.__objc_methname: 0x45e5
+  __TEXT.__cstring: 0x1a96
   __TEXT.__oslogstring: 0x1cf
+  __TEXT.__objc_classname: 0x131
+  __TEXT.__objc_methtype: 0x795
   __TEXT.__gcc_except_tab: 0x2fc
   __TEXT.__ustring: 0xf0
-  __TEXT.__info_plist: 0x51a
-  __TEXT.__unwind_info: 0x6a0
-  __DATA_CONST.__auth_got: 0x4d0
-  __DATA_CONST.__got: 0x258
-  __DATA_CONST.__const: 0x6a0
-  __DATA_CONST.__cfstring: 0x5d80
-  __DATA_CONST.__objc_classlist: 0x98
+  __TEXT.__info_plist: 0x521
+  __TEXT.__unwind_info: 0x470
+  __DATA_CONST.__auth_got: 0x4b0
+  __DATA_CONST.__got: 0x2b0
+  __DATA_CONST.__const: 0x3f8
+  __DATA_CONST.__cfstring: 0x2800
+  __DATA_CONST.__objc_classlist: 0x48
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_superrefs: 0x98
+  __DATA_CONST.__objc_superrefs: 0x48
   __DATA_CONST.__objc_intobj: 0xc0
   __DATA_CONST.__objc_arraydata: 0x20
   __DATA_CONST.__objc_arrayobj: 0x48
-  __DATA.__objc_const: 0x3450
-  __DATA.__objc_selrefs: 0x19d0
-  __DATA.__objc_ivar: 0x354
-  __DATA.__objc_data: 0x5f0
+  __DATA.__objc_const: 0x1e50
+  __DATA.__objc_selrefs: 0x13b0
+  __DATA.__objc_ivar: 0x1cc
+  __DATA.__objc_data: 0x2d0
   __DATA.__data: 0x1e0
   __DATA.__bss: 0x48
   __DATA.__common: 0x18

   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
-  - /System/Library/Frameworks/ImageCaptureCore.framework/Versions/A/ImageCaptureCore
   - /System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/Frameworks/UniformTypeIdentifiers.framework/Versions/A/UniformTypeIdentifiers
   - /System/Library/PrivateFrameworks/AppSupport.framework/Versions/A/AppSupport
+  - /System/Library/PrivateFrameworks/ImageCaptureDevices.framework/Versions/A/ImageCaptureDevices
   - /System/Library/PrivateFrameworks/MMCS.framework/Versions/A/MMCS
   - /System/Library/PrivateFrameworks/PhotosFormats.framework/Versions/A/PhotosFormats
   - /System/Library/PrivateFrameworks/RemoteServiceDiscovery.framework/Versions/A/RemoteServiceDiscovery
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: AEC92B1F-0ED5-33F1-BDB0-66568C1EC343
-  Functions: 902
-  Symbols:   242
+  UUID: 8AE297CB-8033-3C54-84FE-81D63E4B0158
+  Functions: 540
+  Symbols:   249
   CStrings:  0
 
Symbols:
+ _CopyArrayOfHandlesFromBufferMaxSize
+ _CopyArrayOfUnsignedShortsFromBufferMaxSize
+ _CopyUnicodeStringFromBuffer
+ _CopyUnicodeStringWithLengthByteFromBuffer
+ _ICTimeIntervalSince1970FromPTPString
+ _OBJC_CLASS_$_PTPCancelPacket
+ _OBJC_CLASS_$_PTPDataPacket
+ _OBJC_CLASS_$_PTPDeviceInfoDataset
+ _OBJC_CLASS_$_PTPDevicePropDescDataset
+ _OBJC_CLASS_$_PTPEventPacket
+ _OBJC_CLASS_$_PTPObjectInfoDataset
+ _OBJC_CLASS_$_PTPOperationRequestPacket
+ _OBJC_CLASS_$_PTPOperationResponsePacket
+ _OBJC_CLASS_$_PTPStorageInfoDataset
+ _OBJC_CLASS_$_PTPWrappedBytes
+ _ReadUInt16
+ _ReadUInt32
+ _ReadUInt64
+ _WriteUnicodeStringWithLengthByteToBuffer
+ __gPTPDefaultTimeOutInSeconds
+ __gPTPEventBufferSize
+ __gPTPHostDataBufferSize
- _CFStringConvertEncodingToNSStringEncoding
- _OBJC_CLASS_$_NSMutableString
- ___stderrp
- _close
- _fprintf
- _lseek
- _malloc_type_realloc
- _open
- _pread
- _pwrite
- _strncpy
- _strstr
- _syslog$DARWIN_EXTSN
- _unlink
- _write

```

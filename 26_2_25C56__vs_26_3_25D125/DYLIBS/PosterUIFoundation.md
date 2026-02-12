## PosterUIFoundation

> `/System/iOSSupport/System/Library/PrivateFrameworks/PosterUIFoundation.framework/Versions/A/PosterUIFoundation`

```diff

-304.2.6.0.0
-  __TEXT.__text: 0x91818
-  __TEXT.__auth_stubs: 0x1b80
-  __TEXT.__objc_methlist: 0xa8e4
-  __TEXT.__const: 0xc04
-  __TEXT.__oslogstring: 0x36d1
-  __TEXT.__cstring: 0x6032
-  __TEXT.__gcc_except_tab: 0x1624
-  __TEXT.__dlopen_cstrs: 0x152
+304.3.7.0.0
+  __TEXT.__text: 0x92618
+  __TEXT.__auth_stubs: 0x1bb0
+  __TEXT.__objc_methlist: 0xa914
+  __TEXT.__const: 0xc24
+  __TEXT.__oslogstring: 0x3751
+  __TEXT.__cstring: 0x6092
+  __TEXT.__gcc_except_tab: 0x17fc
+  __TEXT.__dlopen_cstrs: 0x1b4
   __TEXT.__swift5_typeref: 0x502
   __TEXT.__constg_swiftt: 0x1d4
   __TEXT.__swift5_reflstr: 0xc5

   __TEXT.__swift5_proto: 0x24
   __TEXT.__swift5_types: 0x24
   __TEXT.__swift5_capture: 0x10
-  __TEXT.__unwind_info: 0x2710
+  __TEXT.__unwind_info: 0x2768
   __TEXT.__objc_classname: 0x1813
-  __TEXT.__objc_methname: 0x19305
-  __TEXT.__objc_methtype: 0x3e83
-  __TEXT.__objc_stubs: 0x11600
-  __DATA_CONST.__got: 0xe20
-  __DATA_CONST.__const: 0x2648
+  __TEXT.__objc_methname: 0x19360
+  __TEXT.__objc_methtype: 0x3e9f
+  __TEXT.__objc_stubs: 0x11620
+  __DATA_CONST.__got: 0xe48
+  __DATA_CONST.__const: 0x2680
   __DATA_CONST.__objc_classlist: 0x4e8
   __DATA_CONST.__objc_catlist: 0xc0
   __DATA_CONST.__objc_protolist: 0x1c0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5810
+  __DATA_CONST.__objc_selrefs: 0x5830
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x410
   __DATA_CONST.__objc_arraydata: 0x1b0
-  __AUTH_CONST.__auth_got: 0xdd0
+  __AUTH_CONST.__auth_got: 0xde8
   __AUTH_CONST.__auth_ptr: 0x1c8
-  __AUTH_CONST.__const: 0xf80
+  __AUTH_CONST.__const: 0xfa0
   __AUTH_CONST.__cfstring: 0x70c0
-  __AUTH_CONST.__objc_const: 0x1e580
+  __AUTH_CONST.__objc_const: 0x1e590
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_intobj: 0x318
   __AUTH_CONST.__objc_doubleobj: 0x2b0
   __AUTH_CONST.__objc_arrayobj: 0xa8
+  __AUTH_CONST.__objc_floatobj: 0x10
   __AUTH.__objc_data: 0x2370
   __AUTH.__data: 0x110
   __DATA.__objc_ivar: 0xbd4
   __DATA.__data: 0x1720
-  __DATA.__bss: 0x7f0
+  __DATA.__bss: 0x810
   __DATA.__common: 0x18
   __DATA_DIRTY.__objc_data: 0xd70
   __DATA_DIRTY.__bss: 0xe0

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: EDFA410F-8DF4-3E55-9C2A-310822624B3C
-  Functions: 3945
-  Symbols:   10375
+  UUID: 171FA457-CE7A-3FD1-92A0-74FDE5CE1569
+  Functions: 3963
+  Symbols:   10415
   CStrings:  0
 
Symbols:
+ +[PUIImageOnDiskFormat jpg]
+ +[PUIPosterSnapshotBundlePredicate predicateMatchingSnapshotDefinition:]
+ -[PUIImageEncoder readImageOrientation]
+ -[PUIImageEncoder saveImage:orientation:error:]
+ -[PUIImageEncoder saveImage:orientation:error:].cold.1
+ PosterUIFoundationLibraryCore.frameworkLibrary
+ _CGImagePropertyOrientationForUIImageOrientation
+ _CGImageSourceCopyPropertiesAtIndex
+ _NSURLContentModificationDateKey
+ _OBJC_CLASS_$_NSConstantFloatNumber
+ _PosterUIFoundationLibrary
+ _UIImageOrientationForCGImagePropertyOrientation
+ _UTTypeJPEG
+ __57-[PUIPosterSnapshotFilesystemCache _prepareSnapshotCache]_block_invoke.110
+ __57-[PUIPosterSnapshotFilesystemCache _prepareSnapshotCache]_block_invoke.111
+ __57-[PUIPosterSnapshotFilesystemCache _prepareSnapshotCache]_block_invoke.cold.1
+ ___PosterUIFoundationLibraryCore_block_invoke
+ ___block_descriptor_32_e25_q24?0"NSURL"8"NSURL"16l
+ ___getPUIIOSurfaceFromCGImageSymbolLoc_block_invoke
+ ___getPUIImageEncoderErrorDomainSymbolLoc_block_invoke
+ ___getPUIImageOnDiskFormatClass_block_invoke
+ __block_literal_global.114
+ __getPUIImageOnDiskFormatClass_block_invoke.cold.1
+ _audit_stringPosterUIFoundation
+ _dlerror
+ _dlsym
+ _getPUIImageEncoderErrorDomain
+ _kCGImageDestinationLossyCompressionQuality
+ _kCGImagePropertyJPEGDictionary
+ _kCGImagePropertyOrientation
+ _objc_msgSend$readImageOrientation
+ _objc_msgSend$saveImage:orientation:error:
+ _soft_PUIIOSurfaceFromCGImage
+ getPUIIOSurfaceFromCGImageSymbolLoc.ptr
+ getPUIImageEncoderErrorDomain.cold.1
+ getPUIImageEncoderErrorDomainSymbolLoc.ptr
+ getPUIImageOnDiskFormatClass.softClass
+ soft_PUIIOSurfaceFromCGImage.cold.1
- -[PUIImageEncoder saveImage:error:].cold.1
- _objc_msgSend$saveImage:error:

```

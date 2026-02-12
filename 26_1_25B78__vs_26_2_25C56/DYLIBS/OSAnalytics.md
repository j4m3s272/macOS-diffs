## OSAnalytics

> `/System/Library/PrivateFrameworks/OSAnalytics.framework/Versions/A/OSAnalytics`

```diff

-927.40.4.0.0
-  __TEXT.__text: 0x48a30
-  __TEXT.__auth_stubs: 0x1770
-  __TEXT.__objc_methlist: 0x1bc8
-  __TEXT.__oslogstring: 0x363c
-  __TEXT.__cstring: 0x8e16
-  __TEXT.__const: 0x6e0
-  __TEXT.__gcc_except_tab: 0x1134
+927.60.6.0.0
+  __TEXT.__text: 0x4c30c
+  __TEXT.__auth_stubs: 0x1930
+  __TEXT.__objc_methlist: 0x1c48
+  __TEXT.__oslogstring: 0x38bc
+  __TEXT.__cstring: 0x8f4e
+  __TEXT.__const: 0x718
+  __TEXT.__gcc_except_tab: 0x10f8
   __TEXT.__dlopen_cstrs: 0x1a9
+  __TEXT.__swift5_typeref: 0xea
+  __TEXT.__swift5_capture: 0x80
   __TEXT.__constg_swiftt: 0x130
-  __TEXT.__swift5_typeref: 0x7e
   __TEXT.__swift5_fieldmd: 0x64
   __TEXT.__swift5_types: 0xc
   __TEXT.__swift5_reflstr: 0x18
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__unwind_info: 0xc08
-  __TEXT.__eh_frame: 0x170
+  __TEXT.__unwind_info: 0xd30
+  __TEXT.__eh_frame: 0x348
   __TEXT.__objc_classname: 0x318
-  __TEXT.__objc_methname: 0x4f79
+  __TEXT.__objc_methname: 0x50ac
   __TEXT.__objc_methtype: 0xbe1
-  __TEXT.__objc_stubs: 0x4620
-  __DATA_CONST.__got: 0x3f8
+  __TEXT.__objc_stubs: 0x4700
+  __DATA_CONST.__got: 0x438
   __DATA_CONST.__const: 0x8b8
-  __DATA_CONST.__objc_classlist: 0x100
+  __DATA_CONST.__objc_classlist: 0x108
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x15a8
+  __DATA_CONST.__objc_selrefs: 0x1608
   __DATA_CONST.__objc_superrefs: 0x98
-  __DATA_CONST.__objc_arraydata: 0x8e0
-  __AUTH_CONST.__auth_got: 0xbc8
-  __AUTH_CONST.__auth_ptr: 0x60
-  __AUTH_CONST.__const: 0xef1
-  __AUTH_CONST.__cfstring: 0x98a0
-  __AUTH_CONST.__objc_const: 0x38b8
+  __DATA_CONST.__objc_arraydata: 0x900
+  __AUTH_CONST.__auth_got: 0xca8
+  __AUTH_CONST.__auth_ptr: 0x80
+  __AUTH_CONST.__const: 0x10b0
+  __AUTH_CONST.__cfstring: 0x9960
+  __AUTH_CONST.__objc_const: 0x3900
   __AUTH_CONST.__objc_intobj: 0x4b0
-  __AUTH_CONST.__objc_dictobj: 0x4d8
+  __AUTH_CONST.__objc_dictobj: 0x528
   __AUTH_CONST.__objc_arrayobj: 0xd8
-  __AUTH.__objc_data: 0x90
+  __AUTH.__objc_data: 0x100
+  __AUTH.__data: 0x28
   __DATA.__objc_ivar: 0x2cc
-  __DATA.__data: 0x1d8
+  __DATA.__data: 0x218
   __DATA.__bss: 0x1d0
   __DATA_DIRTY.__objc_data: 0x9e0
   __DATA_DIRTY.__data: 0x168

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 2C1C1A80-239F-371F-BE09-A2FD6B6199F9
-  Functions: 1141
-  Symbols:   2869
+  UUID: A09F848D-13DC-359B-9542-4B41EE57B954
+  Functions: 1226
+  Symbols:   2927
   CStrings:  0
 
Symbols:
+ +[OSASystemConfiguration(optIn) boolValueForCRSSetting:].cold.4
+ +[OSATasking applyTasking:taskId:fromBlob:].cold.2
+ +[OSATasking installCATasking:withId:untasked:]
+ +[OSATasking installCATasking:withId:untasked:].cold.1
+ +[OSATasking installCATasking:withId:untasked:].cold.2
+ +[OSATasking installCATasking:withId:untasked:].cold.3
+ +[OSATasking installCATasking:withId:untasked:].cold.4
+ +[OSATasking installCATasking:withId:untasked:].cold.5
+ +[OSATasking installCATasking:withId:untasked:].cold.6
+ +[OSATasking proxyTasking:taskId:usingConfig:fromBlob:].cold.1
+ _NSTemporaryDirectory
+ _OBJC_CLASS_$_FileUtils
+ _OBJC_METACLASS_$_FileUtils
+ __Block_copy
+ __Block_release
+ __CLASS_METHODS_FileUtils
+ __DATA_FileUtils
+ __INSTANCE_METHODS_FileUtils
+ __METACLASS_DATA_FileUtils
+ ___swift_destroy_boxed_opaque_existential_0
+ ___swift_destroy_boxed_opaque_existential_1
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ _block_copy_helper
+ _block_descriptor
+ _block_destroy_helper
+ _objc_msgSend$URLByAppendingPathComponent:
+ _objc_msgSend$floatValue
+ _objc_msgSend$installCATasking:withId:untasked:
+ _objc_msgSend$moveItemAtURL:toURL:error:
+ _objc_msgSend$setXattrWithName:value:at:
+ _objc_msgSend$temporaryFileWithPrefix:fd:
+ _objc_msgSend$writeToURL:atomically:
+ _objc_msgSend$writeToURL:options:error:
+ _strcpy
+ _swift_deallocObject
+ _swift_getObjCClassFromMetadata
+ _swift_getObjCClassMetadata
+ _swift_getTypeByMangledNameInContextInMetadataState2
+ _swift_isEscapingClosureAtFileLocation
+ _symbolic SPy_____GSg s4Int8V
+ _symbolic SSSg
+ _symbolic Say_____G s5UInt8V
+ _symbolic So8NSStringCIeyBa_
+ _symbolic Spy_____GSg s4Int8V
+ _symbolic SvSgS2iIgyyd_
+ _symbolic _____ 10Foundation3URLV
+ _symbolic _____ s5Int32V
+ _symbolic _____Sg 10Foundation3URLV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC s4Int8V
+ block_copy_helper.22
+ block_copy_helper.28
+ block_copy_helper.7
+ block_descriptor.24
+ block_descriptor.30
+ block_descriptor.9
+ block_destroy_helper.23
+ block_destroy_helper.29
+ block_destroy_helper.8
- ___swift_destroy_boxed_opaque_existential_1Tm
- _objc_msgSend$writeToFile:options:error:

```

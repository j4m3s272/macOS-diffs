## OSAnalyticsPrivate

> `/System/Library/PrivateFrameworks/OSAnalyticsPrivate.framework/Versions/A/OSAnalyticsPrivate`

```diff

-927.40.4.0.0
-  __TEXT.__text: 0x17184
-  __TEXT.__auth_stubs: 0x820
-  __TEXT.__objc_methlist: 0xc84
+927.60.6.0.0
+  __TEXT.__text: 0x17ae8
+  __TEXT.__auth_stubs: 0x7f0
+  __TEXT.__objc_methlist: 0xc9c
   __TEXT.__const: 0x108
-  __TEXT.__gcc_except_tab: 0xd4
-  __TEXT.__cstring: 0x13cf
-  __TEXT.__oslogstring: 0x206a
+  __TEXT.__gcc_except_tab: 0xbc
+  __TEXT.__cstring: 0x13ce
+  __TEXT.__oslogstring: 0x21bd
   __TEXT.__unwind_info: 0x368
   __TEXT.__objc_classname: 0x1ca
-  __TEXT.__objc_methname: 0x25c9
-  __TEXT.__objc_methtype: 0xd19
-  __TEXT.__objc_stubs: 0x22e0
-  __DATA_CONST.__got: 0x220
+  __TEXT.__objc_methname: 0x2751
+  __TEXT.__objc_methtype: 0xd38
+  __TEXT.__objc_stubs: 0x24c0
+  __DATA_CONST.__got: 0x230
   __DATA_CONST.__const: 0x58
   __DATA_CONST.__objc_classlist: 0x70
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xb00
+  __DATA_CONST.__objc_selrefs: 0xb78
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x60
   __DATA_CONST.__objc_arraydata: 0xf8
-  __AUTH_CONST.__auth_got: 0x420
+  __AUTH_CONST.__auth_got: 0x408
   __AUTH_CONST.__auth_ptr: 0x90
   __AUTH_CONST.__const: 0x480
   __AUTH_CONST.__cfstring: 0x22a0

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: B366CB26-5C59-3471-9433-5AE47272A677
-  Functions: 306
-  Symbols:   1088
+  UUID: D7B1EF4F-A889-3A5A-93F7-198FDA53F61B
+  Functions: 313
+  Symbols:   1110
   CStrings:  0
 
Symbols:
+ -[PCCProxiedDevice acceptTaskingFile:forRouting:withId:]
+ -[PCCProxiedDevice acceptTaskingFile:forRouting:withId:].cold.1
+ -[PCCProxiedDevice acceptTaskingFile:forRouting:withId:].cold.2
+ -[PCCProxiedDevice validateFirstLineAsJSON:]
+ -[PCCProxyingDevice deliver:taskingFile:routing:taskId:asMessage:overRSD:]
+ -[PCCProxyingDevice deliver:taskingFile:routing:taskId:asMessage:overRSD:].cold.1
+ -[PCCProxyingDevice deliver:taskingFile:routing:taskId:asMessage:overRSD:].cold.2
+ _NSURLFileSizeKey
+ _OBJC_CLASS_$_FileUtils
+ __42-[PCCProxyingDevice finishRequest:result:]_block_invoke.429
+ __47-[PCCBridgeEndpoint setupIncomingEventListener]_block_invoke.13.cold.3
+ __47-[PCCBridgeEndpoint setupIncomingEventListener]_block_invoke.30
+ __47-[PCCBridgeEndpoint setupIncomingEventListener]_block_invoke.30.cold.1
+ __47-[PCCBridgeEndpoint setupIncomingEventListener]_block_invoke.30.cold.2
+ ___block_descriptor_72_e8_32s40s48s56s64r_e8_v12?0i8l
+ ___copy_helper_block_e8_32s40s48s56s64r
+ ___destroy_helper_block_e8_32s40s48s56s64r
+ _objc_msgSend$JSONObjectWithData:options:error:
+ _objc_msgSend$URLByAppendingPathExtension:
+ _objc_msgSend$acceptTaskingFile:forRouting:withId:
+ _objc_msgSend$closeFile
+ _objc_msgSend$data
+ _objc_msgSend$dataWithContentsOfURL:options:error:
+ _objc_msgSend$deliver:taskingFile:routing:taskId:asMessage:overRSD:
+ _objc_msgSend$dictionaryWithContentsOfURL:error:
+ _objc_msgSend$fileHandleForReadingFromURL:error:
+ _objc_msgSend$fileURLWithPathComponents:
+ _objc_msgSend$getResourceValue:forKey:error:
+ _objc_msgSend$getXattrBoolValWithName:at:
+ _objc_msgSend$getXattrWithName:at:
+ _objc_msgSend$installCATasking:withId:untasked:
+ _objc_msgSend$readDataOfLength:
+ _objc_msgSend$temporaryFileWithPrefix:fd:
+ _objc_msgSend$validateFirstLineAsJSON:
- -[PCCProxyingDevice deliver:tasking:taskId:fromBlob:]
- _NSTemporaryDirectory
- __42-[PCCProxyingDevice finishRequest:result:]_block_invoke.423
- __47-[PCCBridgeEndpoint setupIncomingEventListener]_block_invoke.29
- __47-[PCCBridgeEndpoint setupIncomingEventListener]_block_invoke.29.cold.1
- __47-[PCCBridgeEndpoint setupIncomingEventListener]_block_invoke.29.cold.2
- ___block_descriptor_72_e8_32s40s48s56r_e8_v12?0i8l
- ___copy_helper_block_e8_32s40s48s56r
- ___destroy_helper_block_e8_32s40s48s56r
- _mkstemp
- _objc_msgSend$deliver:tasking:taskId:fromBlob:
- _objc_msgSend$fileURLWithFileSystemRepresentation:isDirectory:relativeToURL:
- _strcpy

```

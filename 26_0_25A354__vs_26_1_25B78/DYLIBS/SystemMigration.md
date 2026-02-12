## SystemMigration

> `/System/Library/PrivateFrameworks/SystemMigration.framework/Versions/A/SystemMigration`

```diff

-5980.0.22.0.0
-  __TEXT.__text: 0x109930
+5980.40.7.0.0
+  __TEXT.__text: 0x109be0
   __TEXT.__auth_stubs: 0x12a0
-  __TEXT.__objc_methlist: 0x10320
+  __TEXT.__objc_methlist: 0x10390
   __TEXT.__const: 0x1c4
-  __TEXT.__gcc_except_tab: 0x3798
-  __TEXT.__cstring: 0x21e7f
+  __TEXT.__gcc_except_tab: 0x37e8
+  __TEXT.__cstring: 0x21eaf
   __TEXT.__oslogstring: 0x3b2
   __TEXT.__ustring: 0x364
   __TEXT.__constg_swiftt: 0x8c
   __TEXT.__swift5_typeref: 0x1a
   __TEXT.__swift5_fieldmd: 0x20
   __TEXT.__swift5_types: 0x8
-  __TEXT.__unwind_info: 0x30d8
+  __TEXT.__unwind_info: 0x30e8
   __TEXT.__objc_classname: 0x1647
-  __TEXT.__objc_methname: 0x24c57
+  __TEXT.__objc_methname: 0x24db1
   __TEXT.__objc_methtype: 0x2d10
-  __TEXT.__objc_stubs: 0x1c460
+  __TEXT.__objc_stubs: 0x1c580
   __DATA_CONST.__got: 0xee0
-  __DATA_CONST.__const: 0xbd0
+  __DATA_CONST.__const: 0xbf0
   __DATA_CONST.__objc_classlist: 0x5b0
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x180
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x8268
+  __DATA_CONST.__objc_selrefs: 0x82b0
   __DATA_CONST.__objc_protorefs: 0x80
   __DATA_CONST.__objc_superrefs: 0x498
   __DATA_CONST.__objc_arraydata: 0x5c8
   __AUTH_CONST.__auth_got: 0x968
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x1b30
-  __AUTH_CONST.__cfstring: 0x18c40
-  __AUTH_CONST.__objc_const: 0x16a50
+  __AUTH_CONST.__cfstring: 0x18cc0
+  __AUTH_CONST.__objc_const: 0x16b10
   __AUTH_CONST.__objc_intobj: 0x690
   __AUTH_CONST.__objc_arrayobj: 0x408
   __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH.__objc_data: 0x38f8
   __AUTH.__data: 0xc0
-  __DATA.__objc_ivar: 0x122c
+  __DATA.__objc_ivar: 0x123c
   __DATA.__data: 0x12a8
   __DATA.__bss: 0x178
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 755F3E21-62EE-3A73-9FAB-7C1E5DC04225
-  Functions: 5560
-  Symbols:   13148
+  UUID: 61712A4C-0007-3B1E-95E2-82F83F6BDFD5
+  Functions: 5569
+  Symbols:   13175
   CStrings:  0
 
Symbols:
+ -[SMTelemetryHandler updateFromProgressUpdate:]
+ -[SMTelemetryPayload actualDataSize]
+ -[SMTelemetryPayload actualFileCount]
+ -[SMTelemetryPayload estimatedDataSize]
+ -[SMTelemetryPayload estimatedFileCount]
+ -[SMTelemetryPayload setActualDataSize:]
+ -[SMTelemetryPayload setActualFileCount:]
+ -[SMTelemetryPayload setEstimatedDataSize:]
+ -[SMTelemetryPayload setEstimatedFileCount:]
+ OBJC_IVAR_$_SMTelemetryPayload._actualDataSize
+ OBJC_IVAR_$_SMTelemetryPayload._actualFileCount
+ OBJC_IVAR_$_SMTelemetryPayload._estimatedDataSize
+ OBJC_IVAR_$_SMTelemetryPayload._estimatedFileCount
+ _SMActualDataSizeKey
+ _SMActualFileCountKey
+ _SMEstimatedDataSizeKey
+ _SMEstimatedFileCountKey
+ __block_literal_global.130
+ _objc_msgSend$actualDataSize
+ _objc_msgSend$actualFileCount
+ _objc_msgSend$estimatedDataSize
+ _objc_msgSend$estimatedFileCount
+ _objc_msgSend$setActualDataSize:
+ _objc_msgSend$setActualFileCount:
+ _objc_msgSend$setEstimatedDataSize:
+ _objc_msgSend$setEstimatedFileCount:
+ _objc_msgSend$updateFromProgressUpdate:
- __block_literal_global.132

```

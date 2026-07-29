## EmailCore

> `/System/Library/PrivateFrameworks/EmailCore.framework/Versions/A/EmailCore`

```diff

-3864.400.21.0.0
-  __TEXT.__text: 0x5aa20
-  __TEXT.__auth_stubs: 0xe90
-  __TEXT.__objc_methlist: 0x5048
-  __TEXT.__const: 0xe90
-  __TEXT.__gcc_except_tab: 0x7044
-  __TEXT.__cstring: 0x8558
+3864.500.181.0.0
+  __TEXT.__text: 0x5bc40
+  __TEXT.__auth_stubs: 0xe70
+  __TEXT.__objc_methlist: 0x5088
+  __TEXT.__const: 0xeb0
+  __TEXT.__gcc_except_tab: 0x7108
+  __TEXT.__cstring: 0x87bf
   __TEXT.__oslogstring: 0x1010
   __TEXT.__ustring: 0x90
   __TEXT.__swift5_typeref: 0x52
   __TEXT.__swift5_reflstr: 0x13
   __TEXT.__swift5_assocty: 0x18
   __TEXT.__swift5_proto: 0x4
-  __TEXT.__unwind_info: 0x2880
-  __TEXT.__objc_classname: 0xd27
-  __TEXT.__objc_methname: 0xb15a
-  __TEXT.__objc_methtype: 0x1751
-  __TEXT.__objc_stubs: 0x7800
-  __DATA_CONST.__got: 0x6b0
-  __DATA_CONST.__const: 0x1b80
-  __DATA_CONST.__objc_classlist: 0x330
+  __TEXT.__unwind_info: 0x2a50
+  __TEXT.__objc_classname: 0xd77
+  __TEXT.__objc_methname: 0xb22e
+  __TEXT.__objc_methtype: 0x1792
+  __TEXT.__objc_stubs: 0x7860
+  __DATA_CONST.__got: 0x6b8
+  __DATA_CONST.__const: 0x1b90
+  __DATA_CONST.__objc_classlist: 0x338
   __DATA_CONST.__objc_catlist: 0x50
-  __DATA_CONST.__objc_protolist: 0x120
+  __DATA_CONST.__objc_protolist: 0x128
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2a10
+  __DATA_CONST.__objc_selrefs: 0x2a20
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x280
   __DATA_CONST.__objc_arraydata: 0x80
-  __AUTH_CONST.__auth_got: 0x758
+  __AUTH_CONST.__auth_got: 0x748
   __AUTH_CONST.__auth_ptr: 0x38
   __AUTH_CONST.__const: 0xf18
-  __AUTH_CONST.__cfstring: 0x52a0
-  __AUTH_CONST.__objc_const: 0x9fa8
+  __AUTH_CONST.__cfstring: 0x5320
+  __AUTH_CONST.__objc_const: 0xa060
   __AUTH_CONST.__objc_arrayobj: 0xf0
   __AUTH_CONST.__objc_intobj: 0x198
-  __AUTH.__objc_data: 0x228
+  __AUTH.__objc_data: 0x278
   __AUTH.__data: 0x60
   __DATA.__objc_ivar: 0x4bc
-  __DATA.__data: 0xd9c
-  __DATA.__bss: 0x318
+  __DATA.__data: 0xe00
+  __DATA.__bss: 0x308
   __DATA_DIRTY.__objc_data: 0x1dd8
   __DATA_DIRTY.__data: 0xb80
-  __DATA_DIRTY.__bss: 0x2e0
+  __DATA_DIRTY.__bss: 0x2f0
   __DATA_DIRTY.__common: 0x24
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 10B4F4BA-59C0-3066-ADD8-466FB3708097
-  Functions: 1967
-  Symbols:   5786
+  UUID: 2036056B-75F6-3A22-B736-202FF679D17A
+  Functions: 1980
+  Symbols:   5818
   CStrings:  0
 
Symbols:
+ +[ECBIMIInfo bimiInfoForDNSRecord:error:]
+ +[ECBIMIInfo bimiInfoForHeaders:error:]
+ +[_ECBIMIDNSRecordParser bimiInfoForDNSRecord:error:]
+ +[_ECBIMIHeaderParser bimiInfoForHeaders:error:]
+ -[ECDNSClient getBIMIRecordFromDomain:selector:error:]
+ _ECBIMIInfoErrorDomain
+ _ECMessageHeaderKeyBIMISelector
+ _OBJC_CLASS_$__ECBIMIDNSRecordParser
+ _OBJC_METACLASS_$__ECBIMIDNSRecordParser
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ _PROTOCOLS_ECLocalMessageActionID.3
+ __42-[ECDNSClient _txtRecordsForDomain:error:]_block_invoke.18
+ __42-[ECDNSClient _txtRecordsForDomain:error:]_block_invoke.18.cold.1
+ __OBJC_$_CLASS_METHODS__ECBIMIDNSRecordParser
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_ECBIMIRecordSource
+ __OBJC_$_PROTOCOL_METHOD_TYPES_ECBIMIRecordSource
+ __OBJC_$_PROTOCOL_REFS_ECBIMIRecordSource
+ __OBJC_CLASS_RO_$__ECBIMIDNSRecordParser
+ __OBJC_LABEL_PROTOCOL_$_ECBIMIRecordSource
+ __OBJC_METACLASS_RO_$__ECBIMIDNSRecordParser
+ __OBJC_PROTOCOL_$_ECBIMIRecordSource
+ _objc_msgSend$bimiInfoForDNSRecord:error:
+ _objc_msgSend$databaseID
+ _objc_msgSend$initWithDatabaseID:
+ prop_clear.cold.1
- +[ECBIMIInfo bimiInfoForHeaders:]
- +[_ECBIMIHeaderParser bimiInfoForHeaders:]
- _PROTOCOLS_ECLocalMessageActionID.2
- __42-[ECDNSClient _txtRecordsForDomain:error:]_block_invoke.11
- __42-[ECDNSClient _txtRecordsForDomain:error:]_block_invoke.11.cold.1
- _objc_retainAutoreleaseReturnValue

```

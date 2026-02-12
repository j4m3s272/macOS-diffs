## CallHistory

> `/System/Library/PrivateFrameworks/CallHistory.framework/Versions/A/CallHistory`

```diff

-106.300.31.1.3
-  __TEXT.__text: 0x1a30c8
-  __TEXT.__auth_stubs: 0x21e0
-  __TEXT.__objc_methlist: 0x3834
-  __TEXT.__const: 0x1def4
-  __TEXT.__cstring: 0x4df6
-  __TEXT.__oslogstring: 0x5d99
+106.400.41.1.4
+  __TEXT.__text: 0x1a5668
+  __TEXT.__auth_stubs: 0x21f0
+  __TEXT.__objc_methlist: 0x38ac
+  __TEXT.__const: 0x1e4d4
+  __TEXT.__cstring: 0x5af6
+  __TEXT.__oslogstring: 0x5e19
   __TEXT.__gcc_except_tab: 0x880
   __TEXT.__dlopen_cstrs: 0xe3
-  __TEXT.__swift5_typeref: 0x513b
-  __TEXT.__swift5_reflstr: 0x6910
-  __TEXT.__swift5_assocty: 0x1b98
-  __TEXT.__swift5_fieldmd: 0x55d8
-  __TEXT.__constg_swiftt: 0x112e0
-  __TEXT.__swift5_builtin: 0xdc
+  __TEXT.__swift5_typeref: 0x51a1
+  __TEXT.__swift5_reflstr: 0x6f80
+  __TEXT.__swift5_assocty: 0x1be0
+  __TEXT.__swift5_fieldmd: 0x5978
+  __TEXT.__constg_swiftt: 0x1143c
+  __TEXT.__swift5_builtin: 0xf0
   __TEXT.__swift5_protos: 0x28
-  __TEXT.__swift5_proto: 0xde4
-  __TEXT.__swift5_types: 0x438
-  __TEXT.__swift_as_entry: 0xd0
-  __TEXT.__swift_as_ret: 0xbc
+  __TEXT.__swift5_proto: 0xe0c
+  __TEXT.__swift5_types: 0x440
+  __TEXT.__swift_as_entry: 0xdc
+  __TEXT.__swift_as_ret: 0xc8
   __TEXT.__swift5_capture: 0x2fc
   __TEXT.__swift5_mpenum: 0x14
-  __TEXT.__unwind_info: 0x6410
-  __TEXT.__eh_frame: 0x7740
+  __TEXT.__unwind_info: 0x64b0
+  __TEXT.__eh_frame: 0x7728
   __TEXT.__objc_classname: 0x66d
-  __TEXT.__objc_methname: 0x97d5
+  __TEXT.__objc_methname: 0x9924
   __TEXT.__objc_methtype: 0x11d4
-  __TEXT.__objc_stubs: 0x7640
+  __TEXT.__objc_stubs: 0x7720
   __DATA_CONST.__got: 0x978
-  __DATA_CONST.__const: 0x758
+  __DATA_CONST.__const: 0x968
   __DATA_CONST.__objc_classlist: 0x450
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0xc8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2458
+  __DATA_CONST.__objc_selrefs: 0x2498
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x138
-  __AUTH_CONST.__auth_got: 0x1100
-  __AUTH_CONST.__auth_ptr: 0xf08
-  __AUTH_CONST.__const: 0x57a0
-  __AUTH_CONST.__cfstring: 0x2e00
-  __AUTH_CONST.__objc_const: 0x14360
+  __AUTH_CONST.__auth_got: 0x1108
+  __AUTH_CONST.__auth_ptr: 0xf38
+  __AUTH_CONST.__const: 0x5cf8
+  __AUTH_CONST.__cfstring: 0x36a0
+  __AUTH_CONST.__objc_const: 0x144c0
   __AUTH_CONST.__objc_intobj: 0x78
   __AUTH.__objc_data: 0x1b90
-  __AUTH.__data: 0x14d98
-  __DATA.__objc_ivar: 0x2ac
-  __DATA.__data: 0x4788
-  __DATA.__bss: 0x1e340
-  __DATA.__common: 0x118
+  __AUTH.__data: 0x14ef0
+  __DATA.__objc_ivar: 0x2b4
+  __DATA.__data: 0x47f8
+  __DATA.__bss: 0x1e890
+  __DATA.__common: 0x120
   __DATA_DIRTY.__objc_data: 0xe60
   __DATA_DIRTY.__bss: 0xe0
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 47859B79-B3AA-385B-8E37-354FCFB7ADD2
-  Functions: 12176
-  Symbols:   6181
+  UUID: 3149A67B-BB53-3A2D-BF40-57EC33FDD9D4
+  Functions: 12276
+  Symbols:   6210
   CStrings:  0
 
Symbols:
+ +[NSString(CHRecentCallAdditions) ch_stringWithCHRecentCallOriginatingUIType:]
+ -[CHManager updateCommunicationTrustScoreForCalls:]
+ -[CHRecentCall originatingDeviceName]
+ -[CHRecentCall originatingUIType]
+ -[CHRecentCall setOriginatingDeviceName:]
+ -[CHRecentCall setOriginatingUIType:]
+ -[CallHistoryDBHandle reset]
+ -[CallRecord(Additions) supportsOriginatingDeviceName]
+ -[CallRecord(Additions) supportsOriginatingUIType]
+ GCC_except_table114
+ GCC_except_table133
+ GCC_except_table145
+ GCC_except_table149
+ GCC_except_table153
+ GCC_except_table158
+ GCC_except_table166
+ OBJC_IVAR_$_CHRecentCall._originatingDeviceName
+ OBJC_IVAR_$_CHRecentCall._originatingUIType
+ ___51-[CHManager updateCommunicationTrustScoreForCalls:]_block_invoke
+ __block_literal_global.1151
+ __block_literal_global.70
+ __block_literal_global.72
+ _associated conformance 11CallHistory17OriginatingUITypeOSHAASQ
+ _associated conformance 11CallHistory17OriginatingUITypeOs12CaseIterableAA8AllCasessADP_Sl
+ _associated conformance So29CHRecentCallOriginatingUITypeVSHSCSQ
+ _kCallUpdatePropertyCommunicationTrustScore
+ _objc_msgSend$ch_stringWithCHRecentCallOriginatingUIType:
+ _objc_msgSend$originatingDeviceName
+ _objc_msgSend$originatingUIType
+ _objc_msgSend$setOriginatingDeviceName:
+ _objc_msgSend$setOriginatingUIType:
+ _objc_msgSend$supportsOriginatingDeviceName
+ _objc_msgSend$supportsOriginatingUIType
+ _symbolic Say_____G 11CallHistory17OriginatingUITypeO
+ _symbolic _____ 11CallHistory17OriginatingUITypeO
+ _symbolic _____ So29CHRecentCallOriginatingUITypeV
+ _symbolic _____y__________G s18_DictionaryStorageC 11CallHistory17OriginatingUITypeO So08CHRecentceF0V
+ _symbolic _____y__________G s18_DictionaryStorageC So29CHRecentCallOriginatingUITypeV 0D7History0eF0O
+ _symbolic _____y___________tG s23_ContiguousArrayStorageC 11CallHistory17OriginatingUITypeO So08CHRecentdfG0V
- GCC_except_table112
- GCC_except_table127
- GCC_except_table143
- GCC_except_table147
- GCC_except_table151
- GCC_except_table156
- GCC_except_table160
- __block_literal_global.67
- __block_literal_global.69
- __block_literal_global.934

```

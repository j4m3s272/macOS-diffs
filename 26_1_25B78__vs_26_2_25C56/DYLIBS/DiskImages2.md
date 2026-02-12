## DiskImages2

> `/System/Library/PrivateFrameworks/DiskImages2.framework/Versions/A/DiskImages2`

```diff

-514.40.7.0.0
-  __TEXT.__text: 0x1d26d0
+514.61.1.0.0
+  __TEXT.__text: 0x1d2118
   __TEXT.__auth_stubs: 0x22c0
-  __TEXT.__objc_methlist: 0x398c
-  __TEXT.__const: 0x11eda
+  __TEXT.__objc_methlist: 0x3994
+  __TEXT.__const: 0x11e8a
   __TEXT.__gcc_except_tab: 0x1987c
-  __TEXT.__cstring: 0x12b88
+  __TEXT.__cstring: 0x12c08
   __TEXT.__oslogstring: 0x203b
   __TEXT.__ustring: 0x13c
   __TEXT.__constg_swiftt: 0x60
   __TEXT.__swift5_typeref: 0x58
   __TEXT.__swift5_fieldmd: 0x10
   __TEXT.__swift5_types: 0x4
-  __TEXT.__unwind_info: 0xcea0
+  __TEXT.__unwind_info: 0xce58
   __TEXT.__eh_frame: 0x150
-  __TEXT.__objc_classname: 0x6b1
-  __TEXT.__objc_methname: 0x7246
-  __TEXT.__objc_methtype: 0x2408
-  __TEXT.__objc_stubs: 0x64c0
+  __TEXT.__objc_classname: 0x6af
+  __TEXT.__objc_methname: 0x72cc
+  __TEXT.__objc_methtype: 0x2458
+  __TEXT.__objc_stubs: 0x6520
   __DATA_CONST.__got: 0x688
   __DATA_CONST.__const: 0xa60
   __DATA_CONST.__objc_classlist: 0x280
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1dc8
+  __DATA_CONST.__objc_selrefs: 0x1de0
   __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0x200
+  __DATA_CONST.__objc_superrefs: 0x1f8
   __DATA_CONST.__objc_arraydata: 0xc8
   __AUTH_CONST.__auth_got: 0x1178
-  __AUTH_CONST.__auth_ptr: 0x38
-  __AUTH_CONST.__const: 0x34ec0
-  __AUTH_CONST.__cfstring: 0x4a20
-  __AUTH_CONST.__objc_const: 0x5aa0
+  __AUTH_CONST.__auth_ptr: 0x48
+  __AUTH_CONST.__const: 0x34ca0
+  __AUTH_CONST.__cfstring: 0x4a40
+  __AUTH_CONST.__objc_const: 0x5ab0
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH_CONST.__objc_dictobj: 0xa0

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 32A127E3-EC3E-3F0D-A5A5-69F4A22B3741
-  Functions: 10717
-  Symbols:   20005
+  UUID: 55A26794-EC34-30B1-B757-81416F6D430A
+  Functions: 10701
+  Symbols:   19980
   CStrings:  0
 
Symbols:
+ -[DIBaseParams overrideBlockSize]
+ -[DIBaseParams replaceDiskImageWithUnlockedBackendXPC:error:]
+ GCC_except_table173
+ GCC_except_table331
+ GCC_except_table337
+ GCC_except_table375
+ GCC_except_table378
+ GCC_except_table425
+ GCC_except_table461
+ GCC_except_table491
+ OBJC_IVAR_$_DIBaseParams._overrideBlockSize
+ __ZN3$_68__invokeIP19io_rings_consumer_tEEDaT_
+ __ZN3$_78__invokeIP19io_rings_consumer_tbEEDaT_T0_
+ __ZN4$_108__invokeIP19io_rings_consumer_tEEDaT_
+ _objc_msgSend$numberWithUnsignedInteger:
+ _objc_msgSend$overrideBlockSize
+ _objc_msgSend$replaceDiskImageWithUnlockedBackendXPC:error:
+ _objc_msgSend$unsignedIntegerValue
- +[DiskImageParamsXPC newWithUnlockedBackendXPC:blockSize:error:]
- -[DiskImageParamsLocked_XPC initWithBackendXPC:]
- GCC_except_table164
- GCC_except_table344
- GCC_except_table426
- GCC_except_table427
- GCC_except_table463
- GCC_except_table475
- GCC_except_table476
- GCC_except_table492
- GCC_except_table493
- GCC_except_table509
- OBJC_IVAR_$_DIBaseParams._blockSize
- __ZN3$_58__invokeIP19io_rings_consumer_tEEDaT_
- __ZN3$_68__invokeIP19io_rings_consumer_tbEEDaT_T0_
- __ZN3$_78__invokeIP19io_rings_consumer_tEEDaT_
- __ZN6di_log10logger_bufINS_11log_printerILm336EEEE4syncEv
- __ZN6di_log10logger_bufINS_11log_printerILm336EEEE5_syncEv
- __ZN6di_log10logger_bufINS_11log_printerILm336EEEE6xsputnEPKcl
- __ZN6di_log10logger_bufINS_11log_printerILm336EEEE8overflowEi
- __ZN6di_log10logger_bufINS_11log_printerILm336EEEEC2ERKS2_
- __ZN6di_log10logger_bufINS_11log_printerILm336EEEED0Ev
- __ZN6di_log10logger_bufINS_11log_printerILm336EEEED1Ev
- __ZN6di_log10logger_bufINS_11log_printerILm336EEEED2Ev
- __ZN6di_log6loggerINS_11log_printerILm336EEEEC1ERKS2_
- __ZN6di_log6loggerINS_11log_printerILm336EEEED0Ev
- __ZN6di_log6loggerINS_11log_printerILm336EEEED1Ev
- __ZNK6di_log11log_printerILm336EE3logERKNSt3__112basic_stringIcNS2_11char_traitsIcEENS2_9allocatorIcEEEE
- __ZTCN6di_log6loggerINS_11log_printerILm336EEEEE360_NSt3__113basic_ostreamIcNS3_11char_traitsIcEEEE
- __ZTIN6di_log10logger_bufINS_11log_printerILm336EEEEE
- __ZTIN6di_log6loggerINS_11log_printerILm336EEEEE
- __ZTSN6di_log10logger_bufINS_11log_printerILm336EEEEE
- __ZTSN6di_log6loggerINS_11log_printerILm336EEEEE
- __ZTTN6di_log6loggerINS_11log_printerILm336EEEEE
- __ZTVN6di_log10logger_bufINS_11log_printerILm336EEEEE
- __ZTVN6di_log6loggerINS_11log_printerILm336EEEEE
- __ZThn360_N6di_log6loggerINS_11log_printerILm336EEEED0Ev
- __ZThn360_N6di_log6loggerINS_11log_printerILm336EEEED1Ev
- __ZTv0_n24_N6di_log6loggerINS_11log_printerILm336EEEED0Ev
- __ZTv0_n24_N6di_log6loggerINS_11log_printerILm336EEEED1Ev
- _objc_msgSend$newWithUnlockedBackendXPC:blockSize:error:

```

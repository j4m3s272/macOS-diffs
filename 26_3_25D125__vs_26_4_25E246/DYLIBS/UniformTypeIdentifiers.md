## UniformTypeIdentifiers

> `/System/Library/Frameworks/UniformTypeIdentifiers.framework/Versions/A/UniformTypeIdentifiers`

```diff

-877.3.5.0.0
-  __TEXT.__text: 0xceb8
-  __TEXT.__auth_stubs: 0x670
-  __TEXT.__objc_methlist: 0x7a4
-  __TEXT.__const: 0x180
-  __TEXT.__gcc_except_tab: 0x13f0
-  __TEXT.__cstring: 0x255f
+877.4.9.400.0
+  __TEXT.__text: 0xcfa8
+  __TEXT.__auth_stubs: 0x660
+  __TEXT.__objc_methlist: 0x7b4
+  __TEXT.__const: 0x160
+  __TEXT.__gcc_except_tab: 0x13e0
+  __TEXT.__cstring: 0x25d4
   __TEXT.__oslogstring: 0x4fb
-  __TEXT.__unwind_info: 0x698
+  __TEXT.__unwind_info: 0x6b0
   __TEXT.__objc_classname: 0x14d
-  __TEXT.__objc_methname: 0x17a6
-  __TEXT.__objc_methtype: 0x2d5
-  __TEXT.__objc_stubs: 0x1200
+  __TEXT.__objc_methname: 0x17eb
+  __TEXT.__objc_methtype: 0x2e9
+  __TEXT.__objc_stubs: 0x1220
   __DATA_CONST.__got: 0x158
   __DATA_CONST.__const: 0x810
   __DATA_CONST.__objc_classlist: 0x28

   __DATA_CONST.__objc_nlcatlist: 0x8
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x698
+  __DATA_CONST.__objc_selrefs: 0x6a0
   __DATA_CONST.__objc_superrefs: 0x18
-  __AUTH_CONST.__auth_got: 0x348
+  __AUTH_CONST.__auth_got: 0x340
   __AUTH_CONST.__const: 0x388
   __AUTH_CONST.__cfstring: 0x26c0
   __AUTH_CONST.__objc_const: 0x688
   __AUTH.__objc_data: 0x78
   __DATA.__objc_ivar: 0x8
   __DATA.__data: 0x128
-  __DATA.__common: 0xa
+  __DATA.__common: 0x2
   __DATA_DIRTY.__objc_data: 0x118
   __DATA_DIRTY.__data: 0x1c80
   __DATA_DIRTY.__bss: 0x108
+  __DATA_DIRTY.__common: 0x8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 1F1AF96D-2297-38D4-8E50-40A0BFBE547F
-  Functions: 236
-  Symbols:   982
+  UUID: 31BBE997-B323-3535-9ADB-FD7EF7382BAC
+  Functions: 238
+  Symbols:   983
   CStrings:  0
 
Symbols:
+ +[UTType _typeWithTypeRecord:detachTypeRecord:findConstant:installInConstant:]
+ GCC_except_table102
+ GCC_except_table46
+ GCC_except_table49
+ GCC_except_table52
+ GCC_except_table58
+ GCC_except_table62
+ GCC_except_table73
+ GCC_except_table76
+ GCC_except_table79
+ GCC_except_table88
+ GCC_except_table96
+ GCC_except_table99
+ __ZN22UniformTypeIdentifiers4TypeL35detachTypeRecordsInNonConstantTypesIU8__strongP12NSMutableSetIP6UTTypeEEEvT_
+ __ZNKSt3__121__murmur2_or_cityhashImLm64EEclB9nqe210106EPKvm
+ __ZNSt12length_errorC1B9nqe210106EPKc
+ __ZNSt3__120__throw_length_errorB9nqe210106EPKc
+ __ZNSt3__127__throw_bad_optional_accessB9nqe210106Ev
+ __ZNSt3__16vectorIP12UTTypeRecordNS_9allocatorIS3_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorIP12UTTypeRecordNS_9allocatorIS3_EEEC2B9nqe210106EmRKS2_
+ __ZNSt3__16vectorIP9objc_ivarNS_9allocatorIS2_EEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorIcNS_9allocatorIcEEE20__throw_length_errorB9nqe210106Ev
+ __ZNSt3__16vectorIcNS_9allocatorIcEEEC2B9nqe210106EmRKc
+ __ZSt28__throw_bad_array_new_lengthB9nqe210106v
+ _objc_msgSend$_typeWithTypeRecord:detachTypeRecord:findConstant:installInConstant:
- GCC_except_table101
- GCC_except_table44
- GCC_except_table48
- GCC_except_table51
- GCC_except_table53
- GCC_except_table60
- GCC_except_table64
- GCC_except_table74
- GCC_except_table77
- GCC_except_table82
- GCC_except_table92
- GCC_except_table98
- __ZN22UniformTypeIdentifiers4TypeL24detachTypeRecordsInTypesIU8__strongP12NSMutableSetIP6UTTypeEEEvT_
- __ZNKSt3__118__string_view_hashIcEclB8ne200100ENS_17basic_string_viewIcNS_11char_traitsIcEEEE
- __ZNSt12length_errorC1B8ne200100EPKc
- __ZNSt3__120__throw_length_errorB8ne200100EPKc
- __ZNSt3__127__throw_bad_optional_accessB8ne200100Ev
- __ZNSt3__16vectorIP12UTTypeRecordNS_9allocatorIS3_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorIP12UTTypeRecordNS_9allocatorIS3_EEEC2B8ne200100EmRKS2_
- __ZNSt3__16vectorIP9objc_ivarNS_9allocatorIS2_EEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorIcNS_9allocatorIcEEE20__throw_length_errorB8ne200100Ev
- __ZNSt3__16vectorIcNS_9allocatorIcEEEC2B8ne200100EmRKc
- __ZSt28__throw_bad_array_new_lengthB8ne200100v
- _objc_retainAutoreleaseReturnValue

```

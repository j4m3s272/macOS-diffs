## FedStats

> `/System/Library/PrivateFrameworks/FedStats.framework/Versions/A/FedStats`

```diff

-60.0.0.0.0
-  __TEXT.__text: 0x1a7ec
+65.0.0.0.0
+  __TEXT.__text: 0x1a70c
   __TEXT.__auth_stubs: 0x370
-  __TEXT.__objc_methlist: 0x1794
+  __TEXT.__objc_methlist: 0x177c
   __TEXT.__const: 0xd8
-  __TEXT.__cstring: 0x3077
+  __TEXT.__cstring: 0x3071
   __TEXT.__oslogstring: 0x604
   __TEXT.__ustring: 0x1e
   __TEXT.__gcc_except_tab: 0x20
   __TEXT.__unwind_info: 0x460
-  __TEXT.__objc_classname: 0x62b
-  __TEXT.__objc_methname: 0x3216
-  __TEXT.__objc_methtype: 0x796
+  __TEXT.__objc_classname: 0x629
+  __TEXT.__objc_methname: 0x3165
+  __TEXT.__objc_methtype: 0x773
   __TEXT.__objc_stubs: 0x2980
   __DATA_CONST.__got: 0x2a0
   __DATA_CONST.__const: 0x278

   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xca8
+  __DATA_CONST.__objc_selrefs: 0xc98
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0xe0
   __DATA_CONST.__objc_arraydata: 0x3d0
   __AUTH_CONST.__auth_got: 0x1c8
   __AUTH_CONST.__const: 0x130
-  __AUTH_CONST.__cfstring: 0x2de0
-  __AUTH_CONST.__objc_const: 0x3180
+  __AUTH_CONST.__cfstring: 0x2dc0
+  __AUTH_CONST.__objc_const: 0x3120
   __AUTH_CONST.__objc_intobj: 0x1b0
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__objc_dictobj: 0xc8
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH.__objc_data: 0xc30
-  __DATA.__objc_ivar: 0x14c
+  __DATA.__objc_ivar: 0x144
   __DATA.__data: 0x360
   __DATA.__bss: 0x28
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  UUID: 8175F156-2A65-3CCE-9E5C-99192C8EEEB9
-  Functions: 440
-  Symbols:   1433
+  UUID: 4901C790-2120-3758-ADB7-9ABF40DD7344
+  Functions: 438
+  Symbols:   1429
   CStrings:  0
 
Symbols:
+ +[FedStatsCategoricalTypeAssetSpecifier assetSpecifierWithKey:error:]
+ +[FedStatsDataEncoder extractAssetNamesFrom:usingFieldValues:error:]
+ +[FedStatsDataEncoder extractRequiredFieldsFrom:error:]
+ -[FedStatsCategoricalTypeAssetSpecifier initWithAssetSpecifierKey:]
+ _objc_msgSend$assetSpecifierWithKey:error:
+ _objc_msgSend$initWithAssetSpecifierKey:
- +[FedStatsCategoricalTypeAssetSpecifier assetSpecifierWithKey:requiredForCollectionKey:error:]
- +[FedStatsDataEncoder extractAssetNamesFrom:usingFieldValues:]
- +[FedStatsDataEncoder extractRequiredFieldsFrom:]
- -[FedStatsCategoricalTypeAssetSpecifier initWithAssetSpecifierKey:dynamic:requiredForCollectionKey:]
- -[FedStatsCategoricalTypeAssetSpecifier isDynamic]
- -[FedStatsCategoricalTypeAssetSpecifier isRequiredForCollectionKey]
- OBJC_IVAR_$_FedStatsCategoricalTypeAssetSpecifier._isDynamic
- OBJC_IVAR_$_FedStatsCategoricalTypeAssetSpecifier._isRequiredForCollectionKey
- _objc_msgSend$assetSpecifierWithKey:requiredForCollectionKey:error:
- _objc_msgSend$initWithAssetSpecifierKey:dynamic:requiredForCollectionKey:

```

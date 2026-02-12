## TextInput

> `/System/Library/PrivateFrameworks/TextInput.framework/Versions/A/TextInput`

```diff

-3532.1.0.0.0
-  __TEXT.__text: 0x883c0
+3532.3.1.0.0
+  __TEXT.__text: 0x88458
   __TEXT.__auth_stubs: 0xcc0
-  __TEXT.__objc_methlist: 0xb240
+  __TEXT.__objc_methlist: 0xb248
   __TEXT.__dlopen_cstrs: 0x24a
   __TEXT.__const: 0x4e8
-  __TEXT.__cstring: 0x47f75
+  __TEXT.__cstring: 0x47f91
   __TEXT.__ustring: 0xc7b68
   __TEXT.__oslogstring: 0x974
   __TEXT.__unwind_info: 0x1e50
   __TEXT.__objc_classname: 0x1584
-  __TEXT.__objc_methname: 0x19287
-  __TEXT.__objc_methtype: 0x3615
-  __TEXT.__objc_stubs: 0xcce0
+  __TEXT.__objc_methname: 0x192aa
+  __TEXT.__objc_methtype: 0x3627
+  __TEXT.__objc_stubs: 0xcd00
   __DATA_CONST.__got: 0x5c8
-  __DATA_CONST.__const: 0x1548
+  __DATA_CONST.__const: 0x1550
   __DATA_CONST.__objc_classlist: 0x5a8
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0xf8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5468
+  __DATA_CONST.__objc_selrefs: 0x5470
   __DATA_CONST.__objc_protorefs: 0x60
   __DATA_CONST.__objc_superrefs: 0x3f8
   __DATA_CONST.__objc_arraydata: 0xf5bc8
   __AUTH_CONST.__auth_got: 0x668
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x1ec0
-  __AUTH_CONST.__cfstring: 0x24c360
+  __AUTH_CONST.__cfstring: 0x24c380
   __AUTH_CONST.__objc_const: 0x11708
   __AUTH_CONST.__objc_arrayobj: 0x4380
   __AUTH_CONST.__objc_dictobj: 0xcc38

   __AUTH.__objc_data: 0x2490
   __DATA.__objc_ivar: 0xb54
   __DATA.__data: 0xc30
-  __DATA.__bss: 0x720
+  __DATA.__bss: 0x730
   __DATA_DIRTY.__objc_data: 0x1400
-  __DATA_DIRTY.__bss: 0x200
+  __DATA_DIRTY.__bss: 0x1f0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 9DFA1E77-E81D-346D-BD53-6DEA225E1D22
-  Functions: 3941
-  Symbols:   9237
+  UUID: AB020AFF-6FDF-3C64-A584-ED8F0C59BD8E
+  Functions: 3942
+  Symbols:   9240
   CStrings:  0
 
Symbols:
+ -[TIPreferencesController valueForPreferenceKey:forceUpdate:]
+ _TIIsMixmojiSuggestionsEnabledPreference
+ __Block_byref_object_copy_.11715
+ __Block_byref_object_copy_.13207
+ __Block_byref_object_copy_.7237
+ __Block_byref_object_copy_.9155
+ __Block_byref_object_dispose_.11716
+ __Block_byref_object_dispose_.13208
+ __Block_byref_object_dispose_.7238
+ __Block_byref_object_dispose_.9156
+ __block_literal_global.10172
+ __block_literal_global.109.9988
+ __block_literal_global.12390
+ __block_literal_global.12676
+ __block_literal_global.12735
+ __block_literal_global.12986
+ __block_literal_global.13495
+ __block_literal_global.13948
+ __block_literal_global.32.12668
+ __block_literal_global.38.12662
+ __block_literal_global.4.8853
+ __block_literal_global.6973
+ __block_literal_global.7.8856
+ __block_literal_global.7.9254
+ __block_literal_global.7302
+ __block_literal_global.7823
+ __block_literal_global.7965
+ __block_literal_global.824
+ __block_literal_global.8277
+ __block_literal_global.8830
+ __block_literal_global.8849
+ __block_literal_global.9224
+ __block_literal_global.9250
+ __block_literal_global.9816
+ __block_literal_global.9985
+ _objc_msgSend$valueForPreferenceKey:forceUpdate:
+ generateIdentifier.count.10080
+ sharedInstance.instance.13496
+ sharedInstance.instance.8831
+ sharedInstance.onceToken.13494
+ sharedInstance.onceToken.7964
+ sharedInstance.onceToken.8829
+ sharedPreferencesController.once.741
+ sharedPreferencesController.once.778
+ sharedPreferencesController.sharedController.742
+ sharedPreferencesController.sharedController.779
- __Block_byref_object_copy_.11712
- __Block_byref_object_copy_.13204
- __Block_byref_object_copy_.7234
- __Block_byref_object_copy_.9152
- __Block_byref_object_dispose_.11713
- __Block_byref_object_dispose_.13205
- __Block_byref_object_dispose_.7235
- __Block_byref_object_dispose_.9153
- __block_literal_global.10171
- __block_literal_global.109.9987
- __block_literal_global.12387
- __block_literal_global.12673
- __block_literal_global.12732
- __block_literal_global.12983
- __block_literal_global.13492
- __block_literal_global.13945
- __block_literal_global.32.12665
- __block_literal_global.38.12659
- __block_literal_global.4.8850
- __block_literal_global.6970
- __block_literal_global.7.8853
- __block_literal_global.7.9251
- __block_literal_global.7299
- __block_literal_global.7820
- __block_literal_global.7962
- __block_literal_global.822
- __block_literal_global.8274
- __block_literal_global.8827
- __block_literal_global.8846
- __block_literal_global.9221
- __block_literal_global.9247
- __block_literal_global.9813
- __block_literal_global.9984
- generateIdentifier.count.10079
- sharedInstance.instance.13493
- sharedInstance.instance.8828
- sharedInstance.onceToken.13491
- sharedInstance.onceToken.7961
- sharedInstance.onceToken.8826
- sharedPreferencesController.once.739
- sharedPreferencesController.once.776
- sharedPreferencesController.sharedController.740
- sharedPreferencesController.sharedController.777

```

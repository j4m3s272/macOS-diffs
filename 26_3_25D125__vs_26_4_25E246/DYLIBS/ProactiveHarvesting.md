## ProactiveHarvesting

> `/System/Library/PrivateFrameworks/ProactiveHarvesting.framework/Versions/A/ProactiveHarvesting`

```diff

-1303.11.0.0.0
-  __TEXT.__text: 0x40b5c
-  __TEXT.__auth_stubs: 0x890
+1311.6.0.0.0
+  __TEXT.__text: 0x41598
+  __TEXT.__auth_stubs: 0x880
   __TEXT.__objc_methlist: 0x7b94
-  __TEXT.__const: 0x19e
+  __TEXT.__const: 0x1a6
   __TEXT.__gcc_except_tab: 0xafc
   __TEXT.__cstring: 0x2420
-  __TEXT.__oslogstring: 0x442b
-  __TEXT.__unwind_info: 0xb78
-  __TEXT.__objc_classname: 0x57c
+  __TEXT.__oslogstring: 0x448a
+  __TEXT.__unwind_info: 0xb70
+  __TEXT.__objc_classname: 0x57e
   __TEXT.__objc_methname: 0x975a
   __TEXT.__objc_methtype: 0xcd3
   __TEXT.__objc_stubs: 0x4740
   __DATA_CONST.__got: 0x518
-  __DATA_CONST.__const: 0x530
+  __DATA_CONST.__const: 0x528
   __DATA_CONST.__objc_classlist: 0x198
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0x60

   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x118
   __DATA_CONST.__objc_arraydata: 0x18
-  __AUTH_CONST.__auth_got: 0x458
+  __AUTH_CONST.__auth_got: 0x450
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x1790
   __AUTH_CONST.__cfstring: 0x2780

   __DATA.__objc_ivar: 0x2c4
   __DATA.__data: 0x480
   __DATA.__common: 0x10
-  __DATA.__bss: 0x48
+  __DATA.__bss: 0x68
   __DATA_DIRTY.__objc_data: 0xd70
-  __DATA_DIRTY.__bss: 0x140
+  __DATA_DIRTY.__bss: 0x120
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreSpotlight.framework/Versions/A/CoreSpotlight
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libxml2.2.dylib
-  UUID: 78D7DFBD-7DB4-3E31-B446-69A65783B999
+  UUID: B9F1F3BE-E09E-3846-8019-1ADC373CD57F
   Functions: 2853
-  Symbols:   4653
+  Symbols:   4652
   CStrings:  0
 
Symbols:
+ __41-[HVQueue _deleteWithFilter:memory:disk:]_block_invoke.253
+ __42-[HVQueue _filterBlockForDeletionRequest:]_block_invoke.273
+ __42-[HVQueue _filterBlockForDeletionRequest:]_block_invoke.277
+ __48-[HVQueue cleanupWithError:shouldContinueBlock:]_block_invoke.360
+ __80-[HVQueue _filterBlockForBundleIdentifier:contentIdentifierSet:domainSelection:]_block_invoke.297
+ __80-[HVQueue _filterBlockForBundleIdentifier:contentIdentifierSet:domainSelection:]_block_invoke.305
+ __Block_byref_object_copy_.1126
+ __Block_byref_object_copy_.1236
+ __Block_byref_object_copy_.1796
+ __Block_byref_object_copy_.268
+ __Block_byref_object_copy_.298
+ __Block_byref_object_copy_.589
+ __Block_byref_object_copy_.703
+ __Block_byref_object_copy_.996
+ __Block_byref_object_dispose_.1127
+ __Block_byref_object_dispose_.1237
+ __Block_byref_object_dispose_.1797
+ __Block_byref_object_dispose_.269
+ __Block_byref_object_dispose_.299
+ __Block_byref_object_dispose_.590
+ __Block_byref_object_dispose_.704
+ __Block_byref_object_dispose_.997
+ ___block_descriptor_144_e8_32s40s48s56s64bs72bs80r88r96r104r112r_e26_B24?0"BMStoreEvent"8^B16lu120l8u136l8
+ ___copy_helper_block_e8_32s40s48s56s64b72b80r88r96r104r112r
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80r88r96r104r112r
+ __block_literal_global.1054
+ __block_literal_global.1182
+ __block_literal_global.1196
+ __block_literal_global.1273
+ __block_literal_global.15.1259
+ __block_literal_global.1674
+ __block_literal_global.1836
+ __block_literal_global.1885
+ __block_literal_global.1963
+ __block_literal_global.2588
+ __block_literal_global.299
+ __block_literal_global.304
+ __block_literal_global.356
+ __block_literal_global.406
+ __block_literal_global.412
+ __block_literal_global.56.2623
+ __block_literal_global.602
+ __block_literal_global.752
+ server._pasExprOnceResult.2635
+ sharedInstance._pasExprOnceResult.2530
+ sharedInstance._pasExprOnceResult.885
+ sharedInstance._pasOnceToken3.884
- __41-[HVQueue _deleteWithFilter:memory:disk:]_block_invoke.252
- __42-[HVQueue _filterBlockForDeletionRequest:]_block_invoke.272
- __42-[HVQueue _filterBlockForDeletionRequest:]_block_invoke.276
- __48-[HVQueue cleanupWithError:shouldContinueBlock:]_block_invoke.359
- __80-[HVQueue _filterBlockForBundleIdentifier:contentIdentifierSet:domainSelection:]_block_invoke.296
- __80-[HVQueue _filterBlockForBundleIdentifier:contentIdentifierSet:domainSelection:]_block_invoke.303
- __Block_byref_object_copy_.1005
- __Block_byref_object_copy_.1135
- __Block_byref_object_copy_.1245
- __Block_byref_object_copy_.1805
- __Block_byref_object_copy_.267
- __Block_byref_object_copy_.300
- __Block_byref_object_copy_.597
- __Block_byref_object_copy_.708
- __Block_byref_object_dispose_.1006
- __Block_byref_object_dispose_.1136
- __Block_byref_object_dispose_.1246
- __Block_byref_object_dispose_.1806
- __Block_byref_object_dispose_.268
- __Block_byref_object_dispose_.301
- __Block_byref_object_dispose_.598
- __Block_byref_object_dispose_.709
- ___block_descriptor_128_e8_32s40s48s56s64bs72bs80r88r96r104r_e26_B24?0"BMStoreEvent"8^B16lu112l8
- ___copy_helper_block_e8_32s40s48s56s64b72b80r88r96r104r
- ___destroy_helper_block_e8_32s40s48s56s64s72s80r88r96r104r
- __block_literal_global.1064
- __block_literal_global.1191
- __block_literal_global.1205
- __block_literal_global.1282
- __block_literal_global.15.1268
- __block_literal_global.1683
- __block_literal_global.1845
- __block_literal_global.1894
- __block_literal_global.1972
- __block_literal_global.2596
- __block_literal_global.298
- __block_literal_global.306
- __block_literal_global.355
- __block_literal_global.405
- __block_literal_global.411
- __block_literal_global.56.2631
- __block_literal_global.610
- __block_literal_global.757
- _objc_retainAutoreleaseReturnValue
- server._pasExprOnceResult.2643
- sharedInstance._pasExprOnceResult.2538
- sharedInstance._pasExprOnceResult.896
- sharedInstance._pasOnceToken3.895

```

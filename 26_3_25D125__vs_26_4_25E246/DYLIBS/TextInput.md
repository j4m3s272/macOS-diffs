## TextInput

> `/System/Library/PrivateFrameworks/TextInput.framework/Versions/A/TextInput`

```diff

-3532.3.2.3.0
-  __TEXT.__text: 0x8952c
-  __TEXT.__auth_stubs: 0xd30
-  __TEXT.__objc_methlist: 0xb390
+3532.4.6.0.0
+  __TEXT.__text: 0x8b580
+  __TEXT.__auth_stubs: 0xd20
+  __TEXT.__objc_methlist: 0xb3f0
   __TEXT.__dlopen_cstrs: 0x24a
-  __TEXT.__const: 0x4e8
-  __TEXT.__cstring: 0x47fea
-  __TEXT.__ustring: 0xc7b68
+  __TEXT.__const: 0x4b8
+  __TEXT.__cstring: 0x48010
+  __TEXT.__ustring: 0xc7e48
   __TEXT.__oslogstring: 0x974
-  __TEXT.__unwind_info: 0x1e78
-  __TEXT.__objc_classname: 0x15a0
-  __TEXT.__objc_methname: 0x196a6
-  __TEXT.__objc_methtype: 0x3704
-  __TEXT.__objc_stubs: 0xce00
+  __TEXT.__unwind_info: 0x2258
+  __TEXT.__objc_classname: 0x15a2
+  __TEXT.__objc_methname: 0x19837
+  __TEXT.__objc_methtype: 0x3785
+  __TEXT.__objc_stubs: 0xce40
   __DATA_CONST.__got: 0x5d8
   __DATA_CONST.__const: 0x1550
   __DATA_CONST.__objc_classlist: 0x5b0
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0xf8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x54f8
+  __DATA_CONST.__objc_selrefs: 0x5520
   __DATA_CONST.__objc_protorefs: 0x60
   __DATA_CONST.__objc_superrefs: 0x400
-  __DATA_CONST.__objc_arraydata: 0xf5bc8
-  __AUTH_CONST.__auth_got: 0x6a0
+  __DATA_CONST.__objc_arraydata: 0xf60f8
+  __AUTH_CONST.__auth_got: 0x698
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x1ef0
-  __AUTH_CONST.__cfstring: 0x24c400
-  __AUTH_CONST.__objc_const: 0x118d8
-  __AUTH_CONST.__objc_arrayobj: 0x4380
-  __AUTH_CONST.__objc_dictobj: 0xcc38
+  __AUTH_CONST.__cfstring: 0x24d5e0
+  __AUTH_CONST.__objc_const: 0x11918
+  __AUTH_CONST.__objc_arrayobj: 0x43e0
+  __AUTH_CONST.__objc_dictobj: 0xccb0
   __AUTH_CONST.__objc_intobj: 0xca8
   __AUTH_CONST.__objc_doubleobj: 0xc0
   __AUTH.__objc_data: 0x24e0
-  __DATA.__objc_ivar: 0xb68
+  __DATA.__objc_ivar: 0xb6c
   __DATA.__data: 0xc30
-  __DATA.__bss: 0x730
+  __DATA.__bss: 0x748
   __DATA_DIRTY.__objc_data: 0x1400
-  __DATA_DIRTY.__bss: 0x1f0
+  __DATA_DIRTY.__bss: 0x1e0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libz.1.dylib
-  UUID: E0F08092-8986-3BC9-AB49-B2066E835093
-  Functions: 3969
-  Symbols:   9299
+  UUID: 35AA800B-620D-30C5-AC16-AFCC51D29EB7
+  Functions: 3977
+  Symbols:   9311
   CStrings:  0
 
Symbols:
+ +[TICandidateRequestToken tokenForKeyboardState:preferredIdentifier:]
+ +[TIKeyboardTouchEvent touchEventWithStage:location:radius:timestamp:pathIndex:fingerID:forcedKeyCode:UUID:]
+ +[TIKeyboardTouchEvent touchEventWithStage:location:radius:timestamp:pathIndex:fingerID:forcedKeyCode:continuousPathState:UUID:]
+ +[TIKeyboardTouchEvent touchEventWithStage:location:radius:timestamp:pathIndex:forcedKeyCode:UUID:]
+ -[TICandidateRequestToken identifier]
+ -[TICandidateRequestToken initForKeyboardState:preferredIdentifier:]
+ -[TIKeyboardTouchEvent .cxx_destruct]
+ -[TIKeyboardTouchEvent initWithStage:location:radius:timestamp:pathIndex:fingerID:forcedKeyCode:continuousPathState:UUID:]
+ -[TIKeyboardTouchEvent touchUUID]
+ OBJC_IVAR_$_TIKeyboardTouchEvent._touchUUID
+ _TIEmojiKeyboardAllowedPreference
+ __Block_byref_object_copy_.1017
+ __Block_byref_object_copy_.11787
+ __Block_byref_object_copy_.13288
+ __Block_byref_object_copy_.2119
+ __Block_byref_object_copy_.3101
+ __Block_byref_object_copy_.7308
+ __Block_byref_object_copy_.9218
+ __Block_byref_object_dispose_.1018
+ __Block_byref_object_dispose_.11788
+ __Block_byref_object_dispose_.13289
+ __Block_byref_object_dispose_.2120
+ __Block_byref_object_dispose_.3102
+ __Block_byref_object_dispose_.7309
+ __Block_byref_object_dispose_.9219
+ __ZNKSt3__111__copy_implclB9nqn210106IPNS_6vectorI18TIHandwritingPointNS_9allocatorIS3_EEEES7_S7_EENS_4pairIT_T1_EES9_T0_SA_
+ __ZNSt3__110unique_ptrINS_11__tree_nodeI8NSHolderI19TIInputContextEntryEPvEENS_22__tree_node_destructorINS_9allocatorIS6_EEEEED1B9nqn210106Ev
+ __ZNSt3__119__allocate_at_leastB9nqn210106INS_9allocatorI18TIHandwritingPointEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS6_m
+ __ZNSt3__119__allocate_at_leastB9nqn210106INS_9allocatorINS_6vectorI18TIHandwritingPointNS1_IS3_EEEEEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS9_m
+ __ZNSt3__13setI8NSHolderI19TIInputContextEntryENS_4lessIS3_EENS_9allocatorIS3_EEE6insertB9nqn210106INS_21__tree_const_iteratorIS3_PNS_11__tree_nodeIS3_PvEElEEEEvT_SG_
+ __ZNSt3__16__treeI8NSHolderI19TIInputContextEntryENS_4lessIS3_EENS_9allocatorIS3_EEE5eraseENS_21__tree_const_iteratorIS3_PNS_11__tree_nodeIS3_PvEElEE
+ __ZNSt3__16vectorI18TIHandwritingPointNS_9allocatorIS1_EEE11__vallocateB9nqn210106Em
+ __ZNSt3__16vectorI18TIHandwritingPointNS_9allocatorIS1_EEE20__throw_length_errorB9nqn210106Ev
+ __ZNSt3__16vectorI18TIHandwritingPointNS_9allocatorIS1_EEEC2B9nqn210106ERKS4_
+ __ZNSt3__16vectorINS0_I18TIHandwritingPointNS_9allocatorIS1_EEEENS2_IS4_EEE20__throw_length_errorB9nqn210106Ev
+ __ZNSt3__16vectorINS0_I18TIHandwritingPointNS_9allocatorIS1_EEEENS2_IS4_EEE5clearB9nqn210106Ev
+ __ZSt28__throw_bad_array_new_lengthB9nqn210106v
+ __block_literal_global.10057
+ __block_literal_global.10243
+ __block_literal_global.1119
+ __block_literal_global.1186
+ __block_literal_global.12467
+ __block_literal_global.12754
+ __block_literal_global.12814
+ __block_literal_global.13067
+ __block_literal_global.13576
+ __block_literal_global.14035
+ __block_literal_global.2135
+ __block_literal_global.2563
+ __block_literal_global.2757
+ __block_literal_global.32.12746
+ __block_literal_global.38.12740
+ __block_literal_global.4.5078
+ __block_literal_global.4256
+ __block_literal_global.4262
+ __block_literal_global.4541
+ __block_literal_global.5076
+ __block_literal_global.5167
+ __block_literal_global.5217
+ __block_literal_global.5693
+ __block_literal_global.6171
+ __block_literal_global.7.9317
+ __block_literal_global.7042
+ __block_literal_global.723
+ __block_literal_global.7373
+ __block_literal_global.75.1156
+ __block_literal_global.7895
+ __block_literal_global.8037
+ __block_literal_global.827
+ __block_literal_global.8349
+ __block_literal_global.838
+ __block_literal_global.9287
+ __block_literal_global.9313
+ __block_literal_global.960
+ __block_literal_global.9881
+ __get_default_input_modes_lock
+ _objc_msgSend$initForKeyboardState:preferredIdentifier:
+ _objc_msgSend$initWithStage:location:radius:timestamp:pathIndex:fingerID:forcedKeyCode:continuousPathState:UUID:
+ _objc_msgSend$touchEventWithStage:location:radius:timestamp:pathIndex:fingerID:forcedKeyCode:continuousPathState:UUID:
+ _objc_msgSend$touchUUID
+ generateIdentifier.count.10150
+ sharedInstance.instance.13577
+ sharedInstance.onceToken.13575
+ sharedInstance.onceToken.8036
+ sharedPreferencesController.once.744
+ sharedPreferencesController.once.781
+ sharedPreferencesController.sharedController.745
+ sharedPreferencesController.sharedController.782
- -[TICandidateRequestToken initForKeyboardState:]
- -[TIKeyboardTouchEvent initWithStage:location:radius:timestamp:pathIndex:fingerID:forcedKeyCode:continuousPathState:]
- __Block_byref_object_copy_.1011
- __Block_byref_object_copy_.11778
- __Block_byref_object_copy_.13273
- __Block_byref_object_copy_.2112
- __Block_byref_object_copy_.3097
- __Block_byref_object_copy_.7301
- __Block_byref_object_copy_.9217
- __Block_byref_object_dispose_.1012
- __Block_byref_object_dispose_.11779
- __Block_byref_object_dispose_.13274
- __Block_byref_object_dispose_.2113
- __Block_byref_object_dispose_.3098
- __Block_byref_object_dispose_.7302
- __Block_byref_object_dispose_.9218
- __ZNKSt3__111__copy_implclB8nn200100IPNS_6vectorI18TIHandwritingPointNS_9allocatorIS3_EEEES7_S7_EENS_4pairIT_T1_EES9_T0_SA_
- __ZNSt3__110unique_ptrINS_11__tree_nodeI8NSHolderI19TIInputContextEntryEPvEENS_22__tree_node_destructorINS_9allocatorIS6_EEEEED1B8nn200100Ev
- __ZNSt3__119__allocate_at_leastB8nn200100INS_9allocatorI18TIHandwritingPointEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS6_m
- __ZNSt3__119__allocate_at_leastB8nn200100INS_9allocatorINS_6vectorI18TIHandwritingPointNS1_IS3_EEEEEEEENS_19__allocation_resultINS_16allocator_traitsIT_E7pointerEEERS9_m
- __ZNSt3__13setI8NSHolderI19TIInputContextEntryENS_4lessIS3_EENS_9allocatorIS3_EEE6insertB8nn200100INS_21__tree_const_iteratorIS3_PNS_11__tree_nodeIS3_PvEElEEEEvT_SG_
- __ZNSt3__16vectorI18TIHandwritingPointNS_9allocatorIS1_EEE11__vallocateB8nn200100Em
- __ZNSt3__16vectorI18TIHandwritingPointNS_9allocatorIS1_EEE20__throw_length_errorB8nn200100Ev
- __ZNSt3__16vectorI18TIHandwritingPointNS_9allocatorIS1_EEEC2B8nn200100ERKS4_
- __ZNSt3__16vectorINS0_I18TIHandwritingPointNS_9allocatorIS1_EEEENS2_IS4_EEE20__throw_length_errorB8nn200100Ev
- __ZNSt3__16vectorINS0_I18TIHandwritingPointNS_9allocatorIS1_EEEENS2_IS4_EEE5clearB8nn200100Ev
- __ZSt28__throw_bad_array_new_lengthB8nn200100v
- __block_literal_global.10048
- __block_literal_global.10231
- __block_literal_global.1113
- __block_literal_global.1180
- __block_literal_global.12455
- __block_literal_global.12742
- __block_literal_global.12801
- __block_literal_global.13052
- __block_literal_global.13561
- __block_literal_global.14014
- __block_literal_global.2128
- __block_literal_global.2558
- __block_literal_global.2752
- __block_literal_global.32.12734
- __block_literal_global.38.12728
- __block_literal_global.4.5074
- __block_literal_global.4252
- __block_literal_global.4258
- __block_literal_global.4537
- __block_literal_global.5072
- __block_literal_global.5162
- __block_literal_global.5212
- __block_literal_global.5688
- __block_literal_global.6168
- __block_literal_global.7.9316
- __block_literal_global.7036
- __block_literal_global.724
- __block_literal_global.7366
- __block_literal_global.75.1150
- __block_literal_global.7888
- __block_literal_global.8030
- __block_literal_global.824
- __block_literal_global.8343
- __block_literal_global.835
- __block_literal_global.9286
- __block_literal_global.9312
- __block_literal_global.954
- __block_literal_global.9878
- _objc_msgSend$initForKeyboardState:
- _objc_msgSend$initWithStage:location:radius:timestamp:pathIndex:fingerID:forcedKeyCode:continuousPathState:
- _objc_retainAutoreleaseReturnValue
- generateIdentifier.count.10139
- sharedInstance.instance.13562
- sharedInstance.onceToken.13560
- sharedInstance.onceToken.8029
- sharedPreferencesController.once.741
- sharedPreferencesController.once.778
- sharedPreferencesController.sharedController.742
- sharedPreferencesController.sharedController.779

```

## UIAccessibility

> `/System/iOSSupport/System/Library/PrivateFrameworks/UIAccessibility.framework/Versions/A/UIAccessibility`

```diff

-3191.7.9.0.0
-  __TEXT.__text: 0x62608
+3191.7.18.0.0
+  __TEXT.__text: 0x62620
   __TEXT.__auth_stubs: 0x1540
-  __TEXT.__objc_methlist: 0x6614
+  __TEXT.__objc_methlist: 0x662c
   __TEXT.__const: 0x2c0
-  __TEXT.__cstring: 0x67d6
+  __TEXT.__cstring: 0x6815
   __TEXT.__oslogstring: 0x2ba6
   __TEXT.__gcc_except_tab: 0xc30
   __TEXT.__dlopen_cstrs: 0x162
   __TEXT.__ustring: 0x14
   __TEXT.__unwind_info: 0x1a50
   __TEXT.__objc_classname: 0xa19
-  __TEXT.__objc_methname: 0x16036
+  __TEXT.__objc_methname: 0x16096
   __TEXT.__objc_methtype: 0x1b12
   __TEXT.__objc_stubs: 0xfd40
   __DATA_CONST.__got: 0xcb8

   __DATA_CONST.__objc_catlist: 0xa8
   __DATA_CONST.__objc_protolist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x51c8
+  __DATA_CONST.__objc_selrefs: 0x51d8
   __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__objc_superrefs: 0xe8
   __DATA_CONST.__objc_arraydata: 0x128
   __AUTH_CONST.__auth_got: 0xab0
   __AUTH_CONST.__const: 0x11c8
-  __AUTH_CONST.__cfstring: 0x5f60
+  __AUTH_CONST.__cfstring: 0x5f80
   __AUTH_CONST.__objc_const: 0x4060
   __AUTH_CONST.__objc_intobj: 0x4b0
   __AUTH_CONST.__objc_dictobj: 0x78

   __AUTH.__objc_data: 0xc80
   __DATA.__objc_ivar: 0x148
   __DATA.__data: 0x508
-  __DATA.__bss: 0x418
+  __DATA.__bss: 0x430
   __DATA.__common: 0x11
   __DATA_DIRTY.__objc_data: 0x4b0
-  __DATA_DIRTY.__bss: 0x258
+  __DATA_DIRTY.__bss: 0x240
   __DATA_DIRTY.__common: 0x23c
   - /System/Library/Frameworks/Accessibility.framework/Versions/A/Accessibility
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 65A0AFB1-F8DB-3F14-A98D-5714390EDE36
-  Functions: 2677
-  Symbols:   6705
+  UUID: 3A6D1EBD-FECC-34A1-87AC-3D5AA2E269AF
+  Functions: 2679
+  Symbols:   6707
   CStrings:  0
 
Symbols:
+ -[NSObject(AXPrivCategory) _accessibilitySetUseAccessibilityFrameForHittest:]
+ -[NSObject(AXPrivCategory) _accessibilityUseAccessibilityFrameForHittest]
+ GCC_except_table1045
+ GCC_except_table1195
+ GCC_except_table120
+ GCC_except_table124
+ GCC_except_table130
+ GCC_except_table1337
+ GCC_except_table142
+ GCC_except_table170
+ GCC_except_table218
+ GCC_except_table221
+ GCC_except_table233
+ GCC_except_table272
+ GCC_except_table292
+ GCC_except_table350
+ GCC_except_table353
+ GCC_except_table426
+ GCC_except_table427
+ GCC_except_table432
+ GCC_except_table465
+ GCC_except_table476
+ GCC_except_table491
+ GCC_except_table499
+ GCC_except_table598
+ GCC_except_table708
+ GCC_except_table719
+ GCC_except_table744
+ GCC_except_table748
+ GCC_except_table76
+ GCC_except_table766
+ GCC_except_table80
+ GCC_except_table805
+ GCC_except_table815
+ GCC_except_table83
+ GCC_except_table846
+ GCC_except_table877
+ GCC_except_table92
+ GCC_except_table96
+ UIAccessibilityStorageKeyShouldUseAccessibilityFrameForHittest_block_invoke.BaseImplementation
+ UIAccessibilityStorageKeyShouldUseAccessibilityFrameForHittest_block_invoke.onceToken
+ UIAccessibilityStorageKeyShouldUseAccessibilityFrameForHittest_block_invoke_2.BaseNSObjectMethod
+ __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke.290
+ __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke.298
+ __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke.303
+ __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke.310
+ __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke_2.304
+ __106-[NSObject(UIAccessibilityElementTraversal) _accessibilityEnumerateSiblingsWithParent:options:usingBlock:]_block_invoke.497
+ __148-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotAncestorsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.402
+ __148-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotAncestorsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.402.cold.1
+ __149-[NSObject(AXPrivCategory) _accessibilityNextOpaqueElementsForTechnology:startElement:direction:searchType:range:shouldScrollToVisible:honorsGroups:]_block_invoke.1390
+ __150-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotDescendantsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.399
+ __150-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotDescendantsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.399.cold.1
+ __150-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotDescendantsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.399.cold.2
+ __150-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotDescendantsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.399.cold.3
+ __174-[NSObject(AXPrivCategory) _accessibilitySearchSubtreesAfterChildElement:direction:searchType:allowOutOfBoundsChild:range:shouldScrollToVisible:honorGroups:updatedContainer:]_block_invoke.1406
+ __174-[NSObject(AXPrivCategory) _accessibilitySearchSubtreesAfterChildElement:direction:searchType:allowOutOfBoundsChild:range:shouldScrollToVisible:honorGroups:updatedContainer:]_block_invoke.1411
+ __60+[UIAccessibilityLegacyLoader _accessibilityLoadSubbundles:]_block_invoke.379
+ __60+[UIAccessibilityLegacyLoader _accessibilityLoadSubbundles:]_block_invoke_2.380
+ __60-[NSObject(AXPrivCategory) _iosAccessibilityAttributeValue:]_block_invoke.1131
+ __60-[NSObject(AXPrivCategory) _iosAccessibilityAttributeValue:]_block_invoke.1131.cold.1
+ __60-[NSObject(AXPrivCategory) _iosAccessibilityAttributeValue:]_block_invoke.1131.cold.2
+ __60-[NSObject(AXPrivCategory) _iosAccessibilityAttributeValue:]_block_invoke.1158
+ __63+[UIAccessibilityLegacyLoader loadExtendedAccessibilityBundles]_block_invoke.318
+ __63+[UIAccessibilityLegacyLoader loadExtendedAccessibilityBundles]_block_invoke.320
+ __79-[NSObject(AXPrivCategory) _accessibilityReplaceCharactersAtCursor:withString:]_block_invoke.1841
+ ___copyElementAtPositionCallback_block_invoke.296
+ ___copyElementAtPositionCallback_block_invoke.304
+ __block_literal_global.1001
+ __block_literal_global.1003
+ __block_literal_global.1032
+ __block_literal_global.1113
+ __block_literal_global.1133
+ __block_literal_global.1161
+ __block_literal_global.1278
+ __block_literal_global.1330
+ __block_literal_global.1332
+ __block_literal_global.1381
+ __block_literal_global.1383
+ __block_literal_global.1387
+ __block_literal_global.1389
+ __block_literal_global.1392
+ __block_literal_global.1398
+ __block_literal_global.1409
+ __block_literal_global.1414
+ __block_literal_global.1430
+ __block_literal_global.1435
+ __block_literal_global.1437
+ __block_literal_global.1443
+ __block_literal_global.1445
+ __block_literal_global.1451
+ __block_literal_global.1535
+ __block_literal_global.1538
+ __block_literal_global.1829
+ __block_literal_global.1837
+ __block_literal_global.1843
+ __block_literal_global.1907
+ __block_literal_global.1926
+ __block_literal_global.1941
+ __block_literal_global.1943
+ __block_literal_global.1946
+ __block_literal_global.1948
+ __block_literal_global.1952
+ __block_literal_global.291
+ __block_literal_global.293
+ __block_literal_global.295
+ __block_literal_global.296
+ __block_literal_global.3024
+ __block_literal_global.306
+ __block_literal_global.307
+ __block_literal_global.310
+ __block_literal_global.321
+ __block_literal_global.3228
+ __block_literal_global.3230
+ __block_literal_global.3232
+ __block_literal_global.3240
+ __block_literal_global.3248
+ __block_literal_global.3251
+ __block_literal_global.3253
+ __block_literal_global.333
+ __block_literal_global.348
+ __block_literal_global.365
+ __block_literal_global.368
+ __block_literal_global.372
+ __block_literal_global.375
+ __block_literal_global.381
+ __block_literal_global.395
+ __block_literal_global.400
+ __block_literal_global.401
+ __block_literal_global.402
+ __block_literal_global.406
+ __block_literal_global.413
+ __block_literal_global.427
+ __block_literal_global.451
+ __block_literal_global.456
+ __block_literal_global.459
+ __block_literal_global.461
+ __block_literal_global.462
+ __block_literal_global.464
+ __block_literal_global.489
+ __block_literal_global.495
+ __block_literal_global.506
+ __block_literal_global.517
+ __block_literal_global.555
+ __block_literal_global.557
+ __block_literal_global.561
+ __block_literal_global.563
+ __block_literal_global.565
+ __block_literal_global.567
+ __block_literal_global.569
+ __block_literal_global.613
+ __block_literal_global.623
+ __block_literal_global.692
+ __block_literal_global.740
+ __block_literal_global.742
+ __block_literal_global.749
+ __block_literal_global.756
+ __block_literal_global.773
+ __block_literal_global.777
+ __block_literal_global.779
+ __block_literal_global.786
+ __block_literal_global.886
+ __block_literal_global.953
+ __block_literal_global.984
+ __block_literal_global.992
- GCC_except_table1043
- GCC_except_table118
- GCC_except_table1193
- GCC_except_table122
- GCC_except_table126
- GCC_except_table1335
- GCC_except_table140
- GCC_except_table168
- GCC_except_table216
- GCC_except_table219
- GCC_except_table231
- GCC_except_table270
- GCC_except_table290
- GCC_except_table348
- GCC_except_table351
- GCC_except_table423
- GCC_except_table424
- GCC_except_table430
- GCC_except_table463
- GCC_except_table474
- GCC_except_table485
- GCC_except_table497
- GCC_except_table596
- GCC_except_table706
- GCC_except_table717
- GCC_except_table74
- GCC_except_table742
- GCC_except_table746
- GCC_except_table764
- GCC_except_table78
- GCC_except_table803
- GCC_except_table81
- GCC_except_table813
- GCC_except_table844
- GCC_except_table875
- GCC_except_table88
- GCC_except_table94
- UIAccessibilityStorageKeyShouldHittestFallBackToNearestChild_block_invoke.BaseImplementation
- UIAccessibilityStorageKeyShouldHittestFallBackToNearestChild_block_invoke.onceToken
- UIAccessibilityStorageKeyShouldHittestFallBackToNearestChild_block_invoke_2.BaseNSObjectMethod
- __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke.281
- __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke.289
- __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke.294
- __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke.301
- __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke_2.295
- __106-[NSObject(UIAccessibilityElementTraversal) _accessibilityEnumerateSiblingsWithParent:options:usingBlock:]_block_invoke.488
- __148-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotAncestorsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.393
- __148-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotAncestorsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.393.cold.1
- __149-[NSObject(AXPrivCategory) _accessibilityNextOpaqueElementsForTechnology:startElement:direction:searchType:range:shouldScrollToVisible:honorsGroups:]_block_invoke.1378
- __150-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotDescendantsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.390
- __150-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotDescendantsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.390.cold.1
- __150-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotDescendantsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.390.cold.2
- __150-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotDescendantsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.390.cold.3
- __174-[NSObject(AXPrivCategory) _accessibilitySearchSubtreesAfterChildElement:direction:searchType:allowOutOfBoundsChild:range:shouldScrollToVisible:honorGroups:updatedContainer:]_block_invoke.1394
- __174-[NSObject(AXPrivCategory) _accessibilitySearchSubtreesAfterChildElement:direction:searchType:allowOutOfBoundsChild:range:shouldScrollToVisible:honorGroups:updatedContainer:]_block_invoke.1399
- __60+[UIAccessibilityLegacyLoader _accessibilityLoadSubbundles:]_block_invoke.370
- __60+[UIAccessibilityLegacyLoader _accessibilityLoadSubbundles:]_block_invoke_2.371
- __60-[NSObject(AXPrivCategory) _iosAccessibilityAttributeValue:]_block_invoke.1119
- __60-[NSObject(AXPrivCategory) _iosAccessibilityAttributeValue:]_block_invoke.1119.cold.1
- __60-[NSObject(AXPrivCategory) _iosAccessibilityAttributeValue:]_block_invoke.1119.cold.2
- __60-[NSObject(AXPrivCategory) _iosAccessibilityAttributeValue:]_block_invoke.1146
- __63+[UIAccessibilityLegacyLoader loadExtendedAccessibilityBundles]_block_invoke.309
- __63+[UIAccessibilityLegacyLoader loadExtendedAccessibilityBundles]_block_invoke.311
- __79-[NSObject(AXPrivCategory) _accessibilityReplaceCharactersAtCursor:withString:]_block_invoke.1829
- ___copyElementAtPositionCallback_block_invoke.287
- ___copyElementAtPositionCallback_block_invoke.295
- __block_literal_global.1020
- __block_literal_global.1101
- __block_literal_global.1121
- __block_literal_global.1149
- __block_literal_global.1266
- __block_literal_global.1318
- __block_literal_global.1320
- __block_literal_global.1359
- __block_literal_global.1363
- __block_literal_global.1365
- __block_literal_global.1369
- __block_literal_global.1380
- __block_literal_global.1386
- __block_literal_global.1390
- __block_literal_global.1397
- __block_literal_global.1418
- __block_literal_global.1423
- __block_literal_global.1425
- __block_literal_global.1427
- __block_literal_global.1431
- __block_literal_global.1433
- __block_literal_global.1523
- __block_literal_global.1526
- __block_literal_global.1817
- __block_literal_global.1819
- __block_literal_global.1825
- __block_literal_global.1895
- __block_literal_global.1914
- __block_literal_global.1929
- __block_literal_global.1931
- __block_literal_global.1934
- __block_literal_global.1936
- __block_literal_global.1940
- __block_literal_global.282
- __block_literal_global.283
- __block_literal_global.284
- __block_literal_global.286
- __block_literal_global.287
- __block_literal_global.289
- __block_literal_global.294
- __block_literal_global.297
- __block_literal_global.3010
- __block_literal_global.315
- __block_literal_global.3214
- __block_literal_global.3216
- __block_literal_global.3218
- __block_literal_global.3226
- __block_literal_global.3234
- __block_literal_global.3237
- __block_literal_global.3239
- __block_literal_global.339
- __block_literal_global.350
- __block_literal_global.354
- __block_literal_global.356
- __block_literal_global.366
- __block_literal_global.369
- __block_literal_global.382
- __block_literal_global.384
- __block_literal_global.386
- __block_literal_global.390
- __block_literal_global.392
- __block_literal_global.394
- __block_literal_global.404
- __block_literal_global.418
- __block_literal_global.439
- __block_literal_global.444
- __block_literal_global.449
- __block_literal_global.450
- __block_literal_global.453
- __block_literal_global.455
- __block_literal_global.480
- __block_literal_global.486
- __block_literal_global.497
- __block_literal_global.508
- __block_literal_global.546
- __block_literal_global.548
- __block_literal_global.549
- __block_literal_global.552
- __block_literal_global.554
- __block_literal_global.556
- __block_literal_global.560
- __block_literal_global.604
- __block_literal_global.614
- __block_literal_global.683
- __block_literal_global.728
- __block_literal_global.730
- __block_literal_global.737
- __block_literal_global.744
- __block_literal_global.761
- __block_literal_global.765
- __block_literal_global.767
- __block_literal_global.774
- __block_literal_global.874
- __block_literal_global.941
- __block_literal_global.972
- __block_literal_global.980
- __block_literal_global.989
- __block_literal_global.991

```

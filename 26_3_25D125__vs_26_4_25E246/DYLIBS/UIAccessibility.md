## UIAccessibility

> `/System/iOSSupport/System/Library/PrivateFrameworks/UIAccessibility.framework/Versions/A/UIAccessibility`

```diff

-3191.7.24.0.0
-  __TEXT.__text: 0x62620
-  __TEXT.__auth_stubs: 0x1540
-  __TEXT.__objc_methlist: 0x662c
+3191.25.1.0.0
+  __TEXT.__text: 0x66e34
+  __TEXT.__auth_stubs: 0x14e0
+  __TEXT.__objc_methlist: 0x667c
   __TEXT.__const: 0x2c0
-  __TEXT.__cstring: 0x6815
+  __TEXT.__cstring: 0x698c
   __TEXT.__oslogstring: 0x2ba6
-  __TEXT.__gcc_except_tab: 0xc30
+  __TEXT.__gcc_except_tab: 0xc60
   __TEXT.__dlopen_cstrs: 0x162
   __TEXT.__ustring: 0x14
-  __TEXT.__unwind_info: 0x1a50
+  __TEXT.__unwind_info: 0x1b80
   __TEXT.__objc_classname: 0xa19
-  __TEXT.__objc_methname: 0x16096
-  __TEXT.__objc_methtype: 0x1b12
-  __TEXT.__objc_stubs: 0xfd40
-  __DATA_CONST.__got: 0xcb8
-  __DATA_CONST.__const: 0x14e8
+  __TEXT.__objc_methname: 0x16272
+  __TEXT.__objc_methtype: 0x1b2b
+  __TEXT.__objc_stubs: 0xfea0
+  __DATA_CONST.__got: 0xcc0
+  __DATA_CONST.__const: 0x1510
   __DATA_CONST.__objc_classlist: 0x1b8
   __DATA_CONST.__objc_catlist: 0xa8
   __DATA_CONST.__objc_protolist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x51d8
+  __DATA_CONST.__objc_selrefs: 0x5238
   __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__objc_superrefs: 0xe8
   __DATA_CONST.__objc_arraydata: 0x128
-  __AUTH_CONST.__auth_got: 0xab0
-  __AUTH_CONST.__const: 0x11c8
-  __AUTH_CONST.__cfstring: 0x5f80
-  __AUTH_CONST.__objc_const: 0x4060
+  __AUTH_CONST.__auth_got: 0xa80
+  __AUTH_CONST.__const: 0x11e8
+  __AUTH_CONST.__cfstring: 0x6040
+  __AUTH_CONST.__objc_const: 0x4078
   __AUTH_CONST.__objc_intobj: 0x4b0
   __AUTH_CONST.__objc_dictobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH.__objc_data: 0xc80
   __DATA.__objc_ivar: 0x148
   __DATA.__data: 0x508
-  __DATA.__bss: 0x430
+  __DATA.__bss: 0x418
   __DATA.__common: 0x11
   __DATA_DIRTY.__objc_data: 0x4b0
-  __DATA_DIRTY.__bss: 0x240
+  __DATA_DIRTY.__bss: 0x258
   __DATA_DIRTY.__common: 0x23c
   - /System/Library/Frameworks/Accessibility.framework/Versions/A/Accessibility
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 7E412B0F-3C93-3BAD-8413-D0939788AB5A
-  Functions: 2679
-  Symbols:   6707
+  UUID: DC154962-B524-368F-BEED-CFF567590294
+  Functions: 2706
+  Symbols:   6752
   CStrings:  0
 
Symbols:
+ -[NSObject(AXPrivCategory) _accessibilityPostNotification:object:]
+ -[NSObject(AXPrivCategory) _accessibilityVisiblePointHitTestingAllWindows]
+ -[NSObject(AXPrivCategory) _accessibilityVisiblePointHitTestingAnyElement:shouldCheckAllWindows:]
+ -[NSObject(AXPrivCategory) _browserEngineCustomActions]
+ -[NSObject(AXPrivCategory) _browserEngineCustomContent]
+ GCC_except_table1052
+ GCC_except_table1202
+ GCC_except_table1344
+ GCC_except_table206
+ GCC_except_table219
+ GCC_except_table222
+ GCC_except_table234
+ GCC_except_table273
+ GCC_except_table294
+ GCC_except_table296
+ GCC_except_table356
+ GCC_except_table359
+ GCC_except_table431
+ GCC_except_table433
+ GCC_except_table438
+ GCC_except_table471
+ GCC_except_table483
+ GCC_except_table494
+ GCC_except_table496
+ GCC_except_table498
+ GCC_except_table506
+ GCC_except_table605
+ GCC_except_table715
+ GCC_except_table726
+ GCC_except_table751
+ GCC_except_table755
+ GCC_except_table773
+ GCC_except_table812
+ GCC_except_table822
+ GCC_except_table853
+ GCC_except_table884
+ _OBJC_CLASS_$_AXCustomContent
+ _OUTLINED_FUNCTION_31
+ _OUTLINED_FUNCTION_32
+ _OUTLINED_FUNCTION_33
+ _OUTLINED_FUNCTION_34
+ _OUTLINED_FUNCTION_35
+ _OUTLINED_FUNCTION_36
+ _OUTLINED_FUNCTION_37
+ _OUTLINED_FUNCTION_38
+ _OUTLINED_FUNCTION_39
+ _OUTLINED_FUNCTION_40
+ _OUTLINED_FUNCTION_41
+ __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke.329
+ __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke.337
+ __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke.342
+ __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke.349
+ __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke_2.343
+ __106-[NSObject(UIAccessibilityElementTraversal) _accessibilityEnumerateSiblingsWithParent:options:usingBlock:]_block_invoke.536
+ __148-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotAncestorsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.441
+ __148-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotAncestorsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.441.cold.1
+ __149-[NSObject(AXPrivCategory) _accessibilityNextOpaqueElementsForTechnology:startElement:direction:searchType:range:shouldScrollToVisible:honorsGroups:]_block_invoke.1450
+ __150-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotDescendantsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.438
+ __150-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotDescendantsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.438.cold.1
+ __150-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotDescendantsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.438.cold.2
+ __150-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotDescendantsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.438.cold.3
+ __174-[NSObject(AXPrivCategory) _accessibilitySearchSubtreesAfterChildElement:direction:searchType:allowOutOfBoundsChild:range:shouldScrollToVisible:honorGroups:updatedContainer:]_block_invoke.1466
+ __174-[NSObject(AXPrivCategory) _accessibilitySearchSubtreesAfterChildElement:direction:searchType:allowOutOfBoundsChild:range:shouldScrollToVisible:honorGroups:updatedContainer:]_block_invoke.1471
+ __60+[UIAccessibilityLegacyLoader _accessibilityLoadSubbundles:]_block_invoke.418
+ __60+[UIAccessibilityLegacyLoader _accessibilityLoadSubbundles:]_block_invoke_2.419
+ __60-[NSObject(AXPrivCategory) _iosAccessibilityAttributeValue:]_block_invoke.1182
+ __60-[NSObject(AXPrivCategory) _iosAccessibilityAttributeValue:]_block_invoke.1182.cold.1
+ __60-[NSObject(AXPrivCategory) _iosAccessibilityAttributeValue:]_block_invoke.1182.cold.2
+ __60-[NSObject(AXPrivCategory) _iosAccessibilityAttributeValue:]_block_invoke.1209
+ __63+[UIAccessibilityLegacyLoader loadExtendedAccessibilityBundles]_block_invoke.357
+ __63+[UIAccessibilityLegacyLoader loadExtendedAccessibilityBundles]_block_invoke.359
+ __79-[NSObject(AXPrivCategory) _accessibilityReplaceCharactersAtCursor:withString:]_block_invoke.1904
+ __AXIsWebTouchContainerType
+ ___53-[NSObject(AXPrivCategory) _accessibilityOrientation]_block_invoke
+ ___55-[NSObject(AXPrivCategory) _browserEngineCustomActions]_block_invoke
+ ___AXStringForVariables
+ ____axuiElementForNotificationData_block_invoke_2
+ ___block_descriptor_48_e8_32w40w_e37_B16?0"UIAccessibilityCustomAction"8lw32l8w40l8
+ ___copyElementAtPositionCallback_block_invoke.335
+ ___copyElementAtPositionCallback_block_invoke.343
+ __block_literal_global.1004
+ __block_literal_global.1035
+ __block_literal_global.1043
+ __block_literal_global.1052
+ __block_literal_global.1054
+ __block_literal_global.1083
+ __block_literal_global.1164
+ __block_literal_global.1184
+ __block_literal_global.1212
+ __block_literal_global.1338
+ __block_literal_global.1390
+ __block_literal_global.1431
+ __block_literal_global.1441
+ __block_literal_global.1447
+ __block_literal_global.1449
+ __block_literal_global.1452
+ __block_literal_global.1458
+ __block_literal_global.1462
+ __block_literal_global.1469
+ __block_literal_global.1474
+ __block_literal_global.1490
+ __block_literal_global.1495
+ __block_literal_global.1497
+ __block_literal_global.1499
+ __block_literal_global.1503
+ __block_literal_global.1505
+ __block_literal_global.1511
+ __block_literal_global.1595
+ __block_literal_global.1598
+ __block_literal_global.1892
+ __block_literal_global.1894
+ __block_literal_global.1900
+ __block_literal_global.1906
+ __block_literal_global.1970
+ __block_literal_global.1989
+ __block_literal_global.2004
+ __block_literal_global.2006
+ __block_literal_global.2009
+ __block_literal_global.2011
+ __block_literal_global.2015
+ __block_literal_global.3094
+ __block_literal_global.330
+ __block_literal_global.3304
+ __block_literal_global.3306
+ __block_literal_global.3308
+ __block_literal_global.331
+ __block_literal_global.3316
+ __block_literal_global.332
+ __block_literal_global.3324
+ __block_literal_global.3327
+ __block_literal_global.3329
+ __block_literal_global.334
+ __block_literal_global.335
+ __block_literal_global.337
+ __block_literal_global.340
+ __block_literal_global.342
+ __block_literal_global.345
+ __block_literal_global.346
+ __block_literal_global.349
+ __block_literal_global.351
+ __block_literal_global.360
+ __block_literal_global.374
+ __block_literal_global.387
+ __block_literal_global.398
+ __block_literal_global.404
+ __block_literal_global.407
+ __block_literal_global.411
+ __block_literal_global.414
+ __block_literal_global.420
+ __block_literal_global.430
+ __block_literal_global.432
+ __block_literal_global.434
+ __block_literal_global.439
+ __block_literal_global.440
+ __block_literal_global.441
+ __block_literal_global.445
+ __block_literal_global.452
+ __block_literal_global.466
+ __block_literal_global.490
+ __block_literal_global.498
+ __block_literal_global.500
+ __block_literal_global.501
+ __block_literal_global.503
+ __block_literal_global.528
+ __block_literal_global.534
+ __block_literal_global.545
+ __block_literal_global.556
+ __block_literal_global.594
+ __block_literal_global.596
+ __block_literal_global.601
+ __block_literal_global.604
+ __block_literal_global.606
+ __block_literal_global.608
+ __block_literal_global.610
+ __block_literal_global.612
+ __block_literal_global.652
+ __block_literal_global.662
+ __block_literal_global.735
+ __block_literal_global.781
+ __block_literal_global.783
+ __block_literal_global.790
+ __block_literal_global.807
+ __block_literal_global.824
+ __block_literal_global.828
+ __block_literal_global.830
+ __block_literal_global.837
+ __block_literal_global.937
+ _objc_msgSend$_accessibilityPostNotification:object:
+ _objc_msgSend$_accessibilityUnignoredDescendant
+ _objc_msgSend$_accessibilityVisiblePointHitTestingAllWindows
+ _objc_msgSend$_accessibilityVisiblePointHitTestingAnyElement:shouldCheckAllWindows:
+ _objc_msgSend$_browserEngineCustomActions
+ _objc_msgSend$_browserEngineCustomContent
+ _objc_msgSend$browserAccessibilityDetailsElements
+ _objc_msgSend$browserAccessibilityOrientation
+ _objc_msgSend$componentsSeparatedByCharactersInSet:
+ _objc_msgSend$customContentWithLabel:value:
+ _objc_msgSend$initWithName:actionHandler:
- GCC_except_table1045
- GCC_except_table1195
- GCC_except_table1337
- GCC_except_table218
- GCC_except_table221
- GCC_except_table233
- GCC_except_table272
- GCC_except_table292
- GCC_except_table350
- GCC_except_table353
- GCC_except_table425
- GCC_except_table426
- GCC_except_table427
- GCC_except_table465
- GCC_except_table476
- GCC_except_table487
- GCC_except_table489
- GCC_except_table491
- GCC_except_table499
- GCC_except_table598
- GCC_except_table708
- GCC_except_table719
- GCC_except_table744
- GCC_except_table748
- GCC_except_table766
- GCC_except_table805
- GCC_except_table815
- GCC_except_table846
- GCC_except_table877
- __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke.290
- __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke.298
- __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke.303
- __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke.310
- __104+[UIAccessibilityLoader _performInitialAccessibilityBundleLoad:monitorForFutureLoadEvents:trackingMode:]_block_invoke_2.304
- __106-[NSObject(UIAccessibilityElementTraversal) _accessibilityEnumerateSiblingsWithParent:options:usingBlock:]_block_invoke.497
- __148-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotAncestorsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.402
- __148-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotAncestorsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.402.cold.1
- __149-[NSObject(AXPrivCategory) _accessibilityNextOpaqueElementsForTechnology:startElement:direction:searchType:range:shouldScrollToVisible:honorsGroups:]_block_invoke.1390
- __150-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotDescendantsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.399
- __150-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotDescendantsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.399.cold.1
- __150-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotDescendantsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.399.cold.2
- __150-[NSObject(UIAccessibilityAutomation) _accessibilityUserTestingSnapshotDescendantsWithAttributes:maxDepth:maxChildren:maxArrayCount:honorsModalViews:]_block_invoke.399.cold.3
- __174-[NSObject(AXPrivCategory) _accessibilitySearchSubtreesAfterChildElement:direction:searchType:allowOutOfBoundsChild:range:shouldScrollToVisible:honorGroups:updatedContainer:]_block_invoke.1406
- __174-[NSObject(AXPrivCategory) _accessibilitySearchSubtreesAfterChildElement:direction:searchType:allowOutOfBoundsChild:range:shouldScrollToVisible:honorGroups:updatedContainer:]_block_invoke.1411
- __60+[UIAccessibilityLegacyLoader _accessibilityLoadSubbundles:]_block_invoke.379
- __60+[UIAccessibilityLegacyLoader _accessibilityLoadSubbundles:]_block_invoke_2.380
- __60-[NSObject(AXPrivCategory) _iosAccessibilityAttributeValue:]_block_invoke.1131
- __60-[NSObject(AXPrivCategory) _iosAccessibilityAttributeValue:]_block_invoke.1131.cold.1
- __60-[NSObject(AXPrivCategory) _iosAccessibilityAttributeValue:]_block_invoke.1131.cold.2
- __60-[NSObject(AXPrivCategory) _iosAccessibilityAttributeValue:]_block_invoke.1158
- __63+[UIAccessibilityLegacyLoader loadExtendedAccessibilityBundles]_block_invoke.318
- __63+[UIAccessibilityLegacyLoader loadExtendedAccessibilityBundles]_block_invoke.320
- __79-[NSObject(AXPrivCategory) _accessibilityReplaceCharactersAtCursor:withString:]_block_invoke.1841
- ___copyElementAtPositionCallback_block_invoke.296
- ___copyElementAtPositionCallback_block_invoke.304
- __block_literal_global.1001
- __block_literal_global.1003
- __block_literal_global.1032
- __block_literal_global.1113
- __block_literal_global.1133
- __block_literal_global.1161
- __block_literal_global.1278
- __block_literal_global.1330
- __block_literal_global.1332
- __block_literal_global.1371
- __block_literal_global.1375
- __block_literal_global.1377
- __block_literal_global.1381
- __block_literal_global.1383
- __block_literal_global.1387
- __block_literal_global.1389
- __block_literal_global.1398
- __block_literal_global.1402
- __block_literal_global.1409
- __block_literal_global.1414
- __block_literal_global.1430
- __block_literal_global.1439
- __block_literal_global.1445
- __block_literal_global.1451
- __block_literal_global.1535
- __block_literal_global.1538
- __block_literal_global.1829
- __block_literal_global.1831
- __block_literal_global.1837
- __block_literal_global.1843
- __block_literal_global.1907
- __block_literal_global.1926
- __block_literal_global.1941
- __block_literal_global.1943
- __block_literal_global.1946
- __block_literal_global.1948
- __block_literal_global.1952
- __block_literal_global.291
- __block_literal_global.292
- __block_literal_global.293
- __block_literal_global.295
- __block_literal_global.296
- __block_literal_global.298
- __block_literal_global.301
- __block_literal_global.3024
- __block_literal_global.303
- __block_literal_global.306
- __block_literal_global.307
- __block_literal_global.310
- __block_literal_global.312
- __block_literal_global.321
- __block_literal_global.3228
- __block_literal_global.3230
- __block_literal_global.3232
- __block_literal_global.324
- __block_literal_global.3240
- __block_literal_global.3248
- __block_literal_global.3251
- __block_literal_global.3253
- __block_literal_global.333
- __block_literal_global.348
- __block_literal_global.359
- __block_literal_global.365
- __block_literal_global.368
- __block_literal_global.372
- __block_literal_global.375
- __block_literal_global.381
- __block_literal_global.391
- __block_literal_global.393
- __block_literal_global.395
- __block_literal_global.400
- __block_literal_global.401
- __block_literal_global.406
- __block_literal_global.413
- __block_literal_global.427
- __block_literal_global.451
- __block_literal_global.456
- __block_literal_global.459
- __block_literal_global.461
- __block_literal_global.462
- __block_literal_global.464
- __block_literal_global.489
- __block_literal_global.506
- __block_literal_global.517
- __block_literal_global.555
- __block_literal_global.557
- __block_literal_global.558
- __block_literal_global.561
- __block_literal_global.563
- __block_literal_global.565
- __block_literal_global.567
- __block_literal_global.569
- __block_literal_global.613
- __block_literal_global.623
- __block_literal_global.692
- __block_literal_global.740
- __block_literal_global.742
- __block_literal_global.749
- __block_literal_global.756
- __block_literal_global.773
- __block_literal_global.777
- __block_literal_global.779
- __block_literal_global.786
- __block_literal_global.886
- __block_literal_global.953
- __block_literal_global.984
- __block_literal_global.992
- _objc_claimAutoreleasedReturnValue
- _objc_retainAutoreleaseReturnValue
- _objc_retain_x3
- _objc_retain_x4
- _objc_retain_x5
- _objc_retain_x6
- _objc_retain_x8
- _objc_retain_x9

```

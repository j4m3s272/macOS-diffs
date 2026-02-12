## ShareKit

> `/System/Library/PrivateFrameworks/ShareKit.framework/Versions/A/ShareKit`

```diff

-2093.10.1.1.3
-  __TEXT.__text: 0x7dbe4
+2094.20.72.2.1
+  __TEXT.__text: 0x7e254
   __TEXT.__auth_stubs: 0xd10
-  __TEXT.__objc_methlist: 0x592c
+  __TEXT.__objc_methlist: 0x593c
   __TEXT.__const: 0x1ec
-  __TEXT.__cstring: 0x448f
+  __TEXT.__cstring: 0x44af
   __TEXT.__gcc_except_tab: 0x1710
-  __TEXT.__oslogstring: 0x608a
+  __TEXT.__oslogstring: 0x60f1
   __TEXT.__ustring: 0x128
   __TEXT.__dlopen_cstrs: 0x52
-  __TEXT.__unwind_info: 0x1b38
+  __TEXT.__unwind_info: 0x1b40
   __TEXT.__objc_classname: 0xbf4
-  __TEXT.__objc_methname: 0x129e3
+  __TEXT.__objc_methname: 0x12a28
   __TEXT.__objc_methtype: 0x2df0
-  __TEXT.__objc_stubs: 0xed20
-  __DATA_CONST.__got: 0x8a8
+  __TEXT.__objc_stubs: 0xed80
+  __DATA_CONST.__got: 0x8d0
   __DATA_CONST.__const: 0x3b0
   __DATA_CONST.__objc_classlist: 0x258
   __DATA_CONST.__objc_catlist: 0x70
   __DATA_CONST.__objc_protolist: 0x108
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4648
+  __DATA_CONST.__objc_selrefs: 0x4658
   __DATA_CONST.__objc_protorefs: 0x50
   __DATA_CONST.__objc_superrefs: 0x1a0
   __DATA_CONST.__objc_arraydata: 0x68
   __AUTH_CONST.__auth_got: 0x698
   __AUTH_CONST.__const: 0x2da0
-  __AUTH_CONST.__cfstring: 0x4a40
-  __AUTH_CONST.__objc_const: 0xad48
+  __AUTH_CONST.__cfstring: 0x4ac0
+  __AUTH_CONST.__objc_const: 0xad40
   __AUTH_CONST.__objc_doubleobj: 0x70
   __AUTH_CONST.__objc_intobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0xa8

   - /System/Library/PrivateFrameworks/ViewBridge.framework/Versions/A/ViewBridge
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 19496598-06A0-394E-BDCC-62174BB2696F
-  Functions: 2504
-  Symbols:   6749
+  UUID: 826C8EF1-D12C-369D-96D8-C2E93655A811
+  Functions: 2506
+  Symbols:   6754
   CStrings:  0
 
Symbols:
+ +[SHKBuiltInSharingServicesHelper builtInSharingServiceForIdentifier:]
+ +[SHKSharingServicePicker _setIconServicesInformationIfPossibleForSharingService:transport:]
+ -[SHKSharingService _fetchExtensionImage]
+ -[SHKSharingService _rederiveIconServicesInformation]
+ GCC_except_table106
+ GCC_except_table150
+ GCC_except_table157
+ GCC_except_table171
+ GCC_except_table183
+ GCC_except_table33
+ GCC_except_table36
+ GCC_except_table404
+ GCC_except_table48
+ GCC_except_table5
+ GCC_except_table58
+ GCC_except_table80
+ __109+[SHKBuiltInSharingServicesHelper addBuiltInServicesToServices:forItems:collaborationItems:queue:completion:]_block_invoke.21
+ __109+[SHKBuiltInSharingServicesHelper addBuiltInServicesToServices:forItems:collaborationItems:queue:completion:]_block_invoke.25
+ __137+[SHKSharingService sharingServicesWithIdentifier:attributes:matchingDictionary:attributeStore:invokedByPicker:allowInactive:completion:]_block_invoke.544
+ __148+[SHKSharingService recursivelyAddServicesFromPlugIns:withCurrentIndex:legacyPlugInDict:compatibleWithUserDict:toServices:allowInactive:completion:]_block_invoke.536
+ __41-[SHKSharingService setupExtensionBlocks]_block_invoke.634
+ __41-[SHKSharingService setupExtensionBlocks]_block_invoke.638
+ __41-[SHKSharingService setupExtensionBlocks]_block_invoke.642
+ __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.726
+ __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.726.cold.1
+ __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.726.cold.2
+ __51-[SHKSharingService performCustomServiceWithItems:]_block_invoke.677
+ __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.689
+ __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.690
+ __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.697
+ __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.698
+ __55-[SHKSharingService executeHandler:onTimeoutInSeconds:]_block_invoke.623
+ __62-[SHKSharingService launchExtensionWithExtensionItem:options:]_block_invoke.709
+ __66+[SHKSharingService sharingServiceNamed:allowInactive:completion:]_block_invoke.326
+ __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke.550
+ __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke.551
+ __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke.552
+ __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke.554
+ __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke_2.553
+ __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.762
+ __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.766
+ __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.778
+ __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.787
+ __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.789
+ __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.792
+ __84+[SHKBuiltInSharingServicesHelper builtInSharingServicesOnQueueForItems:completion:]_block_invoke.31
+ __block_literal_global.1030
+ __block_literal_global.1034
+ __block_literal_global.1068
+ __block_literal_global.332
+ __block_literal_global.394
+ __block_literal_global.466
+ __block_literal_global.573
+ __block_literal_global.583
+ __block_literal_global.617
+ _objc_msgSend$_fetchExtensionImage
+ _objc_msgSend$_rederiveIconServicesInformation
+ _objc_msgSend$_setIconServicesInformationIfPossibleForSharingService:transport:
+ _objc_msgSend$builtInSharingServiceForIdentifier:
- -[SHKSharingService _fetchExtensionImageAllowingIconServices:]
- -[SHKSharingServicePicker shouldShowProgressForCollaborationPerformer:]
- GCC_except_table107
- GCC_except_table151
- GCC_except_table158
- GCC_except_table172
- GCC_except_table181
- GCC_except_table184
- GCC_except_table19
- GCC_except_table28
- GCC_except_table32
- GCC_except_table403
- GCC_except_table81
- __109+[SHKBuiltInSharingServicesHelper addBuiltInServicesToServices:forItems:collaborationItems:queue:completion:]_block_invoke.12
- __109+[SHKBuiltInSharingServicesHelper addBuiltInServicesToServices:forItems:collaborationItems:queue:completion:]_block_invoke.8
- __137+[SHKSharingService sharingServicesWithIdentifier:attributes:matchingDictionary:attributeStore:invokedByPicker:allowInactive:completion:]_block_invoke.529
- __148+[SHKSharingService recursivelyAddServicesFromPlugIns:withCurrentIndex:legacyPlugInDict:compatibleWithUserDict:toServices:allowInactive:completion:]_block_invoke.521
- __41-[SHKSharingService setupExtensionBlocks]_block_invoke.619
- __41-[SHKSharingService setupExtensionBlocks]_block_invoke.623
- __41-[SHKSharingService setupExtensionBlocks]_block_invoke.627
- __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.711
- __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.711.cold.1
- __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.711.cold.2
- __51-[SHKSharingService performCustomServiceWithItems:]_block_invoke.662
- __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.674
- __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.675
- __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.682
- __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.683
- __55-[SHKSharingService executeHandler:onTimeoutInSeconds:]_block_invoke.608
- __62-[SHKSharingService launchExtensionWithExtensionItem:options:]_block_invoke.694
- __66+[SHKSharingService sharingServiceNamed:allowInactive:completion:]_block_invoke.323
- __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke.535
- __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke.536
- __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke.537
- __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke.539
- __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke_2.538
- __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.747
- __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.751
- __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.763
- __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.772
- __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.774
- __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.777
- __84+[SHKBuiltInSharingServicesHelper builtInSharingServicesOnQueueForItems:completion:]_block_invoke.18
- __block_literal_global.1027
- __block_literal_global.1031
- __block_literal_global.1065
- __block_literal_global.329
- __block_literal_global.391
- __block_literal_global.463
- __block_literal_global.558
- __block_literal_global.568
- __block_literal_global.602
- _objc_msgSend$_fetchExtensionImageAllowingIconServices:

```

## ShareKit

> `/System/Library/PrivateFrameworks/ShareKit.framework/Versions/A/ShareKit`

```diff

-2094.20.72.2.1
+2094.30.41.1.5
   __TEXT.__text: 0x7e254
   __TEXT.__auth_stubs: 0xd10
-  __TEXT.__objc_methlist: 0x593c
+  __TEXT.__objc_methlist: 0x594c
   __TEXT.__const: 0x1ec
   __TEXT.__cstring: 0x44af
   __TEXT.__gcc_except_tab: 0x1710

   __TEXT.__dlopen_cstrs: 0x52
   __TEXT.__unwind_info: 0x1b40
   __TEXT.__objc_classname: 0xbf4
-  __TEXT.__objc_methname: 0x12a28
+  __TEXT.__objc_methname: 0x12a47
   __TEXT.__objc_methtype: 0x2df0
   __TEXT.__objc_stubs: 0xed80
   __DATA_CONST.__got: 0x8d0

   __DATA_CONST.__objc_catlist: 0x70
   __DATA_CONST.__objc_protolist: 0x108
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4658
+  __DATA_CONST.__objc_selrefs: 0x4660
   __DATA_CONST.__objc_protorefs: 0x50
   __DATA_CONST.__objc_superrefs: 0x1a0
   __DATA_CONST.__objc_arraydata: 0x68
   __AUTH_CONST.__auth_got: 0x698
   __AUTH_CONST.__const: 0x2da0
   __AUTH_CONST.__cfstring: 0x4ac0
-  __AUTH_CONST.__objc_const: 0xad40
+  __AUTH_CONST.__objc_const: 0xad48
   __AUTH_CONST.__objc_doubleobj: 0x70
   __AUTH_CONST.__objc_intobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0xa8

   - /System/Library/PrivateFrameworks/ViewBridge.framework/Versions/A/ViewBridge
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 826C8EF1-D12C-369D-96D8-C2E93655A811
+  UUID: 8722B074-8D30-3042-9D6B-BC4BCDB609C5
   Functions: 2506
   Symbols:   6754
   CStrings:  0
Symbols:
+ __137+[SHKSharingService sharingServicesWithIdentifier:attributes:matchingDictionary:attributeStore:invokedByPicker:allowInactive:completion:]_block_invoke.545
+ __148+[SHKSharingService recursivelyAddServicesFromPlugIns:withCurrentIndex:legacyPlugInDict:compatibleWithUserDict:toServices:allowInactive:completion:]_block_invoke.537
+ __33-[SHKHostExtensionContext remote]_block_invoke.243
+ __41-[SHKSharingService setupExtensionBlocks]_block_invoke.635
+ __41-[SHKSharingService setupExtensionBlocks]_block_invoke.639
+ __41-[SHKSharingService setupExtensionBlocks]_block_invoke.643
+ __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.727
+ __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.727.cold.1
+ __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.727.cold.2
+ __51-[SHKSharingService performCustomServiceWithItems:]_block_invoke.678
+ __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.691
+ __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.699
+ __55-[SHKSharingService executeHandler:onTimeoutInSeconds:]_block_invoke.624
+ __62-[SHKSharingService launchExtensionWithExtensionItem:options:]_block_invoke.710
+ __66+[SHKSharingService sharingServiceNamed:allowInactive:completion:]_block_invoke.327
+ __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke.553
+ __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke.555
+ __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke_2.554
+ __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.763
+ __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.767
+ __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.779
+ __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.788
+ __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.790
+ __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.793
+ __block_literal_global.285
+ __block_literal_global.333
+ __block_literal_global.395
+ __block_literal_global.467
+ __block_literal_global.574
+ __block_literal_global.584
+ __block_literal_global.618
- __137+[SHKSharingService sharingServicesWithIdentifier:attributes:matchingDictionary:attributeStore:invokedByPicker:allowInactive:completion:]_block_invoke.544
- __148+[SHKSharingService recursivelyAddServicesFromPlugIns:withCurrentIndex:legacyPlugInDict:compatibleWithUserDict:toServices:allowInactive:completion:]_block_invoke.536
- __33-[SHKHostExtensionContext remote]_block_invoke.242
- __41-[SHKSharingService setupExtensionBlocks]_block_invoke.634
- __41-[SHKSharingService setupExtensionBlocks]_block_invoke.638
- __41-[SHKSharingService setupExtensionBlocks]_block_invoke.642
- __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.726
- __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.726.cold.1
- __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.726.cold.2
- __51-[SHKSharingService performCustomServiceWithItems:]_block_invoke.677
- __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.689
- __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.697
- __55-[SHKSharingService executeHandler:onTimeoutInSeconds:]_block_invoke.623
- __62-[SHKSharingService launchExtensionWithExtensionItem:options:]_block_invoke.709
- __66+[SHKSharingService sharingServiceNamed:allowInactive:completion:]_block_invoke.326
- __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke.550
- __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke.554
- __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke_2.553
- __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.762
- __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.766
- __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.778
- __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.787
- __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.789
- __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.792
- __block_literal_global.232
- __block_literal_global.284
- __block_literal_global.332
- __block_literal_global.394
- __block_literal_global.466
- __block_literal_global.573
- __block_literal_global.583
- __block_literal_global.617

```

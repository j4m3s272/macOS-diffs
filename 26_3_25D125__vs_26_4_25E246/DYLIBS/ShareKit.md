## ShareKit

> `/System/Library/PrivateFrameworks/ShareKit.framework/Versions/A/ShareKit`

```diff

-2094.40.71.0.0
-  __TEXT.__text: 0x7e254
-  __TEXT.__auth_stubs: 0xd10
+2094.51.31.1.4
+  __TEXT.__text: 0x7e354
+  __TEXT.__auth_stubs: 0xd00
   __TEXT.__objc_methlist: 0x594c
   __TEXT.__const: 0x1ec
-  __TEXT.__cstring: 0x44af
-  __TEXT.__gcc_except_tab: 0x1710
-  __TEXT.__oslogstring: 0x60f1
+  __TEXT.__cstring: 0x44f7
+  __TEXT.__gcc_except_tab: 0x15a4
+  __TEXT.__oslogstring: 0x619a
   __TEXT.__ustring: 0x128
   __TEXT.__dlopen_cstrs: 0x52
-  __TEXT.__unwind_info: 0x1b40
+  __TEXT.__unwind_info: 0x1cb8
   __TEXT.__objc_classname: 0xbf4
-  __TEXT.__objc_methname: 0x12a47
+  __TEXT.__objc_methname: 0x129c8
   __TEXT.__objc_methtype: 0x2df0
-  __TEXT.__objc_stubs: 0xed80
-  __DATA_CONST.__got: 0x8d0
+  __TEXT.__objc_stubs: 0xeca0
+  __DATA_CONST.__got: 0x8b0
   __DATA_CONST.__const: 0x3b0
   __DATA_CONST.__objc_classlist: 0x258
   __DATA_CONST.__objc_catlist: 0x70
   __DATA_CONST.__objc_protolist: 0x108
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4660
+  __DATA_CONST.__objc_selrefs: 0x4630
   __DATA_CONST.__objc_protorefs: 0x50
   __DATA_CONST.__objc_superrefs: 0x1a0
   __DATA_CONST.__objc_arraydata: 0x68
-  __AUTH_CONST.__auth_got: 0x698
+  __AUTH_CONST.__auth_got: 0x690
   __AUTH_CONST.__const: 0x2da0
-  __AUTH_CONST.__cfstring: 0x4ac0
+  __AUTH_CONST.__cfstring: 0x4b00
   __AUTH_CONST.__objc_const: 0xad48
   __AUTH_CONST.__objc_doubleobj: 0x70
   __AUTH_CONST.__objc_intobj: 0x78

   __DATA.__common: 0x8
   __DATA_DIRTY.__objc_data: 0x4b0
   __DATA_DIRTY.__data: 0x8
-  __DATA_DIRTY.__bss: 0xf0
+  __DATA_DIRTY.__bss: 0xe8
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/Carbon.framework/Versions/A/Carbon
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/GroupActivities.framework/Versions/A/GroupActivities
   - /System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO
-  - /System/Library/Frameworks/Quartz.framework/Versions/A/Quartz
   - /System/Library/Frameworks/QuartzCore.framework/Versions/A/QuartzCore
   - /System/Library/Frameworks/QuickLook.framework/Versions/A/QuickLook
   - /System/Library/Frameworks/Security.framework/Versions/A/Security

   - /System/Library/PrivateFrameworks/ViewBridge.framework/Versions/A/ViewBridge
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 734B0606-4150-39F5-B92A-606CC1C888D2
-  Functions: 2506
-  Symbols:   6754
+  UUID: 4DDAE993-4288-347F-8C34-3C9EDCF3F380
+  Functions: 2536
+  Symbols:   6819
   CStrings:  0
 
Symbols:
+ +[SHKSharingService _sharesheetIconWithType:]
+ -[SHKSharingServiceDiscoveryContext initWithItems:collaborationItems:invokedByPicker:allowDisabledExtensions:onlyActionExtensions:sessionManager:testingReferenceDataDump:]
+ -[SHKSharingServiceDiscoveryContext initWithItems:collaborationItems:mask:shouldUseMask:invokedByPicker:allowDisabledExtensions:onlyActionExtensions:sessionManager:testingReferenceDataDump:]
+ -[SHKSharingServiceDiscoveryContext initWithItems:invokedByPicker:allowDisabledExtensions:onlyActionExtensions:sessionManager:testingReferenceDataDump:]
+ -[SHKSharingServiceDiscoveryContext setTestingReferenceDataDump:]
+ -[SHKSharingServiceDiscoveryContext testingReferenceDataDump]
+ -[SHKSharingServicePicker _createItemsForLegacySupportedCollaboration].cold.3
+ -[SHKSharingServicePicker _setupTestingDataDumpIfNeeded]
+ -[SHKSharingServicePicker createDataDumpWithActivityType:]
+ -[SHKSharingServicePicker dataDumpHandler]
+ -[SHKSharingServicePicker setDataDumpHandler:]
+ -[SHKSharingServicePicker setTestingDataDump:]
+ -[SHKSharingServicePicker setTestingReferenceDataDump:]
+ -[SHKSharingServicePicker testingDataDump]
+ -[SHKSharingServicePicker testingReferenceDataDump]
+ OBJC_IVAR_$_SHKSharingServiceDiscoveryContext._testingReferenceDataDump
+ OBJC_IVAR_$_SHKSharingServicePicker._dataDumpHandler
+ OBJC_IVAR_$_SHKSharingServicePicker._testingDataDump
+ OBJC_IVAR_$_SHKSharingServicePicker._testingReferenceDataDump
+ _OBJC_CLASS_$_SFShareSheetSessionTestingDataDump
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ __137+[SHKSharingService sharingServicesWithIdentifier:attributes:matchingDictionary:attributeStore:invokedByPicker:allowInactive:completion:]_block_invoke.543
+ __148+[SHKSharingService recursivelyAddServicesFromPlugIns:withCurrentIndex:legacyPlugInDict:compatibleWithUserDict:toServices:allowInactive:completion:]_block_invoke.535
+ __41-[SHKSharingService setupExtensionBlocks]_block_invoke.633
+ __41-[SHKSharingService setupExtensionBlocks]_block_invoke.637
+ __41-[SHKSharingService setupExtensionBlocks]_block_invoke.641
+ __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.724
+ __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.724.cold.1
+ __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.724.cold.2
+ __51-[SHKSharingService performCustomServiceWithItems:]_block_invoke.676
+ __52-[SHKInviteWithLinkSharingService performWithItems:]_block_invoke.33
+ __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.687
+ __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.688
+ __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.695
+ __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.696
+ __55-[SHKSharingService executeHandler:onTimeoutInSeconds:]_block_invoke.622
+ __56-[SHKSharePlaySharingService startSharePlay:completion:]_block_invoke.39
+ __62-[SHKSharingService launchExtensionWithExtensionItem:options:]_block_invoke.707
+ __66+[SHKSharingService sharingServiceNamed:allowInactive:completion:]_block_invoke.326
+ __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke.549
+ __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke.550
+ __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke_2.552
+ __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.760
+ __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.764
+ __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.776
+ __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.785
+ __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.787
+ ___58-[SHKSharingServicePicker createDataDumpWithActivityType:]_block_invoke
+ __block_literal_global.1033
+ __block_literal_global.1037
+ __block_literal_global.1071
+ __block_literal_global.326
+ __block_literal_global.328
+ __block_literal_global.332
+ __block_literal_global.392
+ __block_literal_global.42
+ __block_literal_global.464
+ __block_literal_global.572
+ __block_literal_global.582
+ __block_literal_global.616
+ _objc_msgSend$_setupTestingDataDumpIfNeeded
+ _objc_msgSend$_sharesheetIconWithType:
+ _objc_msgSend$applyIconAppearanceConfiguration:
+ _objc_msgSend$currentIconAppearanceConfiguration
+ _objc_msgSend$dataDumpHandler
+ _objc_msgSend$initWithItems:collaborationItems:invokedByPicker:allowDisabledExtensions:onlyActionExtensions:sessionManager:testingReferenceDataDump:
+ _objc_msgSend$initWithItems:collaborationItems:mask:shouldUseMask:invokedByPicker:allowDisabledExtensions:onlyActionExtensions:sessionManager:testingReferenceDataDump:
+ _objc_msgSend$initWithItems:invokedByPicker:allowDisabledExtensions:onlyActionExtensions:sessionManager:testingReferenceDataDump:
+ _objc_msgSend$initWithSize:scale:
+ _objc_msgSend$setDataDumpHandler:
+ _objc_msgSend$setTestingDataDump:
+ _objc_msgSend$setTestingReferenceDataDump:
+ _objc_msgSend$shareSheetSessionDidEndWithTestingDataDump:completion:
+ _objc_msgSend$testingDataDump
+ _objc_msgSend$testingReferenceDataDump
- +[SHKSharingService _createServiceImageFromSymbolNamed:backgroundColor:]
- -[SHKSharingServiceDiscoveryContext initWithItems:collaborationItems:invokedByPicker:allowDisabledExtensions:onlyActionExtensions:sessionManager:testingReferenceSnapshot:]
- -[SHKSharingServiceDiscoveryContext initWithItems:collaborationItems:mask:shouldUseMask:invokedByPicker:allowDisabledExtensions:onlyActionExtensions:sessionManager:testingReferenceSnapshot:]
- -[SHKSharingServiceDiscoveryContext initWithItems:invokedByPicker:allowDisabledExtensions:onlyActionExtensions:sessionManager:testingReferenceSnapshot:]
- -[SHKSharingServiceDiscoveryContext setTestingReferenceSnapshot:]
- -[SHKSharingServiceDiscoveryContext testingReferenceSnapshot]
- -[SHKSharingServicePicker _setupTestingSnapshotIfNeeded]
- -[SHKSharingServicePicker createSnapshotWithActivityType:]
- -[SHKSharingServicePicker setSnapshotHandler:]
- -[SHKSharingServicePicker setTestingReferenceSnapshot:]
- -[SHKSharingServicePicker setTestingSnapshot:]
- -[SHKSharingServicePicker snapshotHandler]
- -[SHKSharingServicePicker testingReferenceSnapshot]
- -[SHKSharingServicePicker testingSnapshot]
- OBJC_IVAR_$_SHKSharingServiceDiscoveryContext._testingReferenceSnapshot
- OBJC_IVAR_$_SHKSharingServicePicker._snapshotHandler
- OBJC_IVAR_$_SHKSharingServicePicker._testingReferenceSnapshot
- OBJC_IVAR_$_SHKSharingServicePicker._testingSnapshot
- _OBJC_CLASS_$_IFColor
- _OBJC_CLASS_$_IFGraphicSymbolDescriptor
- _OBJC_CLASS_$_IFSymbol
- _OBJC_CLASS_$_NSCache
- _OBJC_CLASS_$_SFShareSheetSessionTestingSnapshot
- __137+[SHKSharingService sharingServicesWithIdentifier:attributes:matchingDictionary:attributeStore:invokedByPicker:allowInactive:completion:]_block_invoke.545
- __148+[SHKSharingService recursivelyAddServicesFromPlugIns:withCurrentIndex:legacyPlugInDict:compatibleWithUserDict:toServices:allowInactive:completion:]_block_invoke.537
- __41-[SHKSharingService setupExtensionBlocks]_block_invoke.635
- __41-[SHKSharingService setupExtensionBlocks]_block_invoke.639
- __41-[SHKSharingService setupExtensionBlocks]_block_invoke.643
- __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.727
- __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.727.cold.1
- __51-[SHKSharingService handleMacExtensionWithOptions:]_block_invoke.727.cold.2
- __51-[SHKSharingService performCustomServiceWithItems:]_block_invoke.678
- __52-[SHKInviteWithLinkSharingService performWithItems:]_block_invoke.34
- __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.690
- __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.691
- __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.698
- __53-[SHKSharingService performStandardServiceWithItems:]_block_invoke.699
- __55-[SHKSharingService executeHandler:onTimeoutInSeconds:]_block_invoke.624
- __56-[SHKSharePlaySharingService startSharePlay:completion:]_block_invoke.40
- __62-[SHKSharingService launchExtensionWithExtensionItem:options:]_block_invoke.710
- __66+[SHKSharingService sharingServiceNamed:allowInactive:completion:]_block_invoke.327
- __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke.552
- __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke.555
- __75+[SHKSharingService sharingServicesForFilteredItemsWithContext:completion:]_block_invoke_2.554
- __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.763
- __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.767
- __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.779
- __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.788
- __83-[SHKSharingService serviceDoneWithStatus:error:parameters:outputItems:completion:]_block_invoke.793
- ___58-[SHKSharingServicePicker createSnapshotWithActivityType:]_block_invoke
- __block_literal_global.1030
- __block_literal_global.1034
- __block_literal_global.1068
- __block_literal_global.325
- __block_literal_global.327
- __block_literal_global.333
- __block_literal_global.395
- __block_literal_global.43
- __block_literal_global.467
- __block_literal_global.574
- __block_literal_global.584
- __block_literal_global.618
- _objc_msgSend$_createServiceImageFromSymbolNamed:backgroundColor:
- _objc_msgSend$_serviceSymbolImagesCacheKeyForSymbolNamed:backgroundColor:
- _objc_msgSend$_setupTestingSnapshotIfNeeded
- _objc_msgSend$imageForGraphicSymbolDescriptor:
- _objc_msgSend$initWithCGColor:
- _objc_msgSend$initWithItems:collaborationItems:invokedByPicker:allowDisabledExtensions:onlyActionExtensions:sessionManager:testingReferenceSnapshot:
- _objc_msgSend$initWithItems:collaborationItems:mask:shouldUseMask:invokedByPicker:allowDisabledExtensions:onlyActionExtensions:sessionManager:testingReferenceSnapshot:
- _objc_msgSend$initWithItems:invokedByPicker:allowDisabledExtensions:onlyActionExtensions:sessionManager:testingReferenceSnapshot:
- _objc_msgSend$initWithSymbolName:bundleURL:
- _objc_msgSend$initWithSystemColor:
- _objc_msgSend$setEnclosureColors:
- _objc_msgSend$setRenderingMode:
- _objc_msgSend$setSnapshotHandler:
- _objc_msgSend$setSymbolColors:
- _objc_msgSend$setTestingReferenceSnapshot:
- _objc_msgSend$setTestingSnapshot:
- _objc_msgSend$shareSheetSessionDidEndWithTestingSnapshot:completion:
- _objc_msgSend$snapshotHandler
- _objc_msgSend$systemGrayColor
- _objc_msgSend$systemGreenColor
- _objc_msgSend$testingReferenceSnapshot
- _objc_msgSend$testingSnapshot
- _objc_retainAutoreleaseReturnValue
- _sCachedServiceSymbolImages

```

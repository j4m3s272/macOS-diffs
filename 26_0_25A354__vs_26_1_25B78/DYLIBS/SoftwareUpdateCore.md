## SoftwareUpdateCore

> `/System/Library/PrivateFrameworks/SoftwareUpdateCore.framework/Versions/A/SoftwareUpdateCore`

```diff

-2422.1.2.0.0
-  __TEXT.__text: 0xb0684
+2422.41.2.0.0
+  __TEXT.__text: 0xb0f38
   __TEXT.__auth_stubs: 0x690
-  __TEXT.__objc_methlist: 0x75a4
-  __TEXT.__const: 0x130
-  __TEXT.__cstring: 0x14a76
-  __TEXT.__oslogstring: 0xb4cf
+  __TEXT.__objc_methlist: 0x765c
+  __TEXT.__const: 0x150
+  __TEXT.__cstring: 0x14b38
+  __TEXT.__oslogstring: 0xb5a6
   __TEXT.__gcc_except_tab: 0x744
-  __TEXT.__unwind_info: 0x1670
-  __TEXT.__objc_classname: 0x6f2
-  __TEXT.__objc_methname: 0x14c9b
-  __TEXT.__objc_methtype: 0xf32
-  __TEXT.__objc_stubs: 0xdcc0
-  __DATA_CONST.__got: 0x8a8
-  __DATA_CONST.__const: 0x1448
-  __DATA_CONST.__objc_classlist: 0x1d0
+  __TEXT.__unwind_info: 0x1680
+  __TEXT.__objc_classname: 0x711
+  __TEXT.__objc_methname: 0x14e9f
+  __TEXT.__objc_methtype: 0xf5e
+  __TEXT.__objc_stubs: 0xde40
+  __DATA_CONST.__got: 0x8c0
+  __DATA_CONST.__const: 0x1450
+  __DATA_CONST.__objc_classlist: 0x1d8
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4120
-  __DATA_CONST.__objc_superrefs: 0x1b8
+  __DATA_CONST.__objc_selrefs: 0x4190
+  __DATA_CONST.__objc_superrefs: 0x1c0
   __DATA_CONST.__objc_arraydata: 0xe8
   __AUTH_CONST.__auth_got: 0x358
   __AUTH_CONST.__const: 0x12c0
-  __AUTH_CONST.__cfstring: 0x12580
-  __AUTH_CONST.__objc_const: 0xa290
+  __AUTH_CONST.__cfstring: 0x12660
+  __AUTH_CONST.__objc_const: 0xa458
   __AUTH_CONST.__objc_dictobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0xa8
   __AUTH_CONST.__objc_intobj: 0x90
-  __AUTH.__objc_data: 0x500
-  __DATA.__objc_ivar: 0x960
+  __AUTH.__objc_data: 0x550
+  __DATA.__objc_ivar: 0x978
   __DATA.__data: 0x360
   __DATA.__bss: 0x38
   __DATA_DIRTY.__objc_data: 0xd20

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 9B9C1108-108D-3F80-8C2E-1CB0957D91DB
-  Functions: 2936
-  Symbols:   6904
+  UUID: 4A44C54E-BD5E-3F20-A598-2C5CF2359466
+  Functions: 2952
+  Symbols:   6948
   CStrings:  0
 
Symbols:
+ -[SUCoreDescriptor minReserveSpace]
+ -[SUCoreDescriptor minimumReserveFreeSpace]
+ -[SUCoreDescriptor setMinReserveSpace:]
+ -[SUCoreDescriptor setSplatInstallDate:]
+ -[SUCoreDescriptor splatInstallDate]
+ -[SUCoreRollbackDescriptor rollbackDate]
+ -[SUCoreRollbackDescriptor setRollbackDate:]
+ -[SUCoreRollbackDescriptor setSplatRollbackDate:]
+ -[SUCoreRollbackDescriptor splatRollbackDate]
+ -[SUCoreScan _decideReserveSpace:error:]
+ -[SUCoreUpdate preSUStagingFinished:]
+ -[SUCoreUpdatePreSUStagingOutcome .cxx_destruct]
+ -[SUCoreUpdatePreSUStagingOutcome description]
+ -[SUCoreUpdatePreSUStagingOutcome error]
+ -[SUCoreUpdatePreSUStagingOutcome initWithError:]
+ OBJC_IVAR_$_SUCoreDescriptor._minReserveSpace
+ OBJC_IVAR_$_SUCoreDescriptor._minimumReserveFreeSpace
+ OBJC_IVAR_$_SUCoreDescriptor._splatInstallDate
+ OBJC_IVAR_$_SUCoreRollbackDescriptor._rollbackDate
+ OBJC_IVAR_$_SUCoreRollbackDescriptor._splatRollbackDate
+ OBJC_IVAR_$_SUCoreUpdatePreSUStagingOutcome._error
+ _OBJC_CLASS_$_NSISO8601DateFormatter
+ _OBJC_CLASS_$_NSTimeZone
+ _OBJC_CLASS_$_SUCoreUpdatePreSUStagingOutcome
+ _OBJC_METACLASS_$_SUCoreUpdatePreSUStagingOutcome
+ __39-[SUCoreMobileAsset _reportDownloaded:]_block_invoke.1217
+ __51-[SUCoreUpdateDownloader actionRemoveUpdate:error:]_block_invoke.572
+ __51-[SUCoreUpdateDownloader actionRemoveUpdate:error:]_block_invoke_2.573
+ __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1094
+ __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1098
+ __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1105
+ __54-[SUCoreMobileAsset _registerProgressAndStartDownload]_block_invoke.1155
+ __54-[SUCoreMobileAsset _registerProgressAndStartDownload]_block_invoke_2.1156
+ __57-[SUCoreUpdateDownloader actionDownloadPSUSAssets:error:]_block_invoke.480
+ __61-[SUCoreUpdateDownloader actionReportDownloadProgress:error:]_block_invoke.535
+ __OBJC_$_INSTANCE_METHODS_SUCoreUpdatePreSUStagingOutcome
+ __OBJC_$_INSTANCE_VARIABLES_SUCoreUpdatePreSUStagingOutcome
+ __OBJC_$_PROP_LIST_SUCoreUpdatePreSUStagingOutcome
+ __OBJC_CLASS_RO_$_SUCoreUpdatePreSUStagingOutcome
+ __OBJC_METACLASS_RO_$_SUCoreUpdatePreSUStagingOutcome
+ ___37-[SUCoreUpdate preSUStagingFinished:]_block_invoke
+ ___57-[SUCoreUpdateDownloader actionDownloadPSUSAssets:error:]_block_invoke_4
+ _kSUAssetSUMinReserveSpace
+ _objc_msgSend$checkedDescription
+ _objc_msgSend$localTimeZone
+ _objc_msgSend$minReserveSpace
+ _objc_msgSend$preSUStagingFinished:
+ _objc_msgSend$requireSameAssetTypeAndDownloadContent
+ _objc_msgSend$rollbackDate
+ _objc_msgSend$setFormatOptions:
+ _objc_msgSend$setRollbackDate:
+ _objc_msgSend$setSplatInstallDate:
+ _objc_msgSend$setSplatRollbackDate:
+ _objc_msgSend$setTimeZone:
+ _objc_msgSend$setUpdateMetricEventFieldsFromDictionary:
+ _objc_msgSend$splatInstallDate
- -[SUCoreScan _decideReserveSpace:]
- __39-[SUCoreMobileAsset _reportDownloaded:]_block_invoke.1214
- __51-[SUCoreUpdateDownloader actionRemoveUpdate:error:]_block_invoke.560
- __51-[SUCoreUpdateDownloader actionRemoveUpdate:error:]_block_invoke_2.561
- __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1091
- __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1095
- __53-[SUCoreMobileAsset alterDownloadOptions:completion:]_block_invoke.1102
- __54-[SUCoreMobileAsset _registerProgressAndStartDownload]_block_invoke.1152
- __54-[SUCoreMobileAsset _registerProgressAndStartDownload]_block_invoke_2.1153
- __57-[SUCoreUpdateDownloader actionDownloadPSUSAssets:error:]_block_invoke.467
- __61-[SUCoreUpdateDownloader actionReportDownloadProgress:error:]_block_invoke.523
- _objc_msgSend$requireSameAssetTypeAndAssetId

```

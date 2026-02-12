## iCloudDriveCore

> `/System/Library/PrivateFrameworks/iCloudDriveCore.framework/Versions/A/iCloudDriveCore`

```diff

-4257.40.69.0.0
-  __TEXT.__text: 0x36c1b0
+4257.60.9.0.0
+  __TEXT.__text: 0x36ca44
   __TEXT.__auth_stubs: 0x1a00
-  __TEXT.__objc_methlist: 0x1a5a4
+  __TEXT.__objc_methlist: 0x1a5c4
   __TEXT.__const: 0x4f8
-  __TEXT.__cstring: 0x7e119
-  __TEXT.__oslogstring: 0x3d2c1
-  __TEXT.__gcc_except_tab: 0x1ac7c
+  __TEXT.__cstring: 0x7e36d
+  __TEXT.__oslogstring: 0x3d323
+  __TEXT.__gcc_except_tab: 0x1ac38
   __TEXT.__ustring: 0x88
-  __TEXT.__unwind_info: 0xa240
+  __TEXT.__unwind_info: 0xa248
   __TEXT.__objc_classname: 0x2b21
-  __TEXT.__objc_methname: 0x44f8c
+  __TEXT.__objc_methname: 0x44fff
   __TEXT.__objc_methtype: 0x91f1
-  __TEXT.__objc_stubs: 0x2f960
+  __TEXT.__objc_stubs: 0x2fa00
   __DATA_CONST.__got: 0x1760
   __DATA_CONST.__const: 0x1d68
   __DATA_CONST.__objc_classlist: 0xa90
   __DATA_CONST.__objc_catlist: 0xe0
   __DATA_CONST.__objc_protolist: 0x270
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xe920
+  __DATA_CONST.__objc_selrefs: 0xe940
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x938
   __DATA_CONST.__objc_arraydata: 0xf80
   __AUTH_CONST.__auth_got: 0xd10
-  __AUTH_CONST.__auth_ptr: 0x10
+  __AUTH_CONST.__auth_ptr: 0x20
   __AUTH_CONST.__const: 0xb4c0
-  __AUTH_CONST.__cfstring: 0x230e0
-  __AUTH_CONST.__objc_const: 0x3d428
+  __AUTH_CONST.__cfstring: 0x231c0
+  __AUTH_CONST.__objc_const: 0x3d3f8
   __AUTH_CONST.__objc_intobj: 0xbd0
   __AUTH_CONST.__objc_arrayobj: 0x2b8
   __AUTH_CONST.__objc_dictobj: 0xf0
   __AUTH_CONST.__objc_doubleobj: 0x50
   __AUTH.__objc_data: 0x2968
   __AUTH.__data: 0x38
-  __DATA.__objc_ivar: 0x1fcc
+  __DATA.__objc_ivar: 0x1fc8
   __DATA.__data: 0x2638
   __DATA.__bss: 0x258
   __DATA_DIRTY.__objc_data: 0x4038

   - /usr/lib/libprequelite.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 4E58C9B2-7CDD-37B3-A47C-8A856A5778FA
-  Functions: 13916
-  Symbols:   30204
+  UUID: 848A83C6-6A3E-37B6-AFE1-5335E5A73AD0
+  Functions: 13921
+  Symbols:   30215
   CStrings:  0
 
Symbols:
+ -[BRCAccountHandler handleDiskSpaceAndLoadAccountIfNeeded]
+ -[BRCAccountHandler handleDiskSpaceAndLoadAccountIfNeeded].cold.1
+ -[BRCAccountHandler handleDiskSpaceAndLoadAccountIfNeeded].cold.2
+ -[BRCFSImporter _ttrImportingPackageAsRegularFileWithTemplateItem:]
+ -[BRCFSUploader _finishedUploadingItem:record:jobID:stageID:syncContext:hasPerformedServerSideAssetCopy:error:].cold.11
+ -[BRCFSUploader _isUploadingPackageAsRegularFileForItem:record:error:]
+ -[BRCFSUploader _isUploadingPackageAsRegularFileForItem:record:error:].cold.1
+ -[BRCFSUploader _isUploadingPackageAsRegularFileForItem:record:error:].cold.2
+ -[BRCFSUploader _isUploadingPackageAsRegularFileForItem:record:error:].cold.3
+ -[BRCFSUploader _isUploadingPackageAsRegularFileForItem:record:error:].cold.4
+ -[BRCSyncUpEnumerator _checkIfShouldDenylistForParentDirectoryFaultWithItem:needsDirFaultCheck:]
+ GCC_except_table87
+ __51-[BRCFSUploader _scheduleQuotaFetchForDefaultOwner]_block_invoke.298
+ __63-[BRCFSImporter _cleanItemBatchAfterMigrationToFPFSIfNecessary]_block_invoke.167
+ __63-[BRCFSImporter _cleanItemBatchAfterMigrationToFPFSIfNecessary]_block_invoke.167.cold.1
+ __63-[BRCFSImporter _cleanItemBatchAfterMigrationToFPFSIfNecessary]_block_invoke.167.cold.2
+ __63-[BRCFSImporter _cleanItemBatchAfterMigrationToFPFSIfNecessary]_block_invoke.174
+ __63-[BRCFSImporter _cleanItemBatchAfterMigrationToFPFSIfNecessary]_block_invoke.181
+ __63-[BRCFSImporter _cleanItemBatchAfterMigrationToFPFSIfNecessary]_block_invoke.181.cold.1
+ __65-[BRCFSUploader _performServerSideAssetCopyForItem:transferSize:]_block_invoke.244
+ __65-[BRCFSUploader _performServerSideAssetCopyForItem:transferSize:]_block_invoke_2.245
+ __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.101
+ __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.101.cold.1
+ __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.102
+ __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.102.cold.1
+ __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.106
+ __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.106.cold.1
+ __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.106.cold.2
+ __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.97
+ __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.97.cold.1
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.119
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.119.cold.1
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.119.cold.2
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.120.cold.1
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.120.cold.2
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.121
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.121.cold.1
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.121.cold.2
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.122
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.122.cold.1
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.122.cold.2
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.123
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.123.cold.1
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.123.cold.2
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.126
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.126.cold.1
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.128
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.135
+ __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.139
+ __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.329
+ __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.332
+ __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.337
+ __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.337.cold.1
+ __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.338
+ __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke_2.339
+ __98-[BRCFSUploader _transferStreamOfSyncContext:didBecomeReadyWithMaxRecordsCount:sizeHint:priority:]_block_invoke.266
+ __block_literal_global.280
+ __block_literal_global.536
+ _objc_msgSend$_checkIfShouldDenylistForParentDirectoryFaultWithItem:needsDirFaultCheck:
+ _objc_msgSend$_isUploadingPackageAsRegularFileForItem:record:error:
+ _objc_msgSend$_ttrImportingPackageAsRegularFileWithTemplateItem:
+ _objc_msgSend$brc_errorImportObjectTypeMismatch
+ _objc_msgSend$brc_errorNotRegularFile
+ _objc_msgSend$handleDiskSpaceAndLoadAccountIfNeeded
- -[BRCSyncUpEnumerator _checkIfShouldDenylistForParentDirectoryFaultWithItem:]
- -[_BRCOperation highPriorityWaitGroup]
- GCC_except_table104
- GCC_except_table142
- GCC_except_table540
- OBJC_IVAR_$__BRCOperation._highPriorityWaitGroup
- __51-[BRCFSUploader _scheduleQuotaFetchForDefaultOwner]_block_invoke.280
- __63-[BRCFSImporter _cleanItemBatchAfterMigrationToFPFSIfNecessary]_block_invoke.152
- __63-[BRCFSImporter _cleanItemBatchAfterMigrationToFPFSIfNecessary]_block_invoke.152.cold.1
- __63-[BRCFSImporter _cleanItemBatchAfterMigrationToFPFSIfNecessary]_block_invoke.152.cold.2
- __63-[BRCFSImporter _cleanItemBatchAfterMigrationToFPFSIfNecessary]_block_invoke.159
- __63-[BRCFSImporter _cleanItemBatchAfterMigrationToFPFSIfNecessary]_block_invoke.166
- __63-[BRCFSImporter _cleanItemBatchAfterMigrationToFPFSIfNecessary]_block_invoke.166.cold.1
- __65-[BRCFSUploader _performServerSideAssetCopyForItem:transferSize:]_block_invoke.226
- __65-[BRCFSUploader _performServerSideAssetCopyForItem:transferSize:]_block_invoke_2.227
- __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.82
- __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.82.cold.1
- __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.86
- __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.86.cold.1
- __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.87
- __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.87.cold.1
- __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.91
- __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.91.cold.1
- __66-[BRCFSImporter _markNextChildBatchDead:persistedState:batchSize:]_block_invoke.91.cold.2
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.104
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.104.cold.1
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.104.cold.2
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.105
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.105.cold.1
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.105.cold.2
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.106
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.106.cold.1
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.106.cold.2
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.107
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.107.cold.1
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.107.cold.2
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.108
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.108.cold.1
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.108.cold.2
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.111
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.111.cold.1
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.113
- __84-[BRCFSImporter _propagateFieldsToNextChildBatch:persistedState:minRowID:batchSize:]_block_invoke.124
- __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.311
- __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.314
- __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.319
- __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.319.cold.1
- __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke.320
- __94-[BRCFSUploader uploadDocument:withContents:baseVersion:basedOnOriginalVersion:options:reply:]_block_invoke_2.321
- __98-[BRCFSUploader _transferStreamOfSyncContext:didBecomeReadyWithMaxRecordsCount:sizeHint:priority:]_block_invoke.248
- ___46-[_BRCOperation blockOnHighPriorityOperation:]_block_invoke
- __block_literal_global.262
- __block_literal_global.516
- _brc_ipc_check_logged_status.cold.7
- _brc_ipc_check_logged_status.cold.8
- _objc_msgSend$_checkIfShouldDenylistForParentDirectoryFaultWithItem:

```

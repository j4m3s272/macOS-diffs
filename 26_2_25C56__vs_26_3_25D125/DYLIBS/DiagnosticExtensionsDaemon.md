## DiagnosticExtensionsDaemon

> `/System/Library/PrivateFrameworks/DiagnosticExtensionsDaemon.framework/Versions/A/DiagnosticExtensionsDaemon`

```diff

-205.2.0.0.0
-  __TEXT.__text: 0x7f238
-  __TEXT.__auth_stubs: 0xa50
-  __TEXT.__objc_methlist: 0x6abc
+205.6.0.0.0
+  __TEXT.__text: 0x82834
+  __TEXT.__auth_stubs: 0xa60
+  __TEXT.__objc_methlist: 0x6bec
   __TEXT.__const: 0x33a
-  __TEXT.__cstring: 0x5135
-  __TEXT.__gcc_except_tab: 0x1dcc
-  __TEXT.__oslogstring: 0x8609
+  __TEXT.__cstring: 0x5322
+  __TEXT.__gcc_except_tab: 0x1f9c
+  __TEXT.__oslogstring: 0x8b19
   __TEXT.__ustring: 0xc
   __TEXT.__constg_swiftt: 0x60
   __TEXT.__swift5_typeref: 0x42

   __TEXT.__swift5_reflstr: 0x80
   __TEXT.__swift5_proto: 0x4
   __TEXT.__swift5_types: 0x8
-  __TEXT.__unwind_info: 0x1bd8
+  __TEXT.__unwind_info: 0x1ce0
   __TEXT.__eh_frame: 0x48
-  __TEXT.__objc_classname: 0x896
-  __TEXT.__objc_methname: 0xf1af
-  __TEXT.__objc_methtype: 0x2443
-  __TEXT.__objc_stubs: 0xbfa0
-  __DATA_CONST.__got: 0x6b0
+  __TEXT.__objc_classname: 0x897
+  __TEXT.__objc_methname: 0xf40b
+  __TEXT.__objc_methtype: 0x24a2
+  __TEXT.__objc_stubs: 0xc220
+  __DATA_CONST.__got: 0x6c8
   __DATA_CONST.__const: 0xa48
   __DATA_CONST.__objc_classlist: 0x268
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0xd8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x39b8
+  __DATA_CONST.__objc_selrefs: 0x3a38
   __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__objc_superrefs: 0x1a8
   __DATA_CONST.__objc_arraydata: 0x48
-  __AUTH_CONST.__auth_got: 0x538
+  __AUTH_CONST.__auth_got: 0x540
   __AUTH_CONST.__auth_ptr: 0x48
-  __AUTH_CONST.__const: 0x2210
-  __AUTH_CONST.__cfstring: 0x4ac0
-  __AUTH_CONST.__objc_const: 0x12958
+  __AUTH_CONST.__const: 0x2270
+  __AUTH_CONST.__cfstring: 0x4bc0
+  __AUTH_CONST.__objc_const: 0x12f00
   __AUTH_CONST.__objc_arrayobj: 0x78
   __AUTH_CONST.__objc_intobj: 0x348
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH.__objc_data: 0xfb0
   __AUTH.__data: 0xb8
-  __DATA.__objc_ivar: 0x5b0
+  __DATA.__objc_ivar: 0x5ac
   __DATA.__data: 0xa70
   __DATA.__bss: 0x240
   __DATA_DIRTY.__objc_data: 0x8c0

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: D453D2A6-6B3A-3BB5-AFED-459793DB1209
-  Functions: 2819
-  Symbols:   6838
+  UUID: FA0A7DEF-79CF-3360-B3CF-CEEEA0C88C1D
+  Functions: 2865
+  Symbols:   6951
   CStrings:  0
 
Symbols:
+ +[DEDCloudKitBaseModel archivedClasses]
+ +[DEDCloudKitBaseModel recordClasses]
+ +[DEDCloudKitBaseModel supportsSecureCoding]
+ +[DEDCloudKitClient archivedClasses]
+ +[DEDCloudKitClient recordClasses]
+ +[DEDCloudKitClient supportsSecureCoding]
+ -[DEDCloudKitBaseModel encodeWithCoder:]
+ -[DEDCloudKitBaseModel initWithCoder:]
+ -[DEDCloudKitBaseModel initWithCoder:].cold.1
+ -[DEDCloudKitClient createOperationWithRecords:task:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]
+ -[DEDCloudKitClient encodeWithCoder:]
+ -[DEDCloudKitClient handleOtherFailure:task:completionBlock:]
+ -[DEDCloudKitClient handleOtherFailure:task:completionBlock:].cold.1
+ -[DEDCloudKitClient handleOtherFailure:task:completionBlock:].cold.2
+ -[DEDCloudKitClient handleOtherFailure:task:completionBlock:].cold.3
+ -[DEDCloudKitClient handlePartialFailure:records:task:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]
+ -[DEDCloudKitClient handlePartialFailure:records:task:perRecordProgressBlock:perRecordSaveBlock:completionBlock:].cold.1
+ -[DEDCloudKitClient handlePartialFailure:records:task:perRecordProgressBlock:perRecordSaveBlock:completionBlock:].cold.2
+ -[DEDCloudKitClient handlePartialFailure:records:task:perRecordProgressBlock:perRecordSaveBlock:completionBlock:].cold.3
+ -[DEDCloudKitClient initWithCoder:]
+ -[DEDCloudKitClient initWithCoder:].cold.1
+ -[DEDCloudKitClient initWithConfiguration:taskIdentifier:]
+ -[DEDCloudKitClient isBackgroundTaskExpiredError:]
+ -[DEDCloudKitClient pendingRecords]
+ -[DEDCloudKitClient registerForTaskWithIdentifier:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]
+ -[DEDCloudKitClient resumeUploadWithPerRecordProgressBlock:perRecordSaveBlock:completionBlock:]
+ -[DEDCloudKitClient retryDelayForError:]
+ -[DEDCloudKitClient setPendingRecords:]
+ -[DEDCloudKitClient setTaskIdentifier:]
+ -[DEDCloudKitClient shouldRetryError:]
+ -[DEDCloudKitClient taskIdentifier]
+ -[DEDCloudKitClient uploadRecords:task:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]
+ -[DEDCloudKitClient uploadRecords:totalUploadSize:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]
+ -[DEDCloudKitClient uploadRecords:totalUploadSize:perRecordProgressBlock:perRecordSaveBlock:completionBlock:].cold.1
+ -[DEDCloudKitClient uploadRecords:totalUploadSize:perRecordProgressBlock:perRecordSaveBlock:completionBlock:].cold.2
+ -[DEDCloudKitFinisher advanceState]
+ -[DEDCloudKitFinisher endWithError:]
+ -[DEDCloudKitFinisher endWithError:].cold.1
+ -[DEDCloudKitFinisher initWithCoder:].cold.1
+ -[DEDCloudKitFinisher resumeUploadingAttachmentGroupStatus]
+ -[DEDCloudKitFinisher resumeUploadingAttachmentGroupStatus].cold.1
+ -[DEDCloudKitFinisher resumeUploadingAttachments]
+ -[DEDCloudKitFinisher resumeUploadingAttachments].cold.1
+ -[DEDCloudKitFinisher resume]
+ -[DEDCloudKitFinisher startCompressing]
+ -[DEDCloudKitFinisher startUploadingAttachmentGroupStatus]
+ -[DEDCloudKitFinisher startUploadingAttachmentGroupStatus].cold.1
+ -[DEDCloudKitFinisher startUploadingAttachments]
+ -[DEDCloudKitFinisher startUploadingAttachments].cold.1
+ GCC_except_table18
+ GCC_except_table21
+ GCC_except_table27
+ GCC_except_table39
+ GCC_except_table88
+ GCC_except_table89
+ OBJC_IVAR_$_DEDCloudKitClient._pendingRecords
+ OBJC_IVAR_$_DEDCloudKitClient._taskIdentifier
+ _CKAcceptableValueClasses
+ _CKErrorRetryAfterKey
+ _CKPartialErrorsByItemIDKey
+ _OBJC_CLASS_$_CKRecordID
+ __109-[DEDCloudKitClient registerForTaskWithIdentifier:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]_block_invoke.35
+ __111-[DEDCloudKitClient createOperationWithRecords:task:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]_block_invoke.44
+ __111-[DEDCloudKitClient createOperationWithRecords:task:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]_block_invoke.44.cold.1
+ __111-[DEDCloudKitClient createOperationWithRecords:task:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]_block_invoke.cold.1
+ __39-[DEDCloudKitFinisher startCompressing]_block_invoke.143
+ __49-[DEDCloudKitFinisher resumeUploadingAttachments]_block_invoke.151
+ __49-[DEDCloudKitFinisher resumeUploadingAttachments]_block_invoke.155
+ __OBJC_$_CLASS_METHODS_DEDCloudKitBaseModel
+ __OBJC_$_CLASS_METHODS_DEDCloudKitClient
+ __OBJC_$_CLASS_PROP_LIST_DEDCloudKitBaseModel
+ __OBJC_$_CLASS_PROP_LIST_DEDCloudKitClient
+ __OBJC_CLASS_PROTOCOLS_$_DEDCloudKitClient
+ ___109-[DEDCloudKitClient registerForTaskWithIdentifier:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]_block_invoke
+ ___109-[DEDCloudKitClient registerForTaskWithIdentifier:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]_block_invoke_2
+ ___111-[DEDCloudKitClient createOperationWithRecords:task:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]_block_invoke
+ ___39-[DEDCloudKitFinisher startCompressing]_block_invoke
+ ___48-[DEDCloudKitFinisher startUploadingAttachments]_block_invoke
+ ___49-[DEDCloudKitFinisher resumeUploadingAttachments]_block_invoke
+ ___58-[DEDCloudKitFinisher startUploadingAttachmentGroupStatus]_block_invoke
+ ___59-[DEDCloudKitFinisher resumeUploadingAttachmentGroupStatus]_block_invoke
+ ___59-[DEDCloudKitFinisher resumeUploadingAttachmentGroupStatus]_block_invoke_2
+ ___77-[DEDCloudKitFinisher uploadAttachments:inAttachmentGroup:completionHandler:]_block_invoke_3
+ ___87-[DEDCloudKitFinisher createAttachmentGroupStatusForAttachmentGroup:completionHandler:]_block_invoke
+ ___98-[DEDCloudKitClient uploadRecords:task:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]_block_invoke
+ ___block_descriptor_40_e8_32s_e34_v32?0"NSString"8"NSArray"16^B24l
+ ___block_descriptor_40_e8_32w_e17_v16?0"NSError"8l
+ ___block_descriptor_40_e8_32w_e45_v32?0"CKRecordID"8"CKRecord"16"NSError"24l
+ ___block_descriptor_56_e8_32s40s48bs_e41_v32?0"NSArray"8"NSArray"16"NSError"24l
+ ___block_descriptor_72_e8_32s40s48bs56bs64bs_e22_v16?0"BGSystemTask"8l
+ ___block_descriptor_80_e8_32s40s48bs56bs64bs72w_e17_v16?0"NSError"8l
+ ___copy_helper_block_e8_32s40s48b56b64b
+ ___copy_helper_block_e8_32s40s48b56b64b72w
+ _objc_msgSend$advanceState
+ _objc_msgSend$containerID
+ _objc_msgSend$createOperationWithRecords:task:perRecordProgressBlock:perRecordSaveBlock:completionBlock:
+ _objc_msgSend$decodeDictionaryWithKeysOfClass:objectsOfClass:forKey:
+ _objc_msgSend$endWithError:
+ _objc_msgSend$handleOtherFailure:task:completionBlock:
+ _objc_msgSend$handlePartialFailure:records:task:perRecordProgressBlock:perRecordSaveBlock:completionBlock:
+ _objc_msgSend$initWithConfiguration:taskIdentifier:
+ _objc_msgSend$isBackgroundTaskExpiredError:
+ _objc_msgSend$operationID
+ _objc_msgSend$pendingRecords
+ _objc_msgSend$recordClasses
+ _objc_msgSend$recordID
+ _objc_msgSend$registerForTaskWithIdentifier:perRecordProgressBlock:perRecordSaveBlock:completionBlock:
+ _objc_msgSend$resumeUploadWithPerRecordProgressBlock:perRecordSaveBlock:completionBlock:
+ _objc_msgSend$resumeUploadingAttachmentGroupStatus
+ _objc_msgSend$resumeUploadingAttachments
+ _objc_msgSend$retryDelayForError:
+ _objc_msgSend$setModifyRecordsCompletionBlock:
+ _objc_msgSend$setPendingRecords:
+ _objc_msgSend$setSandboxEnvironment:
+ _objc_msgSend$shouldRetryError:
+ _objc_msgSend$startCompressing
+ _objc_msgSend$startUploadingAttachmentGroupStatus
+ _objc_msgSend$startUploadingAttachments
+ _objc_msgSend$uploadRecords:task:perRecordProgressBlock:perRecordSaveBlock:completionBlock:
+ _objc_msgSend$uploadRecords:totalUploadSize:perRecordProgressBlock:perRecordSaveBlock:completionBlock:
+ _objc_msgSend$userInfo
- -[DEDCloudKitBaseModel addDependency:]
- -[DEDCloudKitBaseModel dependencies]
- -[DEDCloudKitBaseModel setDependencies:]
- -[DEDCloudKitClient bugSessionConfig]
- -[DEDCloudKitClient bugSession]
- -[DEDCloudKitClient initWithBugSession:configuration:]
- -[DEDCloudKitClient setBugSession:]
- -[DEDCloudKitClient setBugSessionConfig:]
- -[DEDCloudKitClient uploadRecords:taskIdentifier:totalUploadSize:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]
- -[DEDCloudKitClient uploadRecords:taskIdentifier:totalUploadSize:perRecordProgressBlock:perRecordSaveBlock:completionBlock:].cold.1
- GCC_except_table10
- GCC_except_table14
- OBJC_IVAR_$_DEDCloudKitBaseModel._dependencies
- OBJC_IVAR_$_DEDCloudKitClient._bugSession
- OBJC_IVAR_$_DEDCloudKitClient._bugSessionConfig
- __124-[DEDCloudKitClient uploadRecords:taskIdentifier:totalUploadSize:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]_block_invoke.17
- __124-[DEDCloudKitClient uploadRecords:taskIdentifier:totalUploadSize:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]_block_invoke.17.cold.1
- __124-[DEDCloudKitClient uploadRecords:taskIdentifier:totalUploadSize:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]_block_invoke.19
- __124-[DEDCloudKitClient uploadRecords:taskIdentifier:totalUploadSize:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]_block_invoke.19.cold.1
- __124-[DEDCloudKitClient uploadRecords:taskIdentifier:totalUploadSize:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]_block_invoke.19.cold.2
- __55-[DEDCloudKitFinisher finishSession:withConfiguration:]_block_invoke.125
- __77-[DEDCloudKitFinisher uploadAttachments:inAttachmentGroup:completionHandler:]_block_invoke.133
- ___124-[DEDCloudKitClient uploadRecords:taskIdentifier:totalUploadSize:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]_block_invoke
- ___124-[DEDCloudKitClient uploadRecords:taskIdentifier:totalUploadSize:perRecordProgressBlock:perRecordSaveBlock:completionBlock:]_block_invoke_2
- ___55-[DEDCloudKitFinisher finishSession:withConfiguration:]_block_invoke
- ___block_descriptor_48_e8_32bs40w_e17_v16?0"NSError"8l
- ___block_descriptor_64_e8_32s40s48bs56w_e17_v16?0"NSError"8l
- ___block_descriptor_72_e8_32s40s48s56bs64w_e5_v8?0l
- ___block_descriptor_80_e8_32s40s48s56bs64bs72bs_e22_v16?0"BGSystemTask"8l
- ___copy_helper_block_e8_32b40w
- ___copy_helper_block_e8_32s40s48b56w
- ___copy_helper_block_e8_32s40s48s56b64b72b
- ___copy_helper_block_e8_32s40s48s56b64w
- _objc_msgSend$decodeObjectForKey:
- _objc_msgSend$dependencies
- _objc_msgSend$error
- _objc_msgSend$initWithBugSession:configuration:
- _objc_msgSend$setCloudKitModel:
- _objc_msgSend$setCompletionBlock:
- _objc_msgSend$setDependencies:
- _objc_msgSend$uploadRecords:taskIdentifier:totalUploadSize:perRecordProgressBlock:perRecordSaveBlock:completionBlock:

```

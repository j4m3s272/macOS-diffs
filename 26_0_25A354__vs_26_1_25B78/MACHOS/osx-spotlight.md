## osx-spotlight

> `/System/Library/PrivateFrameworks/DiagnosticExtensions.framework/PlugIns/osx-spotlight.appex/Contents/MacOS/osx-spotlight`

```diff

-133.0.0.0.0
-  __TEXT.__text: 0x2b80
-  __TEXT.__auth_stubs: 0x210
-  __TEXT.__objc_stubs: 0x720
+2400.14.402.0.0
+  __TEXT.__text: 0x1b4c
+  __TEXT.__auth_stubs: 0x1f0
+  __TEXT.__objc_stubs: 0x6c0
   __TEXT.__objc_methlist: 0x8c
-  __TEXT.__gcc_except_tab: 0x2a0
-  __TEXT.__cstring: 0x601
-  __TEXT.__oslogstring: 0x300
+  __TEXT.__const: 0x80
+  __TEXT.__gcc_except_tab: 0x1d4
+  __TEXT.__oslogstring: 0x2e2
+  __TEXT.__cstring: 0x302
   __TEXT.__objc_classname: 0x6b
-  __TEXT.__objc_methname: 0x4d6
+  __TEXT.__objc_methname: 0x4ac
   __TEXT.__objc_methtype: 0x73
-  __TEXT.__unwind_info: 0xc8
-  __DATA_CONST.__auth_got: 0x118
-  __DATA_CONST.__got: 0xa8
-  __DATA_CONST.__const: 0x1a0
-  __DATA_CONST.__cfstring: 0x540
+  __TEXT.__unwind_info: 0xd8
+  __DATA_CONST.__auth_got: 0x108
+  __DATA_CONST.__got: 0x98
+  __DATA_CONST.__const: 0xc0
+  __DATA_CONST.__cfstring: 0x2a0
   __DATA_CONST.__objc_classlist: 0x8
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_arraydata: 0x80
   __DATA_CONST.__objc_arrayobj: 0x30
   __DATA.__objc_const: 0xd8
-  __DATA.__objc_selrefs: 0x1e0
+  __DATA.__objc_selrefs: 0x1d0
   __DATA.__objc_data: 0x50
   __DATA.__data: 0x120
-  __DATA.__bss: 0x10
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/PrivateFrameworks/DiagnosticExtensions.framework/Versions/A/DiagnosticExtensions
   - /System/Library/PrivateFrameworks/LoggingSupport.framework/Versions/A/LoggingSupport
+  - /System/Library/PrivateFrameworks/SpotlightDiagnostics.framework/Versions/A/SpotlightDiagnostics
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 6F7863F8-7064-3B08-8E30-E308572446E3
-  Functions: 29
-  Symbols:   363
+  UUID: 6EFD1EF9-462F-3E0E-8BF9-583D5B941858
+  Functions: 32
+  Symbols:   64
   CStrings:  0
 
Symbols:
+ _SDLogCategoryExtension
+ _osx_spotlightVersionNumber
+ _osx_spotlightVersionString
+ radr://5614542
- 
- -[DEOSXSpotlightExtension attachmentList]
- -[DEOSXSpotlightExtension attachmentsForParameters:]
- -[DEOSXSpotlightExtension collectIndexDropLogsOnSeedBuild]
- -[DEOSXSpotlightExtension runMDDiagnoseWithDestination:]
- -[DEOSXSpotlightExtension runUserDiagnosticsWithDestination:]
- /AppleInternal/Library/BuildRoots/4~B6slugBig-FwWiiUr0Uk7Uq4jrpLZCLtQBtnY2A/Library/Caches/com.apple.xbs/Binaries/DiagnosticExtensions/install/TempContent/Objects/DiagnosticExtensions.build/osx-spotlight.build/Objects-normal/arm64e/DEOSXSpotlightExtension.o
- /AppleInternal/Library/BuildRoots/4~B6slugBig-FwWiiUr0Uk7Uq4jrpLZCLtQBtnY2A/Library/Caches/com.apple.xbs/Sources/DiagnosticExtensions/extensions/macosx/Spotlight.extension/
- DEOSXSpotlightExtension.m
- GCC_except_table21
- GCC_except_table26
- GCC_except_table6
- Log.Log
- Log.onceToken
- _DEAttachmenOtherExtensionIdentifier
- _DEAttachmentMediaExtensionIdentifier
- _DEAttachmentOtherExtensionIdentifier
- _DEAttachmentTypeItem
- _DEExtensionAttachmentsParamBundleIDKey
- _DEExtensionAttachmentsParamConsentProvidedKey
- _DEExtensionAttachmentsParamDisplayNameKey
- _DEExtensionAttachmentsParamGenerateKey
- _DEExtensionClientEntitlementHostKey
- _DEExtensionClientEntitlementKey
- _DEExtensionErrorDomain
- _DEExtensionHostAppKey
- _DEExtensionSysdiagnose
- _DELocalizedConsentFilename
- _DELocalizedConsentText
- _DELocalizedDataCollectedExplanationFilename
- _DELocalizedDataCollectedExplanationText
- _DELocalizedDataCollectedSummaryText
- _DELoggingPreferenceSubsystems
- _DERequiresClassBDataClass
- _Log
- __58-[DEOSXSpotlightExtension collectIndexDropLogsOnSeedBuild]_block_invoke.130
- __58-[DEOSXSpotlightExtension collectIndexDropLogsOnSeedBuild]_block_invoke.137
- __NSConcreteGlobalBlock
- __OBJC_$_INSTANCE_METHODS_DEOSXSpotlightExtension
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_DEOSXSpotlightHelperProtocol
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_DEOSXSpotlightUserHelperProtocol
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_DEPingDaemonProtocol
- __OBJC_$_PROTOCOL_METHOD_TYPES_DEOSXSpotlightHelperProtocol
- __OBJC_$_PROTOCOL_METHOD_TYPES_DEOSXSpotlightUserHelperProtocol
- __OBJC_$_PROTOCOL_METHOD_TYPES_DEPingDaemonProtocol
- __OBJC_$_PROTOCOL_REFS_DEOSXSpotlightHelperProtocol
- __OBJC_$_PROTOCOL_REFS_DEOSXSpotlightUserHelperProtocol
- __OBJC_CLASS_RO_$_DEOSXSpotlightExtension
- __OBJC_LABEL_PROTOCOL_$_DEOSXSpotlightHelperProtocol
- __OBJC_LABEL_PROTOCOL_$_DEOSXSpotlightUserHelperProtocol
- __OBJC_LABEL_PROTOCOL_$_DEPingDaemonProtocol
- __OBJC_METACLASS_RO_$_DEOSXSpotlightExtension
- __OBJC_PROTOCOL_$_DEOSXSpotlightHelperProtocol
- __OBJC_PROTOCOL_$_DEOSXSpotlightUserHelperProtocol
- __OBJC_PROTOCOL_$_DEPingDaemonProtocol
- __OBJC_PROTOCOL_REFERENCE_$_DEOSXSpotlightHelperProtocol
- __OBJC_PROTOCOL_REFERENCE_$_DEOSXSpotlightUserHelperProtocol
- ___56-[DEOSXSpotlightExtension runMDDiagnoseWithDestination:]_block_invoke
- ___58-[DEOSXSpotlightExtension collectIndexDropLogsOnSeedBuild]_block_invoke
- ___61-[DEOSXSpotlightExtension runUserDiagnosticsWithDestination:]_block_invoke
- ___Block_byref_object_copy_
- ___Block_byref_object_dispose_
- ___Log_block_invoke
- ___block_descriptor_32_e5_v8?0l
- ___block_descriptor_40_e8_32r_e38_v24?0"OSLogEventSource"8"NSError"16l
- ___block_descriptor_40_e8_32s_e37_v24?0Q8"OSLogEventStreamPosition"16l
- ___block_descriptor_48_e8_32s40s_e25_v16?0"OSLogEventProxy"8l
- ___block_descriptor_56_e8_32s40s48r_e15_v16?0"NSURL"8l
- ___block_literal_global
- ___copy_helper_block_e8_32r
- ___copy_helper_block_e8_32s
- ___copy_helper_block_e8_32s40s
- ___copy_helper_block_e8_32s40s48r
- ___destroy_helper_block_e8_32r
- ___destroy_helper_block_e8_32s
- ___destroy_helper_block_e8_32s40s
- ___destroy_helper_block_e8_32s40s48r
- ___os_log_helper_16_0_0
- ___os_log_helper_16_2_1_8_34
- ___os_log_helper_16_2_1_8_66
- ___os_log_helper_16_2_2_8_34_4_0
- ___os_log_helper_16_2_2_8_34_8_0
- ___os_log_helper_16_2_2_8_34_8_64
- ___os_log_helper_16_2_3_8_34_8_64_8_64
- _dispatch_once
- _memset
- _objc_msgSend$UTF8String
- _objc_msgSend$activateStreamFromDate:toDate:
- _objc_msgSend$addObject:
- _objc_msgSend$array
- _objc_msgSend$arrayByAddingObject:
- _objc_msgSend$arrayWithObjects:count:
- _objc_msgSend$attachmentWithPath:
- _objc_msgSend$attachmentWithPathURL:
- _objc_msgSend$category
- _objc_msgSend$closeFile
- _objc_msgSend$collectIndexDropLogsOnSeedBuild
- _objc_msgSend$composedMessage
- _objc_msgSend$containsObject:
- _objc_msgSend$count
- _objc_msgSend$countByEnumeratingWithState:objects:count:
- _objc_msgSend$createFileAtPath:contents:attributes:
- _objc_msgSend$dataUsingEncoding:
- _objc_msgSend$date
- _objc_msgSend$dateByAddingTimeInterval:
- _objc_msgSend$dateWithTimeIntervalSinceReferenceDate:
- _objc_msgSend$defaultManager
- _objc_msgSend$fileHandleForWritingAtPath:
- _objc_msgSend$generateSandboxExtensionWithDestinationDir:pingTarget:
- _objc_msgSend$initWithMachServiceName:options:
- _objc_msgSend$initWithSource:
- _objc_msgSend$interfaceWithProtocol:
- _objc_msgSend$invalidate
- _objc_msgSend$isEqualToString:
- _objc_msgSend$localStore
- _objc_msgSend$localizedDescription
- _objc_msgSend$logType
- _objc_msgSend$objectForKeyedSubscript:
- _objc_msgSend$orPredicateWithSubpredicates:
- _objc_msgSend$predicateWithFormat:
- _objc_msgSend$prepareWithCompletionHandler:
- _objc_msgSend$process
- _objc_msgSend$processIdentifier
- _objc_msgSend$remoteObjectProxy
- _objc_msgSend$resume
- _objc_msgSend$runDiagnosticWithDestinationDir:sandboxExtension:replyURL:
- _objc_msgSend$runMDDiagnoseWithDestination:
- _objc_msgSend$runUserDiagnosticsWithDestination:
- _objc_msgSend$sender
- _objc_msgSend$setDeleteOnAttach:
- _objc_msgSend$setEventHandler:
- _objc_msgSend$setFilterPredicate:
- _objc_msgSend$setFlags:
- _objc_msgSend$setInvalidationHandler:
- _objc_msgSend$setRemoteObjectInterface:
- _objc_msgSend$stringByAppendingPathComponent:
- _objc_msgSend$stringWithFormat:
- _objc_msgSend$subsystem
- _objc_msgSend$threadIdentifier
- _objc_msgSend$truncateAtOffset:error:
- _objc_msgSend$type
- _objc_msgSend$uniqueTemporaryDirectory
- _objc_msgSend$writeData:
- _objc_retainAutoreleaseReturnValue
- _objc_storeStrong
- _os_log_create

```

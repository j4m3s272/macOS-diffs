## PowerlogCore

> `/System/Library/PrivateFrameworks/PowerlogCore.framework/Versions/A/PowerlogCore`

```diff

-2973.80.185.0.0
-  __TEXT.__text: 0xd2958
+3031.100.241.0.0
+  __TEXT.__text: 0xd1994
   __TEXT.__auth_stubs: 0x15b0
-  __TEXT.__objc_methlist: 0x7ff0
-  __TEXT.__const: 0x5e0
-  __TEXT.__cstring: 0x10731
-  __TEXT.__oslogstring: 0x671b
-  __TEXT.__gcc_except_tab: 0x2104
-  __TEXT.__unwind_info: 0x2848
+  __TEXT.__objc_methlist: 0x8020
+  __TEXT.__const: 0x660
+  __TEXT.__cstring: 0x399fb
+  __TEXT.__oslogstring: 0x675e
+  __TEXT.__gcc_except_tab: 0x1fec
+  __TEXT.__unwind_info: 0x29f8
   __TEXT.__objc_classname: 0x888
-  __TEXT.__objc_methname: 0x11a74
+  __TEXT.__objc_methname: 0x11a98
   __TEXT.__objc_methtype: 0x183a
-  __TEXT.__objc_stubs: 0xe2e0
-  __DATA_CONST.__got: 0x5d0
+  __TEXT.__objc_stubs: 0xe2a0
+  __DATA_CONST.__got: 0x5c8
   __DATA_CONST.__const: 0xe20
   __DATA_CONST.__objc_classlist: 0x320
   __DATA_CONST.__objc_nlclslist: 0x80
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4b48
+  __DATA_CONST.__objc_selrefs: 0x4b50
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x290
-  __DATA_CONST.__objc_arraydata: 0xde0
+  __DATA_CONST.__objc_arraydata: 0x3d3e0
   __AUTH_CONST.__auth_got: 0xae8
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x3580
-  __AUTH_CONST.__cfstring: 0xfa60
+  __AUTH_CONST.__cfstring: 0x5e100
   __AUTH_CONST.__objc_const: 0x8bb8
-  __AUTH_CONST.__objc_intobj: 0xba0
-  __AUTH_CONST.__objc_doubleobj: 0x160
-  __AUTH_CONST.__objc_arrayobj: 0x318
-  __AUTH_CONST.__objc_dictobj: 0xa50
-  __AUTH.__objc_data: 0x500
+  __AUTH_CONST.__objc_intobj: 0x48c0
+  __AUTH_CONST.__objc_doubleobj: 0x12d0
+  __AUTH_CONST.__objc_arrayobj: 0xf18
+  __AUTH_CONST.__objc_dictobj: 0xe880
+  __AUTH.__objc_data: 0x460
   __DATA.__objc_ivar: 0x5f4
   __DATA.__data: 0x440
   __DATA.__bss: 0x1521
   __DATA.__common: 0x8
-  __DATA_DIRTY.__objc_data: 0x1a40
+  __DATA_DIRTY.__objc_data: 0x1ae0
   __DATA_DIRTY.__data: 0x14
-  __DATA_DIRTY.__bss: 0xf60
+  __DATA_DIRTY.__bss: 0xf48
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libsystemstats.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 9302BFEE-2AFF-3C9D-B848-5B8DF268047C
-  Functions: 4213
-  Symbols:   9965
+  UUID: 860C06A1-FBF8-30DA-BD71-3B1B85E1E5F3
+  Functions: 4243
+  Symbols:   10076
   CStrings:  0
 
Symbols:
+ +[PLAccountingOperator entryEventIntervalDefinitionDebugEnergyEstimateEvents]
+ +[PLOSMetricsUtilities resetCounter:]
+ +[PLUtilities grabSysctlValueInt64:]
+ +[PLUtilities grabSysctlValueInt64:].cold.1
+ +[PLUtilities grabSysctlValueInt64:].cold.2
+ +[PLUtilities nsFromMachTime:]
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ _OUTLINED_FUNCTION_18
+ __27-[PLArchiveManager migrate]_block_invoke.402
+ __27-[PLCoreStorage dailyTasks]_block_invoke.458
+ __35-[PLArchiveManager migrateArchive:]_block_invoke.386
+ __35-[PLCoreStorage registerDailyTasks]_block_invoke.413
+ __35-[PLCoreStorage registerDailyTasks]_block_invoke.413.cold.1
+ __35-[PLCoreStorage registerDailyTasks]_block_invoke.419
+ __35-[PLCoreStorage registerDailyTasks]_block_invoke.424
+ __35-[PLCoreStorage registerDailyTasks]_block_invoke.424.cold.1
+ __35-[PLCoreStorage registerDailyTasks]_block_invoke_2.425
+ __36-[PLCoreStorage configureCacheFlush]_block_invoke.293
+ __36-[PLCoreStorage configureCacheFlush]_block_invoke_2.294
+ __39-[PLCoreStorage flushCachesWithReason:]_block_invoke.659
+ __39-[PLCoreStorage flushCachesWithReason:]_block_invoke.661
+ __39-[PLCoreStorage flushCachesWithReason:]_block_invoke.665
+ __41-[PLArchiveManager trimXcodeOrganizerLog]_block_invoke.364
+ __41-[PLCoreStorage initOperatorDependancies]_block_invoke.341
+ __42+[PLSubmissionConfig clearTaskingDefaults]_block_invoke.387
+ __42+[PLSubmissionConfig clearTaskingDefaults]_block_invoke.393
+ __42+[PLSubmissionConfig clearTaskingDefaults]_block_invoke.399
+ __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.450
+ __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.456
+ __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.466
+ __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.477
+ __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.483
+ __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.492
+ __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.513
+ __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.519
+ __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.525
+ __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.532
+ __46-[PLArchiveManager trimExtendedPersistenceLog]_block_invoke.363
+ __46-[PPSSQLStorage handleSchemaMismatchForTable:]_block_invoke.166
+ __46-[PPSSQLStorage handleSchemaMismatchForTable:]_block_invoke.171
+ __47-[PLArchiveManager trimBackgroundProcessingLog]_block_invoke.365
+ __74-[PLCoreStorage handleSchemaMismatchForTable:expectedVersion:schemaMatch:]_block_invoke.553
+ __block_literal_global.279
+ __block_literal_global.309
+ __block_literal_global.312
+ __block_literal_global.352
+ __block_literal_global.353
+ __block_literal_global.364
+ __block_literal_global.376
+ __block_literal_global.385
+ __block_literal_global.506
+ __block_literal_global.511
+ __block_literal_global.534
+ __block_literal_global.543
+ __block_literal_global.629
+ __block_literal_global.631
+ __block_literal_global.634
+ __block_literal_global.644
+ __block_literal_global.647
+ __block_literal_global.845
+ __block_literal_global.88
+ __block_literal_global.96
+ __os_metric_reset_impl
+ _getAllowblocklist
+ _getClientPermissions
+ _getPerfPowerServicesTelemetryAllowlist
+ _getPowermodels
+ _getRapidAllowblocklist
+ _getSessionsAllowlist
+ _objc_msgSend$entryEventIntervalDefinitionDebugEnergyEstimateEvents
+ clearTaskingDefaults.classDebugEnabled.386
+ clearTaskingDefaults.classDebugEnabled.392
+ clearTaskingDefaults.classDebugEnabled.398
+ clearTaskingDefaults.defaultOnce.385
+ clearTaskingDefaults.defaultOnce.391
+ clearTaskingDefaults.defaultOnce.397
+ flushCachesWithReason:.defaultOnce.660
+ handleSchemaMismatchForTable:expectedVersion:schemaMatch:.classDebugEnabled.552
+ handleSchemaMismatchForTable:expectedVersion:schemaMatch:.defaultOnce.551
+ migrateArchive:.classDebugEnabled.385
+ migrateArchive:.defaultOnce.384
+ registerDailyTasks.classDebugEnabled.418
+ registerDailyTasks.defaultOnce.417
+ shouldStartTaskingToday.classDebugEnabled.449
+ shouldStartTaskingToday.classDebugEnabled.455
+ shouldStartTaskingToday.classDebugEnabled.476
+ shouldStartTaskingToday.classDebugEnabled.482
+ shouldStartTaskingToday.classDebugEnabled.491
+ shouldStartTaskingToday.classDebugEnabled.512
+ shouldStartTaskingToday.classDebugEnabled.518
+ shouldStartTaskingToday.classDebugEnabled.524
+ shouldStartTaskingToday.defaultOnce.448
+ shouldStartTaskingToday.defaultOnce.454
+ shouldStartTaskingToday.defaultOnce.475
+ shouldStartTaskingToday.defaultOnce.481
+ shouldStartTaskingToday.defaultOnce.490
+ shouldStartTaskingToday.defaultOnce.511
+ shouldStartTaskingToday.defaultOnce.517
+ shouldStartTaskingToday.defaultOnce.523
- -[PLCoreStorage flushCachesWithReason:].cold.2
- _OBJC_CLASS_$_NSBundle
- __27-[PLArchiveManager migrate]_block_invoke.396
- __27-[PLCoreStorage dailyTasks]_block_invoke.455
- __35-[PLArchiveManager migrateArchive:]_block_invoke.380
- __35-[PLCoreStorage registerDailyTasks]_block_invoke.410
- __35-[PLCoreStorage registerDailyTasks]_block_invoke.410.cold.1
- __35-[PLCoreStorage registerDailyTasks]_block_invoke.416
- __35-[PLCoreStorage registerDailyTasks]_block_invoke.421
- __35-[PLCoreStorage registerDailyTasks]_block_invoke.421.cold.1
- __35-[PLCoreStorage registerDailyTasks]_block_invoke_2.422
- __36-[PLCoreStorage configureCacheFlush]_block_invoke.290
- __36-[PLCoreStorage configureCacheFlush]_block_invoke_2.291
- __39-[PLCoreStorage flushCachesWithReason:]_block_invoke.656
- __39-[PLCoreStorage flushCachesWithReason:]_block_invoke.658
- __39-[PLCoreStorage flushCachesWithReason:]_block_invoke.662
- __41-[PLArchiveManager trimXcodeOrganizerLog]_block_invoke.358
- __41-[PLCoreStorage initOperatorDependancies]_block_invoke.338
- __42+[PLSubmissionConfig clearTaskingDefaults]_block_invoke.384
- __42+[PLSubmissionConfig clearTaskingDefaults]_block_invoke.390
- __42+[PLSubmissionConfig clearTaskingDefaults]_block_invoke.396
- __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.447
- __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.453
- __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.463
- __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.474
- __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.480
- __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.489
- __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.510
- __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.516
- __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.522
- __45-[PLSubmissionConfig shouldStartTaskingToday]_block_invoke.529
- __46-[PLArchiveManager trimExtendedPersistenceLog]_block_invoke.357
- __46-[PPSSQLStorage handleSchemaMismatchForTable:]_block_invoke.165
- __46-[PPSSQLStorage handleSchemaMismatchForTable:]_block_invoke.170
- __47-[PLArchiveManager trimBackgroundProcessingLog]_block_invoke.359
- __74-[PLCoreStorage handleSchemaMismatchForTable:expectedVersion:schemaMatch:]_block_invoke.550
- ___32+[PLUtilities getAllowblocklist]_block_invoke
- ___39+[PPSCoreUtilities getPrivacyAllowlist]_block_invoke
- __block_literal_global.306
- __block_literal_global.340
- __block_literal_global.347
- __block_literal_global.349
- __block_literal_global.361
- __block_literal_global.373
- __block_literal_global.382
- __block_literal_global.513
- __block_literal_global.518
- __block_literal_global.531
- __block_literal_global.540
- __block_literal_global.56
- __block_literal_global.636
- __block_literal_global.645
- __block_literal_global.648
- __block_literal_global.651
- __block_literal_global.654
- __block_literal_global.849
- _objc_msgSend$bundleForClass:
- _objc_msgSend$dictionaryWithContentsOfFile:
- _objc_msgSend$pathForResource:ofType:
- _objc_retainAutoreleaseReturnValue
- clearTaskingDefaults.classDebugEnabled.383
- clearTaskingDefaults.classDebugEnabled.389
- clearTaskingDefaults.classDebugEnabled.395
- clearTaskingDefaults.defaultOnce.382
- clearTaskingDefaults.defaultOnce.388
- clearTaskingDefaults.defaultOnce.394
- flushCachesWithReason:.defaultOnce.657
- getAllowblocklist.d
- getAllowblocklist.once_token
- getPrivacyAllowlist.d
- getPrivacyAllowlist.once_token
- handleSchemaMismatchForTable:expectedVersion:schemaMatch:.classDebugEnabled.549
- handleSchemaMismatchForTable:expectedVersion:schemaMatch:.defaultOnce.548
- migrateArchive:.classDebugEnabled.379
- migrateArchive:.defaultOnce.378
- registerDailyTasks.classDebugEnabled.415
- registerDailyTasks.defaultOnce.414
- shouldStartTaskingToday.classDebugEnabled.446
- shouldStartTaskingToday.classDebugEnabled.452
- shouldStartTaskingToday.classDebugEnabled.473
- shouldStartTaskingToday.classDebugEnabled.479
- shouldStartTaskingToday.classDebugEnabled.488
- shouldStartTaskingToday.classDebugEnabled.509
- shouldStartTaskingToday.classDebugEnabled.515
- shouldStartTaskingToday.classDebugEnabled.521
- shouldStartTaskingToday.defaultOnce.445
- shouldStartTaskingToday.defaultOnce.451
- shouldStartTaskingToday.defaultOnce.472
- shouldStartTaskingToday.defaultOnce.478
- shouldStartTaskingToday.defaultOnce.487
- shouldStartTaskingToday.defaultOnce.508
- shouldStartTaskingToday.defaultOnce.514
- shouldStartTaskingToday.defaultOnce.520

```

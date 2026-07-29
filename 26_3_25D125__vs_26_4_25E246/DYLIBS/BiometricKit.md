## BiometricKit

> `/System/Library/PrivateFrameworks/BiometricKit.framework/Versions/A/BiometricKit`

```diff

-545.40.2.0.0
-  __TEXT.__text: 0x31408
-  __TEXT.__auth_stubs: 0x5a0
-  __TEXT.__objc_methlist: 0x2a24
-  __TEXT.__const: 0x140
-  __TEXT.__oslogstring: 0x3d80
-  __TEXT.__cstring: 0x18c3
-  __TEXT.__gcc_except_tab: 0xccc
-  __TEXT.__unwind_info: 0xe58
-  __TEXT.__objc_classname: 0x4e7
-  __TEXT.__objc_methname: 0x59ff
-  __TEXT.__objc_methtype: 0x1276
-  __TEXT.__objc_stubs: 0x33c0
-  __DATA_CONST.__got: 0x208
+545.100.10.0.0
+  __TEXT.__text: 0x30f30
+  __TEXT.__auth_stubs: 0x590
+  __TEXT.__objc_methlist: 0x2a4c
+  __TEXT.__const: 0x138
+  __TEXT.__oslogstring: 0x3e67
+  __TEXT.__cstring: 0x185d
+  __TEXT.__gcc_except_tab: 0xbb4
+  __TEXT.__unwind_info: 0xfc8
+  __TEXT.__objc_classname: 0x4d2
+  __TEXT.__objc_methname: 0x593d
+  __TEXT.__objc_methtype: 0x1262
+  __TEXT.__objc_stubs: 0x3260
+  __DATA_CONST.__got: 0x1d8
   __DATA_CONST.__const: 0x1b8
-  __DATA_CONST.__objc_classlist: 0x178
+  __DATA_CONST.__objc_classlist: 0x170
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1628
+  __DATA_CONST.__objc_selrefs: 0x15e8
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0xd0
   __DATA_CONST.__objc_arraydata: 0x50
-  __AUTH_CONST.__auth_got: 0x2e0
+  __AUTH_CONST.__auth_got: 0x2d8
   __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0xd20
-  __AUTH_CONST.__cfstring: 0x1120
-  __AUTH_CONST.__objc_const: 0x5278
+  __AUTH_CONST.__const: 0xcf0
+  __AUTH_CONST.__cfstring: 0x1080
+  __AUTH_CONST.__objc_const: 0x51f0
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_intobj: 0x60
-  __AUTH.__objc_data: 0x9b0
+  __AUTH.__objc_data: 0x960
   __DATA.__objc_ivar: 0x2e4
   __DATA.__data: 0x2a0
   __DATA.__bss: 0x28

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 856F3F68-4E64-3DC0-8484-B99B29E9C2A2
-  Functions: 1214
-  Symbols:   2604
+  UUID: 97C0A0F3-35F6-3022-B9AD-0F4BC2EC2382
+  Functions: 1235
+  Symbols:   2599
   CStrings:  0
 
Symbols:
+ +[BKDefaults removeAllPreferencesWithError:]
+ +[BKDefaults removeAllPreferencesWithError:].cold.1
+ +[BKDefaults setValue:forKey:withError:]
+ +[BKDefaults valueForKey:withError:]
+ +[BioUserDefaults initialize]
+ +[BioUserDefaults initialize].cold.1
+ +[BioUserDefaults removeAllPreferences]
+ +[BioUserDefaults removeLegacyPreferences]
+ -[BKAccessory initWithServerAccessory:device:].cold.1
+ -[BKAccessoryGroup initWithServerAccessoryGroup:device:].cold.1
+ -[BioUserDefaults objectForKey:]
+ -[BiometricKitXPCClient removeAllPreferences]
+ GCC_except_table295
+ GCC_except_table3
+ _CFPreferencesSetMultiple
+ _OUTLINED_FUNCTION_18
+ _OUTLINED_FUNCTION_19
+ _OUTLINED_FUNCTION_20
+ _OUTLINED_FUNCTION_21
+ _OUTLINED_FUNCTION_22
+ _OUTLINED_FUNCTION_23
+ __32-[BiometricKitXPCClient connect]_block_invoke.292
+ __48-[BiometricKitXPCClientConnection xpcConnection]_block_invoke.223
+ __48-[BiometricKitXPCClientConnection xpcConnection]_block_invoke.225
+ __48-[BiometricKitXPCClientConnection xpcConnection]_block_invoke.229
+ __68-[BiometricKitXPCClient enroll:forUser:withOptions:async:withReply:]_block_invoke.306
+ __68-[BiometricKitXPCClient enroll:forUser:withOptions:async:withReply:]_block_invoke.309
+ ___45-[BiometricKitXPCClient removeAllPreferences]_block_invoke
+ ___45-[BiometricKitXPCClient removeAllPreferences]_block_invoke_2
+ __block_literal_global.294
+ __block_literal_global.296
+ __block_literal_global.298
+ __block_literal_global.302
+ __block_literal_global.304
+ __block_literal_global.311
+ __block_literal_global.313
+ __block_literal_global.315
+ __block_literal_global.320
+ __block_literal_global.325
+ __block_literal_global.330
+ __block_literal_global.334
+ __block_literal_global.339
+ __block_literal_global.341
+ __block_literal_global.343
+ __block_literal_global.348
+ __block_literal_global.353
+ __block_literal_global.358
+ __block_literal_global.363
+ __block_literal_global.366
+ __block_literal_global.368
+ __block_literal_global.370
+ __block_literal_global.372
+ __block_literal_global.374
+ __block_literal_global.376
+ __block_literal_global.378
+ __block_literal_global.380
+ __block_literal_global.385
+ __block_literal_global.387
+ __block_literal_global.389
+ __block_literal_global.394
+ __block_literal_global.399
+ __block_literal_global.401
+ __block_literal_global.403
+ __block_literal_global.405
+ __block_literal_global.410
+ _objc_msgSend$removeAllPreferences
+ _objc_msgSend$removeAllPreferencesWithClient:replyBlock:
+ _objc_msgSend$removeLegacyPreferences
- +[BiometricPreferences preferenceValueOfClass:forKey:]
- +[BiometricPreferences setPreferenceValue:forKey:]
- +[BiometricSupportTools analyticsOSLogNSDictionary:forEvent:]
- +[BiometricSupportTools analyticsOSLogNSDictionary:forEvent:toLogPath:withPrefix:]
- +[BiometricSupportTools analyticsOSLogNSDictionary:forEvent:toLogPath:withPrefix:].cold.1
- GCC_except_table2
- GCC_except_table8
- _NSFileOwnerAccountName
- _NSFileProtectionKey
- _NSFileProtectionNone
- _OBJC_CLASS_$_BiometricPreferences
- _OBJC_CLASS_$_NSMutableString
- _OBJC_METACLASS_$_BiometricPreferences
- __32-[BiometricKitXPCClient connect]_block_invoke.291
- __48-[BiometricKitXPCClientConnection xpcConnection]_block_invoke.222
- __48-[BiometricKitXPCClientConnection xpcConnection]_block_invoke.224
- __48-[BiometricKitXPCClientConnection xpcConnection]_block_invoke.228
- __68-[BiometricKitXPCClient enroll:forUser:withOptions:async:withReply:]_block_invoke.305
- __68-[BiometricKitXPCClient enroll:forUser:withOptions:async:withReply:]_block_invoke.308
- __GenerateTemplateTopology.cold.2
- __OBJC_$_CLASS_METHODS_BiometricPreferences
- __OBJC_CLASS_RO_$_BiometricPreferences
- __OBJC_METACLASS_RO_$_BiometricPreferences
- __TranslateNodePlacement.cold.4
- ___82+[BiometricSupportTools analyticsOSLogNSDictionary:forEvent:toLogPath:withPrefix:]_block_invoke
- ___block_descriptor_80_e8_32s40s48s56s64s72r_e5_v8?0l
- ___copy_helper_block_e8_32s40s48s56s64s72r
- ___destroy_helper_block_e8_32s40s48s56s64s72r
- __block_literal_global.293
- __block_literal_global.295
- __block_literal_global.297
- __block_literal_global.301
- __block_literal_global.303
- __block_literal_global.310
- __block_literal_global.312
- __block_literal_global.314
- __block_literal_global.319
- __block_literal_global.324
- __block_literal_global.329
- __block_literal_global.333
- __block_literal_global.338
- __block_literal_global.340
- __block_literal_global.342
- __block_literal_global.347
- __block_literal_global.352
- __block_literal_global.357
- __block_literal_global.362
- __block_literal_global.365
- __block_literal_global.367
- __block_literal_global.369
- __block_literal_global.371
- __block_literal_global.373
- __block_literal_global.375
- __block_literal_global.377
- __block_literal_global.379
- __block_literal_global.384
- __block_literal_global.386
- __block_literal_global.388
- __block_literal_global.393
- __block_literal_global.398
- __block_literal_global.400
- __block_literal_global.402
- __block_literal_global.404
- __block_literal_global.409
- _objc_msgSend$analyticsOSLogNSDictionary:forEvent:toLogPath:withPrefix:
- _objc_msgSend$appendString:
- _objc_msgSend$boolForKey:
- _objc_msgSend$date
- _objc_msgSend$description
- _objc_msgSend$dictionaryWithContentsOfFile:
- _objc_msgSend$fileExistsAtPath:
- _objc_msgSend$getParagraphStart:end:contentsEnd:forRange:
- _objc_msgSend$objectAtIndexedSubscript:
- _objc_msgSend$sharedInstance
- _objc_msgSend$string
- _objc_msgSend$substringWithRange:
- _objc_msgSend$timeIntervalSince1970
- _objc_msgSend$writeToFile:atomically:
- _objc_retainAutoreleaseReturnValue
- _os_transaction_create

```

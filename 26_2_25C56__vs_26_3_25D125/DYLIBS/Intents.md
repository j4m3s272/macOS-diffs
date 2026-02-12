## Intents

> `/System/Library/Frameworks/Intents.framework/Versions/A/Intents`

```diff

-4015.2.3.0.0
-  __TEXT.__text: 0x4c7a98
-  __TEXT.__auth_stubs: 0xd30
-  __TEXT.__objc_methlist: 0x7aaa4
+4015.3.3.0.0
+  __TEXT.__text: 0x4c88fc
+  __TEXT.__auth_stubs: 0xd60
+  __TEXT.__objc_methlist: 0x7aadc
   __TEXT.__const: 0x1e68
   __TEXT.__dlopen_cstrs: 0xb0a
-  __TEXT.__gcc_except_tab: 0x2178
-  __TEXT.__oslogstring: 0x53c6
-  __TEXT.__cstring: 0x4bce7
+  __TEXT.__gcc_except_tab: 0x21b4
+  __TEXT.__oslogstring: 0x5525
+  __TEXT.__cstring: 0x4be0a
   __TEXT.__ustring: 0x512
-  __TEXT.__unwind_info: 0xf4d8
+  __TEXT.__unwind_info: 0xf4e8
   __TEXT.__objc_classname: 0x12514
-  __TEXT.__objc_methname: 0x6ab39
-  __TEXT.__objc_methtype: 0xcba0
-  __TEXT.__objc_stubs: 0x334c0
+  __TEXT.__objc_methname: 0x6ac2b
+  __TEXT.__objc_methtype: 0xcbc3
+  __TEXT.__objc_stubs: 0x33580
   __DATA_CONST.__got: 0x28e0
   __DATA_CONST.__const: 0x9ac8
   __DATA_CONST.__objc_classlist: 0x29e0
   __DATA_CONST.__objc_catlist: 0xf8
   __DATA_CONST.__objc_protolist: 0x19b8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x154c0
+  __DATA_CONST.__objc_selrefs: 0x154f8
   __DATA_CONST.__objc_protorefs: 0x90
   __DATA_CONST.__objc_superrefs: 0x1438
   __DATA_CONST.__objc_arraydata: 0xd100
-  __AUTH_CONST.__auth_got: 0x6b0
+  __AUTH_CONST.__auth_got: 0x6c8
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x3e20
-  __AUTH_CONST.__cfstring: 0x45460
-  __AUTH_CONST.__objc_const: 0xb70c8
+  __AUTH_CONST.__cfstring: 0x45520
+  __AUTH_CONST.__objc_const: 0xb70f8
   __AUTH_CONST.__objc_intobj: 0x798
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_arrayobj: 0x53b8
   __AUTH_CONST.__objc_dictobj: 0x3b38
   __AUTH.__objc_data: 0x15770
-  __DATA.__objc_ivar: 0x3d24
+  __DATA.__objc_ivar: 0x3d28
   __DATA.__data: 0x13538
   __DATA.__bss: 0xc28
   __DATA.__common: 0x8

   - /System/Library/Frameworks/CoreLocation.framework/Versions/A/CoreLocation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
+  - /System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/Frameworks/UniformTypeIdentifiers.framework/Versions/A/UniformTypeIdentifiers
   - /System/Library/Frameworks/_LocationEssentials.framework/Versions/A/_LocationEssentials

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 5997720A-C6F0-3F64-9602-103722F6D175
-  Functions: 31135
-  Symbols:   59890
+  UUID: C183183F-C375-3C6F-83ED-8DA0D2C947D8
+  Functions: 31140
+  Symbols:   59905
   CStrings:  0
 
Symbols:
+ +[INHelperServiceAccessSpecifier accessSpecifierFilteredForAssociatedAppBundleIdentifier:auditToken:]
+ -[INHelperServiceAccessSpecifier associatedAuditToken]
+ -[INHelperServiceAccessSpecifier initWithAccessLevel:associatedAppBundleIdentifier:auditToken:]
+ -[INImageFilePersistence _validateImageData:error:]
+ -[INImageServiceConnection _validateImageData:error:]
+ -[_INURLImage(INPortableImageLoader) _validateFileURLAccess:accessSpecifier:error:]
+ -[_INURLImage(INPortableImageLoader) _validateFileURLAccess:error:]
+ ContactsLibraryCore.frameworkLibrary.114407
+ CoreGraphicsLibrary.139988
+ CoreGraphicsLibraryCore.frameworkLibrary.139993
+ CoreSpotlightLibraryCore.frameworkLibrary.79877
+ GCC_except_table13192
+ GCC_except_table13760
+ GCC_except_table13764
+ GCC_except_table14009
+ GCC_except_table14536
+ GCC_except_table15214
+ GCC_except_table15218
+ GCC_except_table16348
+ GCC_except_table16451
+ GCC_except_table16459
+ GCC_except_table16460
+ GCC_except_table16762
+ GCC_except_table18408
+ GCC_except_table19064
+ GCC_except_table19221
+ GCC_except_table19249
+ GCC_except_table20254
+ GCC_except_table20256
+ GCC_except_table20259
+ GCC_except_table20413
+ GCC_except_table21440
+ GCC_except_table21742
+ GCC_except_table22810
+ GCC_except_table22813
+ GCC_except_table22816
+ GCC_except_table23431
+ GCC_except_table23861
+ GCC_except_table24171
+ GCC_except_table25646
+ GCC_except_table25658
+ GCC_except_table27532
+ GCC_except_table27533
+ GCC_except_table27534
+ GCC_except_table27535
+ GCC_except_table29232
+ GCC_except_table29234
+ GCC_except_table29242
+ GCC_except_table29244
+ GCC_except_table29253
+ GCC_except_table30301
+ GCC_except_table30315
+ GCC_except_table30316
+ GCC_except_table30325
+ GCC_except_table30326
+ GCC_except_table30327
+ GCC_except_table30329
+ GCC_except_table30518
+ HealthKitLibraryCore.frameworkLibrary.95670
+ IntentsUILibraryCore.frameworkLibrary.83753
+ LinkServicesLibraryCore.frameworkLibrary.169280
+ OBJC_IVAR_$_INHelperServiceAccessSpecifier._associatedAuditToken
+ VoiceShortcutClientLibraryCore.frameworkLibrary.116322
+ VoiceShortcutClientLibraryCore.frameworkLibrary.126838
+ _CGImageSourceCopyPropertiesAtIndex
+ _CGImageSourceCreateWithData
+ __32-[INImageServiceConnection init]_block_invoke.13
+ __68-[INImageServiceConnection loadDataImageFromImage:scaledSize:error:]_block_invoke.20
+ __77-[INImageServiceConnection fetchShareExtensionIntentForExtensionContextUUID:]_block_invoke.84
+ __77-[INImageServiceConnection imageServiceSchemaURLsForBundleIdentifiers:error:]_block_invoke.69
+ __77-[INImageServiceConnection imageServiceSchemaURLsForBundleIdentifiers:error:]_block_invoke_2.70
+ __79-[INImageServiceConnection storeImage:scaled:qualityOfService:storeType:error:]_block_invoke.91
+ __97-[_INURLImage(INPortableImageLoader) _loadImageDataAndSizeWithHelper:accessSpecifier:completion:]_block_invoke.135
+ __97-[_INURLImage(INPortableImageLoader) _loadImageDataAndSizeWithHelper:accessSpecifier:completion:]_block_invoke.139
+ __97-[_INURLImage(INPortableImageLoader) _loadImageDataAndSizeWithHelper:accessSpecifier:completion:]_block_invoke.143
+ __Block_byref_object_copy_.100696
+ __Block_byref_object_copy_.107760
+ __Block_byref_object_copy_.68357
+ __Block_byref_object_copy_.69182
+ __Block_byref_object_copy_.72049
+ __Block_byref_object_copy_.75264
+ __Block_byref_object_copy_.90561
+ __Block_byref_object_dispose_.100697
+ __Block_byref_object_dispose_.107761
+ __Block_byref_object_dispose_.68358
+ __Block_byref_object_dispose_.69183
+ __Block_byref_object_dispose_.72050
+ __Block_byref_object_dispose_.75265
+ __Block_byref_object_dispose_.90562
+ __ContactsLibraryCore_block_invoke.114408
+ __CoreGraphicsLibraryCore_block_invoke.139994
+ __CoreSpotlightLibraryCore_block_invoke.79878
+ __HealthKitLibraryCore_block_invoke.95671
+ __IntentsUILibraryCore_block_invoke.83754
+ __LinkServicesLibraryCore_block_invoke.169281
+ __VoiceShortcutClientLibraryCore_block_invoke.116323
+ __VoiceShortcutClientLibraryCore_block_invoke.126839
+ __block_literal_global.10.105732
+ __block_literal_global.100477
+ __block_literal_global.100604
+ __block_literal_global.105722
+ __block_literal_global.107994
+ __block_literal_global.109012
+ __block_literal_global.115050
+ __block_literal_global.12.161571
+ __block_literal_global.123121
+ __block_literal_global.126911
+ __block_literal_global.129319
+ __block_literal_global.13.105734
+ __block_literal_global.161559
+ __block_literal_global.5.94264
+ __block_literal_global.68447
+ __block_literal_global.68563
+ __block_literal_global.69184
+ __block_literal_global.70.75179
+ __block_literal_global.70594
+ __block_literal_global.71358
+ __block_literal_global.72100
+ __block_literal_global.72162
+ __block_literal_global.73
+ __block_literal_global.75138
+ __block_literal_global.76
+ __block_literal_global.77463
+ __block_literal_global.81
+ __block_literal_global.82475
+ __block_literal_global.83
+ __block_literal_global.91.72101
+ __block_literal_global.91537
+ __block_literal_global.92398
+ __block_literal_global.93.77455
+ __block_literal_global.94288
+ __block_literal_global.98
+ __block_literal_global.98973
+ __getCGColorCreateSRGBSymbolLoc_block_invoke.140040
+ __getCGColorGetComponentsSymbolLoc_block_invoke.139987
+ __getCNPostalAddressClass_block_invoke.114406
+ __getCSSearchableItemAttributeSetClass_block_invoke.79876
+ __getHKUnitClass_block_invoke.95669
+ _objc_msgSend$_validateFileURLAccess:accessSpecifier:error:
+ _objc_msgSend$_validateImageData:error:
+ _objc_msgSend$accessSpecifierFilteredForAssociatedAppBundleIdentifier:auditToken:
+ _objc_msgSend$associatedAuditToken
+ _objc_msgSend$dataWithContentsOfURL:
+ _objc_msgSend$if_isSystem
+ _objc_msgSend$initWithAccessLevel:associatedAppBundleIdentifier:auditToken:
+ _objc_msgSend$initWithBytes:length:
+ _sandbox_check_by_audit_token
+ audit_stringContacts.114413
+ audit_stringCoreGraphics.139996
+ audit_stringCoreSpotlight.79883
+ audit_stringHealthKit.95676
+ audit_stringLinkServices.169286
+ audit_stringVoiceShortcutClient.116328
+ audit_stringVoiceShortcutClient.126844
+ getCGColorCreateSRGBSymbolLoc.ptr.140039
+ getCGColorGetComponentsSymbolLoc.ptr.139986
+ getCNPostalAddressClass.softClass.114405
+ getCSSearchableItemAttributeSetClass.softClass.79875
+ getHKUnitClass.95667
+ getHKUnitClass.softClass.95668
+ intentDescription.intentDescription.68564
+ intentDescription.onceToken.68562
+ serviceIdentifier.onceToken.83725
+ serviceIdentifier.sServiceIdentifier.83726
+ sharedCache.onceToken.82474
+ sharedManager.onceToken.126910
+ sharedManager.sharedManager.126912
+ sharedProvider.onceToken.161570
- +[INHelperServiceAccessSpecifier accessSpecifierFilteredForAssociatedAppBundleIdentifier:]
- -[INHelperServiceAccessSpecifier initWithAccessLevel:associatedAppBundleIdentifier:]
- ContactsLibraryCore.frameworkLibrary.114369
- CoreGraphicsLibrary.139942
- CoreGraphicsLibraryCore.frameworkLibrary.139947
- CoreSpotlightLibraryCore.frameworkLibrary.79864
- GCC_except_table13191
- GCC_except_table13759
- GCC_except_table13763
- GCC_except_table14008
- GCC_except_table14535
- GCC_except_table15213
- GCC_except_table15217
- GCC_except_table16345
- GCC_except_table16448
- GCC_except_table16456
- GCC_except_table16457
- GCC_except_table16759
- GCC_except_table18405
- GCC_except_table19060
- GCC_except_table19217
- GCC_except_table19245
- GCC_except_table20250
- GCC_except_table20252
- GCC_except_table20255
- GCC_except_table20409
- GCC_except_table21436
- GCC_except_table21737
- GCC_except_table22805
- GCC_except_table22808
- GCC_except_table22811
- GCC_except_table23426
- GCC_except_table23856
- GCC_except_table24166
- GCC_except_table25641
- GCC_except_table25653
- GCC_except_table27524
- GCC_except_table27527
- GCC_except_table27528
- GCC_except_table27530
- GCC_except_table29222
- GCC_except_table29229
- GCC_except_table29237
- GCC_except_table29239
- GCC_except_table29248
- GCC_except_table30296
- GCC_except_table30304
- GCC_except_table30305
- GCC_except_table30311
- GCC_except_table30312
- GCC_except_table30320
- GCC_except_table30321
- GCC_except_table30513
- HealthKitLibraryCore.frameworkLibrary.95644
- IntentsUILibraryCore.frameworkLibrary.83740
- LinkServicesLibraryCore.frameworkLibrary.169234
- VoiceShortcutClientLibraryCore.frameworkLibrary.116276
- VoiceShortcutClientLibraryCore.frameworkLibrary.126792
- __32-[INImageServiceConnection init]_block_invoke.2
- __68-[INImageServiceConnection loadDataImageFromImage:scaledSize:error:]_block_invoke.9
- __77-[INImageServiceConnection fetchShareExtensionIntentForExtensionContextUUID:]_block_invoke.75
- __77-[INImageServiceConnection imageServiceSchemaURLsForBundleIdentifiers:error:]_block_invoke.60
- __77-[INImageServiceConnection imageServiceSchemaURLsForBundleIdentifiers:error:]_block_invoke_2.61
- __79-[INImageServiceConnection storeImage:scaled:qualityOfService:storeType:error:]_block_invoke.82
- __97-[_INURLImage(INPortableImageLoader) _loadImageDataAndSizeWithHelper:accessSpecifier:completion:]_block_invoke.125
- __97-[_INURLImage(INPortableImageLoader) _loadImageDataAndSizeWithHelper:accessSpecifier:completion:]_block_invoke.129
- __97-[_INURLImage(INPortableImageLoader) _loadImageDataAndSizeWithHelper:accessSpecifier:completion:]_block_invoke.133
- __Block_byref_object_copy_.100658
- __Block_byref_object_copy_.107722
- __Block_byref_object_copy_.68354
- __Block_byref_object_copy_.69169
- __Block_byref_object_copy_.72036
- __Block_byref_object_copy_.75251
- __Block_byref_object_copy_.90535
- __Block_byref_object_dispose_.100659
- __Block_byref_object_dispose_.107723
- __Block_byref_object_dispose_.68355
- __Block_byref_object_dispose_.69170
- __Block_byref_object_dispose_.72037
- __Block_byref_object_dispose_.75252
- __Block_byref_object_dispose_.90536
- __ContactsLibraryCore_block_invoke.114370
- __CoreGraphicsLibraryCore_block_invoke.139948
- __CoreSpotlightLibraryCore_block_invoke.79865
- __HealthKitLibraryCore_block_invoke.95645
- __IntentsUILibraryCore_block_invoke.83741
- __LinkServicesLibraryCore_block_invoke.169235
- __VoiceShortcutClientLibraryCore_block_invoke.116277
- __VoiceShortcutClientLibraryCore_block_invoke.126793
- __block_literal_global.10.105694
- __block_literal_global.100439
- __block_literal_global.100566
- __block_literal_global.105684
- __block_literal_global.107956
- __block_literal_global.108974
- __block_literal_global.115012
- __block_literal_global.12.161525
- __block_literal_global.123075
- __block_literal_global.126865
- __block_literal_global.129273
- __block_literal_global.13.105696
- __block_literal_global.161513
- __block_literal_global.5.94238
- __block_literal_global.64
- __block_literal_global.67
- __block_literal_global.68433
- __block_literal_global.68550
- __block_literal_global.69171
- __block_literal_global.70.75166
- __block_literal_global.70581
- __block_literal_global.71345
- __block_literal_global.72
- __block_literal_global.72087
- __block_literal_global.72149
- __block_literal_global.74
- __block_literal_global.75125
- __block_literal_global.77450
- __block_literal_global.82462
- __block_literal_global.89
- __block_literal_global.91.72088
- __block_literal_global.91511
- __block_literal_global.92372
- __block_literal_global.93.77442
- __block_literal_global.94262
- __block_literal_global.98935
- __getCGColorCreateSRGBSymbolLoc_block_invoke.139994
- __getCGColorGetComponentsSymbolLoc_block_invoke.139941
- __getCNPostalAddressClass_block_invoke.114368
- __getCSSearchableItemAttributeSetClass_block_invoke.79863
- __getHKUnitClass_block_invoke.95643
- _objc_msgSend$accessSpecifierFilteredForAssociatedAppBundleIdentifier:
- _objc_msgSend$initWithAccessLevel:associatedAppBundleIdentifier:
- audit_stringContacts.114375
- audit_stringCoreGraphics.139950
- audit_stringCoreSpotlight.79870
- audit_stringHealthKit.95650
- audit_stringLinkServices.169240
- audit_stringVoiceShortcutClient.116282
- audit_stringVoiceShortcutClient.126798
- getCGColorCreateSRGBSymbolLoc.ptr.139993
- getCGColorGetComponentsSymbolLoc.ptr.139940
- getCNPostalAddressClass.softClass.114367
- getCSSearchableItemAttributeSetClass.softClass.79862
- getHKUnitClass.95641
- getHKUnitClass.softClass.95642
- intentDescription.intentDescription.68551
- intentDescription.onceToken.68549
- serviceIdentifier.onceToken.83712
- serviceIdentifier.sServiceIdentifier.83713
- sharedCache.onceToken.82461
- sharedManager.onceToken.126864
- sharedManager.sharedManager.126866
- sharedProvider.onceToken.161524

```

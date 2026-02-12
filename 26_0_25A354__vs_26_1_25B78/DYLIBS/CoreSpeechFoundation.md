## CoreSpeechFoundation

> `/System/Library/PrivateFrameworks/CoreSpeechFoundation.framework/Versions/A/CoreSpeechFoundation`

```diff

-3500.122.2.14.1
-  __TEXT.__text: 0xc346c
-  __TEXT.__auth_stubs: 0x1cf0
-  __TEXT.__objc_methlist: 0xc250
-  __TEXT.__const: 0x858
-  __TEXT.__dlopen_cstrs: 0x130
+3505.25.1.0.0
+  __TEXT.__text: 0xc5680
+  __TEXT.__auth_stubs: 0x1d00
+  __TEXT.__objc_methlist: 0xc428
+  __TEXT.__const: 0x868
+  __TEXT.__dlopen_cstrs: 0x18c
   __TEXT.__constg_swiftt: 0x240
   __TEXT.__swift5_typeref: 0x185
   __TEXT.__swift5_builtin: 0x28
   __TEXT.__swift5_types: 0x1c
-  __TEXT.__cstring: 0x14177
+  __TEXT.__cstring: 0x1449f
   __TEXT.__swift5_fieldmd: 0x128
   __TEXT.__swift5_reflstr: 0x84
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_proto: 0x8
-  __TEXT.__gcc_except_tab: 0x413c
-  __TEXT.__oslogstring: 0xe433
-  __TEXT.__unwind_info: 0x35a8
+  __TEXT.__gcc_except_tab: 0x41b4
+  __TEXT.__oslogstring: 0xe586
+  __TEXT.__unwind_info: 0x3628
   __TEXT.__eh_frame: 0xe0
-  __TEXT.__objc_classname: 0x1bae
-  __TEXT.__objc_methname: 0x2004d
-  __TEXT.__objc_methtype: 0x4259
-  __TEXT.__objc_stubs: 0x10180
-  __DATA_CONST.__got: 0xbc8
-  __DATA_CONST.__const: 0xf00
-  __DATA_CONST.__objc_classlist: 0x6d8
+  __TEXT.__objc_classname: 0x1c1c
+  __TEXT.__objc_methname: 0x201c8
+  __TEXT.__objc_methtype: 0x4310
+  __TEXT.__objc_stubs: 0x10300
+  __DATA_CONST.__got: 0xbd8
+  __DATA_CONST.__const: 0xf10
+  __DATA_CONST.__objc_classlist: 0x6f0
   __DATA_CONST.__objc_catlist: 0x58
-  __DATA_CONST.__objc_protolist: 0x190
+  __DATA_CONST.__objc_protolist: 0x198
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x68b8
+  __DATA_CONST.__objc_selrefs: 0x6930
   __DATA_CONST.__objc_protorefs: 0x28
-  __DATA_CONST.__objc_superrefs: 0x4f8
+  __DATA_CONST.__objc_superrefs: 0x508
   __DATA_CONST.__objc_arraydata: 0x1b0
-  __AUTH_CONST.__auth_got: 0xe90
+  __AUTH_CONST.__auth_got: 0xe98
   __AUTH_CONST.__auth_ptr: 0x60
-  __AUTH_CONST.__const: 0x3580
-  __AUTH_CONST.__cfstring: 0x8a40
-  __AUTH_CONST.__objc_const: 0x12f28
+  __AUTH_CONST.__const: 0x3610
+  __AUTH_CONST.__cfstring: 0x8c00
+  __AUTH_CONST.__objc_const: 0x13300
   __AUTH_CONST.__objc_dictobj: 0x1e0
   __AUTH_CONST.__objc_intobj: 0x360
   __AUTH_CONST.__objc_arrayobj: 0xa8
   __AUTH_CONST.__objc_floatobj: 0x1a0
-  __AUTH.__objc_data: 0x17f8
-  __DATA.__objc_ivar: 0xc9c
-  __DATA.__data: 0x12f0
-  __DATA.__bss: 0x898
+  __AUTH.__objc_data: 0x18e8
+  __DATA.__objc_ivar: 0xcb0
+  __DATA.__data: 0x1360
+  __DATA.__bss: 0x8e0
   __DATA_DIRTY.__objc_data: 0x2d30
-  __DATA_DIRTY.__data: 0x300
+  __DATA_DIRTY.__data: 0x2f8
   __DATA_DIRTY.__bss: 0x418
   __DATA_DIRTY.__common: 0x68
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio

   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreAudio.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftCoreLocation.dylib
   - /usr/lib/swift/libswiftCoreMIDI.dylib
   - /usr/lib/swift/libswiftCoreMedia.dylib

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 13FF7849-3F23-3864-A248-1B56CE942A0B
-  Functions: 4780
-  Symbols:   11402
+  UUID: 1970010E-F208-3452-801A-AAAA81E81EB2
+  Functions: 4823
+  Symbols:   11508
   CStrings:  0
 
Symbols:
+ +[CSAsset supportsSecureCoding]
+ +[CSRemoteAssetManagerDarwinExclave sharedManager]
+ +[CSRemoteAssetManagerFactory remoteAssetManager]
+ +[CSUtils needRetrainingForExclaveOnly]
+ -[CSAsset encodeWithCoder:]
+ -[CSAsset initWithCoder:]
+ -[CSAudioProvider audioRecorderSensorInvalidated:]
+ -[CSFPreferences useExclaveFastStart]
+ -[CSRemoteAssetCache .cxx_destruct]
+ -[CSRemoteAssetCache asset]
+ -[CSRemoteAssetCache initWithAsset:languageCode:]
+ -[CSRemoteAssetCache languageCode]
+ -[CSRemoteAssetManagerDarwinExclave .cxx_destruct]
+ -[CSRemoteAssetManagerDarwinExclave _languageCode]
+ -[CSRemoteAssetManagerDarwinExclave addObserver:forAssetType:]
+ -[CSRemoteAssetManagerDarwinExclave assetConfigVersionForAssetType:]
+ -[CSRemoteAssetManagerDarwinExclave assetForCurrentLanguageOfType:]
+ -[CSRemoteAssetManagerDarwinExclave assetHashForAssetType:]
+ -[CSRemoteAssetManagerDarwinExclave exclaveAssetsController]
+ -[CSRemoteAssetManagerDarwinExclave initWithExclaveAssetsController:]
+ -[CSRemoteAssetManagerDarwinExclave init]
+ -[CSRemoteAssetManagerDarwinExclave languageCode]
+ -[CSRemoteAssetManagerDarwinExclave removeObserver:forAssetType:]
+ -[CSRemoteAssetManagerDarwinExclave resourcePathForAssetType:]
+ -[CSRemoteAssetManagerDarwinExclave setExclaveAssetsController:]
+ -[CSRemoteAssetManagerDarwinExclave setLanguageCode:resourcePath:configVersion:assetHash:assetType:]
+ AudioConverterFillComplexBuffer_BlockInvoke.7159
+ CoreSpeechUtilsLibraryCore.frameworkLibrary
+ GCC_except_table1000
+ GCC_except_table1068
+ GCC_except_table1075
+ GCC_except_table1359
+ GCC_except_table1388
+ GCC_except_table1461
+ GCC_except_table1465
+ GCC_except_table1466
+ GCC_except_table1467
+ GCC_except_table1468
+ GCC_except_table1469
+ GCC_except_table1470
+ GCC_except_table1471
+ GCC_except_table1472
+ GCC_except_table1478
+ GCC_except_table1481
+ GCC_except_table1483
+ GCC_except_table1484
+ GCC_except_table1486
+ GCC_except_table1487
+ GCC_except_table1488
+ GCC_except_table1490
+ GCC_except_table1493
+ GCC_except_table1660
+ GCC_except_table1881
+ GCC_except_table1882
+ GCC_except_table1883
+ GCC_except_table1884
+ GCC_except_table1888
+ GCC_except_table1891
+ GCC_except_table1892
+ GCC_except_table1895
+ GCC_except_table1901
+ GCC_except_table1907
+ GCC_except_table1909
+ GCC_except_table1910
+ GCC_except_table1976
+ GCC_except_table1981
+ GCC_except_table2033
+ GCC_except_table2082
+ GCC_except_table2083
+ GCC_except_table2085
+ GCC_except_table2086
+ GCC_except_table2093
+ GCC_except_table2094
+ GCC_except_table2103
+ GCC_except_table2116
+ GCC_except_table2159
+ GCC_except_table2232
+ GCC_except_table2330
+ GCC_except_table2367
+ GCC_except_table2509
+ GCC_except_table2513
+ GCC_except_table2583
+ GCC_except_table2594
+ GCC_except_table2596
+ GCC_except_table2601
+ GCC_except_table2603
+ GCC_except_table2618
+ GCC_except_table2625
+ GCC_except_table2627
+ GCC_except_table2645
+ GCC_except_table2666
+ GCC_except_table2706
+ GCC_except_table2768
+ GCC_except_table2770
+ GCC_except_table2771
+ GCC_except_table2915
+ GCC_except_table3051
+ GCC_except_table3069
+ GCC_except_table3078
+ GCC_except_table3081
+ GCC_except_table3083
+ GCC_except_table3084
+ GCC_except_table3107
+ GCC_except_table3149
+ GCC_except_table3242
+ GCC_except_table3267
+ GCC_except_table3299
+ GCC_except_table3300
+ GCC_except_table3301
+ GCC_except_table3302
+ GCC_except_table3325
+ GCC_except_table3338
+ GCC_except_table3498
+ GCC_except_table3558
+ GCC_except_table3572
+ GCC_except_table3614
+ GCC_except_table3615
+ GCC_except_table3648
+ GCC_except_table3651
+ GCC_except_table3654
+ GCC_except_table3655
+ GCC_except_table3656
+ GCC_except_table3676
+ GCC_except_table3679
+ GCC_except_table3681
+ GCC_except_table3682
+ GCC_except_table3683
+ GCC_except_table3685
+ GCC_except_table3697
+ GCC_except_table3723
+ GCC_except_table3747
+ GCC_except_table3749
+ GCC_except_table3750
+ GCC_except_table3751
+ GCC_except_table3752
+ GCC_except_table3834
+ GCC_except_table3846
+ GCC_except_table3848
+ GCC_except_table3851
+ GCC_except_table3854
+ GCC_except_table3858
+ GCC_except_table3865
+ GCC_except_table3871
+ GCC_except_table3874
+ GCC_except_table3880
+ GCC_except_table3881
+ GCC_except_table3883
+ GCC_except_table3885
+ GCC_except_table3886
+ GCC_except_table3891
+ GCC_except_table3892
+ GCC_except_table3897
+ GCC_except_table3898
+ GCC_except_table3901
+ GCC_except_table3903
+ GCC_except_table3904
+ GCC_except_table3907
+ GCC_except_table3908
+ GCC_except_table3909
+ GCC_except_table3911
+ GCC_except_table3912
+ GCC_except_table3914
+ GCC_except_table3915
+ GCC_except_table3916
+ GCC_except_table3917
+ GCC_except_table3943
+ GCC_except_table3991
+ GCC_except_table3997
+ GCC_except_table4052
+ GCC_except_table4053
+ GCC_except_table4060
+ GCC_except_table4062
+ GCC_except_table4063
+ GCC_except_table4065
+ GCC_except_table4066
+ GCC_except_table4088
+ GCC_except_table4090
+ GCC_except_table4094
+ GCC_except_table4096
+ GCC_except_table4098
+ GCC_except_table4110
+ GCC_except_table4119
+ GCC_except_table4122
+ GCC_except_table4125
+ GCC_except_table4127
+ GCC_except_table4131
+ GCC_except_table4132
+ GCC_except_table4133
+ GCC_except_table4134
+ GCC_except_table4136
+ GCC_except_table4138
+ GCC_except_table4141
+ GCC_except_table4145
+ GCC_except_table4146
+ GCC_except_table4153
+ GCC_except_table4166
+ GCC_except_table4167
+ GCC_except_table4169
+ GCC_except_table4170
+ GCC_except_table4172
+ GCC_except_table4175
+ GCC_except_table4176
+ GCC_except_table4183
+ GCC_except_table4185
+ GCC_except_table4189
+ GCC_except_table4190
+ GCC_except_table4220
+ GCC_except_table4224
+ GCC_except_table4324
+ GCC_except_table4377
+ GCC_except_table4435
+ GCC_except_table4510
+ GCC_except_table4522
+ GCC_except_table4527
+ GCC_except_table4568
+ GCC_except_table4634
+ GCC_except_table554
+ GCC_except_table557
+ GCC_except_table592
+ GCC_except_table707
+ GCC_except_table710
+ GCC_except_table711
+ GCC_except_table713
+ GCC_except_table717
+ GCC_except_table869
+ GCC_except_table878
+ GCC_except_table941
+ GCC_except_table948
+ GCC_except_table963
+ GCC_except_table964
+ GCC_except_table965
+ GCC_except_table969
+ GCC_except_table970
+ GCC_except_table971
+ GCC_except_table972
+ GCC_except_table973
+ GCC_except_table975
+ GCC_except_table976
+ GCC_except_table977
+ GCC_except_table980
+ GCC_except_table981
+ GCC_except_table982
+ GCC_except_table984
+ GCC_except_table985
+ GCC_except_table986
+ OBJC_IVAR_$_CSRemoteAssetCache._asset
+ OBJC_IVAR_$_CSRemoteAssetCache._languageCode
+ OBJC_IVAR_$_CSRemoteAssetManagerDarwinExclave._assetCache
+ OBJC_IVAR_$_CSRemoteAssetManagerDarwinExclave._exclaveAssetsController
+ OBJC_IVAR_$_CSRemoteAssetManagerDarwinExclave._observers
+ OBJC_IVAR_$_CSRemoteAssetManagerDarwinExclave._queue
+ _CoreSpeechUtilsLibraryCore
+ _OBJC_CLASS_$_CSRemoteAssetCache
+ _OBJC_CLASS_$_CSRemoteAssetManagerDarwinExclave
+ _OBJC_CLASS_$_CSRemoteAssetManagerFactory
+ _OBJC_METACLASS_$_CSRemoteAssetCache
+ _OBJC_METACLASS_$_CSRemoteAssetManagerDarwinExclave
+ _OBJC_METACLASS_$_CSRemoteAssetManagerFactory
+ __67-[CSRemoteAssetManagerDarwinExclave assetForCurrentLanguageOfType:]_block_invoke.23
+ __87-[CSRemoteAssetManager setLanguageCode:resourcePath:configVersion:assetHash:assetType:]_block_invoke.29
+ __Block_byref_object_copy_.12295
+ __Block_byref_object_copy_.12702
+ __Block_byref_object_copy_.13015
+ __Block_byref_object_copy_.13268
+ __Block_byref_object_copy_.13763
+ __Block_byref_object_copy_.14306
+ __Block_byref_object_copy_.14435
+ __Block_byref_object_copy_.1514
+ __Block_byref_object_copy_.15254
+ __Block_byref_object_copy_.2377
+ __Block_byref_object_copy_.2788
+ __Block_byref_object_copy_.3539
+ __Block_byref_object_copy_.4778
+ __Block_byref_object_copy_.4974
+ __Block_byref_object_copy_.5744
+ __Block_byref_object_copy_.6143
+ __Block_byref_object_copy_.7610
+ __Block_byref_object_copy_.7852
+ __Block_byref_object_copy_.8276
+ __Block_byref_object_copy_.9064
+ __Block_byref_object_dispose_.12296
+ __Block_byref_object_dispose_.12703
+ __Block_byref_object_dispose_.13016
+ __Block_byref_object_dispose_.13269
+ __Block_byref_object_dispose_.13764
+ __Block_byref_object_dispose_.14307
+ __Block_byref_object_dispose_.14436
+ __Block_byref_object_dispose_.1515
+ __Block_byref_object_dispose_.15255
+ __Block_byref_object_dispose_.2378
+ __Block_byref_object_dispose_.2789
+ __Block_byref_object_dispose_.3540
+ __Block_byref_object_dispose_.4779
+ __Block_byref_object_dispose_.4975
+ __Block_byref_object_dispose_.5745
+ __Block_byref_object_dispose_.6144
+ __Block_byref_object_dispose_.7611
+ __Block_byref_object_dispose_.7853
+ __Block_byref_object_dispose_.8277
+ __Block_byref_object_dispose_.9065
+ __OBJC_$_CLASS_METHODS_CSRemoteAssetManagerDarwinExclave
+ __OBJC_$_CLASS_METHODS_CSRemoteAssetManagerFactory
+ __OBJC_$_CLASS_PROP_LIST_CSAsset
+ __OBJC_$_INSTANCE_METHODS_CSRemoteAssetCache
+ __OBJC_$_INSTANCE_METHODS_CSRemoteAssetManagerDarwinExclave
+ __OBJC_$_INSTANCE_VARIABLES_CSRemoteAssetCache
+ __OBJC_$_INSTANCE_VARIABLES_CSRemoteAssetManagerDarwinExclave
+ __OBJC_$_PROP_LIST_CSRemoteAssetCache
+ __OBJC_$_PROP_LIST_CSRemoteAssetManagerDarwinExclave
+ __OBJC_$_PROTOCOL_CLASS_METHODS_CSRemoteAssetManagerProtocol
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CSRemoteAssetManagerProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CSRemoteAssetManagerProtocol
+ __OBJC_$_PROTOCOL_REFS_CSRemoteAssetManagerProtocol
+ __OBJC_CLASS_PROTOCOLS_$_CSAsset
+ __OBJC_CLASS_PROTOCOLS_$_CSRemoteAssetManager
+ __OBJC_CLASS_PROTOCOLS_$_CSRemoteAssetManagerDarwinExclave
+ __OBJC_CLASS_RO_$_CSRemoteAssetCache
+ __OBJC_CLASS_RO_$_CSRemoteAssetManagerDarwinExclave
+ __OBJC_CLASS_RO_$_CSRemoteAssetManagerFactory
+ __OBJC_LABEL_PROTOCOL_$_CSRemoteAssetManagerProtocol
+ __OBJC_METACLASS_RO_$_CSRemoteAssetCache
+ __OBJC_METACLASS_RO_$_CSRemoteAssetManagerDarwinExclave
+ __OBJC_METACLASS_RO_$_CSRemoteAssetManagerFactory
+ __OBJC_PROTOCOL_$_CSRemoteAssetManagerProtocol
+ ___100-[CSRemoteAssetManagerDarwinExclave setLanguageCode:resourcePath:configVersion:assetHash:assetType:]_block_invoke
+ ___28+[CSUtils isExclaveHardware]_block_invoke
+ ___37-[CSFPreferences useExclaveFastStart]_block_invoke
+ ___49-[CSRemoteAssetManagerDarwinExclave languageCode]_block_invoke
+ ___50+[CSRemoteAssetManagerDarwinExclave sharedManager]_block_invoke
+ ___50-[CSAudioProvider audioRecorderSensorInvalidated:]_block_invoke
+ ___59-[CSRemoteAssetManagerDarwinExclave assetHashForAssetType:]_block_invoke
+ ___62-[CSRemoteAssetManagerDarwinExclave addObserver:forAssetType:]_block_invoke
+ ___62-[CSRemoteAssetManagerDarwinExclave resourcePathForAssetType:]_block_invoke
+ ___65-[CSRemoteAssetManagerDarwinExclave removeObserver:forAssetType:]_block_invoke
+ ___67-[CSRemoteAssetManagerDarwinExclave assetForCurrentLanguageOfType:]_block_invoke
+ ___68-[CSRemoteAssetManagerDarwinExclave assetConfigVersionForAssetType:]_block_invoke
+ ___CoreSpeechUtilsLibraryCore_block_invoke
+ ___block_descriptor_64_e8_32s40r48w_e8_v16?0Q8l
+ ___block_descriptor_72_e8_32s40s48r56w_e5_v8?0l
+ ___copy_helper_block_e8_32s40r48w
+ ___copy_helper_block_e8_32s40s48r56w
+ ___destroy_helper_block_e8_32s40r48w
+ ___destroy_helper_block_e8_32s40s48r56w
+ ___getSecureAssetTypeUtilsClass_block_invoke
+ ___getSecureAssetsPreinstalledBundleClass_block_invoke
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.10049
+ __block_literal_global.10925
+ __block_literal_global.11136
+ __block_literal_global.11289
+ __block_literal_global.11419
+ __block_literal_global.11456
+ __block_literal_global.12341
+ __block_literal_global.12827
+ __block_literal_global.13119
+ __block_literal_global.13362
+ __block_literal_global.134
+ __block_literal_global.13668
+ __block_literal_global.139
+ __block_literal_global.14051
+ __block_literal_global.14182
+ __block_literal_global.14330
+ __block_literal_global.144
+ __block_literal_global.1461
+ __block_literal_global.14633
+ __block_literal_global.14721
+ __block_literal_global.15041
+ __block_literal_global.15280
+ __block_literal_global.1533
+ __block_literal_global.157
+ __block_literal_global.1656
+ __block_literal_global.168
+ __block_literal_global.1687
+ __block_literal_global.1716
+ __block_literal_global.173
+ __block_literal_global.1762
+ __block_literal_global.1830
+ __block_literal_global.20.12813
+ __block_literal_global.237
+ __block_literal_global.2395
+ __block_literal_global.248
+ __block_literal_global.2482
+ __block_literal_global.253
+ __block_literal_global.2538
+ __block_literal_global.258
+ __block_literal_global.260
+ __block_literal_global.268
+ __block_literal_global.270
+ __block_literal_global.2730
+ __block_literal_global.2806
+ __block_literal_global.2919
+ __block_literal_global.2963
+ __block_literal_global.30
+ __block_literal_global.3000
+ __block_literal_global.308
+ __block_literal_global.313
+ __block_literal_global.318
+ __block_literal_global.323
+ __block_literal_global.3294
+ __block_literal_global.340
+ __block_literal_global.345
+ __block_literal_global.3451
+ __block_literal_global.350
+ __block_literal_global.355
+ __block_literal_global.3561
+ __block_literal_global.36
+ __block_literal_global.360
+ __block_literal_global.365
+ __block_literal_global.3845
+ __block_literal_global.389
+ __block_literal_global.3926
+ __block_literal_global.394
+ __block_literal_global.399
+ __block_literal_global.401
+ __block_literal_global.409
+ __block_literal_global.414
+ __block_literal_global.4152
+ __block_literal_global.416
+ __block_literal_global.424
+ __block_literal_global.427
+ __block_literal_global.429
+ __block_literal_global.437
+ __block_literal_global.44
+ __block_literal_global.442
+ __block_literal_global.450
+ __block_literal_global.455
+ __block_literal_global.460
+ __block_literal_global.465
+ __block_literal_global.470
+ __block_literal_global.4807
+ __block_literal_global.481
+ __block_literal_global.486
+ __block_literal_global.49
+ __block_literal_global.491
+ __block_literal_global.4942
+ __block_literal_global.4993
+ __block_literal_global.506
+ __block_literal_global.511
+ __block_literal_global.522
+ __block_literal_global.527
+ __block_literal_global.538
+ __block_literal_global.54
+ __block_literal_global.546
+ __block_literal_global.551
+ __block_literal_global.5511
+ __block_literal_global.5594
+ __block_literal_global.6352
+ __block_literal_global.6498
+ __block_literal_global.6565
+ __block_literal_global.6620
+ __block_literal_global.67.7354
+ __block_literal_global.6740
+ __block_literal_global.6758
+ __block_literal_global.6920
+ __block_literal_global.6985
+ __block_literal_global.7088
+ __block_literal_global.7124
+ __block_literal_global.7411
+ __block_literal_global.8063
+ __block_literal_global.8104
+ __block_literal_global.8160
+ __block_literal_global.8477
+ __block_literal_global.8590
+ __block_literal_global.8616
+ __block_literal_global.8767
+ __block_literal_global.8838
+ __block_literal_global.9097
+ __block_literal_global.9403
+ __block_literal_global.9529
+ __block_literal_global.9641
+ __block_literal_global.9953
+ _audit_stringCoreSpeechUtils
+ _objc_msgSend$_languageCode
+ _objc_msgSend$asset
+ _objc_msgSend$assetVersion:
+ _objc_msgSend$decodeIntegerForKey:
+ _objc_msgSend$decodeObjectOfClasses:forKey:
+ _objc_msgSend$encodeInteger:forKey:
+ _objc_msgSend$getVoiceTriggerAssetBundle
+ _objc_msgSend$init:
+ _objc_msgSend$initWithAsset:languageCode:
+ _objc_msgSend$initWithExclaveAssetsController:
+ _objc_msgSend$resourcePathURL:
+ _objc_msgSend$useExclaveFastStart
+ _os_parse_boot_arg_int
+ fetchSecureAudioStreamWithRecordDeviceIndicator:from:numSamples:hostTime:error:.heartbeat
+ getSecureAssetTypeUtilsClass.softClass
+ getSecureAssetsPreinstalledBundleClass.softClass
+ isExclaveHardware.isExclaveHardware
+ isExclaveHardware.onceToken
+ sharedHandler.onceToken.12340
+ sharedHandler.sharedHandler.12342
+ sharedInstance._sharedInstance.10050
+ sharedInstance._sharedInstance.10926
+ sharedInstance._sharedInstance.11457
+ sharedInstance._sharedInstance.14183
+ sharedInstance._sharedInstance.14634
+ sharedInstance._sharedInstance.14722
+ sharedInstance._sharedInstance.4153
+ sharedInstance._sharedInstance.4943
+ sharedInstance._sharedInstance.5512
+ sharedInstance._sharedInstance.6353
+ sharedInstance._sharedInstance.7089
+ sharedInstance._sharedInstance.7412
+ sharedInstance.onceToken.10048
+ sharedInstance.onceToken.10924
+ sharedInstance.onceToken.11135
+ sharedInstance.onceToken.11455
+ sharedInstance.onceToken.13118
+ sharedInstance.onceToken.14181
+ sharedInstance.onceToken.1460
+ sharedInstance.onceToken.14632
+ sharedInstance.onceToken.14720
+ sharedInstance.onceToken.15040
+ sharedInstance.onceToken.15279
+ sharedInstance.onceToken.1686
+ sharedInstance.onceToken.1761
+ sharedInstance.onceToken.1829
+ sharedInstance.onceToken.2481
+ sharedInstance.onceToken.2537
+ sharedInstance.onceToken.2805
+ sharedInstance.onceToken.3560
+ sharedInstance.onceToken.3925
+ sharedInstance.onceToken.4151
+ sharedInstance.onceToken.4806
+ sharedInstance.onceToken.4941
+ sharedInstance.onceToken.4992
+ sharedInstance.onceToken.5510
+ sharedInstance.onceToken.6351
+ sharedInstance.onceToken.6497
+ sharedInstance.onceToken.6739
+ sharedInstance.onceToken.7087
+ sharedInstance.onceToken.7410
+ sharedInstance.onceToken.8103
+ sharedInstance.onceToken.8159
+ sharedInstance.onceToken.8476
+ sharedInstance.onceToken.8615
+ sharedInstance.onceToken.8837
+ sharedInstance.onceToken.9402
+ sharedInstance.onceToken.9528
+ sharedInstance.onceToken.9640
+ sharedInstance.sharedInstance.11137
+ sharedInstance.sharedInstance.13120
+ sharedInstance.sharedInstance.1462
+ sharedInstance.sharedInstance.15042
+ sharedInstance.sharedInstance.15281
+ sharedInstance.sharedInstance.2483
+ sharedInstance.sharedInstance.2539
+ sharedInstance.sharedInstance.2807
+ sharedInstance.sharedInstance.3562
+ sharedInstance.sharedInstance.3927
+ sharedInstance.sharedInstance.4994
+ sharedInstance.sharedInstance.6499
+ sharedInstance.sharedInstance.8105
+ sharedInstance.sharedInstance.8478
+ sharedInstance.sharedInstance.8617
+ sharedInstance.sharedInstance.8839
+ sharedInstance.sharedInstance.9530
+ sharedInstance.sharedInstance.9642
+ sharedInstance.sharedManager.6741
+ sharedInstance.sharedManager.8161
+ sharedLogger.onceToken.13667
+ sharedLogger.onceToken.2918
+ sharedLogger.onceToken.6564
+ sharedLogger.onceToken.6757
+ sharedLogger.shared.13669
+ sharedManager.onceToken.14329
+ sharedManager.onceToken.3450
+ sharedManager.sharedManager.14331
+ sharedMonitor.onceToken.5593
+ sharedMonitor.sharedMonitor.5595
+ sharedPreferences.onceToken.8589
+ useExclaveFastStart.onceToken
+ useExclaveFastStart.usingMicSensorFastStart
- -[CSRemoteAssetManager exclaveAssetsController]
- -[CSRemoteAssetManager setExclaveAssetsController:]
- AudioConverterFillComplexBuffer_BlockInvoke.6980
- GCC_except_table1026
- GCC_except_table1033
- GCC_except_table1315
- GCC_except_table1344
- GCC_except_table1417
- GCC_except_table1421
- GCC_except_table1422
- GCC_except_table1423
- GCC_except_table1424
- GCC_except_table1425
- GCC_except_table1426
- GCC_except_table1427
- GCC_except_table1428
- GCC_except_table1434
- GCC_except_table1437
- GCC_except_table1439
- GCC_except_table1440
- GCC_except_table1442
- GCC_except_table1443
- GCC_except_table1444
- GCC_except_table1446
- GCC_except_table1449
- GCC_except_table1616
- GCC_except_table1837
- GCC_except_table1838
- GCC_except_table1839
- GCC_except_table1840
- GCC_except_table1844
- GCC_except_table1847
- GCC_except_table1848
- GCC_except_table1851
- GCC_except_table1857
- GCC_except_table1863
- GCC_except_table1865
- GCC_except_table1866
- GCC_except_table1932
- GCC_except_table1937
- GCC_except_table1989
- GCC_except_table2038
- GCC_except_table2039
- GCC_except_table2041
- GCC_except_table2042
- GCC_except_table2049
- GCC_except_table2050
- GCC_except_table2059
- GCC_except_table2072
- GCC_except_table2115
- GCC_except_table2188
- GCC_except_table2286
- GCC_except_table2323
- GCC_except_table2465
- GCC_except_table2469
- GCC_except_table2537
- GCC_except_table2548
- GCC_except_table2550
- GCC_except_table2555
- GCC_except_table2557
- GCC_except_table2572
- GCC_except_table2579
- GCC_except_table2581
- GCC_except_table2599
- GCC_except_table2620
- GCC_except_table2660
- GCC_except_table2722
- GCC_except_table2724
- GCC_except_table2725
- GCC_except_table2867
- GCC_except_table3003
- GCC_except_table3011
- GCC_except_table3021
- GCC_except_table3030
- GCC_except_table3033
- GCC_except_table3035
- GCC_except_table3036
- GCC_except_table3101
- GCC_except_table3194
- GCC_except_table3219
- GCC_except_table3251
- GCC_except_table3252
- GCC_except_table3253
- GCC_except_table3254
- GCC_except_table3277
- GCC_except_table3290
- GCC_except_table3450
- GCC_except_table3510
- GCC_except_table3524
- GCC_except_table3566
- GCC_except_table3567
- GCC_except_table3600
- GCC_except_table3601
- GCC_except_table3603
- GCC_except_table3606
- GCC_except_table3607
- GCC_except_table3608
- GCC_except_table3628
- GCC_except_table3631
- GCC_except_table3633
- GCC_except_table3634
- GCC_except_table3635
- GCC_except_table3637
- GCC_except_table3675
- GCC_except_table3699
- GCC_except_table3701
- GCC_except_table3702
- GCC_except_table3703
- GCC_except_table3704
- GCC_except_table3786
- GCC_except_table3787
- GCC_except_table3798
- GCC_except_table3800
- GCC_except_table3801
- GCC_except_table3802
- GCC_except_table3803
- GCC_except_table3806
- GCC_except_table3807
- GCC_except_table3810
- GCC_except_table3811
- GCC_except_table3812
- GCC_except_table3813
- GCC_except_table3816
- GCC_except_table3817
- GCC_except_table3818
- GCC_except_table3819
- GCC_except_table3820
- GCC_except_table3823
- GCC_except_table3826
- GCC_except_table3832
- GCC_except_table3833
- GCC_except_table3837
- GCC_except_table3838
- GCC_except_table3843
- GCC_except_table3844
- GCC_except_table3853
- GCC_except_table3856
- GCC_except_table3863
- GCC_except_table3869
- GCC_except_table3894
- GCC_except_table3942
- GCC_except_table3948
- GCC_except_table4003
- GCC_except_table4004
- GCC_except_table4011
- GCC_except_table4012
- GCC_except_table4013
- GCC_except_table4014
- GCC_except_table4016
- GCC_except_table4017
- GCC_except_table4039
- GCC_except_table4040
- GCC_except_table4041
- GCC_except_table4043
- GCC_except_table4044
- GCC_except_table4045
- GCC_except_table4046
- GCC_except_table4047
- GCC_except_table4048
- GCC_except_table4049
- GCC_except_table4050
- GCC_except_table4073
- GCC_except_table4074
- GCC_except_table4075
- GCC_except_table4076
- GCC_except_table4077
- GCC_except_table4078
- GCC_except_table4079
- GCC_except_table4081
- GCC_except_table4082
- GCC_except_table4083
- GCC_except_table4084
- GCC_except_table4085
- GCC_except_table4086
- GCC_except_table4100
- GCC_except_table4107
- GCC_except_table4120
- GCC_except_table4128
- GCC_except_table4137
- GCC_except_table4144
- GCC_except_table4178
- GCC_except_table4278
- GCC_except_table4285
- GCC_except_table4380
- GCC_except_table4392
- GCC_except_table4467
- GCC_except_table4479
- GCC_except_table4484
- GCC_except_table4525
- GCC_except_table4591
- GCC_except_table550
- GCC_except_table665
- GCC_except_table668
- GCC_except_table669
- GCC_except_table671
- GCC_except_table675
- GCC_except_table827
- GCC_except_table836
- GCC_except_table898
- GCC_except_table899
- GCC_except_table906
- GCC_except_table921
- GCC_except_table922
- GCC_except_table923
- GCC_except_table927
- GCC_except_table928
- GCC_except_table929
- GCC_except_table930
- GCC_except_table931
- GCC_except_table933
- GCC_except_table934
- GCC_except_table935
- GCC_except_table938
- GCC_except_table939
- GCC_except_table942
- GCC_except_table943
- GCC_except_table944
- GCC_except_table958
- OBJC_IVAR_$_CSRemoteAssetManager._exclaveAssetsController
- __87-[CSRemoteAssetManager setLanguageCode:resourcePath:configVersion:assetHash:assetType:]_block_invoke.31
- __Block_byref_object_copy_.12122
- __Block_byref_object_copy_.12527
- __Block_byref_object_copy_.12838
- __Block_byref_object_copy_.13090
- __Block_byref_object_copy_.13585
- __Block_byref_object_copy_.14124
- __Block_byref_object_copy_.14208
- __Block_byref_object_copy_.15026
- __Block_byref_object_copy_.2243
- __Block_byref_object_copy_.2639
- __Block_byref_object_copy_.3376
- __Block_byref_object_copy_.4605
- __Block_byref_object_copy_.4801
- __Block_byref_object_copy_.5555
- __Block_byref_object_copy_.5966
- __Block_byref_object_copy_.7436
- __Block_byref_object_copy_.7688
- __Block_byref_object_copy_.8118
- __Block_byref_object_copy_.8905
- __Block_byref_object_dispose_.12123
- __Block_byref_object_dispose_.12528
- __Block_byref_object_dispose_.12839
- __Block_byref_object_dispose_.13091
- __Block_byref_object_dispose_.13586
- __Block_byref_object_dispose_.14125
- __Block_byref_object_dispose_.14209
- __Block_byref_object_dispose_.15027
- __Block_byref_object_dispose_.2244
- __Block_byref_object_dispose_.2640
- __Block_byref_object_dispose_.3377
- __Block_byref_object_dispose_.4606
- __Block_byref_object_dispose_.4802
- __Block_byref_object_dispose_.5556
- __Block_byref_object_dispose_.5967
- __Block_byref_object_dispose_.7437
- __Block_byref_object_dispose_.7689
- __Block_byref_object_dispose_.8119
- __Block_byref_object_dispose_.8906
- ___53-[CSLaunchAgentXPCClient fetchAOPVoiceTriggerResult:]_block_invoke_2
- ___58-[CSRemoteAssetManager _loadPreinstalledAssetMetaIfNeeded]_block_invoke
- ___63-[CSLaunchAgentXPCClient processBargeInVoiceTriggerWithResult:]_block_invoke_2
- ___80-[CSLaunchAgentXPCClient sendAssetsControlMessage:errorCodeIfFailed:completion:]_block_invoke_2
- ___block_descriptor_40_e8_32bs_e33_v16?0"NSObject<OS_xpc_object>"8l
- ___swift_instantiateConcreteTypeFromMangledName
- __block_literal_global.10762
- __block_literal_global.10973
- __block_literal_global.11126
- __block_literal_global.11256
- __block_literal_global.11293
- __block_literal_global.12168
- __block_literal_global.12652
- __block_literal_global.12941
- __block_literal_global.131
- __block_literal_global.13184
- __block_literal_global.13490
- __block_literal_global.136
- __block_literal_global.13872
- __block_literal_global.14003
- __block_literal_global.141
- __block_literal_global.14150
- __block_literal_global.1436
- __block_literal_global.14406
- __block_literal_global.14494
- __block_literal_global.14813
- __block_literal_global.15052
- __block_literal_global.1525
- __block_literal_global.154.7800
- __block_literal_global.1556
- __block_literal_global.1585
- __block_literal_global.1631
- __block_literal_global.165
- __block_literal_global.1699
- __block_literal_global.170
- __block_literal_global.20.12638
- __block_literal_global.2261
- __block_literal_global.234
- __block_literal_global.2348
- __block_literal_global.2404
- __block_literal_global.245
- __block_literal_global.250
- __block_literal_global.255
- __block_literal_global.257
- __block_literal_global.2581
- __block_literal_global.265
- __block_literal_global.2657
- __block_literal_global.27
- __block_literal_global.2767
- __block_literal_global.2811
- __block_literal_global.2848
- __block_literal_global.305
- __block_literal_global.310
- __block_literal_global.3132
- __block_literal_global.315
- __block_literal_global.320
- __block_literal_global.3288
- __block_literal_global.33.7887
- __block_literal_global.337
- __block_literal_global.3398
- __block_literal_global.342
- __block_literal_global.347
- __block_literal_global.352
- __block_literal_global.357
- __block_literal_global.362
- __block_literal_global.3692
- __block_literal_global.3773
- __block_literal_global.386
- __block_literal_global.391
- __block_literal_global.396
- __block_literal_global.398
- __block_literal_global.3999
- __block_literal_global.405
- __block_literal_global.406
- __block_literal_global.41
- __block_literal_global.411
- __block_literal_global.413
- __block_literal_global.421
- __block_literal_global.426
- __block_literal_global.434
- __block_literal_global.439
- __block_literal_global.447
- __block_literal_global.452
- __block_literal_global.457
- __block_literal_global.46
- __block_literal_global.462
- __block_literal_global.4634
- __block_literal_global.467
- __block_literal_global.4769
- __block_literal_global.478
- __block_literal_global.4820
- __block_literal_global.483
- __block_literal_global.488
- __block_literal_global.503
- __block_literal_global.508
- __block_literal_global.51
- __block_literal_global.519
- __block_literal_global.524
- __block_literal_global.5322
- __block_literal_global.535
- __block_literal_global.5405
- __block_literal_global.543
- __block_literal_global.6173
- __block_literal_global.6319
- __block_literal_global.6386
- __block_literal_global.6441
- __block_literal_global.6561
- __block_literal_global.6579
- __block_literal_global.67.7172
- __block_literal_global.6741
- __block_literal_global.6806
- __block_literal_global.6909
- __block_literal_global.6945
- __block_literal_global.7229
- __block_literal_global.7905
- __block_literal_global.7946
- __block_literal_global.8002
- __block_literal_global.8319
- __block_literal_global.8431
- __block_literal_global.8457
- __block_literal_global.8608
- __block_literal_global.8679
- __block_literal_global.8938
- __block_literal_global.9246
- __block_literal_global.9372
- __block_literal_global.9484
- __block_literal_global.9799
- __block_literal_global.9895
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_CoreSpeechFoundation
- sharedHandler.onceToken.12167
- sharedHandler.sharedHandler.12169
- sharedInstance._sharedInstance.10763
- sharedInstance._sharedInstance.11294
- sharedInstance._sharedInstance.14004
- sharedInstance._sharedInstance.14407
- sharedInstance._sharedInstance.14495
- sharedInstance._sharedInstance.4000
- sharedInstance._sharedInstance.4770
- sharedInstance._sharedInstance.5323
- sharedInstance._sharedInstance.6174
- sharedInstance._sharedInstance.6910
- sharedInstance._sharedInstance.7230
- sharedInstance._sharedInstance.9896
- sharedInstance.onceToken.10761
- sharedInstance.onceToken.10972
- sharedInstance.onceToken.11292
- sharedInstance.onceToken.12940
- sharedInstance.onceToken.14002
- sharedInstance.onceToken.1435
- sharedInstance.onceToken.14405
- sharedInstance.onceToken.14493
- sharedInstance.onceToken.14812
- sharedInstance.onceToken.15051
- sharedInstance.onceToken.1555
- sharedInstance.onceToken.1630
- sharedInstance.onceToken.1698
- sharedInstance.onceToken.2347
- sharedInstance.onceToken.2403
- sharedInstance.onceToken.2656
- sharedInstance.onceToken.3397
- sharedInstance.onceToken.3772
- sharedInstance.onceToken.3998
- sharedInstance.onceToken.4633
- sharedInstance.onceToken.4768
- sharedInstance.onceToken.4819
- sharedInstance.onceToken.5321
- sharedInstance.onceToken.6172
- sharedInstance.onceToken.6318
- sharedInstance.onceToken.6560
- sharedInstance.onceToken.6908
- sharedInstance.onceToken.7228
- sharedInstance.onceToken.7945
- sharedInstance.onceToken.8001
- sharedInstance.onceToken.8318
- sharedInstance.onceToken.8456
- sharedInstance.onceToken.8678
- sharedInstance.onceToken.9245
- sharedInstance.onceToken.9371
- sharedInstance.onceToken.9483
- sharedInstance.onceToken.9894
- sharedInstance.sharedInstance.10974
- sharedInstance.sharedInstance.12942
- sharedInstance.sharedInstance.1437
- sharedInstance.sharedInstance.14814
- sharedInstance.sharedInstance.15053
- sharedInstance.sharedInstance.2349
- sharedInstance.sharedInstance.2405
- sharedInstance.sharedInstance.2658
- sharedInstance.sharedInstance.3399
- sharedInstance.sharedInstance.3774
- sharedInstance.sharedInstance.4821
- sharedInstance.sharedInstance.6320
- sharedInstance.sharedInstance.7947
- sharedInstance.sharedInstance.8320
- sharedInstance.sharedInstance.8458
- sharedInstance.sharedInstance.8680
- sharedInstance.sharedInstance.9373
- sharedInstance.sharedInstance.9485
- sharedInstance.sharedManager.6562
- sharedInstance.sharedManager.8003
- sharedLogger.onceToken.13489
- sharedLogger.onceToken.2766
- sharedLogger.onceToken.6385
- sharedLogger.onceToken.6578
- sharedLogger.shared.13491
- sharedManager.onceToken.14149
- sharedMonitor.onceToken.5404
- sharedMonitor.sharedMonitor.5406
- sharedPreferences.onceToken.8430

```

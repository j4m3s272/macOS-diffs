## SpeakerRecognition

> `/System/Library/PrivateFrameworks/SpeakerRecognition.framework/Versions/A/SpeakerRecognition`

```diff

-3500.122.2.14.1
-  __TEXT.__text: 0x92750
-  __TEXT.__auth_stubs: 0x1110
-  __TEXT.__objc_methlist: 0x6470
-  __TEXT.__const: 0x4d8
-  __TEXT.__cstring: 0xf75f
+3505.25.1.0.0
+  __TEXT.__text: 0x94a44
+  __TEXT.__auth_stubs: 0x1120
+  __TEXT.__objc_methlist: 0x6598
+  __TEXT.__const: 0x528
+  __TEXT.__cstring: 0xfb94
   __TEXT.__swift5_typeref: 0xea
   __TEXT.__constg_swiftt: 0x320
   __TEXT.__swift5_fieldmd: 0x128
   __TEXT.__swift5_reflstr: 0x18a
   __TEXT.__swift5_types: 0x10
   __TEXT.__gcc_except_tab: 0x27b4
-  __TEXT.__oslogstring: 0xc043
-  __TEXT.__unwind_info: 0x1868
-  __TEXT.__objc_classname: 0xdaa
-  __TEXT.__objc_methname: 0x111c3
-  __TEXT.__objc_methtype: 0x239b
-  __TEXT.__objc_stubs: 0x9e20
-  __DATA_CONST.__got: 0x9a8
-  __DATA_CONST.__const: 0x780
-  __DATA_CONST.__objc_classlist: 0x2d0
+  __TEXT.__oslogstring: 0xc29c
+  __TEXT.__unwind_info: 0x18a0
+  __TEXT.__objc_classname: 0xe32
+  __TEXT.__objc_methname: 0x112dd
+  __TEXT.__objc_methtype: 0x2436
+  __TEXT.__objc_stubs: 0x9f60
+  __DATA_CONST.__got: 0x9b8
+  __DATA_CONST.__const: 0x790
+  __DATA_CONST.__objc_classlist: 0x2e8
   __DATA_CONST.__objc_catlist: 0x30
-  __DATA_CONST.__objc_protolist: 0x130
+  __DATA_CONST.__objc_protolist: 0x138
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3980
-  __DATA_CONST.__objc_protorefs: 0x30
-  __DATA_CONST.__objc_superrefs: 0x200
-  __DATA_CONST.__objc_arraydata: 0x3a0
-  __AUTH_CONST.__auth_got: 0x8a0
+  __DATA_CONST.__objc_selrefs: 0x39b8
+  __DATA_CONST.__objc_protorefs: 0x38
+  __DATA_CONST.__objc_superrefs: 0x218
+  __DATA_CONST.__objc_arraydata: 0x3c0
+  __AUTH_CONST.__auth_got: 0x8a8
   __AUTH_CONST.__auth_ptr: 0x50
-  __AUTH_CONST.__const: 0x1c70
-  __AUTH_CONST.__cfstring: 0x5300
-  __AUTH_CONST.__objc_const: 0xa978
-  __AUTH_CONST.__objc_dictobj: 0x910
+  __AUTH_CONST.__const: 0x1cf0
+  __AUTH_CONST.__cfstring: 0x53a0
+  __AUTH_CONST.__objc_const: 0xad18
+  __AUTH_CONST.__objc_dictobj: 0x960
   __AUTH_CONST.__objc_intobj: 0x150
   __AUTH_CONST.__objc_floatobj: 0x20
   __AUTH_CONST.__objc_doubleobj: 0x20
-  __AUTH.__objc_data: 0x1978
+  __AUTH.__objc_data: 0x19f0
   __AUTH.__data: 0x78
-  __DATA.__objc_ivar: 0x804
-  __DATA.__data: 0xf40
-  __DATA.__bss: 0xe8
+  __DATA.__objc_ivar: 0x818
+  __DATA.__data: 0xfa0
+  __DATA.__bss: 0xf8
   __DATA.__common: 0x88
-  __DATA_DIRTY.__objc_data: 0x6b8
+  __DATA_DIRTY.__objc_data: 0x730
   __DATA_DIRTY.__bss: 0x48
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox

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
-  UUID: 0F0D6D12-8E32-3BE6-95AE-F510C668366B
-  Functions: 2414
-  Symbols:   5851
+  UUID: CC1A44F4-D565-323C-9BB3-51326195B4FF
+  Functions: 2446
+  Symbols:   5934
   CStrings:  0
 
Symbols:
+ +[SSRVoiceProfileManagerXPCClient createVoiceProfileManagerXPCConnection]
+ +[SSRVoiceProfileManagerXPCClient sharedClient]
+ -[SSREnrollmentUtterance approximateGenerationDate]
+ -[SSREnrollmentUtterance description]
+ -[SSREnrollmentUtterance parseMetadataFromDictionary:]
+ -[SSREnrollmentUtterance productType]
+ -[SSREnrollmentUtterance productVersion]
+ -[SSRVoiceProfileManager addUtterances:toProfile:withContext:doUtteranceDonation:withCompletion:]
+ -[SSRVoiceProfileManagerXPCClient .cxx_destruct]
+ -[SSRVoiceProfileManagerXPCClient importVoiceProfile:appDomain:withSharedUserId:withPersonaId:withLocale:withAsset:trainWithPayload:withCompletion:]
+ -[SSRVoiceProfileManagerXPCClient init]
+ -[SSRVoiceProfileManagerXPCClient markSATEnrollmentSuccessForVoiceProfile:completion:]
+ -[SSRVoiceProfileManagerXPCClient queue]
+ -[SSRVoiceProfileManagerXPCClient setQueue:]
+ -[SSRVoiceProfileManagerXPCListener .cxx_destruct]
+ -[SSRVoiceProfileManagerXPCListener init]
+ -[SSRVoiceProfileManagerXPCListener listen]
+ -[SSRVoiceProfileManagerXPCListener listener:shouldAcceptNewConnection:]
+ -[SSRVoiceProfileManagerXPCListener setXpcListener:]
+ -[SSRVoiceProfileManagerXPCListener xpcListener]
+ -[SSRVoiceProfileManagerXPCService importVoiceProfile:appDomain:withSharedUserId:withPersonaId:withLocale:withAsset:trainWithPayload:withCompletion:]
+ -[SSRVoiceProfileManagerXPCService init]
+ -[SSRVoiceProfileManagerXPCService markSATEnrollmentSuccessForVoiceProfile:completion:]
+ GCC_except_table1265
+ GCC_except_table1269
+ GCC_except_table1278
+ GCC_except_table1288
+ GCC_except_table1294
+ GCC_except_table1349
+ GCC_except_table1355
+ GCC_except_table1362
+ GCC_except_table1393
+ GCC_except_table1406
+ GCC_except_table1451
+ GCC_except_table1466
+ GCC_except_table1482
+ GCC_except_table1489
+ GCC_except_table1561
+ GCC_except_table1666
+ GCC_except_table1672
+ GCC_except_table1687
+ GCC_except_table1699
+ GCC_except_table1709
+ GCC_except_table1731
+ GCC_except_table1735
+ GCC_except_table1744
+ GCC_except_table1759
+ GCC_except_table1832
+ GCC_except_table1836
+ GCC_except_table1877
+ GCC_except_table1912
+ GCC_except_table1977
+ GCC_except_table1988
+ GCC_except_table1997
+ GCC_except_table2008
+ GCC_except_table2018
+ GCC_except_table2037
+ OBJC_IVAR_$_SSREnrollmentUtterance._approximateGenerationDate
+ OBJC_IVAR_$_SSREnrollmentUtterance._productType
+ OBJC_IVAR_$_SSREnrollmentUtterance._productVersion
+ OBJC_IVAR_$_SSRVoiceProfileManagerXPCClient._queue
+ OBJC_IVAR_$_SSRVoiceProfileManagerXPCListener._xpcListener
+ _CSLogInitIfNeeded
+ _OBJC_CLASS_$_CSRemoteAssetManagerFactory
+ _OBJC_CLASS_$_SSRVoiceProfileManagerXPCClient
+ _OBJC_CLASS_$_SSRVoiceProfileManagerXPCListener
+ _OBJC_CLASS_$_SSRVoiceProfileManagerXPCService
+ _OBJC_METACLASS_$_SSRVoiceProfileManagerXPCClient
+ _OBJC_METACLASS_$_SSRVoiceProfileManagerXPCListener
+ _OBJC_METACLASS_$_SSRVoiceProfileManagerXPCService
+ _SSRVoiceProfileManagerXPCEntitlement
+ _SSRVoiceProfileManagerXPCServiceName
+ _SSRVoiceRetrainingSecureAssetKey
+ __148-[SSRVoiceProfileManagerXPCClient importVoiceProfile:appDomain:withSharedUserId:withPersonaId:withLocale:withAsset:trainWithPayload:withCompletion:]_block_invoke.74
+ __148-[SSRVoiceProfileManagerXPCClient importVoiceProfile:appDomain:withSharedUserId:withPersonaId:withLocale:withAsset:trainWithPayload:withCompletion:]_block_invoke.75
+ __148-[SSRVoiceProfileManagerXPCClient importVoiceProfile:appDomain:withSharedUserId:withPersonaId:withLocale:withAsset:trainWithPayload:withCompletion:]_block_invoke.80
+ __148-[SSRVoiceProfileManagerXPCClient importVoiceProfile:appDomain:withSharedUserId:withPersonaId:withLocale:withAsset:trainWithPayload:withCompletion:]_block_invoke.85
+ __149-[SSRVoiceProfileManagerXPCService importVoiceProfile:appDomain:withSharedUserId:withPersonaId:withLocale:withAsset:trainWithPayload:withCompletion:]_block_invoke.12
+ __149-[SSRVoiceProfileManagerXPCService importVoiceProfile:appDomain:withSharedUserId:withPersonaId:withLocale:withAsset:trainWithPayload:withCompletion:]_block_invoke.27
+ __86-[SSRVoiceProfileManagerXPCClient markSATEnrollmentSuccessForVoiceProfile:completion:]_block_invoke.51
+ __86-[SSRVoiceProfileManagerXPCClient markSATEnrollmentSuccessForVoiceProfile:completion:]_block_invoke.53
+ __86-[SSRVoiceProfileManagerXPCClient markSATEnrollmentSuccessForVoiceProfile:completion:]_block_invoke.62
+ __86-[SSRVoiceProfileManagerXPCClient markSATEnrollmentSuccessForVoiceProfile:completion:]_block_invoke.70
+ __97-[SSRVoiceProfileManager addUtterances:toProfile:withContext:doUtteranceDonation:withCompletion:]_block_invoke.67
+ __Block_byref_object_copy_.5139
+ __Block_byref_object_copy_.5645
+ __Block_byref_object_copy_.6489
+ __Block_byref_object_copy_.6927
+ __Block_byref_object_copy_.7044
+ __Block_byref_object_copy_.7268
+ __Block_byref_object_copy_.7628
+ __Block_byref_object_copy_.8462
+ __Block_byref_object_dispose_.5140
+ __Block_byref_object_dispose_.5646
+ __Block_byref_object_dispose_.6490
+ __Block_byref_object_dispose_.6928
+ __Block_byref_object_dispose_.7045
+ __Block_byref_object_dispose_.7269
+ __Block_byref_object_dispose_.7629
+ __Block_byref_object_dispose_.8463
+ __OBJC_$_CLASS_METHODS_SSRVoiceProfileManagerXPCClient
+ __OBJC_$_INSTANCE_METHODS_SSRVoiceProfileManagerXPCClient
+ __OBJC_$_INSTANCE_METHODS_SSRVoiceProfileManagerXPCListener
+ __OBJC_$_INSTANCE_METHODS_SSRVoiceProfileManagerXPCService
+ __OBJC_$_INSTANCE_VARIABLES_SSRVoiceProfileManagerXPCClient
+ __OBJC_$_INSTANCE_VARIABLES_SSRVoiceProfileManagerXPCListener
+ __OBJC_$_PROP_LIST_SSRVoiceProfileManagerXPCClient
+ __OBJC_$_PROP_LIST_SSRVoiceProfileManagerXPCListener
+ __OBJC_$_PROP_LIST_SSRVoiceProfileManagerXPCService
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_SSRVoiceProfileManagerXPCProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_SSRVoiceProfileManagerXPCProtocol
+ __OBJC_$_PROTOCOL_REFS_SSRVoiceProfileManagerXPCProtocol
+ __OBJC_CLASS_PROTOCOLS_$_SSRVoiceProfileManagerXPCListener
+ __OBJC_CLASS_PROTOCOLS_$_SSRVoiceProfileManagerXPCService
+ __OBJC_CLASS_RO_$_SSRVoiceProfileManagerXPCClient
+ __OBJC_CLASS_RO_$_SSRVoiceProfileManagerXPCListener
+ __OBJC_CLASS_RO_$_SSRVoiceProfileManagerXPCService
+ __OBJC_LABEL_PROTOCOL_$_SSRVoiceProfileManagerXPCProtocol
+ __OBJC_METACLASS_RO_$_SSRVoiceProfileManagerXPCClient
+ __OBJC_METACLASS_RO_$_SSRVoiceProfileManagerXPCListener
+ __OBJC_METACLASS_RO_$_SSRVoiceProfileManagerXPCService
+ __OBJC_PROTOCOL_$_SSRVoiceProfileManagerXPCProtocol
+ __OBJC_PROTOCOL_REFERENCE_$_SSRVoiceProfileManagerXPCProtocol
+ ___148-[SSRVoiceProfileManagerXPCClient importVoiceProfile:appDomain:withSharedUserId:withPersonaId:withLocale:withAsset:trainWithPayload:withCompletion:]_block_invoke
+ ___149-[SSRVoiceProfileManagerXPCService importVoiceProfile:appDomain:withSharedUserId:withPersonaId:withLocale:withAsset:trainWithPayload:withCompletion:]_block_invoke
+ ___47+[SSRVoiceProfileManagerXPCClient sharedClient]_block_invoke
+ ___86-[SSRVoiceProfileManagerXPCClient markSATEnrollmentSuccessForVoiceProfile:completion:]_block_invoke
+ ___87-[SSRVoiceProfileManagerXPCService markSATEnrollmentSuccessForVoiceProfile:completion:]_block_invoke
+ ___97-[SSRVoiceProfileManager addUtterances:toProfile:withContext:doUtteranceDonation:withCompletion:]_block_invoke
+ ___97-[SSRVoiceProfileManager addUtterances:toProfile:withContext:doUtteranceDonation:withCompletion:]_block_invoke_2
+ ___block_descriptor_40_e8_32bs_e20_v20?0B8"NSError"12l
+ ___block_descriptor_89_e8_32s40s48s56s64s72s80bs_e5_v8?0l
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.5734
+ __block_literal_global.5938
+ __block_literal_global.6546
+ __block_literal_global.7053
+ __block_literal_global.7302
+ __block_literal_global.7508
+ __block_literal_global.7827
+ __block_literal_global.8069
+ __block_literal_global.8767
+ __block_literal_global.9128
+ _objc_msgSend$addUtterances:toProfile:withContext:doUtteranceDonation:withCompletion:
+ _objc_msgSend$approximateGenerationDate
+ _objc_msgSend$createVoiceProfileManagerXPCConnection
+ _objc_msgSend$enrollmentUtteranceUrl
+ _objc_msgSend$needRetrainingForExclaveOnly
+ _objc_msgSend$parseMetadataFromDictionary:
+ _objc_msgSend$productType
+ _objc_msgSend$productVersion
+ _objc_msgSend$remoteAssetManager
+ _objc_msgSend$secureAsset
+ _objc_msgSend$sharedClient
+ _objc_msgSend$triggerPhrase
+ sharedClient.onceToken
+ sharedClient.sharedClient
+ sharedInstance.onceToken.7826
+ sharedManager.onceToken.7301
- +[SSRUtils needProfileEmbeddingsForDarwin]
- -[SSRVoiceProfileManager _addUtterances:toProfile:withContext:doUtteranceDonation:withCompletion:]
- -[SSRVoiceProfileManager _updateUserProfileAndAddVoiceProfile:withCompletion:]
- -[SSRVoiceProfileManager updateVoiceProfileIdInUserProfile:personaId:completion:]
- GCC_except_table1266
- GCC_except_table1270
- GCC_except_table1279
- GCC_except_table1289
- GCC_except_table1295
- GCC_except_table1350
- GCC_except_table1356
- GCC_except_table1363
- GCC_except_table1394
- GCC_except_table1407
- GCC_except_table1452
- GCC_except_table1467
- GCC_except_table1483
- GCC_except_table1490
- GCC_except_table1562
- GCC_except_table1671
- GCC_except_table1677
- GCC_except_table1692
- GCC_except_table1704
- GCC_except_table1719
- GCC_except_table1736
- GCC_except_table1740
- GCC_except_table1749
- GCC_except_table1764
- GCC_except_table1837
- GCC_except_table1841
- GCC_except_table1882
- GCC_except_table1917
- GCC_except_table1982
- GCC_except_table1993
- GCC_except_table2002
- GCC_except_table2013
- GCC_except_table2023
- GCC_except_table2042
- _OBJC_CLASS_$_CSRemoteAssetManager
- __139-[SSRVoiceProfileManager importVoiceProfile:appDomain:withSharedUserId:withPersonaId:withLocale:withAsset:trainWithPayload:withCompletion:]_block_invoke.368
- __139-[SSRVoiceProfileManager importVoiceProfile:appDomain:withSharedUserId:withPersonaId:withLocale:withAsset:trainWithPayload:withCompletion:]_block_invoke.384
- __98-[SSRVoiceProfileManager _addUtterances:toProfile:withContext:doUtteranceDonation:withCompletion:]_block_invoke.67
- __Block_byref_object_copy_.5138
- __Block_byref_object_copy_.5642
- __Block_byref_object_copy_.6515
- __Block_byref_object_copy_.6947
- __Block_byref_object_copy_.7064
- __Block_byref_object_copy_.7288
- __Block_byref_object_copy_.7654
- __Block_byref_object_copy_.8169
- __Block_byref_object_dispose_.5139
- __Block_byref_object_dispose_.5643
- __Block_byref_object_dispose_.6516
- __Block_byref_object_dispose_.6948
- __Block_byref_object_dispose_.7065
- __Block_byref_object_dispose_.7289
- __Block_byref_object_dispose_.7655
- __Block_byref_object_dispose_.8170
- ___98-[SSRVoiceProfileManager _addUtterances:toProfile:withContext:doUtteranceDonation:withCompletion:]_block_invoke
- ___98-[SSRVoiceProfileManager _addUtterances:toProfile:withContext:doUtteranceDonation:withCompletion:]_block_invoke_2
- ___swift_instantiateConcreteTypeFromMangledName
- __block_literal_global.5731
- __block_literal_global.5935
- __block_literal_global.6568
- __block_literal_global.7073
- __block_literal_global.7322
- __block_literal_global.7544
- __block_literal_global.7854
- __block_literal_global.8429
- __block_literal_global.8789
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_SpeakerRecognition
- _objc_msgSend$_addUtterances:toProfile:withContext:doUtteranceDonation:withCompletion:
- _objc_msgSend$needProfileEmbeddingsForDarwin
- sharedInstance.onceToken.7853
- sharedManager.onceToken.7321

```

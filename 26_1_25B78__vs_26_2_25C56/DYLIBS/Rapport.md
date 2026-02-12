## Rapport

> `/System/Library/PrivateFrameworks/Rapport.framework/Versions/A/Rapport`

```diff

-716.201.1.0.0
-  __TEXT.__text: 0xa32b0
-  __TEXT.__auth_stubs: 0x1aa0
-  __TEXT.__objc_methlist: 0x8e54
-  __TEXT.__const: 0x3978
-  __TEXT.__cstring: 0x14824
+716.300.213.0.0
+  __TEXT.__text: 0xa7534
+  __TEXT.__auth_stubs: 0x1be0
+  __TEXT.__objc_methlist: 0x8f5c
+  __TEXT.__const: 0x3a38
+  __TEXT.__cstring: 0x14e74
   __TEXT.__gcc_except_tab: 0x16f4
-  __TEXT.__oslogstring: 0x6cd
-  __TEXT.__swift5_typeref: 0x779
-  __TEXT.__swift5_capture: 0xd0
-  __TEXT.__swift5_fieldmd: 0x7f4
-  __TEXT.__constg_swiftt: 0x6f0
-  __TEXT.__swift5_reflstr: 0x35c
+  __TEXT.__oslogstring: 0x81d
+  __TEXT.__swift5_typeref: 0x7cb
+  __TEXT.__swift5_capture: 0xe0
+  __TEXT.__swift5_fieldmd: 0x800
+  __TEXT.__constg_swiftt: 0x6fc
+  __TEXT.__swift5_reflstr: 0x36c
   __TEXT.__swift5_proto: 0x128
   __TEXT.__swift5_types: 0x98
-  __TEXT.__swift_as_entry: 0x4
-  __TEXT.__swift_as_ret: 0x4
+  __TEXT.__swift_as_entry: 0xc
+  __TEXT.__swift_as_ret: 0xc
   __TEXT.__swift5_assocty: 0x40
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__unwind_info: 0x2578
-  __TEXT.__eh_frame: 0x7b0
-  __TEXT.__objc_classname: 0xac4
-  __TEXT.__objc_methname: 0x10b0b
-  __TEXT.__objc_methtype: 0x2b95
-  __TEXT.__objc_stubs: 0x8e00
-  __DATA_CONST.__got: 0x3e8
+  __TEXT.__unwind_info: 0x2660
+  __TEXT.__eh_frame: 0x838
+  __TEXT.__objc_classname: 0xae6
+  __TEXT.__objc_methname: 0x10edb
+  __TEXT.__objc_methtype: 0x2baf
+  __TEXT.__objc_stubs: 0x90a0
+  __DATA_CONST.__got: 0x438
   __DATA_CONST.__const: 0x10f0
-  __DATA_CONST.__objc_classlist: 0x298
+  __DATA_CONST.__objc_classlist: 0x2a8
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0x150
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3a10
+  __DATA_CONST.__objc_selrefs: 0x3b08
   __DATA_CONST.__objc_protorefs: 0xe8
-  __DATA_CONST.__objc_superrefs: 0x1d8
+  __DATA_CONST.__objc_superrefs: 0x1e0
   __DATA_CONST.__objc_arraydata: 0xb0
-  __AUTH_CONST.__auth_got: 0xd60
-  __AUTH_CONST.__auth_ptr: 0x260
-  __AUTH_CONST.__const: 0x2980
-  __AUTH_CONST.__cfstring: 0x51a0
-  __AUTH_CONST.__objc_const: 0x10740
+  __AUTH_CONST.__auth_got: 0xe00
+  __AUTH_CONST.__auth_ptr: 0x270
+  __AUTH_CONST.__const: 0x2b38
+  __AUTH_CONST.__cfstring: 0x5220
+  __AUTH_CONST.__objc_const: 0x109f0
   __AUTH_CONST.__objc_intobj: 0x2b8
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_dictobj: 0x78
-  __AUTH.__objc_data: 0x7a0
-  __AUTH.__data: 0x8b0
-  __DATA.__objc_ivar: 0x1120
-  __DATA.__data: 0x1e08
-  __DATA.__bss: 0x2a60
-  __DATA.__common: 0x68
+  __AUTH.__objc_data: 0x850
+  __AUTH.__data: 0x8e8
+  __DATA.__objc_ivar: 0x113c
+  __DATA.__data: 0x1eb0
+  __DATA.__bss: 0x2b20
+  __DATA.__common: 0x70
   __DATA_DIRTY.__objc_data: 0x14a0
   __DATA_DIRTY.__data: 0x200
   __DATA_DIRTY.__bss: 0x14

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 9885376B-579B-3DED-B98F-E25CE13D687D
-  Functions: 4502
-  Symbols:   8146
+  UUID: 355E2A37-E640-393E-8093-AF7501EAA61F
+  Functions: 4602
+  Symbols:   8311
   CStrings:  0
 
Symbols:
+ +[RPContactsWrapper createContactStore]
+ +[RPContactsWrapper donateContactToSharing:]
+ +[RPContactsWrapper donateContactToSharing:].cold.1
+ +[RPContactsWrapper donateContactToSharing:].cold.2
+ +[RPContactsWrapper donateContactToSharing:].cold.3
+ +[RPContactsWrapper getKeysToFetchForMeCard]
+ +[RPContactsWrapper getMeCard:]
+ +[RPContactsWrapper getMeCard:].cold.1
+ +[RPContactsWrapper getMeCard:].cold.2
+ +[RPContactsWrapper getMeCard:].cold.3
+ +[RPContactsWrapper getMeCard:].cold.4
+ +[RPContactsWrapper getMeCard:].cold.5
+ +[RPContactsWrapper getMeCard:].cold.6
+ +[RPContactsWrapper getMeCard:].cold.7
+ -[RPContactInfo .cxx_destruct]
+ -[RPContactInfo deviceName]
+ -[RPContactInfo expiryDate]
+ -[RPContactInfo familyName]
+ -[RPContactInfo givenName]
+ -[RPContactInfo identifier]
+ -[RPContactInfo imageData]
+ -[RPContactInfo initIdentifier:imageData:deviceName:givenName:familyName:expiryDate:]
+ -[RPContactInfo setDeviceName:]
+ -[RPContactInfo setExpiryDate:]
+ -[RPContactInfo setFamilyName:]
+ -[RPContactInfo setGivenName:]
+ -[RPContactInfo setIdentifier:]
+ -[RPContactInfo setImageData:]
+ -[RPIdentity dateExpires]
+ -[RPIdentity setDateExpires:]
+ ContactsLibrary.sLib
+ ContactsLibrary.sOnce
+ OBJC_IVAR_$_RPContactInfo._deviceName
+ OBJC_IVAR_$_RPContactInfo._expiryDate
+ OBJC_IVAR_$_RPContactInfo._familyName
+ OBJC_IVAR_$_RPContactInfo._givenName
+ OBJC_IVAR_$_RPContactInfo._identifier
+ OBJC_IVAR_$_RPContactInfo._imageData
+ OBJC_IVAR_$_RPIdentity._dateExpires
+ _CNContactFamilyNameKeyFunction
+ _CNContactGivenNameKeyFunction
+ _CNContactImageDataKeyFunction
+ _CNContactStoreFunction
+ _OBJC_CLASS_$_NSBundle
+ _OBJC_CLASS_$_NSCharacterSet
+ _OBJC_CLASS_$_NSUserDefaults
+ _OBJC_CLASS_$_RPContactInfo
+ _OBJC_CLASS_$_RPContactsWrapper
+ _OBJC_METACLASS_$_RPContactInfo
+ _OBJC_METACLASS_$_RPContactsWrapper
+ __31+[RPContactsWrapper getMeCard:]_block_invoke.cold.1
+ __31+[RPContactsWrapper getMeCard:]_block_invoke.cold.2
+ __31+[RPContactsWrapper getMeCard:]_block_invoke.cold.3
+ __44+[RPContactsWrapper donateContactToSharing:]_block_invoke_2.cold.1
+ __OBJC_$_CLASS_METHODS_RPContactsWrapper
+ __OBJC_$_INSTANCE_METHODS_RPContactInfo
+ __OBJC_$_INSTANCE_VARIABLES_RPContactInfo
+ __OBJC_$_PROP_LIST_RPContactInfo
+ __OBJC_CLASS_RO_$_RPContactInfo
+ __OBJC_CLASS_RO_$_RPContactsWrapper
+ __OBJC_METACLASS_RO_$_RPContactInfo
+ __OBJC_METACLASS_RO_$_RPContactsWrapper
+ ___31+[RPContactsWrapper getMeCard:]_block_invoke
+ ___44+[RPContactsWrapper donateContactToSharing:]_block_invoke
+ ___44+[RPContactsWrapper donateContactToSharing:]_block_invoke_2
+ ___ContactsLibrary_block_invoke
+ ___block_descriptor_40_e8_32s_e20_v20?0B8"NSError"12l
+ ___block_descriptor_56_e8_32s40s48bs_e18_v16?0"NSString"8l
+ ___initValCNContactFamilyNameKey_block_invoke
+ ___initValCNContactGivenNameKey_block_invoke
+ ___initValCNContactImageDataKey_block_invoke
+ ___swift_destroy_boxed_opaque_existential_0Tm
+ ___verifyProcessInAllowlist_block_invoke
+ __block_literal_global.211
+ __block_literal_global.305
+ __block_literal_global.79
+ __block_literal_global.83
+ __block_literal_global.87
+ __block_literal_global.90
+ __block_literal_global.93
+ __initValCNContactFamilyNameKey_block_invoke.cold.1
+ __initValCNContactGivenNameKey_block_invoke.cold.1
+ __initValCNContactImageDataKey_block_invoke.cold.1
+ __os_log_fault_impl
+ __swiftImmortalRefCount
+ __swift_stdlib_malloc_size
+ _classCNContactStore
+ _constantValCNContactFamilyNameKey
+ _constantValCNContactGivenNameKey
+ _constantValCNContactImageDataKey
+ _gLogCategory_RPContactsWrapper
+ _getCNContactFamilyNameKey
+ _getCNContactGivenNameKey
+ _getCNContactImageDataKey
+ _getCNContactStoreClass
+ _initCNContactStore
+ _initSFCreateAskToAirDropReceiverController
+ _initSFCreatePairedContactManager
+ _initValCNContactFamilyNameKey
+ _initValCNContactGivenNameKey
+ _initValCNContactImageDataKey
+ _malloc_size
+ _memmove
+ _objc_msgSend$_crossPlatformUnifiedMeContactWithKeysToFetch:error:
+ _objc_msgSend$bundleForClass:
+ _objc_msgSend$componentsSeparatedByCharactersInSet:
+ _objc_msgSend$createContactStore
+ _objc_msgSend$dataWithContentsOfFile:options:error:
+ _objc_msgSend$dateExpires
+ _objc_msgSend$donateContactWithIdentifier:imageData:deviceName:givenName:familyName:expiryDate:completion:
+ _objc_msgSend$expiryDate
+ _objc_msgSend$familyName
+ _objc_msgSend$fetchSharingNameWithCompletion:
+ _objc_msgSend$getKeysToFetchForMeCard
+ _objc_msgSend$givenName
+ _objc_msgSend$imageData
+ _objc_msgSend$initIdentifier:imageData:deviceName:givenName:familyName:expiryDate:
+ _objc_msgSend$initWithData:encoding:
+ _objc_msgSend$newlineCharacterSet
+ _objc_msgSend$pathForResource:ofType:
+ _objc_msgSend$stringByTrimmingCharactersInSet:
+ _objc_msgSend$substringFromIndex:
+ _objc_msgSend$substringToIndex:
+ _objc_msgSend$whitespaceCharacterSet
+ _os_log_create
+ _softLinkOnceCNContactFamilyNameKey
+ _softLinkOnceCNContactGivenNameKey
+ _softLinkOnceCNContactImageDataKey
+ _softLinkSFCreateAskToAirDropReceiverController
+ _softLinkSFCreatePairedContactManager
+ _swift_arrayInitWithCopy
+ _swift_arrayInitWithTakeBackToFront
+ _swift_arrayInitWithTakeFrontToBack
+ _swift_bridgeObjectRetain_n
+ _swift_getObjCClassFromMetadata
+ _swift_isUniquelyReferenced_nonNull_native
+ _swift_task_alloc
+ _swift_task_dealloc
+ _swift_unknownObjectRetain
+ _symbolic ScCySo13RPContactInfoCSg_____G s5NeverO
+ _symbolic So13RPContactInfoCSg
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 7Rapport26RPPairingTemporaryIdentityV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC s5UInt8V
+ _verifyProcessInAllowlist
+ block_copy_helper.50
+ block_descriptor.52
+ block_destroy_helper.10
+ block_destroy_helper.51
+ donateContactToSharing:.managerClass
+ donateContactToSharing:.onceToken
+ initCNContactStore.cold.1
+ initSFCreateAskToAirDropReceiverController.cold.1
+ initSFCreatePairedContactManager.cold.1
+ initValCNContactFamilyNameKey.cold.1
+ initValCNContactGivenNameKey.cold.1
+ initValCNContactImageDataKey.cold.1
+ verifyProcessInAllowlist.allowlist_log
+ verifyProcessInAllowlist.cold.1
+ verifyProcessInAllowlist.cold.2
+ verifyProcessInAllowlist.onceToken
- __block_literal_global.204

```

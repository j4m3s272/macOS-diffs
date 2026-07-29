## AppStoreFoundation

> `/System/Library/PrivateFrameworks/AppStoreFoundation.framework/Versions/A/AppStoreFoundation`

```diff

-12.3.3.0.0
-  __TEXT.__text: 0x6834
-  __TEXT.__auth_stubs: 0x540
-  __TEXT.__objc_methlist: 0x634
-  __TEXT.__const: 0x88
-  __TEXT.__swift5_typeref: 0x5e
-  __TEXT.__swift5_fieldmd: 0x10
-  __TEXT.__constg_swiftt: 0x24
-  __TEXT.__swift5_capture: 0x40
+12.4.27.0.0
+  __TEXT.__text: 0x10250
+  __TEXT.__auth_stubs: 0xbf0
+  __TEXT.__objc_methlist: 0x5a4
+  __TEXT.__const: 0x5e8
+  __TEXT.__swift5_typeref: 0x1ba
+  __TEXT.__swift5_fieldmd: 0x40c
+  __TEXT.__constg_swiftt: 0x240
+  __TEXT.__swift5_capture: 0x50
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__swift5_proto: 0x4
-  __TEXT.__cstring: 0x30f
-  __TEXT.__oslogstring: 0x4be
-  __TEXT.__gcc_except_tab: 0x24
-  __TEXT.__unwind_info: 0x180
-  __TEXT.__objc_classname: 0xd1
-  __TEXT.__objc_methname: 0x1047
-  __TEXT.__objc_methtype: 0x202
-  __TEXT.__objc_stubs: 0xa40
-  __DATA_CONST.__got: 0x110
-  __DATA_CONST.__const: 0xa8
-  __DATA_CONST.__objc_classlist: 0x50
-  __DATA_CONST.__objc_protolist: 0x18
+  __TEXT.__swift5_proto: 0x2c
+  __TEXT.__swift5_types: 0x2c
+  __TEXT.__cstring: 0x4a0
+  __TEXT.__swift5_reflstr: 0x332
+  __TEXT.__swift5_assocty: 0x30
+  __TEXT.__oslogstring: 0xfb
+  __TEXT.__unwind_info: 0x3a0
+  __TEXT.__eh_frame: 0x378
+  __TEXT.__objc_classname: 0x115
+  __TEXT.__objc_methname: 0xbd5
+  __TEXT.__objc_methtype: 0x1bc
+  __TEXT.__objc_stubs: 0x880
+  __DATA_CONST.__got: 0x1a8
+  __DATA_CONST.__const: 0xb8
+  __DATA_CONST.__objc_classlist: 0x30
+  __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4e0
-  __DATA_CONST.__objc_superrefs: 0x48
-  __AUTH_CONST.__auth_got: 0x2b0
-  __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x168
-  __AUTH_CONST.__cfstring: 0x480
-  __AUTH_CONST.__objc_const: 0x1160
-  __AUTH.__objc_data: 0x50
-  __DATA.__objc_ivar: 0xdc
-  __DATA.__data: 0x120
-  __DATA_DIRTY.__objc_data: 0x2d0
-  __DATA_DIRTY.__data: 0x18
-  __DATA_DIRTY.__bss: 0x30
+  __DATA_CONST.__objc_selrefs: 0x460
+  __DATA_CONST.__objc_superrefs: 0x10
+  __AUTH_CONST.__auth_got: 0x600
+  __AUTH_CONST.__auth_ptr: 0x120
+  __AUTH_CONST.__const: 0x4c0
+  __AUTH_CONST.__cfstring: 0x240
+  __AUTH_CONST.__objc_const: 0x920
+  __AUTH.__objc_data: 0x180
+  __AUTH.__data: 0x328
+  __DATA.__objc_ivar: 0x30
+  __DATA.__data: 0x270
+  __DATA.__bss: 0x500
+  __DATA_DIRTY.__objc_data: 0xa0
+  __DATA_DIRTY.__data: 0x58
+  __DATA_DIRTY.__bss: 0x10
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/PrivateFrameworks/StorageKit.framework/Versions/A/StorageKit
+  - /System/Library/PrivateFrameworks/SwiftASN1Internal.framework/Versions/A/SwiftASN1Internal
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
-  UUID: 4072D257-75AE-382B-8B1A-DD492F929FC4
-  Functions: 123
-  Symbols:   497
+  - /usr/lib/swift/libswiftos.dylib
+  UUID: 4A98DF7F-7B73-3730-84BA-A73FD98FD7E8
+  Functions: 333
+  Symbols:   398
   CStrings:  0
 
Symbols:
+ +[ASFReceipt(Factory) receiptFromBundleAtPath:]
+ +[ASFReceipt(Factory) receiptFromBundleAtURL:]
+ +[ASFReceipt(Factory) receiptWithContentsOfFile:]
+ +[ASFReceipt(Factory) receiptWithData:]
+ _CMSDecoderCopyAllCerts
+ _CMSDecoderCopyContent
+ _CMSDecoderCreate
+ _CMSDecoderFinalizeMessage
+ _CMSDecoderUpdateMessage
+ _OBJC_CLASS_$_NSFileManager
+ _OBJC_CLASS_$_NSISO8601DateFormatter
+ _OBJC_CLASS_$__TtCs12_SwiftObject
+ _OBJC_METACLASS_$__TtCs12_SwiftObject
+ _SecCopyErrorMessageString
+ _SecPolicyCreateMacAppStoreReceipt
+ __DATA_ASFIAPItem
+ __DATA_ASFReceipt
+ __DATA__TtCE18AppStoreFoundationCSo10ASFIAPItemP33_AF09DD73141AA81D391F3328CADFFE907Storage
+ __DATA__TtCE18AppStoreFoundationCSo10ASFReceiptP33_3CEB2F4D486FC6CA854E7237D99D471D7Storage
+ __INSTANCE_METHODS_ASFIAPItem
+ __INSTANCE_METHODS_ASFReceipt
+ __IVARS_ASFIAPItem
+ __IVARS_ASFReceipt
+ __IVARS__TtCE18AppStoreFoundationCSo10ASFIAPItemP33_AF09DD73141AA81D391F3328CADFFE907Storage
+ __IVARS__TtCE18AppStoreFoundationCSo10ASFReceiptP33_3CEB2F4D486FC6CA854E7237D99D471D7Storage
+ __METACLASS_DATA_ASFIAPItem
+ __METACLASS_DATA_ASFReceipt
+ __METACLASS_DATA__TtCE18AppStoreFoundationCSo10ASFIAPItemP33_AF09DD73141AA81D391F3328CADFFE907Storage
+ __METACLASS_DATA__TtCE18AppStoreFoundationCSo10ASFReceiptP33_3CEB2F4D486FC6CA854E7237D99D471D7Storage
+ __OBJC_$_CLASS_METHODS_ASFReceipt(Helpers|Factory)
+ __PROPERTIES_ASFIAPItem
+ __PROPERTIES_ASFReceipt
+ ___swift_allocate_value_buffer
+ ___swift_destroy_boxed_opaque_existential_0
+ ___swift_destroy_boxed_opaque_existential_1
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ ___swift_memcpy1_1
+ ___swift_memcpy49_8
+ ___swift_noop_void_return
+ ___swift_project_boxed_opaque_existential_1
+ ___swift_project_value_buffer
+ __swiftEmptyArrayStorage
+ __swiftEmptyDictionarySingleton
+ __swiftImmortalRefCount
+ __swift_FORCE_LOAD_$_swiftOSLog
+ __swift_FORCE_LOAD_$_swiftOSLog_$_AppStoreFoundation
+ __swift_FORCE_LOAD_$_swiftos
+ __swift_FORCE_LOAD_$_swiftos_$_AppStoreFoundation
+ __swift_stdlib_bridgeErrorToNSError
+ __swift_stdlib_malloc_size
+ __swift_stdlib_reportUnimplementedInitializer
+ _associated conformance 18AppStoreFoundation0aB12ReceiptErrorV0E4CodeOSHAASQ
+ _associated conformance 18AppStoreFoundation0aB7ReceiptV0D4TypeOSHAASQ
+ _associated conformance 18AppStoreFoundation16ReceiptAttribute33_16340A2AAB0AE6628EAC475C43FDA413LLOSHAASQ
+ _bzero
+ _malloc_size
+ _memcpy
+ _memmove
+ _objc_allocWithZone
+ _objc_msgSend$URL
+ _objc_msgSend$defaultManager
+ _objc_msgSend$fileExistsAtPath:
+ _objc_msgSend$init
+ _objc_msgSend$isExpired
+ _objc_msgSend$isRevoked
+ _objc_msgSend$isVPPLicensed
+ _objc_msgSend$receiptData
+ _objc_msgSend$receiptURLForBundleAtURL:
+ _objc_msgSend$vppStateFlags
+ _swift_allocError
+ _swift_arrayInitWithCopy
+ _swift_arrayInitWithTakeBackToFront
+ _swift_arrayInitWithTakeFrontToBack
+ _swift_bridgeObjectRelease
+ _swift_bridgeObjectRelease_n
+ _swift_bridgeObjectRetain
+ _swift_cvw_assignWithCopy
+ _swift_cvw_assignWithTake
+ _swift_cvw_destroy
+ _swift_cvw_initStructMetadataWithLayoutString
+ _swift_cvw_initWithCopy
+ _swift_cvw_initWithTake
+ _swift_cvw_initializeBufferWithCopyOfBuffer
+ _swift_deallocClassInstance
+ _swift_deallocPartialClassInstance
+ _swift_deletedMethodError
+ _swift_dynamicCast
+ _swift_dynamicCastObjCClass
+ _swift_errorRelease
+ _swift_errorRetain
+ _swift_getEnumTagSinglePayloadGeneric
+ _swift_getForeignTypeMetadata
+ _swift_getObjCClassFromMetadata
+ _swift_getObjCClassMetadata
+ _swift_getObjectType
+ _swift_getSingletonMetadata
+ _swift_getTypeByMangledNameInContext2
+ _swift_getTypeByMangledNameInContextInMetadataState2
+ _swift_getWitnessTable
+ _swift_isUniquelyReferenced_nonNull_native
+ _swift_once
+ _swift_retain
+ _swift_slowAlloc
+ _swift_slowDealloc
+ _swift_storeEnumTagSinglePayloadGeneric
+ _swift_unknownObjectRelease
+ _swift_unknownObjectRetain
+ _swift_updateClassMetadata2
+ _swift_willThrow
+ _symbolic $sSY
+ _symbolic SS
+ _symbolic SSSg
+ _symbolic Say_____G 18AppStoreFoundation0aB7ReceiptV3IAPV
+ _symbolic So10ASFIAPItemC
+ _symbolic So10ASFReceiptC
+ _symbolic So8NSObjectCSg
+ _symbolic Su
+ _symbolic _____ 10Foundation4DataV
+ _symbolic _____ 10Foundation4DateV
+ _symbolic _____ 17SwiftASN1Internal0B11OctetStringV
+ _symbolic _____ 18AppStoreFoundation0aB12ReceiptErrorV
+ _symbolic _____ 18AppStoreFoundation0aB12ReceiptErrorV0E4CodeO
+ _symbolic _____ 18AppStoreFoundation0aB7ReceiptV
+ _symbolic _____ 18AppStoreFoundation0aB7ReceiptV0D4TypeO
+ _symbolic _____ 18AppStoreFoundation0aB7ReceiptV3IAPV
+ _symbolic _____ 18AppStoreFoundation12ReceiptField33_16340A2AAB0AE6628EAC475C43FDA413LLV
+ _symbolic _____ 18AppStoreFoundation16ReceiptAttribute33_16340A2AAB0AE6628EAC475C43FDA413LLO
+ _symbolic _____ So10ASFIAPItemC18AppStoreFoundationE7Storage33_AF09DD73141AA81D391F3328CADFFE90LLC
+ _symbolic _____ So10ASFReceiptC18AppStoreFoundationE7Storage33_3CEB2F4D486FC6CA854E7237D99D471DLLC
+ _symbolic _____ s12StaticStringV
+ _symbolic _____ s5Int64V
+ _symbolic _____Sg 10Foundation3URLV
+ _symbolic _____Sg 10Foundation4DataV
+ _symbolic _____Sg 10Foundation4DateV
+ _symbolic _____Sg 17SwiftASN1Internal0B4NodeV
+ _symbolic _____Sg s5Int64V
+ _symbolic _____Sg_ABt 10Foundation3URLV
+ _symbolic _____Sg_ABt 10Foundation4DateV
+ _symbolic ______p s5ErrorP
+ _symbolic _____y_____G s10ArraySliceV s5UInt8V
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 18AppStoreFoundation0dE7ReceiptV3IAPV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 18AppStoreFoundation12ReceiptField33_16340A2AAB0AE6628EAC475C43FDA413LLV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC s5UInt8V
+ _symbolic _____y_____Say_____GG s18_DictionaryStorageC s5Int64V 18AppStoreFoundation12ReceiptField33_16340A2AAB0AE6628EAC475C43FDA413LLV
+ _symbolic _____yyXlG s23_ContiguousArrayStorageC
+ _type_layout_string 18AppStoreFoundation0aB12ReceiptErrorV
- +[ASFAsn1ReceiptIAPToken readFromBuffer:]
- +[ASFAsn1ReceiptToken readFromBuffer:]
- +[ASFAsn1Token readTokenFromBuffer:length:]
- +[ASFAsn1Token readTokenFromBuffer:opaque:length:]
- +[ASFReceipt receiptFromBundleAtPath:]
- +[ASFReceipt receiptFromBundleAtURL:]
- +[ASFReceipt receiptWithContentsOfFile:]
- +[ASFReceipt receiptWithData:]
- -[ASFAsn1IntegerToken description]
- -[ASFAsn1OSToken .cxx_destruct]
- -[ASFAsn1OSToken stringValue]
- -[ASFAsn1ReceiptIAPToken .cxx_destruct]
- -[ASFAsn1ReceiptIAPToken _initWithType:typeVersion:contentToken:]
- -[ASFAsn1ReceiptIAPToken description]
- -[ASFAsn1ReceiptIAPToken integerValue]
- -[ASFAsn1ReceiptIAPToken stringValue]
- -[ASFAsn1ReceiptToken .cxx_destruct]
- -[ASFAsn1ReceiptToken contentIsAnInteger]
- -[ASFAsn1ReceiptToken description]
- -[ASFAsn1ReceiptToken integerValue]
- -[ASFAsn1ReceiptToken stringValue]
- -[ASFAsn1SetToken .cxx_destruct]
- -[ASFAsn1SetToken description]
- -[ASFAsn1SetToken nextToken]
- -[ASFAsn1Token .cxx_destruct]
- -[ASFAsn1Token description]
- -[ASFIAPItem .cxx_destruct]
- -[ASFIAPItem copyWithZone:]
- -[ASFIAPItem originalPurchaseDate]
- -[ASFIAPItem originalTransactionID]
- -[ASFIAPItem productID]
- -[ASFIAPItem purchaseDate]
- -[ASFIAPItem quantity]
- -[ASFIAPItem transactionID]
- -[ASFReceipt .cxx_destruct]
- -[ASFReceipt bundleIDData]
- -[ASFReceipt bundleID]
- -[ASFReceipt bundleVersion]
- -[ASFReceipt cancellationReason]
- -[ASFReceipt creationDate]
- -[ASFReceipt developerID]
- -[ASFReceipt downloadID]
- -[ASFReceipt expirationDate]
- -[ASFReceipt frAppVersion]
- -[ASFReceipt frToolVersion]
- -[ASFReceipt hwtype]
- -[ASFReceipt iaps]
- -[ASFReceipt initWithContentsOfFile:]
- -[ASFReceipt initWithData:]
- -[ASFReceipt installerVersionID]
- -[ASFReceipt isDSIDless]
- -[ASFReceipt isRevoked]
- -[ASFReceipt isVPPLicensed]
- -[ASFReceipt itemID]
- -[ASFReceipt opaqueDSIDData]
- -[ASFReceipt opaqueDSIDString]
- -[ASFReceipt organizationDisplayName]
- -[ASFReceipt parentalControls]
- -[ASFReceipt path]
- -[ASFReceipt purchaseDate]
- -[ASFReceipt receiptDataString]
- -[ASFReceipt receiptData]
- -[ASFReceipt receiptType]
- -[ASFReceipt renewalDate]
- -[ASFReceipt sha1]
- GCC_except_table0
- OBJC_IVAR_$_ASFAsn1IntegerToken.mValue
- OBJC_IVAR_$_ASFAsn1OSToken.mValue
- OBJC_IVAR_$_ASFAsn1ReceiptIAPToken.mContentToken
- OBJC_IVAR_$_ASFAsn1ReceiptIAPToken.mType
- OBJC_IVAR_$_ASFAsn1ReceiptIAPToken.mTypeVersion
- OBJC_IVAR_$_ASFAsn1ReceiptToken.mContentToken
- OBJC_IVAR_$_ASFAsn1ReceiptToken.mType
- OBJC_IVAR_$_ASFAsn1ReceiptToken.mTypeVersion
- OBJC_IVAR_$_ASFAsn1SetToken.mReadData
- OBJC_IVAR_$_ASFAsn1Token.mClass
- OBJC_IVAR_$_ASFAsn1Token.mData
- OBJC_IVAR_$_ASFAsn1Token.mIdentifier
- OBJC_IVAR_$_ASFIAPItem._originalPurchaseDate
- OBJC_IVAR_$_ASFIAPItem._originalTransactionID
- OBJC_IVAR_$_ASFIAPItem._productID
- OBJC_IVAR_$_ASFIAPItem._purchaseDate
- OBJC_IVAR_$_ASFIAPItem._quantity
- OBJC_IVAR_$_ASFIAPItem._transactionID
- OBJC_IVAR_$_ASFReceipt._bundleID
- OBJC_IVAR_$_ASFReceipt._bundleIDData
- OBJC_IVAR_$_ASFReceipt._bundleVersion
- OBJC_IVAR_$_ASFReceipt._cancellationReason
- OBJC_IVAR_$_ASFReceipt._creationDate
- OBJC_IVAR_$_ASFReceipt._developerID
- OBJC_IVAR_$_ASFReceipt._downloadID
- OBJC_IVAR_$_ASFReceipt._expirationDate
- OBJC_IVAR_$_ASFReceipt._frAppVersion
- OBJC_IVAR_$_ASFReceipt._frToolVersion
- OBJC_IVAR_$_ASFReceipt._hwtype
- OBJC_IVAR_$_ASFReceipt._iaps
- OBJC_IVAR_$_ASFReceipt._installerVersionID
- OBJC_IVAR_$_ASFReceipt._itemID
- OBJC_IVAR_$_ASFReceipt._mutableIAPs
- OBJC_IVAR_$_ASFReceipt._opaqueDSIDData
- OBJC_IVAR_$_ASFReceipt._opaqueDSIDString
- OBJC_IVAR_$_ASFReceipt._organizationDisplayName
- OBJC_IVAR_$_ASFReceipt._parentalControls
- OBJC_IVAR_$_ASFReceipt._path
- OBJC_IVAR_$_ASFReceipt._purchaseDate
- OBJC_IVAR_$_ASFReceipt._receiptType
- OBJC_IVAR_$_ASFReceipt._renewalDate
- OBJC_IVAR_$_ASFReceipt._sha1
- OBJC_IVAR_$_ASFReceipt._verbose
- _ASFLogHandleForCategory
- _CFArrayAppendValue
- _CFArrayCreateMutable
- _CFDataCreate
- _CFDictionaryAddValue
- _CFDictionaryCreateMutable
- _CFRelease
- _NSCocoaErrorDomain
- _NSLog
- _OBJC_CLASS_$_ASFAsn1IntegerToken
- _OBJC_CLASS_$_ASFAsn1OSToken
- _OBJC_CLASS_$_ASFAsn1ReceiptIAPToken
- _OBJC_CLASS_$_ASFAsn1ReceiptToken
- _OBJC_CLASS_$_ASFAsn1SetToken
- _OBJC_CLASS_$_ASFAsn1Token
- _OBJC_CLASS_$_NSData
- _OBJC_CLASS_$_NSDateFormatter
- _OBJC_CLASS_$_NSLocale
- _OBJC_CLASS_$_NSNumber
- _OBJC_METACLASS_$_ASFAsn1IntegerToken
- _OBJC_METACLASS_$_ASFAsn1OSToken
- _OBJC_METACLASS_$_ASFAsn1ReceiptIAPToken
- _OBJC_METACLASS_$_ASFAsn1ReceiptToken
- _OBJC_METACLASS_$_ASFAsn1SetToken
- _OBJC_METACLASS_$_ASFAsn1Token
- _SecCertificateCreateWithData
- _SecCmsContentInfoGetContent
- _SecCmsContentInfoGetContentTypeTag
- _SecCmsDecoderCreate
- _SecCmsDecoderDestroy
- _SecCmsDecoderFinish
- _SecCmsDecoderUpdate
- _SecCmsMessageContentLevel
- _SecCmsMessageContentLevelCount
- _SecCmsMessageDestroy
- _SecCmsMessageGetContent
- _SecCmsSignedDataGetCertificateList
- _SecPolicyCreateWithProperties
- __Block_object_assign
- __Block_object_dispose
- __OBJC_$_CLASS_METHODS_ASFReceipt
- __OBJC_$_INSTANCE_METHODS_ASFAsn1IntegerToken
- __OBJC_$_INSTANCE_METHODS_ASFAsn1OSToken
- __OBJC_$_INSTANCE_METHODS_ASFAsn1ReceiptIAPToken
- __OBJC_$_INSTANCE_METHODS_ASFAsn1ReceiptToken
- __OBJC_$_INSTANCE_METHODS_ASFAsn1SetToken
- __OBJC_$_INSTANCE_METHODS_ASFAsn1Token
- __OBJC_$_INSTANCE_METHODS_ASFIAPItem
- __OBJC_$_INSTANCE_METHODS_ASFReceipt
- __OBJC_$_INSTANCE_VARIABLES_ASFAsn1IntegerToken
- __OBJC_$_INSTANCE_VARIABLES_ASFAsn1OSToken
- __OBJC_$_INSTANCE_VARIABLES_ASFAsn1ReceiptIAPToken
- __OBJC_$_INSTANCE_VARIABLES_ASFAsn1ReceiptToken
- __OBJC_$_INSTANCE_VARIABLES_ASFAsn1SetToken
- __OBJC_$_INSTANCE_VARIABLES_ASFAsn1Token
- __OBJC_$_INSTANCE_VARIABLES_ASFIAPItem
- __OBJC_$_INSTANCE_VARIABLES_ASFReceipt
- __OBJC_$_PROP_LIST_ASFIAPItem
- __OBJC_$_PROP_LIST_ASFReceipt
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSCopying
- __OBJC_$_PROTOCOL_METHOD_TYPES_NSCopying
- __OBJC_CLASS_PROTOCOLS_$_ASFIAPItem
- __OBJC_CLASS_RO_$_ASFAsn1IntegerToken
- __OBJC_CLASS_RO_$_ASFAsn1OSToken
- __OBJC_CLASS_RO_$_ASFAsn1ReceiptIAPToken
- __OBJC_CLASS_RO_$_ASFAsn1ReceiptToken
- __OBJC_CLASS_RO_$_ASFAsn1SetToken
- __OBJC_CLASS_RO_$_ASFAsn1Token
- __OBJC_CLASS_RO_$_ASFIAPItem
- __OBJC_CLASS_RO_$_ASFReceipt
- __OBJC_LABEL_PROTOCOL_$_NSCopying
- __OBJC_METACLASS_RO_$_ASFAsn1IntegerToken
- __OBJC_METACLASS_RO_$_ASFAsn1OSToken
- __OBJC_METACLASS_RO_$_ASFAsn1ReceiptIAPToken
- __OBJC_METACLASS_RO_$_ASFAsn1ReceiptToken
- __OBJC_METACLASS_RO_$_ASFAsn1SetToken
- __OBJC_METACLASS_RO_$_ASFAsn1Token
- __OBJC_METACLASS_RO_$_ASFIAPItem
- __OBJC_METACLASS_RO_$_ASFReceipt
- __OBJC_PROTOCOL_$_NSCopying
- __Unwind_Resume
- ___block_descriptor_48_e8_32r_e29_v40?0r^v8{_NSRange=QQ}16^B32l
- ___block_descriptor_56_e8_32r_e29_v40?0r^v8{_NSRange=QQ}16^B32l
- ___copy_helper_block_e8_32r
- ___destroy_helper_block_e8_32r
- ___objc_personality_v0
- ___readIdentifier_block_invoke
- ___readLength_block_invoke
- __readStringDate
- _kCFTypeArrayCallBacks
- _kCFTypeDictionaryKeyCallBacks
- _kCFTypeDictionaryValueCallBacks
- _kSecPolicyAppleRevocation
- _kSecPolicyAppleX509Basic
- _kSecPolicyMacAppStoreReceipt
- _kSecPolicyRevocationFlags
- _objc_alloc_init
- _objc_autoreleasePoolPop
- _objc_autoreleasePoolPush
- _objc_msgSend$URLByAppendingPathComponent:
- _objc_msgSend$URLByAppendingPathComponent:isDirectory:
- _objc_msgSend$base64EncodedStringWithOptions:
- _objc_msgSend$bytes
- _objc_msgSend$compare:options:
- _objc_msgSend$copyWithZone:
- _objc_msgSend$dataWithContentsOfFile:
- _objc_msgSend$dataWithContentsOfFile:options:error:
- _objc_msgSend$domain
- _objc_msgSend$enumerateByteRangesUsingBlock:
- _objc_msgSend$getBytes:length:
- _objc_msgSend$hasSuffix:
- _objc_msgSend$initWithBytes:length:
- _objc_msgSend$initWithData:encoding:
- _objc_msgSend$initWithLocaleIdentifier:
- _objc_msgSend$length
- _objc_msgSend$numberWithUnsignedLong:
- _objc_msgSend$numberWithUnsignedLongLong:
- _objc_msgSend$pathExtension
- _objc_msgSend$receiptWithContentsOfFile:
- _objc_msgSend$setDateFormat:
- _objc_msgSend$setLocale:
- _objc_msgSend$stringValue
- _objc_msgSend$subdataWithRange:
- _objc_opt_new
- _objc_retainAutorelease
- _objc_retainAutoreleaseReturnValue
- _objc_setProperty_atomic_copy

```

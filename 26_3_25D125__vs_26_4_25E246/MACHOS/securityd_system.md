## securityd_system

> `/usr/libexec/securityd_system`

```diff

-61901.80.25.0.0
-  __TEXT.__text: 0x3e8a8
-  __TEXT.__auth_stubs: 0x1ac0
-  __TEXT.__objc_stubs: 0x16a0
-  __TEXT.__objc_methlist: 0xe0c
-  __TEXT.__const: 0x25c
-  __TEXT.__cstring: 0x7edf
-  __TEXT.__objc_classname: 0x2be
-  __TEXT.__objc_methtype: 0xc33
-  __TEXT.__objc_methname: 0x1d37
-  __TEXT.__oslogstring: 0x38fe
-  __TEXT.__gcc_except_tab: 0x330
-  __TEXT.__unwind_info: 0xbd8
-  __DATA_CONST.__auth_got: 0xd70
-  __DATA_CONST.__got: 0x448
+61901.101.4.0.0
+  __TEXT.__text: 0x41c30
+  __TEXT.__auth_stubs: 0x1aa0
+  __TEXT.__objc_stubs: 0x1940
+  __TEXT.__objc_methlist: 0xf0c
+  __TEXT.__const: 0x26c
+  __TEXT.__objc_classname: 0x2fb
+  __TEXT.__objc_methtype: 0xc7e
+  __TEXT.__cstring: 0x8135
+  __TEXT.__objc_methname: 0x1fb4
+  __TEXT.__oslogstring: 0x44c7
+  __TEXT.__gcc_except_tab: 0x370
+  __TEXT.__unwind_info: 0xc98
+  __DATA_CONST.__auth_got: 0xd60
+  __DATA_CONST.__got: 0x458
   __DATA_CONST.__auth_ptr: 0x10
-  __DATA_CONST.__const: 0xafd8
-  __DATA_CONST.__cfstring: 0x7940
-  __DATA_CONST.__objc_classlist: 0x90
-  __DATA_CONST.__objc_catlist: 0x28
+  __DATA_CONST.__const: 0xb2e8
+  __DATA_CONST.__cfstring: 0x7c80
+  __DATA_CONST.__objc_classlist: 0xa0
+  __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x88
-  __DATA_CONST.__objc_intobj: 0x48
-  __DATA.__objc_const: 0x18a8
-  __DATA.__objc_selrefs: 0x828
-  __DATA.__objc_ivar: 0xc4
-  __DATA.__objc_data: 0x5a0
-  __DATA.__data: 0x728
+  __DATA_CONST.__objc_intobj: 0x90
+  __DATA.__objc_const: 0x1b18
+  __DATA.__objc_selrefs: 0x8e8
+  __DATA.__objc_ivar: 0xd8
+  __DATA.__objc_data: 0x640
+  __DATA.__data: 0x1578
   __DATA.__thread_vars: 0x30
   __DATA.__thread_bss: 0x10
-  __DATA.__bss: 0x6b4
+  __DATA.__bss: 0x6dc
   __DATA.__common: 0x10
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  UUID: F1CB7884-19EB-37B5-98D8-B129BED0B523
-  Functions: 1052
-  Symbols:   580
+  UUID: 715D21B8-A29C-36D5-B971-7B9F20A31A8A
+  Functions: 1127
+  Symbols:   727
   CStrings:  0
 
Symbols:
+ _CFUUIDCreateFromString
+ _NSMultipleUnderlyingErrorsKey
+ _OBJC_CLASS_$_SecCoreAnalytics
+ _arc4random
+ _clock_gettime_nsec_np
+ _kSecAttrAFPServerSignature
+ _kSecAttrAccess
+ _kSecAttrAccessibleAlways
+ _kSecAttrAccessibleUntilReboot
+ _kSecAttrAddress
+ _kSecAttrAlias
+ _kSecAttrApplicationLabel
+ _kSecAttrApplicationTag
+ _kSecAttrAuthenticationTypeDPA
+ _kSecAttrAuthenticationTypeDefault
+ _kSecAttrAuthenticationTypeHTMLForm
+ _kSecAttrAuthenticationTypeHTTPBasic
+ _kSecAttrAuthenticationTypeHTTPDigest
+ _kSecAttrAuthenticationTypeMSN
+ _kSecAttrAuthenticationTypeNTLM
+ _kSecAttrAuthenticationTypeRPA
+ _kSecAttrCRLEncoding
+ _kSecAttrCRLType
+ _kSecAttrCanDecrypt
+ _kSecAttrCanDerive
+ _kSecAttrCanEncrypt
+ _kSecAttrCanSign
+ _kSecAttrCanSignRecover
+ _kSecAttrCanUnwrap
+ _kSecAttrCanVerify
+ _kSecAttrCanVerifyRecover
+ _kSecAttrCanWrap
+ _kSecAttrCertificateEncoding
+ _kSecAttrCertificateType
+ _kSecAttrComment
+ _kSecAttrCreationDate
+ _kSecAttrCreator
+ _kSecAttrEffectiveKeySize
+ _kSecAttrEndDate
+ _kSecAttrGeneric
+ _kSecAttrHasCustomIcon
+ _kSecAttrIsExtractable
+ _kSecAttrIsInvisible
+ _kSecAttrIsModifiable
+ _kSecAttrIsNegative
+ _kSecAttrIsPermanent
+ _kSecAttrIsPrivate
+ _kSecAttrIsSensitive
+ _kSecAttrKeyClass
+ _kSecAttrKeyClassPrivate
+ _kSecAttrKeyClassPublic
+ _kSecAttrKeyClassSymmetric
+ _kSecAttrKeyCreator
+ _kSecAttrKeySizeInBits
+ _kSecAttrKeySizeKyber1024
+ _kSecAttrKeySizeKyber768
+ _kSecAttrKeySizeMLDSA65
+ _kSecAttrKeySizeMLDSA87
+ _kSecAttrKeySizeMLKEM1024
+ _kSecAttrKeySizeMLKEM768
+ _kSecAttrKeyType
+ _kSecAttrKeyType3DES
+ _kSecAttrKeyTypeAES
+ _kSecAttrKeyTypeCAST
+ _kSecAttrKeyTypeDES
+ _kSecAttrKeyTypeDSA
+ _kSecAttrKeyTypeEC
+ _kSecAttrKeyTypeECDSA
+ _kSecAttrKeyTypeECSECPrimeRandom
+ _kSecAttrKeyTypeECSECPrimeRandomPKA
+ _kSecAttrKeyTypeEd25519
+ _kSecAttrKeyTypeEd448
+ _kSecAttrKeyTypeKyber
+ _kSecAttrKeyTypeMLDSA
+ _kSecAttrKeyTypeMLKEM
+ _kSecAttrKeyTypeRC2
+ _kSecAttrKeyTypeRC4
+ _kSecAttrKeyTypeRSA
+ _kSecAttrKeyTypeSecureEnclaveAnonymousAttestation
+ _kSecAttrKeyTypeSecureEnclaveAttestation
+ _kSecAttrKeyTypeX25519
+ _kSecAttrKeyTypeX448
+ _kSecAttrNoLegacy
+ _kSecAttrPRF
+ _kSecAttrPath
+ _kSecAttrPersistantReference
+ _kSecAttrPort
+ _kSecAttrProtocolAFP
+ _kSecAttrProtocolAppleTalk
+ _kSecAttrProtocolDAAP
+ _kSecAttrProtocolEPPC
+ _kSecAttrProtocolFTP
+ _kSecAttrProtocolFTPAccount
+ _kSecAttrProtocolFTPS
+ _kSecAttrProtocolHTTP
+ _kSecAttrProtocolHTTPS
+ _kSecAttrProtocolIMAP
+ _kSecAttrProtocolIMAPS
+ _kSecAttrProtocolIPP
+ _kSecAttrProtocolIRC
+ _kSecAttrProtocolIRCS
+ _kSecAttrProtocolLDAP
+ _kSecAttrProtocolLDAPS
+ _kSecAttrProtocolNNTP
+ _kSecAttrProtocolNNTPS
+ _kSecAttrProtocolPOP3
+ _kSecAttrProtocolPOP3S
+ _kSecAttrProtocolRTSP
+ _kSecAttrProtocolSMB
+ _kSecAttrProtocolSMTP
+ _kSecAttrProtocolSOCKS
+ _kSecAttrProtocolSSH
+ _kSecAttrProtocolTelnet
+ _kSecAttrProtocolTelnetS
+ _kSecAttrPublicKeyHash
+ _kSecAttrRounds
+ _kSecAttrSalt
+ _kSecAttrScriptCode
+ _kSecAttrSecureEnclaveKeyBlob
+ _kSecAttrSecurityDomain
+ _kSecAttrStartDate
+ _kSecAttrSubjectKeyID
+ _kSecAttrSyncViewHint
+ _kSecAttrTokenIDAppleKeyStore
+ _kSecAttrTokenIDSecureElement
+ _kSecAttrTokenIDSecureEnclave
+ _kSecAttrType
+ _kSecAttrVolume
+ _kSecAttrWasAlwaysSensitive
+ _kSecAttrWasNeverExtractable
+ _kSecClassAppleSharePassword
+ _kSecKeyApplePayEnabled
+ _kSecKeyOSBound
+ _kSecKeySealedHashesBound
+ _kSecMatchCaseInsensitive
+ _kSecMatchDiacriticInsensitive
+ _kSecMatchItemList
+ _kSecMatchSearchList
+ _kSecMatchSubjectContains
+ _kSecMatchSubjectEndsWith
+ _kSecMatchSubjectStartsWith
+ _kSecMatchSubjectWholeString
+ _kSecMatchWidthInsensitive
+ _kSecPrivateKeyAttrs
+ _kSecPublicKeyAttrs
+ _kSecSharedPassword
+ _kSecUseCertificatesWithMatchIssuers
+ _kSecUseItemList
+ _kSecUseKeychain
+ _kSecUseSyncBubbleKeychain
+ _kSecUseTokenRawItems
+ _kSecValueRef
+ _mach_absolute_time
+ _malloc_size
+ _objc_setProperty_nonatomic_copy
+ _os_unfair_lock_trylock
- _dispatch_semaphore_create
- _dispatch_semaphore_signal
- _dispatch_semaphore_wait
- _objc_retainAutoreleaseReturnValue
- _pthread_mutex_destroy
- _pthread_mutex_init
- _pthread_mutexattr_destroy
- _pthread_mutexattr_init
- _pthread_mutexattr_setpolicy_np

```

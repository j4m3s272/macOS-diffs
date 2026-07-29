## ModuleACM

> `/System/Library/Frameworks/LocalAuthentication.framework/Support/ModulePlugins/ModuleACM.bundle/Contents/MacOS/ModuleACM`

```diff

-2005.80.10.0.0
-  __TEXT.__text: 0x26920
+2005.100.186.0.0
+  __TEXT.__text: 0x25dac
   __TEXT.__auth_stubs: 0x5a0
-  __TEXT.__objc_stubs: 0x2a80
-  __TEXT.__objc_methlist: 0x634
+  __TEXT.__objc_stubs: 0x2b60
+  __TEXT.__objc_methlist: 0x644
   __TEXT.__const: 0x269
-  __TEXT.__gcc_except_tab: 0x620
-  __TEXT.__cstring: 0x2eec
-  __TEXT.__objc_methname: 0x2e0a
-  __TEXT.__oslogstring: 0xbd7
+  __TEXT.__gcc_except_tab: 0x528
+  __TEXT.__cstring: 0x2f9c
+  __TEXT.__objc_methname: 0x2dda
+  __TEXT.__oslogstring: 0xc15
   __TEXT.__objc_classname: 0x84
   __TEXT.__ustring: 0x90
-  __TEXT.__objc_methtype: 0x933
+  __TEXT.__objc_methtype: 0x920
   __TEXT.__dlopen_cstrs: 0xb0
   __TEXT.__unwind_info: 0x6b0
   __DATA_CONST.__auth_got: 0x2e0
-  __DATA_CONST.__got: 0x230
+  __DATA_CONST.__got: 0x2e8
   __DATA_CONST.__auth_ptr: 0x18
   __DATA_CONST.__const: 0xdb0
   __DATA_CONST.__cfstring: 0x15a0

   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x18
-  __DATA_CONST.__objc_intobj: 0x4f8
+  __DATA_CONST.__objc_intobj: 0x420
   __DATA_CONST.__objc_arraydata: 0x80
   __DATA_CONST.__objc_dictobj: 0x50
   __DATA_CONST.__objc_arrayobj: 0x30
   __DATA.__objc_const: 0x678
-  __DATA.__objc_selrefs: 0xc38
+  __DATA.__objc_selrefs: 0xc70
   __DATA.__objc_ivar: 0x4c
   __DATA.__objc_data: 0x140
   __DATA.__data: 0x122
-  __DATA.__bss: 0x95
+  __DATA.__bss: 0x98
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit

   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/PrivateFrameworks/EmbeddedOSSupportHost.framework/Versions/A/EmbeddedOSSupportHost
   - /System/Library/PrivateFrameworks/LocalAuthenticationCore.framework/Versions/A/LocalAuthenticationCore
+  - /System/Library/PrivateFrameworks/LocalAuthenticationCredentialServices.framework/Versions/A/LocalAuthenticationCredentialServices
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: D7E400C2-E226-31C6-8ADC-04C0F8FB19C5
-  Functions: 643
-  Symbols:   399
+  UUID: 8B8E0BD8-A201-3FA1-BCB7-85DD61F41F80
+  Functions: 704
+  Symbols:   428
   CStrings:  0
 
Symbols:
+ _ACMContextCredentialGetPropertyEx
+ _LACCredentialBootPassword
+ _LACCredentialExtractablePasscode
+ _LACCredentialExtractablePassword
+ _LACCredentialPasscode
+ _LACCredentialRecoveryData
+ _LACErrorCodeRetryAfterFailure
+ _LACErrorInfoKeyAvailableMechanisms
+ _LACErrorInfoKeyBiometryDatabaseHash
+ _LACErrorInfoKeyBiometryType
+ _LACErrorInfoKeyEnabledBiometryUsers
+ _LACErrorInfoKeyMechanismTree
+ _LACEvaluationRequestPayloadKeyConcurrentEvaluationConfig
+ _LACEventPasscode
+ _LACEventPassphrase
+ _LACEventPassword
+ _LACEventPearl
+ _LACEventPushButton
+ _LACEventPushButtonSecondary
+ _LACEventTouchID
+ _LACEventWatch
+ _LACLogConcurrentEvaluations
+ _LACPolicyDeviceAdminAuthentication
+ _LACPolicyOptionCallerAuditTokenUsage
+ _LACPolicyOptionCheckApplePayEnabled
+ _LACPolicyOptionEventProcessing
+ _LibCall_ACMSecContextCopyCredentialsArrayEx
+ _LibCall_ACMSecCredentialsArrayDelete
+ _LibSer_ContextCredentialGetPropertyEx_Deserialize
+ _LibSer_ContextCredentialGetPropertyEx_GetSize
+ _LibSer_ContextCredentialGetPropertyEx_Serialize
+ _OBJC_CLASS_$_LACAuthenticationUIManagerFactory
+ _OBJC_CLASS_$_LACConcurrentEvaluationConfiguration
+ _OBJC_CLASS_$_LACFlags
+ _OBJC_CLASS_$_MechanismUI_PC
+ _OBJC_CLASS_$_RemoteUIManager
- _LAAvailableMechanisms
- _LABiometryDatabaseHash
- _LAEnabledBiometryUsers
- _LAErrorInfoBiometryType
- _LAMechanismTree
- _OBJC_CLASS_$_LAPasscodeHelper
- _objc_retainAutoreleaseReturnValue

```

## coreauthd

> `/System/Library/Frameworks/LocalAuthentication.framework/Support/coreauthd`

```diff

-2005.80.10.0.0
-  __TEXT.__text: 0x3faa0
-  __TEXT.__auth_stubs: 0xca0
-  __TEXT.__objc_stubs: 0x3be0
-  __TEXT.__objc_methlist: 0x20e4
-  __TEXT.__const: 0x12a8
-  __TEXT.__objc_methname: 0x4fc9
-  __TEXT.__oslogstring: 0x26fb
-  __TEXT.__cstring: 0x4424
-  __TEXT.__objc_classname: 0x83f
-  __TEXT.__objc_methtype: 0x2669
-  __TEXT.__gcc_except_tab: 0x500
+2005.100.186.0.0
+  __TEXT.__text: 0x3f3f0
+  __TEXT.__auth_stubs: 0xc90
+  __TEXT.__objc_stubs: 0x3ce0
+  __TEXT.__objc_methlist: 0x2074
+  __TEXT.__const: 0x1328
+  __TEXT.__objc_methname: 0x4ee9
+  __TEXT.__oslogstring: 0x279e
+  __TEXT.__cstring: 0x4792
+  __TEXT.__objc_classname: 0x84d
+  __TEXT.__objc_methtype: 0x25d8
+  __TEXT.__gcc_except_tab: 0x498
   __TEXT.__dlopen_cstrs: 0x269
-  __TEXT.__info_plist: 0x61b
-  __TEXT.__unwind_info: 0xd98
-  __DATA_CONST.__auth_got: 0x660
-  __DATA_CONST.__got: 0x3b0
+  __TEXT.__info_plist: 0x61c
+  __TEXT.__unwind_info: 0xdd8
+  __DATA_CONST.__auth_got: 0x658
+  __DATA_CONST.__got: 0x4d8
   __DATA_CONST.__auth_ptr: 0x28
-  __DATA_CONST.__const: 0x2728
-  __DATA_CONST.__cfstring: 0x1ac0
+  __DATA_CONST.__const: 0x2708
+  __DATA_CONST.__cfstring: 0x1a40
   __DATA_CONST.__objc_classlist: 0x150
   __DATA_CONST.__objc_protolist: 0x198
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x88
   __DATA_CONST.__objc_superrefs: 0xd0
-  __DATA_CONST.__objc_intobj: 0x390
-  __DATA_CONST.__objc_arraydata: 0x38
+  __DATA_CONST.__objc_intobj: 0x168
+  __DATA_CONST.__objc_arraydata: 0x18
   __DATA_CONST.__objc_arrayobj: 0x30
-  __DATA_CONST.__objc_dictobj: 0x28
-  __DATA.__objc_const: 0x7ee0
-  __DATA.__objc_selrefs: 0x13e0
-  __DATA.__objc_ivar: 0x1f8
+  __DATA.__objc_const: 0x80a8
+  __DATA.__objc_selrefs: 0x1400
+  __DATA.__objc_ivar: 0x1e8
   __DATA.__objc_data: 0xd20
-  __DATA.__data: 0x1a58
+  __DATA.__data: 0x1a60
   __DATA.__bss: 0x240
   __DATA.__common: 0x18
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/Frameworks/LocalAuthentication.framework/Versions/A/LocalAuthentication
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/PrivateFrameworks/LocalAuthenticationCore.framework/Versions/A/LocalAuthenticationCore
+  - /System/Library/PrivateFrameworks/LocalAuthenticationCredentialServices.framework/Versions/A/LocalAuthenticationCredentialServices
   - /System/Library/PrivateFrameworks/MobileKeyBag.framework/Versions/A/MobileKeyBag
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 9B2728B3-8966-3A56-85BF-CC73359D267E
-  Functions: 1431
-  Symbols:   336
+  UUID: 0EA61F51-31F4-3461-B497-8B7B454AA552
+  Functions: 1511
+  Symbols:   371
   CStrings:  0
 
Symbols:
+ _LACEntitlementAHP
+ _LACEntitlementExtractCredential
+ _LACEntitlementNonDisposableContextPool
+ _LACEntitlementSPI
+ _LACEntitlementSoftwareUpdate
+ _LACEntitlementStorage
+ _LACErrorInfoKeyEnabledBiometryUsers
+ _LACEventPasscode
+ _LACEventPearl
+ _LACEventProcessingOptionEntitlementException
+ _LACEventTouchID
+ _LACEventWatch
+ _LACPolicyBiometricUserIdentification
+ _LACPolicyDeviceOwnerAuthentication
+ _LACPolicyDeviceOwnerAuthenticationWithBiometrics
+ _LACPolicyDeviceOwnerAuthenticationWithBiometricsOrCompanion
+ _LACPolicyDeviceOwnerAuthenticationWithCompanion
+ _LACPolicyOptionAHPMode
+ _LACPolicyOptionAuthenticationTitle
+ _LACPolicyOptionBodyText
+ _LACPolicyOptionCallerIconPath
+ _LACPolicyOptionCheckApplePayEnabled
+ _LACPolicyOptionCheckEntitlement
+ _LACPolicyOptionDFRAuthenticationIconPath
+ _LACPolicyOptionEventProcessing
+ _LACPolicyOptionExtractablePassword
+ _LACPolicyOptionMatchForUnlock
+ _LACPolicyOptionNotInteractive
+ _LACPolicyOptionPasscodeTitle
+ _LACPolicyOptionPhysicalButtonTitle
+ _LACPolicySoftwareUpdate
+ _LACResultBiometryKeyBagUnlock
+ _LACResultBiometryLockout
+ _LACResultUserID
+ _LACStorageDomainSecure
+ _OBJC_CLASS_$_LACConcurrentEvaluationHelper
+ _OBJC_CLASS_$_LACInstanceIDGenerator
+ _OBJC_CLASS_$_LACMaxBiometryFailureProcessor
+ _OBJC_CLASS_$_LACMutableXPCClient
+ _OBJC_CLASS_$_LACServiceAdapter
+ _OBJC_CLASS_$_LACServiceManagerBase
+ _OBJC_CLASS_$_LACXPCClient
+ _OBJC_METACLASS_$_LACServiceManagerBase
- _LAEnabledBiometryUsers
- _OBJC_CLASS_$_LABaseServiceManager
- _OBJC_CLASS_$_LACAuditToken
- _OBJC_CLASS_$_LACClientInfoProvider
- _OBJC_CLASS_$_LAServiceAdapter
- _OBJC_CLASS_$_NSConstantDictionary
- _OBJC_METACLASS_$_LABaseServiceManager
- _objc_retainAutoreleaseReturnValue

```

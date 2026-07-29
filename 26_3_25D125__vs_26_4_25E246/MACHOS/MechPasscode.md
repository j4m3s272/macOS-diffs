## MechPasscode

> `/System/Library/Frameworks/LocalAuthentication.framework/Support/MechanismPlugins/MechPasscode.bundle/Contents/MacOS/MechPasscode`

```diff

-2005.80.10.0.0
-  __TEXT.__text: 0x18350
-  __TEXT.__auth_stubs: 0x410
-  __TEXT.__objc_stubs: 0x12e0
-  __TEXT.__objc_methlist: 0x4d0
-  __TEXT.__const: 0x1b9
-  __TEXT.__cstring: 0x23a0
-  __TEXT.__objc_methname: 0x122e
+2005.100.186.0.0
+  __TEXT.__text: 0x18464
+  __TEXT.__auth_stubs: 0x400
+  __TEXT.__objc_stubs: 0x1400
+  __TEXT.__objc_methlist: 0x520
+  __TEXT.__const: 0x1a9
+  __TEXT.__cstring: 0x2450
+  __TEXT.__objc_methname: 0x1372
   __TEXT.__oslogstring: 0x66e
-  __TEXT.__objc_classname: 0xc7
-  __TEXT.__objc_methtype: 0x37e
-  __TEXT.__gcc_except_tab: 0x178
-  __TEXT.__unwind_info: 0x470
-  __DATA_CONST.__auth_got: 0x218
-  __DATA_CONST.__got: 0x120
+  __TEXT.__objc_classname: 0xcf
+  __TEXT.__objc_methtype: 0x39f
+  __TEXT.__gcc_except_tab: 0x210
+  __TEXT.__unwind_info: 0x4e0
+  __DATA_CONST.__auth_got: 0x210
+  __DATA_CONST.__got: 0x208
   __DATA_CONST.__auth_ptr: 0x18
-  __DATA_CONST.__const: 0x380
+  __DATA_CONST.__const: 0x450
   __DATA_CONST.__cfstring: 0x440
   __DATA_CONST.__objc_classlist: 0x30
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x30
-  __DATA_CONST.__objc_intobj: 0xf0
-  __DATA.__objc_const: 0x7f0
-  __DATA.__objc_selrefs: 0x5e8
+  __DATA_CONST.__objc_intobj: 0x30
+  __DATA.__objc_const: 0xb20
+  __DATA.__objc_selrefs: 0x638
   __DATA.__objc_ivar: 0x48
   __DATA.__objc_data: 0x1e0
   __DATA.__data: 0x18a
-  __DATA.__bss: 0x95
+  __DATA.__bss: 0x98
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit

   - /System/Library/Frameworks/LocalAuthentication.framework/Support/SharedUtils.framework/Versions/A/SharedUtils
   - /System/Library/Frameworks/LocalAuthentication.framework/Versions/A/LocalAuthentication
   - /System/Library/PrivateFrameworks/LocalAuthenticationCore.framework/Versions/A/LocalAuthenticationCore
+  - /System/Library/PrivateFrameworks/LocalAuthenticationCredentialServices.framework/Versions/A/LocalAuthenticationCredentialServices
   - /System/Library/PrivateFrameworks/MobileKeyBag.framework/Versions/A/MobileKeyBag
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 4DFDCA1A-2764-3C46-A119-6D90007E3493
-  Functions: 493
-  Symbols:   335
+  UUID: 3D572325-74E8-333C-8133-2BD4F8F44F3E
+  Functions: 567
+  Symbols:   369
   CStrings:  0
 
Symbols:
+ _ACMContextCredentialGetPropertyEx
+ _LACCredentialBootPassword
+ _LACCredentialPassphrase
+ _LACCredentialRecoveryData
+ _LACErrorCodeAuthenticationFailed
+ _LACErrorCodeDoublePressRequired
+ _LACErrorCodeInternal
+ _LACErrorCodeSystemCancel
+ _LACErrorCodeUserCancel
+ _LACErrorSubcodeClamshellClosed
+ _LACErrorSubcodeCredentialExpired
+ _LACEvaluationRequestPayloadKeyDTOEnvironment
+ _LACEvaluationRequestPayloadKeySecureIntentRequested
+ _LACEventDFRConfirmation
+ _LACEventParamPasscodeVerified
+ _LACEventPassphrase
+ _LACEventPassword
+ _LACEventPushButton
+ _LACEventSecureIntent
+ _LACPolicyAccessoryAuthorization
+ _LACPolicyOptionAccessoryUID
+ _LACPolicyOptionMaxPasscodeFailures
+ _LACPolicyOptionSharedValidity
+ _LACPolicyOptionSkipDoublePress
+ _LACResultEnteredPassphrase
+ _LACResultPassedPasscode
+ _LACResultPushButtonPressed
+ _LACResultSecondaryPushButtonPressed
+ _LibCall_ACMSecContextCopyCredentialsArrayEx
+ _LibCall_ACMSecCredentialsArrayDelete
+ _LibSer_ContextCredentialGetPropertyEx_Deserialize
+ _LibSer_ContextCredentialGetPropertyEx_GetSize
+ _LibSer_ContextCredentialGetPropertyEx_Serialize
+ _OBJC_CLASS_$_LACError
+ _OBJC_CLASS_$_LACFlags
+ _OBJC_CLASS_$_LACMutableEvaluationEventValuePasscodeStatus
- _OBJC_CLASS_$_LAPasscodeHelper
- _objc_retainAutoreleaseReturnValue

```

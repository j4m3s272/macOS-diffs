## ClassroomKit

> `/System/Library/PrivateFrameworks/ClassroomKit.framework/Versions/A/ClassroomKit`

```diff

-119.0.0.0.0
-  __TEXT.__text: 0xc51b0
+121.61.5.0.0
+  __TEXT.__text: 0xc47fc
   __TEXT.__auth_stubs: 0xdd0
-  __TEXT.__objc_methlist: 0x129a4
+  __TEXT.__objc_methlist: 0x12824
   __TEXT.__const: 0x158
-  __TEXT.__cstring: 0x88a9
-  __TEXT.__oslogstring: 0x44ba
+  __TEXT.__cstring: 0x8898
+  __TEXT.__oslogstring: 0x45ac
   __TEXT.__gcc_except_tab: 0x6e8
   __TEXT.__ustring: 0x37e
-  __TEXT.__unwind_info: 0x38f8
-  __TEXT.__objc_classname: 0x439a
-  __TEXT.__objc_methname: 0x2306a
-  __TEXT.__objc_methtype: 0x5c07
-  __TEXT.__objc_stubs: 0x15c20
+  __TEXT.__unwind_info: 0x38c0
+  __TEXT.__objc_classname: 0x42e3
+  __TEXT.__objc_methname: 0x23034
+  __TEXT.__objc_methtype: 0x5c5f
+  __TEXT.__objc_stubs: 0x15b60
   __DATA_CONST.__got: 0x1228
   __DATA_CONST.__const: 0xe00
-  __DATA_CONST.__objc_classlist: 0xee8
+  __DATA_CONST.__objc_classlist: 0xec8
   __DATA_CONST.__objc_catlist: 0xd0
   __DATA_CONST.__objc_protolist: 0x448
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6e30
+  __DATA_CONST.__objc_selrefs: 0x6e00
   __DATA_CONST.__objc_protorefs: 0x68
-  __DATA_CONST.__objc_superrefs: 0xbd0
+  __DATA_CONST.__objc_superrefs: 0xbb0
   __DATA_CONST.__objc_arraydata: 0x2a0
   __AUTH_CONST.__auth_got: 0x6f8
+  __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x36f0
-  __AUTH_CONST.__cfstring: 0x8ea0
-  __AUTH_CONST.__objc_const: 0x263a8
+  __AUTH_CONST.__cfstring: 0x8e20
+  __AUTH_CONST.__objc_const: 0x26018
   __AUTH_CONST.__objc_dictobj: 0x398
   __AUTH_CONST.__objc_intobj: 0x2a0
   __AUTH_CONST.__objc_arrayobj: 0x48
-  __AUTH.__objc_data: 0x6860
-  __DATA.__objc_ivar: 0x1224
+  __AUTH.__objc_data: 0x6720
+  __DATA.__objc_ivar: 0x1208
   __DATA.__data: 0x3380
   __DATA.__bss: 0x160
   __DATA_DIRTY.__objc_data: 0x2cb0

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libarchive.2.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: C1B248CA-8DA8-3FE3-A4AB-C14AECB879DD
-  Functions: 6290
-  Symbols:   16098
+  UUID: CB36E8F1-6A62-32ED-8854-E30F88AC5A0A
+  Functions: 6261
+  Symbols:   16025
   CStrings:  0
 
Symbols:
+ -[CRKClassroomLockScreenMonitor_macOS classroomLockScreenWantsToDismiss]
+ -[CRKClassroomLockScreenMonitor_macOS isClassroomLockScreenActivated]
+ -[CRKClassroomLockScreenMonitor_macOS setClassroomLockScreenActivated:]
+ -[CRKClassroomLockScreenMonitor_macOS setClassroomLockScreenWantsToDismiss:]
+ OBJC_IVAR_$_CRKClassroomLockScreenMonitor_macOS._classroomLockScreenActivated
+ OBJC_IVAR_$_CRKClassroomLockScreenMonitor_macOS._classroomLockScreenWantsToDismiss
+ ___chkstk_darwin
+ __block_literal_global.133
+ __block_literal_global.249
- +[CRKIdentityServiceMockingRequest supportsSecureCoding]
- +[CRKIdentitySharingRequestCertificateRequest supportsSecureCoding]
- +[CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest supportsSecureCoding]
- +[CRKIdentitySharingSendCertificateRequest supportsSecureCoding]
- -[CRKIdentityServiceMockingRequest encodeWithCoder:]
- -[CRKIdentityServiceMockingRequest initWithCoder:]
- -[CRKIdentityServiceMockingRequest setShouldDisable:]
- -[CRKIdentityServiceMockingRequest shouldDisable]
- -[CRKIdentitySharingRequestCertificateRequest .cxx_destruct]
- -[CRKIdentitySharingRequestCertificateRequest encodeWithCoder:]
- -[CRKIdentitySharingRequestCertificateRequest initWithCoder:]
- -[CRKIdentitySharingRequestCertificateRequest recipient]
- -[CRKIdentitySharingRequestCertificateRequest setRecipient:]
- -[CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest .cxx_destruct]
- -[CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest activeCertificateData]
- -[CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest advertisingIdentifier]
- -[CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest encodeWithCoder:]
- -[CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest initWithCoder:]
- -[CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest recipients]
- -[CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest setActiveCertificateData:]
- -[CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest setAdvertisingIdentifier:]
- -[CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest setRecipients:]
- -[CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest setStagedCertificateData:]
- -[CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest stagedCertificateData]
- -[CRKIdentitySharingSendCertificateRequest .cxx_destruct]
- -[CRKIdentitySharingSendCertificateRequest activeCertificateData]
- -[CRKIdentitySharingSendCertificateRequest encodeWithCoder:]
- -[CRKIdentitySharingSendCertificateRequest initWithCoder:]
- -[CRKIdentitySharingSendCertificateRequest recipients]
- -[CRKIdentitySharingSendCertificateRequest setActiveCertificateData:]
- -[CRKIdentitySharingSendCertificateRequest setRecipients:]
- -[CRKIdentitySharingSendCertificateRequest setStagedCertificateData:]
- -[CRKIdentitySharingSendCertificateRequest stagedCertificateData]
- OBJC_IVAR_$_CRKIdentityServiceMockingRequest._shouldDisable
- OBJC_IVAR_$_CRKIdentitySharingRequestCertificateRequest._recipient
- OBJC_IVAR_$_CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest._activeCertificateData
- OBJC_IVAR_$_CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest._advertisingIdentifier
- OBJC_IVAR_$_CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest._recipients
- OBJC_IVAR_$_CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest._stagedCertificateData
- OBJC_IVAR_$_CRKIdentitySharingSendCertificateRequest._activeCertificateData
- OBJC_IVAR_$_CRKIdentitySharingSendCertificateRequest._recipients
- OBJC_IVAR_$_CRKIdentitySharingSendCertificateRequest._stagedCertificateData
- _OBJC_CLASS_$_CRKIdentityServiceMockingRequest
- _OBJC_CLASS_$_CRKIdentitySharingRequestCertificateRequest
- _OBJC_CLASS_$_CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest
- _OBJC_CLASS_$_CRKIdentitySharingSendCertificateRequest
- _OBJC_METACLASS_$_CRKIdentityServiceMockingRequest
- _OBJC_METACLASS_$_CRKIdentitySharingRequestCertificateRequest
- _OBJC_METACLASS_$_CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest
- _OBJC_METACLASS_$_CRKIdentitySharingSendCertificateRequest
- __OBJC_$_CLASS_METHODS_CRKIdentityServiceMockingRequest
- __OBJC_$_CLASS_METHODS_CRKIdentitySharingRequestCertificateRequest
- __OBJC_$_CLASS_METHODS_CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest
- __OBJC_$_CLASS_METHODS_CRKIdentitySharingSendCertificateRequest
- __OBJC_$_INSTANCE_METHODS_CRKIdentityServiceMockingRequest
- __OBJC_$_INSTANCE_METHODS_CRKIdentitySharingRequestCertificateRequest
- __OBJC_$_INSTANCE_METHODS_CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest
- __OBJC_$_INSTANCE_METHODS_CRKIdentitySharingSendCertificateRequest
- __OBJC_$_INSTANCE_VARIABLES_CRKIdentityServiceMockingRequest
- __OBJC_$_INSTANCE_VARIABLES_CRKIdentitySharingRequestCertificateRequest
- __OBJC_$_INSTANCE_VARIABLES_CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest
- __OBJC_$_INSTANCE_VARIABLES_CRKIdentitySharingSendCertificateRequest
- __OBJC_$_PROP_LIST_CRKIdentityServiceMockingRequest
- __OBJC_$_PROP_LIST_CRKIdentitySharingRequestCertificateRequest
- __OBJC_$_PROP_LIST_CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest
- __OBJC_$_PROP_LIST_CRKIdentitySharingSendCertificateRequest
- __OBJC_CLASS_RO_$_CRKIdentityServiceMockingRequest
- __OBJC_CLASS_RO_$_CRKIdentitySharingRequestCertificateRequest
- __OBJC_CLASS_RO_$_CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest
- __OBJC_CLASS_RO_$_CRKIdentitySharingSendCertificateRequest
- __OBJC_METACLASS_RO_$_CRKIdentityServiceMockingRequest
- __OBJC_METACLASS_RO_$_CRKIdentitySharingRequestCertificateRequest
- __OBJC_METACLASS_RO_$_CRKIdentitySharingSendAdvertisingIdentifierAndCertificateRequest
- __OBJC_METACLASS_RO_$_CRKIdentitySharingSendCertificateRequest
- __block_literal_global.132
- __block_literal_global.246
- _objc_msgSend$activeCertificateData
- _objc_msgSend$advertisingIdentifier
- _objc_msgSend$recipient
- _objc_msgSend$recipients
- _objc_msgSend$shouldDisable
- _objc_msgSend$stagedCertificateData

```

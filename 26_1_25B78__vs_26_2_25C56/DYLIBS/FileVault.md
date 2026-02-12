## FileVault

> `/System/Library/PrivateFrameworks/FileVault.framework/Versions/A/FileVault`

```diff

-8.40.1.0.0
-  __TEXT.__text: 0x3236c
-  __TEXT.__auth_stubs: 0x10a0
+14.61.1.0.0
+  __TEXT.__text: 0x3bbe8
+  __TEXT.__auth_stubs: 0x13b0
   __TEXT.__objc_methlist: 0x4c
-  __TEXT.__const: 0x15d1
-  __TEXT.__cstring: 0x2667
-  __TEXT.__swift5_typeref: 0x76b
-  __TEXT.__swift5_fieldmd: 0x990
-  __TEXT.__constg_swiftt: 0x6c0
+  __TEXT.__const: 0x1a81
+  __TEXT.__cstring: 0x2847
+  __TEXT.__swift5_typeref: 0x8d7
+  __TEXT.__swift5_fieldmd: 0xaa4
+  __TEXT.__constg_swiftt: 0x858
   __TEXT.__swift5_builtin: 0x64
-  __TEXT.__swift5_reflstr: 0xb2b
-  __TEXT.__swift5_assocty: 0x60
-  __TEXT.__swift5_protos: 0x28
-  __TEXT.__swift5_proto: 0x94
-  __TEXT.__swift5_types: 0x78
-  __TEXT.__swift5_capture: 0x168
-  __TEXT.__oslogstring: 0xc14
+  __TEXT.__swift5_reflstr: 0xc6b
+  __TEXT.__swift5_assocty: 0x90
+  __TEXT.__swift5_protos: 0x2c
+  __TEXT.__swift5_proto: 0xc8
+  __TEXT.__swift5_types: 0x90
+  __TEXT.__swift5_capture: 0x194
+  __TEXT.__oslogstring: 0xfb5
   __TEXT.__swift5_mpenum: 0x30
-  __TEXT.__swift_as_entry: 0x4
-  __TEXT.__swift_as_ret: 0x4
-  __TEXT.__unwind_info: 0x8f0
-  __TEXT.__eh_frame: 0xb60
-  __TEXT.__objc_methname: 0x5bc
-  __DATA_CONST.__got: 0x218
-  __DATA_CONST.__const: 0xa0
-  __DATA_CONST.__objc_classlist: 0x28
+  __TEXT.__swift_as_entry: 0xc
+  __TEXT.__swift_as_ret: 0x10
+  __TEXT.__unwind_info: 0xab8
+  __TEXT.__eh_frame: 0xe68
+  __TEXT.__objc_methname: 0x6bb
+  __DATA_CONST.__got: 0x270
+  __DATA_CONST.__const: 0xf0
+  __DATA_CONST.__objc_classlist: 0x30
   __DATA_CONST.__objc_protolist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1c0
+  __DATA_CONST.__objc_selrefs: 0x200
   __DATA_CONST.__objc_protorefs: 0x8
-  __AUTH_CONST.__auth_got: 0x850
-  __AUTH_CONST.__auth_ptr: 0x2d8
-  __AUTH_CONST.__const: 0x1020
+  __AUTH_CONST.__auth_got: 0x9d8
+  __AUTH_CONST.__auth_ptr: 0x320
+  __AUTH_CONST.__const: 0x1448
   __AUTH_CONST.__cfstring: 0x60
-  __AUTH_CONST.__objc_const: 0x600
+  __AUTH_CONST.__objc_const: 0x6b8
   __AUTH.__objc_data: 0x120
-  __AUTH.__data: 0x5a0
-  __DATA.__data: 0x3da
-  __DATA.__bss: 0xda5
+  __AUTH.__data: 0x660
+  __DATA.__data: 0x4c2
+  __DATA.__bss: 0x13a5
   __DATA.__common: 0x50
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/Frameworks/OpenDirectory.framework/Versions/A/OpenDirectory
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
+  - /System/Library/PrivateFrameworks/APFS.framework/Versions/A/APFS
   - /System/Library/PrivateFrameworks/ConfigurationProfiles.framework/Versions/A/ConfigurationProfiles
   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /System/Library/PrivateFrameworks/DiskManagement.framework/Versions/A/DiskManagement
+  - /System/Library/PrivateFrameworks/FeatureFlags.framework/Versions/A/FeatureFlags
+  - /System/Library/PrivateFrameworks/ProtectedCloudStorage.framework/Versions/A/ProtectedCloudStorage
   - /System/Library/PrivateFrameworks/SafariFoundation.framework/Versions/A/SafariFoundation
   - /System/Library/PrivateFrameworks/SystemAdministration.framework/Versions/A/SystemAdministration
   - /System/Library/PrivateFrameworks/login.framework/Versions/A/login

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 7D9E4011-239E-371B-A9A8-B4C717A0E39B
-  Functions: 945
-  Symbols:   825
+  UUID: 90FC3F24-F75D-361B-AF18-9F2FF85918E5
+  Functions: 1110
+  Symbols:   889
   CStrings:  0
 
Symbols:
+ _ACAccountTypeIdentifierAppleAccount
+ _APFSVolumeListCFUUIDsOfUnlockRecords
+ _CFUUIDGetUUIDBytes
+ _OBJC_CLASS_$_ACAccount
+ _OBJC_CLASS_$_ADMLoginPrefs
+ _OBJC_CLASS_$_NSArray
+ _PCSIdentitySetCopyCurrentIdentityWithError
+ _PCSIdentitySetCreate
+ _SecTaskCopyValueForEntitlement
+ _SecTaskCreateFromSelf
+ __DATA__TtC9FileVaultP33_326C292E89B588981D7D1D2990322C6017SendableACAccount
+ __IVARS__TtC9FileVaultP33_326C292E89B588981D7D1D2990322C6017SendableACAccount
+ __METACLASS_DATA__TtC9FileVaultP33_326C292E89B588981D7D1D2990322C6017SendableACAccount
+ ___swift_allocate_boxed_opaque_existential_1Tm
+ ___swift_memcpy192_8
+ ___swift_project_boxed_opaque_existential_1Tm
+ _associated conformance 9FileVault0aB8FeaturesOSHAASQ
+ _associated conformance 9FileVault0aB8FeaturesOs12CaseIterableAA8AllCasessADP_Sl
+ _associated conformance 9FileVault13PasscodeErrorOSHAASQ
+ _associated conformance So9CFUUIDRefa14CoreFoundation9_CFObjectSCSH
+ _associated conformance So9CFUUIDRefaSHSCSQ
+ _getuid
+ _kCFPreferencesCurrentUser
+ _malloc
+ _swift_arrayInitWithTakeBackToFront
+ _swift_arrayInitWithTakeFrontToBack
+ _swift_continuation_await
+ _swift_continuation_init
+ _swift_coroFrameAlloc
+ _swift_dynamicCastObjCClassUnconditional
+ _swift_getErrorValue
+ _swift_stdlib_isStackAllocationSafe
+ _swift_task_create
+ _symbolic $s9FileVault20FeatureFlagsProtocolP
+ _symbolic SS_ypSgt
+ _symbolic SaySo9ACAccountCGSg
+ _symbolic Say_____G 9FileVault0aB8FeaturesO
+ _symbolic ScA_pSg
+ _symbolic ScCySaySo9ACAccountCGSg______pG s5ErrorP
+ _symbolic ScCySo13ACAccountTypeCSg______pG s5ErrorP
+ _symbolic ScPSg
+ _symbolic So13ACAccountTypeCSg
+ _symbolic So9ACAccountCSg
+ _symbolic _____ 9FileVault0aB8FeaturesO
+ _symbolic _____ 9FileVault13PasscodeErrorO
+ _symbolic _____ 9FileVault17SendableACAccount33_326C292E89B588981D7D1D2990322C60LLC
+ _symbolic _____ 9FileVault19FeatureFlagsManagerV
+ _symbolic _____ 9FileVault22SendableACAccountStore33_326C292E89B588981D7D1D2990322C60LLV
+ _symbolic ______p 9FileVault20FeatureFlagsProtocolP
+ _symbolic _____ySS_ypSgtG s23_ContiguousArrayStorageC
+ _symbolic _____ySSypSgG s18_DictionaryStorageC
+ _symbolic _____ySbG 9FileVault12CFPreferenceV
+ _symbolic _____ySiG 9FileVault12CFPreferenceV
+ _symbolic _____y_____G s11_SetStorageC So9CFUUIDRefa
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 10Foundation4UUIDV
+ _symbolic _____y______G Sh5IndexV So9CFUUIDRefa
+ block_copy_helper.18
+ block_copy_helper.25
+ block_descriptor.20
+ block_descriptor.27
+ block_destroy_helper.19
+ block_destroy_helper.26
+ get_type_metadata 15Synchronization6AtomicVySbG.4
- ___swift_allocate_boxed_opaque_existential_1
- get_type_metadata 15Synchronization6AtomicVySbG.3

```

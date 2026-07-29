## InstallCoordination

> `/System/Library/PrivateFrameworks/InstallCoordination.framework/Versions/A/InstallCoordination`

```diff

-784.80.4.0.0
-  __TEXT.__text: 0x61020
-  __TEXT.__auth_stubs: 0x8e0
-  __TEXT.__objc_methlist: 0x4150
-  __TEXT.__const: 0xe8
-  __TEXT.__cstring: 0x17536
-  __TEXT.__gcc_except_tab: 0x1ac0
+787.100.22.0.0
+  __TEXT.__text: 0x64398
+  __TEXT.__auth_stubs: 0x930
+  __TEXT.__objc_methlist: 0x43a8
+  __TEXT.__const: 0xc0
+  __TEXT.__cstring: 0x178ef
+  __TEXT.__gcc_except_tab: 0x1af8
   __TEXT.__oslogstring: 0x195
   __TEXT.__ustring: 0x4
-  __TEXT.__unwind_info: 0x15c0
-  __TEXT.__objc_classname: 0x9a0
-  __TEXT.__objc_methname: 0xac91
-  __TEXT.__objc_methtype: 0x22ce
-  __TEXT.__objc_stubs: 0x5fa0
+  __TEXT.__unwind_info: 0x16e0
+  __TEXT.__objc_classname: 0xa7c
+  __TEXT.__objc_methname: 0xb16c
+  __TEXT.__objc_methtype: 0x23fe
+  __TEXT.__objc_stubs: 0x6160
   __DATA_CONST.__got: 0x138
-  __DATA_CONST.__const: 0x810
-  __DATA_CONST.__objc_classlist: 0x198
+  __DATA_CONST.__const: 0x828
+  __DATA_CONST.__objc_classlist: 0x1b8
   __DATA_CONST.__objc_catlist: 0x18
-  __DATA_CONST.__objc_protolist: 0xf8
+  __DATA_CONST.__objc_protolist: 0x108
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2060
-  __AUTH_CONST.__auth_got: 0x480
+  __DATA_CONST.__objc_selrefs: 0x2128
+  __AUTH_CONST.__auth_got: 0x4a8
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x1860
-  __AUTH_CONST.__cfstring: 0x58c0
-  __AUTH_CONST.__objc_const: 0xb560
-  __AUTH.__objc_data: 0x190
+  __AUTH_CONST.__const: 0x1920
+  __AUTH_CONST.__cfstring: 0x5960
+  __AUTH_CONST.__objc_const: 0xc0b0
+  __AUTH.__objc_data: 0x280
   __DATA.__objc_protorefs: 0x18
-  __DATA.__objc_classrefs: 0x300
-  __DATA.__objc_superrefs: 0x130
-  __DATA.__objc_ivar: 0x214
-  __DATA.__data: 0xba8
-  __DATA.__bss: 0x90
-  __DATA_DIRTY.__objc_data: 0xe60
+  __DATA.__objc_classrefs: 0x310
+  __DATA.__objc_superrefs: 0x138
+  __DATA.__objc_ivar: 0x220
+  __DATA.__data: 0xc68
+  __DATA.__bss: 0xa0
+  __DATA_DIRTY.__objc_data: 0xeb0
   __DATA_DIRTY.__data: 0x8
   __DATA_DIRTY.__bss: 0x38
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: AE302A57-EA07-3FFC-8646-556A1085DB0E
-  Functions: 1644
-  Symbols:   4149
+  UUID: 2CB7344E-0AB9-379D-9932-69474F7C4A46
+  Functions: 1702
+  Symbols:   4297
   CStrings:  0
 
Symbols:
+ +[IXAppInstallCoordinator(IXRootContentRegistration) registerRootContentForBundles:options:completion:]
+ +[IXAppInstallCoordinator(IXRootContentRegistration) registerRootContentForBundles:options:error:]
+ +[IXAppInstallCoordinator(IXRootContentRegistration) unregisterRootContentForBundles:options:completion:]
+ +[IXAppInstallCoordinator(IXRootContentRegistration) unregisterRootContentForBundles:options:error:]
+ +[IXAppInstallCoordinator(IXTesting) fetchDuplicatedClassInfoWithError:]
+ +[IXFeatureFlags osAppMigrationEnabled]
+ +[IXFeatureFlags scheduledUpdatesEnabled]
+ +[IXRootContentOperationOptions supportsSecureCoding]
+ +[IXUpdatingDemotedAppInstallCoordinator intent]
+ -[IXLSApplicationRecordEnumerator _enumerateApplicationRecordsOnModuleAtURL:enumeratorBlock:error:]
+ -[IXLSApplicationRecordEnumerator bundleIDsForModuleAtURL:error:]
+ -[IXLSApplicationRecordEnumerator bundleURLsForModuleAtURL:error:]
+ -[IXRootContentOperationOptions copyWithZone:]
+ -[IXRootContentOperationOptions deferUntilNextBoot]
+ -[IXRootContentOperationOptions description]
+ -[IXRootContentOperationOptions encodeWithCoder:]
+ -[IXRootContentOperationOptions hash]
+ -[IXRootContentOperationOptions initWithCoder:]
+ -[IXRootContentOperationOptions init]
+ -[IXRootContentOperationOptions isEqual:]
+ -[IXRootContentOperationOptions setDeferUntilNextBoot:]
+ -[IXTerminationAssertion acquireWithCompletion:]
+ -[IXTerminationAssertion acquireWithError:]
+ -[IXTerminationAssertion acquisitionBlock]
+ -[IXTerminationAssertion initWithBundleID:description:terminationResistance:]
+ -[IXTerminationAssertion initWithBundleID:description:terminationResistance:allowLaunchPredicate:]
+ -[IXTerminationAssertion initWithBundleID:description:terminationResistance:allowLaunchPredicate:creationBlock:]
+ -[IXTerminationAssertion initWithBundleIDs:description:terminationResistance:]
+ -[IXTerminationAssertion initWithBundleIDs:description:terminationResistance:allowLaunchPredicate:]
+ -[IXTerminationAssertion initWithBundleIDs:description:terminationResistance:allowLaunchPredicate:creationBlock:]
+ -[IXTerminationAssertion isEqual:]
+ -[IXTerminationAssertion setAcquisitionBlock:]
+ -[IXTerminationAssertion setTerminationAssertion:]
+ -[IXTerminationAssertion terminationAssertion]
+ -[IXUnregisterOSModuleToken applicationEnumerator]
+ -[IXUnregisterOSModuleToken initWithModuleURL:options:applicationEnumerator:terminationAssertionCreationBlock:]
+ -[IXUnregisterOSModuleToken setApplicationEnumerator:]
+ -[IXUnregisterOSModuleToken setTerminationAssertionCreationBlock:]
+ -[IXUnregisterOSModuleToken terminationAssertionCreationBlock]
+ -[IXUpdatingDemotedAppInstallCoordinator validInstallTypes]
+ GCC_except_table461
+ GCC_except_table6
+ OBJC_IVAR_$_IXRootContentOperationOptions._deferUntilNextBoot
+ OBJC_IVAR_$_IXTerminationAssertion._acquisitionBlock
+ OBJC_IVAR_$_IXTerminationAssertion._terminationAssertion
+ OBJC_IVAR_$_IXUnregisterOSModuleToken._applicationEnumerator
+ OBJC_IVAR_$_IXUnregisterOSModuleToken._terminationAssertionCreationBlock
+ _IXAppURLFromExtractedPayloadDir
+ _IXCopyAppRemovabilityDictionary
+ _IXCopyDuplicatedClassInfo
+ _IXCopyLegacyRemovabilityStorageURL
+ _IXCopyRemovabilityStorageWithoutChangeClockURL
+ _IXCopySerializedAppRemovabilityData
+ _IXCopySerializedAppRemovabilityDataWithoutChangeClock
+ _IXLoadInfoPlistFromBundle
+ _IXLoadInfoPlistFromBundleAtURL
+ _IXSetLegacyRemovabilityStorageURLOverride
+ _IXSetRemovabilityStorageWithoutChangeClockURLOverride
+ _NSHashGet
+ _NSHashInsertKnownAbsent
+ _OBJC_CLASS_$_IXFeatureFlags
+ _OBJC_CLASS_$_IXLSApplicationRecordEnumerator
+ _OBJC_CLASS_$_IXRootContentOperationOptions
+ _OBJC_CLASS_$_IXUpdatingDemotedAppInstallCoordinator
+ _OBJC_METACLASS_$_IXFeatureFlags
+ _OBJC_METACLASS_$_IXLSApplicationRecordEnumerator
+ _OBJC_METACLASS_$_IXRootContentOperationOptions
+ _OBJC_METACLASS_$_IXUpdatingDemotedAppInstallCoordinator
+ __32-[IXAppInstallCoordinator error]_block_invoke.360
+ __39-[IXAppInstallCoordinator setObserver:]_block_invoke.389
+ __39-[IXAppInstallCoordinator setObserver:]_block_invoke_2.391
+ __47-[IXAppInstallCoordinator setImportance:error:]_block_invoke.240
+ __48-[IXAppInstallCoordinator errorSourceIdentifier]_block_invoke.368
+ __48-[IXAppInstallCoordinator hasPlaceholderPromise]_block_invoke.194
+ __55-[IXAppInstallCoordinator setPlaceholderPromise:error:]_block_invoke.175
+ __56-[IXAppInstallCoordinator cancelForReason:client:error:]_block_invoke.153
+ __56-[IXAppInstallCoordinator cancelForReason:client:error:]_block_invoke.156
+ __58+[IXAppInstallCoordinator(IXTesting) killDaemonForTesting]_block_invoke.800
+ __58+[IXAppInstallCoordinator(IXTesting) killDaemonForTesting]_block_invoke_2.801
+ __84+[IXAppInstallCoordinator _asynchronouslyEnumerateCoordinatorsForIntent:usingBlock:]_block_invoke.56
+ __84+[IXAppInstallCoordinator _asynchronouslyEnumerateCoordinatorsForIntent:usingBlock:]_block_invoke.63
+ __84+[IXAppInstallCoordinator _asynchronouslyEnumerateCoordinatorsForIntent:usingBlock:]_block_invoke_2.57
+ __84+[IXAppInstallCoordinator _asynchronouslyEnumerateCoordinatorsForIntent:usingBlock:]_block_invoke_2.68
+ __84+[IXAppInstallCoordinator _asynchronouslyEnumerateCoordinatorsForIntent:usingBlock:]_block_invoke_3.58
+ __84+[IXAppInstallCoordinator _asynchronouslyEnumerateCoordinatorsForIntent:usingBlock:]_block_invoke_3.73
+ __89+[IXAppInstallCoordinator _synchronouslyEnumerateCoordinatorsForIntent:error:usingBlock:]_block_invoke.94
+ __Block_byref_object_copy_.61
+ __Block_byref_object_dispose_.62
+ __CopyRemovabilityData
+ __CreateTerminationAssertionWithPredicate
+ __ExtractObjectsFromDeserializedRemovabilityPlist
+ __IXCreateError
+ __IXCreateErrorV
+ __OBJC_$_CLASS_METHODS_IXAppInstallCoordinator(IXTesting|IXPersonaBasedMultiUser|IXDiskImageMounter|IXRootContentRegistration|IXSimpleInstaller|IXSimpleInstallerPrivate|IXOSModuleRegistration|IXDemoteToPlaceholder|IXDemoteToPlaceholderTesting)
+ __OBJC_$_CLASS_METHODS_IXFeatureFlags
+ __OBJC_$_CLASS_METHODS_IXRootContentOperationOptions
+ __OBJC_$_CLASS_METHODS_IXUpdatingDemotedAppInstallCoordinator
+ __OBJC_$_CLASS_PROP_LIST_IXFeatureFlags
+ __OBJC_$_CLASS_PROP_LIST_IXRootContentOperationOptions
+ __OBJC_$_INSTANCE_METHODS_IXLSApplicationRecordEnumerator
+ __OBJC_$_INSTANCE_METHODS_IXRootContentOperationOptions
+ __OBJC_$_INSTANCE_METHODS_IXUpdatingDemotedAppInstallCoordinator
+ __OBJC_$_INSTANCE_VARIABLES_IXRootContentOperationOptions
+ __OBJC_$_PROP_LIST_IXLSApplicationRecordEnumerator
+ __OBJC_$_PROP_LIST_IXRootContentOperationOptions
+ __OBJC_$_PROP_LIST_IXUpdatingDemotedAppInstallCoordinator
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_IXApplicationRecordEnumeratorProtocol
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_IXTerminationAssertionWrapperProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_IXApplicationRecordEnumeratorProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_IXTerminationAssertionWrapperProtocol
+ __OBJC_$_PROTOCOL_REFS_IXApplicationRecordEnumeratorProtocol
+ __OBJC_$_PROTOCOL_REFS_IXTerminationAssertionWrapperProtocol
+ __OBJC_CLASS_PROTOCOLS_$_IXLSApplicationRecordEnumerator
+ __OBJC_CLASS_PROTOCOLS_$_IXRootContentOperationOptions
+ __OBJC_CLASS_PROTOCOLS_$_IXUpdatingDemotedAppInstallCoordinator
+ __OBJC_CLASS_RO_$_IXFeatureFlags
+ __OBJC_CLASS_RO_$_IXLSApplicationRecordEnumerator
+ __OBJC_CLASS_RO_$_IXRootContentOperationOptions
+ __OBJC_CLASS_RO_$_IXUpdatingDemotedAppInstallCoordinator
+ __OBJC_LABEL_PROTOCOL_$_IXApplicationRecordEnumeratorProtocol
+ __OBJC_LABEL_PROTOCOL_$_IXTerminationAssertionWrapperProtocol
+ __OBJC_METACLASS_RO_$_IXFeatureFlags
+ __OBJC_METACLASS_RO_$_IXLSApplicationRecordEnumerator
+ __OBJC_METACLASS_RO_$_IXRootContentOperationOptions
+ __OBJC_METACLASS_RO_$_IXUpdatingDemotedAppInstallCoordinator
+ __OBJC_PROTOCOL_$_IXApplicationRecordEnumeratorProtocol
+ __OBJC_PROTOCOL_$_IXTerminationAssertionWrapperProtocol
+ __StringFromClassName
+ ___43-[IXTerminationAssertion acquireWithError:]_block_invoke
+ ___48-[IXTerminationAssertion acquireWithCompletion:]_block_invoke
+ ___65-[IXLSApplicationRecordEnumerator bundleIDsForModuleAtURL:error:]_block_invoke
+ ___66-[IXLSApplicationRecordEnumerator bundleURLsForModuleAtURL:error:]_block_invoke
+ ___72+[IXAppInstallCoordinator(IXTesting) fetchDuplicatedClassInfoWithError:]_block_invoke
+ ___72+[IXAppInstallCoordinator(IXTesting) fetchDuplicatedClassInfoWithError:]_block_invoke_2
+ ___IXCopySerializedAppRemovabilityDataWithoutChangeClock_block_invoke
+ ___IXCopySerializedAppRemovabilityData_block_invoke
+ ____LegacyRemovabilityPListToMetadata_block_invoke
+ ____RemovabilityPListWithoutChangeClockToMetadata_block_invoke
+ ___block_descriptor_40_e8_32s_e15_v32?0816^B24l
+ ___block_descriptor_40_e8_32s_e29_v16?0"LSApplicationRecord"8l
+ ___block_descriptor_40_e8_32s_e69_v32?0"IXApplicationIdentity"8"IXAppRemovabilityMetadataList"16^B24l
+ ___block_descriptor_48_e8_32r40r_e34_v24?0"NSDictionary"8"NSError"16l
+ __block_literal_global.106
+ __block_literal_global.111
+ __block_literal_global.803
+ __block_literal_global.812
+ __block_literal_global.814
+ __os_feature_enabled_impl
+ __sLegacyRemovabilityStorageURLOverride
+ __sRemovabilityStorageURLWithoutChangeClockOverride
+ _class_getImageName
+ _objc_copyClassList
+ _objc_msgSend$_enumerateApplicationRecordsOnModuleAtURL:enumeratorBlock:error:
+ _objc_msgSend$_remote_fetchDuplicatedClassInfo:
+ _objc_msgSend$acquireWithCompletion:
+ _objc_msgSend$acquisitionBlock
+ _objc_msgSend$applicationEnumerator
+ _objc_msgSend$bundleIDsForModuleAtURL:error:
+ _objc_msgSend$deferUntilNextBoot
+ _objc_msgSend$initWithBundleID:description:terminationResistance:allowLaunchPredicate:creationBlock:
+ _objc_msgSend$initWithBundleIDs:description:terminationResistance:allowLaunchPredicate:creationBlock:
+ _objc_msgSend$initWithInitialRemovability:client:
+ _objc_msgSend$initWithModuleURL:options:applicationEnumerator:terminationAssertionCreationBlock:
+ _objc_msgSend$initWithPredicate:context:allowLaunch:
+ _objc_msgSend$newClock
+ _objc_msgSend$predicateMatchingBundleIdentifier:
+ _objc_msgSend$propertyListRepresentation
+ _objc_msgSend$removeObserver:
+ _objc_msgSend$set
+ _objc_msgSend$setAcquisitionBlock:
+ _objc_msgSend$setDeferUntilNextBoot:
+ _objc_msgSend$terminationAssertionCreationBlock
+ _object_getClassName
+ interface.weakInterface.309
- -[IXTerminationAssertion _terminationAssertionForBundleIDs:description:terminationResistance:error:]
- -[IXTerminationAssertion acquireAssertion:]
- -[IXTerminationAssertion initForBundleIDs:description:terminationResistance:error:]
- -[IXTerminationAssertion setTermAssertion:]
- -[IXTerminationAssertion termAssertion]
- -[IXTerminationAssertion waitForAssertionSemaphore]
- OBJC_IVAR_$_IXTerminationAssertion._termAssertion
- OBJC_IVAR_$_IXTerminationAssertion._waitForAssertionSemaphore
- _AppURLFromExtractedPayloadDir
- _LoadInfoPlistFromBundle
- _LoadInfoPlistFromBundleAtURL
- __32-[IXAppInstallCoordinator error]_block_invoke.359
- __39-[IXAppInstallCoordinator setObserver:]_block_invoke.388
- __39-[IXAppInstallCoordinator setObserver:]_block_invoke_2.390
- __47-[IXAppInstallCoordinator setImportance:error:]_block_invoke.239
- __48-[IXAppInstallCoordinator errorSourceIdentifier]_block_invoke.367
- __48-[IXAppInstallCoordinator hasPlaceholderPromise]_block_invoke.193
- __55-[IXAppInstallCoordinator setPlaceholderPromise:error:]_block_invoke.174
- __56-[IXAppInstallCoordinator cancelForReason:client:error:]_block_invoke.152
- __56-[IXAppInstallCoordinator cancelForReason:client:error:]_block_invoke.155
- __58+[IXAppInstallCoordinator(IXTesting) killDaemonForTesting]_block_invoke.799
- __58+[IXAppInstallCoordinator(IXTesting) killDaemonForTesting]_block_invoke_2.800
- __84+[IXAppInstallCoordinator _asynchronouslyEnumerateCoordinatorsForIntent:usingBlock:]_block_invoke.55
- __84+[IXAppInstallCoordinator _asynchronouslyEnumerateCoordinatorsForIntent:usingBlock:]_block_invoke.62
- __84+[IXAppInstallCoordinator _asynchronouslyEnumerateCoordinatorsForIntent:usingBlock:]_block_invoke_2.56
- __84+[IXAppInstallCoordinator _asynchronouslyEnumerateCoordinatorsForIntent:usingBlock:]_block_invoke_2.67
- __84+[IXAppInstallCoordinator _asynchronouslyEnumerateCoordinatorsForIntent:usingBlock:]_block_invoke_3.57
- __84+[IXAppInstallCoordinator _asynchronouslyEnumerateCoordinatorsForIntent:usingBlock:]_block_invoke_3.72
- __89+[IXAppInstallCoordinator _synchronouslyEnumerateCoordinatorsForIntent:error:usingBlock:]_block_invoke.93
- __Block_byref_object_copy_.60
- __Block_byref_object_dispose_.61
- __CreateError
- __CreateErrorV
- __OBJC_$_CLASS_METHODS_IXAppInstallCoordinator(IXTesting|IXPersonaBasedMultiUser|IXDiskImageMounter|IXSimpleInstaller|IXSimpleInstallerPrivate|IXOSModuleRegistration|IXDemoteToPlaceholder|IXDemoteToPlaceholderTesting)
- __block_literal_global.105
- __block_literal_global.110
- __block_literal_global.802
- __block_literal_global.811
- __block_literal_global.813
- _objc_msgSend$_terminationAssertionForBundleIDs:description:terminationResistance:error:
- _objc_msgSend$acquireAssertion:
- _objc_msgSend$initForBundleIDs:description:terminationResistance:error:
- _objc_msgSend$setTermAssertion:
- _objc_msgSend$termAssertion
- _objc_msgSend$waitForAssertionSemaphore
- _objc_retainAutoreleaseReturnValue
- interface.weakInterface.307

```

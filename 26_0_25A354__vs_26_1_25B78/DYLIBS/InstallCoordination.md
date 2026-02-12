## InstallCoordination

> `/System/Library/PrivateFrameworks/InstallCoordination.framework/Versions/A/InstallCoordination`

```diff

-775.0.0.0.0
-  __TEXT.__text: 0x5e32c
+784.40.1.0.0
+  __TEXT.__text: 0x6100c
   __TEXT.__auth_stubs: 0x8e0
-  __TEXT.__objc_methlist: 0x3fa8
+  __TEXT.__objc_methlist: 0x4150
   __TEXT.__const: 0xe8
-  __TEXT.__cstring: 0x169d1
-  __TEXT.__gcc_except_tab: 0x1964
+  __TEXT.__cstring: 0x17536
+  __TEXT.__gcc_except_tab: 0x1ac0
   __TEXT.__oslogstring: 0x195
   __TEXT.__ustring: 0x4
-  __TEXT.__unwind_info: 0x1518
-  __TEXT.__objc_classname: 0x921
-  __TEXT.__objc_methname: 0xa6ed
-  __TEXT.__objc_methtype: 0x2197
-  __TEXT.__objc_stubs: 0x5ca0
-  __DATA_CONST.__got: 0x130
+  __TEXT.__unwind_info: 0x15c0
+  __TEXT.__objc_classname: 0x9a0
+  __TEXT.__objc_methname: 0xac91
+  __TEXT.__objc_methtype: 0x22ce
+  __TEXT.__objc_stubs: 0x5fa0
+  __DATA_CONST.__got: 0x138
   __DATA_CONST.__const: 0x810
-  __DATA_CONST.__objc_classlist: 0x188
+  __DATA_CONST.__objc_classlist: 0x198
   __DATA_CONST.__objc_catlist: 0x18
-  __DATA_CONST.__objc_protolist: 0xe8
+  __DATA_CONST.__objc_protolist: 0xf8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1f50
+  __DATA_CONST.__objc_selrefs: 0x2060
   __AUTH_CONST.__auth_got: 0x480
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x1830
-  __AUTH_CONST.__cfstring: 0x5760
-  __AUTH_CONST.__objc_const: 0xaf68
-  __AUTH.__objc_data: 0xf0
+  __AUTH_CONST.__const: 0x1860
+  __AUTH_CONST.__cfstring: 0x58c0
+  __AUTH_CONST.__objc_const: 0xb560
+  __AUTH.__objc_data: 0x190
   __DATA.__objc_protorefs: 0x18
-  __DATA.__objc_classrefs: 0x2d8
-  __DATA.__objc_superrefs: 0x120
-  __DATA.__objc_ivar: 0x200
-  __DATA.__data: 0xae8
-  __DATA.__bss: 0x78
+  __DATA.__objc_classrefs: 0x300
+  __DATA.__objc_superrefs: 0x130
+  __DATA.__objc_ivar: 0x214
+  __DATA.__data: 0xba8
+  __DATA.__bss: 0x90
   __DATA_DIRTY.__objc_data: 0xe60
   __DATA_DIRTY.__data: 0x8
-  __DATA_DIRTY.__bss: 0x50
+  __DATA_DIRTY.__bss: 0x38
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: C31A84AD-F3F6-3B9B-8EFC-E61EFB0766C9
-  Functions: 1604
-  Symbols:   4043
+  UUID: 312FDDA1-9F02-3DA9-8B44-E9BDA1BDD960
+  Functions: 1644
+  Symbols:   4149
   CStrings:  0
 
Symbols:
+ +[IXAppInstallCoordinator(IXOSModuleRegistration) registerContentsForOSModuleAtURL:options:error:]
+ +[IXAppInstallCoordinator(IXOSModuleRegistration) setKnownOSModuleURLs:options:error:]
+ +[IXAppInstallCoordinator(IXOSModuleRegistration) unregisterContentsForOSModuleAtURL:options:error:]
+ -[IXAppInstallObserver _client_mayUninstallAppWithIdentity:]
+ -[IXTerminationAssertion .cxx_destruct]
+ -[IXTerminationAssertion _terminationAssertionForBundleIDs:description:terminationResistance:error:]
+ -[IXTerminationAssertion acquireAssertion:]
+ -[IXTerminationAssertion assertionTargetProcessDidExit:]
+ -[IXTerminationAssertion dealloc]
+ -[IXTerminationAssertion initForBundleIDs:description:terminationResistance:error:]
+ -[IXTerminationAssertion invalidate]
+ -[IXTerminationAssertion setTermAssertion:]
+ -[IXTerminationAssertion termAssertion]
+ -[IXTerminationAssertion waitForAssertionSemaphore]
+ -[IXUnregisterOSModuleToken .cxx_destruct]
+ -[IXUnregisterOSModuleToken acquireTerminationAssertionsWithError:]
+ -[IXUnregisterOSModuleToken dealloc]
+ -[IXUnregisterOSModuleToken initWithModuleURL:options:]
+ -[IXUnregisterOSModuleToken invalidate]
+ -[IXUnregisterOSModuleToken isValid]
+ -[IXUnregisterOSModuleToken moduleURL]
+ -[IXUnregisterOSModuleToken options]
+ -[IXUnregisterOSModuleToken setModuleURL:]
+ -[IXUnregisterOSModuleToken setOptions:]
+ -[IXUnregisterOSModuleToken setTerminationAssertion:]
+ -[IXUnregisterOSModuleToken terminationAssertion]
+ GCC_except_table16
+ OBJC_IVAR_$_IXTerminationAssertion._termAssertion
+ OBJC_IVAR_$_IXTerminationAssertion._waitForAssertionSemaphore
+ OBJC_IVAR_$_IXUnregisterOSModuleToken._moduleURL
+ OBJC_IVAR_$_IXUnregisterOSModuleToken._options
+ OBJC_IVAR_$_IXUnregisterOSModuleToken._terminationAssertion
+ _APP_SANDBOX_READ
+ _IXReconcileAppBundlesOnOSModules
+ _IXRegisterAppBundlesOnOSModule
+ _IXRegisterURLToLSDatabase
+ _IXUnregisterAppBundlesOnOSModule
+ _IXUnregisterURLFromLSDatabaseWithError
+ _OBJC_CLASS_$_IXTerminationAssertion
+ _OBJC_CLASS_$_IXUnregisterOSModuleToken
+ _OBJC_CLASS_$_RBSProcessPredicate
+ _OBJC_CLASS_$_RBSTerminateContext
+ _OBJC_CLASS_$_RBSTerminationAssertion
+ _OBJC_METACLASS_$_IXTerminationAssertion
+ _OBJC_METACLASS_$_IXUnregisterOSModuleToken
+ __100+[IXAppInstallCoordinator(IXOSModuleRegistration) unregisterContentsForOSModuleAtURL:options:error:]_block_invoke.13
+ __98+[IXAppInstallCoordinator(IXOSModuleRegistration) registerContentsForOSModuleAtURL:options:error:]_block_invoke.9
+ __OBJC_$_CLASS_METHODS_IXAppInstallCoordinator(IXTesting|IXPersonaBasedMultiUser|IXDiskImageMounter|IXSimpleInstaller|IXSimpleInstallerPrivate|IXOSModuleRegistration|IXDemoteToPlaceholder|IXDemoteToPlaceholderTesting)
+ __OBJC_$_INSTANCE_METHODS_IXTerminationAssertion
+ __OBJC_$_INSTANCE_METHODS_IXUnregisterOSModuleToken
+ __OBJC_$_INSTANCE_VARIABLES_IXTerminationAssertion
+ __OBJC_$_INSTANCE_VARIABLES_IXUnregisterOSModuleToken
+ __OBJC_$_PROP_LIST_IXTerminationAssertion
+ __OBJC_$_PROP_LIST_IXUnregisterOSModuleToken
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_RBSAssertionObserving
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_RBSTerminationAssertionObserving
+ __OBJC_$_PROTOCOL_METHOD_TYPES_RBSAssertionObserving
+ __OBJC_$_PROTOCOL_METHOD_TYPES_RBSTerminationAssertionObserving
+ __OBJC_$_PROTOCOL_REFS_RBSAssertionObserving
+ __OBJC_$_PROTOCOL_REFS_RBSTerminationAssertionObserving
+ __OBJC_CLASS_PROTOCOLS_$_IXTerminationAssertion
+ __OBJC_CLASS_RO_$_IXTerminationAssertion
+ __OBJC_CLASS_RO_$_IXUnregisterOSModuleToken
+ __OBJC_LABEL_PROTOCOL_$_RBSAssertionObserving
+ __OBJC_LABEL_PROTOCOL_$_RBSTerminationAssertionObserving
+ __OBJC_METACLASS_RO_$_IXTerminationAssertion
+ __OBJC_METACLASS_RO_$_IXUnregisterOSModuleToken
+ __OBJC_PROTOCOL_$_RBSAssertionObserving
+ __OBJC_PROTOCOL_$_RBSTerminationAssertionObserving
+ ___100+[IXAppInstallCoordinator(IXOSModuleRegistration) unregisterContentsForOSModuleAtURL:options:error:]_block_invoke
+ ___60-[IXAppInstallObserver _client_mayUninstallAppWithIdentity:]_block_invoke
+ ___86+[IXAppInstallCoordinator(IXOSModuleRegistration) setKnownOSModuleURLs:options:error:]_block_invoke
+ ___86+[IXAppInstallCoordinator(IXOSModuleRegistration) setKnownOSModuleURLs:options:error:]_block_invoke_2
+ ___98+[IXAppInstallCoordinator(IXOSModuleRegistration) registerContentsForOSModuleAtURL:options:error:]_block_invoke
+ ___block_descriptor_64_e8_32s40s48r56r_e20_v20?0B8"NSError"12l
+ _objc_msgSend$_remote_registerContentForOSModuleAtURL:options:sandboxExtension:completion:
+ _objc_msgSend$_remote_setKnownOSModulesUsingSandboxExtensions:options:completion:
+ _objc_msgSend$_remote_unregisterContentForOSModuleAtURL:options:sandboxExtension:completion:
+ _objc_msgSend$_terminationAssertionForBundleIDs:description:terminationResistance:error:
+ _objc_msgSend$acquireAssertion:
+ _objc_msgSend$acquireTerminationAssertionsWithError:
+ _objc_msgSend$acquireWithError:
+ _objc_msgSend$addObserver:
+ _objc_msgSend$bundleIdentifier
+ _objc_msgSend$enumeratorForApplicationsOnSameVolumeWithinDirectoryAtURL:enumerationOptions:filteringOptions:
+ _objc_msgSend$initForBundleIDs:description:terminationResistance:error:
+ _objc_msgSend$initWithExplanation:
+ _objc_msgSend$initWithModuleURL:options:
+ _objc_msgSend$initWithPredicate:context:
+ _objc_msgSend$issueSandboxExtensionForURL:withExtensionClass:error:
+ _objc_msgSend$mayUninstallAppWithIdentity:
+ _objc_msgSend$moduleURL
+ _objc_msgSend$predicateMatchingBundleIdentifiers:
+ _objc_msgSend$setMaximumTerminationResistance:
+ _objc_msgSend$setTermAssertion:
+ _objc_msgSend$setTerminationAssertion:
+ _objc_msgSend$termAssertion
+ _objc_msgSend$terminationAssertion
+ _objc_msgSend$waitForAssertionSemaphore
+ interface.weakInterface.307
- __OBJC_$_CLASS_METHODS_IXAppInstallCoordinator(IXTesting|IXPersonaBasedMultiUser|IXDiskImageMounter|IXSimpleInstaller|IXSimpleInstallerPrivate|IXDemoteToPlaceholder|IXDemoteToPlaceholderTesting)
- interface.weakInterface.298

```

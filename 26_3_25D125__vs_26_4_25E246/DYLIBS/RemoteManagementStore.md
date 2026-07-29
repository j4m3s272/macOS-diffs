## RemoteManagementStore

> `/System/Library/PrivateFrameworks/RemoteManagementStore.framework/Versions/A/RemoteManagementStore`

```diff

-585.80.2.0.0
-  __TEXT.__text: 0x40998
-  __TEXT.__auth_stubs: 0xb50
-  __TEXT.__objc_methlist: 0x23a0
+585.100.9.0.0
+  __TEXT.__text: 0x3fca4
+  __TEXT.__auth_stubs: 0xb40
+  __TEXT.__objc_methlist: 0x23d0
   __TEXT.__const: 0x4cc
-  __TEXT.__cstring: 0x11e6
+  __TEXT.__cstring: 0x113c
   __TEXT.__oslogstring: 0x3417
-  __TEXT.__gcc_except_tab: 0x3c4
+  __TEXT.__gcc_except_tab: 0x3c8
   __TEXT.__swift5_typeref: 0x2bf
   __TEXT.__swift5_fieldmd: 0xa8
   __TEXT.__constg_swiftt: 0x9c

   __TEXT.__swift5_capture: 0x118
   __TEXT.__swift_as_entry: 0x34
   __TEXT.__swift_as_ret: 0x5c
-  __TEXT.__unwind_info: 0xea0
-  __TEXT.__eh_frame: 0xae8
-  __TEXT.__objc_classname: 0x68d
-  __TEXT.__objc_methname: 0x6f1c
-  __TEXT.__objc_methtype: 0x1688
-  __TEXT.__objc_stubs: 0x42a0
+  __TEXT.__unwind_info: 0xf10
+  __TEXT.__eh_frame: 0xaf8
+  __TEXT.__objc_classname: 0x69a
+  __TEXT.__objc_methname: 0x6fe6
+  __TEXT.__objc_methtype: 0x1764
+  __TEXT.__objc_stubs: 0x4480
   __DATA_CONST.__got: 0x3c8
   __DATA_CONST.__const: 0x178
   __DATA_CONST.__objc_classlist: 0x140
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x14e8
+  __DATA_CONST.__objc_selrefs: 0x1508
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x108
   __DATA_CONST.__objc_arraydata: 0x50
-  __AUTH_CONST.__auth_got: 0x5b8
+  __AUTH_CONST.__auth_got: 0x5b0
   __AUTH_CONST.__auth_ptr: 0x118
-  __AUTH_CONST.__const: 0x16a0
-  __AUTH_CONST.__cfstring: 0x11e0
-  __AUTH_CONST.__objc_const: 0x3608
+  __AUTH_CONST.__const: 0x16c0
+  __AUTH_CONST.__cfstring: 0x1200
+  __AUTH_CONST.__objc_const: 0x3668
   __AUTH_CONST.__objc_intobj: 0xa8
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH.__objc_data: 0x70
   __AUTH.__data: 0x28
-  __DATA.__objc_ivar: 0x1a8
-  __DATA.__data: 0x5d0
+  __DATA.__objc_ivar: 0x1b0
+  __DATA.__data: 0x5f0
   __DATA.__bss: 0x540
   __DATA.__common: 0x18
   __DATA_DIRTY.__objc_data: 0xc30

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: BBB80C16-E2EF-3C0C-840E-61447B10C85F
-  Functions: 1361
-  Symbols:   2699
+  UUID: 0D6AB774-9D2C-368F-A004-AC1301CC2F2D
+  Functions: 1377
+  Symbols:   2755
   CStrings:  0
 
Symbols:
+ +[RMStoreUtility currentEnrollmentTypeForStoreType:]
+ +[RMStoreUtility currentScopeForStoreScope:]
+ -[RMConfigurationSubscriberDescription initWithTypes:scopes:]
+ -[RMConfigurationSubscriberDescription scopes]
+ -[RMSubscribedConfigurationReference dynamicDeclaration]
+ OBJC_IVAR_$_RMConfigurationSubscriberDescription._scopes
+ OBJC_IVAR_$_RMSubscribedConfigurationReference._dynamicDeclaration
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ ___59-[RMConfigurationSubscriberDescription initWithDictionary:]_block_invoke_2
+ __block_literal_global.16
+ _objc_msgSend$JSONObjectWithData:options:error:
+ _objc_msgSend$buildWithCode:description:details:
+ _objc_msgSend$currentManagedDevice
+ _objc_msgSend$declarationsWithCompletionHandler:
+ _objc_msgSend$init
+ _objc_msgSend$initWithTypes:scopes:
+ _objc_msgSend$isSupervised
+ _objc_msgSend$linkStoreToProfileIdentifier:accountIdentifier:completionHandler:
+ _objc_msgSend$localizedDescription
+ _objc_msgSend$newProfileControllerWithPrefix:scope:
+ _objc_msgSend$payloadAppStoreID
+ _objc_msgSend$payloadBundleID
+ _objc_msgSend$payloadManifestURL
+ _objc_msgSend$payloadStandardConfigurations
+ _objc_msgSend$setPayloadStandardConfigurations:
+ _objc_msgSend$waitForActiveAndValidDeclarations:timeout:completionHandler:
+ _swift_bridgeObjectRelease_n
- -[RMConfigurationSubscriberDescription initWithTypes:]
- _objc_msgSend$initWithTypes:
- _objc_retainAutoreleaseReturnValue

```

## PlatformSSOCore

> `/System/Library/PrivateFrameworks/PlatformSSOCore.framework/Versions/A/PlatformSSOCore`

```diff

-483.60.4.0.0
-  __TEXT.__text: 0xceeb4
-  __TEXT.__auth_stubs: 0x2030
-  __TEXT.__objc_methlist: 0x6ab0
-  __TEXT.__const: 0x1928
-  __TEXT.__cstring: 0xe33d
-  __TEXT.__oslogstring: 0x40fd
-  __TEXT.__gcc_except_tab: 0x12e0
+483.80.8.0.0
+  __TEXT.__text: 0xd15bc
+  __TEXT.__auth_stubs: 0x2130
+  __TEXT.__objc_methlist: 0x6b38
+  __TEXT.__const: 0x1990
+  __TEXT.__cstring: 0xe3c1
+  __TEXT.__oslogstring: 0x415d
+  __TEXT.__gcc_except_tab: 0x12b4
   __TEXT.__dlopen_cstrs: 0x2fc
-  __TEXT.__swift5_typeref: 0x160
-  __TEXT.__constg_swiftt: 0x348
+  __TEXT.__swift5_typeref: 0x1cc
+  __TEXT.__constg_swiftt: 0x384
   __TEXT.__swift5_reflstr: 0x146
-  __TEXT.__swift5_fieldmd: 0x118
+  __TEXT.__swift5_fieldmd: 0x128
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_assocty: 0x30
   __TEXT.__swift5_proto: 0x40
-  __TEXT.__swift5_types: 0x34
-  __TEXT.__unwind_info: 0x29b0
-  __TEXT.__eh_frame: 0x690
+  __TEXT.__swift5_types: 0x38
+  __TEXT.__swift5_capture: 0x30
+  __TEXT.__swift_as_entry: 0x8
+  __TEXT.__swift_as_ret: 0x8
+  __TEXT.__unwind_info: 0x2a50
+  __TEXT.__eh_frame: 0x7b0
   __TEXT.__objc_classname: 0xe69
-  __TEXT.__objc_methname: 0xe899
-  __TEXT.__objc_methtype: 0x3062
-  __TEXT.__objc_stubs: 0x8dc0
-  __DATA_CONST.__got: 0xa78
+  __TEXT.__objc_methname: 0xe956
+  __TEXT.__objc_methtype: 0x3082
+  __TEXT.__objc_stubs: 0x8da0
+  __DATA_CONST.__got: 0xa88
   __DATA_CONST.__const: 0x1fb0
-  __DATA_CONST.__objc_classlist: 0x500
+  __DATA_CONST.__objc_classlist: 0x508
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0xa0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3258
+  __DATA_CONST.__objc_selrefs: 0x3270
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x228
   __DATA_CONST.__objc_arraydata: 0x58
-  __AUTH_CONST.__auth_got: 0x1028
-  __AUTH_CONST.__auth_ptr: 0x198
-  __AUTH_CONST.__const: 0x1970
-  __AUTH_CONST.__cfstring: 0x8360
-  __AUTH_CONST.__objc_const: 0x15618
+  __AUTH_CONST.__auth_got: 0x10a8
+  __AUTH_CONST.__auth_ptr: 0x1b0
+  __AUTH_CONST.__const: 0x1b58
+  __AUTH_CONST.__cfstring: 0x8380
+  __AUTH_CONST.__objc_const: 0x15720
   __AUTH_CONST.__objc_intobj: 0x210
   __AUTH_CONST.__objc_doubleobj: 0x60
   __AUTH_CONST.__objc_arrayobj: 0x78
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH.__objc_data: 0x3040
-  __AUTH.__data: 0x180
-  __DATA.__objc_ivar: 0x6b0
-  __DATA.__data: 0x1128
-  __DATA.__bss: 0xf68
+  __AUTH.__objc_data: 0x30f8
+  __AUTH.__data: 0x1a0
+  __DATA.__objc_ivar: 0x6c0
+  __DATA.__data: 0x1148
+  __DATA.__bss: 0xf88
   __DATA.__common: 0x89
   __DATA_DIRTY.__objc_data: 0x6e0
   __DATA_DIRTY.__bss: 0x128

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 33CA6BB8-E4A1-35D0-8DE2-351AD932D75D
-  Functions: 4675
-  Symbols:   10034
+  UUID: E74C8543-16F0-35C2-B1BA-ADAE8980546B
+  Functions: 4723
+  Symbols:   10081
   CStrings:  0
 
Symbols:
+ -[POAccessKeyManager authRequired]
+ -[POAccessKeyManager observeValueForKeyPath:ofObject:change:context:].cold.6
+ -[POAccessKeyManager observingSlots]
+ -[POAccessKeyManager setAuthRequired:]
+ -[POAccessKeyManager setObservingSlots:]
+ -[POAccessKeyManager setTciData:]
+ -[POAccessKeyManager startListeningWithAuthRequired:tciData:]
+ -[POAccessKeyManager tciData]
+ -[POAuthenticationContext dealloc]
+ -[PODeviceConfiguration dealloc]
+ -[POLoginAccessKeyManager configurationManager]
+ -[POLoginAccessKeyManager setConfigurationManager:]
+ -[PORegistrationAccessKeyManager listenForTokenWithAuthRequired:tciData:completion:]
+ -[POUserConfiguration dealloc]
+ OBJC_IVAR_$_POAccessKeyManager._authRequired
+ OBJC_IVAR_$_POAccessKeyManager._observingSlots
+ OBJC_IVAR_$_POAccessKeyManager._tciData
+ OBJC_IVAR_$_POLoginAccessKeyManager._configurationManager
+ _OBJC_CLASS_$_TKSmartCardSlotManager
+ _OBJC_CLASS_$__TtC15PlatformSSOCore17POSmartCardHelper
+ _OBJC_METACLASS_$__TtC15PlatformSSOCore17POSmartCardHelper
+ __36-[POUserConfiguration initWithData:]_block_invoke.159
+ __38-[PODeviceConfiguration initWithData:]_block_invoke.186
+ __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.31
+ __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.31.cold.1
+ __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.35
+ __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.35.cold.1
+ __58-[PODeviceConfiguration decryptTemporaryAccountCredential]_block_invoke.62
+ __58-[PODeviceConfiguration decryptTemporaryAccountCredential]_block_invoke.62.cold.1
+ __66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke.46
+ __66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke.46.cold.1
+ __66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke.52
+ __66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke.52.cold.1
+ __CLASS_METHODS__TtC15PlatformSSOCore17POSmartCardHelper
+ __DATA__TtC15PlatformSSOCore17POSmartCardHelper
+ __INSTANCE_METHODS__TtC15PlatformSSOCore17POSmartCardHelper
+ __METACLASS_DATA__TtC15PlatformSSOCore17POSmartCardHelper
+ ___69-[POAccessKeyManager observeValueForKeyPath:ofObject:change:context:]_block_invoke
+ ___84-[PORegistrationAccessKeyManager listenForTokenWithAuthRequired:tciData:completion:]_block_invoke
+ ___block_descriptor_49_e8_32s40s_e5_v8?0l
+ ___swift_async_entry_functlets
+ ___swift_async_ret_functlets
+ ___swift_destroy_boxed_opaque_existential_1Tm
+ ___swift_project_boxed_opaque_existential_1Tm
+ __block_literal_global.133
+ __block_literal_global.476
+ _block_copy_helper
+ _block_descriptor
+ _block_destroy_helper
+ _kTCIDataLength
+ _objc_msgSend$authRequired
+ _objc_msgSend$observingSlots
+ _objc_msgSend$removeObserver:forKeyPath:
+ _objc_msgSend$sendECPToAllReadersWithAuthRequired:tciData:
+ _objc_msgSend$setAuthRequired:
+ _objc_msgSend$setObservingSlots:
+ _objc_msgSend$setTciData:
+ _objc_msgSend$tciData
+ _swift_continuation_await
+ _swift_continuation_init
+ _swift_continuation_resume
+ _swift_deallocObject
+ _swift_task_alloc
+ _swift_task_create
+ _swift_task_dealloc
+ _swift_task_switch
+ _swift_unknownObjectRetain
+ _symbolic SS
+ _symbolic Say_____G s5UInt8V
+ _symbolic ScA_pSg
+ _symbolic ScPSg
+ _symbolic Sccy_____Sg_____G 10Foundation4DataV s5NeverO
+ _symbolic Si
+ _symbolic So15TKSmartCardSlotC
+ _symbolic _____ 10Foundation4DataV
+ _symbolic _____ 15PlatformSSOCore17POSmartCardHelperC
+ _symbolic _____y_____G s23_ContiguousArrayStorageC s5UInt8V
+ _symbolic ytIeAgHr_
- -[POAccessKeyManager startListening]
- -[POLoginAccessKeyManager resetTokenWatcher]
- -[POLoginProcessBase saveValuesInContextForNewUser:]
- -[POLoginProcessBase saveValuesInContextForTemporarySession]
- -[PORegistrationAccessKeyManager listenForTokenWithCompletion:]
- _OBJC_CLASS_$_ADMUser
- __36-[POUserConfiguration initWithData:]_block_invoke.157
- __38-[PODeviceConfiguration initWithData:]_block_invoke.184
- __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.29
- __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.29.cold.1
- __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.33
- __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.33.cold.1
- __58-[PODeviceConfiguration decryptTemporaryAccountCredential]_block_invoke.60
- __58-[PODeviceConfiguration decryptTemporaryAccountCredential]_block_invoke.60.cold.1
- __66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke.44
- __66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke.44.cold.1
- __66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke.50
- __66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke.50.cold.1
- ___63-[PORegistrationAccessKeyManager listenForTokenWithCompletion:]_block_invoke
- __block_literal_global.127
- __block_literal_global.474
- _objc_msgSend$findUserByName:searchParent:
- _objc_msgSend$generatedUID
- _objc_msgSend$groupID
- _objc_msgSend$homeDirectory
- _objc_msgSend$saveValuesInContextForNewUser:
- _objc_msgSend$setContextInt:withFlags:forKey:
- _objc_msgSend$setContextStringWithNULL:withFlags:forKey:
- _objc_msgSend$shell
- _objc_msgSend$userID

```

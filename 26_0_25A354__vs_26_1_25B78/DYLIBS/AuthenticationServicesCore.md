## AuthenticationServicesCore

> `/System/Library/PrivateFrameworks/AuthenticationServicesCore.framework/Versions/A/AuthenticationServicesCore`

```diff

-622.1.22.11.14
-  __TEXT.__text: 0xaff08
-  __TEXT.__auth_stubs: 0x2140
-  __TEXT.__objc_methlist: 0x3670
-  __TEXT.__const: 0xaf98
-  __TEXT.__cstring: 0x51c2
-  __TEXT.__oslogstring: 0x315d
+622.2.11.11.9
+  __TEXT.__text: 0xb22e8
+  __TEXT.__auth_stubs: 0x2150
+  __TEXT.__objc_methlist: 0x36d8
+  __TEXT.__const: 0xb768
+  __TEXT.__cstring: 0x5212
+  __TEXT.__oslogstring: 0x31fd
   __TEXT.__gcc_except_tab: 0x308
   __TEXT.__ustring: 0x48e
   __TEXT.__dlopen_cstrs: 0x5a

   __TEXT.__swift_as_ret: 0x60
   __TEXT.__swift5_protos: 0x18
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x3098
-  __TEXT.__eh_frame: 0x3e20
+  __TEXT.__unwind_info: 0x30c8
+  __TEXT.__eh_frame: 0x3ea0
   __TEXT.__objc_classname: 0x7da
-  __TEXT.__objc_methname: 0xa79c
-  __TEXT.__objc_methtype: 0x2574
-  __TEXT.__objc_stubs: 0x4500
-  __DATA_CONST.__got: 0x808
+  __TEXT.__objc_methname: 0xa81c
+  __TEXT.__objc_methtype: 0x259b
+  __TEXT.__objc_stubs: 0x4540
+  __DATA_CONST.__got: 0x820
   __DATA_CONST.__const: 0x4b8
   __DATA_CONST.__objc_classlist: 0x1e0
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0x168
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1c28
+  __DATA_CONST.__objc_selrefs: 0x1c48
   __DATA_CONST.__objc_protorefs: 0xb8
   __DATA_CONST.__objc_superrefs: 0xf8
-  __AUTH_CONST.__auth_got: 0x10b0
+  __AUTH_CONST.__auth_got: 0x10b8
   __AUTH_CONST.__auth_ptr: 0x730
-  __AUTH_CONST.__const: 0x6400
+  __AUTH_CONST.__const: 0x6418
   __AUTH_CONST.__cfstring: 0x1de0
-  __AUTH_CONST.__objc_const: 0x73a8
+  __AUTH_CONST.__objc_const: 0x73c8
   __AUTH_CONST.__objc_intobj: 0x30
   __AUTH.__objc_data: 0xaf8
   __AUTH.__data: 0x2c0
   __DATA.__objc_ivar: 0x3d4
-  __DATA.__data: 0x25c0
-  __DATA.__bss: 0x107a0
+  __DATA.__data: 0x2610
+  __DATA.__bss: 0x103a0
   __DATA.__common: 0x1a8
   __DATA_DIRTY.__objc_data: 0x1a00
-  __DATA_DIRTY.__data: 0x10a8
-  __DATA_DIRTY.__bss: 0xf20
+  __DATA_DIRTY.__data: 0x1028
+  __DATA_DIRTY.__bss: 0x1320
   __DATA_DIRTY.__common: 0x98
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 648BD308-EB66-36BC-B639-0DF9BAA7F6E3
-  Functions: 4532
-  Symbols:   4063
+  UUID: E40CEF1E-8735-3A08-9A4B-C4CF8AAE94F7
+  Functions: 4549
+  Symbols:   4082
   CStrings:  0
 
Symbols:
+ -[ASCAgent _credentialRequestedForPlatformLoginChoice:authenticatedContext:completionHandler:].cold.1
+ -[ASCAgent authorizationPresenterDidIgnorePINRequest:]
+ -[ASCAgent didEnterCorrectPIN]
+ -[ASCAgent isDeviceConfiguredForPasskeysWithTestOptions:]
+ -[ASCAgentProxy isDeviceConfiguredForPasskeysWithTestOptions:]
+ -[ASCAuthorizationPresenter didIgnorePINRequest]
+ -[ASPublicKeyCredentialOperationTestDelegate didEnterCorrectPIN]
+ GCC_except_table166
+ GCC_except_table92
+ _PROTOCOLS__TtC26AuthenticationServicesCore49ASCPublicKeyCredentialRegistrationExtensionInputs.48
+ __37-[ASCAgentProxy cancelCurrentRequest]_block_invoke.34
+ __54-[ASCAgent authorizationPresenterDidIgnorePINRequest:]_block_invoke.cold.1
+ __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.488
+ __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.493.cold.1
+ __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.495
+ __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.498
+ __57-[ASCAgent isDeviceConfiguredForPasskeysWithTestOptions:]_block_invoke.cold.1
+ __62-[ASCAgentProxy isDeviceConfiguredForPasskeysWithTestOptions:]_block_invoke.29
+ __62-[ASCAgentProxy isDeviceConfiguredForPasskeysWithTestOptions:]_block_invoke_2.cold.1
+ ___54-[ASCAgent authorizationPresenterDidIgnorePINRequest:]_block_invoke
+ ___57-[ASCAgent isDeviceConfiguredForPasskeysWithTestOptions:]_block_invoke
+ ___62-[ASCAgentProxy isDeviceConfiguredForPasskeysWithTestOptions:]_block_invoke
+ ___62-[ASCAgentProxy isDeviceConfiguredForPasskeysWithTestOptions:]_block_invoke_2
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.33
+ __block_literal_global.478
+ __block_literal_global.482
+ __block_literal_global.490
+ __block_literal_global.497
+ __block_literal_global.500
+ __block_literal_global.504
+ _objc_msgSend$authorizationPresenterDidIgnorePINRequest:
+ _objc_msgSend$isDeviceConfiguredForPasskeysWithTestOptions:
- GCC_except_table164
- GCC_except_table88
- _PROTOCOLS__TtC26AuthenticationServicesCore49ASCPublicKeyCredentialRegistrationExtensionInputs.49
- __37-[ASCAgentProxy cancelCurrentRequest]_block_invoke.29
- __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.486
- __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.491
- __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.491.cold.1
- __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.496
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.480
- __block_literal_global.488
- __block_literal_global.495
- __block_literal_global.498
- __block_literal_global.502

```

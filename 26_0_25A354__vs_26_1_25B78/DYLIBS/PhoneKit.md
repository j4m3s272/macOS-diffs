## PhoneKit

> `/System/iOSSupport/System/Library/PrivateFrameworks/PhoneKit.framework/Versions/A/PhoneKit`

```diff

-104.100.1.1.20
-  __TEXT.__text: 0x15960
-  __TEXT.__auth_stubs: 0xaf0
-  __TEXT.__objc_methlist: 0x101c
-  __TEXT.__const: 0x6b4
-  __TEXT.__cstring: 0x91e
-  __TEXT.__oslogstring: 0xe08
+106.200.81.1.14
+  __TEXT.__text: 0x19a4c
+  __TEXT.__auth_stubs: 0xc70
+  __TEXT.__objc_methlist: 0x102c
+  __TEXT.__const: 0x754
+  __TEXT.__cstring: 0x923
+  __TEXT.__oslogstring: 0xe83
   __TEXT.__gcc_except_tab: 0x1a4
   __TEXT.__ustring: 0x4
-  __TEXT.__swift5_typeref: 0x113
-  __TEXT.__swift5_capture: 0x48
+  __TEXT.__swift5_typeref: 0x189
+  __TEXT.__swift5_fieldmd: 0x10
+  __TEXT.__constg_swiftt: 0x2c
+  __TEXT.__swift5_capture: 0x4c
+  __TEXT.__swift5_protos: 0x4
+  __TEXT.__swift5_proto: 0x8
   __TEXT.__swift_as_entry: 0x8
-  __TEXT.__swift_as_ret: 0x4
+  __TEXT.__swift_as_ret: 0x8
   __TEXT.__swift5_reflstr: 0x3
   __TEXT.__swift5_assocty: 0x18
-  __TEXT.__swift5_proto: 0x4
-  __TEXT.__unwind_info: 0x578
-  __TEXT.__eh_frame: 0x160
+  __TEXT.__unwind_info: 0x618
+  __TEXT.__eh_frame: 0x2b0
   __TEXT.__objc_classname: 0x12d
-  __TEXT.__objc_methname: 0x41a2
+  __TEXT.__objc_methname: 0x423c
   __TEXT.__objc_methtype: 0x497
-  __TEXT.__objc_stubs: 0x3480
-  __DATA_CONST.__got: 0x378
-  __DATA_CONST.__const: 0x4a8
+  __TEXT.__objc_stubs: 0x34c0
+  __DATA_CONST.__got: 0x3a8
+  __DATA_CONST.__const: 0x488
   __DATA_CONST.__objc_classlist: 0x40
   __DATA_CONST.__objc_catlist: 0x48
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1150
+  __DATA_CONST.__objc_selrefs: 0x1168
   __DATA_CONST.__objc_superrefs: 0x20
   __DATA_CONST.__objc_arraydata: 0x10
-  __AUTH_CONST.__auth_got: 0x588
-  __AUTH_CONST.__auth_ptr: 0x48
-  __AUTH_CONST.__const: 0x1e0
+  __AUTH_CONST.__auth_got: 0x648
+  __AUTH_CONST.__auth_ptr: 0x68
+  __AUTH_CONST.__const: 0x1f0
   __AUTH_CONST.__cfstring: 0xaa0
   __AUTH_CONST.__objc_const: 0x16a8
   __AUTH_CONST.__objc_dictobj: 0x28

   __AUTH.__objc_data: 0x70
   __AUTH.__data: 0x28
   __DATA.__objc_ivar: 0xb4
-  __DATA.__data: 0x360
+  __DATA.__data: 0x3d0
   __DATA.__bss: 0x1a0
   __DATA_DIRTY.__objc_data: 0x230
-  __DATA_DIRTY.__data: 0x50
+  __DATA_DIRTY.__data: 0x30
   __DATA_DIRTY.__bss: 0xc0
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: A2689FA8-DE81-30C8-9927-D29883A47BDD
-  Functions: 470
-  Symbols:   1441
+  UUID: D99C94AB-472C-3238-903B-4C7E42BCBA44
+  Functions: 509
+  Symbols:   1464
   CStrings:  0
 
Symbols:
+ -[PKRecentsController markRecentCallsAsReadWithPredicate:]
+ -[PKRecentsController notifyDelegatesRecentsControllerDidUpdateAcceptedContacts:]
+ GCC_except_table80
+ GCC_except_table92
+ ___58-[PKRecentsController markRecentCallsAsReadWithPredicate:]_block_invoke
+ ___81-[PKRecentsController notifyDelegatesRecentsControllerDidUpdateAcceptedContacts:]_block_invoke
+ ___81-[PKRecentsController notifyDelegatesRecentsControllerDidUpdateAcceptedContacts:]_block_invoke_2
+ ___swift_allocate_value_buffer
+ ___swift_destroy_boxed_opaque_existential_1
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ ___swift_project_boxed_opaque_existential_1
+ ___swift_project_value_buffer
+ __block_literal_global.527
+ __block_literal_global.529
+ __swiftEmptySetSingleton
+ __swift_stdlib_bridgeErrorToNSError
+ _objc_msgSend$markUnreadRecentCallsAsReadWithPredicate:
+ _objc_msgSend$notifyDelegatesRecentsControllerDidUpdateAcceptedContacts:
+ _objc_msgSend$recentsControllerDidUpdateAcceptedContacts:
+ _swift_deletedAsyncMethodErrorTu
+ _swift_errorRelease
+ _swift_errorRetain
+ _swift_isUniquelyReferenced_nonNull_bridgeObject
+ _swift_slowAlloc
+ _swift_slowDealloc
+ _symbolic $s8PhoneKit17BlockListProtocolP
+ _symbolic SaySo8CHHandleCG
+ _symbolic So8NSObjectCSg
+ _symbolic _____3key_Sb5valuet 20LiveCommunicationKit6HandleV
+ _symbolic ______SaySo8CHHandleCGt 20LiveCommunicationKit6HandleV
+ _symbolic ______p 8PhoneKit17BlockListProtocolP
+ _symbolic _____ySo8CHHandleCG s11_SetStorageC
+ _symbolic _____y_____G s11_SetStorageC 20LiveCommunicationKit6HandleV
+ _symbolic _____y_____SaySo8CHHandleCGG s18_DictionaryStorageC 20LiveCommunicationKit6HandleV
- -[PKRecentsController markRecentAudioCallsAsRead]
- GCC_except_table77
- GCC_except_table89
- ___49-[PKRecentsController markRecentAudioCallsAsRead]_block_invoke
- ___swift_instantiateConcreteTypeFromMangledName
- __block_literal_global.524
- __block_literal_global.526
- _objc_msgSend$markRecentAudioCallsAsRead
- _symbolic SaySo12CHRecentCallCG
- _symbolic ShySo8CHHandleCG
- _symbolic _____yShySo8CHHandleCGG s23_ContiguousArrayStorageC

```

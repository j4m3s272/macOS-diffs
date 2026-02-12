## RemoteTextInput

> `/System/Library/PrivateFrameworks/RemoteTextInput.framework/Versions/A/RemoteTextInput`

```diff

-171.0.0.0.0
-  __TEXT.__text: 0x24098
+171.2.1.0.0
+  __TEXT.__text: 0x240fc
   __TEXT.__auth_stubs: 0x5b0
   __TEXT.__objc_methlist: 0x2a4c
   __TEXT.__const: 0x108

   __TEXT.__dlopen_cstrs: 0x9b
   __TEXT.__unwind_info: 0x900
   __TEXT.__objc_classname: 0x3d4
-  __TEXT.__objc_methname: 0x72b3
+  __TEXT.__objc_methname: 0x72d2
   __TEXT.__objc_methtype: 0x16c1
-  __TEXT.__objc_stubs: 0x4580
+  __TEXT.__objc_stubs: 0x45a0
   __DATA_CONST.__got: 0x248
   __DATA_CONST.__const: 0x230
   __DATA_CONST.__objc_classlist: 0x100
   __DATA_CONST.__objc_protolist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x18c8
+  __DATA_CONST.__objc_selrefs: 0x18d0
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0xc0
   __DATA_CONST.__objc_arraydata: 0x10

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 9B464572-4BF4-3A99-93B8-C0DD004CC211
+  UUID: 50B5DBD9-7D22-33F9-AA03-012E6A9CF7E1
   Functions: 1023
-  Symbols:   2582
+  Symbols:   2583
   CStrings:  0
 
Symbols:
+ __58-[RTIInputSystemClient _configureConnection:withMachName:]_block_invoke.136
+ __58-[RTIInputSystemClient _configureConnection:withMachName:]_block_invoke.139
+ __61-[RTIInputSystemClient enumerateConnections:force:withBlock:]_block_invoke.153
+ __61-[RTIInputSystemClient enumerateConnections:force:withBlock:]_block_invoke_2.154
+ __62-[RTIInputSystemClient endAllowingRemoteTextInput:completion:]_block_invoke.146
+ __73-[RTIInputSystemClient _endSessionWithID:forServices:options:completion:]_block_invoke.164
+ __73-[RTIInputSystemClient _endSessionWithID:forServices:options:completion:]_block_invoke.167
+ __73-[RTIInputSystemClient _endSessionWithID:forServices:options:completion:]_block_invoke.167.cold.1
+ __75-[RTIInputSystemClient endRemoteTextInputSessionWithID:options:completion:]_block_invoke.184
+ _objc_msgSend$shouldReconnectOnInterruption:
- __58-[RTIInputSystemClient _configureConnection:withMachName:]_block_invoke.132
- __58-[RTIInputSystemClient _configureConnection:withMachName:]_block_invoke.137
- __61-[RTIInputSystemClient enumerateConnections:force:withBlock:]_block_invoke.151
- __61-[RTIInputSystemClient enumerateConnections:force:withBlock:]_block_invoke_2.152
- __62-[RTIInputSystemClient endAllowingRemoteTextInput:completion:]_block_invoke.144
- __73-[RTIInputSystemClient _endSessionWithID:forServices:options:completion:]_block_invoke.162
- __73-[RTIInputSystemClient _endSessionWithID:forServices:options:completion:]_block_invoke.165
- __73-[RTIInputSystemClient _endSessionWithID:forServices:options:completion:]_block_invoke.165.cold.1
- __75-[RTIInputSystemClient endRemoteTextInputSessionWithID:options:completion:]_block_invoke.182

```

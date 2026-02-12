## AppSSO

> `/System/Library/PrivateFrameworks/AppSSO.framework/Versions/A/AppSSO`

```diff

-483.1.1.0.0
-  __TEXT.__text: 0x30fe8
+483.40.14.0.0
+  __TEXT.__text: 0x314a0
   __TEXT.__auth_stubs: 0x4c0
   __TEXT.__objc_methlist: 0x1aec
   __TEXT.__const: 0x148
-  __TEXT.__gcc_except_tab: 0x1f98
-  __TEXT.__cstring: 0x3235
+  __TEXT.__gcc_except_tab: 0x2048
+  __TEXT.__cstring: 0x327c
   __TEXT.__dlopen_cstrs: 0x712
-  __TEXT.__oslogstring: 0x4982
-  __TEXT.__unwind_info: 0xe48
+  __TEXT.__oslogstring: 0x49e7
+  __TEXT.__unwind_info: 0xe50
   __TEXT.__objc_classname: 0x3be
   __TEXT.__objc_methname: 0x5054
   __TEXT.__objc_methtype: 0xad8

   __DATA_CONST.__objc_arraydata: 0x28
   __AUTH_CONST.__auth_got: 0x270
   __AUTH_CONST.__const: 0xff0
-  __AUTH_CONST.__cfstring: 0x1240
+  __AUTH_CONST.__cfstring: 0x1280
   __AUTH_CONST.__objc_const: 0x4138
   __AUTH_CONST.__objc_intobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH.__objc_data: 0x190
   __DATA.__objc_ivar: 0x174
   __DATA.__data: 0x670
-  __DATA.__bss: 0x248
+  __DATA.__bss: 0x240
   __DATA_DIRTY.__objc_data: 0x550
-  __DATA_DIRTY.__bss: 0x180
+  __DATA_DIRTY.__bss: 0x188
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /System/Library/PrivateFrameworks/ViewBridge.framework/Versions/A/ViewBridge
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 308CAD0F-4C2C-3029-A0F5-E4F098B20D2C
-  Functions: 1079
-  Symbols:   2605
+  UUID: 50D929C2-2F4D-39C9-A185-31AE1B5F840E
+  Functions: 1080
+  Symbols:   2607
   CStrings:  0
 
Symbols:
+ -[SOExtension checkAssociatedDomainsWithCache:].cold.5
+ -[SOExtension checkAssociatedDomainsWithCompletion:].cold.7
+ __104-[SOExtension beginUserRegistrationUsingUserName:authenticationMethod:options:extensionData:completion:]_block_invoke.162
+ __41-[SOExtension protocolVersionCompletion:]_block_invoke.168
+ __41-[SOExtension protocolVersionCompletion:]_block_invoke.168.cold.1
+ __45-[SOExtension supportedGrantTypesCompletion:]_block_invoke.167
+ __45-[SOExtension supportedGrantTypesCompletion:]_block_invoke.167.cold.1
+ __48-[SOExtension canPerformRegistrationCompletion:]_block_invoke.169
+ __51-[SOExtension registrationDidCancelWithCompletion:]_block_invoke.166
+ __51-[SOExtension registrationDidCancelWithCompletion:]_block_invoke.166.cold.1
+ __53-[SOExtension registrationDidCompleteWithCompletion:]_block_invoke.165
+ __53-[SOExtension registrationDidCompleteWithCompletion:]_block_invoke.165.cold.1
+ __58-[SOExtension supportedDeviceSigningAlgorithmsCompletion:]_block_invoke.173
+ __58-[SOExtension supportedDeviceSigningAlgorithmsCompletion:]_block_invoke.173.cold.1
+ __61-[SOExtension supportedDeviceEncryptionAlgorithmsCompletion:]_block_invoke.177
+ __61-[SOExtension supportedDeviceEncryptionAlgorithmsCompletion:]_block_invoke.177.cold.1
+ __62-[SOExtension displayNamesForGroups:extensionData:completion:]_block_invoke.182
+ __62-[SOExtension displayNamesForGroups:extensionData:completion:]_block_invoke.182.cold.1
+ __66-[SOExtension profilePictureForUserUsingExtensionData:completion:]_block_invoke.186
+ __66-[SOExtension profilePictureForUserUsingExtensionData:completion:]_block_invoke.186.cold.1
+ __72-[SOExtension supportedUserSecureEnclaveKeySigningAlgorithmsCompletion:]_block_invoke.178
+ __72-[SOExtension supportedUserSecureEnclaveKeySigningAlgorithmsCompletion:]_block_invoke.178.cold.1
+ __76-[SOExtension beginDeviceRegistrationUsingOptions:extensionData:completion:]_block_invoke.154
+ __81-[SOExtension keyWillRotateForKeyType:keyProxyEndpoint:extensionData:completion:]_block_invoke.179
+ __81-[SOExtension keyWillRotateForKeyType:keyProxyEndpoint:extensionData:completion:]_block_invoke.179.cold.1
- __104-[SOExtension beginUserRegistrationUsingUserName:authenticationMethod:options:extensionData:completion:]_block_invoke.155
- __41-[SOExtension protocolVersionCompletion:]_block_invoke.161
- __41-[SOExtension protocolVersionCompletion:]_block_invoke.161.cold.1
- __45-[SOExtension supportedGrantTypesCompletion:]_block_invoke.160
- __45-[SOExtension supportedGrantTypesCompletion:]_block_invoke.160.cold.1
- __48-[SOExtension canPerformRegistrationCompletion:]_block_invoke.162
- __51-[SOExtension registrationDidCancelWithCompletion:]_block_invoke.159
- __51-[SOExtension registrationDidCancelWithCompletion:]_block_invoke.159.cold.1
- __53-[SOExtension registrationDidCompleteWithCompletion:]_block_invoke.158
- __53-[SOExtension registrationDidCompleteWithCompletion:]_block_invoke.158.cold.1
- __58-[SOExtension supportedDeviceSigningAlgorithmsCompletion:]_block_invoke.166
- __58-[SOExtension supportedDeviceSigningAlgorithmsCompletion:]_block_invoke.166.cold.1
- __61-[SOExtension supportedDeviceEncryptionAlgorithmsCompletion:]_block_invoke.170
- __61-[SOExtension supportedDeviceEncryptionAlgorithmsCompletion:]_block_invoke.170.cold.1
- __62-[SOExtension displayNamesForGroups:extensionData:completion:]_block_invoke.175
- __62-[SOExtension displayNamesForGroups:extensionData:completion:]_block_invoke.175.cold.1
- __66-[SOExtension profilePictureForUserUsingExtensionData:completion:]_block_invoke.179
- __66-[SOExtension profilePictureForUserUsingExtensionData:completion:]_block_invoke.179.cold.1
- __72-[SOExtension supportedUserSecureEnclaveKeySigningAlgorithmsCompletion:]_block_invoke.171
- __72-[SOExtension supportedUserSecureEnclaveKeySigningAlgorithmsCompletion:]_block_invoke.171.cold.1
- __76-[SOExtension beginDeviceRegistrationUsingOptions:extensionData:completion:]_block_invoke.147
- __81-[SOExtension keyWillRotateForKeyType:keyProxyEndpoint:extensionData:completion:]_block_invoke.172
- __81-[SOExtension keyWillRotateForKeyType:keyProxyEndpoint:extensionData:completion:]_block_invoke.172.cold.1

```

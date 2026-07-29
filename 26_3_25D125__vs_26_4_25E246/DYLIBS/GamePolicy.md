## GamePolicy

> `/System/Library/PrivateFrameworks/GamePolicy.framework/Versions/A/GamePolicy`

```diff

-3.3.3.0.0
-  __TEXT.__text: 0x17524
+3.4.5.0.0
+  __TEXT.__text: 0x17568
   __TEXT.__auth_stubs: 0xaf0
-  __TEXT.__objc_methlist: 0xef4
-  __TEXT.__const: 0xd20
-  __TEXT.__cstring: 0x19d6
-  __TEXT.__gcc_except_tab: 0x90
-  __TEXT.__oslogstring: 0x241
+  __TEXT.__objc_methlist: 0xfbc
+  __TEXT.__const: 0xd40
+  __TEXT.__cstring: 0xc06
+  __TEXT.__gcc_except_tab: 0xb0
+  __TEXT.__oslogstring: 0x271
   __TEXT.__dlopen_cstrs: 0x66
-  __TEXT.__swift5_typeref: 0x561
-  __TEXT.__swift5_fieldmd: 0x54c
+  __TEXT.__swift5_typeref: 0x593
+  __TEXT.__swift5_fieldmd: 0x564
   __TEXT.__constg_swiftt: 0xb2c
   __TEXT.__swift5_builtin: 0x3c
-  __TEXT.__swift5_reflstr: 0x488
+  __TEXT.__swift5_reflstr: 0x4a8
   __TEXT.__swift5_assocty: 0x60
   __TEXT.__swift5_proto: 0x60
   __TEXT.__swift5_types: 0x78
   __TEXT.__swift5_protos: 0xc
   __TEXT.__swift5_capture: 0x30
-  __TEXT.__unwind_info: 0x898
-  __TEXT.__eh_frame: 0x118
-  __TEXT.__objc_classname: 0x139
-  __TEXT.__objc_methname: 0x14cf
-  __TEXT.__objc_methtype: 0x1e3
-  __TEXT.__objc_stubs: 0xa20
-  __DATA_CONST.__got: 0x1e8
-  __DATA_CONST.__const: 0x2c8
-  __DATA_CONST.__objc_classlist: 0x110
+  __TEXT.__unwind_info: 0x8d8
+  __TEXT.__eh_frame: 0xb8
+  __TEXT.__objc_classname: 0x7c6
+  __TEXT.__objc_methname: 0x1caf
+  __TEXT.__objc_methtype: 0x69b
+  __TEXT.__objc_stubs: 0xd20
+  __DATA_CONST.__got: 0x1f0
+  __DATA_CONST.__const: 0x2d0
+  __DATA_CONST.__objc_classlist: 0x118
   __DATA_CONST.__objc_protolist: 0x80
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x538
+  __DATA_CONST.__objc_selrefs: 0x580
   __DATA_CONST.__objc_protorefs: 0x60
-  __DATA_CONST.__objc_superrefs: 0x40
+  __DATA_CONST.__objc_superrefs: 0x48
   __AUTH_CONST.__auth_got: 0x588
   __AUTH_CONST.__auth_ptr: 0x210
-  __AUTH_CONST.__const: 0x700
-  __AUTH_CONST.__cfstring: 0x240
-  __AUTH_CONST.__objc_const: 0x24b8
-  __AUTH.__objc_data: 0xe30
-  __AUTH.__data: 0x680
-  __DATA.__objc_ivar: 0x94
-  __DATA.__data: 0x4e8
+  __AUTH_CONST.__const: 0x708
+  __AUTH_CONST.__cfstring: 0x280
+  __AUTH_CONST.__objc_const: 0x2670
+  __AUTH.__objc_data: 0xe80
+  __AUTH.__data: 0x670
+  __DATA.__objc_ivar: 0xa4
+  __DATA.__data: 0x4b0
   __DATA.__bss: 0xbb0
-  __DATA_DIRTY.__objc_data: 0x6a0
-  __DATA_DIRTY.__data: 0x1d8
+  __DATA_DIRTY.__objc_data: 0x6a8
+  __DATA_DIRTY.__data: 0x218
   __DATA_DIRTY.__bss: 0x48
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 40BD2B5E-8545-386C-8042-654B1A9C1728
-  Functions: 992
-  Symbols:   935
+  UUID: 0821245A-17B8-3964-8D0D-8C5560F77DEE
+  Functions: 1010
+  Symbols:   995
   CStrings:  0
 
Symbols:
+ +[GPGameLibrary libraryForUserIdentifier:]
+ +[GameMetadataHints supportsSecureCoding]
+ -[GPGameLibrary _onqueue_connectToXPCService].cold.1
+ -[GPGameLibrary initWithUserIdentifier:]
+ -[GPGameLibraryApp gameMetadataHints]
+ -[GPGameLibraryApp initWithPersistentIdentifier:bundleID:adamID:isGame:gameMetadataHints:]
+ -[GameMetadataHints .cxx_destruct]
+ -[GameMetadataHints displayName]
+ -[GameMetadataHints encodeWithCoder:]
+ -[GameMetadataHints executableURL]
+ -[GameMetadataHints initWithCoder:]
+ -[GameMetadataHints initWithDisplayName:executableURL:]
+ -[GameMetadataHints init]
+ GCC_except_table52
+ GCC_except_table7
+ OBJC_IVAR_$_GPGameLibrary._userIdentifier
+ OBJC_IVAR_$_GPGameLibraryApp._gameMetadataHints
+ OBJC_IVAR_$_GameMetadataHints._displayName
+ OBJC_IVAR_$_GameMetadataHints._executableURL
+ _OBJC_CLASS_$_GameMetadataHints
+ _OBJC_CLASS_$_NSURL
+ _OBJC_METACLASS_$_GameMetadataHints
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ _PROTOCOLS_GamingMetadataModel.25
+ _PROTOCOLS__GamePolicyAssertion_Attribute.16
+ _PROTOCOLS__TtC10GamePolicy19GamePolicyAssertion.10
+ _PROTOCOLS___GamePolicyAgentUpdateGameEvent.16
+ __OBJC_$_CLASS_METHODS_GameMetadataHints
+ __OBJC_$_CLASS_PROP_LIST_GameMetadataHints
+ __OBJC_$_INSTANCE_METHODS_GameMetadataHints
+ __OBJC_$_INSTANCE_VARIABLES_GameMetadataHints
+ __OBJC_$_PROP_LIST_GameMetadataHints
+ __OBJC_CLASS_PROTOCOLS_$_GameMetadataHints
+ __OBJC_CLASS_RO_$_GameMetadataHints
+ __OBJC_METACLASS_RO_$_GameMetadataHints
+ ___40-[GPGameLibrary initWithUserIdentifier:]_block_invoke
+ ___swift_memcpy48_8
+ _geteuid
+ _objc_alloc_init
+ _objc_msgSend$compare:
+ _objc_msgSend$containsValueForKey:
+ _objc_msgSend$copy
+ _objc_msgSend$decodeObjectForKey:
+ _objc_msgSend$defaultCenter
+ _objc_msgSend$description
+ _objc_msgSend$displayName
+ _objc_msgSend$executableURL
+ _objc_msgSend$gameMetadataHints
+ _objc_msgSend$getValue:size:
+ _objc_msgSend$init
+ _objc_msgSend$initWithBytes:length:
+ _objc_msgSend$initWithDisplayName:executableURL:
+ _objc_msgSend$initWithPersistentIdentifier:bundleID:adamID:isGame:gameMetadataHints:
+ _objc_msgSend$initWithUnsignedInt:
+ _objc_msgSend$initWithUnsignedInteger:
+ _objc_msgSend$initWithUserIdentifier:
+ _objc_msgSend$initializeGameLibraryWithUserIdentifier:
+ _objc_msgSend$interfaceWithProtocol:
+ _objc_msgSend$postNotification:
+ _objc_msgSend$requestLaunchGamesApp
+ _objc_msgSend$setClasses:forSelector:argumentIndex:ofReply:
+ _objc_msgSend$sleepForTimeInterval:
+ _objc_msgSend$unsignedIntValue
+ _objc_msgSend$unsignedIntegerValue
+ _symbolic So17GameMetadataHintsCSg
+ _symbolic So17GameMetadataHintsCm
- GCC_except_table5
- _PROTOCOLS_GamingMetadataModel.24
- _PROTOCOLS__GamePolicyAssertion_Attribute.15
- _PROTOCOLS__TtC10GamePolicy19GamePolicyAssertion.9
- _PROTOCOLS___GamePolicyAgentUpdateGameEvent.10
- ___21-[GPGameLibrary init]_block_invoke
- ___swift_memcpy33_8
- _malloc
- _objc_msgSend$initWithPersistentIdentifier:bundleID:adamID:isGame:

```

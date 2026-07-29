## TVRemoteCore

> `/System/Library/PrivateFrameworks/TVRemoteCore.framework/Versions/A/TVRemoteCore`

```diff

-548.30.4.0.0
-  __TEXT.__text: 0x4700c
-  __TEXT.__auth_stubs: 0x500
-  __TEXT.__objc_methlist: 0x58a4
+548.40.47.0.0
+  __TEXT.__text: 0x48f4c
+  __TEXT.__auth_stubs: 0x4f0
+  __TEXT.__objc_methlist: 0x58e4
   __TEXT.__const: 0x230
-  __TEXT.__gcc_except_tab: 0xbe8
-  __TEXT.__cstring: 0x2f18
-  __TEXT.__oslogstring: 0x6587
-  __TEXT.__unwind_info: 0xfd8
+  __TEXT.__gcc_except_tab: 0xbfc
+  __TEXT.__cstring: 0x2f33
+  __TEXT.__oslogstring: 0x65d9
+  __TEXT.__unwind_info: 0x14c0
   __TEXT.__objc_classname: 0x7f3
-  __TEXT.__objc_methname: 0xc2b1
+  __TEXT.__objc_methname: 0xc311
   __TEXT.__objc_methtype: 0x206b
-  __TEXT.__objc_stubs: 0x7ac0
+  __TEXT.__objc_stubs: 0x7b00
   __DATA_CONST.__got: 0x448
-  __DATA_CONST.__const: 0x6e0
+  __DATA_CONST.__const: 0x6f8
   __DATA_CONST.__objc_classlist: 0x210
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0xc8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2d08
+  __DATA_CONST.__objc_selrefs: 0x2d18
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x198
   __DATA_CONST.__objc_arraydata: 0x110
-  __AUTH_CONST.__auth_got: 0x290
+  __AUTH_CONST.__auth_got: 0x288
   __AUTH_CONST.__const: 0x1260
-  __AUTH_CONST.__cfstring: 0x3de0
-  __AUTH_CONST.__objc_const: 0x86a8
+  __AUTH_CONST.__cfstring: 0x3e40
+  __AUTH_CONST.__objc_const: 0x86f0
   __AUTH_CONST.__objc_intobj: 0x258
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH_CONST.__objc_doubleobj: 0x50
   __AUTH.__objc_data: 0x13b0
-  __DATA.__objc_ivar: 0x5a8
+  __DATA.__objc_ivar: 0x5ac
   __DATA.__data: 0x970
   __DATA.__bss: 0xf8
   __DATA_DIRTY.__objc_data: 0xf0

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: A71F6347-60B1-3DFB-B74D-9A3060248DB2
-  Functions: 1872
-  Symbols:   4391
+  UUID: DE20BF74-CDA5-3AED-998C-EB4669DE9ECE
+  Functions: 1882
+  Symbols:   4433
   CStrings:  0
 
Symbols:
+ -[TVRCRPCompanionLinkClientWrapper negotiatedVersion]
+ -[TVRCRPCompanionLinkClientWrapper setNegotiatedVersion:]
+ -[TVRCRapportDeviceImpl negotiatedVersion]
+ -[TVRXDevice negotiatedVersion]
+ OBJC_IVAR_$_TVRCRPCompanionLinkClientWrapper._negotiatedVersion
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _TVRCCurrentProtocolVersion
+ _TVRCLuckierEAlignedVersion
+ _TVRCProtocolVersionKey
+ __60-[TVRCRPCompanionLinkClientWrapper _launchApplicationOrURL:]_block_invoke.177
+ __60-[TVRCRPCompanionLinkClientWrapper _launchApplicationOrURL:]_block_invoke.177.cold.1
+ __60-[TVRCRPCompanionLinkClientWrapper _setupMediaEventsManager]_block_invoke.140
+ __60-[TVRCRPCompanionLinkClientWrapper _setupMediaEventsManager]_block_invoke.140.cold.1
+ __63-[TVRCRPCompanionLinkClientWrapper _handleSideEffectsForEvent:]_block_invoke.168
+ __63-[TVRCRPCompanionLinkClientWrapper _handleSideEffectsForEvent:]_block_invoke.168.cold.1
+ __63-[TVRCRPCompanionLinkClientWrapper _handleSideEffectsForEvent:]_block_invoke.169
+ __63-[TVRCRPCompanionLinkClientWrapper _handleSideEffectsForEvent:]_block_invoke.169.cold.1
+ __63-[TVRCRPCompanionLinkClientWrapper _handleSideEffectsForEvent:]_block_invoke.170
+ __63-[TVRCRPCompanionLinkClientWrapper _handleSideEffectsForEvent:]_block_invoke.170.cold.1
+ __66-[TVRCRPCompanionLinkClientWrapper _setupLegacyMediaEventsManager]_block_invoke.144
+ __66-[TVRCRPCompanionLinkClientWrapper _setupLegacyMediaEventsManager]_block_invoke.144.cold.1
+ __block_literal_global.146
+ __block_literal_global.164
+ _objc_msgSend$negotiatedVersion
+ _objc_msgSend$setNegotiatedVersion:
- __60-[TVRCRPCompanionLinkClientWrapper _launchApplicationOrURL:]_block_invoke.174
- __60-[TVRCRPCompanionLinkClientWrapper _launchApplicationOrURL:]_block_invoke.174.cold.1
- __60-[TVRCRPCompanionLinkClientWrapper _setupMediaEventsManager]_block_invoke.137
- __60-[TVRCRPCompanionLinkClientWrapper _setupMediaEventsManager]_block_invoke.137.cold.1
- __63-[TVRCRPCompanionLinkClientWrapper _handleSideEffectsForEvent:]_block_invoke.165
- __63-[TVRCRPCompanionLinkClientWrapper _handleSideEffectsForEvent:]_block_invoke.165.cold.1
- __63-[TVRCRPCompanionLinkClientWrapper _handleSideEffectsForEvent:]_block_invoke.166
- __63-[TVRCRPCompanionLinkClientWrapper _handleSideEffectsForEvent:]_block_invoke.166.cold.1
- __63-[TVRCRPCompanionLinkClientWrapper _handleSideEffectsForEvent:]_block_invoke.167
- __63-[TVRCRPCompanionLinkClientWrapper _handleSideEffectsForEvent:]_block_invoke.167.cold.1
- __66-[TVRCRPCompanionLinkClientWrapper _setupLegacyMediaEventsManager]_block_invoke.141
- __66-[TVRCRPCompanionLinkClientWrapper _setupLegacyMediaEventsManager]_block_invoke.141.cold.1
- __block_literal_global.143
- __block_literal_global.161
- _objc_retainAutoreleaseReturnValue

```

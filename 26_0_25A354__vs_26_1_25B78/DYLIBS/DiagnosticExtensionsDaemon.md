## DiagnosticExtensionsDaemon

> `/System/Library/PrivateFrameworks/DiagnosticExtensionsDaemon.framework/Versions/A/DiagnosticExtensionsDaemon`

```diff

-204.0.0.0.0
-  __TEXT.__text: 0x7ea54
-  __TEXT.__auth_stubs: 0xa60
-  __TEXT.__objc_methlist: 0x6a5c
-  __TEXT.__const: 0x320
-  __TEXT.__cstring: 0x5165
-  __TEXT.__gcc_except_tab: 0x1dd8
-  __TEXT.__oslogstring: 0x8559
+205.2.0.0.0
+  __TEXT.__text: 0x7f238
+  __TEXT.__auth_stubs: 0xa50
+  __TEXT.__objc_methlist: 0x6aac
+  __TEXT.__const: 0x33a
+  __TEXT.__cstring: 0x5135
+  __TEXT.__gcc_except_tab: 0x1dcc
+  __TEXT.__oslogstring: 0x8609
   __TEXT.__ustring: 0xc
   __TEXT.__constg_swiftt: 0x60
   __TEXT.__swift5_typeref: 0x42

   __TEXT.__swift5_reflstr: 0x80
   __TEXT.__swift5_proto: 0x4
   __TEXT.__swift5_types: 0x8
-  __TEXT.__unwind_info: 0x1be0
+  __TEXT.__unwind_info: 0x1bd8
   __TEXT.__eh_frame: 0x48
-  __TEXT.__objc_classname: 0x894
-  __TEXT.__objc_methname: 0xefa6
-  __TEXT.__objc_methtype: 0x2394
-  __TEXT.__objc_stubs: 0xbec0
+  __TEXT.__objc_classname: 0x896
+  __TEXT.__objc_methname: 0xf16f
+  __TEXT.__objc_methtype: 0x23eb
+  __TEXT.__objc_stubs: 0xbfa0
   __DATA_CONST.__got: 0x6b0
   __DATA_CONST.__const: 0xa48
   __DATA_CONST.__objc_classlist: 0x268
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0xd8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3970
+  __DATA_CONST.__objc_selrefs: 0x39b0
   __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__objc_superrefs: 0x1a8
   __DATA_CONST.__objc_arraydata: 0x48
-  __AUTH_CONST.__auth_got: 0x540
+  __AUTH_CONST.__auth_got: 0x538
   __AUTH_CONST.__auth_ptr: 0x48
   __AUTH_CONST.__const: 0x2210
   __AUTH_CONST.__cfstring: 0x4ac0
-  __AUTH_CONST.__objc_const: 0x128a8
+  __AUTH_CONST.__objc_const: 0x12930
   __AUTH_CONST.__objc_arrayobj: 0x78
   __AUTH_CONST.__objc_intobj: 0x348
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH.__objc_data: 0xfb0
   __AUTH.__data: 0xb8
-  __DATA.__objc_ivar: 0x5a8
+  __DATA.__objc_ivar: 0x5b0
   __DATA.__data: 0xa70
   __DATA.__bss: 0x240
   __DATA_DIRTY.__objc_data: 0x8c0

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: CAF250E3-0A5A-31FA-A285-B448B526CBFC
-  Functions: 2811
-  Symbols:   6823
+  UUID: 7C5066F1-BE48-3E40-974E-957DDB4637B5
+  Functions: 2819
+  Symbols:   6838
   CStrings:  0
 
Symbols:
+ -[DEDBugSession hasLocalizedTextDataInCache]
+ -[DEDBugSession populateLocalizedTextDataForExtensions:]
+ -[DEDBugSession populateLocalizedTextDataForExtensions:].cold.1
+ -[DEDBugSession populateLocalizedTextDataForExtensions:].cold.2
+ -[DEDBugSession setHasLocalizedTextDataInCache:]
+ -[DEDBugSession updateCachedExtensionsWithLocalizedTextData:]
+ -[DEDBugSession updateCachedExtensionsWithLocalizedTextData:].cold.1
+ -[DEDExtension localizedCustomerConsentText]
+ -[DEDExtension setLocalizedCustomerConsentText:]
+ GCC_except_table114
+ GCC_except_table118
+ GCC_except_table119
+ GCC_except_table130
+ GCC_except_table131
+ GCC_except_table134
+ GCC_except_table143
+ GCC_except_table146
+ GCC_except_table210
+ GCC_except_table217
+ GCC_except_table77
+ GCC_except_table84
+ OBJC_IVAR_$_DEDBugSession._hasLocalizedTextDataInCache
+ OBJC_IVAR_$_DEDExtension._localizedCustomerConsentText
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_9
+ __27-[DEDDaemon commitSession:]_block_invoke.143
+ __27-[DEDDaemon commitSession:]_block_invoke.148
+ __27-[DEDDaemon commitSession:]_block_invoke.148.cold.1
+ __44-[DEDRadarFinisher processVerifyTaskResults]_block_invoke.167
+ __44-[DEDRadarFinisher processVerifyTaskResults]_block_invoke.172
+ __45-[DEDDaemon terminateExtension:info:session:]_block_invoke.118
+ __47-[DEDController purgeStaleSessions:completion:]_block_invoke.131
+ __47-[DEDController purgeStaleSessions:completion:]_block_invoke.131.cold.1
+ __47-[DEDController purgeStaleSessions:completion:]_block_invoke.132
+ __47-[DEDController purgeStaleSessions:completion:]_block_invoke.138
+ __54-[DEDController idsInbound_devicesChanged:completion:]_block_invoke.72
+ __55-[DEDBugSession hasCollected:isCollecting:identifiers:]_block_invoke.132
+ __55-[DEDBugSession hasCollected:isCollecting:identifiers:]_block_invoke.134
+ __56-[DEDBugSession ongoingCollectOperationsWithOperations:]_block_invoke.154
+ __56-[DEDController xpcInbound_discoverAllAvailableDevices:]_block_invoke.57
+ __56-[DEDController xpcInbound_discoverAllAvailableDevices:]_block_invoke.59
+ __56-[DEDController xpcInbound_discoverAllAvailableDevices:]_block_invoke_2.58
+ __59-[DEDDaemon _syncSessionStatusWithSession:withIdentifiers:]_block_invoke.167
+ __59-[DEDDaemon _syncSessionStatusWithSession:withIdentifiers:]_block_invoke.172
+ __59-[DEDDaemon _syncSessionStatusWithSession:withIdentifiers:]_block_invoke.176
+ __72-[DEDDaemon _startDiagnosticWithIdentifier:parameters:session:runSetup:]_block_invoke.108
+ __87-[DEDController startBugSessionWithIdentifier:configuration:caller:target:fromInbound:]_block_invoke.100
+ __87-[DEDController startBugSessionWithIdentifier:configuration:caller:target:fromInbound:]_block_invoke.103
+ __87-[DEDController startBugSessionWithIdentifier:configuration:caller:target:fromInbound:]_block_invoke.103.cold.1
+ __87-[DEDController startBugSessionWithIdentifier:configuration:caller:target:fromInbound:]_block_invoke.104
+ __87-[DEDController startBugSessionWithIdentifier:configuration:caller:target:fromInbound:]_block_invoke.82
+ __87-[DEDController startBugSessionWithIdentifier:configuration:caller:target:fromInbound:]_block_invoke.82.cold.1
+ __87-[DEDController startBugSessionWithIdentifier:configuration:caller:target:fromInbound:]_block_invoke.97
+ __87-[DEDController startBugSessionWithIdentifier:configuration:caller:target:fromInbound:]_block_invoke.97.cold.1
+ ___block_descriptor_48_e8_32s40w_e17_v16?0"NSArray"8l
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.121
+ __block_literal_global.139
+ __block_literal_global.156
+ __block_literal_global.158
+ __block_literal_global.216
+ __block_literal_global.217
+ __block_literal_global.284
+ __block_literal_global.288
+ __block_literal_global.336
+ _objc_msgSend$hasLocalizedTextDataInCache
+ _objc_msgSend$localizedCustomerConsentText
+ _objc_msgSend$localizedCustomerConsentTextWithLocalization:
+ _objc_msgSend$populateLocalizedTextDataForExtensions:
+ _objc_msgSend$setHasLocalizedTextDataInCache:
+ _objc_msgSend$setLocalizedCustomerConsentText:
+ _objc_msgSend$updateCachedExtensionsWithLocalizedTextData:
- GCC_except_table104
- GCC_except_table116
- GCC_except_table117
- GCC_except_table120
- GCC_except_table126
- GCC_except_table127
- GCC_except_table132
- GCC_except_table145
- GCC_except_table148
- GCC_except_table162
- GCC_except_table206
- GCC_except_table219
- GCC_except_table76
- GCC_except_table88
- GCC_except_table94
- __27-[DEDDaemon commitSession:]_block_invoke.137
- __27-[DEDDaemon commitSession:]_block_invoke.142
- __27-[DEDDaemon commitSession:]_block_invoke.142.cold.1
- __44-[DEDRadarFinisher processVerifyTaskResults]_block_invoke.161
- __44-[DEDRadarFinisher processVerifyTaskResults]_block_invoke.166
- __45-[DEDDaemon terminateExtension:info:session:]_block_invoke.112
- __47-[DEDController purgeStaleSessions:completion:]_block_invoke.133
- __47-[DEDController purgeStaleSessions:completion:]_block_invoke.133.cold.1
- __47-[DEDController purgeStaleSessions:completion:]_block_invoke.134
- __47-[DEDController purgeStaleSessions:completion:]_block_invoke.140
- __54-[DEDController idsInbound_devicesChanged:completion:]_block_invoke.74
- __55-[DEDBugSession hasCollected:isCollecting:identifiers:]_block_invoke.129
- __55-[DEDBugSession hasCollected:isCollecting:identifiers:]_block_invoke.131
- __56-[DEDBugSession ongoingCollectOperationsWithOperations:]_block_invoke.151
- __56-[DEDController xpcInbound_discoverAllAvailableDevices:]_block_invoke.58
- __56-[DEDController xpcInbound_discoverAllAvailableDevices:]_block_invoke.62
- __56-[DEDController xpcInbound_discoverAllAvailableDevices:]_block_invoke_2.55
- __56-[DEDController xpcInbound_discoverAllAvailableDevices:]_block_invoke_2.59
- __56-[DEDController xpcInbound_discoverAllAvailableDevices:]_block_invoke_2.61
- __59-[DEDDaemon _syncSessionStatusWithSession:withIdentifiers:]_block_invoke.160
- __59-[DEDDaemon _syncSessionStatusWithSession:withIdentifiers:]_block_invoke.161
- __59-[DEDDaemon _syncSessionStatusWithSession:withIdentifiers:]_block_invoke.170
- __72-[DEDDaemon _startDiagnosticWithIdentifier:parameters:session:runSetup:]_block_invoke.102
- __87-[DEDController startBugSessionWithIdentifier:configuration:caller:target:fromInbound:]_block_invoke.101
- __87-[DEDController startBugSessionWithIdentifier:configuration:caller:target:fromInbound:]_block_invoke.102
- __87-[DEDController startBugSessionWithIdentifier:configuration:caller:target:fromInbound:]_block_invoke.105.cold.1
- __87-[DEDController startBugSessionWithIdentifier:configuration:caller:target:fromInbound:]_block_invoke.108
- __87-[DEDController startBugSessionWithIdentifier:configuration:caller:target:fromInbound:]_block_invoke.109
- __87-[DEDController startBugSessionWithIdentifier:configuration:caller:target:fromInbound:]_block_invoke.84
- __87-[DEDController startBugSessionWithIdentifier:configuration:caller:target:fromInbound:]_block_invoke.84.cold.1
- __87-[DEDController startBugSessionWithIdentifier:configuration:caller:target:fromInbound:]_block_invoke.99.cold.1
- ___block_descriptor_40_e8_32w_e17_v16?0"NSArray"8l
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.123
- __block_literal_global.133
- __block_literal_global.137
- __block_literal_global.147
- __block_literal_global.155
- __block_literal_global.210
- __block_literal_global.214
- __block_literal_global.282
- __block_literal_global.286
- __block_literal_global.330
- _dispatch_group_async

```

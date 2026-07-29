## PowerUI

> `/System/Library/PrivateFrameworks/PowerUI.framework/Versions/A/PowerUI`

```diff

-696.60.4.0.0
-  __TEXT.__text: 0xc47a8
-  __TEXT.__auth_stubs: 0x8b0
-  __TEXT.__objc_methlist: 0x1b0b4
-  __TEXT.__const: 0x620
-  __TEXT.__cstring: 0xd222
-  __TEXT.__oslogstring: 0xa0b0
-  __TEXT.__gcc_except_tab: 0xef0
-  __TEXT.__unwind_info: 0x1a80
+702.100.15.0.0
+  __TEXT.__text: 0xc843c
+  __TEXT.__auth_stubs: 0x8a0
+  __TEXT.__objc_methlist: 0x1b1e4
+  __TEXT.__const: 0x658
+  __TEXT.__cstring: 0xd25e
+  __TEXT.__oslogstring: 0xa474
+  __TEXT.__gcc_except_tab: 0xed4
+  __TEXT.__unwind_info: 0x20a8
   __TEXT.__objc_classname: 0xb20
-  __TEXT.__objc_methname: 0x3bf6a
-  __TEXT.__objc_methtype: 0x3936
-  __TEXT.__objc_stubs: 0xb940
+  __TEXT.__objc_methname: 0x3c210
+  __TEXT.__objc_methtype: 0x3970
+  __TEXT.__objc_stubs: 0xba00
   __DATA_CONST.__got: 0x458
   __DATA_CONST.__const: 0x588
   __DATA_CONST.__objc_classlist: 0x350
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4df0
+  __DATA_CONST.__objc_selrefs: 0x4e70
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x320
-  __DATA_CONST.__objc_arraydata: 0x70b0
-  __AUTH_CONST.__auth_got: 0x468
+  __DATA_CONST.__objc_arraydata: 0x70d8
+  __AUTH_CONST.__auth_got: 0x460
   __AUTH_CONST.__auth_ptr: 0x40
-  __AUTH_CONST.__const: 0x1670
-  __AUTH_CONST.__cfstring: 0xbe20
-  __AUTH_CONST.__objc_const: 0x34e18
-  __AUTH_CONST.__objc_intobj: 0x948
-  __AUTH_CONST.__objc_arrayobj: 0x480
+  __AUTH_CONST.__const: 0x16d0
+  __AUTH_CONST.__cfstring: 0xbea0
+  __AUTH_CONST.__objc_const: 0x34f48
+  __AUTH_CONST.__objc_intobj: 0x9a8
+  __AUTH_CONST.__objc_arrayobj: 0x498
   __AUTH_CONST.__objc_dictobj: 0x2d0
   __AUTH_CONST.__objc_doubleobj: 0x70
   __AUTH_CONST.__objc_floatobj: 0x10
-  __AUTH.__objc_data: 0x1900
-  __DATA.__objc_ivar: 0x3c00
+  __AUTH.__objc_data: 0x18b0
+  __DATA.__objc_ivar: 0x3c10
   __DATA.__data: 0x518
   __DATA.__bss: 0xc0
-  __DATA_DIRTY.__objc_data: 0x820
+  __DATA_DIRTY.__objc_data: 0x870
   __DATA_DIRTY.__data: 0x10
   __DATA_DIRTY.__bss: 0x1a0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 832FC5E0-1D0D-3621-AD1F-7DBA5BEF37DA
-  Functions: 9721
-  Symbols:   16716
+  UUID: 04E89609-9C9B-30DB-82C0-F16D5E746F57
+  Functions: 9778
+  Symbols:   16834
   CStrings:  0
 
Symbols:
+ +[PowerUISmartChargeUtilities dateForPreferenceKey:inDomain:].cold.1
+ +[PowerUISmartChargeUtilities numberForPreferenceKey:inDomain:].cold.1
+ +[PowerUISmartChargeUtilities readDictForPreferenceKey:inDomain:].cold.1
+ +[PowerUISmartChargeUtilities readStringForPreferenceKey:inDomain:].cold.1
+ -[PowerUIChargingController readNumberForPreferenceKey:].cold.1
+ -[PowerUISmartChargeClient availableChargeLimitsWithError:]
+ -[PowerUISmartChargeClient availableChargeLimitsWithHandler:]
+ -[PowerUISmartChargeClient temporarilyOverrideMCLTargetSoC:error:]
+ -[PowerUISmartChargeClient temporarilyOverrideMCLTargetSoC:withHandler:]
+ -[PowerUISmartChargeManager availableChargeLimitsWithHandler:]
+ -[PowerUISmartChargeManager availableChargeLimits]
+ -[PowerUISmartChargeManager clearMCLOverride]
+ -[PowerUISmartChargeManager client:temporarilyOverrideMCLTargetSoC:withHandler:]
+ -[PowerUISmartChargeManager client:temporarilyOverrideMCLTargetSoC:withHandler:].cold.1
+ -[PowerUISmartChargeManager client:temporarilyOverrideMCLTargetSoC:withHandler:].cold.2
+ -[PowerUISmartChargeManager deocCacheCurrentStateLock]
+ -[PowerUISmartChargeManager loadModeOfOperation]
+ -[PowerUISmartChargeManager mclOverridenUntilDate]
+ -[PowerUISmartChargeManager modeOfOperation]
+ -[PowerUISmartChargeManager readDateForPreferenceKey:].cold.1
+ -[PowerUISmartChargeManager readNumberForPreferenceKey:].cold.1
+ -[PowerUISmartChargeManager readStringForPreferenceKey:].cold.1
+ -[PowerUISmartChargeManager savedMCLTargetSoC]
+ -[PowerUISmartChargeManager setDeocCacheCurrentStateLock:]
+ -[PowerUISmartChargeManager setFullChargeDeadline:forDesktopMode:]
+ -[PowerUISmartChargeManager setMclOverridenUntilDate:]
+ -[PowerUISmartChargeManager setModeOfOperation:]
+ -[PowerUISmartChargeManager setSavedMCLTargetSoC:]
+ -[PowerUISmartChargeManager temporarilyOverrideMCLTargetSoC:]
+ -[PowerUISmartChargeManagerUnsupported availableChargeLimitsWithHandler:]
+ -[PowerUISmartChargeManagerUnsupported availableChargeLimits]
+ -[PowerUISmartChargeManagerUnsupported client:temporarilyOverrideMCLTargetSoC:withHandler:]
+ GCC_except_table100
+ GCC_except_table104
+ GCC_except_table120
+ GCC_except_table123
+ GCC_except_table133
+ GCC_except_table139
+ GCC_except_table146
+ OBJC_IVAR_$_PowerUISmartChargeManager._deocCacheCurrentStateLock
+ OBJC_IVAR_$_PowerUISmartChargeManager._mclOverridenUntilDate
+ OBJC_IVAR_$_PowerUISmartChargeManager._modeOfOperation
+ OBJC_IVAR_$_PowerUISmartChargeManager._savedMCLTargetSoC
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ _OUTLINED_FUNCTION_18
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.716
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.739
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.754
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.768
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.770
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.774
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.781
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.781.cold.1
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.785
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.785.cold.1
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.786
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.786.cold.1
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke_2.740
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke_2.746
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke_2.759
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke_2.763
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke_2.776
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke_3.748
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke_3.748.cold.1
+ __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke_3.778
+ __34-[PowerUISmartChargeClient status]_block_invoke.140
+ __40-[PowerUISmartChargeManager disableDEoC]_block_invoke.1731
+ __42-[PowerUISmartChargeClient powerLogStatus]_block_invoke.144
+ __43-[PowerUISmartChargeClient setDesktopMode:]_block_invoke.192
+ __43-[PowerUISmartChargeClient setState:error:]_block_invoke.136
+ __44-[PowerUISmartChargeClient resetDesktopMode]_block_invoke.195
+ __44-[PowerUISmartChargeManager recordAnalytics]_block_invoke.1094
+ __44-[PowerUISmartChargeManager recordAnalytics]_block_invoke.1113
+ __44-[PowerUISmartChargeManager recordAnalytics]_block_invoke.1117
+ __44-[PowerUISmartChargeManager recordAnalytics]_block_invoke.1118
+ __46-[PowerUISmartChargeClient setMCLLimit:error:]_block_invoke.163
+ __46-[PowerUISmartChargeManager reportMonthlyData]_block_invoke.859
+ __47-[PowerUISmartChargeClient fullChargeDeadline:]_block_invoke.147
+ __51-[PowerUISmartChargeClient resetEngagementOverride]_block_invoke.191
+ __52-[PowerUISmartChargeClient lastUsedLeewayWithError:]_block_invoke.199
+ __52-[PowerUISmartChargeClient lastUsedLeewayWithError:]_block_invoke.199.cold.1
+ __57-[PowerUISmartChargeManager client:setState:withHandler:]_block_invoke.1706
+ __60-[PowerUISmartChargeClient isSmartChargingCurrentlyEnabled:]_block_invoke.134
+ __66-[PowerUISmartChargeClient legacy_client_isOBCEngagedWithHandler:]_block_invoke.158
+ __76-[PowerUISmartChargeClient engageFrom:until:repeatUntil:overrideAllSignals:]_block_invoke.187
+ __76-[PowerUISmartChargeClient engageFrom:until:repeatUntil:overrideAllSignals:]_block_invoke.187.cold.1
+ __80-[PowerUISmartChargeManager checkWhetherMCLTempDisablementCanBeClearedOnPlugin:]_block_invoke.1721
+ __87-[PowerUISmartChargeClient isOBCEngaged:chargeLimit:chargingOverrideAllowed:withError:]_block_invoke.183
+ __87-[PowerUISmartChargeClient isOBCEngaged:chargeLimit:chargingOverrideAllowed:withError:]_block_invoke.183.cold.1
+ __87-[PowerUISmartChargeClient simulateCurrentOutputAsOfDate:overrideAllSignals:withError:]_block_invoke.196
+ __87-[PowerUISmartChargeClient simulateCurrentOutputAsOfDate:overrideAllSignals:withError:]_block_invoke.196.cold.1
+ __94-[PowerUISmartChargeClient isOBCEngaged:isMaxChargeLimited:chargingOverrideAllowed:withError:]_block_invoke.154
+ __94-[PowerUISmartChargeClient isOBCEngaged:isMaxChargeLimited:chargingOverrideAllowed:withError:]_block_invoke.154.cold.1
+ __95-[PowerUISmartChargeClient smartChargingUIState:chargeLimit:chargingOverrideAllowed:withError:]_block_invoke.152
+ __95-[PowerUISmartChargeClient smartChargingUIState:chargeLimit:chargingOverrideAllowed:withError:]_block_invoke.152.cold.1
+ ___45-[PowerUISmartChargeManager clearMCLOverride]_block_invoke
+ ___59-[PowerUISmartChargeClient availableChargeLimitsWithError:]_block_invoke
+ ___59-[PowerUISmartChargeClient availableChargeLimitsWithError:]_block_invoke_2
+ ___61-[PowerUISmartChargeManager temporarilyOverrideMCLTargetSoC:]_block_invoke
+ ___66-[PowerUISmartChargeClient temporarilyOverrideMCLTargetSoC:error:]_block_invoke
+ ___66-[PowerUISmartChargeClient temporarilyOverrideMCLTargetSoC:error:]_block_invoke_2
+ ___block_descriptor_41_e8_32s_e5_v8?0l
+ ___block_descriptor_48_e8_32r40r_e29_v24?0"NSArray"8"NSError"16l
+ __block_literal_global.1078
+ __block_literal_global.1251
+ __block_literal_global.1291
+ __block_literal_global.1293
+ __block_literal_global.1318
+ __block_literal_global.1323
+ __block_literal_global.1512
+ __block_literal_global.170
+ __block_literal_global.172
+ __block_literal_global.179
+ __block_literal_global.2404
+ __block_literal_global.2406
+ __block_literal_global.965
+ _objc_msgSend$availableChargeLimits
+ _objc_msgSend$availableChargeLimitsWithHandler:
+ _objc_msgSend$clearMCLOverride
+ _objc_msgSend$client:temporarilyOverrideMCLTargetSoC:withHandler:
+ _objc_msgSend$loadModeOfOperation
+ _objc_msgSend$setFullChargeDeadline:forDesktopMode:
+ _objc_msgSend$setModeOfOperation:
+ _objc_msgSend$temporarilyOverrideMCLTargetSoC:
- -[PowerUISmartChargeManager currentModeOfOperation]
- -[PowerUISmartChargeManager setFullChargeDeadline:]
- GCC_except_table112
- GCC_except_table125
- GCC_except_table131
- GCC_except_table138
- GCC_except_table99
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.707
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.721
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.725
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.745
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.759
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.763
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.765
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.772.cold.1
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.776
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.776.cold.1
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.777
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke.777.cold.1
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke_2.731
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke_2.737
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke_2.750
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke_2.754
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke_2.767
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke_3.739
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke_3.739.cold.1
- __136-[PowerUISmartChargeManager initWithDefaultsDomain:contextStore:beforeHandlingBatteryChangeCallback:afterHandlingBatteryChangeCallback:]_block_invoke_3.769
- __34-[PowerUISmartChargeClient status]_block_invoke.137
- __40-[PowerUISmartChargeManager disableDEoC]_block_invoke.1705
- __42-[PowerUISmartChargeClient powerLogStatus]_block_invoke.141
- __43-[PowerUISmartChargeClient setDesktopMode:]_block_invoke.186
- __43-[PowerUISmartChargeClient setState:error:]_block_invoke.133
- __44-[PowerUISmartChargeClient resetDesktopMode]_block_invoke.189
- __44-[PowerUISmartChargeManager recordAnalytics]_block_invoke.1082
- __44-[PowerUISmartChargeManager recordAnalytics]_block_invoke.1101
- __44-[PowerUISmartChargeManager recordAnalytics]_block_invoke.1105
- __44-[PowerUISmartChargeManager recordAnalytics]_block_invoke.1106
- __46-[PowerUISmartChargeClient setMCLLimit:error:]_block_invoke.160
- __46-[PowerUISmartChargeManager reportMonthlyData]_block_invoke.847
- __47-[PowerUISmartChargeClient fullChargeDeadline:]_block_invoke.144
- __51-[PowerUISmartChargeClient resetEngagementOverride]_block_invoke.185
- __52-[PowerUISmartChargeClient lastUsedLeewayWithError:]_block_invoke.193
- __52-[PowerUISmartChargeClient lastUsedLeewayWithError:]_block_invoke.193.cold.1
- __57-[PowerUISmartChargeManager client:setState:withHandler:]_block_invoke.1689
- __60-[PowerUISmartChargeClient isSmartChargingCurrentlyEnabled:]_block_invoke.131
- __66-[PowerUISmartChargeClient legacy_client_isOBCEngagedWithHandler:]_block_invoke.155
- __76-[PowerUISmartChargeClient engageFrom:until:repeatUntil:overrideAllSignals:]_block_invoke.181
- __76-[PowerUISmartChargeClient engageFrom:until:repeatUntil:overrideAllSignals:]_block_invoke.181.cold.1
- __87-[PowerUISmartChargeClient isOBCEngaged:chargeLimit:chargingOverrideAllowed:withError:]_block_invoke.177
- __87-[PowerUISmartChargeClient isOBCEngaged:chargeLimit:chargingOverrideAllowed:withError:]_block_invoke.177.cold.1
- __87-[PowerUISmartChargeClient simulateCurrentOutputAsOfDate:overrideAllSignals:withError:]_block_invoke.190
- __87-[PowerUISmartChargeClient simulateCurrentOutputAsOfDate:overrideAllSignals:withError:]_block_invoke.190.cold.1
- __94-[PowerUISmartChargeClient isOBCEngaged:isMaxChargeLimited:chargingOverrideAllowed:withError:]_block_invoke.151
- __94-[PowerUISmartChargeClient isOBCEngaged:isMaxChargeLimited:chargingOverrideAllowed:withError:]_block_invoke.151.cold.1
- __95-[PowerUISmartChargeClient smartChargingUIState:chargeLimit:chargingOverrideAllowed:withError:]_block_invoke.149
- __95-[PowerUISmartChargeClient smartChargingUIState:chargeLimit:chargingOverrideAllowed:withError:]_block_invoke.149.cold.1
- ___87-[PowerUISmartChargeManager handleNewBatteryLevel:whileExternalConnected:fullyCharged:]_block_invoke
- __block_literal_global.1066
- __block_literal_global.1239
- __block_literal_global.1279
- __block_literal_global.1281
- __block_literal_global.1306
- __block_literal_global.1311
- __block_literal_global.1498
- __block_literal_global.167
- __block_literal_global.173
- __block_literal_global.2354
- __block_literal_global.2356
- __block_literal_global.953
- _objc_msgSend$currentModeOfOperation
- _objc_msgSend$setFullChargeDeadline:
- _objc_retainAutoreleaseReturnValue

```

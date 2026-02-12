## PowerUI

> `/System/Library/PrivateFrameworks/PowerUI.framework/Versions/A/PowerUI`

```diff

-696.0.1.0.0
-  __TEXT.__text: 0xb2e50
+696.40.6.0.0
+  __TEXT.__text: 0xb3fd4
   __TEXT.__auth_stubs: 0x880
-  __TEXT.__objc_methlist: 0x19cfc
+  __TEXT.__objc_methlist: 0x19e04
   __TEXT.__const: 0x528
-  __TEXT.__cstring: 0xc627
-  __TEXT.__oslogstring: 0x8e51
-  __TEXT.__gcc_except_tab: 0xe80
-  __TEXT.__unwind_info: 0x1770
-  __TEXT.__objc_classname: 0x95e
-  __TEXT.__objc_methname: 0x3ac56
+  __TEXT.__cstring: 0xc930
+  __TEXT.__oslogstring: 0x8f9e
+  __TEXT.__gcc_except_tab: 0xeb4
+  __TEXT.__unwind_info: 0x17c0
+  __TEXT.__objc_classname: 0x97d
+  __TEXT.__objc_methname: 0x3ad5d
   __TEXT.__objc_methtype: 0x3807
-  __TEXT.__objc_stubs: 0xae20
-  __DATA_CONST.__got: 0x400
-  __DATA_CONST.__const: 0x4f8
-  __DATA_CONST.__objc_classlist: 0x2a0
+  __TEXT.__objc_stubs: 0xaee0
+  __DATA_CONST.__got: 0x408
+  __DATA_CONST.__const: 0x508
+  __DATA_CONST.__objc_classlist: 0x2a8
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4908
+  __DATA_CONST.__objc_selrefs: 0x4950
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x278
+  __DATA_CONST.__objc_superrefs: 0x280
   __DATA_CONST.__objc_arraydata: 0x6ee0
   __AUTH_CONST.__auth_got: 0x450
-  __AUTH_CONST.__const: 0x15a0
-  __AUTH_CONST.__cfstring: 0xa9e0
-  __AUTH_CONST.__objc_const: 0x32568
+  __AUTH_CONST.__const: 0x15f0
+  __AUTH_CONST.__cfstring: 0xac40
+  __AUTH_CONST.__objc_const: 0x32a78
   __AUTH_CONST.__objc_intobj: 0x888
   __AUTH_CONST.__objc_arrayobj: 0x378
   __AUTH_CONST.__objc_dictobj: 0x2a8
   __AUTH_CONST.__objc_doubleobj: 0x70
-  __AUTH.__objc_data: 0x1220
-  __DATA.__objc_ivar: 0x3a58
+  __AUTH.__objc_data: 0x1270
+  __DATA.__objc_ivar: 0x3a68
   __DATA.__data: 0x518
   __DATA.__bss: 0xc0
   __DATA_DIRTY.__objc_data: 0x820
   __DATA_DIRTY.__data: 0x10
-  __DATA_DIRTY.__bss: 0x178
+  __DATA_DIRTY.__bss: 0x188
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreLocation.framework/Versions/A/CoreLocation
   - /System/Library/Frameworks/CoreML.framework/Versions/A/CoreML

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 5B8BA862-2929-3630-BED0-41513C7A7091
-  Functions: 9206
-  Symbols:   15780
+  UUID: F40D8B2B-A3F6-382E-9203-C14345D1EB3E
+  Functions: 9233
+  Symbols:   15840
   CStrings:  0
 
Symbols:
+ +[PowerUIIBLMNotificationManager sharedInstance]
+ +[PowerUIIBLMNotificationManager sharedInstance].cold.1
+ +[PowerUINotificationManager chargingAdviceNotificationContent]
+ +[PowerUINotificationManager chargingAdviceNotificationRequest]
+ +[PowerUINotificationManager lowRuntimeNotificationContent]
+ +[PowerUINotificationManager lowRuntimeNotificationRequest]
+ -[PowerUIIBLMNotificationManager .cxx_destruct]
+ -[PowerUIIBLMNotificationManager displayIBLMEngagedNotification]
+ -[PowerUIIBLMNotificationManager init]
+ -[PowerUIIBLMNotificationManager log]
+ -[PowerUIIBLMNotificationManager notifyToken]
+ -[PowerUIIBLMNotificationManager queue]
+ -[PowerUIIBLMNotificationManager recordIBLMFirstUserNotificationResponse:]
+ -[PowerUIIBLMNotificationManager setLog:]
+ -[PowerUIIBLMNotificationManager setNotifyToken:]
+ -[PowerUIIBLMNotificationManager setQueue:]
+ -[PowerUIIBLMNotificationManager setUnCenter:]
+ -[PowerUIIBLMNotificationManager unCenter]
+ -[PowerUIIBLMNotificationManager userNotificationCenter:didReceiveNotificationResponse:withCompletionHandler:]
+ -[PowerUINotificationManager postChargingAdviceNotification]
+ -[PowerUINotificationManager postLowRuntimeNotification]
+ OBJC_IVAR_$_PowerUIIBLMNotificationManager._log
+ OBJC_IVAR_$_PowerUIIBLMNotificationManager._notifyToken
+ OBJC_IVAR_$_PowerUIIBLMNotificationManager._queue
+ OBJC_IVAR_$_PowerUIIBLMNotificationManager._unCenter
+ _OBJC_CLASS_$_PowerUIIBLMNotificationManager
+ _OBJC_METACLASS_$_PowerUIIBLMNotificationManager
+ __34-[PowerUISmartChargeClient status]_block_invoke.137
+ __42-[PowerUISmartChargeClient powerLogStatus]_block_invoke.141
+ __43-[PowerUISmartChargeClient setDesktopMode:]_block_invoke.186
+ __43-[PowerUISmartChargeClient setState:error:]_block_invoke.133
+ __44-[PowerUISmartChargeClient resetDesktopMode]_block_invoke.189
+ __46-[PowerUISmartChargeClient setMCLLimit:error:]_block_invoke.160
+ __47-[PowerUISmartChargeClient fullChargeDeadline:]_block_invoke.144
+ __51-[PowerUISmartChargeClient resetEngagementOverride]_block_invoke.185
+ __52-[PowerUISmartChargeClient lastUsedLeewayWithError:]_block_invoke.193
+ __52-[PowerUISmartChargeClient lastUsedLeewayWithError:]_block_invoke.193.cold.1
+ __60-[PowerUISmartChargeClient isSmartChargingCurrentlyEnabled:]_block_invoke.131
+ __64-[PowerUIIBLMNotificationManager displayIBLMEngagedNotification]_block_invoke.cold.1
+ __66-[PowerUISmartChargeClient legacy_client_isOBCEngagedWithHandler:]_block_invoke.155
+ __76-[PowerUISmartChargeClient engageFrom:until:repeatUntil:overrideAllSignals:]_block_invoke.181
+ __76-[PowerUISmartChargeClient engageFrom:until:repeatUntil:overrideAllSignals:]_block_invoke.181.cold.1
+ __87-[PowerUISmartChargeClient isOBCEngaged:chargeLimit:chargingOverrideAllowed:withError:]_block_invoke.177
+ __87-[PowerUISmartChargeClient isOBCEngaged:chargeLimit:chargingOverrideAllowed:withError:]_block_invoke.177.cold.1
+ __87-[PowerUISmartChargeClient simulateCurrentOutputAsOfDate:overrideAllSignals:withError:]_block_invoke.190
+ __87-[PowerUISmartChargeClient simulateCurrentOutputAsOfDate:overrideAllSignals:withError:]_block_invoke.190.cold.1
+ __94-[PowerUISmartChargeClient isOBCEngaged:isMaxChargeLimited:chargingOverrideAllowed:withError:]_block_invoke.151
+ __94-[PowerUISmartChargeClient isOBCEngaged:isMaxChargeLimited:chargingOverrideAllowed:withError:]_block_invoke.151.cold.1
+ __95-[PowerUISmartChargeClient smartChargingUIState:chargeLimit:chargingOverrideAllowed:withError:]_block_invoke.149
+ __95-[PowerUISmartChargeClient smartChargingUIState:chargeLimit:chargingOverrideAllowed:withError:]_block_invoke.149.cold.1
+ __OBJC_$_CLASS_METHODS_PowerUIIBLMNotificationManager
+ __OBJC_$_INSTANCE_METHODS_PowerUIIBLMNotificationManager
+ __OBJC_$_INSTANCE_VARIABLES_PowerUIIBLMNotificationManager
+ __OBJC_$_PROP_LIST_PowerUIIBLMNotificationManager
+ __OBJC_CLASS_PROTOCOLS_$_PowerUIIBLMNotificationManager
+ __OBJC_CLASS_RO_$_PowerUIIBLMNotificationManager
+ __OBJC_METACLASS_RO_$_PowerUIIBLMNotificationManager
+ ___48+[PowerUIIBLMNotificationManager sharedInstance]_block_invoke
+ ___64-[PowerUIIBLMNotificationManager displayIBLMEngagedNotification]_block_invoke
+ ___74-[PowerUIIBLMNotificationManager recordIBLMFirstUserNotificationResponse:]_block_invoke
+ ___block_descriptor_48_e8_32s40w_e17_v16?0"NSError"8l
+ ___copy_helper_block_e8_32s40w
+ ___destroy_helper_block_e8_32s40w
+ __block_literal_global.167
+ __block_literal_global.173
+ _kFullChargeDeadlineChanged
+ _kIBLMNotification
+ _objc_msgSend$body
+ _objc_msgSend$chargingAdviceNotificationContent
+ _objc_msgSend$chargingAdviceNotificationRequest
+ _objc_msgSend$lowRuntimeNotificationContent
+ _objc_msgSend$lowRuntimeNotificationRequest
+ _objc_msgSend$recordIBLMFirstUserNotificationResponse:
- __34-[PowerUISmartChargeClient status]_block_invoke.134
- __42-[PowerUISmartChargeClient powerLogStatus]_block_invoke.138
- __43-[PowerUISmartChargeClient setDesktopMode:]_block_invoke.183
- __43-[PowerUISmartChargeClient setState:error:]_block_invoke.130
- __44-[PowerUISmartChargeClient resetDesktopMode]_block_invoke.186
- __46-[PowerUISmartChargeClient setMCLLimit:error:]_block_invoke.157
- __47-[PowerUISmartChargeClient fullChargeDeadline:]_block_invoke.141
- __51-[PowerUISmartChargeClient resetEngagementOverride]_block_invoke.182
- __52-[PowerUISmartChargeClient lastUsedLeewayWithError:]_block_invoke.190
- __52-[PowerUISmartChargeClient lastUsedLeewayWithError:]_block_invoke.190.cold.1
- __60-[PowerUISmartChargeClient isSmartChargingCurrentlyEnabled:]_block_invoke.128
- __66-[PowerUISmartChargeClient legacy_client_isOBCEngagedWithHandler:]_block_invoke.152
- __76-[PowerUISmartChargeClient engageFrom:until:repeatUntil:overrideAllSignals:]_block_invoke.178
- __76-[PowerUISmartChargeClient engageFrom:until:repeatUntil:overrideAllSignals:]_block_invoke.178.cold.1
- __87-[PowerUISmartChargeClient isOBCEngaged:chargeLimit:chargingOverrideAllowed:withError:]_block_invoke.174
- __87-[PowerUISmartChargeClient isOBCEngaged:chargeLimit:chargingOverrideAllowed:withError:]_block_invoke.174.cold.1
- __87-[PowerUISmartChargeClient simulateCurrentOutputAsOfDate:overrideAllSignals:withError:]_block_invoke.187
- __87-[PowerUISmartChargeClient simulateCurrentOutputAsOfDate:overrideAllSignals:withError:]_block_invoke.187.cold.1
- __94-[PowerUISmartChargeClient isOBCEngaged:isMaxChargeLimited:chargingOverrideAllowed:withError:]_block_invoke.148
- __94-[PowerUISmartChargeClient isOBCEngaged:isMaxChargeLimited:chargingOverrideAllowed:withError:]_block_invoke.148.cold.1
- __95-[PowerUISmartChargeClient smartChargingUIState:chargeLimit:chargingOverrideAllowed:withError:]_block_invoke.146
- __95-[PowerUISmartChargeClient smartChargingUIState:chargeLimit:chargingOverrideAllowed:withError:]_block_invoke.146.cold.1
- __block_literal_global.164
- __block_literal_global.170

```

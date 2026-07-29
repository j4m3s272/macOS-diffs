## ModuleBase

> `/System/Library/Frameworks/LocalAuthentication.framework/Support/ModuleBase.framework/Versions/A/ModuleBase`

```diff

-2005.80.10.0.0
-  __TEXT.__text: 0x8a08
-  __TEXT.__auth_stubs: 0x320
-  __TEXT.__objc_methlist: 0xadc
-  __TEXT.__const: 0xe8
-  __TEXT.__cstring: 0x988
+2005.100.186.0.0
+  __TEXT.__text: 0x8ec0
+  __TEXT.__auth_stubs: 0x350
+  __TEXT.__objc_methlist: 0xb24
+  __TEXT.__const: 0xf0
+  __TEXT.__cstring: 0x9e4
   __TEXT.__ustring: 0xc
-  __TEXT.__gcc_except_tab: 0xc8
-  __TEXT.__oslogstring: 0x76d
-  __TEXT.__unwind_info: 0x288
-  __TEXT.__objc_classname: 0x199
-  __TEXT.__objc_methname: 0x2167
-  __TEXT.__objc_methtype: 0xd7d
-  __TEXT.__objc_stubs: 0x16c0
-  __DATA_CONST.__got: 0x178
+  __TEXT.__gcc_except_tab: 0xf8
+  __TEXT.__oslogstring: 0x7bd
+  __TEXT.__unwind_info: 0x2a8
+  __TEXT.__objc_classname: 0x1b3
+  __TEXT.__objc_methname: 0x21e0
+  __TEXT.__objc_methtype: 0xd3c
+  __TEXT.__objc_stubs: 0x1780
+  __DATA_CONST.__got: 0x198
   __DATA_CONST.__const: 0x48
   __DATA_CONST.__objc_classlist: 0x48
-  __DATA_CONST.__objc_protolist: 0x50
+  __DATA_CONST.__objc_protolist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x888
+  __DATA_CONST.__objc_selrefs: 0x8b8
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x40
-  __AUTH_CONST.__auth_got: 0x1a0
-  __AUTH_CONST.__const: 0x360
-  __AUTH_CONST.__cfstring: 0xaa0
-  __AUTH_CONST.__objc_const: 0x1590
+  __AUTH_CONST.__auth_got: 0x1b8
+  __AUTH_CONST.__const: 0x3a0
+  __AUTH_CONST.__cfstring: 0xb40
+  __AUTH_CONST.__objc_const: 0x1588
   __AUTH_CONST.__objc_intobj: 0xc0
   __AUTH.__objc_data: 0x50
-  __DATA.__objc_ivar: 0xe0
-  __DATA.__data: 0x3c0
+  __DATA.__objc_ivar: 0xd8
+  __DATA.__data: 0x420
   __DATA.__bss: 0x10
   __DATA_DIRTY.__objc_data: 0x280
-  __DATA_DIRTY.__bss: 0x78
+  __DATA_DIRTY.__bss: 0x68
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/LocalAuthentication.framework/Support/DaemonUtils.framework/Versions/A/DaemonUtils

   - /System/Library/PrivateFrameworks/LocalAuthenticationCore.framework/Versions/A/LocalAuthenticationCore
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 0CEFB82A-EB93-396D-A4C0-3B4171D03823
-  Functions: 218
-  Symbols:   721
+  UUID: CEBC2836-6CD6-3F00-85D3-200F234650B8
+  Functions: 229
+  Symbols:   747
   CStrings:  0
 
Symbols:
+ +[AgentProxy agentProxyInSystemDaemonWithErrorHandler:]
+ +[AgentProxy proxyInSystemDaemonWithErrorHandler:]
+ -[AuthenticationInProgress evaluationRequest]
+ -[AuthenticationInProgress initWithMechanism:uiDelegate:request:reply:]
+ -[AuthenticationInProgress isBiometric]
+ -[AuthenticationInProgress originator]
+ -[AuthenticationManager _agentProxyWithErrorHandler:]
+ -[AuthenticationManager _biometryActiveReason]
+ -[AuthenticationManager authenticateForRequest:uiDelegate:mechanism:reply:]
+ -[AuthenticationManager isBiometryIdle]
+ -[AuthenticationManager runWhenBiometryIsIdle:]
+ -[ContextPlugin createInternalInfo:skipCallerIdentification:callerBundleId:request:]
+ -[ContextPlugin createInternalInfoWithPolicy:policyOptions:request:]
+ -[ContextPlugin evaluateACL:operation:options:uiDelegate:request:reply:]
+ -[ContextPlugin evaluatePolicy:options:uiDelegate:request:reply:]
+ -[ContextPlugin evaluateRequest:uiDelegate:reply:]
+ -[ContextPlugin externalizedContextProvider]
+ -[ContextPlugin externalizedContextWithError:]
+ -[DaemonProxy agentProxyWithErrorHandler:]
+ GCC_except_table20
+ GCC_except_table24
+ GCC_except_table30
+ OBJC_IVAR_$_AuthenticationInProgress._biometric
+ OBJC_IVAR_$_AuthenticationInProgress._evaluationRequest
+ OBJC_IVAR_$_ContextPlugin._externalizedContextProvider
+ OBJC_IVAR_$_DaemonProxy._errorHandler
+ _LACEventFromBiometryType
+ _LACLogContext
+ _OBJC_CLASS_$_LACAgentProxyWithErrorHandler
+ _OBJC_CLASS_$_LACAuthenticationUIManagerFactory
+ _OBJC_CLASS_$_LACBiometryHelper
+ _OBJC_CLASS_$_LACConcurrencyUtilities
+ _OBJC_CLASS_$_LACExternalizedContextProvider
+ _OBJC_CLASS_$_LACFlags
+ _OBJC_CLASS_$_LACPasscodeHelper
+ _OUTLINED_FUNCTION_0
+ _OUTLINED_FUNCTION_1
+ _OUTLINED_FUNCTION_2
+ __53-[AuthenticationInProgress runWithCompletionHandler:]_block_invoke.35
+ __53-[AuthenticationInProgress runWithCompletionHandler:]_block_invoke.42
+ __75-[AuthenticationManager authenticateForRequest:uiDelegate:mechanism:reply:]_block_invoke.26
+ __75-[AuthenticationManager authenticateForRequest:uiDelegate:mechanism:reply:]_block_invoke_2.cold.1
+ __78-[AuthenticationManager remoteAuthenticationInProgressWithPriority:pid:reply:]_block_invoke.62
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LACContextExternalizingXPC
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LACContextExternalizingXPC
+ __OBJC_$_PROTOCOL_REFS_LACContextExternalizingXPC
+ __OBJC_LABEL_PROTOCOL_$_LACContextExternalizingXPC
+ __OBJC_PROTOCOL_$_LACContextExternalizingXPC
+ ___42-[DaemonProxy agentProxyWithErrorHandler:]_block_invoke
+ ___47-[AuthenticationManager runWhenBiometryIsIdle:]_block_invoke
+ ___75-[AuthenticationManager authenticateForRequest:uiDelegate:mechanism:reply:]_block_invoke
+ ___75-[AuthenticationManager authenticateForRequest:uiDelegate:mechanism:reply:]_block_invoke_2
+ ___block_descriptor_40_e8_32bs_e17_v16?0"NSError"8l
+ ___block_descriptor_48_e8_32s40bs_e34_v24?0"NSDictionary"8"NSError"16l
+ __block_literal_global.128
+ __block_literal_global.133
+ __block_literal_global.161
+ _objc_autorelease
+ _objc_msgSend$_agentProxyWithErrorHandler:
+ _objc_msgSend$_biometryActiveReason
+ _objc_msgSend$agentProxyInSystemDaemonWithErrorHandler:
+ _objc_msgSend$agentProxyWithErrorHandler:
+ _objc_msgSend$contextExternalizer
+ _objc_msgSend$createInternalInfo:skipCallerIdentification:callerBundleId:request:
+ _objc_msgSend$daemonQueue
+ _objc_msgSend$evaluateACL:operation:options:uiDelegate:request:reply:
+ _objc_msgSend$evaluatePolicy:options:uiDelegate:request:reply:
+ _objc_msgSend$featureFlagPresentationContextEnabled
+ _objc_msgSend$initWithAgentProxy:errorHandler:
+ _objc_msgSend$initWithExternalizer:
+ _objc_msgSend$initWithMechanism:uiDelegate:request:reply:
+ _objc_msgSend$isBiometric
+ _objc_msgSend$makeCustomUIManagerForRequest:uiDelegate:
+ _objc_msgSend$originator
+ _objc_msgSend$pendingAuthentication
+ _objc_msgSend$runWithHints:eventHandler:reply:
+ _objc_storeWeak
- +[AgentProxy agentProxyInSystemDaemon]
- +[AgentProxy proxyInSystemDaemon]
- -[AuthenticationInProgress initWithMechanism:policy:uiDelegate:originator:request:internalInfo:reply:]
- -[AuthenticationInProgress originatorPid]
- -[AuthenticationInProgress originatorUid]
- -[AuthenticationManager _agentProxy]
- -[AuthenticationManager authenticateForPolicy:constraintData:internalInfo:uiDelegate:originator:request:mechanism:reply:]
- -[AuthenticationManager runWhenIdle:]
- -[ContextPlugin cachedExternalizedContext]
- -[ContextPlugin createInternalInfo:skipCallerIdentification:callerBundleId:request:originator:]
- -[ContextPlugin createInternalInfoWithPolicy:policyOptions:request:originator:]
- -[ContextPlugin evaluateACL:operation:options:uiDelegate:originator:request:reply:]
- -[ContextPlugin evaluatePolicy:options:uiDelegate:originator:request:reply:]
- -[ContextPlugin evaluateRequest:uiDelegate:originator:reply:]
- -[DaemonProxy agentProxy]
- -[RemoteContext dealloc].cold.1
- GCC_except_table18
- GCC_except_table22
- GCC_except_table28
- OBJC_IVAR_$_AuthenticationInProgress._clientInfo
- OBJC_IVAR_$_AuthenticationInProgress._originatorId
- OBJC_IVAR_$_AuthenticationInProgress._originatorPid
- OBJC_IVAR_$_AuthenticationInProgress._originatorUid
- OBJC_IVAR_$_AuthenticationInProgress._policy
- OBJC_IVAR_$_ContextPlugin._cachedExternalizedContext
- _OBJC_CLASS_$_LACCachedExternalizedContext
- _OBJC_CLASS_$_LACClientInfoProvider
- _OBJC_CLASS_$_LAPasscodeHelper
- __121-[AuthenticationManager authenticateForPolicy:constraintData:internalInfo:uiDelegate:originator:request:mechanism:reply:]_block_invoke_2.cold.1
- __53-[AuthenticationInProgress runWithCompletionHandler:]_block_invoke.34
- __78-[AuthenticationManager remoteAuthenticationInProgressWithPriority:pid:reply:]_block_invoke.45
- ___121-[AuthenticationManager authenticateForPolicy:constraintData:internalInfo:uiDelegate:originator:request:mechanism:reply:]_block_invoke
- ___121-[AuthenticationManager authenticateForPolicy:constraintData:internalInfo:uiDelegate:originator:request:mechanism:reply:]_block_invoke_2
- ___25-[DaemonProxy agentProxy]_block_invoke
- ___37-[AuthenticationManager runWhenIdle:]_block_invoke
- __block_literal_global.110
- __block_literal_global.127
- __block_literal_global.162
- _objc_msgSend$_agentProxy
- _objc_msgSend$agentProxy
- _objc_msgSend$agentProxyInSystemDaemon
- _objc_msgSend$cApiOrigin
- _objc_msgSend$cachedExternalizationDelegate
- _objc_msgSend$createInternalInfo:skipCallerIdentification:callerBundleId:request:originator:
- _objc_msgSend$evaluateACL:operation:options:uiDelegate:originator:request:reply:
- _objc_msgSend$evaluatePolicy:options:uiDelegate:originator:request:reply:
- _objc_msgSend$infoForXPCClient:evaluationOptions:
- _objc_msgSend$initWithExternalizationDelegate:
- _objc_msgSend$initWithMechanism:policy:uiDelegate:originator:request:internalInfo:reply:
- _objc_msgSend$originatorUid
- _objc_retainAutoreleaseReturnValue

```

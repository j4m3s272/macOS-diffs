## DaemonUtils

> `/System/Library/Frameworks/LocalAuthentication.framework/Support/DaemonUtils.framework/Versions/A/DaemonUtils`

```diff

-2005.80.10.0.0
-  __TEXT.__text: 0x35bf8
-  __TEXT.__auth_stubs: 0x880
-  __TEXT.__objc_methlist: 0x1d74
-  __TEXT.__const: 0x258
-  __TEXT.__cstring: 0x50e5
+2005.100.186.0.0
+  __TEXT.__text: 0x31550
+  __TEXT.__auth_stubs: 0x870
+  __TEXT.__objc_methlist: 0x1f64
+  __TEXT.__const: 0x268
+  __TEXT.__cstring: 0x524b
   __TEXT.__oslogstring: 0x1811
-  __TEXT.__gcc_except_tab: 0xea0
+  __TEXT.__gcc_except_tab: 0xe78
   __TEXT.__dlopen_cstrs: 0xaa
-  __TEXT.__unwind_info: 0xc18
-  __TEXT.__objc_classname: 0x3d1
-  __TEXT.__objc_methname: 0x4067
-  __TEXT.__objc_methtype: 0x9cc
-  __TEXT.__objc_stubs: 0x3a80
-  __DATA_CONST.__got: 0x2e8
-  __DATA_CONST.__const: 0x1e8
+  __TEXT.__unwind_info: 0xcc8
+  __TEXT.__objc_classname: 0x3f8
+  __TEXT.__objc_methname: 0x41e0
+  __TEXT.__objc_methtype: 0xa15
+  __TEXT.__objc_stubs: 0x3b60
+  __DATA_CONST.__got: 0x350
+  __DATA_CONST.__const: 0x1d0
   __DATA_CONST.__objc_classlist: 0x128
   __DATA_CONST.__objc_catlist: 0x8
-  __DATA_CONST.__objc_protolist: 0x48
+  __DATA_CONST.__objc_protolist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1238
+  __DATA_CONST.__objc_selrefs: 0x1290
   __DATA_CONST.__objc_classrefs: 0x8
   __DATA_CONST.__objc_superrefs: 0xe8
-  __DATA_CONST.__objc_arraydata: 0x60
-  __AUTH_CONST.__auth_got: 0x450
+  __DATA_CONST.__objc_arraydata: 0x40
+  __AUTH_CONST.__auth_got: 0x448
   __AUTH_CONST.__auth_ptr: 0x30
   __AUTH_CONST.__const: 0x820
   __AUTH_CONST.__cfstring: 0x16c0
-  __AUTH_CONST.__objc_const: 0x3e00
-  __AUTH_CONST.__objc_intobj: 0x2e8
-  __AUTH_CONST.__objc_arrayobj: 0x90
+  __AUTH_CONST.__objc_const: 0x4448
+  __AUTH_CONST.__objc_intobj: 0x210
+  __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0x5a0
-  __DATA.__objc_ivar: 0x260
-  __DATA.__data: 0x370
+  __DATA.__objc_ivar: 0x278
+  __DATA.__data: 0x430
   __DATA.__bss: 0x101
   __DATA_DIRTY.__objc_data: 0x5f0
   __DATA_DIRTY.__bss: 0x180

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 7FC6388D-12E8-303A-9E2B-D12DB4146210
-  Functions: 1281
-  Symbols:   2651
+  UUID: 72E2FDF5-2D81-3D31-9D57-D5537E5710DC
+  Functions: 1373
+  Symbols:   2808
   CStrings:  0
 
Symbols:
+ -[DomainStateRequest clientInfo]
+ -[DomainStateRequest initWithOptions:client:contextID:originatorId:]
+ -[DomainStateRequest originatorId]
+ -[DomainStateRequest setClientInfo:]
+ -[EvaluationRequest callback]
+ -[EvaluationRequest clientInfo]
+ -[EvaluationRequest isEventPaused:]
+ -[EvaluationRequest originatorId]
+ -[EvaluationRequest pause:event:]
+ -[EvaluationRequest pausedEvents]
+ -[EvaluationRequest resetPausedEvents]
+ -[EvaluationRequest setCallback:]
+ -[EvaluationRequest setClientInfo:]
+ -[EvaluationRequest setOriginatorId:]
+ -[EvaluationRequest setPausedEvents:]
+ -[Request init]
+ -[StorageRequest clientInfo]
+ -[StorageRequest initWithStorageDomain:key:options:contextID:originatorId:connection:]
+ -[StorageRequest originatorId]
+ -[StorageRequest setClientInfo:]
+ GCC_except_table177
+ OBJC_IVAR_$_DomainStateRequest._clientInfo
+ OBJC_IVAR_$_DomainStateRequest._originatorId
+ OBJC_IVAR_$_EvaluationRequest._callback
+ OBJC_IVAR_$_EvaluationRequest._clientInfo
+ OBJC_IVAR_$_EvaluationRequest._originatorId
+ OBJC_IVAR_$_EvaluationRequest._pausedEvents
+ OBJC_IVAR_$_StorageRequest._clientInfo
+ OBJC_IVAR_$_StorageRequest._originatorId
+ _ACMContextCredentialGetPropertyEx
+ _LACEvaluationRequestPayloadKeySecureIntentRequested
+ _LACPolicyAccessoryAuthorization
+ _LACPolicyDeviceOwnerAuthentication
+ _LACPolicyOptionAHPMode
+ _LACPolicyOptionAccessoryUID
+ _LACPolicyOptionMatchForUnlock
+ _LACPolicyOptionNotInteractive
+ _LACPolicyOptionUserId
+ _LACPolicyOslo
+ _LACPolicyOsloWithPIN
+ _LACPolicyStockholm
+ _LibCall_ACMSecContextCopyCredentialsArrayEx
+ _LibCall_ACMSecCredentialsArrayDelete
+ _LibSer_ContextCredentialGetPropertyEx_Deserialize
+ _LibSer_ContextCredentialGetPropertyEx_GetSize
+ _LibSer_ContextCredentialGetPropertyEx_Serialize
+ _OBJC_CLASS_$_LACClientInfoProvider
+ _OBJC_CLASS_$_NSMutableSet
+ _OUTLINED_FUNCTION_39
+ _OUTLINED_FUNCTION_40
+ _OUTLINED_FUNCTION_41
+ _OUTLINED_FUNCTION_42
+ _OUTLINED_FUNCTION_43
+ _OUTLINED_FUNCTION_44
+ _OUTLINED_FUNCTION_45
+ _OUTLINED_FUNCTION_46
+ _OUTLINED_FUNCTION_47
+ _OUTLINED_FUNCTION_48
+ _OUTLINED_FUNCTION_49
+ _OUTLINED_FUNCTION_50
+ _OUTLINED_FUNCTION_51
+ _OUTLINED_FUNCTION_52
+ _OUTLINED_FUNCTION_53
+ _OUTLINED_FUNCTION_54
+ _OUTLINED_FUNCTION_55
+ _OUTLINED_FUNCTION_56
+ _OUTLINED_FUNCTION_57
+ _OUTLINED_FUNCTION_58
+ _OUTLINED_FUNCTION_59
+ _OUTLINED_FUNCTION_60
+ _OUTLINED_FUNCTION_61
+ _OUTLINED_FUNCTION_62
+ _OUTLINED_FUNCTION_63
+ _OUTLINED_FUNCTION_64
+ _OUTLINED_FUNCTION_65
+ _OUTLINED_FUNCTION_66
+ _OUTLINED_FUNCTION_67
+ _OUTLINED_FUNCTION_68
+ __MergedGlobals
+ __OBJC_$_PROP_LIST_LACClientRequest
+ __OBJC_$_PROP_LIST_LACEvaluationAnalytics
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LACClientRequest
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LACEvaluationAnalytics
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LACClientRequest
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LACEvaluationAnalytics
+ __OBJC_$_PROTOCOL_REFS_LACClientRequest
+ __OBJC_$_PROTOCOL_REFS_LACEvaluationAnalytics
+ __OBJC_CLASS_PROTOCOLS_$_LAAnalyticsEvaluation
+ __OBJC_LABEL_PROTOCOL_$_LACClientRequest
+ __OBJC_LABEL_PROTOCOL_$_LACEvaluationAnalytics
+ __OBJC_PROTOCOL_$_LACClientRequest
+ __OBJC_PROTOCOL_$_LACEvaluationAnalytics
+ __block_literal_global.37
+ __block_literal_global.88
+ _objc_msgSend$callback
+ _objc_msgSend$infoForXPCClient:evaluationOptions:
+ _objc_msgSend$originatorId
+ _objc_msgSend$pausedEvents
+ _objc_msgSend$setCallback:
+ _objc_msgSend$setClientInfo:
+ _objc_msgSend$setOriginatorId:
+ _objc_msgSend$setPausedEvents:
+ _objc_msgSend$updatePayload:
- -[DomainStateRequest initWithOptions:client:contextID:]
- -[StorageRequest acl]
- -[StorageRequest initWithStorageDomain:key:acl:options:contextID:connection:]
- OBJC_IVAR_$_EvaluationRequest._secureIntentRequested
- OBJC_IVAR_$_StorageRequest._acl
- __block_literal_global.102
- __block_literal_global.49
- __connect
- __initialized
- _objc_msgSend$secureIntentRequested
- _objc_msgSend$setSecureIntentRequested:
- _objc_retainAutoreleaseReturnValue

```

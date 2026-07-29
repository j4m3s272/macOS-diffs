## MechanismBase

> `/System/Library/Frameworks/LocalAuthentication.framework/Support/MechanismBase.framework/Versions/A/MechanismBase`

```diff

-2005.80.10.0.0
-  __TEXT.__text: 0x15140
-  __TEXT.__auth_stubs: 0x3a0
-  __TEXT.__objc_methlist: 0x1560
+2005.100.186.0.0
+  __TEXT.__text: 0x18718
+  __TEXT.__auth_stubs: 0x370
+  __TEXT.__objc_methlist: 0x15e8
   __TEXT.__const: 0x128
-  __TEXT.__gcc_except_tab: 0x3b0
-  __TEXT.__cstring: 0xcdb
-  __TEXT.__oslogstring: 0xc70
+  __TEXT.__gcc_except_tab: 0x3f8
+  __TEXT.__cstring: 0xcea
+  __TEXT.__oslogstring: 0xbb3
   __TEXT.__dlopen_cstrs: 0x48
-  __TEXT.__unwind_info: 0x620
-  __TEXT.__objc_classname: 0x2bb
-  __TEXT.__objc_methname: 0x376f
-  __TEXT.__objc_methtype: 0xba1
-  __TEXT.__objc_stubs: 0x2840
-  __DATA_CONST.__got: 0x240
-  __DATA_CONST.__const: 0xb8
-  __DATA_CONST.__objc_classlist: 0xa8
+  __TEXT.__unwind_info: 0x6d0
+  __TEXT.__objc_classname: 0x2cb
+  __TEXT.__objc_methname: 0x36c5
+  __TEXT.__objc_methtype: 0xbcf
+  __TEXT.__objc_stubs: 0x27e0
+  __DATA_CONST.__got: 0x3b0
+  __DATA_CONST.__const: 0x98
+  __DATA_CONST.__objc_classlist: 0xa0
   __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xd88
-  __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__objc_superrefs: 0xa0
-  __DATA_CONST.__objc_arraydata: 0x40
-  __AUTH_CONST.__auth_got: 0x1e0
-  __AUTH_CONST.__const: 0x8f0
-  __AUTH_CONST.__cfstring: 0xae0
-  __AUTH_CONST.__objc_const: 0x3b30
-  __AUTH_CONST.__objc_intobj: 0x258
-  __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH_CONST.__objc_dictobj: 0x28
+  __DATA_CONST.__objc_selrefs: 0xd70
+  __DATA_CONST.__objc_protorefs: 0x8
+  __DATA_CONST.__objc_superrefs: 0x98
+  __DATA_CONST.__objc_arraydata: 0x20
+  __AUTH_CONST.__auth_got: 0x1c8
+  __AUTH_CONST.__const: 0x9d0
+  __AUTH_CONST.__cfstring: 0x9c0
+  __AUTH_CONST.__objc_const: 0x3b00
+  __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH.__objc_data: 0x280
-  __DATA.__objc_ivar: 0x1f8
+  __DATA.__objc_ivar: 0x214
   __DATA.__data: 0x480
-  __DATA.__bss: 0x30
-  __DATA_DIRTY.__objc_data: 0x410
+  __DATA.__bss: 0x40
+  __DATA_DIRTY.__objc_data: 0x3c0
   __DATA_DIRTY.__bss: 0x38
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/LocalAuthentication.framework/Support/DaemonUtils.framework/Versions/A/DaemonUtils
   - /System/Library/Frameworks/LocalAuthentication.framework/Support/SharedUtils.framework/Versions/A/SharedUtils
   - /System/Library/PrivateFrameworks/LocalAuthenticationCore.framework/Versions/A/LocalAuthenticationCore
+  - /System/Library/PrivateFrameworks/LocalAuthenticationCredentialServices.framework/Versions/A/LocalAuthenticationCredentialServices
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: E2EE9DF3-338E-325D-8501-A577F93C7C67
-  Functions: 507
-  Symbols:   1435
+  UUID: 44E85614-AD3F-3F1B-8456-EB4E248870D0
+  Functions: 526
+  Symbols:   1503
   CStrings:  0
 
Symbols:
+ -[ACMContextRecord contextExternalizer]
+ -[ACMContextRecord initWithACMContext:contextExternalizer:]
+ -[MechanismBase _runWithHints:replyToRun:error:]
+ -[MechanismBase activateWithCompletion:]
+ -[MechanismBase analytics]
+ -[MechanismBase contextExternalizer]
+ -[MechanismBase evaluationMode]
+ -[MechanismBase eventHandler]
+ -[MechanismBase externalizedContext].cold.1
+ -[MechanismBase handleEvaluationEvent:value:]
+ -[MechanismBase handleEvaluationEvent:value:reply:]
+ -[MechanismBase handleEvaluationEvent:value:timeout:reply:]
+ -[MechanismBase initWithEventIdentifier:remoteViewController:contextExternalizer:request:]
+ -[MechanismBase init]
+ -[MechanismBase log]
+ -[MechanismBase runWithHints:eventHandler:activationCompletion:reply:]
+ -[MechanismBase runWithHints:eventHandler:reply:]
+ -[MechanismBase setEvaluationMode:]
+ -[MechanismBase setEventHandler:]
+ -[MechanismBaseComposite contextExternalizer]
+ -[MechanismBiometry failureLimitWasExceeded]
+ -[MechanismBiometry failureLimit]
+ -[MechanismBiometry failuresInfoDictionaryWithError:]
+ -[MechanismBiometry failures]
+ -[MechanismBiometry handleBiometricStatusEventWithValue:completion:]
+ -[MechanismBiometry hasFallback]
+ -[MechanismBiometry hasUI]
+ -[MechanismBiometry setFailureLimit:]
+ -[MechanismBiometry setFailures:]
+ -[MechanismBiometry setHasFallback:]
+ -[MechanismBiometry setHasUI:]
+ -[MechanismKofN _runSubmechanismAtIndex:hints:eventHandler:succeeded:failed:results:reply:]
+ -[MechanismKofN contextExternalizer]
+ -[MechanismKofN runWithHints:eventHandler:activationCompletion:reply:]
+ -[MechanismKofNReorganizer runWithHints:eventHandler:reply:]
+ -[MechanismTouchIDWatch _runTouchIDWithHints:eventHandler:]
+ -[MechanismTouchIDWatch _runWatchWithHints:eventHandler:]
+ -[MechanismTouchIDWatch _runWithHints:eventHandler:]
+ -[MechanismTouchIDWatch runWithHints:eventHandler:activationCompletion:reply:]
+ -[MechanismUI runWithHints:eventHandler:reply:]
+ -[MechanismUI_PC .cxx_destruct]
+ -[MechanismUI_PC _failNonUiMechanismWithLostFocus:]
+ -[MechanismUI_PC _failNonUiMechanismWithLostFocus:].cold.1
+ -[MechanismUI_PC _shouldFinishWithError:]
+ -[MechanismUI_PC _shouldFinishWithResult:]
+ -[MechanismUI_PC _startBackgroundMechanismWithHints:]
+ -[MechanismUI_PC _startBackgroundMechanism]
+ -[MechanismUI_PC _startMechanismIfNeeded]
+ -[MechanismUI_PC _startNonUiMechanismWithGotFocus:]
+ -[MechanismUI_PC _startNonUiMechanismWithGotFocus:].cold.1
+ -[MechanismUI_PC _terminateBackgroundMechanismWithResult:error:]
+ -[MechanismUI_PC backoffCounter]
+ -[MechanismUI_PC extendedInternalInfoForRemoteUI]
+ -[MechanismUI_PC externalizedContextWithError:]
+ -[MechanismUI_PC findMechanismWithEventIdentifier:]
+ -[MechanismUI_PC finishRunWithResult:error:]
+ -[MechanismUI_PC handleEvaluationEvent:completion:]
+ -[MechanismUI_PC initWithNonUiMechanism:request:uiManager:]
+ -[MechanismUI_PC internalInfoWithReply:]
+ -[MechanismUI_PC runWithHints:eventHandler:activationCompletion:reply:]
+ -[MechanismUI_PC runWithHints:eventsDelegate:reply:]
+ -[MechanismUI_PC shouldFinishRunWithResult:error:]
+ -[MechanismUI_PC uiEvent:options:]
+ -[RemoteUIActivator hasInvalidatedUIForRequestIdentifier:]
+ -[RemoteUIActivator invalidateUIForRequestIdentifier:]
+ -[RemoteUIManager connectionToRemoteUIInvalidatedForIdentifier:reply:]
+ -[RemoteUIManager didReceiveError:forRequestIdentifier:]
+ -[_RemoteUIManager _anonymousListenerWithIdentifier:].cold.1
+ -[_RemoteUIManager connectionToRemoteUIInvalidatedForIdentifier:reply:]
+ -[_RemoteUIManager didReceiveError:forRequestIdentifier:]
+ GCC_except_table17
+ GCC_except_table19
+ GCC_except_table23
+ GCC_except_table41
+ GCC_except_table46
+ GCC_except_table55
+ GCC_except_table56
+ GCC_except_table60
+ GCC_except_table63
+ GCC_except_table95
+ OBJC_IVAR_$_ACMContextRecord._contextExternalizer
+ OBJC_IVAR_$_MechanismBase._contextExternalizer
+ OBJC_IVAR_$_MechanismBase._evaluationMode
+ OBJC_IVAR_$_MechanismBase._eventHandler
+ OBJC_IVAR_$_MechanismBiometry._failureLimit
+ OBJC_IVAR_$_MechanismBiometry._failures
+ OBJC_IVAR_$_MechanismBiometry._hasFallback
+ OBJC_IVAR_$_MechanismBiometry._hasUI
+ OBJC_IVAR_$_MechanismUI_PC._additionalControllerInternalInfo
+ OBJC_IVAR_$_MechanismUI_PC._backgroundMechanism
+ OBJC_IVAR_$_MechanismUI_PC._continueMechanisms
+ OBJC_IVAR_$_MechanismUI_PC._eventProcessing
+ OBJC_IVAR_$_MechanismUI_PC._fallbackMechanism
+ OBJC_IVAR_$_MechanismUI_PC._internalInfo
+ OBJC_IVAR_$_MechanismUI_PC._mechanismIndex
+ OBJC_IVAR_$_MechanismUI_PC._nonUiMechanism
+ OBJC_IVAR_$_MechanismUI_PC._policy
+ OBJC_IVAR_$_MechanismUI_PC._policyOptions
+ OBJC_IVAR_$_MechanismUI_PC._previousResult
+ OBJC_IVAR_$_MechanismUI_PC._request
+ OBJC_IVAR_$_MechanismUI_PC._uiManager
+ OBJC_IVAR_$_MechanismUI_PC._usingSecureIO
+ _LACAuditTokenUsageDefault
+ _LACAuditTokenUsageLSApplicationIdentity
+ _LACAuditTokenUsageTCC
+ _LACCredentialPassphrase
+ _LACErrorCodeAppCancel
+ _LACErrorCodeAuthenticationFailed
+ _LACErrorCodeBiometryDisconnected
+ _LACErrorCodeBiometryLockout
+ _LACErrorCodeBiometryNotEnrolled
+ _LACErrorCodeNotFound
+ _LACErrorCodeNotInteractive
+ _LACErrorCodeNotSupported
+ _LACErrorCodeRequestFailed
+ _LACErrorCodeUserCancel
+ _LACErrorCodeUserFallback
+ _LACErrorSubcodeCanceledByParentMechanismOnFailure
+ _LACErrorSubcodeCanceledByParentMechanismOnSuccess
+ _LACErrorSubcodeLostFocus
+ _LACEvaluationEventResponseKeyIsShowingUIBeforeFailure
+ _LACEvaluationRequestPayloadKeyConcurrentEvaluationConfig
+ _LACEvaluationRequestPayloadKeyInternalInfo
+ _LACEventParamActive
+ _LACEventParamCredentialPresent
+ _LACEventParamError
+ _LACEventParamParent
+ _LACEventParamParentK
+ _LACEventParamParentN
+ _LACEventParamPasscodeVerified
+ _LACEventParamPostRequisite
+ _LACEventParamPreRequisite
+ _LACEventPassphrase
+ _LACEventProcessingOptionMirrorDefaultUI
+ _LACEventPushButton
+ _LACEventTouchID
+ _LACEventTouchIDWatch
+ _LACEventUI
+ _LACEventWatch
+ _LACInternalOperationPayment
+ _LACLogEnvironment
+ _LACLogEvaluationMechanism
+ _LACMechanismUserInfoKeyMaxFailuresExceeded
+ _LACMechanismUserInfoKeyUnboundMatch
+ _LACMechanismUserInfoKeyUnderlyingError
+ _LACMechanismUserInfoKeyWillTryToRecover
+ _LACPolicyDeviceOwnerAuthenticationWithBiometrics
+ _LACPolicyOptionEventProcessing
+ _LACPolicyOptionPINFirst
+ _LACPolicyOptionSkipDoublePress
+ _LACPolicyOptionUserFallback
+ _LACPolicyTokenAuthentication
+ _LACResultUpdateACL
+ _OBJC_CLASS_$_EvaluationRequest
+ _OBJC_CLASS_$_LACEvaluationEvent
+ _OBJC_CLASS_$_LACMutableEvaluationEventValueActivity
+ _OBJC_CLASS_$_LACMutableEvaluationEventValuePasscodeStatus
+ _OBJC_CLASS_$_LACRemoteUIParams
+ _OBJC_CLASS_$_MechanismUI_PC
+ _OBJC_METACLASS_$_MechanismUI_PC
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ __35-[MechanismUI uiSuccessWithResult:]_block_invoke.47
+ __38-[MechanismBase pause:forEvent:error:]_block_invoke.126
+ __52-[MechanismUI _transitionToController:internalInfo:]_block_invoke.88
+ __52-[_RemoteUIManager connectRemoteUI:requestID:reply:]_block_invoke.145
+ __59-[MechanismBase handleEvaluationEvent:value:timeout:reply:]_block_invoke.140
+ __79-[_RemoteUIManager dismissRemoteUI:uiMechanism:uiDisappeared:shouldIdle:reply:]_block_invoke.105
+ __79-[_RemoteUIManager dismissRemoteUI:uiMechanism:uiDisappeared:shouldIdle:reply:]_block_invoke.110
+ __OBJC_$_INSTANCE_METHODS_MechanismUI_PC
+ __OBJC_$_INSTANCE_VARIABLES_MechanismUI_PC
+ __OBJC_$_PROP_LIST_LACAuthenticationUIProxy
+ __OBJC_$_PROP_LIST_LACUIMechanism
+ __OBJC_$_PROP_LIST_MechanismUI_PC
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LACAuthenticationUIEventHandling
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LACAuthenticationUIProxy
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LACContextUIDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LACEvaluationEventHandling
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_LACRemoteUIManaging
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LACAuthenticationUIEventHandling
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LACAuthenticationUIProxy
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LACContextUIDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LACEvaluationEventHandling
+ __OBJC_$_PROTOCOL_METHOD_TYPES_LACRemoteUIManaging
+ __OBJC_$_PROTOCOL_REFS_LACAuthenticationUIEventHandling
+ __OBJC_$_PROTOCOL_REFS_LACAuthenticationUIProxy
+ __OBJC_$_PROTOCOL_REFS_LACContextUIDelegate
+ __OBJC_$_PROTOCOL_REFS_LACEvaluationEventHandling
+ __OBJC_$_PROTOCOL_REFS_LACRemoteUIManaging
+ __OBJC_CLASS_PROTOCOLS_$_MechanismUI_PC
+ __OBJC_CLASS_RO_$_MechanismUI_PC
+ __OBJC_LABEL_PROTOCOL_$_LACAuthenticationUIEventHandling
+ __OBJC_LABEL_PROTOCOL_$_LACAuthenticationUIProxy
+ __OBJC_LABEL_PROTOCOL_$_LACContextUIDelegate
+ __OBJC_LABEL_PROTOCOL_$_LACEvaluationEventHandling
+ __OBJC_LABEL_PROTOCOL_$_LACRemoteUIManaging
+ __OBJC_METACLASS_RO_$_MechanismUI_PC
+ __OBJC_PROTOCOL_$_LACAuthenticationUIEventHandling
+ __OBJC_PROTOCOL_$_LACAuthenticationUIProxy
+ __OBJC_PROTOCOL_$_LACContextUIDelegate
+ __OBJC_PROTOCOL_$_LACEvaluationEventHandling
+ __OBJC_PROTOCOL_$_LACRemoteUIManaging
+ ___40-[MechanismBase activateWithCompletion:]_block_invoke
+ ___42-[MechanismUI_PC _shouldFinishWithResult:]_block_invoke
+ ___43-[MechanismUI_PC _startBackgroundMechanism]_block_invoke
+ ___45-[MechanismBase handleEvaluationEvent:value:]_block_invoke
+ ___49-[MechanismBase runWithHints:eventHandler:reply:]_block_invoke
+ ___53-[MechanismUI_PC _startBackgroundMechanismWithHints:]_block_invoke
+ ___55-[MechanismBase responseEventWithParams:timeout:reply:]_block_invoke_3
+ ___56-[RemoteUIManager didReceiveError:forRequestIdentifier:]_block_invoke
+ ___57-[MechanismTouchIDWatch _runWatchWithHints:eventHandler:]_block_invoke
+ ___59-[MechanismBase handleEvaluationEvent:value:timeout:reply:]_block_invoke
+ ___59-[MechanismBase handleEvaluationEvent:value:timeout:reply:]_block_invoke_2
+ ___59-[MechanismTouchIDWatch _runTouchIDWithHints:eventHandler:]_block_invoke
+ ___68-[MechanismBiometry handleBiometricStatusEventWithValue:completion:]_block_invoke
+ ___70-[MechanismKofN runWithHints:eventHandler:activationCompletion:reply:]_block_invoke
+ ___70-[RemoteUIManager connectionToRemoteUIInvalidatedForIdentifier:reply:]_block_invoke
+ ___71-[MechanismUI_PC runWithHints:eventHandler:activationCompletion:reply:]_block_invoke
+ ___78-[MechanismTouchIDWatch runWithHints:eventHandler:activationCompletion:reply:]_block_invoke
+ ___91-[MechanismKofN _runSubmechanismAtIndex:hints:eventHandler:succeeded:failed:results:reply:]_block_invoke
+ ___block_descriptor_48_e8_32bs40w_e34_v24?0"NSDictionary"8"NSError"16l
+ ___block_descriptor_48_e8_32r40w_e20_v20?0B8"NSError"12l
+ ___block_descriptor_48_e8_32s40bs_e73_v40?0"<LACUIMechanism>"8"<LACBackoffCounter>"16"NSData"24"NSError"32l
+ ___block_descriptor_56_e8_32s40bs48w_e73_v40?0"<LACUIMechanism>"8"<LACBackoffCounter>"16"NSData"24"NSError"32l
+ ___block_descriptor_56_e8_32s40s48w_e5_v8?0l
+ ___block_descriptor_64_e8_32s40s48bs56w_e34_v24?0"NSDictionary"8"NSError"16l
+ ___block_descriptor_72_e8_32s40s48bs56bs64w_e34_v24?0"NSDictionary"8"NSError"16l
+ ___copy_helper_block_e8_32b40w
+ ___copy_helper_block_e8_32s40s48b56b64w
+ ___destroy_helper_block_e8_32s40s48s56s64w
+ __block_literal_global.125
+ __block_literal_global.128
+ __block_literal_global.132
+ __block_literal_global.144
+ __block_literal_global.162
+ __block_literal_global.213
+ __block_literal_global.90
+ _objc_msgSend$_runSubmechanismAtIndex:hints:eventHandler:succeeded:failed:results:reply:
+ _objc_msgSend$_runTouchIDWithHints:eventHandler:
+ _objc_msgSend$_runWatchWithHints:eventHandler:
+ _objc_msgSend$_runWithHints:eventHandler:
+ _objc_msgSend$_runWithHints:replyToRun:error:
+ _objc_msgSend$_shouldFinishWithError:
+ _objc_msgSend$_shouldFinishWithResult:
+ _objc_msgSend$_startMechanismIfNeeded
+ _objc_msgSend$activateWithCompletion:
+ _objc_msgSend$client
+ _objc_msgSend$connectionToRemoteUIInvalidatedForIdentifier:reply:
+ _objc_msgSend$contextExternalizer
+ _objc_msgSend$didReceiveError:forRequestIdentifier:
+ _objc_msgSend$evaluationMode
+ _objc_msgSend$eventHandler
+ _objc_msgSend$externalizedContextWithError:
+ _objc_msgSend$failureLimit
+ _objc_msgSend$failureLimitWasExceeded
+ _objc_msgSend$failures
+ _objc_msgSend$failuresInfoDictionaryWithError:
+ _objc_msgSend$featureFlagPresentationContextEnabled
+ _objc_msgSend$handleEvaluationEvent:completion:
+ _objc_msgSend$handleEvaluationEvent:value:
+ _objc_msgSend$handleEvaluationEvent:value:reply:
+ _objc_msgSend$handleEvaluationEvent:value:timeout:reply:
+ _objc_msgSend$hasInvalidatedUIForRequestIdentifier:
+ _objc_msgSend$idleUIListener
+ _objc_msgSend$initWithMechanism:evaluationMode:eventType:value:
+ _objc_msgSend$invalidateUIForRequestIdentifier:
+ _objc_msgSend$isEventPaused:
+ _objc_msgSend$mechanism:didProduceEvent:
+ _objc_msgSend$processId
+ _objc_msgSend$runWithHints:eventHandler:activationCompletion:reply:
+ _objc_msgSend$runWithHints:eventHandler:reply:
+ _objc_msgSend$setAuthenticationHints:
+ _objc_msgSend$setEvaluationError:
+ _objc_msgSend$setEvaluationMode:
+ _objc_msgSend$setIsActive:
+ _objc_msgSend$setParentK:
+ _objc_msgSend$setParentN:
+ _objc_msgSend$setPostRequisite:
+ _objc_msgSend$setPreRequisite:
+ _objc_msgSend$setUiEventDelegate:
+ _objc_msgSend$setVerificationResult:
- -[ACMContextRecord cachedExternalizationDelegate]
- -[ACMContextRecord initWithACMContext:cachedExternalizationDelegate:]
- -[MechanismBase cachedExternalizationDelegate]
- -[MechanismBase failureLimit]
- -[MechanismBase failuresInfoDictionaryWithError:]
- -[MechanismBase failures]
- -[MechanismBase initWithEventIdentifier:remoteViewController:cachedExternalizationDelegate:request:]
- -[MechanismBase requiresRemoteUIWithEventProcessing:]
- -[MechanismBase requiresRemoteViewControllerUiWithEventProcessing:]
- -[MechanismBase setFailureLimit:]
- -[MechanismBase setFailures:]
- -[MechanismBase willTryToRecover]
- -[MechanismBiometry evaluationMode]
- -[MechanismBiometry setEvaluationMode:]
- -[MechanismKofN _runSubmechanismAtIndex:hints:eventsDelegate:succeeded:failed:results:reply:]
- -[MechanismKofN cachedExternalizationDelegate]
- -[MechanismKofN requiresRemoteViewControllerUiWithEventProcessing:]
- -[MechanismTouchIDWatch _runTouchIDWithHints:eventsDelegate:]
- -[MechanismTouchIDWatch _runWatchWithHints:eventsDelegate:]
- -[MechanismUI authMethodWithReply:]
- -[MechanismUI externalizedContextWithReply:]
- -[RemoteUIActivator hasInvalidatedUIForRequest:]
- -[RemoteUIActivator invalidateUIForRequest:]
- -[RemoteUIActivator_Legacy .cxx_destruct]
- -[RemoteUIActivator_Legacy _connectToUIAgent:]
- -[RemoteUIActivator_Legacy _disconnectFromUIAgent]
- -[RemoteUIActivator_Legacy _prepareUIAgentListener]
- -[RemoteUIActivator_Legacy activateUIWithParams:]
- -[RemoteUIActivator_Legacy activateUIWithParams:].cold.1
- -[RemoteUIActivator_Legacy activateUIWithParams:].cold.2
- -[RemoteUIActivator_Legacy delegate]
- -[RemoteUIActivator_Legacy hasInvalidatedUIForRequest:]
- -[RemoteUIActivator_Legacy init]
- -[RemoteUIActivator_Legacy invalidateUIForRequest:]
- -[RemoteUIActivator_Legacy invalidateUIForRequest:].cold.1
- -[RemoteUIActivator_Legacy setDelegate:]
- -[RemoteUIManager connectionToViewServiceInvalidatedForIdentifier:reply:]
- -[RemoteUIManager didReceiveExpectedError:]
- -[RemoteUIManager didReceiveUnexpectedError:]
- -[RemoteUIParams .cxx_destruct]
- -[RemoteUIParams auditTokenData]
- -[RemoteUIParams description]
- -[RemoteUIParams evaluationRequest]
- -[RemoteUIParams forSiri]
- -[RemoteUIParams forSoftwareUpdate]
- -[RemoteUIParams hostedRemoteController]
- -[RemoteUIParams identifier]
- -[RemoteUIParams initWithMechanism:]
- -[RemoteUIParams initWithMechanism:hostedRemoteController:]
- -[RemoteUIParams lsApplicationIdentity]
- -[RemoteUIParams notificationCenter]
- -[RemoteUIParams pid]
- -[RemoteUIParams remoteUI]
- -[RemoteUIParams requestID]
- -[RemoteUIParams setNotificationCenter:]
- -[RemoteUIParams setRemoteUI:]
- -[RemoteUIParams uiMechanism]
- -[RemoteUIParams userId]
- -[_RemoteUIManager connectionToViewServiceInvalidatedForIdentifier:reply:]
- -[_RemoteUIManager didReceiveExpectedError:]
- -[_RemoteUIManager didReceiveUnexpectedError:]
- GCC_except_table4
- GCC_except_table42
- GCC_except_table45
- GCC_except_table47
- GCC_except_table57
- GCC_except_table61
- GCC_except_table77
- OBJC_IVAR_$_ACMContextRecord._cachedExternalizationDelegate
- OBJC_IVAR_$_MechanismBase._cachedExternalizationDelegate
- OBJC_IVAR_$_MechanismBase._failureLimit
- OBJC_IVAR_$_MechanismBase._failures
- OBJC_IVAR_$_MechanismBiometry._evaluationMode
- OBJC_IVAR_$_RemoteUIActivator_Legacy._agentConnection
- OBJC_IVAR_$_RemoteUIActivator_Legacy._agentListener
- OBJC_IVAR_$_RemoteUIActivator_Legacy._delegate
- OBJC_IVAR_$_RemoteUIParams._evaluationRequest
- OBJC_IVAR_$_RemoteUIParams._hostedRemoteController
- OBJC_IVAR_$_RemoteUIParams._identifier
- OBJC_IVAR_$_RemoteUIParams._notificationCenter
- OBJC_IVAR_$_RemoteUIParams._remoteUI
- OBJC_IVAR_$_RemoteUIParams._uiMechanism
- OBJC_IVAR_$_RemoteUIParams._uiRequest
- _LACErrorDomain
- _LACEvaluationRequestPayloadKeyConcurrentIdleUIListener
- _OBJC_CLASS_$_LACMobileGestalt
- _OBJC_CLASS_$_LAUtils
- _OBJC_CLASS_$_NSConstantArray
- _OBJC_CLASS_$_NSConstantIntegerNumber
- _OBJC_CLASS_$_NSXPCConnection
- _OBJC_CLASS_$_NSXPCInterface
- _OBJC_CLASS_$_RemoteUIActivator_Legacy
- _OBJC_CLASS_$_RemoteUIParams
- _OBJC_METACLASS_$_RemoteUIActivator_Legacy
- _OBJC_METACLASS_$_RemoteUIParams
- __35-[MechanismUI uiSuccessWithResult:]_block_invoke.62
- __36-[MechanismBase externalizedContext]_block_invoke.cold.1
- __38-[MechanismBase pause:forEvent:error:]_block_invoke.136
- __46-[RemoteUIActivator_Legacy _connectToUIAgent:]_block_invoke.68
- __46-[RemoteUIActivator_Legacy _connectToUIAgent:]_block_invoke.68.cold.1
- __46-[RemoteUIActivator_Legacy _connectToUIAgent:]_block_invoke.cold.1
- __49-[RemoteUIActivator_Legacy activateUIWithParams:]_block_invoke.10
- __49-[RemoteUIActivator_Legacy activateUIWithParams:]_block_invoke.10.cold.1
- __52-[MechanismUI _transitionToController:internalInfo:]_block_invoke.118
- __52-[_RemoteUIManager connectRemoteUI:requestID:reply:]_block_invoke.144
- __55-[MechanismBase responseEventWithParams:timeout:reply:]_block_invoke.152
- __79-[_RemoteUIManager dismissRemoteUI:uiMechanism:uiDisappeared:shouldIdle:reply:]_block_invoke.104
- __79-[_RemoteUIManager dismissRemoteUI:uiMechanism:uiDisappeared:shouldIdle:reply:]_block_invoke.109
- __OBJC_$_INSTANCE_METHODS_RemoteUIActivator_Legacy
- __OBJC_$_INSTANCE_METHODS_RemoteUIParams
- __OBJC_$_INSTANCE_VARIABLES_RemoteUIActivator_Legacy
- __OBJC_$_INSTANCE_VARIABLES_RemoteUIParams
- __OBJC_$_PROP_LIST_RemoteUIActivator_Legacy
- __OBJC_$_PROP_LIST_RemoteUIParams
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_LACContextExternalizing
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_LACRemoteUIServerProtocol
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_LAUIDelegate
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_LAUIXPC
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_LACContextExternalizing
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_RemoteUIManaging
- __OBJC_$_PROTOCOL_METHOD_TYPES_LACContextExternalizing
- __OBJC_$_PROTOCOL_METHOD_TYPES_LACRemoteUIServerProtocol
- __OBJC_$_PROTOCOL_METHOD_TYPES_LAUIDelegate
- __OBJC_$_PROTOCOL_METHOD_TYPES_LAUIXPC
- __OBJC_$_PROTOCOL_METHOD_TYPES_RemoteUIManaging
- __OBJC_$_PROTOCOL_REFS_LACContextExternalizing
- __OBJC_$_PROTOCOL_REFS_LACRemoteUIServerProtocol
- __OBJC_$_PROTOCOL_REFS_LAUIXPC
- __OBJC_$_PROTOCOL_REFS_RemoteUIManaging
- __OBJC_CLASS_PROTOCOLS_$_RemoteUIActivator_Legacy
- __OBJC_CLASS_RO_$_RemoteUIActivator_Legacy
- __OBJC_CLASS_RO_$_RemoteUIParams
- __OBJC_LABEL_PROTOCOL_$_LACContextExternalizing
- __OBJC_LABEL_PROTOCOL_$_LACRemoteUIServerProtocol
- __OBJC_LABEL_PROTOCOL_$_LAUIDelegate
- __OBJC_LABEL_PROTOCOL_$_LAUIXPC
- __OBJC_LABEL_PROTOCOL_$_RemoteUIManaging
- __OBJC_METACLASS_RO_$_RemoteUIActivator_Legacy
- __OBJC_METACLASS_RO_$_RemoteUIParams
- __OBJC_PROTOCOL_$_LACContextExternalizing
- __OBJC_PROTOCOL_$_LACRemoteUIServerProtocol
- __OBJC_PROTOCOL_$_LAUIDelegate
- __OBJC_PROTOCOL_$_LAUIXPC
- __OBJC_PROTOCOL_$_RemoteUIManaging
- __OBJC_PROTOCOL_REFERENCE_$_LAUIXPC
- ___36-[MechanismBase externalizedContext]_block_invoke
- ___43-[RemoteUIManager didReceiveExpectedError:]_block_invoke
- ___45-[RemoteUIManager didReceiveUnexpectedError:]_block_invoke
- ___46-[RemoteUIActivator_Legacy _connectToUIAgent:]_block_invoke
- ___49-[RemoteUIActivator_Legacy activateUIWithParams:]_block_invoke
- ___59-[MechanismTouchIDWatch _runWatchWithHints:eventsDelegate:]_block_invoke
- ___61-[MechanismTouchIDWatch _runTouchIDWithHints:eventsDelegate:]_block_invoke
- ___73-[RemoteUIManager connectionToViewServiceInvalidatedForIdentifier:reply:]_block_invoke
- ___93-[MechanismKofN _runSubmechanismAtIndex:hints:eventsDelegate:succeeded:failed:results:reply:]_block_invoke
- ___block_descriptor_32_e20_v20?0B8"NSError"12l
- ___block_descriptor_48_e8_32s40bs_e62_v32?0"<LACUIMechanism>"8"<LACBackoffCounter>"16"NSError"24l
- ___block_descriptor_56_e8_32s40bs48w_e62_v32?0"<LACUIMechanism>"8"<LACBackoffCounter>"16"NSError"24l
- ___block_descriptor_56_e8_32s40s48r_e28_v24?0"NSData"8"NSError"16l
- ___copy_helper_block_e8_32s40s48r
- ___destroy_helper_block_e8_32s40s48r
- __block_literal_global.122
- __block_literal_global.13
- __block_literal_global.138
- __block_literal_global.146
- __block_literal_global.173
- __block_literal_global.243
- _dispatch_semaphore_create
- _dispatch_semaphore_signal
- _dispatch_semaphore_wait
- _objc_msgSend$_connectToUIAgent:
- _objc_msgSend$_disconnectFromUIAgent
- _objc_msgSend$_prepareUIAgentListener
- _objc_msgSend$_runSubmechanismAtIndex:hints:eventsDelegate:succeeded:failed:results:reply:
- _objc_msgSend$_runTouchIDWithHints:eventsDelegate:
- _objc_msgSend$_runWatchWithHints:eventsDelegate:
- _objc_msgSend$_setQueue:
- _objc_msgSend$_xpcConnection
- _objc_msgSend$cachedExternalizationDelegate
- _objc_msgSend$caller
- _objc_msgSend$clientAuditTokenData
- _objc_msgSend$clientProcessId
- _objc_msgSend$connectionToViewServiceInvalidatedForIdentifier:reply:
- _objc_msgSend$currentUID
- _objc_msgSend$didReceiveExpectedError:
- _objc_msgSend$didReceiveUnexpectedError:
- _objc_msgSend$domain
- _objc_msgSend$error:hasCodeFromArray:
- _objc_msgSend$errorPlatformDoesNotSupportAction:
- _objc_msgSend$errorWithCode:subcode:message:
- _objc_msgSend$externalizedContextWithReply:
- _objc_msgSend$featureFlagLaunchAngelEnabled
- _objc_msgSend$forSiri
- _objc_msgSend$forSoftwareUpdate
- _objc_msgSend$hasInvalidatedUIForRequest:
- _objc_msgSend$hostedRemoteController
- _objc_msgSend$initWithMachServiceName:options:
- _objc_msgSend$instanceId
- _objc_msgSend$interfaceWithProtocol:
- _objc_msgSend$invalidateUIForRequest:
- _objc_msgSend$isAuditTokenApplicationIdentity
- _objc_msgSend$isForSiri
- _objc_msgSend$isForSoftwareUpdate
- _objc_msgSend$isRunningInRecovery
- _objc_msgSend$isRunningInSystemContext
- _objc_msgSend$lsApplicationIdentity
- _objc_msgSend$pid
- _objc_msgSend$remoteObjectProxyWithErrorHandler:
- _objc_msgSend$requestID
- _objc_msgSend$requiresRemoteUIWithEventProcessing:
- _objc_msgSend$requiresRemoteViewControllerUiWithEventProcessing:
- _objc_msgSend$resume
- _objc_msgSend$setInterruptionHandler:
- _objc_msgSend$setInvalidationHandler:
- _objc_msgSend$setRemoteObjectInterface:
- _objc_msgSend$showUI:endpoint:reply:
- _objc_msgSend$userId
- _objc_retainAutoreleaseReturnValue
- _xpc_connection_set_target_uid

```

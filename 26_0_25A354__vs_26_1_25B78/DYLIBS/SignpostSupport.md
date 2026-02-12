## SignpostSupport

> `/System/Library/PrivateFrameworks/SignpostSupport.framework/Versions/A/SignpostSupport`

```diff

-173.0.0.0.0
-  __TEXT.__text: 0x518f8
-  __TEXT.__auth_stubs: 0x3c0
-  __TEXT.__objc_methlist: 0x622c
-  __TEXT.__const: 0x238
-  __TEXT.__cstring: 0x16da9
-  __TEXT.__oslogstring: 0xe6a
+174.7.0.0.0
+  __TEXT.__text: 0x52884
+  __TEXT.__auth_stubs: 0x3d0
+  __TEXT.__objc_methlist: 0x631c
+  __TEXT.__const: 0x248
+  __TEXT.__cstring: 0x16f0a
+  __TEXT.__oslogstring: 0xeb0
   __TEXT.__gcc_except_tab: 0x28c
   __TEXT.__ustring: 0x3e
-  __TEXT.__unwind_info: 0x1228
+  __TEXT.__unwind_info: 0x1268
   __TEXT.__objc_classname: 0xd2a
-  __TEXT.__objc_methname: 0xea97
-  __TEXT.__objc_methtype: 0x118e
-  __TEXT.__objc_stubs: 0x88e0
+  __TEXT.__objc_methname: 0xef1b
+  __TEXT.__objc_methtype: 0x11e3
+  __TEXT.__objc_stubs: 0x8ac0
   __DATA_CONST.__got: 0x300
-  __DATA_CONST.__const: 0x4c0
+  __DATA_CONST.__const: 0x4e0
   __DATA_CONST.__objc_classlist: 0x2e8
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2990
+  __DATA_CONST.__objc_selrefs: 0x2a28
   __DATA_CONST.__objc_superrefs: 0x260
   __DATA_CONST.__objc_arraydata: 0x5058
-  __AUTH_CONST.__auth_got: 0x1f0
-  __AUTH_CONST.__const: 0x1290
-  __AUTH_CONST.__cfstring: 0x183c0
-  __AUTH_CONST.__objc_const: 0xd800
+  __AUTH_CONST.__auth_got: 0x1f8
+  __AUTH_CONST.__const: 0x1340
+  __AUTH_CONST.__cfstring: 0x18400
+  __AUTH_CONST.__objc_const: 0xd8b8
   __AUTH_CONST.__objc_arrayobj: 0x3c0
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_intobj: 0x1b0
   __AUTH.__objc_data: 0x5f0
-  __DATA.__objc_ivar: 0x8ec
-  __DATA.__data: 0xb48
-  __DATA.__bss: 0x3a0
+  __DATA.__objc_ivar: 0x8f8
+  __DATA.__data: 0xb68
+  __DATA.__bss: 0x3b8
   __DATA_DIRTY.__objc_data: 0x1720
   __DATA_DIRTY.__bss: 0x10
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: D198F2F9-8DC9-3561-8914-285079F5240D
-  Functions: 2328
-  Symbols:   5428
+  UUID: 554A694F-900E-384E-9594-4173E97B5826
+  Functions: 2355
+  Symbols:   5487
   CStrings:  0
 
Symbols:
+ +[SignpostAnimationInterval effectiveGlitchTimeRatioContributedVersion]
+ +[SignpostAnimationInterval effectiveGlitchTimeRatioContributedVersion].cold.1
+ +[SignpostAnimationInterval effectiveGlitchTimeRatioContributedVersion].cold.2
+ +[SignpostAnimationInterval forcedGlitchTimeRatioContributedVersion]
+ +[SignpostAnimationInterval normalizeOverrunIntervals:]
+ +[SignpostAnimationInterval setForcedGlitchTimeRatioContributedVersion:]
+ -[SignpostAnimationInterval _timeRatioForTimeIntervalArray:applyPerceptionAdjustments:].cold.1
+ -[SignpostAnimationSubInterval setStartMachContinuousTime:]
+ -[SignpostFrameLifetimeInterval _glitchIntervalBeginTime:roundingUp:previousMCT:hasLongUpdateSequence:]
+ -[SignpostFrameLifetimeInterval _glitchIntervalWithRoundingUp:previousMCT:hasLongUpdateSequence:]
+ -[SignpostFrameLifetimeInterval _inProcessGlitchIntervalBeginTime:targetMCT:previousMCT:hasLongUpdateSequence:]
+ -[SignpostFrameLifetimeInterval _inProcessGlitchIntervalBeginTime:targetMCT:previousMCT:hasLongUpdateSequence:].cold.1
+ -[SignpostFrameLifetimeInterval _inProcessGlitchIntervalWithTargetMCT:previousMCT:hasLongUpdateSequence:]
+ -[SignpostFrameLifetimeInterval isMaintaningFrameCadanceWithPreviousFrameLifetime]
+ -[SignpostFrameLifetimeInterval setIsMaintaningFrameCadanceWithPreviousFrameLifetime:]
+ -[SignpostIntervalBuilder _splitAnimationWithBeginEvent:atEvent:intervalBuilderSource:]
+ -[SignpostIntervalBuilder _splitAnimationsIfNeededWithEvent:intervalBuilderSource:]
+ -[SignpostIntervalBuilder isProcessingSplitAnimations]
+ -[SignpostIntervalBuilder maximumAnimationIntervalProcessingDuration]
+ -[SignpostIntervalBuilder processBeginEvent:intervalBuilderSource:]
+ -[SignpostIntervalBuilder processEmittedEvent:intervalBuilderSource:]
+ -[SignpostIntervalBuilder setIsProcessingSplitAnimations:]
+ -[SignpostIntervalBuilder setMaximumAnimationIntervalProcessingDuration:]
+ -[SignpostSupportObjectExtractor processSynthesizedIntervalSplitEvent:]
+ -[SignpostUpdateSequenceInterval _durationRelativeToLifetimeAndPreviousUpdate]
+ GCC_except_table77
+ GCC_except_table82
+ OBJC_IVAR_$_SignpostFrameLifetimeInterval._isMaintaningFrameCadanceWithPreviousFrameLifetime
+ OBJC_IVAR_$_SignpostIntervalBuilder._isProcessingSplitAnimations
+ OBJC_IVAR_$_SignpostIntervalBuilder._maximumAnimationIntervalProcessingDuration
+ SignpostReporterAllowlistedStringSet.allowlistSet.11
+ SignpostReporterAllowlistedStringSet.allowlistSet.16
+ SignpostReporterAllowlistedStringSet.allowlistSet.21
+ SignpostReporterAllowlistedStringSet.allowlistSet.26
+ SignpostReporterAllowlistedStringSet.allowlistSet.31
+ SignpostReporterAllowlistedStringSet.onceToken.12
+ SignpostReporterAllowlistedStringSet.onceToken.17
+ SignpostReporterAllowlistedStringSet.onceToken.22
+ SignpostReporterAllowlistedStringSet.onceToken.27
+ SignpostReporterAllowlistedStringSet.onceToken.32
+ SignpostReporterShouldUseAllowlist.cold.1
+ SignpostReporterShouldUseAllowlist.useAllowlist
+ _OUTLINED_FUNCTION_4
+ _SignpostReporterAllowlistSetDoInternalVariantCheck
+ __46-[SignpostAnimationInterval overrunIntervals:]_block_invoke.752
+ __67-[SignpostIntervalBuilder processBeginEvent:intervalBuilderSource:]_block_invoke.cold.1
+ __SignpostReporterAllowlistedStringSet_block_invoke.13
+ __SignpostReporterAllowlistedStringSet_block_invoke.13.cold.1
+ __SignpostReporterAllowlistedStringSet_block_invoke.13.cold.10
+ __SignpostReporterAllowlistedStringSet_block_invoke.13.cold.2
+ __SignpostReporterAllowlistedStringSet_block_invoke.13.cold.3
+ __SignpostReporterAllowlistedStringSet_block_invoke.13.cold.4
+ __SignpostReporterAllowlistedStringSet_block_invoke.13.cold.5
+ __SignpostReporterAllowlistedStringSet_block_invoke.13.cold.6
+ __SignpostReporterAllowlistedStringSet_block_invoke.13.cold.7
+ __SignpostReporterAllowlistedStringSet_block_invoke.13.cold.8
+ __SignpostReporterAllowlistedStringSet_block_invoke.13.cold.9
+ __SignpostReporterAllowlistedStringSet_block_invoke.18
+ __SignpostReporterAllowlistedStringSet_block_invoke.18.cold.1
+ __SignpostReporterAllowlistedStringSet_block_invoke.23
+ __SignpostReporterAllowlistedStringSet_block_invoke.23.cold.1
+ __SignpostReporterAllowlistedStringSet_block_invoke.28
+ __SignpostReporterAllowlistedStringSet_block_invoke.28.cold.1
+ __SignpostReporterAllowlistedStringSet_block_invoke.33
+ __SignpostReporterAllowlistedStringSet_block_invoke.33.cold.1
+ ___55+[SignpostAnimationInterval normalizeOverrunIntervals:]_block_invoke
+ ___55+[SignpostAnimationInterval normalizeOverrunIntervals:]_block_invoke_2
+ ___67-[SignpostIntervalBuilder processBeginEvent:intervalBuilderSource:]_block_invoke
+ ___71+[SignpostAnimationInterval effectiveGlitchTimeRatioContributedVersion]_block_invoke
+ ___87-[SignpostAnimationInterval _timeRatioForTimeIntervalArray:applyPerceptionAdjustments:]_block_invoke_2
+ ___block_descriptor_32_e71_q24?0"SignpostFrameOverrunInterval"8"SignpostFrameOverrunInterval"16l
+ ___block_descriptor_40_e8_32s_e55_B24?0"SignpostFrameOverrunInterval"8"NSDictionary"16l
+ ___block_descriptor_48_e8_32s_e39_Q16?0"<SignpostSupportTimeInterval>"8l
+ ___block_descriptor_64_e8_32s40s48s56r_e5_v8?0l
+ __block_literal_global.10
+ __block_literal_global.1052
+ __block_literal_global.15
+ __block_literal_global.20
+ __block_literal_global.25
+ __block_literal_global.258
+ __block_literal_global.2803
+ __block_literal_global.2889
+ __block_literal_global.2900
+ __block_literal_global.30
+ __block_literal_global.3001
+ __block_literal_global.3090
+ __block_literal_global.3176
+ __block_literal_global.37
+ __block_literal_global.3823
+ __block_literal_global.3846
+ __block_literal_global.3863
+ __block_literal_global.3898
+ __block_literal_global.3915
+ __block_literal_global.3935
+ __block_literal_global.3979
+ __block_literal_global.41
+ __block_literal_global.46
+ __block_literal_global.470
+ __block_literal_global.692
+ __block_literal_global.733
+ __block_literal_global.746
+ __block_literal_global.749
+ __block_literal_global.756
+ __block_literal_global.759
+ __block_literal_global.761
+ __block_literal_global.763
+ __block_literal_global.765
+ __block_literal_global.767
+ __block_literal_global.769
+ __block_literal_global.865
+ __forcedGlitchTimeRatioContributedVersion
+ __os_log_impl
+ _gDoOsVariantCheck
+ _objc_msgSend$_durationRelativeToLifetimeAndPreviousUpdate
+ _objc_msgSend$_glitchIntervalBeginTime:roundingUp:previousMCT:hasLongUpdateSequence:
+ _objc_msgSend$_glitchIntervalWithRoundingUp:previousMCT:hasLongUpdateSequence:
+ _objc_msgSend$_inProcessGlitchIntervalBeginTime:targetMCT:previousMCT:hasLongUpdateSequence:
+ _objc_msgSend$_inProcessGlitchIntervalWithTargetMCT:previousMCT:hasLongUpdateSequence:
+ _objc_msgSend$_splitAnimationWithBeginEvent:atEvent:intervalBuilderSource:
+ _objc_msgSend$_splitAnimationsIfNeededWithEvent:intervalBuilderSource:
+ _objc_msgSend$effectiveGlitchTimeRatioContributedVersion
+ _objc_msgSend$forcedGlitchTimeRatioContributedVersion
+ _objc_msgSend$isMaintaningFrameCadanceWithPreviousFrameLifetime
+ _objc_msgSend$isProcessingSplitAnimations
+ _objc_msgSend$keyEnumerator
+ _objc_msgSend$maximumAnimationIntervalProcessingDuration
+ _objc_msgSend$normalizeOverrunIntervals:
+ _objc_msgSend$processBeginEvent:intervalBuilderSource:
+ _objc_msgSend$processEmittedEvent:intervalBuilderSource:
+ _objc_msgSend$processSynthesizedIntervalSplitEvent:
+ _objc_msgSend$setIsMaintaningFrameCadanceWithPreviousFrameLifetime:
+ _objc_msgSend$setIsProcessingSplitAnimations:
+ _timeRatioForTimeIntervalArray:applyPerceptionAdjustments:.concurrentAdjustement
+ _timeRatioForTimeIntervalArray:applyPerceptionAdjustments:.onceToken
+ effectiveGlitchTimeRatioContributedVersion.onceToken
+ effectiveGlitchTimeRatioContributedVersion.userDefaultsVersion
- -[SignpostFrameLifetimeInterval _glitchIntervalWithRoundingUp:previousMCT:]
- -[SignpostFrameLifetimeInterval _inProcessGlitchIntervalWithRoundingUp:targetMCT:previousMCT:]
- -[SignpostFrameLifetimeInterval _inProcessGlitchIntervalWithRoundingUp:targetMCT:previousMCT:].cold.1
- GCC_except_table63
- GCC_except_table71
- GCC_except_table76
- SignpostReporterAllowlistedStringSet.allowlistSet.14
- SignpostReporterAllowlistedStringSet.allowlistSet.19
- SignpostReporterAllowlistedStringSet.allowlistSet.24
- SignpostReporterAllowlistedStringSet.allowlistSet.29
- SignpostReporterAllowlistedStringSet.allowlistSet.9
- SignpostReporterAllowlistedStringSet.onceToken.10
- SignpostReporterAllowlistedStringSet.onceToken.15
- SignpostReporterAllowlistedStringSet.onceToken.20
- SignpostReporterAllowlistedStringSet.onceToken.25
- SignpostReporterAllowlistedStringSet.onceToken.30
- __45-[SignpostIntervalBuilder processBeginEvent:]_block_invoke.cold.1
- __46-[SignpostAnimationInterval overrunIntervals:]_block_invoke.723
- __SignpostReporterAllowlistedStringSet_block_invoke.11
- __SignpostReporterAllowlistedStringSet_block_invoke.11.cold.1
- __SignpostReporterAllowlistedStringSet_block_invoke.11.cold.10
- __SignpostReporterAllowlistedStringSet_block_invoke.11.cold.2
- __SignpostReporterAllowlistedStringSet_block_invoke.11.cold.3
- __SignpostReporterAllowlistedStringSet_block_invoke.11.cold.4
- __SignpostReporterAllowlistedStringSet_block_invoke.11.cold.5
- __SignpostReporterAllowlistedStringSet_block_invoke.11.cold.6
- __SignpostReporterAllowlistedStringSet_block_invoke.11.cold.7
- __SignpostReporterAllowlistedStringSet_block_invoke.11.cold.8
- __SignpostReporterAllowlistedStringSet_block_invoke.11.cold.9
- __SignpostReporterAllowlistedStringSet_block_invoke.16
- __SignpostReporterAllowlistedStringSet_block_invoke.16.cold.1
- __SignpostReporterAllowlistedStringSet_block_invoke.21
- __SignpostReporterAllowlistedStringSet_block_invoke.21.cold.1
- __SignpostReporterAllowlistedStringSet_block_invoke.26
- __SignpostReporterAllowlistedStringSet_block_invoke.26.cold.1
- __SignpostReporterAllowlistedStringSet_block_invoke.31
- __SignpostReporterAllowlistedStringSet_block_invoke.31.cold.1
- __SignpostReporterShouldUseAllowlist_block_invoke.cold.1
- __SignpostReporterShouldUseAllowlist_block_invoke.cold.2
- ___45-[SignpostIntervalBuilder processBeginEvent:]_block_invoke
- ___block_descriptor_40_e8_32r_e5_v8?0l
- ___block_descriptor_40_e8_32s_e39_Q16?0"<SignpostSupportTimeInterval>"8l
- __block_literal_global.1018
- __block_literal_global.13
- __block_literal_global.18
- __block_literal_global.23
- __block_literal_global.256
- __block_literal_global.28
- __block_literal_global.2801
- __block_literal_global.2887
- __block_literal_global.2898
- __block_literal_global.2999
- __block_literal_global.3088
- __block_literal_global.3174
- __block_literal_global.33
- __block_literal_global.3821
- __block_literal_global.3844
- __block_literal_global.3861
- __block_literal_global.3896
- __block_literal_global.39
- __block_literal_global.3913
- __block_literal_global.3933
- __block_literal_global.3977
- __block_literal_global.42
- __block_literal_global.468
- __block_literal_global.716
- __block_literal_global.720
- __block_literal_global.727
- __block_literal_global.730
- __block_literal_global.732
- __block_literal_global.734
- __block_literal_global.738
- __block_literal_global.740
- __block_literal_global.836
- _objc_msgSend$_glitchIntervalWithRoundingUp:previousMCT:
- _objc_msgSend$_inProcessGlitchIntervalWithRoundingUp:targetMCT:previousMCT:
- _objc_msgSend$processBeginEvent:
- _objc_msgSend$processEmittedEvent:

```

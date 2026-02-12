## AudioServerDriver

> `/System/Library/PrivateFrameworks/AudioServerDriver.framework/Versions/A/AudioServerDriver`

```diff

-1110.2.0.0.0
-  __TEXT.__text: 0x655d0
-  __TEXT.__auth_stubs: 0xd90
-  __TEXT.__objc_methlist: 0x376c
-  __TEXT.__gcc_except_tab: 0x331c
-  __TEXT.__const: 0x7c4
-  __TEXT.__cstring: 0x3b26
-  __TEXT.__oslogstring: 0x26d5
-  __TEXT.__dof_ASDInterf: 0xe5f
-  __TEXT.__unwind_info: 0x1ff0
+1130.8.0.0.0
+  __TEXT.__text: 0x66810
+  __TEXT.__auth_stubs: 0xda0
+  __TEXT.__objc_methlist: 0x39ec
+  __TEXT.__gcc_except_tab: 0x33f0
+  __TEXT.__const: 0x7dc
+  __TEXT.__cstring: 0x3b3b
+  __TEXT.__oslogstring: 0x27fd
+  __TEXT.__dof_ASDInterf: 0xf8b
+  __TEXT.__unwind_info: 0x2018
   __TEXT.__eh_frame: 0x100
   __TEXT.__objc_classname: 0x3da
-  __TEXT.__objc_methname: 0x6351
-  __TEXT.__objc_methtype: 0x1b61
-  __TEXT.__objc_stubs: 0x40c0
+  __TEXT.__objc_methname: 0x67bc
+  __TEXT.__objc_methtype: 0x1b71
+  __TEXT.__objc_stubs: 0x4380
   __DATA_CONST.__got: 0x270
   __DATA_CONST.__const: 0x1a0
   __DATA_CONST.__objc_classlist: 0x168
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1708
+  __DATA_CONST.__objc_selrefs: 0x17e0
   __DATA_CONST.__objc_superrefs: 0x140
   __DATA_CONST.__objc_arraydata: 0x10
-  __AUTH_CONST.__auth_got: 0x6e0
+  __AUTH_CONST.__auth_got: 0x6e8
   __AUTH_CONST.__const: 0x1050
   __AUTH_CONST.__cfstring: 0x2320
-  __AUTH_CONST.__objc_const: 0x6298
+  __AUTH_CONST.__objc_const: 0x63f8
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0x50
-  __DATA.__objc_ivar: 0x4d8
+  __DATA.__objc_ivar: 0x4ec
   __DATA.__data: 0x3c8
   __DATA.__bss: 0xf8
   __DATA.__common: 0x8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: FCC3F2DB-5017-3F8C-92A5-6E9F9B251641
-  Functions: 2211
-  Symbols:   4319
+  UUID: 06CB2CB5-2F0C-3368-A569-2DF1BC64AA0E
+  Functions: 2271
+  Symbols:   4414
   CStrings:  0
 
Symbols:
+ -[ASDAudioDevice externalVoiceActivityDetectEnable]
+ -[ASDAudioDevice externalVoiceActivityDetectionState]
+ -[ASDAudioDevice getIsolatedZeroTimeStampBlockUnretainedPtr]
+ -[ASDAudioDevice getIsolatedZeroTimeStampBlock]
+ -[ASDAudioDevice isolatedInputLatency]
+ -[ASDAudioDevice isolatedInputSafetyOffset]
+ -[ASDAudioDevice isolatedOutputLatency]
+ -[ASDAudioDevice isolatedOutputSafetyOffset]
+ -[ASDAudioDevice isolatedSamplingRate]
+ -[ASDAudioDevice isolatedTimestampPeriod]
+ -[ASDAudioDevice setExternalVoiceActivityDetectEnable:]
+ -[ASDAudioDevice setExternalVoiceActivityDetectionState:]
+ -[ASDAudioDevice setGetIsolatedZeroTimeStampBlock:]
+ -[ASDAudioDevice setGetIsolatedZeroTimestampBlock:]
+ -[ASDAudioDevice setGetIsolatedZeroTimestampBlock:].cold.1
+ -[ASDAudioDevice setIsolatedInputLatency:]
+ -[ASDAudioDevice setIsolatedInputSafetyOffset:]
+ -[ASDAudioDevice setIsolatedOutputLatency:]
+ -[ASDAudioDevice setIsolatedOutputSafetyOffset:]
+ -[ASDAudioDevice setIsolatedSamplingRate:]
+ -[ASDAudioDevice setIsolatedTimestampPeriod:]
+ -[ASDAudioDevice setSupportsExternalVoiceActivityDetect:]
+ -[ASDAudioDevice supportsExternalVoiceActivityDetect]
+ -[ASDDSPAudioDevice getIsolatedZeroTimeStampBlock]
+ -[ASDDSPAudioDevice isolatedInputLatency]
+ -[ASDDSPAudioDevice isolatedInputSafetyOffset]
+ -[ASDDSPAudioDevice isolatedOutputLatency]
+ -[ASDDSPAudioDevice isolatedOutputSafetyOffset]
+ -[ASDDSPAudioDevice isolatedSamplingRate]
+ -[ASDDSPAudioDevice isolatedTimestampPeriod]
+ -[ASDDSPAudioDevice setIsolatedInputLatency:]
+ -[ASDDSPAudioDevice setIsolatedInputSafetyOffset:]
+ -[ASDDSPAudioDevice setIsolatedOutputLatency:]
+ -[ASDDSPAudioDevice setIsolatedOutputSafetyOffset:]
+ -[ASDDSPAudioDevice setIsolatedSamplingRate:]
+ -[ASDDSPAudioDevice setIsolatedTimestampPeriod:]
+ -[ASDDSPStream isolatedLatency]
+ -[ASDDSPStream prewarmInputDSPGraph:]
+ -[ASDDSPStream setIsolatedLatency:]
+ -[ASDObject isIsolatedQualifierWithSize:andData:]
+ -[ASDSRCAudioDevice getIsolatedZeroTimeStampBlock]
+ -[ASDSRCAudioDevice isolatedInputLatency]
+ -[ASDSRCAudioDevice isolatedInputSafetyOffset]
+ -[ASDSRCAudioDevice isolatedOutputLatency]
+ -[ASDSRCAudioDevice isolatedOutputSafetyOffset]
+ -[ASDSRCAudioDevice isolatedSamplingRate]
+ -[ASDSRCAudioDevice isolatedTimestampPeriod]
+ -[ASDSRCAudioDevice setIsolatedInputLatency:]
+ -[ASDSRCAudioDevice setIsolatedInputSafetyOffset:]
+ -[ASDSRCAudioDevice setIsolatedOutputLatency:]
+ -[ASDSRCAudioDevice setIsolatedOutputSafetyOffset:]
+ -[ASDSRCAudioDevice setIsolatedSamplingRate:]
+ -[ASDSRCAudioDevice setIsolatedTimestampPeriod:]
+ -[ASDStream isolatedLatency]
+ -[ASDStream setIsolatedLatency:]
+ GCC_except_table112
+ GCC_except_table125
+ GCC_except_table138
+ GCC_except_table142
+ GCC_except_table149
+ GCC_except_table154
+ GCC_except_table156
+ GCC_except_table167
+ GCC_except_table180
+ GCC_except_table182
+ GCC_except_table184
+ GCC_except_table33
+ GCC_except_table60
+ GCC_except_table76
+ GCC_except_table86
+ GCC_except_table88
+ GCC_except_table98
+ OBJC_IVAR_$_ASDAudioDevice._externalVoiceActivityDetectEnable
+ OBJC_IVAR_$_ASDAudioDevice._externalVoiceActivityDetectionState
+ OBJC_IVAR_$_ASDAudioDevice._getIsolatedZeroTimeStampBlock
+ OBJC_IVAR_$_ASDAudioDevice._getIsolatedZeroTimeStampBlockUnretained
+ OBJC_IVAR_$_ASDAudioDevice._supportsExternalVoiceActivityDetect
+ _ZN18ASDDSPStreamHelper20prewarmInputDSPGraphEj.cold.1
+ _ZN18ASDDSPStreamHelper20prewarmInputDSPGraphEj.cold.2
+ _ZN18ASDDSPStreamHelper20prewarmInputDSPGraphEj.cold.3
+ _ZN18ASDDSPStreamHelper20prewarmInputDSPGraphEj.cold.4
+ _ZN18ASDDSPStreamHelper20prewarmInputDSPGraphEj.cold.5
+ _ZN18ASDDSPStreamHelper20prewarmInputDSPGraphEj.cold.6
+ _ZN18ASDDSPStreamHelper20prewarmInputDSPGraphEj.cold.7
+ __Z28ASD_GetIsolatedZeroTimeStampPP40AudioServerPlugInIsolatedDriverInterfacejjPdPyS3_
+ __ZN18ASDDSPStreamHelper20prewarmInputDSPGraphEj
+ _mach_absolute_time
+ _objc_msgSend$externalVoiceActivityDetectEnable
+ _objc_msgSend$externalVoiceActivityDetectionState
+ _objc_msgSend$firstObject
+ _objc_msgSend$getIsolatedZeroTimeStampBlock
+ _objc_msgSend$getIsolatedZeroTimeStampBlockUnretainedPtr
+ _objc_msgSend$isIsolatedQualifierWithSize:andData:
+ _objc_msgSend$isolatedInputLatency
+ _objc_msgSend$isolatedInputSafetyOffset
+ _objc_msgSend$isolatedLatency
+ _objc_msgSend$isolatedOutputLatency
+ _objc_msgSend$isolatedOutputSafetyOffset
+ _objc_msgSend$isolatedSamplingRate
+ _objc_msgSend$isolatedTimestampPeriod
+ _objc_msgSend$setExternalVoiceActivityDetectEnable:
+ _objc_msgSend$setIsolatedInputLatency:
+ _objc_msgSend$setIsolatedInputSafetyOffset:
+ _objc_msgSend$setIsolatedLatency:
+ _objc_msgSend$setIsolatedOutputLatency:
+ _objc_msgSend$setIsolatedOutputSafetyOffset:
+ _objc_msgSend$setIsolatedSamplingRate:
+ _objc_msgSend$setIsolatedTimestampPeriod:
+ _objc_msgSend$supportsExternalVoiceActivityDetect
- GCC_except_table109
- GCC_except_table122
- GCC_except_table135
- GCC_except_table136
- GCC_except_table145
- GCC_except_table146
- GCC_except_table153
- GCC_except_table164
- GCC_except_table177
- GCC_except_table179
- GCC_except_table181
- GCC_except_table55
- GCC_except_table75
- GCC_except_table84
- GCC_except_table87

```

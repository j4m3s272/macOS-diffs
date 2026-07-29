## MacinTalk

> `/System/Library/Templates/Data/System/Library/Speech/Synthesizers/MacinTalk.SpeechSynthesizer/Contents/MacOS/MacinTalk`

```diff

-42.0.0.0.0
-  __TEXT.__text: 0x6b788
-  __TEXT.__auth_stubs: 0x12d0
+42.3.0.0.0
+  __TEXT.__text: 0x65a58
+  __TEXT.__auth_stubs: 0x1040
   __TEXT.__init_offsets: 0xc
-  __TEXT.__gcc_except_tab: 0x2224
-  __TEXT.__const: 0xff20
-  __TEXT.__cstring: 0x4ef5
-  __TEXT.__oslogstring: 0xf0
-  __TEXT.__dof_MacinTalk: 0x9e7
-  __TEXT.__unwind_info: 0x1cd8
-  __DATA_CONST.__auth_got: 0x970
-  __DATA_CONST.__got: 0x2d0
+  __TEXT.__gcc_except_tab: 0x20f4
+  __TEXT.__const: 0xfa90
+  __TEXT.__cstring: 0x4ade
+  __TEXT.__oslogstring: 0x4f
+  __TEXT.__dof_MacinTalk: 0x40a
+  __TEXT.__unwind_info: 0x1b38
+  __DATA_CONST.__auth_got: 0x828
+  __DATA_CONST.__got: 0x2b8
   __DATA_CONST.__auth_ptr: 0x8
-  __DATA_CONST.__const: 0x4bf0
-  __DATA_CONST.__cfstring: 0x2820
+  __DATA_CONST.__const: 0x4260
+  __DATA_CONST.__cfstring: 0x27e0
   __DATA.__data: 0x22a0
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0x1c8
+  __DATA.__bss: 0x1a0
   __DATA.__common: 0xa0
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate
   - /System/Library/Frameworks/ApplicationServices.framework/Versions/A/ApplicationServices

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libicucore.A.dylib
-  UUID: 5246B164-732B-3870-97DE-A899F97AD9D8
-  Functions: 1884
-  Symbols:   2332
+  UUID: 5AEF7B2B-F136-3D41-A5BC-08F5D2BEA363
+  Functions: 1738
+  Symbols:   2186
   CStrings:  0
 
Symbols:
+ __ZN15MTFEFrameFiller13sEnvelopeListE
+ __ZN15MTFEFrameFiller8sVoiceAVE
+ __ZNK15MTMBSelectUnits4NameEv
+ __ZThn8_NK15MTMBSelectUnits4NameEv
+ _catlas_sset$NEWLAPACK
+ _cblas_isamax$NEWLAPACK
+ _cblas_saxpy$NEWLAPACK
+ _cblas_scopy$NEWLAPACK
+ _cblas_sdot$NEWLAPACK
+ _cblas_sgemm$NEWLAPACK
+ _cblas_sgemv$NEWLAPACK
+ _cblas_sscal$NEWLAPACK
+ _sgesvd$NEWLAPACK
+ _ssyevr$NEWLAPACK
- _AUGraphAddNode
- _AUGraphConnectNodeInput
- _AUGraphInitialize
- _AUGraphIsInitialized
- _AUGraphNodeInfo
- _AUGraphOpen
- _AUGraphStart
- _AUGraphStop
- _AUGraphUninitialize
- _AudioFileOptimize
- _AudioFileSetProperty
- _AudioUnitAddPropertyListener
- _AudioUnitGetProperty
- _AudioUnitGetPropertyInfo
- _AudioUnitRemovePropertyListenerWithUserData
- _AudioUnitReset
- _AudioUnitSetProperty
- _CAShow
- _CFURLCreateFromFileSystemRepresentation
- _DisposeAUGraph
- _ExtAudioFileCreateWithURL
- _ExtAudioFileDispose
- _ExtAudioFileGetProperty
- _ExtAudioFileSetProperty
- _ExtAudioFileWrite
- _MTBEAudioUnitCompletion
- _MTBEAudioUnitDeferredStopAudioGraph
- _MTBEAudioUnitPropagate
- _NewAUGraph
- __ZN11SentenceLogC1Ev
- __ZN11SentenceLogC2Ev
- __ZN14MTFELogVisitor13VisitSentenceEP12MTFESentence
- __ZN14MTFELogVisitorC1Ev
- __ZN14MTFELogVisitorC2Ev
- __ZN14MTFELogVisitorD0Ev
- __ZN14MTFELogVisitorD1Ev
- __ZN14MTFELogVisitorD2Ev
- __ZN15MTBESoundOutput11PushSamplesEv
- __ZN15MTBESoundOutput13CreateChannelEbj
- __ZN15MTBESoundOutput13GetSourceUnitEv
- __ZN15MTBESoundOutput13InitializedOKEv
- __ZN15MTBESoundOutput13ReportLatencyEv
- __ZN15MTBESoundOutput13SetChannelMapEPK9__CFArray
- __ZN15MTBESoundOutput13SetChannelMapEPil
- __ZN15MTBESoundOutput14GetSourceGraphEv
- __ZN15MTBESoundOutput14SampleCapacityEv
- __ZN15MTBESoundOutput15CheckAudioAliveEv
- __ZN15MTBESoundOutput16CreateFileStreamEP18OpaqueExtAudioFile
- __ZN15MTBESoundOutput17OfflineProcessingEv
- __ZN15MTBESoundOutput19SetBoundaryCallbackEP23MTBESoundOutputCallback
- __ZN15MTBESoundOutput20SetOfflineProcessingEb
- __ZN15MTBESoundOutput6WakeupEP23MTBESoundOutputCallback
- __ZN15MTBESoundOutput7SilenceEbb
- __ZN15MTBESoundOutput9DisengageEv
- __ZN15MTBESoundOutputD0Ev
- __ZN15MTBESoundOutputD1Ev
- __ZN15MTBESoundOutputD2Ev
- __ZN16SpeechElementLogC2Ev
- __ZN19MTBEPhraseProcessor15GenerateSamplesEP15MTBESoundOutputPi
- __ZN20SpeechChannelManager18CreateSoundChannelEb
- __ZN20SpeechChannelManager19DisposeSoundChannelEb
- __ZN21MTBEIgnoreSoundOutput12QueueSamplesEPKfmm
- __ZN22MTBELoggingSoundOutputD0Ev
- __ZN22MTBELoggingSoundOutputD1Ev
- __ZN22MTBELoggingSoundOutputD2Ev
- __ZN23MTBESoundOutputCallback14StopAtBoundaryEm
- __ZN23MTBESoundOutputCallback7LatencyEv
- __ZN24MTBEAudioFileSoundOutput11PushSamplesEv
- __ZN24MTBEAudioFileSoundOutput12MarkPositionEPKc
- __ZN24MTBEAudioFileSoundOutput12QueueSamplesEPKfmm
- __ZN24MTBEAudioFileSoundOutput13InitializedOKEv
- __ZN24MTBEAudioFileSoundOutput13SetChannelMapEPil
- __ZN24MTBEAudioFileSoundOutput9DisengageEv
- __ZN24MTBEAudioFileSoundOutputC1EP18OpaqueExtAudioFile
- __ZN24MTBEAudioFileSoundOutputC2EP18OpaqueExtAudioFile
- __ZN24MTBEAudioFileSoundOutputD0Ev
- __ZN24MTBEAudioFileSoundOutputD1Ev
- __ZN24MTBEAudioFileSoundOutputD2Ev
- __ZN24MTBEAudioUnitSoundOutput11PushSamplesEv
- __ZN24MTBEAudioUnitSoundOutput12QueueSamplesEPKfmm
- __ZN24MTBEAudioUnitSoundOutput13InitializedOKEv
- __ZN24MTBEAudioUnitSoundOutput13ReportLatencyEv
- __ZN24MTBEAudioUnitSoundOutput13SetChannelMapEPil
- __ZN24MTBEAudioUnitSoundOutput14BufferCompleteEP15MTBEAudioBuffer
- __ZN24MTBEAudioUnitSoundOutput14SampleCapacityEv
- __ZN24MTBEAudioUnitSoundOutput14StopAudioGraphEb
- __ZN24MTBEAudioUnitSoundOutput15CheckAudioAliveEv
- __ZN24MTBEAudioUnitSoundOutput15StartAudioGraphEv
- __ZN24MTBEAudioUnitSoundOutput16LockAudioBuffersEv
- __ZN24MTBEAudioUnitSoundOutput17PropagatePropertyEjjj
- __ZN24MTBEAudioUnitSoundOutput17StopAudioGraphNowEv
- __ZN24MTBEAudioUnitSoundOutput18UnlockAudioBuffersEv
- __ZN24MTBEAudioUnitSoundOutput19SetBoundaryCallbackEP23MTBESoundOutputCallback
- __ZN24MTBEAudioUnitSoundOutput22DeferredStopAudioGraphEv
- __ZN24MTBEAudioUnitSoundOutput6WakeupEP23MTBESoundOutputCallback
- __ZN24MTBEAudioUnitSoundOutput6sQueueE
- __ZN24MTBEAudioUnitSoundOutput7SilenceEbb
- __ZN24MTBEAudioUnitSoundOutputC1Ebj
- __ZN24MTBEAudioUnitSoundOutputC2Ebj
- __ZN24MTBEAudioUnitSoundOutputD0Ev
- __ZN24MTBEAudioUnitSoundOutputD1Ev
- __ZN24MTBEAudioUnitSoundOutputD2Ev
- __ZNK11SentenceLog17NonRecursiveCloneEv
- __ZTI11SentenceLog
- __ZTI14MTFELogVisitor
- __ZTI15MTBESoundOutput
- __ZTI21MTBEIgnoreSoundOutput
- __ZTI22MTBELoggingSoundOutput
- __ZTI23MTBESoundOutputCallback
- __ZTI24MTBEAudioFileSoundOutput
- __ZTI24MTBEAudioUnitSoundOutput
- __ZTS11SentenceLog
- __ZTS14MTFELogVisitor
- __ZTS15MTBESoundOutput
- __ZTS21MTBEIgnoreSoundOutput
- __ZTS22MTBELoggingSoundOutput
- __ZTS23MTBESoundOutputCallback
- __ZTS24MTBEAudioFileSoundOutput
- __ZTS24MTBEAudioUnitSoundOutput
- __ZTV11SentenceLog
- __ZTV14MTFELogVisitor
- __ZTV15MTBESoundOutput
- __ZTV21MTBEIgnoreSoundOutput
- __ZTV22MTBELoggingSoundOutput
- __ZTV23MTBESoundOutputCallback
- __ZTV24MTBEAudioFileSoundOutput
- __ZTV24MTBEAudioUnitSoundOutput
- __ZThn8_N14MT3BEngineTask12SoundIsAwakeEv
- __ZThn8_N14MT3BEngineTask14StopAtBoundaryEm
- __ZThn8_N14MT3BEngineTask7LatencyEv
- __ZThn8_N14MT3BEngineTaskD0Ev
- __ZThn8_N14MT3BEngineTaskD1Ev
- __os_log_impl
- _catlas_sset
- _cblas_isamax
- _cblas_saxpy
- _cblas_scopy
- _cblas_sdot
- _cblas_sgemm
- _cblas_sgemv
- _dispatch_after
- _dispatch_get_global_queue
- _dispatch_retain
- _dispatch_semaphore_create
- _dispatch_semaphore_signal
- _dispatch_semaphore_wait
- _dispatch_source_cancel
- _dispatch_sync
- _dispatch_time
- _kSpeechAudioGraphProperty
- _kSpeechAudioUnitProperty
- _kSpeechOfflineModeProperty
- _localtime_r
- _pthread_cond_timedwait
- _sgesvd_
- _snprintf
- _ssyevr_
- _stat
- _strftime
- _time

```

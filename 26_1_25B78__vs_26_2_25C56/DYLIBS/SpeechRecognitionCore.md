## SpeechRecognitionCore

> `/System/Library/PrivateFrameworks/SpeechRecognitionCore.framework/Versions/A/SpeechRecognitionCore`

```diff

-6.3.68.4.0
-  __TEXT.__text: 0x1238c
-  __TEXT.__auth_stubs: 0xe00
-  __TEXT.__objc_methlist: 0x6b4
-  __TEXT.__cstring: 0x1528
-  __TEXT.__gcc_except_tab: 0x10b0
+6.3.68.6.0
+  __TEXT.__text: 0x12c90
+  __TEXT.__auth_stubs: 0xe10
+  __TEXT.__objc_methlist: 0x7ec
+  __TEXT.__cstring: 0x1568
+  __TEXT.__gcc_except_tab: 0x10c8
   __TEXT.__const: 0xf2
   __TEXT.__oslogstring: 0x470
   __TEXT.__ustring: 0xc
   __TEXT.__swift5_typeref: 0x28
   __TEXT.__swift5_fieldmd: 0x10
-  __TEXT.__unwind_info: 0x970
-  __TEXT.__objc_classname: 0x115
-  __TEXT.__objc_methname: 0xe90
-  __TEXT.__objc_methtype: 0x520
-  __TEXT.__objc_stubs: 0x7e0
-  __DATA_CONST.__got: 0x138
+  __TEXT.__unwind_info: 0x980
+  __TEXT.__objc_classname: 0x122
+  __TEXT.__objc_methname: 0x1390
+  __TEXT.__objc_methtype: 0x562
+  __TEXT.__objc_stubs: 0xa00
+  __DATA_CONST.__got: 0x148
   __DATA_CONST.__const: 0x208
-  __DATA_CONST.__objc_classlist: 0x30
+  __DATA_CONST.__objc_classlist: 0x38
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x410
+  __DATA_CONST.__objc_selrefs: 0x4f8
   __DATA_CONST.__objc_protorefs: 0x20
-  __DATA_CONST.__objc_superrefs: 0x30
-  __AUTH_CONST.__auth_got: 0x710
+  __DATA_CONST.__objc_superrefs: 0x38
+  __AUTH_CONST.__auth_got: 0x718
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x7c0
-  __AUTH_CONST.__cfstring: 0xc20
-  __AUTH_CONST.__objc_const: 0xcc0
-  __AUTH.__objc_data: 0x1e0
+  __AUTH_CONST.__cfstring: 0xcc0
+  __AUTH_CONST.__objc_const: 0xf40
+  __AUTH.__objc_data: 0x230
   __AUTH.__data: 0x180
-  __DATA.__objc_ivar: 0x80
+  __DATA.__objc_ivar: 0xa4
   __DATA.__data: 0x498
   __DATA.__bss: 0xe8
   __DATA.__common: 0x28

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
-  UUID: FDF3F714-383B-3C08-817B-295B991B1A9B
-  Functions: 469
-  Symbols:   1235
+  UUID: 9088202B-2A01-396C-A009-87322A8E039D
+  Functions: 493
+  Symbols:   1297
   CStrings:  0
 
Symbols:
+ +[SRDMachTime supportsSecureCoding]
+ -[SRDMachTime encodeWithCoder:]
+ -[SRDMachTime initWithCoder:]
+ -[SRDMachTime initWithMachTime:]
+ -[SRDMachTime mach_time]
+ -[SRDMachTime setMach_time:]
+ -[SRDTranscriptionResult combineTokens:isLocaleWithNoSpaceSeparator:]
+ -[SRDTranscriptionResult locale]
+ -[SRDTranscriptionResult setLocale:]
+ -[SRDTranscriptionResult setTimeAsrResultReceived:]
+ -[SRDTranscriptionResult setTimeCommandExecutionEnded:]
+ -[SRDTranscriptionResult setTimeCommandExecutionStarted:]
+ -[SRDTranscriptionResult setTimeMatchedUtteranceSilenceStart:]
+ -[SRDTranscriptionResult setTimeSRDResponseSent:]
+ -[SRDTranscriptionResult setTimeUtteranceEnd:]
+ -[SRDTranscriptionResult setTimeUtteranceStart:]
+ -[SRDTranscriptionResult timeAsrResultReceived]
+ -[SRDTranscriptionResult timeCommandExecutionEnded]
+ -[SRDTranscriptionResult timeCommandExecutionStarted]
+ -[SRDTranscriptionResult timeMatchedUtteranceSilenceStart]
+ -[SRDTranscriptionResult timeSRDResponseSent]
+ -[SRDTranscriptionResult timeUtteranceEnd]
+ -[SRDTranscriptionResult timeUtteranceStart]
+ -[SRDTranscriptionResult updateMatchedUtteranceSilenceStart:isLocaleWithNoSpaceSeparator:]
+ OBJC_IVAR_$_SRDMachTime._mach_time
+ OBJC_IVAR_$_SRDTranscriptionResult._locale
+ OBJC_IVAR_$_SRDTranscriptionResult._timeAsrResultReceived
+ OBJC_IVAR_$_SRDTranscriptionResult._timeCommandExecutionEnded
+ OBJC_IVAR_$_SRDTranscriptionResult._timeCommandExecutionStarted
+ OBJC_IVAR_$_SRDTranscriptionResult._timeMatchedUtteranceSilenceStart
+ OBJC_IVAR_$_SRDTranscriptionResult._timeSRDResponseSent
+ OBJC_IVAR_$_SRDTranscriptionResult._timeUtteranceEnd
+ OBJC_IVAR_$_SRDTranscriptionResult._timeUtteranceStart
+ _OBJC_CLASS_$_NSMutableString
+ _OBJC_CLASS_$_SRDMachTime
+ _OBJC_METACLASS_$_SRDMachTime
+ __OBJC_$_CLASS_METHODS_SRDMachTime
+ __OBJC_$_CLASS_PROP_LIST_SRDMachTime
+ __OBJC_$_INSTANCE_METHODS_SRDMachTime
+ __OBJC_$_INSTANCE_VARIABLES_SRDMachTime
+ __OBJC_$_PROP_LIST_SRDMachTime
+ __OBJC_CLASS_PROTOCOLS_$_SRDMachTime
+ __OBJC_CLASS_RO_$_SRDMachTime
+ __OBJC_METACLASS_RO_$_SRDMachTime
+ _objc_enumerationMutation
+ _objc_msgSend$appendString:
+ _objc_msgSend$caseInsensitiveCompare:
+ _objc_msgSend$combineTokens:isLocaleWithNoSpaceSeparator:
+ _objc_msgSend$count
+ _objc_msgSend$countByEnumeratingWithState:objects:count:
+ _objc_msgSend$decodeInt64ForKey:
+ _objc_msgSend$encodeInt64:forKey:
+ _objc_msgSend$lastObject
+ _objc_msgSend$mach_time
+ _objc_msgSend$nBestResults
+ _objc_msgSend$objectAtIndexedSubscript:
+ _objc_msgSend$setMach_time:
+ _objc_msgSend$setTimeMatchedUtteranceSilenceStart:
+ _objc_msgSend$silenceStart
+ _objc_msgSend$timeMatchedUtteranceSilenceStart
+ _objc_msgSend$tokenName
+ _objc_msgSend$updateMatchedUtteranceSilenceStart:isLocaleWithNoSpaceSeparator:

```

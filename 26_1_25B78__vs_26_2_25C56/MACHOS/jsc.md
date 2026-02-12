## jsc

> `/System/iOSSupport/System/Library/Frameworks/JavaScriptCore.framework/Versions/A/Helpers/jsc`

```diff

-622.2.11.11.9
-  __TEXT.__text: 0x36f80
-  __TEXT.__auth_stubs: 0x1760
-  __TEXT.__const: 0x218
-  __TEXT.__cstring: 0x611d
-  __DATA_CONST.__auth_got: 0xbb0
+623.1.14.11.9
+  __TEXT.__text: 0x37550
+  __TEXT.__auth_stubs: 0x17a0
+  __TEXT.__const: 0x1f8
+  __TEXT.__cstring: 0x6579
+  __DATA_CONST.__auth_got: 0xbd0
   __DATA_CONST.__got: 0xa0
-  __DATA_CONST.__const: 0x1768
+  __DATA_CONST.__const: 0x1740
   __DATA_CONST.__jsc_ops: 0x0
   __DATA.__data: 0x8
-  __DATA.__bss: 0xb0
+  __DATA.__bss: 0xb8
   - /System/iOSSupport/System/Library/Frameworks/JavaScriptCore.framework/Versions/A/JavaScriptCore
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libedit.3.dylib
-  UUID: 19A8DD56-EF61-375A-9A9F-88BA1DC5C5AF
-  Functions: 303
-  Symbols:   428
+  UUID: 96C332FC-D3DE-399E-BAB4-AC7561565807
+  Functions: 311
+  Symbols:   434
   CStrings:  0
 
Symbols:
+ __ZN3JSC11ArrayBufferD1Ev
+ __ZN3JSC14JSGlobalObject23promiseRejectionTrackerEPS0_PNS_9JSPromiseENS_27JSPromiseRejectionOperationE
+ __ZN3JSC14JSGlobalObject25queueMicrotaskToEventLoopERS0_ONS_10QueuedTaskE
+ __ZN3JSC4Wasm11DebugServer4stopEv
+ __ZN3JSC4Wasm11DebugServer5startEPNS_2VME
+ __ZN3JSC4Wasm11DebugServer9singletonEv
+ __ZN3JSC7Options34initializeWithOptionsCustomizationERKN3WTF12ScopedLambdaIFvvEEE
+ __ZN3JSC7VMTraps25requestThreadStopIfNeededEj
+ __ZN3JSC9JSPromise6rejectERNS_2VMEPNS_14JSGlobalObjectENS_7JSValueE
+ __ZN3JSC9VMManager18findMatchingVMImplERKN3WTF12ScopedLambdaIFbRNS_2VMEEEE
+ __ZN3JSC9VMManager9singletonEv
+ __ZN3WTF12base64DecodeENS_10StringViewENS_9OptionSetINS_18Base64DecodeOptionELNS_14ConcurrencyTagE0EEE
+ __ZN3WTF14FileSystemImpl8openFileERKNS_6StringENS0_12FileOpenModeENS0_20FileAccessPermissionENS_9OptionSetINS0_12FileLockModeELNS_14ConcurrencyTagE0EEEb
+ __ZN3WTF20base64DecodeToStringENS_10StringViewENS_9OptionSetINS_18Base64DecodeOptionELNS_14ConcurrencyTagE0EEE
+ __ZN3WTF40base64EncodeToStringReturnNullIfOverflowENSt3__14spanIKSt4byteLm18446744073709551615EEENS_9OptionSetINS_18Base64EncodeOptionELNS_14ConcurrencyTagE0EEE
+ __ZN3WTF7Unicode7convertENSt3__14spanIKDuLm18446744073709551615EEENS2_IDsLm18446744073709551615EEE
+ __ZN3WTF7Unicode9checkUTF8ENSt3__14spanIKDuLm18446744073709551615EEE
+ __ZNK3WTF10StringImpl4utf8ENS_14ConversionModeE
+ __ZNK3WTF6String5splitENS_10StringViewE
+ _memset_pattern8
- __ZN3JSC11VMInspector9forEachVMEON3WTF8FunctionIFNS1_15IterationStatusERNS_2VMEEEE
- __ZN3JSC16clearArrayMemsetEPNS_12WriteBarrierINS_7UnknownEN3WTF14RawValueTraitsIS1_EEEEj
- __ZN3JSC16clearArrayMemsetEPdj
- __ZN3JSC19InlineWatchpointSet7freeFatEv
- __ZN3JSC30waitForAsynchronousDisassemblyEv
- __ZN3JSC7Options10initializeEv
- __ZN3JSC7VMTraps8fireTrapEj
- __ZN3JSC9HandleSet4growEv
- __ZN3JSC9JSPromise6rejectEPNS_14JSGlobalObjectENS_7JSValueE
- __ZN3WTF12base64DecodeENS_10StringViewENS_9OptionSetINS_18Base64DecodeOptionEEE
- __ZN3WTF14FileSystemImpl8openFileERKNS_6StringENS0_12FileOpenModeENS0_20FileAccessPermissionENS_9OptionSetINS0_12FileLockModeEEEb
- __ZN3WTF20base64DecodeToStringENS_10StringViewENS_9OptionSetINS_18Base64DecodeOptionEEE
- __ZN3WTF40base64EncodeToStringReturnNullIfOverflowENSt3__14spanIKSt4byteLm18446744073709551615EEENS_9OptionSetINS_18Base64EncodeOptionEEE
- _memset_pattern16

```

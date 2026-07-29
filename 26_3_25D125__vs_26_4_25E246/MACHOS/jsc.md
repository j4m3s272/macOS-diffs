## jsc

> `/System/iOSSupport/System/Library/Frameworks/JavaScriptCore.framework/Versions/A/Helpers/jsc`

```diff

-623.2.7.11.6
-  __TEXT.__text: 0x37548
-  __TEXT.__auth_stubs: 0x17a0
-  __TEXT.__const: 0x1f8
-  __TEXT.__cstring: 0x6579
-  __DATA_CONST.__auth_got: 0xbd0
+624.1.16.11.4
+  __TEXT.__text: 0x377b8
+  __TEXT.__auth_stubs: 0x17e0
+  __TEXT.__const: 0x250
+  __TEXT.__cstring: 0x6816
+  __DATA_CONST.__auth_got: 0xbf0
   __DATA_CONST.__got: 0xa0
-  __DATA_CONST.__const: 0x1740
+  __DATA_CONST.__const: 0x1758
   __DATA_CONST.__jsc_ops: 0x0
   __DATA.__data: 0x8
   __DATA.__bss: 0xb8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libedit.3.dylib
-  UUID: 91C37385-A302-37CE-BD44-4E4A5B56E82C
-  Functions: 311
-  Symbols:   434
+  UUID: F4F4E0F9-DCCA-3FFC-9E34-8A3D9EAAB101
+  Functions: 315
+  Symbols:   438
   CStrings:  0
 
Symbols:
+ __ZN3JSC16createRangeErrorEPNS_14JSGlobalObjectERKN3WTF6StringE
+ __ZN3JSC19HeapSnapshotBuilderC1ERNS_12HeapProfilerENS0_12SnapshotTypeE
+ __ZN3JSC19JSSymbolTableObject26getOwnSpecialPropertyNamesEPNS_8JSObjectEPNS_14JSGlobalObjectERNS_24PropertyNameArrayBuilderENS_22DontEnumPropertiesModeE
+ __ZN3JSC22JSFinalizationRegistry9deadCountERKN3WTF6LockerINS_10JSCellLockEEE
+ __ZN3JSC22JSFinalizationRegistry9liveCountERKN3WTF6LockerINS_10JSCellLockEEE
+ __ZN3JSC4Wasm11DebugServer5startEv
+ __ZN3JSC7VMTraps31updateThreadStopRequestIfNeededEv
+ __ZN3JSC8JSObject19getOwnPropertyNamesEPS0_PNS_14JSGlobalObjectERNS_24PropertyNameArrayBuilderENS_22DontEnumPropertiesModeE
+ __ZN3JSC8JSObject26getOwnSpecialPropertyNamesEPS0_PNS_14JSGlobalObjectERNS_24PropertyNameArrayBuilderENS_22DontEnumPropertiesModeE
+ __ZN3WTF11PrintStream6printfEPKcz
+ __ZN3WTF6StringC1ENSt3__14spanIKDuLm18446744073709551615EEE
+ __ZN3WTF8WordLock10unlockSlowEv
+ __ZN3WTF8WordLock8lockSlowEv
- __ZN3JSC19HeapSnapshotBuilderC1ERNS_12HeapProfilerENS0_12SnapshotTypeEN3WTF14OverflowPolicyE
- __ZN3JSC19JSSymbolTableObject26getOwnSpecialPropertyNamesEPNS_8JSObjectEPNS_14JSGlobalObjectERNS_17PropertyNameArrayENS_22DontEnumPropertiesModeE
- __ZN3JSC22JSFinalizationRegistry9deadCountERKN3WTF6LockerINS_10JSCellLockEvEE
- __ZN3JSC22JSFinalizationRegistry9liveCountERKN3WTF6LockerINS_10JSCellLockEvEE
- __ZN3JSC4Wasm11DebugServer5startEPNS_2VME
- __ZN3JSC7VMTraps25requestThreadStopIfNeededEj
- __ZN3JSC8JSObject19getOwnPropertyNamesEPS0_PNS_14JSGlobalObjectERNS_17PropertyNameArrayENS_22DontEnumPropertiesModeE
- __ZN3JSC8JSObject26getOwnSpecialPropertyNamesEPS0_PNS_14JSGlobalObjectERNS_17PropertyNameArrayENS_22DontEnumPropertiesModeE
- __ZN3WTF6String8fromUTF8ENSt3__14spanIKDuLm18446744073709551615EEE

```

## AudioSessionServer

> `/System/Library/PrivateFrameworks/AudioSessionServer.framework/Versions/A/AudioSessionServer`

```diff

-398.109.0.0.0
-  __TEXT.__text: 0x52f58
-  __TEXT.__auth_stubs: 0xe70
-  __TEXT.__objc_methlist: 0x94c
-  __TEXT.__gcc_except_tab: 0x7ccc
-  __TEXT.__cstring: 0x36f6
-  __TEXT.__const: 0xaf0
-  __TEXT.__oslogstring: 0x4db4
+398.209.0.0.0
+  __TEXT.__text: 0x53a48
+  __TEXT.__auth_stubs: 0xec0
+  __TEXT.__objc_methlist: 0x93c
+  __TEXT.__gcc_except_tab: 0x7e24
+  __TEXT.__cstring: 0x3894
+  __TEXT.__const: 0xb00
+  __TEXT.__oslogstring: 0x4e22
   __TEXT.__dlopen_cstrs: 0x6a
-  __TEXT.__unwind_info: 0x23f0
+  __TEXT.__unwind_info: 0x2418
   __TEXT.__objc_classname: 0x164
-  __TEXT.__objc_methname: 0x1c3e
-  __TEXT.__objc_methtype: 0x1b89
-  __TEXT.__objc_stubs: 0x1040
-  __DATA_CONST.__got: 0x628
+  __TEXT.__objc_methname: 0x1c3b
+  __TEXT.__objc_methtype: 0x1b7e
+  __TEXT.__objc_stubs: 0x1060
+  __DATA_CONST.__got: 0x660
   __DATA_CONST.__const: 0x198
   __DATA_CONST.__objc_classlist: 0x30
   __DATA_CONST.__objc_catlist: 0x8

   __DATA_CONST.__objc_selrefs: 0x7c0
   __DATA_CONST.__objc_superrefs: 0x28
   __DATA_CONST.__objc_arraydata: 0x40
-  __AUTH_CONST.__auth_got: 0x748
-  __AUTH_CONST.__const: 0x1190
+  __AUTH_CONST.__auth_got: 0x770
+  __AUTH_CONST.__const: 0x11b8
   __AUTH_CONST.__cfstring: 0xf00
-  __AUTH_CONST.__objc_const: 0xb60
+  __AUTH_CONST.__objc_const: 0xb58
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH_CONST.__objc_intobj: 0x210
+  __AUTH_CONST.__objc_intobj: 0x228
   __AUTH_CONST.__objc_doubleobj: 0x30
   __AUTH_CONST.__objc_floatobj: 0x40
   __AUTH.__objc_data: 0x50

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 05CEEBF9-8472-3660-9F39-2DC1F8BBE119
-  Functions: 1272
-  Symbols:   2930
+  UUID: 5DC74450-9B14-363D-853E-BECB1DA28C32
+  Functions: 1281
+  Symbols:   2960
   CStrings:  0
 
Symbols:
+ -[AVAudioSessionRemoteXPCClient activateSession:options:requestID:reply:].cold.4
+ -[AVAudioSessionRemoteXPCClient activateSession:options:requestID:reply:].cold.5
+ -[AVAudioSessionRemoteXPCClient activateSession:options:requestID:reply:].cold.6
+ -[AVAudioSessionRemoteXPCClient activateSession:options:requestID:reply:].cold.7
+ _CFPropertyListIsValid
+ _MXSessionCreateWithOptions
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ _ZN4avas6server28HandleMXNotificationCallbackEP26opaqueCMNotificationCenterPKvPK10__CFStringS4_S4_.cold.1
+ _ZN4avas6server28HandleMXNotificationCallbackEP26opaqueCMNotificationCenterPKvPK10__CFStringS4_S4_.cold.2
+ _ZN4avas6server28HandleMXNotificationCallbackEP26opaqueCMNotificationCenterPKvPK10__CFStringS4_S4_.cold.3
+ _ZN4avas6server2mx14MXObjectSecure19CreateSecureSessionERKNS0_26SessionCreationDescriptionE.cold.1
+ __ZN4avas18gSessionUtilityLogEv
+ __ZN4avas6server28HandleMXNotificationCallbackEP26opaqueCMNotificationCenterPKvPK10__CFStringS4_S4_
+ __ZN4avas6server2mx14MXObjectSecure19CreateSecureSessionERKNS0_26SessionCreationDescriptionE
+ __ZTI11CAException
+ __ZTS11CAException
+ __ZTVN10__cxxabiv121__vmi_class_type_infoE
+ __ZZN4avas6server28HandleMXNotificationCallbackEP26opaqueCMNotificationCenterPKvPK10__CFStringS4_S4_ENK3$_0clEb
+ ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.94
+ ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.94.cold.1
+ ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.94.cold.2
+ ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.94.cold.3
+ ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.94.cold.4
+ ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.94.cold.5
+ ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.94.cold.6
+ ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.94.cold.7
+ ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.94.cold.8
+ ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.94.cold.9
+ ____ZZN4avas6server28HandleMXNotificationCallbackEP26opaqueCMNotificationCenterPKvPK10__CFStringS4_S4_ENK3$_0clEb_block_invoke
+ _abort_with_reason
+ _kMXSessionCreationOption_AuditToken
+ _kMXSessionCreationOption_IsolatedAudioUseCaseID
+ _kMXSessionCreationOption_SessionType
+ _kMXSessionProperty_AllowEnhancedDialogue
+ _kMXSessionProperty_IsUsingBuiltInMicForRecording
+ _kMXSessionProperty_PrefersEnhancedDialogue
+ _objc_msgSend$waitForConclaveLaunch
+ _objc_opt_respondsToSelector
- __ZZN4avas6server20HandleMXNotificationEP26opaqueCMNotificationCenterPKvPK10__CFStringS4_S4_ENK3$_0clEb
- ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.86
- ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.86.cold.1
- ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.86.cold.2
- ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.86.cold.3
- ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.86.cold.4
- ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.86.cold.5
- ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.86.cold.6
- ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.86.cold.7
- ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.86.cold.8
- ___ZN12_GLOBAL__N_130HandleInterruptionNotificationEjP12NSDictionary_block_invoke.86.cold.9
- ____ZZN4avas6server20HandleMXNotificationEP26opaqueCMNotificationCenterPKvPK10__CFStringS4_S4_ENK3$_0clEb_block_invoke

```

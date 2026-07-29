## SiriKitInvocation

> `/System/Library/PrivateFrameworks/SiriKitInvocation.framework/Versions/A/SiriKitInvocation`

```diff

-3500.3.1.0.0
-  __TEXT.__text: 0x6748
-  __TEXT.__auth_stubs: 0x150
-  __TEXT.__objc_methlist: 0x590
+3520.3.1.0.0
+  __TEXT.__text: 0x6f38
+  __TEXT.__auth_stubs: 0x140
+  __TEXT.__objc_methlist: 0x610
   __TEXT.__const: 0x50
-  __TEXT.__cstring: 0xba9
-  __TEXT.__oslogstring: 0x520
-  __TEXT.__unwind_info: 0x160
-  __TEXT.__objc_classname: 0x1a7
-  __TEXT.__objc_methname: 0x180b
-  __TEXT.__objc_methtype: 0x1be
-  __TEXT.__objc_stubs: 0x1060
-  __DATA_CONST.__got: 0x168
-  __DATA_CONST.__const: 0x3f8
-  __DATA_CONST.__objc_classlist: 0x78
+  __TEXT.__cstring: 0xc01
+  __TEXT.__oslogstring: 0x68c
+  __TEXT.__unwind_info: 0x178
+  __TEXT.__objc_classname: 0x1ee
+  __TEXT.__objc_methname: 0x1917
+  __TEXT.__objc_methtype: 0x1cf
+  __TEXT.__objc_stubs: 0x10e0
+  __DATA_CONST.__got: 0x178
+  __DATA_CONST.__const: 0x410
+  __DATA_CONST.__objc_classlist: 0x88
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5b0
+  __DATA_CONST.__objc_selrefs: 0x5e0
   __DATA_CONST.__objc_superrefs: 0x20
-  __AUTH_CONST.__auth_got: 0xb0
+  __AUTH_CONST.__auth_got: 0xa8
   __AUTH_CONST.__const: 0x20
-  __AUTH_CONST.__cfstring: 0xbe0
-  __AUTH_CONST.__objc_const: 0xcc8
-  __AUTH.__objc_data: 0x3c0
+  __AUTH_CONST.__cfstring: 0xc20
+  __AUTH_CONST.__objc_const: 0xde8
+  __AUTH.__objc_data: 0x460
   __DATA.__objc_ivar: 0x4c
   __DATA.__data: 0xc8
   __DATA_DIRTY.__objc_data: 0xf0

   - /System/Library/PrivateFrameworks/SAObjects.framework/Versions/A/SAObjects
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: FFA0022E-74B3-3F0D-9876-F22898076FBB
-  Functions: 124
-  Symbols:   569
+  UUID: C0A3F3BD-0978-3CCB-8FB0-61828993BCEF
+  Functions: 142
+  Symbols:   613
   CStrings:  0
 
Symbols:
+ +[SKIAnnounceDirectInvocationUtilities announcePayloadFromUserData:payloadKey:]
+ +[SKIAnnounceDirectInvocationUtilities announcePayloadFromUserData:payloadKey:].cold.1
+ +[SKIAnnounceDirectInvocationUtilities updateDict:withAnnouncePayload:payloadKey:]
+ +[SKIAnnounceDirectInvocationUtilities updateDict:withAnnouncePayload:payloadKey:].cold.1
+ +[SKIAnnounceDirectInvocationUtilities updateStartLocalRequest:withNewAnnouncePayload:payloadKey:]
+ +[SKIAnnounceDirectInvocationUtilities updateStartLocalRequest:withNewAnnouncePayload:payloadKey:].cold.1
+ +[SKIAnnounceDirectInvocationUtilities updateStartLocalRequest:withNewAnnouncePayload:payloadKey:].cold.2
+ +[SKIAnnounceDirectInvocationUtilities updateStartLocalRequest:withNewAnnouncePayload:payloadKey:].cold.3
+ +[SKIFoundationalAnnounceInvocation announceBinaryOutcome:announcePayload:]
+ +[SKIFoundationalAnnounceInvocation announcePayloadFromUserData:]
+ +[SKIFoundationalAnnounceInvocation binaryOutcomeAnnounceRequestFromUserData:]
+ +[SKIFoundationalAnnounceInvocation binaryOutcomeAnnounceRequestFromUserData:].cold.1
+ +[SKIFoundationalAnnounceInvocation updateDict:withAnnouncePayload:]
+ +[SKIFoundationalAnnounceInvocation updateDict:withBinaryOutcomeAnnounceRequest:]
+ +[SKIFoundationalAnnounceInvocation updateDict:withBinaryOutcomeAnnounceRequest:].cold.1
+ +[SKIFoundationalAnnounceInvocation updateStartLocalRequest:withNewAnnouncePayload:]
+ _OBJC_CLASS_$_AFAnnounceBinaryOutcomeRequest
+ _OBJC_CLASS_$_SKIAnnounceDirectInvocationUtilities
+ _OBJC_CLASS_$_SKIFoundationalAnnounceInvocation
+ _OBJC_METACLASS_$_SKIAnnounceDirectInvocationUtilities
+ _OBJC_METACLASS_$_SKIFoundationalAnnounceInvocation
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ _SKIFoundationalAnnounceInvocationIdentifierAnnounceBinaryOutcome
+ _SKIFoundationalAnnounceInvocationPayloadKeyAnnouncePayload
+ _SKIFoundationalAnnounceInvocationPayloadKeyBinaryOutcomeRequest
+ __OBJC_$_CLASS_METHODS_SKIAnnounceDirectInvocationUtilities
+ __OBJC_$_CLASS_METHODS_SKIFoundationalAnnounceInvocation
+ __OBJC_CLASS_RO_$_SKIAnnounceDirectInvocationUtilities
+ __OBJC_CLASS_RO_$_SKIFoundationalAnnounceInvocation
+ __OBJC_METACLASS_RO_$_SKIAnnounceDirectInvocationUtilities
+ __OBJC_METACLASS_RO_$_SKIFoundationalAnnounceInvocation
+ _objc_msgSend$announcePayloadFromUserData:payloadKey:
+ _objc_msgSend$updateDict:withAnnouncePayload:payloadKey:
+ _objc_msgSend$updateDict:withBinaryOutcomeAnnounceRequest:
+ _objc_msgSend$updateStartLocalRequest:withNewAnnouncePayload:payloadKey:
- _objc_retainAutoreleaseReturnValue

```

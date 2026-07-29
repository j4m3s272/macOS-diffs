## SpeechDetector

> `/System/Library/PrivateFrameworks/SpeechDetector.framework/Versions/A/SpeechDetector`

```diff

-3515.11.1.0.0
-  __TEXT.__text: 0xe68
-  __TEXT.__auth_stubs: 0x160
-  __TEXT.__objc_methlist: 0x43c
-  __TEXT.__const: 0x28
+3520.89.2.14.1
+  __TEXT.__text: 0x1164
+  __TEXT.__auth_stubs: 0x150
+  __TEXT.__objc_methlist: 0x46c
+  __TEXT.__const: 0x68
   __TEXT.__cstring: 0x1fc
   __TEXT.__oslogstring: 0x64
-  __TEXT.__unwind_info: 0xe0
+  __TEXT.__unwind_info: 0x118
   __TEXT.__objc_classname: 0xae
-  __TEXT.__objc_methname: 0xaf3
-  __TEXT.__objc_methtype: 0x2b8
-  __TEXT.__objc_stubs: 0x3c0
+  __TEXT.__objc_methname: 0xc0c
+  __TEXT.__objc_methtype: 0x2e8
+  __TEXT.__objc_stubs: 0x420
   __DATA_CONST.__got: 0x48
   __DATA_CONST.__const: 0x20
   __DATA_CONST.__objc_classlist: 0x20
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2a8
+  __DATA_CONST.__objc_selrefs: 0x2d0
   __DATA_CONST.__objc_superrefs: 0x18
-  __AUTH_CONST.__auth_got: 0xb8
+  __AUTH_CONST.__auth_got: 0xb0
   __AUTH_CONST.__const: 0x50
   __AUTH_CONST.__cfstring: 0x1a0
-  __AUTH_CONST.__objc_const: 0x820
+  __AUTH_CONST.__objc_const: 0x850
   __AUTH.__objc_data: 0xa0
-  __DATA.__objc_ivar: 0x4c
+  __DATA.__objc_ivar: 0x50
   __DATA.__data: 0x250
   __DATA_DIRTY.__objc_data: 0xa0
   __DATA_DIRTY.__bss: 0x10

   - /System/Library/PrivateFrameworks/EmbeddedAcousticRecognition.framework/Versions/A/EmbeddedAcousticRecognition
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 3F3E45C5-74E0-3B07-95EA-2943882E10E1
-  Functions: 56
-  Symbols:   211
+  UUID: 860A72E0-9B4B-3F99-8F8B-18F6660EBDE1
+  Functions: 60
+  Symbols:   220
   CStrings:  0
 
Symbols:
+ -[OSDAnalyzer _setupCaesuraSPGWithConfigFile:sampleRate:osdAnalyzerAssetLocker:]
+ -[OSDAnalyzer _setupOEPAssetManagerWithOSDAnalyzerAssetLocker:]
+ -[OSDAnalyzer initWithConfigFile:sampleRate:context:queue:delegate:osdAnalyzerAssetLocker:]
+ -[OSDAnalyzer osdAnalyzerAssetLocker]
+ -[OSDAnalyzer setOsdAnalyzerAssetLocker:]
+ OBJC_IVAR_$_OSDAnalyzer._osdAnalyzerAssetLocker
+ _SpeechDetectorVersionNumber
+ _SpeechDetectorVersionString
+ _objc_msgSend$_setupCaesuraSPGWithConfigFile:sampleRate:osdAnalyzerAssetLocker:
+ _objc_msgSend$_setupOEPAssetManagerWithOSDAnalyzerAssetLocker:
+ _objc_msgSend$resetTimer
- -[OSDAnalyzer initWithConfigFile:sampleRate:context:queue:delegate:]
- _objc_retainAutoreleaseReturnValue

```

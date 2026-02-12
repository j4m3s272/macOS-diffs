## AppleSystemInfo

> `/System/Library/PrivateFrameworks/AppleSystemInfo.framework/Versions/A/AppleSystemInfo`

```diff

-64.200.0.0.0
-  __TEXT.__text: 0x2fcc
-  __TEXT.__auth_stubs: 0x4b0
-  __TEXT.__const: 0x1c
-  __TEXT.__cstring: 0x60c
-  __TEXT.__oslogstring: 0x14d
+64.202.0.0.0
+  __TEXT.__text: 0x2d9c
+  __TEXT.__auth_stubs: 0x4a0
+  __TEXT.__const: 0x18
+  __TEXT.__cstring: 0x434
   __TEXT.__ustring: 0x4
-  __TEXT.__unwind_info: 0xe8
+  __TEXT.__oslogstring: 0x1bd
+  __TEXT.__unwind_info: 0xe0
   __DATA_CONST.__got: 0x58
   __DATA_CONST.__const: 0x20
-  __AUTH_CONST.__auth_got: 0x258
+  __AUTH_CONST.__auth_got: 0x250
   __AUTH_CONST.__const: 0x20
-  __AUTH_CONST.__cfstring: 0xb60
-  __DATA.__bss: 0xa0
-  __DATA_DIRTY.__bss: 0xa0
+  __AUTH_CONST.__cfstring: 0x860
+  __DATA.__bss: 0xb0
+  __DATA_DIRTY.__bss: 0x88
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
-  UUID: 5700A134-FCC8-3283-BF9E-5A5675ACC193
-  Functions: 36
-  Symbols:   166
+  UUID: 335D8692-2D33-3D9F-909A-A9F22780C3EE
+  Functions: 40
+  Symbols:   168
   CStrings:  0
 
Symbols:
+ ASI_CopyConfigCodeForMarketingName.cold.1
+ ASI_CopyConfigCodeForMarketingName.cold.2
+ ASI_GetLocalizedMarketingName.cold.1
+ ASI_GetLocalizedMarketingName.localizedMarketingName
+ ASI_GetLocalizedMarketingName.onceToken
+ _ASI_CopyConfigCodeForMarketingName
+ _ASI_CopyConfigCodeForSerialNumberAndMarketingName
+ _ASI_CopyLocalizedNameForEDMString
+ _ASI_GetFrameworkBundle
+ _CFDictionaryCreate
+ _CFDictionaryGetTypeID
+ ___ASI_GetLocalizedMarketingName_block_invoke
- ASI_CopyMachineConfigurationCode.cold.1
- ConfigCodeForMarketingName.marketingNameToConfigCode
- ConfigCodeForMarketingName.onceToken
- _CFDictionaryApplyFunction
- _CFDictionaryCreateMutable
- _CFDictionarySetValue
- _LoadConfigCodeInto
- _LoadConfigCodes
- ___ConfigCodeForMarketingName_block_invoke
- _kNotFound

```

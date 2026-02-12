## XprotectFramework

> `/System/Library/PrivateFrameworks/XprotectFramework.framework/Versions/A/XprotectFramework`

```diff

-234.0.4.0.0
-  __TEXT.__text: 0xb2c4
-  __TEXT.__auth_stubs: 0x640
-  __TEXT.__objc_methlist: 0x960
-  __TEXT.__cstring: 0xeac
-  __TEXT.__const: 0x90
-  __TEXT.__oslogstring: 0x802
-  __TEXT.__gcc_except_tab: 0x494
-  __TEXT.__unwind_info: 0x340
+234.40.3.0.0
+  __TEXT.__text: 0xb6c4
+  __TEXT.__auth_stubs: 0x650
+  __TEXT.__objc_methlist: 0x990
+  __TEXT.__cstring: 0xfe0
+  __TEXT.__const: 0x98
+  __TEXT.__oslogstring: 0x839
+  __TEXT.__gcc_except_tab: 0x480
+  __TEXT.__unwind_info: 0x350
   __TEXT.__objc_classname: 0x190
-  __TEXT.__objc_methname: 0x19a1
-  __TEXT.__objc_methtype: 0x9d8
-  __TEXT.__objc_stubs: 0x1420
+  __TEXT.__objc_methname: 0x1a4b
+  __TEXT.__objc_methtype: 0x9e3
+  __TEXT.__objc_stubs: 0x1480
   __DATA_CONST.__got: 0x160
-  __DATA_CONST.__const: 0x208
+  __DATA_CONST.__const: 0x228
   __DATA_CONST.__objc_classlist: 0x70
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6f0
+  __DATA_CONST.__objc_selrefs: 0x710
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x68
   __DATA_CONST.__objc_arraydata: 0x60
-  __AUTH_CONST.__auth_got: 0x330
+  __AUTH_CONST.__auth_got: 0x338
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x420
-  __AUTH_CONST.__cfstring: 0x1180
-  __AUTH_CONST.__objc_const: 0x1600
+  __AUTH_CONST.__const: 0x480
+  __AUTH_CONST.__cfstring: 0x1220
+  __AUTH_CONST.__objc_const: 0x1670
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH.__objc_data: 0x3c0
-  __DATA.__objc_ivar: 0xe0
+  __DATA.__objc_ivar: 0xe8
   __DATA.__data: 0x240
   __DATA.__bss: 0x18
-  __DATA_DIRTY.__objc_ivar: 0x44
+  __DATA_DIRTY.__objc_ivar: 0x48
   __DATA_DIRTY.__objc_data: 0xa0
   __DATA_DIRTY.__bss: 0x20
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libEndpointSecuritySystem.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 0B75F294-8BA8-3758-9C4F-520DCCAB61AB
-  Functions: 253
-  Symbols:   852
+  UUID: C92192A6-788A-3DF5-8AC9-CC3BAE4A9303
+  Functions: 261
+  Symbols:   870
   CStrings:  0
 
Symbols:
+ +[YARARule xp_yara_rule_is_interpreter:]
+ +[YARARule xp_yara_rule_is_open_scripting:]
+ -[XProtectScan interpreterType]
+ -[XProtectScan setInterpreterType:]
+ GCC_except_table17
+ GCC_except_table28
+ GCC_except_table31
+ OBJC_IVAR_$_XProtectScan._requestedInterpreterScriptScan
+ OBJC_IVAR_$_XProtectScan.interpreterType
+ __119-[XPMalwareEvaluation initWithRuleString:withExtraRules:withURL:withData:forcedRulesOnly:withAssessmentClass:feedback:]_block_invoke.35
+ __119-[XPMalwareEvaluation initWithRuleString:withExtraRules:withURL:withData:forcedRulesOnly:withAssessmentClass:feedback:]_block_invoke.44
+ __36-[XPMalwareEvaluation _doEvaluation]_block_invoke.65
+ __36-[XPMalwareEvaluation _doEvaluation]_block_invoke.69
+ __36-[XPMalwareEvaluation _doEvaluation]_block_invoke.73
+ __36-[XPMalwareEvaluation _doEvaluation]_block_invoke.74
+ __36-[XPMalwareEvaluation _doEvaluation]_block_invoke.79
+ __36-[XPMalwareEvaluation _doEvaluation]_block_invoke_2.72
+ ___119-[XPMalwareEvaluation initWithRuleString:withExtraRules:withURL:withData:forcedRulesOnly:withAssessmentClass:feedback:]_block_invoke_2
+ ___119-[XPMalwareEvaluation initWithRuleString:withExtraRules:withURL:withData:forcedRulesOnly:withAssessmentClass:feedback:]_block_invoke_3
+ ___block_descriptor_32_e164_B16?0^{YR_RULE=ii(?=*{YR_ARENA_REF=II})(?=*{YR_ARENA_REF=II})(?=^{YR_META}{YR_ARENA_REF=II})(?=^{YR_STRING}{YR_ARENA_REF=II})(?=^{YR_NAMESPACE}{YR_ARENA_REF=II})}8l
+ __block_literal_global.38
+ __block_literal_global.47
+ __block_literal_global.53
+ __block_literal_global.54
+ __block_literal_global.58
+ _abort
+ _disableRulesMatchingFilter
+ _objc_msgSend$assessmentClass
+ _objc_msgSend$xp_yara_rule_is_interpreter:
+ _objc_msgSend$xp_yara_rule_is_open_scripting:
- GCC_except_table16
- GCC_except_table23
- GCC_except_table26
- GCC_except_table5
- __119-[XPMalwareEvaluation initWithRuleString:withExtraRules:withURL:withData:forcedRulesOnly:withAssessmentClass:feedback:]_block_invoke.32
- __36-[XPMalwareEvaluation _doEvaluation]_block_invoke.45
- __36-[XPMalwareEvaluation _doEvaluation]_block_invoke.49
- __36-[XPMalwareEvaluation _doEvaluation]_block_invoke.53
- __36-[XPMalwareEvaluation _doEvaluation]_block_invoke.54
- __36-[XPMalwareEvaluation _doEvaluation]_block_invoke.59
- __36-[XPMalwareEvaluation _doEvaluation]_block_invoke_2.52
- __block_literal_global.35
- __block_literal_global.51

```

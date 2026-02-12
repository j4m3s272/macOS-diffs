## AutoBugCaptureCore

> `/System/Library/PrivateFrameworks/AutoBugCaptureCore.framework/Versions/A/AutoBugCaptureCore`

```diff

-411.1.1.0.0
-  __TEXT.__text: 0x7ebe8
+411.40.4.0.0
+  __TEXT.__text: 0x7ec18
   __TEXT.__auth_stubs: 0xe20
   __TEXT.__objc_methlist: 0x5b94
-  __TEXT.__cstring: 0x4cee
+  __TEXT.__cstring: 0x4d2d
   __TEXT.__const: 0x290
   __TEXT.__oslogstring: 0xe312
   __TEXT.__gcc_except_tab: 0x10a4
   __TEXT.__ustring: 0x8
-  __TEXT.diag_actions: 0x5553
+  __TEXT.diag_actions: 0x587e
   __TEXT.__unwind_info: 0x1580
   __TEXT.__objc_classname: 0x9a5
   __TEXT.__objc_methname: 0xd7eb

   __DATA_CONST.__objc_selrefs: 0x3458
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x1e0
-  __DATA_CONST.__objc_arraydata: 0x5b0
+  __DATA_CONST.__objc_arraydata: 0x5d8
   __AUTH_CONST.__auth_got: 0x720
   __AUTH_CONST.__const: 0x1ee0
-  __AUTH_CONST.__cfstring: 0x6680
+  __AUTH_CONST.__cfstring: 0x66c0
   __AUTH_CONST.__objc_const: 0xb968
-  __AUTH_CONST.__objc_dictobj: 0x4b0
+  __AUTH_CONST.__objc_dictobj: 0x500
   __AUTH_CONST.__objc_intobj: 0x2d0
-  __AUTH_CONST.__objc_arrayobj: 0x408
+  __AUTH_CONST.__objc_arrayobj: 0x420
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH.__objc_data: 0x8e8
   __DATA.__objc_ivar: 0x630
-  __DATA.__data: 0xbc8
+  __DATA.__data: 0xc00
   __DATA.__common: 0x10
   __DATA.__bss: 0x110
   __DATA_DIRTY.__objc_data: 0xf78

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libarchive.2.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 9A40E0F7-6562-31B4-A520-4DC636AFB411
+  UUID: A43F42BB-F129-3DA8-B774-84B8D3E2454E
   Functions: 2261
-  Symbols:   5730
+  Symbols:   5733
   CStrings:  0
 
Symbols:
+ __105-[DiagnosticsController collectDiagnosticExtensionFilesForDiagnosticCase:parameters:options:queue:reply:]_block_invoke.219
+ __105-[DiagnosticsController collectDiagnosticExtensionFilesForDiagnosticCase:parameters:options:queue:reply:]_block_invoke.220
+ __105-[DiagnosticsController collectDiagnosticExtensionFilesForDiagnosticCase:parameters:options:queue:reply:]_block_invoke.224
+ __112-[DiagnosticExtensionController collectDEPayloadsWithIdentifier:diagnosticExtensionsWithParameters:queue:reply:]_block_invoke.86
+ __112-[DiagnosticExtensionController collectDEPayloadsWithIdentifier:diagnosticExtensionsWithParameters:queue:reply:]_block_invoke.88
+ __112-[DiagnosticExtensionController collectDEPayloadsWithIdentifier:diagnosticExtensionsWithParameters:queue:reply:]_block_invoke.95
+ __112-[DiagnosticExtensionController collectDEPayloadsWithIdentifier:diagnosticExtensionsWithParameters:queue:reply:]_block_invoke.99
+ __59-[DiagnosticExtensionCaller _getDEExtensionWithIdentifier:]_block_invoke.68
+ __74-[DiagnosticsController consolidateLoggingLevelsIntoSet:withCurrentState:]_block_invoke.146
+ __83-[DiagnosticsController diagnosticExtensionsForDiagnosticCase:enableCommonActions:]_block_invoke.185
+ __88-[DiagnosticExtensionCaller _getAttachmentsFrom:forBundleID:withParameters:queue:reply:]_block_invoke.73
+ __block_literal_global.123
+ _kNetDiagAlwaysOnDroptap
+ _kNetDiagCmdTaskSnapshot
+ _kNetDiagOptNoTLSKeys
- __105-[DiagnosticsController collectDiagnosticExtensionFilesForDiagnosticCase:parameters:options:queue:reply:]_block_invoke.213
- __105-[DiagnosticsController collectDiagnosticExtensionFilesForDiagnosticCase:parameters:options:queue:reply:]_block_invoke.214
- __105-[DiagnosticsController collectDiagnosticExtensionFilesForDiagnosticCase:parameters:options:queue:reply:]_block_invoke.218
- __112-[DiagnosticExtensionController collectDEPayloadsWithIdentifier:diagnosticExtensionsWithParameters:queue:reply:]_block_invoke.80
- __112-[DiagnosticExtensionController collectDEPayloadsWithIdentifier:diagnosticExtensionsWithParameters:queue:reply:]_block_invoke.82
- __112-[DiagnosticExtensionController collectDEPayloadsWithIdentifier:diagnosticExtensionsWithParameters:queue:reply:]_block_invoke.89
- __112-[DiagnosticExtensionController collectDEPayloadsWithIdentifier:diagnosticExtensionsWithParameters:queue:reply:]_block_invoke.93
- __59-[DiagnosticExtensionCaller _getDEExtensionWithIdentifier:]_block_invoke.62
- __74-[DiagnosticsController consolidateLoggingLevelsIntoSet:withCurrentState:]_block_invoke.140
- __83-[DiagnosticsController diagnosticExtensionsForDiagnosticCase:enableCommonActions:]_block_invoke.179
- __88-[DiagnosticExtensionCaller _getAttachmentsFrom:forBundleID:withParameters:queue:reply:]_block_invoke.67
- __block_literal_global.117

```

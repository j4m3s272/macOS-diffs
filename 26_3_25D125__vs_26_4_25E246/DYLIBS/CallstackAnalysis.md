## CallstackAnalysis

> `/System/Library/PrivateFrameworks/CallstackAnalysis.framework/Versions/A/CallstackAnalysis`

```diff

-99.0.0.0.0
-  __TEXT.__text: 0xb6c4
+101.0.0.0.0
+  __TEXT.__text: 0xc464
   __TEXT.__auth_stubs: 0x1a0
-  __TEXT.__objc_methlist: 0xba4
+  __TEXT.__objc_methlist: 0xbf0
   __TEXT.__const: 0x80
   __TEXT.__gcc_except_tab: 0xb4
-  __TEXT.__cstring: 0x1869
-  __TEXT.__unwind_info: 0x1b8
+  __TEXT.__cstring: 0x1893
+  __TEXT.__unwind_info: 0x228
   __TEXT.__objc_classname: 0xb0
-  __TEXT.__objc_methname: 0x3738
-  __TEXT.__objc_methtype: 0x284
-  __TEXT.__objc_stubs: 0x1bc0
+  __TEXT.__objc_methname: 0x37c7
+  __TEXT.__objc_methtype: 0x2a1
+  __TEXT.__objc_stubs: 0x1c80
   __DATA_CONST.__got: 0x98
   __DATA_CONST.__const: 0x20
   __DATA_CONST.__objc_classlist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x800
+  __DATA_CONST.__objc_selrefs: 0x838
   __DATA_CONST.__objc_superrefs: 0x30
   __DATA_CONST.__objc_arraydata: 0x3b0
   __AUTH_CONST.__auth_got: 0xe0
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x190
-  __AUTH_CONST.__cfstring: 0x13e0
+  __AUTH_CONST.__cfstring: 0x1420
   __AUTH_CONST.__objc_const: 0x17a8
   __AUTH_CONST.__objc_dictobj: 0x8e8
   __AUTH_CONST.__objc_intobj: 0x60

   __DATA.__objc_ivar: 0x1a0
   __DATA.__data: 0x18
   __DATA.__common: 0x1
-  __DATA.__bss: 0x70
+  __DATA.__bss: 0x90
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: B0FAE772-3544-3F7B-9D62-C9E699596AF7
-  Functions: 288
-  Symbols:   766
+  UUID: 0A461CD1-FE22-34A4-80F5-13816022DAA9
+  Functions: 297
+  Symbols:   784
   CStrings:  0
 
Symbols:
+ +[TPCCallstackMatching rereadDefaults]
+ +[TPCCallstackMatching setDefaults]
+ -[TPCCallstackMatching matchForTesting:diagnostics:error:]
+ -[TPCSignatureStore getNthTPCSignatureObject:]
+ -[TPCSignatureStore getRandomTPCSignatureObject]
+ -[TPCSignatureStore getTotalLogCount]
+ GCC_except_table27
+ GCC_except_table28
+ GCC_except_table29
+ _OUTLINED_FUNCTION_0
+ _OUTLINED_FUNCTION_1
+ _arc4random_uniform
+ _envTPCMatchAllIssues
+ _envTPCMatchAllIssuesPolicy
+ _objc_msgSend$allValues
+ _objc_msgSend$getNthTPCSignatureObject:
+ _objc_msgSend$getRandomTPCSignatureObject
+ _objc_msgSend$getTotalLogCount
+ _objc_msgSend$matchForTesting:diagnostics:error:
+ _objc_msgSend$setDefaults
+ _rereadDefaults
+ matchForTesting:diagnostics:error:.matchCount
- GCC_except_table24
- GCC_except_table25
- GCC_except_table26
- _objc_retainAutoreleaseReturnValue

```

## libCoreEntitlements_V2.dylib

> `/usr/lib/libCoreEntitlements_V2.dylib`

```diff

-80.0.1.0.0
-  __TEXT.__text: 0x53d8
-  __TEXT.__auth_stubs: 0x310
-  __TEXT.__const: 0xb0
-  __TEXT.__cstring: 0xe7
-  __TEXT.__unwind_info: 0x188
+80.100.6.0.0
+  __TEXT.__text: 0x6670
+  __TEXT.__auth_stubs: 0x210
+  __TEXT.__const: 0x58
+  __TEXT.__cstring: 0xd1
+  __TEXT.__unwind_info: 0x1e8
   __TEXT.__objc_methname: 0x166
   __TEXT.__objc_stubs: 0x240
-  __DATA_CONST.__got: 0x98
+  __DATA_CONST.__got: 0x88
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x98
-  __AUTH_CONST.__auth_got: 0x190
+  __AUTH_CONST.__auth_got: 0x110
   __AUTH_CONST.__const: 0x50
   __AUTH_CONST.__objc_intobj: 0x18
   __DATA.__data: 0x4
-  __DATA.__bss: 0xc
+  __DATA.__common: 0x8
+  __DATA.__bss: 0x4
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /usr/lib/libCoreEntitlements.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: CC5BAA0D-73BA-3D88-867C-C8462B0746A0
-  Functions: 114
-  Symbols:   208
+  UUID: AD591974-40EF-3E1D-8831-6CD73A713B4B
+  Functions: 139
+  Symbols:   213
   CStrings:  0
 
Symbols:
+ _CEContextCreateAsLegacyContext
+ _CEDictionaryCheckSubset
+ _CEElementCheckSubset
+ _CEEnvironmentAllocate
+ _CEEnvironmentFree
+ _DERContentLengthOfEncodedSequence
+ _DERDecodeItemPartialBuffer
+ _DERDecodeSeqInit
+ _DERDecodeSequenceContentWithBlock
+ _DERDecodeSequenceWithBlock
+ _DEREncodeItem
+ _DEREncodeLength
+ _DEREncodeSequence
+ _DEREncodeSequenceFromObject
+ _DERLengthOfEncodedSequence
+ _DERLengthOfEncodedSequenceFromObject
+ _DERLengthOfLength
+ _DERParseBitString
+ _DERParseBooleanWithDefault
+ _DERParseInteger
+ _DERParseInteger64
+ _DERParseIntegerSigned
+ _DERParseSequence
+ _DERParseSequenceContent
+ _DERParseSequenceToObject
+ ___keyValueLoop
+ ___matchLoop
+ _buildIndex
+ _dictionarySubsetIterate
+ _keyFromIndex
+ _mapTypeToConstraints
+ _parseApplicationVN
+ _searchIndex
+ _sequenceSubsetIterate
+ _validateAuxiliary
+ _validateSpecForString
+ arrayIterate.54
+ dictionaryIterate.51
- _CEBuildIndexForContext
- _CEContextExecuteQuery
- _CEContextIsAccelerated
- _CEContextIsSubset
- _CEFreeIndexForContext
- _CEIndexSizeForContext
- _CESelectKeyOperation
- _CESelectValueOperation
- _derVMIterateCallback
- _der_vm_CEType_from_context
- _der_vm_bool_from_context
- _der_vm_buffer_from_context
- _der_vm_container_from_context
- _der_vm_context_is_valid
- _der_vm_execute_nocopy
- _der_vm_execute_seq_nocopy
- _der_vm_integer_from_context
- _der_vm_iterate_count
- _der_vm_iterate_nocopy
- _der_vm_string_from_context
- _validateContextWithType
- _validateDictionary
- _validateDuplicateKeys
- _validateDuplicateKeysSub
- _validateKeyValuePair
- _validateSingleType
- _validateSpecForApplication
- _validateString
- _validateValueTypePair
- arrayIterate.27
- dictionaryIterate.24
- mapToCEReturn.13
- mapToCEReturn.6

```

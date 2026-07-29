## MediaAnalysisServices

> `/System/Library/PrivateFrameworks/MediaAnalysisServices.framework/Versions/A/MediaAnalysisServices`

```diff

-380.2.1.0.0
-  __TEXT.__text: 0x404dc
-  __TEXT.__auth_stubs: 0x750
-  __TEXT.__objc_methlist: 0x4b10
+395.21.5.2.0
+  __TEXT.__text: 0x40f00
+  __TEXT.__auth_stubs: 0x740
+  __TEXT.__objc_methlist: 0x4c78
   __TEXT.__const: 0x148
-  __TEXT.__cstring: 0x37e5
-  __TEXT.__gcc_except_tab: 0x48a0
+  __TEXT.__cstring: 0x388d
+  __TEXT.__gcc_except_tab: 0x489c
   __TEXT.__oslogstring: 0x2349
   __TEXT.__dlopen_cstrs: 0x417
-  __TEXT.__unwind_info: 0x1b40
-  __TEXT.__objc_classname: 0xe70
-  __TEXT.__objc_methname: 0x823e
-  __TEXT.__objc_methtype: 0x23cd
-  __TEXT.__objc_stubs: 0x2700
-  __DATA_CONST.__got: 0x4d0
-  __DATA_CONST.__const: 0x278
-  __DATA_CONST.__objc_classlist: 0x400
+  __TEXT.__unwind_info: 0x1c40
+  __TEXT.__objc_classname: 0xea5
+  __TEXT.__objc_methname: 0x8361
+  __TEXT.__objc_methtype: 0x23dc
+  __TEXT.__objc_stubs: 0x2720
+  __DATA_CONST.__got: 0x4d8
+  __DATA_CONST.__const: 0x2e8
+  __DATA_CONST.__objc_classlist: 0x410
   __DATA_CONST.__objc_protolist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x17b0
+  __DATA_CONST.__objc_selrefs: 0x1800
   __DATA_CONST.__objc_protorefs: 0x40
-  __DATA_CONST.__objc_superrefs: 0x3c8
-  __AUTH_CONST.__auth_got: 0x3c0
+  __DATA_CONST.__objc_superrefs: 0x3d8
+  __AUTH_CONST.__auth_got: 0x3b8
   __AUTH_CONST.__const: 0xc48
-  __AUTH_CONST.__cfstring: 0x49c0
-  __AUTH_CONST.__objc_const: 0x99e0
-  __AUTH_CONST.__objc_intobj: 0x18
-  __AUTH.__objc_data: 0x11d0
-  __DATA.__objc_ivar: 0x548
+  __AUTH_CONST.__cfstring: 0x4b40
+  __AUTH_CONST.__objc_const: 0x9c80
+  __AUTH_CONST.__objc_intobj: 0x48
+  __AUTH.__objc_data: 0x1270
+  __DATA.__objc_ivar: 0x564
   __DATA.__data: 0x420
   __DATA.__bss: 0x90
   __DATA_DIRTY.__objc_data: 0x1630

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 7FD9C818-714D-32FA-974B-5BE519E6B752
-  Functions: 1634
-  Symbols:   4161
+  UUID: B37B61C7-DB3A-3932-B034-1E45CFE6CE5E
+  Functions: 1677
+  Symbols:   4223
   CStrings:  0
 
Symbols:
+ +[MADTextTokenizationRequest maxTokenSizeForVersion:error:]
+ +[MADTextTokenizationRequest maxTokenSize]
+ +[MADTextTokenizationRequest supportsSecureCoding]
+ +[MADTextTokenizationResult supportsSecureCoding]
+ -[MADImageEmbeddingRequest computeUnits]
+ -[MADImageEmbeddingRequest setComputeUnits:]
+ -[MADTextEmbeddingRequest allowTruncation]
+ -[MADTextEmbeddingRequest computeUnits]
+ -[MADTextEmbeddingRequest setAllowTruncation:]
+ -[MADTextEmbeddingRequest setComputeUnits:]
+ -[MADTextEmbeddingResult setTruncated:]
+ -[MADTextEmbeddingResult truncated]
+ -[MADTextTokenizationRequest description]
+ -[MADTextTokenizationRequest encodeWithCoder:]
+ -[MADTextTokenizationRequest initWithCoder:]
+ -[MADTextTokenizationRequest init]
+ -[MADTextTokenizationRequest setVersion:]
+ -[MADTextTokenizationRequest tokenizationResults]
+ -[MADTextTokenizationRequest version]
+ -[MADTextTokenizationResult .cxx_destruct]
+ -[MADTextTokenizationResult description]
+ -[MADTextTokenizationResult encodeWithCoder:]
+ -[MADTextTokenizationResult error]
+ -[MADTextTokenizationResult initWithCoder:]
+ -[MADTextTokenizationResult initWithTokenIDs:error:]
+ -[MADTextTokenizationResult tokenIDs]
+ OBJC_IVAR_$_MADImageEmbeddingRequest._computeUnits
+ OBJC_IVAR_$_MADTextEmbeddingRequest._allowTruncation
+ OBJC_IVAR_$_MADTextEmbeddingRequest._computeUnits
+ OBJC_IVAR_$_MADTextEmbeddingResult._truncated
+ OBJC_IVAR_$_MADTextTokenizationRequest._version
+ OBJC_IVAR_$_MADTextTokenizationResult._error
+ OBJC_IVAR_$_MADTextTokenizationResult._tokenIDs
+ _MADComputeUnitsToString
+ _OBJC_CLASS_$_MADTextTokenizationRequest
+ _OBJC_CLASS_$_MADTextTokenizationResult
+ _OBJC_METACLASS_$_MADTextTokenizationRequest
+ _OBJC_METACLASS_$_MADTextTokenizationResult
+ _OUTLINED_FUNCTION_9
+ __OBJC_$_CLASS_METHODS_MADTextTokenizationRequest
+ __OBJC_$_CLASS_METHODS_MADTextTokenizationResult
+ __OBJC_$_INSTANCE_METHODS_MADTextTokenizationRequest
+ __OBJC_$_INSTANCE_METHODS_MADTextTokenizationResult
+ __OBJC_$_INSTANCE_VARIABLES_MADTextTokenizationRequest
+ __OBJC_$_INSTANCE_VARIABLES_MADTextTokenizationResult
+ __OBJC_$_PROP_LIST_MADTextTokenizationRequest
+ __OBJC_$_PROP_LIST_MADTextTokenizationResult
+ __OBJC_CLASS_RO_$_MADTextTokenizationRequest
+ __OBJC_CLASS_RO_$_MADTextTokenizationResult
+ __OBJC_METACLASS_RO_$_MADTextTokenizationRequest
+ __OBJC_METACLASS_RO_$_MADTextTokenizationResult
+ _objc_msgSend$maxTokenSizeForVersion:error:
- _objc_retainAutoreleaseReturnValue

```

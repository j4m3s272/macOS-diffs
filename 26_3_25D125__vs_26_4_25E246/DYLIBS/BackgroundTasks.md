## BackgroundTasks

> `/System/Library/Frameworks/BackgroundTasks.framework/Versions/A/BackgroundTasks`

```diff

-2109.81.1.0.0
-  __TEXT.__text: 0xa45c
+2109.101.1.0.0
+  __TEXT.__text: 0xb000
   __TEXT.__auth_stubs: 0x2d0
-  __TEXT.__objc_methlist: 0xcb8
-  __TEXT.__const: 0xd0
-  __TEXT.__cstring: 0x650
+  __TEXT.__objc_methlist: 0xdf8
+  __TEXT.__const: 0xe8
+  __TEXT.__cstring: 0x684
   __TEXT.__oslogstring: 0x768
   __TEXT.__gcc_except_tab: 0x58
-  __TEXT.__unwind_info: 0x318
-  __TEXT.__objc_classname: 0x1d4
-  __TEXT.__objc_methname: 0x1fba
-  __TEXT.__objc_methtype: 0x40c
-  __TEXT.__objc_stubs: 0x15c0
-  __DATA_CONST.__got: 0x160
+  __TEXT.__unwind_info: 0x388
+  __TEXT.__objc_classname: 0x20f
+  __TEXT.__objc_methname: 0x221a
+  __TEXT.__objc_methtype: 0x4aa
+  __TEXT.__objc_stubs: 0x17e0
+  __DATA_CONST.__got: 0x178
   __DATA_CONST.__const: 0x70
-  __DATA_CONST.__objc_classlist: 0x80
+  __DATA_CONST.__objc_classlist: 0x88
   __DATA_CONST.__objc_nlclslist: 0x8
   __DATA_CONST.__objc_catlist: 0x8
-  __DATA_CONST.__objc_protolist: 0x20
+  __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x788
-  __DATA_CONST.__objc_superrefs: 0x80
+  __DATA_CONST.__objc_selrefs: 0x830
+  __DATA_CONST.__objc_superrefs: 0x88
   __AUTH_CONST.__auth_got: 0x178
   __AUTH_CONST.__const: 0x1f0
-  __AUTH_CONST.__cfstring: 0x4a0
-  __AUTH_CONST.__objc_const: 0x15c0
-  __AUTH.__objc_data: 0x2d0
-  __DATA.__objc_ivar: 0xc8
-  __DATA.__data: 0x188
+  __AUTH_CONST.__cfstring: 0x640
+  __AUTH_CONST.__objc_const: 0x17e0
+  __AUTH.__objc_data: 0x320
+  __DATA.__objc_ivar: 0xdc
+  __DATA.__data: 0x248
   __DATA.__bss: 0x20
   __DATA_DIRTY.__objc_data: 0x230
   __DATA_DIRTY.__bss: 0x48

   - /System/Library/PrivateFrameworks/RunningBoardServices.framework/Versions/A/RunningBoardServices
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 532F99A2-17B2-3899-B23B-FDB4BB17C705
-  Functions: 269
-  Symbols:   758
+  UUID: 6AEF150C-883C-3168-A310-826D366FC5D3
+  Functions: 297
+  Symbols:   833
   CStrings:  0
 
Symbols:
+ +[BGContinuedProcessingTaskContext proxyContextForApp:]
+ +[BGContinuedProcessingTaskContext proxyContextForAuditToken:]
+ +[BGContinuedProcessingTaskContext standardContext]
+ +[BGContinuedProcessingTaskContext supportsSecureCoding]
+ -[BGContinuedProcessingTaskContext .cxx_destruct]
+ -[BGContinuedProcessingTaskContext copyWithZone:]
+ -[BGContinuedProcessingTaskContext description]
+ -[BGContinuedProcessingTaskContext encodeWithCoder:]
+ -[BGContinuedProcessingTaskContext executionContext]
+ -[BGContinuedProcessingTaskContext hostAppAuditToken]
+ -[BGContinuedProcessingTaskContext hostAppBundleIdentifier]
+ -[BGContinuedProcessingTaskContext initWithCoder:]
+ -[BGContinuedProcessingTaskContext initWithTopology:hostAppAuditToken:]
+ -[BGContinuedProcessingTaskContext initWithTopology:hostAppBundleIdentifier:]
+ -[BGContinuedProcessingTaskContext topology]
+ -[BGContinuedProcessingTaskRequest context]
+ -[BGContinuedProcessingTaskRequest iconUTI]
+ -[BGContinuedProcessingTaskRequest initWithIdentifier:title:subtitle:context:]
+ -[BGContinuedProcessingTaskRequest linkToBundleIdentifier]
+ -[BGContinuedProcessingTaskRequest setContext:]
+ -[BGContinuedProcessingTaskRequest setIconUTI:]
+ -[BGContinuedProcessingTaskRequest setLinkToBundleIdentifier:]
+ OBJC_IVAR_$_BGContinuedProcessingTaskContext._hostAppAuditToken
+ OBJC_IVAR_$_BGContinuedProcessingTaskContext._hostAppBundleIdentifier
+ OBJC_IVAR_$_BGContinuedProcessingTaskContext._topology
+ OBJC_IVAR_$_BGContinuedProcessingTaskRequest._context
+ OBJC_IVAR_$_BGContinuedProcessingTaskRequest._iconUTI
+ OBJC_IVAR_$_BGContinuedProcessingTaskRequest._linkToBundleIdentifier
+ _OBJC_CLASS_$_BGContinuedProcessingTaskContext
+ _OBJC_CLASS_$_NSData
+ _OBJC_METACLASS_$_BGContinuedProcessingTaskContext
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ __OBJC_$_CLASS_METHODS_BGContinuedProcessingTaskContext
+ __OBJC_$_CLASS_PROP_LIST_BGContinuedProcessingTaskContext
+ __OBJC_$_CLASS_PROP_LIST_NSSecureCoding
+ __OBJC_$_INSTANCE_METHODS_BGContinuedProcessingTaskContext
+ __OBJC_$_INSTANCE_VARIABLES_BGContinuedProcessingTaskContext
+ __OBJC_$_PROP_LIST_BGContinuedProcessingTaskContext
+ __OBJC_$_PROTOCOL_CLASS_METHODS_NSSecureCoding
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSCoding
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSCoding
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSSecureCoding
+ __OBJC_$_PROTOCOL_REFS_NSSecureCoding
+ __OBJC_CLASS_PROTOCOLS_$_BGContinuedProcessingTaskContext
+ __OBJC_CLASS_RO_$_BGContinuedProcessingTaskContext
+ __OBJC_LABEL_PROTOCOL_$_NSCoding
+ __OBJC_LABEL_PROTOCOL_$_NSSecureCoding
+ __OBJC_METACLASS_RO_$_BGContinuedProcessingTaskContext
+ __OBJC_PROTOCOL_$_NSCoding
+ __OBJC_PROTOCOL_$_NSSecureCoding
+ _auditTokenForSelf
+ _mach_task_self_
+ _objc_msgSend$arrayWithObjects:
+ _objc_msgSend$context
+ _objc_msgSend$dataWithBytes:length:
+ _objc_msgSend$decodeIntegerForKey:
+ _objc_msgSend$decodeObjectOfClass:forKey:
+ _objc_msgSend$encodeInteger:forKey:
+ _objc_msgSend$encodeObject:forKey:
+ _objc_msgSend$executionContext
+ _objc_msgSend$getBytes:length:
+ _objc_msgSend$hostAppAuditToken
+ _objc_msgSend$hostAppBundleIdentifier
+ _objc_msgSend$iconUTI
+ _objc_msgSend$initWithIdentifier:title:subtitle:context:
+ _objc_msgSend$initWithTitle:subtitle:iconUTI:linkToBundleIdentifier:resources:
+ _objc_msgSend$initWithTitle:subtitle:resources:submissionStrategy:executionContext:hostAppAuditToken:
+ _objc_msgSend$initWithTopology:hostAppAuditToken:
+ _objc_msgSend$initWithTopology:hostAppBundleIdentifier:
+ _objc_msgSend$proxyContextForApp:
+ _objc_msgSend$proxyContextForAuditToken:
+ _objc_msgSend$setContext:
+ _objc_msgSend$setIconUTI:
+ _objc_msgSend$standardContext
+ _objc_msgSend$topology
+ _task_info
- -[BGContinuedProcessingTaskRequest representedApplicationBundleIdentifier]
- -[BGContinuedProcessingTaskRequest setRepresentedApplicationBundleIdentifier:]
- OBJC_IVAR_$_BGContinuedProcessingTaskRequest._representedApplicationBundleIdentifier
- _objc_msgSend$initWithIdentifier:title:subtitle:onBehalfOf:
- _objc_msgSend$initWithTitle:subtitle:iconBundleIdentifier:linkToBundleIdentifier:resources:
- _objc_msgSend$initWithTitle:subtitle:resources:submissionStrategy:
- _objc_msgSend$representedApplicationBundleIdentifier
- _objc_msgSend$setIsForegroundAppProxy:
- _objc_msgSend$setRepresentedApplicationBundleIdentifier:
- _objc_retainAutoreleaseReturnValue

```

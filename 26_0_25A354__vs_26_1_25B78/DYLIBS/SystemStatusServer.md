## SystemStatusServer

> `/System/Library/PrivateFrameworks/SystemStatusServer.framework/Versions/A/SystemStatusServer`

```diff

-248.0.0.0.0
-  __TEXT.__text: 0x1176c
-  __TEXT.__auth_stubs: 0x450
-  __TEXT.__objc_methlist: 0xbb0
+252.0.0.0.0
+  __TEXT.__text: 0x12330
+  __TEXT.__auth_stubs: 0x460
+  __TEXT.__objc_methlist: 0xce0
   __TEXT.__const: 0x80
-  __TEXT.__cstring: 0x6e7
-  __TEXT.__gcc_except_tab: 0x1bc
+  __TEXT.__cstring: 0x660
+  __TEXT.__gcc_except_tab: 0x190
   __TEXT.__oslogstring: 0x3b1
-  __TEXT.__unwind_info: 0x470
-  __TEXT.__objc_classname: 0x519
-  __TEXT.__objc_methname: 0x2377
-  __TEXT.__objc_methtype: 0xcb1
-  __TEXT.__objc_stubs: 0x1fa0
-  __DATA_CONST.__got: 0x2d0
-  __DATA_CONST.__const: 0x160
-  __DATA_CONST.__objc_classlist: 0xa8
+  __TEXT.__unwind_info: 0x4b8
+  __TEXT.__objc_classname: 0x575
+  __TEXT.__objc_methname: 0x24d6
+  __TEXT.__objc_methtype: 0xd0a
+  __TEXT.__objc_stubs: 0x1fc0
+  __DATA_CONST.__got: 0x2c8
+  __DATA_CONST.__const: 0x180
+  __DATA_CONST.__objc_classlist: 0xb8
   __DATA_CONST.__objc_protolist: 0x88
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x900
-  __DATA_CONST.__objc_superrefs: 0xa8
-  __AUTH_CONST.__auth_got: 0x238
-  __AUTH_CONST.__const: 0xa10
+  __DATA_CONST.__objc_selrefs: 0x930
+  __DATA_CONST.__objc_superrefs: 0xb8
+  __AUTH_CONST.__auth_got: 0x240
+  __AUTH_CONST.__const: 0x9f0
   __AUTH_CONST.__cfstring: 0x340
-  __AUTH_CONST.__objc_const: 0x1e98
-  __DATA.__objc_ivar: 0x134
+  __AUTH_CONST.__objc_const: 0x2170
+  __DATA.__objc_ivar: 0x150
   __DATA.__data: 0x660
-  __DATA_DIRTY.__objc_data: 0x690
+  __DATA_DIRTY.__objc_data: 0x730
   __DATA_DIRTY.__bss: 0x20
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: AA13C896-A512-3E30-A523-37B5941938BA
-  Functions: 315
-  Symbols:   1116
+  UUID: 77185870-F487-3A1C-AD22-7A631F0E35F0
+  Functions: 352
+  Symbols:   1175
   CStrings:  0
 
Symbols:
+ -[STBackgroundActivitiesStatusDomainVisualDescriptorTransformer transformedDataForData:domain:]
+ -[STDataAccessStatusDomainDataProvider _internalQueue_notifyForNewData:manualUpdate:]
+ -[STDataAccessStatusDomainDataProvider dataAccessData]
+ -[STDataAccessStatusDomainDataProvider dataChangedHandler]
+ -[STDataAccessStatusDomainDataProvider init]
+ -[STDataAccessStatusDomainDataProvider locationData]
+ -[STDataAccessStatusDomainDataProvider mediaData]
+ -[STDataAccessStatusDomainDataProvider setDataChangedHandler:]
+ -[STDataAccessStatusDomainDataProvider setLocationData:mediaData:]
+ -[STDataAccessStatusDomainDataProviderTransformer .cxx_destruct]
+ -[STDataAccessStatusDomainDataProviderTransformer initWithDataProvider:publisherServerHandle:]
+ -[STDataAccessStatusDomainDataProviderTransformer transformedDataForData:domain:]
+ -[STDataAccessStatusDomainDisplayNameTransformer transformedDataForData:domain:]
+ -[STLocalStatusServer _internalQueue_publishData:forPublisherClient:domain:withChangeContext:completion:]
+ -[STLocalStatusServer _internalQueue_publishVolatileData:forPublisherClient:domain:withChangeContext:completion:]
+ -[STLocalStatusServer _internalQueue_registerPublisherClient:forDomain:fallbackData:]
+ -[STLocalStatusServer _internalQueue_removePublisherClient:forDomain:]
+ -[STLocalStatusServer _internalQueue_replaceDataChangeRecord:forPublisherClient:completion:]
+ -[STLocalStatusServer _internalQueue_replaceVolatileDataChangeRecord:forPublisherClient:completion:]
+ -[STLocalStatusServer _internalQueue_updateDataForPublisherClient:domain:usingDiffProvider:completion:]
+ -[STLocalStatusServer _internalQueue_updateVolatileDataForPublisherClient:domain:usingDiffProvider:completion:]
+ -[STLocalStatusServer internalQueuePublisherServerHandle]
+ -[STLocationStatusDomainDisplayNameTransformer transformedDataForData:domain:]
+ -[STMediaStatusDomainDisplayNameTransformer transformedDataForData:domain:]
+ -[_STInternalQueueLocalStatusServerWrapper .cxx_destruct]
+ -[_STInternalQueueLocalStatusServerWrapper initWithServer:]
+ -[_STInternalQueueLocalStatusServerWrapper publishData:forPublisherClient:domain:withChangeContext:completion:]
+ -[_STInternalQueueLocalStatusServerWrapper publishVolatileData:forPublisherClient:domain:withChangeContext:completion:]
+ -[_STInternalQueueLocalStatusServerWrapper publishedDataForDomain:]
+ -[_STInternalQueueLocalStatusServerWrapper publishedVolatileDataForDomain:]
+ -[_STInternalQueueLocalStatusServerWrapper registerPublisherClient:forDomain:fallbackData:]
+ -[_STInternalQueueLocalStatusServerWrapper removePublisherClient:forDomain:]
+ -[_STInternalQueueLocalStatusServerWrapper replaceDataChangeRecord:forPublisherClient:completion:]
+ -[_STInternalQueueLocalStatusServerWrapper replaceVolatileDataChangeRecord:forPublisherClient:completion:]
+ -[_STInternalQueueLocalStatusServerWrapper server]
+ -[_STInternalQueueLocalStatusServerWrapper updateDataForPublisherClient:domain:usingDiffProvider:completion:]
+ -[_STInternalQueueLocalStatusServerWrapper updateVolatileDataForPublisherClient:domain:usingDiffProvider:completion:]
+ GCC_except_table2
+ GCC_except_table26
+ GCC_except_table58
+ GCC_except_table63
+ OBJC_IVAR_$_STDataAccessStatusDomainDataProvider._dataChangedHandler
+ OBJC_IVAR_$_STDataAccessStatusDomainDataProvider._locationData
+ OBJC_IVAR_$_STDataAccessStatusDomainDataProvider._mediaData
+ OBJC_IVAR_$_STDataAccessStatusDomainDataProviderTransformer._dataAccessPublisher
+ OBJC_IVAR_$_STDataAccessStatusDomainDataProviderTransformer._dataProvider
+ OBJC_IVAR_$_STDataAccessStatusDomainDataProviderTransformer._locationData
+ OBJC_IVAR_$_STDataAccessStatusDomainDataProviderTransformer._mediaData
+ OBJC_IVAR_$_STDataAccessStatusDomainDataProviderTransformer._publisherServerHandle
+ OBJC_IVAR_$__STInternalQueueLocalStatusServerWrapper._server
+ _BSEqualObjects
+ _OBJC_CLASS_$_STDataAccessStatusDomainDataProviderTransformer
+ _OBJC_CLASS_$__STInternalQueueLocalStatusServerWrapper
+ _OBJC_METACLASS_$_STDataAccessStatusDomainDataProviderTransformer
+ _OBJC_METACLASS_$__STInternalQueueLocalStatusServerWrapper
+ __100-[STLocalStatusServer _internalQueue_replaceVolatileDataChangeRecord:forPublisherClient:completion:]_block_invoke.162
+ __61-[STLocalStatusServer descriptionBuilderWithMultilinePrefix:]_block_invoke.144
+ __73-[STStatusDomainXPCClientHandle observeData:forDomain:withChangeContext:]_block_invoke.15
+ __75-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:domain:]_block_invoke.14
+ __75-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:domain:]_block_invoke.17
+ __75-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:domain:]_block_invoke.22
+ __75-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:domain:]_block_invoke_2.18
+ __82-[STLocalStatusServer _internalQueue_mutateDataForDomain:withChangeContext:block:]_block_invoke.171
+ __82-[STLocalStatusServer _internalQueue_mutateDataForDomain:withChangeContext:block:]_block_invoke.176
+ __92-[STLocalStatusServer _internalQueue_replaceDataChangeRecord:forPublisherClient:completion:]_block_invoke.158
+ __OBJC_$_INSTANCE_METHODS_STDataAccessStatusDomainDataProviderTransformer
+ __OBJC_$_INSTANCE_METHODS__STInternalQueueLocalStatusServerWrapper
+ __OBJC_$_INSTANCE_VARIABLES_STDataAccessStatusDomainDataProviderTransformer
+ __OBJC_$_INSTANCE_VARIABLES__STInternalQueueLocalStatusServerWrapper
+ __OBJC_$_PROP_LIST__STInternalQueueLocalStatusServerWrapper
+ __OBJC_CLASS_PROTOCOLS_$_STDataAccessStatusDomainDataProviderTransformer
+ __OBJC_CLASS_PROTOCOLS_$__STInternalQueueLocalStatusServerWrapper
+ __OBJC_CLASS_RO_$_STDataAccessStatusDomainDataProviderTransformer
+ __OBJC_CLASS_RO_$__STInternalQueueLocalStatusServerWrapper
+ __OBJC_METACLASS_RO_$_STDataAccessStatusDomainDataProviderTransformer
+ __OBJC_METACLASS_RO_$__STInternalQueueLocalStatusServerWrapper
+ ___100-[STLocalStatusServer _internalQueue_replaceVolatileDataChangeRecord:forPublisherClient:completion:]_block_invoke
+ ___44-[STDataAccessStatusDomainDataProvider init]_block_invoke
+ ___49-[STDataAccessStatusDomainDataProvider mediaData]_block_invoke
+ ___52-[STDataAccessStatusDomainDataProvider locationData]_block_invoke
+ ___54-[STDataAccessStatusDomainDataProvider dataAccessData]_block_invoke
+ ___66-[STDataAccessStatusDomainDataProvider setLocationData:mediaData:]_block_invoke
+ ___70-[STLocalStatusServer _internalQueue_removePublisherClient:forDomain:]_block_invoke
+ ___73-[STStatusDomainXPCClientHandle observeData:forDomain:withChangeContext:]_block_invoke_3
+ ___74-[STStatusDomainPublisherXPCClientHandle handleUserInteraction:forDomain:]_block_invoke_2
+ ___75-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:domain:]_block_invoke
+ ___75-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:domain:]_block_invoke_2
+ ___75-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:domain:]_block_invoke_3
+ ___75-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:domain:]_block_invoke_4
+ ___75-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:domain:]_block_invoke_5
+ ___75-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:domain:]_block_invoke_6
+ ___78-[STLocationStatusDomainDisplayNameTransformer transformedDataForData:domain:]_block_invoke
+ ___78-[STLocationStatusDomainDisplayNameTransformer transformedDataForData:domain:]_block_invoke_2
+ ___80-[STDataAccessStatusDomainDisplayNameTransformer transformedDataForData:domain:]_block_invoke
+ ___80-[STDataAccessStatusDomainDisplayNameTransformer transformedDataForData:domain:]_block_invoke_2
+ ___92-[STLocalStatusServer _internalQueue_replaceDataChangeRecord:forPublisherClient:completion:]_block_invoke
+ ___block_descriptor_32_e17_v16?0"NSError"8l
+ ___block_descriptor_64_e8_32s40s48s56r_e5_v8?0l
+ ___copy_helper_block_e8_32s40s48s56r
+ ___destroy_helper_block_e8_32s40s48s56r
+ __block_literal_global.16
+ __block_literal_global.161
+ __block_literal_global.164
+ __block_literal_global.18
+ __block_literal_global.20
+ _objc_msgSend$dataChangedHandler
+ _objc_msgSend$initWithServer:
+ _objc_msgSend$server
+ _objc_msgSend$setLocationData:mediaData:
+ _objc_msgSend$synchronousRemoteObjectProxyWithErrorHandler:
+ _objc_msgSend$transformedDataForData:domain:
- -[STBackgroundActivitiesStatusDomainVisualDescriptorTransformer transformedDataForData:]
- -[STDataAccessStatusDomainDataProvider _internalQueue_publishData:]
- -[STDataAccessStatusDomainDataProvider initWithServerHandle:publisherServerHandle:]
- -[STDataAccessStatusDomainDisplayNameTransformer transformedDataForData:]
- -[STLocationStatusDomainDisplayNameTransformer transformedDataForData:]
- -[STMediaStatusDomainDisplayNameTransformer transformedDataForData:]
- GCC_except_table1
- GCC_except_table22
- GCC_except_table4
- GCC_except_table56
- GCC_except_table65
- OBJC_IVAR_$_STDataAccessStatusDomainDataProvider._locationDomain
- OBJC_IVAR_$_STDataAccessStatusDomainDataProvider._mediaDomain
- _OBJC_CLASS_$_STLocationStatusDomain
- _OBJC_CLASS_$_STMediaStatusDomain
- __61-[STLocalStatusServer descriptionBuilderWithMultilinePrefix:]_block_invoke.155
- __68-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:]_block_invoke.14
- __68-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:]_block_invoke.17
- __68-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:]_block_invoke.22
- __68-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:]_block_invoke_2.18
- __73-[STStatusDomainXPCClientHandle observeData:forDomain:withChangeContext:]_block_invoke.14
- __77-[STLocalStatusServer replaceDataChangeRecord:forPublisherClient:completion:]_block_invoke.139
- __82-[STLocalStatusServer _internalQueue_mutateDataForDomain:withChangeContext:block:]_block_invoke.170
- __82-[STLocalStatusServer _internalQueue_mutateDataForDomain:withChangeContext:block:]_block_invoke.174
- __83-[STDataAccessStatusDomainDataProvider initWithServerHandle:publisherServerHandle:]_block_invoke.8
- __83-[STDataAccessStatusDomainDataProvider initWithServerHandle:publisherServerHandle:]_block_invoke_2.9
- __85-[STLocalStatusServer replaceVolatileDataChangeRecord:forPublisherClient:completion:]_block_invoke.143
- ___55-[STLocalStatusServer removePublisherClient:forDomain:]_block_invoke_2
- ___68-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:]_block_invoke
- ___68-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:]_block_invoke_2
- ___68-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:]_block_invoke_3
- ___68-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:]_block_invoke_4
- ___68-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:]_block_invoke_5
- ___68-[STMediaStatusDomainDisplayNameTransformer transformedDataForData:]_block_invoke_6
- ___71-[STLocationStatusDomainDisplayNameTransformer transformedDataForData:]_block_invoke
- ___71-[STLocationStatusDomainDisplayNameTransformer transformedDataForData:]_block_invoke_2
- ___73-[STDataAccessStatusDomainDisplayNameTransformer transformedDataForData:]_block_invoke
- ___73-[STDataAccessStatusDomainDisplayNameTransformer transformedDataForData:]_block_invoke_2
- ___77-[STLocalStatusServer replaceDataChangeRecord:forPublisherClient:completion:]_block_invoke_2
- ___83-[STDataAccessStatusDomainDataProvider initWithServerHandle:publisherServerHandle:]_block_invoke
- ___83-[STDataAccessStatusDomainDataProvider initWithServerHandle:publisherServerHandle:]_block_invoke_2
- ___83-[STDataAccessStatusDomainDataProvider initWithServerHandle:publisherServerHandle:]_block_invoke_3
- ___85-[STLocalStatusServer replaceVolatileDataChangeRecord:forPublisherClient:completion:]_block_invoke_2
- ___block_descriptor_40_e8_32w_e71_v24?0"STMediaStatusDomainData"8"<STStatusDomainDataChangeContext>"16l
- ___block_descriptor_40_e8_32w_e80_v24?0"STLocationStatusDomainData"8"STLocationStatusDomainDataChangeContext"16l
- ___block_descriptor_48_e8_32s40w_e5_v8?0l
- __block_literal_global.142
- __block_literal_global.145
- __block_literal_global.25
- __block_literal_global.27
- __block_literal_global.29
- _objc_msgSend$data
- _objc_msgSend$initWithServerHandle:wantsUntransformedData:
- _objc_msgSend$observeData:
- _objc_msgSend$remoteObjectProxy
- _objc_msgSend$transformedDataForData:

```

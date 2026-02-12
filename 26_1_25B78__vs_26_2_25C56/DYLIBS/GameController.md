## GameController

> `/System/iOSSupport/System/Library/Frameworks/GameController.framework/Versions/A/GameController`

```diff

-13.1.8.0.0
-  __TEXT.__text: 0x103338
+13.2.8.0.0
+  __TEXT.__text: 0x104c5c
   __TEXT.__auth_stubs: 0x1c20
   __TEXT.__init_offsets: 0x4
-  __TEXT.__objc_methlist: 0xfd2c
-  __TEXT.__const: 0x3d34
-  __TEXT.__cstring: 0xa069
-  __TEXT.__gcc_except_tab: 0x5780
+  __TEXT.__objc_methlist: 0xfeac
+  __TEXT.__const: 0x3d54
+  __TEXT.__cstring: 0xa169
+  __TEXT.__gcc_except_tab: 0x5808
   __TEXT.__oslogstring: 0x9608
   __TEXT.__swift5_typeref: 0x574
   __TEXT.__swift5_reflstr: 0x22f

   __TEXT.__swift5_types: 0x60
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_capture: 0xc4
-  __TEXT.__unwind_info: 0x52b0
+  __TEXT.__unwind_info: 0x5320
   __TEXT.__eh_frame: 0xf8
-  __TEXT.__objc_classname: 0x416b
-  __TEXT.__objc_methname: 0x18e31
-  __TEXT.__objc_methtype: 0x7b53
-  __TEXT.__objc_stubs: 0xf160
+  __TEXT.__objc_classname: 0x4171
+  __TEXT.__objc_methname: 0x190b5
+  __TEXT.__objc_methtype: 0x7b64
+  __TEXT.__objc_stubs: 0xf3c0
   __DATA_CONST.__got: 0xb90
-  __DATA_CONST.__const: 0x2d00
+  __DATA_CONST.__const: 0x2d48
   __DATA_CONST.__objc_classlist: 0x990
   __DATA_CONST.__objc_catlist: 0xb8
   __DATA_CONST.__objc_protolist: 0x7d8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5248
+  __DATA_CONST.__objc_selrefs: 0x52e0
   __DATA_CONST.__objc_protorefs: 0x4e8
   __DATA_CONST.__objc_superrefs: 0x8c8
   __DATA_CONST.__objc_arraydata: 0x570
   __AUTH_CONST.__auth_got: 0xe28
   __AUTH_CONST.__auth_ptr: 0x298
-  __AUTH_CONST.__const: 0x1f58
-  __AUTH_CONST.__cfstring: 0xb480
-  __AUTH_CONST.__objc_const: 0x48d58
+  __AUTH_CONST.__const: 0x1f78
+  __AUTH_CONST.__cfstring: 0xb7e0
+  __AUTH_CONST.__objc_const: 0x492c0
   __AUTH_CONST.__objc_intobj: 0x14a0
   __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH_CONST.__objc_arrayobj: 0x138
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH.__objc_data: 0x4b60
   __AUTH.__data: 0xe0
-  __DATA.__objc_ivar: 0x17a0
+  __DATA.__objc_ivar: 0x17b8
   __DATA.__data: 0x5da0
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0x1ef0

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 84FD4BF5-24DA-3B7D-A735-D313BA0D84BC
-  Functions: 7332
-  Symbols:   19846
+  UUID: 4DA1A8C1-DF20-3E0E-AA1E-E955D71C001D
+  Functions: 7364
+  Symbols:   19927
   CStrings:  0
 
Symbols:
+ +[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]
+ -[GCDeviceSessionConfiguration enableInputEventBufferingPreview]
+ -[GCDeviceSessionConfiguration setEnableInputEventBufferingPreview:]
+ -[GCPhysicalInputElementCollection debugDescription]
+ -[GCPhysicalInputElementCollection description]
+ -[_GCControllerInputComponentDescription enableEventBufferingPreviewForNIS]
+ -[_GCControllerInputComponentDescription setEnableEventBufferingPreviewForNIS:]
+ -[_GCDevicePhysicalInput peekTransaction]
+ -[_GCDevicePhysicalInputAxis2DInput debugDescription]
+ -[_GCDevicePhysicalInputAxis2DInput description]
+ -[_GCDevicePhysicalInputAxisInput debugDescription]
+ -[_GCDevicePhysicalInputAxisInput description]
+ -[_GCDevicePhysicalInputButtonElement physicalExtents]
+ -[_GCDevicePhysicalInputComponent debugDescription]
+ -[_GCDevicePhysicalInputComponent description]
+ -[_GCDevicePhysicalInputComponent enableEventBufferingPreviewForNIS]
+ -[_GCDevicePhysicalInputElement debugDescription]
+ -[_GCDevicePhysicalInputElement description]
+ -[_GCDevicePhysicalInputFacade debugDescription]
+ -[_GCDevicePhysicalInputFacade description]
+ -[_GCDevicePhysicalInputFacade peekNextInputState]
+ -[_GCDevicePhysicalInputPressInput debugDescription]
+ -[_GCDevicePhysicalInputPressInput physicalExtents]
+ -[_GCDevicePhysicalInputSensorInput debugDescription]
+ -[_GCDevicePhysicalInputSensorInput physicalExtents]
+ -[_GCDevicePhysicalInputSensorInput scaledValue]
+ -[_GCDevicePhysicalInputTouchInput debugDescription]
+ -[_GCForceHIDEventParser parseForceForKey:normlaizedWithMinimumValue:maxiumumValue:]
+ -[_GCLegacyDeviceSession orderedControllers]
+ -[_GCLegacyDeviceSession orderedMice]
+ -[_GCLegacyDeviceSession orderedSpatialAccessories]
+ -[_GCLegacyDeviceSession orderedStyli]
+ OBJC_IVAR_$_GCDeviceSessionConfiguration._enableInputEventBufferingPreview
+ OBJC_IVAR_$__GCControllerInputComponentDescription._enableEventBufferingPreviewForNIS
+ OBJC_IVAR_$__GCDevicePhysicalInputComponent._collectionEventBuffer
+ OBJC_IVAR_$__GCDevicePhysicalInputComponent._eventBufferLock
+ OBJC_IVAR_$__GCForceHIDEventParser._physicalMax
+ OBJC_IVAR_$__GCForceHIDEventParser._physicalMin
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.157
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.157.cold.1
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.157.cold.2
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.157.cold.3
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.157.cold.4
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.157.cold.5
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.157.cold.6
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.175
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.175.cold.1
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.175.cold.2
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.175.cold.3
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.175.cold.4
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.175.cold.5
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.175.cold.6
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.cold.1
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.cold.2
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.cold.3
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.cold.4
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.cold.5
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.cold.6
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.cold.7
+ __105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke.cold.8
+ ___105+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:forClient:]_block_invoke
+ ___44-[_GCLegacyDeviceSession orderedControllers]_block_invoke
+ ___48-[_GCDevicePhysicalInputFacade debugDescription]_block_invoke
+ ___48-[_GCDevicePhysicalInputFacade debugDescription]_block_invoke_2
+ ___65-[_GCDevicePhysicalInputComponent(PubSub) handleCollectionEvent:]_block_invoke_2
+ ___block_descriptor_32_e39_q24?0"GCController"8"GCController"16l
+ ___block_descriptor_32_e63_q24?0"<GCPhysicalInputElement>"8"<GCPhysicalInputElement>"16l
+ ___block_descriptor_40_e8_32o_e25_v32?0"NSString"8Q16^B24ls32l8
+ __block_literal_global.157
+ __block_literal_global.227
+ _objc_msgSend$axes
+ _objc_msgSend$compare:options:
+ _objc_msgSend$elementEnumerator
+ _objc_msgSend$enableEventBufferingPreviewForNIS
+ _objc_msgSend$enableInputEventBufferingPreview
+ _objc_msgSend$enumerateObjectsUsingBlock:
+ _objc_msgSend$forceMaxExtent
+ _objc_msgSend$forceMinExtent
+ _objc_msgSend$orderedControllers
+ _objc_msgSend$orderedMice
+ _objc_msgSend$orderedSpatialAccessories
+ _objc_msgSend$orderedStyli
+ _objc_msgSend$parseForceForKey:normlaizedWithMinimumValue:maxiumumValue:
+ _objc_msgSend$peekTransaction
+ _objc_msgSend$physicalExtents
+ _objc_msgSend$setEnableEventBufferingPreviewForNIS:
+ _objc_msgSend$setEnableInputEventBufferingPreview:
+ _objc_msgSend$setForceMaxExtent:
+ _objc_msgSend$setForceMinExtent:
+ _objc_msgSend$switches
- +[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]
- -[GCDeviceCollection orderedCollection]
- -[_GCDevicePhysicalInputButtonElement debugDescription]
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.157
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.157.cold.1
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.157.cold.2
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.157.cold.3
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.157.cold.4
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.157.cold.5
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.157.cold.6
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.169
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.169.cold.1
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.169.cold.2
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.169.cold.3
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.169.cold.4
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.169.cold.5
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.169.cold.6
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.cold.1
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.cold.2
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.cold.3
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.cold.4
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.cold.5
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.cold.6
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.cold.7
- __95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke.cold.8
- ___39-[GCDeviceCollection orderedCollection]_block_invoke
- ___95+[_GCSpatialDeviceProfile logicalDevice:makeControllerInputDescriptionWithIdentifier:bindings:]_block_invoke
- ___block_descriptor_32_e11_q24?0816l
- _objc_msgSend$parseForceForKey:

```

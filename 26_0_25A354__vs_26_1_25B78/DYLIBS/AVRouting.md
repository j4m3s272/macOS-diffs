## AVRouting

> `/System/Library/Frameworks/AVRouting.framework/Versions/A/AVRouting`

```diff

-270.76.5.1.0
-  __TEXT.__text: 0x4da64
+300.10.1.0.0
+  __TEXT.__text: 0x4f248
   __TEXT.__auth_stubs: 0x970
-  __TEXT.__objc_methlist: 0x6318
+  __TEXT.__objc_methlist: 0x6408
   __TEXT.__const: 0x128
-  __TEXT.__cstring: 0x8ef1
-  __TEXT.__oslogstring: 0x5638
-  __TEXT.__gcc_except_tab: 0x540
-  __TEXT.__unwind_info: 0x1698
-  __TEXT.__objc_classname: 0x1654
-  __TEXT.__objc_methname: 0x90eb
-  __TEXT.__objc_methtype: 0x2a27
-  __TEXT.__objc_stubs: 0x60a0
+  __TEXT.__cstring: 0x91ed
+  __TEXT.__oslogstring: 0x590b
+  __TEXT.__gcc_except_tab: 0x534
+  __TEXT.__unwind_info: 0x16e8
+  __TEXT.__objc_classname: 0x1652
+  __TEXT.__objc_methname: 0x92a7
+  __TEXT.__objc_methtype: 0x2a83
+  __TEXT.__objc_stubs: 0x6200
   __DATA_CONST.__got: 0xfd8
-  __DATA_CONST.__const: 0x6f0
+  __DATA_CONST.__const: 0x700
   __DATA_CONST.__objc_classlist: 0x3c0
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0xf8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1e88
+  __DATA_CONST.__objc_selrefs: 0x1ee8
   __DATA_CONST.__objc_superrefs: 0x2c8
   __AUTH_CONST.__auth_got: 0x4c8
-  __AUTH_CONST.__const: 0xe10
-  __AUTH_CONST.__cfstring: 0x3ec0
-  __AUTH_CONST.__objc_const: 0xb6c0
+  __AUTH_CONST.__const: 0xe40
+  __AUTH_CONST.__cfstring: 0x3f20
+  __AUTH_CONST.__objc_const: 0xb7a8
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH.__objc_data: 0x14a0
-  __DATA.__objc_ivar: 0x518
+  __DATA.__objc_ivar: 0x524
   __DATA.__data: 0xbd0
-  __DATA.__bss: 0xb0
-  __DATA.__common: 0xa0
+  __DATA.__bss: 0x98
+  __DATA.__common: 0x80
   __DATA_DIRTY.__objc_data: 0x10e0
-  __DATA_DIRTY.__common: 0x100
-  __DATA_DIRTY.__bss: 0xa0
+  __DATA_DIRTY.__common: 0x120
+  __DATA_DIRTY.__bss: 0xb8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics
   - /System/Library/Frameworks/CoreMedia.framework/Versions/A/CoreMedia

   - /System/Library/Frameworks/MediaToolbox.framework/Versions/A/MediaToolbox
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/Frameworks/UniformTypeIdentifiers.framework/Versions/A/UniformTypeIdentifiers
+  - /System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils
   - /System/Library/PrivateFrameworks/MediaExperience.framework/Versions/A/MediaExperience
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 48873CF3-05B7-3127-A7A0-6A45506F8989
-  Functions: 2138
-  Symbols:   5314
+  UUID: 3EB800BE-0C77-3E5E-92E2-9A8415DADAE3
+  Functions: 2169
+  Symbols:   5362
   CStrings:  0
 
Symbols:
+ -[AVFigRouteDiscovererInputDeviceDiscoverySessionImpl inputDeviceDiscoverySessionFastDiscoveryDidChange:]
+ -[AVFigRouteDiscovererOutputDeviceDiscoverySessionImpl outputDeviceDiscoverySessionFastDiscoveryDidChange:]
+ -[AVFigRoutingContextInputContextImpl _canSetMainVolumeDidChangeForRoutingContextWithID:]
+ -[AVFigRoutingContextInputContextImpl _mainVolumeDidChangeForRoutingContextWithID:]
+ -[AVFigRoutingContextInputContextImpl canSetInputGain]
+ -[AVFigRoutingContextInputContextImpl canSetInputGain].cold.1
+ -[AVFigRoutingContextInputContextImpl canSetInputGain].cold.2
+ -[AVFigRoutingContextInputContextImpl initWithFigRoutingContext:routingContextReplacementBlock:volumeController:]
+ -[AVFigRoutingContextInputContextImpl inputGain]
+ -[AVFigRoutingContextInputContextImpl inputGain].cold.1
+ -[AVFigRoutingContextInputContextImpl inputGain].cold.2
+ -[AVFigRoutingContextInputContextImpl setInputGain:error:]
+ -[AVFigRoutingContextInputContextImpl setInputGain:error:].cold.1
+ -[AVInputContext canSetInputGain]
+ -[AVInputContext inputContextImplDidChangeCanSetInputGain:]
+ -[AVInputContext inputContextImplDidChangeInputGain:]
+ -[AVInputContext inputGain]
+ -[AVInputContext setInputGain:error:]
+ -[AVInputDeviceDiscoverySession fastDiscoveryEnabled]
+ -[AVInputDeviceDiscoverySession setFastDiscoveryEnabled:]
+ -[AVOutputDeviceDiscoverySession fastDiscoveryEnabled]
+ -[AVOutputDeviceDiscoverySession setFastDiscoveryEnabled:]
+ GCC_except_table21
+ GCC_except_table24
+ GCC_except_table29
+ GCC_except_table44
+ GCC_except_table53
+ OBJC_IVAR_$_AVFigRoutingContextInputContextImpl._volumeController
+ OBJC_IVAR_$_AVInputDeviceDiscoverySessionInternal.fastDiscoveryEnabled
+ OBJC_IVAR_$_AVOutputDeviceDiscoverySessionInternal.fastDiscoveryEnabled
+ _AVFigVolumeControllerCanSetMainVolumeDidChange
+ _AVFigVolumeControllerMainVolumeDidChange
+ _AVInputContextCanSetInputGainDidChangeNotification
+ _AVInputContextInputGainDidChangeNotification
+ ___53-[AVInputDeviceDiscoverySession fastDiscoveryEnabled]_block_invoke
+ ___54-[AVOutputDeviceDiscoverySession fastDiscoveryEnabled]_block_invoke
+ ___57-[AVInputDeviceDiscoverySession setFastDiscoveryEnabled:]_block_invoke
+ ___58-[AVOutputDeviceDiscoverySession setFastDiscoveryEnabled:]_block_invoke
+ ___block_descriptor_48_e8_32o40w_e5_v8?0l
+ ___block_descriptor_56_e8_32o40r48w_e5_v8?0l
+ ___copy_helper_block_e8_32o40r48w
+ ___destroy_helper_block_e8_32o40r48w
+ __block_literal_global.139
+ _objc_msgSend$_canSetMainVolumeDidChangeForRoutingContextWithID:
+ _objc_msgSend$_mainVolumeDidChangeForRoutingContextWithID:
+ _objc_msgSend$canSetInputGain
+ _objc_msgSend$fastDiscoveryEnabled
+ _objc_msgSend$initWithFigRoutingContext:routingContextReplacementBlock:volumeController:
+ _objc_msgSend$inputContextImplDidChangeCanSetInputGain:
+ _objc_msgSend$inputContextImplDidChangeInputGain:
+ _objc_msgSend$inputDeviceDiscoverySessionFastDiscoveryDidChange:
+ _objc_msgSend$inputGain
+ _objc_msgSend$outputDeviceDiscoverySessionFastDiscoveryDidChange:
+ _objc_msgSend$setInputGain:error:
- -[AVFigRoutingContextInputContextImpl initWithFigRoutingContext:routingContextReplacementBlock:]
- GCC_except_table32
- GCC_except_table40
- GCC_except_table46
- GCC_except_table48
- ___block_descriptor_56_e8_32o40o48w_e5_v8?0l
- __block_literal_global.136

```

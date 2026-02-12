## AVConference

> `/System/Library/PrivateFrameworks/AVConference.framework/Versions/A/AVConference`

```diff

-2175.14.1.0.0
-  __TEXT.__text: 0x788a68
-  __TEXT.__auth_stubs: 0x5490
-  __TEXT.__objc_methlist: 0x35140
-  __TEXT.__const: 0x185f0
-  __TEXT.__cstring: 0x8c136
-  __TEXT.__oslogstring: 0x1143cd
-  __TEXT.__gcc_except_tab: 0x2e44
+2180.4.5.2.0
+  __TEXT.__text: 0x789df4
+  __TEXT.__auth_stubs: 0x54a0
+  __TEXT.__objc_methlist: 0x35198
+  __TEXT.__const: 0x18600
+  __TEXT.__cstring: 0x8c231
+  __TEXT.__oslogstring: 0x1147eb
+  __TEXT.__gcc_except_tab: 0x2ecc
   __TEXT.__ustring: 0x2d4
-  __TEXT.__unwind_info: 0x10848
-  __TEXT.__objc_classname: 0x4e9a
-  __TEXT.__objc_methname: 0x7c2cf
-  __TEXT.__objc_methtype: 0x27ec5
-  __TEXT.__objc_stubs: 0x4d240
+  __TEXT.__unwind_info: 0x10858
+  __TEXT.__objc_classname: 0x4ebf
+  __TEXT.__objc_methname: 0x7c3c0
+  __TEXT.__objc_methtype: 0x27ef6
+  __TEXT.__objc_stubs: 0x4d2c0
   __DATA_CONST.__got: 0x1650
   __DATA_CONST.__const: 0x3638
-  __DATA_CONST.__objc_classlist: 0x12d8
+  __DATA_CONST.__objc_classlist: 0x12e0
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x490
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x16300
+  __DATA_CONST.__objc_selrefs: 0x16330
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x10c8
   __DATA_CONST.__objc_arraydata: 0x25e0
-  __AUTH_CONST.__auth_got: 0x2a60
-  __AUTH_CONST.__auth_ptr: 0xd8
-  __AUTH_CONST.__const: 0x7b18
-  __AUTH_CONST.__cfstring: 0x259e0
-  __AUTH_CONST.__objc_const: 0x63010
+  __AUTH_CONST.__auth_got: 0x2a68
+  __AUTH_CONST.__auth_ptr: 0x148
+  __AUTH_CONST.__const: 0x7b48
+  __AUTH_CONST.__cfstring: 0x25a00
+  __AUTH_CONST.__objc_const: 0x63170
   __AUTH_CONST.__objc_intobj: 0x44a0
   __AUTH_CONST.__objc_arrayobj: 0x1b18
   __AUTH_CONST.__objc_floatobj: 0x30
   __AUTH_CONST.__objc_doubleobj: 0x180
   __AUTH_CONST.__objc_dictobj: 0x2d0
-  __AUTH.__objc_data: 0xe60
+  __AUTH.__objc_data: 0xeb0
   __AUTH.__data: 0x8
-  __DATA.__objc_ivar: 0x6c44
+  __DATA.__objc_ivar: 0x6c58
   __DATA.__data: 0x7940
   __DATA.__bss: 0x948
   __DATA.__common: 0x9

   - /usr/lib/libspindump.dylib
   - /usr/lib/libtailspin.dylib
   - /usr/lib/libz.1.dylib
-  UUID: D6AC69F2-2198-39B2-92FE-4944A2A422DE
-  Functions: 31467
-  Symbols:   61570
+  UUID: 7642A99D-3706-30FF-8BC6-F36ABC82A3DA
+  Functions: 31476
+  Symbols:   61604
   CStrings:  0
 
Symbols:
+ -[VCAudioInjector loadSamplesFromTrackOutput:audioConverter:audioBuffer:assetReader:]
+ -[VCAudioInjector loadSamplesFromTrackOutput:audioConverter:audioBuffer:assetReader:].cold.1
+ -[VCDatagramChannelIDS executeSafeBlock:]
+ -[VCDatagramChannelIDS executeSafeBlock:].cold.1
+ -[VCSession updateL4SModeWithNewPrimaryConnection:]
+ -[VCSession updateL4SModeWithNewPrimaryConnection:].cold.1
+ -[VCSession updateL4SModeWithNewPrimaryConnection:].cold.2
+ -[VCVirtualAVCaptureDeviceFormat figCaptureSourceVideoFormat]
+ -[VCVirtualFigCaptureSourceVideoFormat dimensions]
+ -[VCVirtualFigCaptureSourceVideoFormat format]
+ -[VCVirtualFigCaptureSourceVideoFormat setDimensions:]
+ -[VCVirtualFigCaptureSourceVideoFormat setFormat:]
+ GCC_except_table214
+ OBJC_IVAR_$_VCSession._previousECNEnabled
+ OBJC_IVAR_$_VCSession._previousECNLinkType
+ OBJC_IVAR_$_VCVirtualAVCaptureDeviceFormat._figSourceFormat
+ OBJC_IVAR_$_VCVirtualFigCaptureSourceVideoFormat._dimensions
+ OBJC_IVAR_$_VCVirtualFigCaptureSourceVideoFormat._format
+ _OBJC_CLASS_$_VCVirtualFigCaptureSourceVideoFormat
+ _OBJC_METACLASS_$_VCVirtualFigCaptureSourceVideoFormat
+ __OBJC_$_INSTANCE_METHODS_VCVirtualFigCaptureSourceVideoFormat
+ __OBJC_$_INSTANCE_VARIABLES_VCVirtualFigCaptureSourceVideoFormat
+ __OBJC_$_PROP_LIST_VCVirtualFigCaptureSourceVideoFormat
+ __OBJC_CLASS_RO_$_VCVirtualFigCaptureSourceVideoFormat
+ __OBJC_METACLASS_RO_$_VCVirtualFigCaptureSourceVideoFormat
+ ___VTP_HandleReceiveForNWConnection_block_invoke.83
+ ____VTP_SendOnePacketWithDatagramChannel_block_invoke
+ ___block_descriptor_74_e8_32o40r_e5_v8?0l
+ __block_literal_global.89
+ _nw_interface_get_l4s_mode
+ _objc_msgSend$executeSafeBlock:
+ _objc_msgSend$loadSamplesFromTrackOutput:audioConverter:audioBuffer:assetReader:
+ _objc_msgSend$setDimensions:
+ _objc_msgSend$setFormat:
+ _objc_msgSend$updateL4SModeWithNewPrimaryConnection:
- -[VCAudioInjector loadSamplesFromTrackOutput:audioConverter:audioBuffer:]
- GCC_except_table213
- ___VTP_HandleReceiveForNWConnection_block_invoke.82
- _objc_msgSend$loadSamplesFromTrackOutput:audioConverter:audioBuffer:

```

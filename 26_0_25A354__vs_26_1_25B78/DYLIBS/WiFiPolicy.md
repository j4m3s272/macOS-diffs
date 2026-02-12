## WiFiPolicy

> `/System/Library/PrivateFrameworks/WiFiPolicy.framework/Versions/A/WiFiPolicy`

```diff

-1025.61.0.0.0
-  __TEXT.__text: 0xca6bc
-  __TEXT.__auth_stubs: 0x1320
-  __TEXT.__objc_methlist: 0x116d0
+1030.4.0.0.0
+  __TEXT.__text: 0xcaa90
+  __TEXT.__auth_stubs: 0x1330
+  __TEXT.__objc_methlist: 0x11700
   __TEXT.__const: 0x638
-  __TEXT.__cstring: 0x1c5ee
-  __TEXT.__oslogstring: 0x37da
+  __TEXT.__cstring: 0x1c66f
+  __TEXT.__oslogstring: 0x385e
   __TEXT.__gcc_except_tab: 0x1840
   __TEXT.__unwind_info: 0x21e8
   __TEXT.__objc_classname: 0x1405
-  __TEXT.__objc_methname: 0x32923
+  __TEXT.__objc_methname: 0x3297e
   __TEXT.__objc_methtype: 0x3ba0
-  __TEXT.__objc_stubs: 0x18560
+  __TEXT.__objc_stubs: 0x185a0
   __DATA_CONST.__got: 0xa18
   __DATA_CONST.__const: 0xbd0
   __DATA_CONST.__objc_classlist: 0x530
   __DATA_CONST.__objc_catlist: 0x58
   __DATA_CONST.__objc_protolist: 0x100
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x9990
+  __DATA_CONST.__objc_selrefs: 0x99a0
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x438
   __DATA_CONST.__objc_arraydata: 0xac0
-  __AUTH_CONST.__auth_got: 0x9a8
+  __AUTH_CONST.__auth_got: 0x9b0
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x1db0
-  __AUTH_CONST.__cfstring: 0x190e0
-  __AUTH_CONST.__objc_const: 0x21770
+  __AUTH_CONST.__const: 0x1d50
+  __AUTH_CONST.__cfstring: 0x19140
+  __AUTH_CONST.__objc_const: 0x217d0
   __AUTH_CONST.__objc_intobj: 0x1848
   __AUTH_CONST.__objc_arrayobj: 0x3a8
   __AUTH_CONST.__objc_dictobj: 0xf0
   __AUTH_CONST.__objc_doubleobj: 0x20
-  __AUTH.__objc_data: 0x7d0
-  __DATA.__objc_ivar: 0x2150
+  __AUTH.__objc_data: 0x7a8
+  __DATA.__objc_ivar: 0x2158
   __DATA.__data: 0x1bc0
   __DATA.__bss: 0x2a
-  __DATA_DIRTY.__objc_data: 0x2c10
+  __DATA_DIRTY.__objc_data: 0x2c38
   __DATA_DIRTY.__data: 0x8
   __DATA_DIRTY.__bss: 0x27b
   __DATA_DIRTY.__common: 0x20

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 7DC0E7F5-5CFA-3E51-88C2-E1CC5E7ED5E4
-  Functions: 6175
-  Symbols:   13884
+  UUID: D41F2DD2-1F2B-35AE-9B6C-23F115F061D9
+  Functions: 6181
+  Symbols:   13893
   CStrings:  0
 
Symbols:
+ -[WiFiDiagnosticReporter isWiFiABCSignatureUnblocked:]
+ -[WiFiUsageNetworkDetails assertiveTdDisabled]
+ -[WiFiUsageNetworkDetails setAssertiveTdDisabled:]
+ -[WiFiUsagePoorLinkSession assertiveTdDisabled]
+ -[WiFiUsagePoorLinkSession setAssertiveTdDisabled:]
+ GCC_except_table25
+ GCC_except_table31
+ GCC_except_table51
+ GCC_except_table55
+ GCC_except_table67
+ GCC_except_table71
+ GCC_except_table75
+ OBJC_IVAR_$_WiFiUsageNetworkDetails._assertiveTdDisabled
+ OBJC_IVAR_$_WiFiUsagePoorLinkSession._assertiveTdDisabled
+ __30-[WFMeasure dispatchPingTest:]_block_invoke.426
+ __43-[WFMeasure dispatchSiriTest:trafficClass:]_block_invoke.465
+ __43-[WFMeasure dispatchSiriTest:trafficClass:]_block_invoke_2.469
+ __43-[WFMeasure dispatchSiriTest:trafficClass:]_block_invoke_3.473
+ ___24-[WiFiSoftError dealloc]_block_invoke
+ __block_literal_global.43
+ __os_log_debug_impl
+ _objc_msgSend$assertiveTdDisabled
+ _objc_msgSend$isWiFiABCSignatureUnblocked:
- -[WiFiDiagnosticReporter SubmitDiagnosticSignatureLazy]
- GCC_except_table44
- GCC_except_table47
- GCC_except_table50
- GCC_except_table57
- GCC_except_table69
- GCC_except_table73
- GCC_except_table77
- __30-[WFMeasure dispatchPingTest:]_block_invoke.428
- __43-[WFMeasure dispatchSiriTest:trafficClass:]_block_invoke.467
- __43-[WFMeasure dispatchSiriTest:trafficClass:]_block_invoke_2.471
- __43-[WFMeasure dispatchSiriTest:trafficClass:]_block_invoke_3.475
- ___block_descriptor_49_e8_32s40w_e34_v24?0"NSDictionary"8"NSArray"16l
- ___block_descriptor_49_e8_32s40w_e37_v24?0"NPTMetricResult"8"NSError"16l
- __block_literal_global.34

```

## MetricMeasurement

> `/System/Library/PrivateFrameworks/MetricMeasurement.framework/Versions/A/MetricMeasurement`

```diff

-294.80.3.0.0
-  __TEXT.__text: 0x1ee5c
-  __TEXT.__auth_stubs: 0x790
-  __TEXT.__objc_methlist: 0x2724
+297.100.11.0.0
+  __TEXT.__text: 0x1f600
+  __TEXT.__auth_stubs: 0x780
+  __TEXT.__objc_methlist: 0x2864
   __TEXT.__const: 0x268
-  __TEXT.__cstring: 0x2557
-  __TEXT.__gcc_except_tab: 0x5f0
-  __TEXT.__oslogstring: 0x800
+  __TEXT.__cstring: 0x261f
+  __TEXT.__oslogstring: 0x861
+  __TEXT.__gcc_except_tab: 0x61c
   __TEXT.__ustring: 0x34
-  __TEXT.__unwind_info: 0x928
+  __TEXT.__unwind_info: 0x9a0
   __TEXT.__eh_frame: 0x130
-  __TEXT.__objc_classname: 0x590
-  __TEXT.__objc_methname: 0x484b
-  __TEXT.__objc_methtype: 0xfcc
-  __TEXT.__objc_stubs: 0x3fe0
-  __DATA_CONST.__got: 0x298
-  __DATA_CONST.__const: 0x198
-  __DATA_CONST.__objc_classlist: 0x160
+  __TEXT.__objc_classname: 0x5c1
+  __TEXT.__objc_methname: 0x4a76
+  __TEXT.__objc_methtype: 0x105f
+  __TEXT.__objc_stubs: 0x4040
+  __DATA_CONST.__got: 0x2b0
+  __DATA_CONST.__const: 0x1a0
+  __DATA_CONST.__objc_classlist: 0x178
   __DATA_CONST.__objc_nlclslist: 0x8
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0xa8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x14c8
+  __DATA_CONST.__objc_selrefs: 0x1530
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x100
-  __AUTH_CONST.__auth_got: 0x3d8
+  __DATA_CONST.__objc_superrefs: 0x108
+  __AUTH_CONST.__auth_got: 0x3d0
   __AUTH_CONST.__auth_ptr: 0x10
   __AUTH_CONST.__const: 0x680
-  __AUTH_CONST.__cfstring: 0x2460
-  __AUTH_CONST.__objc_const: 0x56a8
+  __AUTH_CONST.__cfstring: 0x25c0
+  __AUTH_CONST.__objc_const: 0x59a0
   __AUTH_CONST.__objc_intobj: 0xa8
-  __AUTH.__objc_data: 0xd70
-  __DATA.__objc_ivar: 0x164
+  __AUTH.__objc_data: 0xe60
+  __DATA.__objc_ivar: 0x168
   __DATA.__data: 0x7e0
   __DATA.__bss: 0x2d8
   __DATA_DIRTY.__objc_data: 0x50

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libpmsample.dylib
   - /usr/lib/libsysmon.dylib
-  UUID: E844ACB2-382C-363B-8359-632D43FCAC32
-  Functions: 857
-  Symbols:   2309
+  UUID: F80D0524-4D63-3F53-AFCD-C661FF4389C1
+  Functions: 890
+  Symbols:   2372
   CStrings:  0
 
Symbols:
+ +[MXMEnergyMetric currentProcess]
+ +[MXMEnergySampleTag aneEnergyProcess]
+ +[MXMEnergySampleTag bytesReadProcess]
+ +[MXMEnergySampleTag bytesWrittenProcess]
+ +[MXMEnergySampleTag cpuEnergyProcess]
+ +[MXMEnergySampleTag cpuInstructionsProcess]
+ +[MXMEnergySampleTag energy]
+ +[MXMEnergySampleTag gpuEnergyProcess]
+ +[MXMUnitEnergy baseUnit]
+ +[MXMUnitEnergy nanojoules]
+ -[MXMEnergyMetric .cxx_destruct]
+ -[MXMEnergyMetric _shouldAlwaysWrapInProxy]
+ -[MXMEnergyMetric _shouldConstructProbe]
+ -[MXMEnergyMetric didStopAtContinuousTime:absoluteTime:stopDate:]
+ -[MXMEnergyMetric harvestData:error:]
+ -[MXMEnergyMetric initWithIdentifier:filter:]
+ -[MXMEnergyMetric initWithProcessNames:]
+ -[MXMEnergyMetric prepareWithOptions:error:]
+ -[MXMEnergyMetric processNames]
+ -[MXMEnergyMetric willStartAtEstimatedTime:]
+ -[MXMInstrument measureAutomatically:options:block:].cold.8
+ -[MXMProxyServiceManager _setupMetricMonitorWithProxyMetric:processNames:response:]
+ GCC_except_table16
+ GCC_except_table20
+ GCC_except_table26
+ GCC_except_table28
+ GCC_except_table30
+ GCC_except_table32
+ OBJC_IVAR_$_MXMEnergyMetric._collectedData
+ _MXMEnergyMetricIdentifier
+ _OBJC_CLASS_$_MXMEnergyMetric
+ _OBJC_CLASS_$_MXMEnergySampleTag
+ _OBJC_CLASS_$_MXMUnitEnergy
+ _OBJC_METACLASS_$_MXMEnergyMetric
+ _OBJC_METACLASS_$_MXMEnergySampleTag
+ _OBJC_METACLASS_$_MXMUnitEnergy
+ _OUTLINED_FUNCTION_4
+ _OUTLINED_FUNCTION_5
+ __OBJC_$_CLASS_METHODS_MXMEnergyMetric
+ __OBJC_$_CLASS_METHODS_MXMEnergySampleTag
+ __OBJC_$_CLASS_METHODS_MXMUnitEnergy
+ __OBJC_$_CLASS_PROP_LIST_MXMEnergyMetric
+ __OBJC_$_CLASS_PROP_LIST_MXMEnergySampleTag
+ __OBJC_$_CLASS_PROP_LIST_MXMUnitEnergy
+ __OBJC_$_INSTANCE_METHODS_MXMEnergyMetric
+ __OBJC_$_INSTANCE_VARIABLES_MXMEnergyMetric
+ __OBJC_$_PROP_LIST_MXMEnergyMetric
+ __OBJC_CLASS_RO_$_MXMEnergyMetric
+ __OBJC_CLASS_RO_$_MXMEnergySampleTag
+ __OBJC_CLASS_RO_$_MXMUnitEnergy
+ __OBJC_METACLASS_RO_$_MXMEnergyMetric
+ __OBJC_METACLASS_RO_$_MXMEnergySampleTag
+ __OBJC_METACLASS_RO_$_MXMUnitEnergy
+ __block_literal_global.278
+ __block_literal_global.80
+ _objc_msgSend$energy
+ _objc_msgSend$initWithProcessNames:
+ _objc_msgSend$stringWithUTF8String:
- GCC_except_table15
- GCC_except_table19
- GCC_except_table23
- GCC_except_table25
- GCC_except_table27
- GCC_except_table29
- GCC_except_table31
- __block_literal_global.275
- __block_literal_global.75
- _objc_retainAutoreleaseReturnValue

```

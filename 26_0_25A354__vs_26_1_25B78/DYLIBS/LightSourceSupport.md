## LightSourceSupport

> `/System/Library/PrivateFrameworks/LightSourceSupport.framework/Versions/A/LightSourceSupport`

```diff

-7.0.83.0.0
-  __TEXT.__text: 0xf8e8
+7.1.4.0.0
+  __TEXT.__text: 0xfce4
   __TEXT.__auth_stubs: 0x660
   __TEXT.__objc_methlist: 0xb94
   __TEXT.__const: 0xc8
-  __TEXT.__cstring: 0xb72
-  __TEXT.__oslogstring: 0x7e2
+  __TEXT.__cstring: 0xb5b
+  __TEXT.__oslogstring: 0x863
   __TEXT.__gcc_except_tab: 0x46c
-  __TEXT.__unwind_info: 0x620
+  __TEXT.__unwind_info: 0x628
   __TEXT.__objc_classname: 0x2d5
-  __TEXT.__objc_methname: 0x1602
-  __TEXT.__objc_methtype: 0x83e
+  __TEXT.__objc_methname: 0x1638
+  __TEXT.__objc_methtype: 0x841
   __TEXT.__objc_stubs: 0x1000
   __DATA_CONST.__got: 0x150
-  __DATA_CONST.__const: 0x178
+  __DATA_CONST.__const: 0x180
   __DATA_CONST.__objc_classlist: 0xf0
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x38

   __AUTH_CONST.__auth_got: 0x348
   __AUTH_CONST.__auth_ptr: 0x10
   __AUTH_CONST.__const: 0x5f0
-  __AUTH_CONST.__cfstring: 0x640
-  __AUTH_CONST.__objc_const: 0x3000
+  __AUTH_CONST.__cfstring: 0x660
+  __AUTH_CONST.__objc_const: 0x3060
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH_CONST.__objc_doubleobj: 0x120
+  __AUTH_CONST.__objc_doubleobj: 0x130
   __AUTH_CONST.__objc_intobj: 0x18
-  __AUTH.__objc_data: 0x2d0
+  __AUTH.__objc_data: 0x190
   __AUTH.__thread_vars: 0x30
   __AUTH.__thread_bss: 0x38
-  __DATA.__objc_ivar: 0x260
+  __DATA.__objc_ivar: 0x26c
   __DATA.__data: 0x2a8
-  __DATA_DIRTY.__objc_data: 0x690
+  __DATA_DIRTY.__objc_data: 0x7d0
   __DATA_DIRTY.__bss: 0x188
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreMotion.framework/Versions/A/CoreMotion

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 2C4D5D55-A9C6-3EDB-8025-21FFAE141D5B
-  Functions: 422
-  Symbols:   1285
+  UUID: CA04FDF1-D10A-3725-B647-30E992693AD1
+  Functions: 425
+  Symbols:   1294
   CStrings:  0
 
Symbols:
+ -[LSSCAParamsDictionary count]
+ -[LSSCAParamsDictionary initWithObjects:forKeys:count:]
+ -[LSSCAParamsDictionary keyEnumerator]
+ -[LSSCAParamsDictionary objectForKey:]
+ -[LSSCAParamsDictionary params]
+ -[LSSCAParamsDictionary setParams:]
+ -[LSSCAService setLightForDynamicDisplays:].cold.3
+ -[LSSMotionBasedProvider _updateLight:motionLevel:activateLevel:deactivateLevel:timestamp:]
+ -[LSSMotionBasedProvider _updateReference:motionLevel:activateLevel:deactivateLevel:]
+ LSSLightDirectionFromTimeInInterval.cold.2
+ LSSLightDirectionFromTimeInInterval.cold.3
+ LSSLightDirectionFromTimeInInterval.cold.4
+ LSSLogMotionBasedLightService.cold.1
+ OBJC_IVAR_$_LSSCAParamsDictionary._params
+ OBJC_IVAR_$_LSSCAService._actualUpdateCount
+ OBJC_IVAR_$_LSSCAService._requestedUpdateCount
+ OBJC_IVAR_$_LSSMotionBasedProvider._motionIsLow
+ _LSSCAParamsAlmostEqual
+ _LSSCAParamsMake
+ _LSSLogMotionBasedLightService
+ _LSSSettingsMotionLightFullQualityThreshold
+ _OBJC_CLASS_$_LSSCAParamsDictionary
+ _OBJC_METACLASS_$_LSSCAParamsDictionary
+ __63-[LSSCAService observeValueForKeyPath:ofObject:change:context:]_block_invoke.22
+ __OBJC_$_INSTANCE_METHODS_LSSCAParamsDictionary
+ __OBJC_$_INSTANCE_VARIABLES_LSSCAParamsDictionary
+ __OBJC_$_PROP_LIST_LSSCAParamsDictionary
+ __OBJC_CLASS_RO_$_LSSCAParamsDictionary
+ __OBJC_METACLASS_RO_$_LSSCAParamsDictionary
+ __block_literal_global.161
+ __block_literal_global.170
+ __block_literal_global.172
- -[LSSMotionBasedProvider _updateLight:motionLevel:timestamp:]
- -[LSSMotionBasedProvider _updateReference:motionLevel:]
- -[_LSSCAParamsDictionary count]
- -[_LSSCAParamsDictionary initWithObjects:forKeys:count:]
- -[_LSSCAParamsDictionary keyEnumerator]
- -[_LSSCAParamsDictionary objectForKey:]
- -[_LSSCAParamsDictionary params]
- -[_LSSCAParamsDictionary setParams:]
- GCC_except_table6
- LSSLightDirectionInterp.cold.1
- LSSLightDirectionInterp.cold.2
- OBJC_IVAR_$__LSSCAParamsDictionary._params
- _LSSLightDirectionInterp
- _OBJC_CLASS_$__LSSCAParamsDictionary
- _OBJC_METACLASS_$__LSSCAParamsDictionary
- __49-[LSSMotionBasedProvider initWithQueue:delegate:]_block_invoke.cold.3
- __63-[LSSCAService observeValueForKeyPath:ofObject:change:context:]_block_invoke.38
- __OBJC_$_INSTANCE_METHODS__LSSCAParamsDictionary
- __OBJC_$_INSTANCE_VARIABLES__LSSCAParamsDictionary
- __OBJC_$_PROP_LIST__LSSCAParamsDictionary
- __OBJC_CLASS_RO_$__LSSCAParamsDictionary
- __OBJC_METACLASS_RO_$__LSSCAParamsDictionary
- __block_literal_global.156
- __block_literal_global.160
- __block_literal_global.167

```

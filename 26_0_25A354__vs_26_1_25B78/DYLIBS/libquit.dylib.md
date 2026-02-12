## libquit.dylib

> `/usr/lib/libquit.dylib`

```diff

-407.0.0.0.0
-  __TEXT.__text: 0x1678
-  __TEXT.__auth_stubs: 0x280
-  __TEXT.__const: 0x68
-  __TEXT.__oslogstring: 0x20a
+411.0.0.0.0
+  __TEXT.__text: 0x1fd4
+  __TEXT.__auth_stubs: 0x2d0
+  __TEXT.__const: 0x70
+  __TEXT.__oslogstring: 0x44a
   __TEXT.__cstring: 0x33
-  __TEXT.__unwind_info: 0xc0
+  __TEXT.__unwind_info: 0xc8
   __DATA_CONST.__got: 0x38
-  __DATA_CONST.__const: 0x160
-  __AUTH_CONST.__auth_got: 0x140
+  __DATA_CONST.__const: 0x120
+  __AUTH_CONST.__auth_got: 0x168
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x80
+  __AUTH_CONST.__const: 0xe0
   __DATA.__bss: 0x254
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics

   - /System/Library/PrivateFrameworks/CrashReporterSupport.framework/Versions/A/CrashReporterSupport
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libspindump.dylib
-  UUID: 81677F81-C554-3C08-A270-D4ED416E5366
-  Functions: 39
-  Symbols:   133
+  UUID: EE98C1A9-C7D0-3011-84AD-F82DF190F1D8
+  Functions: 51
+  Symbols:   161
   CStrings:  0
 
Symbols:
+ LQForceQuit.cold.3
+ LQReportHang.cold.1
+ LQReportHang.cold.2
+ LQReportHang.cold.3
+ LQReportPotentialHang.cold.3
+ LQReportPotentialHang.cold.4
+ _LQForceQuit.cold.1
+ _LQForceQuit.cold.2
+ _LQForceQuit.cold.3
+ _LQForceQuit.cold.4
+ _LQForceQuit.cold.5
+ _LQReportHang
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ __Block_copy
+ __Block_object_assign
+ __Block_object_dispose
+ __Block_release
+ __LQForceQuit
+ ___LQForceQuit_block_invoke.11.cold.1
+ ___LQForceQuit_block_invoke.11.cold.2
+ ___LQForceQuit_block_invoke.cold.6
+ ___LQForceQuit_block_invoke.cold.7
+ ___LQForceQuit_block_invoke.cold.8
+ ___LQForceQuit_block_invoke.cold.9
+ ___LQKill_block_invoke.20
+ ___LQKill_block_invoke.23
+ ___copy_helper_block_8_32b
+ ___destroy_helper_block_8_32b
+ __block_descriptor_tmp.15
+ __block_descriptor_tmp.16
+ __block_descriptor_tmp.21
+ __block_descriptor_tmp.24
+ __block_literal_global.18
+ __os_log_fault_impl
- ___LQKill_block_invoke.18
- ___LQKill_block_invoke.21
- __block_descriptor_tmp.13
- __block_descriptor_tmp.14
- __block_descriptor_tmp.17
- __block_descriptor_tmp.20
- __block_literal_global.16

```

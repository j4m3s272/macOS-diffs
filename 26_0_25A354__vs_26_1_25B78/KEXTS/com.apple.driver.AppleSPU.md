## com.apple.driver.AppleSPU

> `com.apple.driver.AppleSPU`

```diff

-1046.0.6.0.0
-  __TEXT.__cstring: 0x4c03
-  __TEXT.__os_log: 0x880
+1046.40.3.0.0
+  __TEXT.__cstring: 0x4c18
+  __TEXT.__os_log: 0x96a
   __TEXT.__const: 0x280
-  __TEXT_EXEC.__text: 0x44010
+  __TEXT_EXEC.__text: 0x444c4
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0x848
   __DATA.__common: 0x8d0
   __DATA.__bss: 0x560
-  __DATA_CONST.__auth_got: 0x5c0
-  __DATA_CONST.__got: 0x198
+  __DATA_CONST.__auth_got: 0x5c8
+  __DATA_CONST.__got: 0x1a0
   __DATA_CONST.__auth_ptr: 0x8
   __DATA_CONST.__mod_init_func: 0x158
   __DATA_CONST.__mod_term_func: 0x158
   __DATA_CONST.__const: 0x1fdb0
   __DATA_CONST.__kalloc_type: 0xdc0
   __DATA_CONST.__kalloc_var: 0x320
-  UUID: E39448E0-3F05-3E7C-B283-CE1625DFDD31
-  Functions: 2000
-  Symbols:   3191
+  UUID: B325C5B4-77EA-3BE7-A4AE-BFB222548E2E
+  Functions: 2007
+  Symbols:   3204
   CStrings:  0
 
Symbols:
+ __ZN22AppleSPUGrimaldiDriver21powerStateDidChangeToEmmP9IOService
+ __ZN22AppleSPUGrimaldiDriver22powerStateWillChangeToEmmP9IOService
+ __ZN22AppleSPUGrimaldiDriver24_audioCodecDriverMatchedEPvP9IOServiceP10IONotifier
+ __ZN22AppleSPUGrimaldiDriver25_waitForAudioCodecPowerOnEv
+ __ZN22AppleSPUGrimaldiDriver27_powerStateDidChangeToGatedEmmP9IOService
+ __ZN22AppleSPUGrimaldiDriver28_powerStateWillChangeToGatedEmmP9IOService
+ __ZN22AppleSPUGrimaldiDriver29_audioCodecDriverMatchedGatedEP9IOServiceP10IONotifier
+ __ZN9IOService24registerInterestedDriverEPS_
+ __ZZN22AppleSPUGrimaldiDriver25_waitForAudioCodecPowerOnEvE11_os_log_fmt
+ __ZZN22AppleSPUGrimaldiDriver25_waitForAudioCodecPowerOnEvE11_os_log_fmt_0
+ __ZZN22AppleSPUGrimaldiDriver25_waitForAudioCodecPowerOnEvE11_os_log_fmt_1
+ __ZZN22AppleSPUGrimaldiDriver25_waitForAudioCodecPowerOnEvE11_os_log_fmt_2
+ _gIOFirstMatchNotification

```

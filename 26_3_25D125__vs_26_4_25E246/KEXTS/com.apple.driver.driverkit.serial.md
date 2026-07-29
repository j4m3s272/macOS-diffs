## com.apple.driver.driverkit.serial

> `com.apple.driver.driverkit.serial`

```diff

-139.40.2.0.0
+145.100.3.0.0
   __TEXT.__const: 0x298
-  __TEXT.__cstring: 0x110
-  __TEXT_EXEC.__text: 0x604c
+  __TEXT.__cstring: 0x112
+  __TEXT_EXEC.__text: 0x61a8
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0xc8
   __DATA.__common: 0x60
-  __DATA_CONST.__auth_got: 0xe8
+  __DATA_CONST.__auth_got: 0xf8
   __DATA_CONST.__got: 0x50
   __DATA_CONST.__mod_init_func: 0x8
   __DATA_CONST.__mod_term_func: 0x8
   __DATA_CONST.__const: 0x1558
   __DATA_CONST.__kalloc_type: 0x80
-  UUID: 15DC855F-7FA1-3F06-AFAD-76A3DC5CD5AB
+  UUID: CD0FAC92-2F8B-37B7-ABEA-0E466651566A
   Functions: 130
-  Symbols:   531
+  Symbols:   533
   CStrings:  0
 
Symbols:
+ __ZN12IOUserSerial18txBusyTimerExpiredEP18IOTimerEventSource
+ __ZN12IOUserSerial19handleEventActivateEb
+ __ZN18IOTimerEventSource16timerEventSourceEjP8OSObjectPFvS1_PS_E
+ _clock_interval_to_absolutetime_interval
- __ZN12IOUserSerial16waitForTxToDrainEv
- __ZN12IOUserSerial19handleEventActivateEbb

```

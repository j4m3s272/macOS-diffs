## iCalendar

> `/System/Library/PrivateFrameworks/iCalendar.framework/Versions/A/iCalendar`

```diff

-1169.2.1.0.0
-  __TEXT.__text: 0x2e328
-  __TEXT.__auth_stubs: 0x610
-  __TEXT.__objc_methlist: 0x3914
+1169.4.3.0.0
+  __TEXT.__text: 0x2f014
+  __TEXT.__auth_stubs: 0x600
+  __TEXT.__objc_methlist: 0x3954
   __TEXT.__oslogstring: 0x4c9
   __TEXT.__const: 0x490
   __TEXT.__cstring: 0x2a0f
-  __TEXT.__gcc_except_tab: 0x214
-  __TEXT.__unwind_info: 0xc30
+  __TEXT.__gcc_except_tab: 0x200
+  __TEXT.__unwind_info: 0xc08
   __TEXT.__objc_classname: 0x69b
-  __TEXT.__objc_methname: 0x5aa2
+  __TEXT.__objc_methname: 0x5bad
   __TEXT.__objc_methtype: 0x8b5
-  __TEXT.__objc_stubs: 0x57c0
+  __TEXT.__objc_stubs: 0x5820
   __DATA_CONST.__got: 0x3a8
   __DATA_CONST.__const: 0x1628
   __DATA_CONST.__objc_classlist: 0x280
   __DATA_CONST.__objc_catlist: 0x48
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1fc0
+  __DATA_CONST.__objc_selrefs: 0x1fd8
   __DATA_CONST.__objc_superrefs: 0x180
   __DATA_CONST.__objc_arraydata: 0xb0
-  __AUTH_CONST.__auth_got: 0x318
+  __AUTH_CONST.__auth_got: 0x310
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0x390
   __AUTH_CONST.__cfstring: 0x5080

   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: 7104FC83-A9A2-311C-AB5A-5B1B0E78DB19
-  Functions: 1182
-  Symbols:   3086
+  UUID: 76882A30-DB4F-32EC-99E7-324AC9788F6F
+  Functions: 1198
+  Symbols:   3104
   CStrings:  0
 
Symbols:
+ -[ICSDateValue laterDate:]
+ -[ICSTimeZone(TimeZoneGeneration) lastTransitionDatesInBlocks:]
+ -[ICSTimeZone(TimeZoneGeneration) mostRecentTransitionDateFromRDateOf:onOrBeforeDate:]
+ -[ICSTimeZone(TimeZoneGeneration) mostRecentTransitionDateFromRRuleOf:onOrBeforeDate:]
+ -[ICSTimeZone(TimeZoneGeneration) mostRecentTransitionDateInBlock:lastTransitionDate:onOrBeforeDate:]
+ -[ICSTimeZone(TimeZoneGeneration) mostRecentTransitionDatesInBlocks:lastTransitionDates:onOrBeforeDate:]
+ -[ICSTimeZone(TimeZoneGeneration) relevantTimeZoneBlocks:fromDate:options:]
+ GCC_except_table22
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ _objc_msgSend$calendarWithIdentifier:
+ _objc_msgSend$lastTransitionDatesInBlocks:
+ _objc_msgSend$mostRecentTransitionDateFromRDateOf:onOrBeforeDate:
+ _objc_msgSend$mostRecentTransitionDateFromRRuleOf:onOrBeforeDate:
+ _objc_msgSend$mostRecentTransitionDateInBlock:lastTransitionDate:onOrBeforeDate:
+ _objc_msgSend$mostRecentTransitionDatesInBlocks:lastTransitionDates:onOrBeforeDate:
+ _objc_msgSend$relevantTimeZoneBlocks:fromDate:options:
- -[ICSTimeZone(TimeZoneGeneration) _previousDSTTransitionForDate:timezone:]
- GCC_except_table17
- _objc_msgSend$_previousDSTTransitionForDate:timezone:
- _objc_msgSend$isEqualToDate:
- _objc_msgSend$set
- _objc_msgSend$timeZone
- _objc_retainAutoreleaseReturnValue

```

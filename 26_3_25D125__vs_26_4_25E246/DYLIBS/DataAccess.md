## DataAccess

> `/System/Library/PrivateFrameworks/DataAccess.framework/Versions/A/DataAccess`

```diff

-2691.2.2.0.0
-  __TEXT.__text: 0x38108
-  __TEXT.__auth_stubs: 0xa40
+2691.4.6.0.0
+  __TEXT.__text: 0x39094
+  __TEXT.__auth_stubs: 0xa30
   __TEXT.__objc_methlist: 0x3afc
-  __TEXT.__const: 0x170
-  __TEXT.__gcc_except_tab: 0x176c
+  __TEXT.__const: 0x178
+  __TEXT.__gcc_except_tab: 0x1730
   __TEXT.__cstring: 0x2b4a
   __TEXT.__oslogstring: 0x435e
-  __TEXT.__unwind_info: 0xce0
+  __TEXT.__unwind_info: 0xec8
   __TEXT.__objc_classname: 0x633
-  __TEXT.__objc_methname: 0xa296
-  __TEXT.__objc_methtype: 0x1a7f
+  __TEXT.__objc_methname: 0xa2a4
+  __TEXT.__objc_methtype: 0x1a85
   __TEXT.__objc_stubs: 0x65c0
   __DATA_CONST.__got: 0x5a8
   __DATA_CONST.__const: 0x320

   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x130
   __DATA_CONST.__objc_arraydata: 0x8
-  __AUTH_CONST.__auth_got: 0x530
+  __AUTH_CONST.__auth_got: 0x528
   __AUTH_CONST.__const: 0xb50
   __AUTH_CONST.__cfstring: 0x2c00
   __AUTH_CONST.__objc_const: 0x5050

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 0ADB07B8-0066-3532-A2E1-5CE373B5C04B
-  Functions: 1343
-  Symbols:   3374
+  UUID: 73BA7F94-C3F7-3DB8-855B-67D03A76F2F1
+  Functions: 1348
+  Symbols:   3378
   CStrings:  0
 
Symbols:
+ -[DALocalDBHelper initWithCalendarMainDatabasePath:containerProvider:dbInitOptions:]
+ _DADefaultCalDBInitOptions
+ _OUTLINED_FUNCTION_4
+ _OUTLINED_FUNCTION_5
+ ___block_descriptor_40_e8_32s_e669_v24?0^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}16l
+ ___block_descriptor_48_e8_32s40s_e669_v24?0^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8^{CalDatabase={__CFRuntimeBase=QAQ}Q^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}16l
+ _objc_msgSend$initWithCalendarMainDatabasePath:containerProvider:dbInitOptions:
- -[DALocalDBHelper initWithCalendarMainDatabasePath:containerProvider:]
- ___block_descriptor_40_e8_32s_e669_v24?0^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}16l
- ___block_descriptor_48_e8_32s40s_e669_v24?0^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}8^{CalDatabase={__CFRuntimeBase=QAQ}i^{CPRecordStore}^{CalEventOccurrenceCache}^{CalScheduledTaskCache}^v^v^{__CFDictionary}^{__CFDictionary}{os_unfair_lock_s=I}II^{__CFArray}^{__CFString}^{__CFArray}ii^{__CFString}^{__CFURL}^{__CFString}^{__CFString}Qiii?{_opaque_pthread_mutex_t=q[56c]}B^{__CFArray}B^{__CFSet}*IIiQBBBBBBB}16l
- _objc_msgSend$initWithCalendarMainDatabasePath:containerProvider:
- _objc_retainAutoreleaseReturnValue

```

## HID

> `/System/Library/PrivateFrameworks/HID.framework/Versions/A/HID`

```diff

-2222.80.22.0.0
-  __TEXT.__text: 0x8ab4
+2238.100.59.0.0
+  __TEXT.__text: 0x9310
   __TEXT.__auth_stubs: 0xce0
-  __TEXT.__objc_methlist: 0x1c2c
-  __TEXT.__const: 0x68
-  __TEXT.__cstring: 0x1b6b
-  __TEXT.__gcc_except_tab: 0x5c
-  __TEXT.__oslogstring: 0x211
-  __TEXT.__unwind_info: 0x5f8
+  __TEXT.__objc_methlist: 0x1c64
+  __TEXT.__const: 0x60
+  __TEXT.__cstring: 0x1c92
+  __TEXT.__gcc_except_tab: 0x48
+  __TEXT.__oslogstring: 0x23f
+  __TEXT.__unwind_info: 0x620
   __TEXT.__objc_classname: 0x4fe
-  __TEXT.__objc_methname: 0x32db
-  __TEXT.__objc_methtype: 0x683
-  __TEXT.__objc_stubs: 0x9a0
-  __DATA_CONST.__got: 0xb8
-  __DATA_CONST.__const: 0x3f8
+  __TEXT.__objc_methname: 0x338e
+  __TEXT.__objc_methtype: 0x697
+  __TEXT.__objc_stubs: 0xaa0
+  __DATA_CONST.__got: 0xc0
+  __DATA_CONST.__const: 0x420
   __DATA_CONST.__objc_classlist: 0x30
   __DATA_CONST.__objc_catlist: 0x40
   __DATA_CONST.__objc_protolist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x10f0
+  __DATA_CONST.__objc_selrefs: 0x1140
   __DATA_CONST.__objc_superrefs: 0x30
   __DATA_CONST.__objc_arraydata: 0x50
   __AUTH_CONST.__auth_got: 0x680
   __AUTH_CONST.__const: 0x60
   __AUTH_CONST.__cfstring: 0x820
-  __AUTH_CONST.__objc_const: 0xd18
+  __AUTH_CONST.__objc_const: 0xd28
   __AUTH_CONST.__objc_intobj: 0x540
   __AUTH_CONST.__objc_dictobj: 0xc8
   __DATA.__objc_ivar: 0x90

   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 4231332C-5487-32E4-9F39-69F58D8CDD95
-  Functions: 657
-  Symbols:   1158
+  UUID: F7402197-24C0-392F-9137-8681EF9C6670
+  Functions: 672
+  Symbols:   1183
   CStrings:  0
 
Symbols:
+ -[HIDDevice(HIDFramework) handlePropertyChange]
+ -[HIDDevice(HIDFramework) setPropertyChangeHandler:forKey:error:]
+ -[HIDDevice(HIDFramework) setPropertyChangeHandler:forKey:error:].cold.1
+ -[HIDDevice(HIDFramework) setPropertyChangeHandler:forKey:error:].cold.2
+ -[HIDDevice(HIDFramework) setPropertyChangeHandler:forKey:error:].cold.3
+ -[HIDDevice(HIDFramework) setupPropertyNotifications]
+ -[HIDDevice(HIDFramework) setupPropertyNotifications].cold.1
+ -[HIDEvent(HIDFramework) isUserInput]
+ _HIDDevicePropertyChangeCallback
+ _OBJC_CLASS_$_NSNull
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ ___35-[HIDDevice(HIDFramework) activate]_block_invoke
+ _kAllowedPropertyKeys
+ _objc_msgSend$copy
+ _objc_msgSend$dictionary
+ _objc_msgSend$handlePropertyChange
+ _objc_msgSend$isEqualToString:
+ _objc_msgSend$null
+ _objc_msgSend$removeObjectForKey:
+ _objc_msgSend$setupPropertyNotifications
+ _objc_msgSend$stringWithUTF8String:

```

## ContactsDonation

> `/System/Library/PrivateFrameworks/ContactsDonation.framework/Versions/A/ContactsDonation`

```diff

-1123.100.1.0.0
-  __TEXT.__text: 0x10f20
-  __TEXT.__auth_stubs: 0x300
-  __TEXT.__objc_methlist: 0x1a30
-  __TEXT.__const: 0x98
-  __TEXT.__cstring: 0x8b8
-  __TEXT.__oslogstring: 0xf4e
+1123.200.21.0.0
+  __TEXT.__text: 0x11a48
+  __TEXT.__auth_stubs: 0x310
+  __TEXT.__objc_methlist: 0x1ae0
+  __TEXT.__const: 0xc0
+  __TEXT.__cstring: 0x8c9
+  __TEXT.__oslogstring: 0x1244
   __TEXT.__gcc_except_tab: 0xe0
-  __TEXT.__unwind_info: 0x488
-  __TEXT.__objc_classname: 0x49f
-  __TEXT.__objc_methname: 0x2f61
-  __TEXT.__objc_methtype: 0xc56
-  __TEXT.__objc_stubs: 0x2000
-  __DATA_CONST.__got: 0x210
+  __TEXT.__unwind_info: 0x4a0
+  __TEXT.__objc_classname: 0x4cd
+  __TEXT.__objc_methname: 0x302d
+  __TEXT.__objc_methtype: 0xd95
+  __TEXT.__objc_stubs: 0x2080
+  __DATA_CONST.__got: 0x228
   __DATA_CONST.__const: 0x1e8
-  __DATA_CONST.__objc_classlist: 0xf0
+  __DATA_CONST.__objc_classlist: 0xf8
   __DATA_CONST.__objc_catlist: 0x10
-  __DATA_CONST.__objc_protolist: 0xb0
+  __DATA_CONST.__objc_protolist: 0xb8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xc50
+  __DATA_CONST.__objc_selrefs: 0xc70
   __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0xb0
+  __DATA_CONST.__objc_superrefs: 0xb8
   __DATA_CONST.__objc_arraydata: 0x18
-  __AUTH_CONST.__auth_got: 0x190
+  __AUTH_CONST.__auth_got: 0x198
   __AUTH_CONST.__const: 0x800
-  __AUTH_CONST.__cfstring: 0xa60
-  __AUTH_CONST.__objc_const: 0x2ad8
+  __AUTH_CONST.__cfstring: 0xaa0
+  __AUTH_CONST.__objc_const: 0x2c60
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_dictobj: 0x28
-  __DATA.__objc_ivar: 0xc4
-  __DATA.__data: 0x880
+  __DATA.__objc_ivar: 0xcc
+  __DATA.__data: 0x8e0
   __DATA.__bss: 0x50
-  __DATA_DIRTY.__objc_data: 0x960
+  __DATA_DIRTY.__objc_data: 0x9b0
   __DATA_DIRTY.__bss: 0x20
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/PrivateFrameworks/ContactsFoundation.framework/Versions/A/ContactsFoundation
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 98667335-D128-3691-B0E9-5327AC23B76A
-  Functions: 515
-  Symbols:   1398
+  UUID: DBBC48BC-5911-32F0-9B52-D1C4E1CA3CB8
+  Functions: 523
+  Symbols:   1428
   CStrings:  0
 
Symbols:
+ -[_CNDonationAccountLogger valueLogger]
+ -[_CNDonationValueLogger .cxx_destruct]
+ -[_CNDonationValueLogger initWithLog:]
+ -[_CNDonationValueLogger visitDonationValue:emailAddress:label:]
+ -[_CNDonationValueLogger visitDonationValue:imageData:]
+ -[_CNDonationValueLogger visitDonationValue:nameComponents:]
+ -[_CNDonationValueLogger visitDonationValue:phoneNumber:label:]
+ -[_CNDonationValueLogger visitDonationValue:postalAddress:style:label:]
+ OBJC_IVAR_$__CNDonationAccountLogger._valueLogger
+ OBJC_IVAR_$__CNDonationValueLogger._log
+ _OBJC_CLASS_$_CNPostalAddressFormatter
+ _OBJC_CLASS_$_NSPersonNameComponentsFormatter
+ _OBJC_CLASS_$__CNDonationValueLogger
+ _OBJC_METACLASS_$__CNDonationValueLogger
+ __OBJC_$_INSTANCE_METHODS__CNDonationValueLogger
+ __OBJC_$_INSTANCE_VARIABLES__CNDonationValueLogger
+ __OBJC_$_PROP_LIST__CNDonationValueLogger
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CNDonationValueVisitor
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CNDonationValueVisitor
+ __OBJC_$_PROTOCOL_REFS_CNDonationValueVisitor
+ __OBJC_CLASS_PROTOCOLS_$__CNDonationValueLogger
+ __OBJC_CLASS_RO_$__CNDonationValueLogger
+ __OBJC_LABEL_PROTOCOL_$_CNDonationValueVisitor
+ __OBJC_METACLASS_RO_$__CNDonationValueLogger
+ __OBJC_PROTOCOL_$_CNDonationValueVisitor
+ _objc_getProperty
+ _objc_msgSend$acceptDonationValueVisitor:
+ _objc_msgSend$initWithLog:
+ _objc_msgSend$singleLineStringFromPostalAddress:addCountryName:
+ _objc_msgSend$stringFromPersonNameComponents:

```

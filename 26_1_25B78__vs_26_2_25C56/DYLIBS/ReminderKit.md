## ReminderKit

> `/System/Library/PrivateFrameworks/ReminderKit.framework/Versions/A/ReminderKit`

```diff

-3810.0.0.0.0
-  __TEXT.__text: 0x15bf44
+3856.0.0.0.0
+  __TEXT.__text: 0x15db80
   __TEXT.__auth_stubs: 0xad0
-  __TEXT.__objc_methlist: 0x15390
+  __TEXT.__objc_methlist: 0x156a8
   __TEXT.__const: 0x16b7
   __TEXT.__oslogstring: 0x116f5
-  __TEXT.__cstring: 0xe141
+  __TEXT.__cstring: 0xe2de
   __TEXT.__gcc_except_tab: 0x8428
   __TEXT.__ustring: 0x292
   __TEXT.__dlopen_cstrs: 0xb4
-  __TEXT.__unwind_info: 0x67f0
-  __TEXT.__objc_classname: 0x3a4b
-  __TEXT.__objc_methname: 0x27414
-  __TEXT.__objc_methtype: 0x41d5
-  __TEXT.__objc_stubs: 0x16540
-  __DATA_CONST.__got: 0xef8
-  __DATA_CONST.__const: 0xd40
-  __DATA_CONST.__objc_classlist: 0xbb8
+  __TEXT.__unwind_info: 0x6870
+  __TEXT.__objc_classname: 0x3aee
+  __TEXT.__objc_methname: 0x2794c
+  __TEXT.__objc_methtype: 0x4234
+  __TEXT.__objc_stubs: 0x16680
+  __DATA_CONST.__got: 0xf20
+  __DATA_CONST.__const: 0xd48
+  __DATA_CONST.__objc_classlist: 0xbe0
   __DATA_CONST.__objc_catlist: 0xa8
   __DATA_CONST.__objc_protolist: 0x220
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x79c0
+  __DATA_CONST.__objc_selrefs: 0x7a80
   __DATA_CONST.__objc_protorefs: 0x60
-  __DATA_CONST.__objc_superrefs: 0x9f0
+  __DATA_CONST.__objc_superrefs: 0xa18
   __DATA_CONST.__objc_arraydata: 0x978
   __AUTH_CONST.__auth_got: 0x580
   __AUTH_CONST.__const: 0x4ce0
-  __AUTH_CONST.__cfstring: 0xe280
-  __AUTH_CONST.__objc_const: 0x238f0
+  __AUTH_CONST.__cfstring: 0xe420
+  __AUTH_CONST.__objc_const: 0x23ee8
   __AUTH_CONST.__objc_arrayobj: 0x1c8
   __AUTH_CONST.__objc_intobj: 0xf0
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH.__objc_data: 0x3250
+  __AUTH.__objc_data: 0x33e0
   __AUTH.__data: 0x8
-  __DATA.__objc_ivar: 0x1110
+  __DATA.__objc_ivar: 0x1134
   __DATA.__data: 0x1a3c
   __DATA.__bss: 0x29c
   __DATA.__common: 0x8

   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: BCBC518B-39C9-3E59-9C59-CCDEFE79D0BA
-  Functions: 8707
-  Symbols:   18754
+  UUID: EEFAFF22-30F4-37DD-90E0-A4CA8BC8105E
+  Functions: 8765
+  Symbols:   18877
   CStrings:  0
 
Symbols:
+ +[REMFindMyDeviceInformation supportsSecureCoding]
+ +[REMUrgentPresentationAlarm supportsSecureCoding]
+ +[REMUrgentPresentationAlarmStatePerUser supportsSecureCoding]
+ -[REMAccountCapabilities supportsUrgentAlarm]
+ -[REMDaemonUserDefaults lastViewedUrgentAlarmMeDevicePermissionWarmingSheetDate]
+ -[REMDaemonUserDefaults lastViewedUrgentAlarmNonMeDevicePermissionWarmingSheetDate]
+ -[REMDaemonUserDefaults lastViewedUrgentAlarmNonMePermissionDeviceWarmingSheetDate]
+ -[REMDaemonUserDefaults observeShowUrgentRemindersCompleteButtonWithBlock:]
+ -[REMDaemonUserDefaults resetShowSuggestGroceries]
+ -[REMDaemonUserDefaults setLastViewedUrgentAlarmMeDevicePermissionWarmingSheetDate:]
+ -[REMDaemonUserDefaults setLastViewedUrgentAlarmNonMeDevicePermissionWarmingSheetDate:]
+ -[REMDaemonUserDefaults setLastViewedUrgentAlarmNonMePermissionDeviceWarmingSheetDate:]
+ -[REMDaemonUserDefaults setResetShowSuggestGroceries:]
+ -[REMDaemonUserDefaults setShowUrgentRemindersCompleteButton:]
+ -[REMDaemonUserDefaults showUrgentRemindersCompleteButton]
+ -[REMFindMyDeviceInformation .cxx_destruct]
+ -[REMFindMyDeviceInformation copyWithZone:]
+ -[REMFindMyDeviceInformation description]
+ -[REMFindMyDeviceInformation deviceName]
+ -[REMFindMyDeviceInformation encodeWithCoder:]
+ -[REMFindMyDeviceInformation initWithCoder:]
+ -[REMFindMyDeviceInformation initWithDeviceName:isMeDevice:]
+ -[REMFindMyDeviceInformation isEqual:]
+ -[REMFindMyDeviceInformation isMeDevice]
+ -[REMReminder urgentAlarmContext]
+ -[REMReminderChangeItem urgentAlarmContext]
+ -[REMReminderStorage isUrgentStateEnabledForCurrentUser]
+ -[REMReminderStorage setIsUrgentStateEnabledForCurrentUser:]
+ -[REMReminderUrgentAlarmContext .cxx_destruct]
+ -[REMReminderUrgentAlarmContext initWithReminder:]
+ -[REMReminderUrgentAlarmContext isUrgentStateEnabledForCurrentUser]
+ -[REMReminderUrgentAlarmContext reminder]
+ -[REMReminderUrgentAlarmContext setReminder:]
+ -[REMReminderUrgentAlarmContextChangeItem .cxx_destruct]
+ -[REMReminderUrgentAlarmContextChangeItem initWithReminderChangeItem:]
+ -[REMReminderUrgentAlarmContextChangeItem isUrgentStateEnabledForCurrentUser]
+ -[REMReminderUrgentAlarmContextChangeItem reminderChangeItem]
+ -[REMReminderUrgentAlarmContextChangeItem setIsUrgentStateEnabledForCurrentUser:]
+ -[REMReminderUrgentAlarmContextChangeItem setReminderChangeItem:]
+ -[REMUrgentPresentationAlarm .cxx_destruct]
+ -[REMUrgentPresentationAlarm copyWithZone:]
+ -[REMUrgentPresentationAlarm description]
+ -[REMUrgentPresentationAlarm encodeWithCoder:]
+ -[REMUrgentPresentationAlarm initWithCoder:]
+ -[REMUrgentPresentationAlarm initWithUrgentAlarmStateByAccountIdentifier:]
+ -[REMUrgentPresentationAlarm initWithUrgentAlarmStates:]
+ -[REMUrgentPresentationAlarm isEqual:]
+ -[REMUrgentPresentationAlarm mergingWith:]
+ -[REMUrgentPresentationAlarm mergingWithState:]
+ -[REMUrgentPresentationAlarm urgentAlarmStateByAccountIdentifier]
+ -[REMUrgentPresentationAlarmStatePerUser .cxx_destruct]
+ -[REMUrgentPresentationAlarmStatePerUser copyWithZone:]
+ -[REMUrgentPresentationAlarmStatePerUser description]
+ -[REMUrgentPresentationAlarmStatePerUser encodeWithCoder:]
+ -[REMUrgentPresentationAlarmStatePerUser initWithCoder:]
+ -[REMUrgentPresentationAlarmStatePerUser initWithPersonIdentifier:isEnabled:modifiedOn:]
+ -[REMUrgentPresentationAlarmStatePerUser isEnabled]
+ -[REMUrgentPresentationAlarmStatePerUser isEqual:]
+ -[REMUrgentPresentationAlarmStatePerUser modifiedOn]
+ -[REMUrgentPresentationAlarmStatePerUser personIdentifier]
+ GCC_except_table142
+ OBJC_IVAR_$_REMAccountCapabilities._supportsUrgentAlarm
+ OBJC_IVAR_$_REMDaemonUserDefaults._lastViewedUrgentAlarmNonMePermissionDeviceWarmingSheetDate
+ OBJC_IVAR_$_REMFindMyDeviceInformation._deviceName
+ OBJC_IVAR_$_REMFindMyDeviceInformation._isMeDevice
+ OBJC_IVAR_$_REMReminderStorage._isUrgentStateEnabledForCurrentUser
+ OBJC_IVAR_$_REMReminderUrgentAlarmContext._reminder
+ OBJC_IVAR_$_REMReminderUrgentAlarmContextChangeItem._reminderChangeItem
+ OBJC_IVAR_$_REMUrgentPresentationAlarm._urgentAlarmStateByAccountIdentifier
+ OBJC_IVAR_$_REMUrgentPresentationAlarmStatePerUser._isEnabled
+ OBJC_IVAR_$_REMUrgentPresentationAlarmStatePerUser._modifiedOn
+ OBJC_IVAR_$_REMUrgentPresentationAlarmStatePerUser._personIdentifier
+ _OBJC_CLASS_$_REMFindMyDeviceInformation
+ _OBJC_CLASS_$_REMReminderUrgentAlarmContext
+ _OBJC_CLASS_$_REMReminderUrgentAlarmContextChangeItem
+ _OBJC_CLASS_$_REMUrgentPresentationAlarm
+ _OBJC_CLASS_$_REMUrgentPresentationAlarmStatePerUser
+ _OBJC_METACLASS_$_REMFindMyDeviceInformation
+ _OBJC_METACLASS_$_REMReminderUrgentAlarmContext
+ _OBJC_METACLASS_$_REMReminderUrgentAlarmContextChangeItem
+ _OBJC_METACLASS_$_REMUrgentPresentationAlarm
+ _OBJC_METACLASS_$_REMUrgentPresentationAlarmStatePerUser
+ _REMSettingsUrgentRemindersShowStopButtonAsCompleteIdentifier
+ __OBJC_$_CLASS_METHODS_REMFindMyDeviceInformation
+ __OBJC_$_CLASS_METHODS_REMUrgentPresentationAlarm
+ __OBJC_$_CLASS_METHODS_REMUrgentPresentationAlarmStatePerUser
+ __OBJC_$_CLASS_PROP_LIST_REMFindMyDeviceInformation
+ __OBJC_$_CLASS_PROP_LIST_REMUrgentPresentationAlarm
+ __OBJC_$_CLASS_PROP_LIST_REMUrgentPresentationAlarmStatePerUser
+ __OBJC_$_INSTANCE_METHODS_REMFindMyDeviceInformation
+ __OBJC_$_INSTANCE_METHODS_REMReminderUrgentAlarmContext
+ __OBJC_$_INSTANCE_METHODS_REMReminderUrgentAlarmContextChangeItem
+ __OBJC_$_INSTANCE_METHODS_REMUrgentPresentationAlarm
+ __OBJC_$_INSTANCE_METHODS_REMUrgentPresentationAlarmStatePerUser
+ __OBJC_$_INSTANCE_VARIABLES_REMFindMyDeviceInformation
+ __OBJC_$_INSTANCE_VARIABLES_REMReminderUrgentAlarmContext
+ __OBJC_$_INSTANCE_VARIABLES_REMReminderUrgentAlarmContextChangeItem
+ __OBJC_$_INSTANCE_VARIABLES_REMUrgentPresentationAlarm
+ __OBJC_$_INSTANCE_VARIABLES_REMUrgentPresentationAlarmStatePerUser
+ __OBJC_$_PROP_LIST_REMFindMyDeviceInformation
+ __OBJC_$_PROP_LIST_REMReminderUrgentAlarmContext
+ __OBJC_$_PROP_LIST_REMReminderUrgentAlarmContextChangeItem
+ __OBJC_$_PROP_LIST_REMUrgentPresentationAlarm
+ __OBJC_$_PROP_LIST_REMUrgentPresentationAlarmStatePerUser
+ __OBJC_CLASS_PROTOCOLS_$_REMFindMyDeviceInformation
+ __OBJC_CLASS_PROTOCOLS_$_REMUrgentPresentationAlarm
+ __OBJC_CLASS_PROTOCOLS_$_REMUrgentPresentationAlarmStatePerUser
+ __OBJC_CLASS_RO_$_REMFindMyDeviceInformation
+ __OBJC_CLASS_RO_$_REMReminderUrgentAlarmContext
+ __OBJC_CLASS_RO_$_REMReminderUrgentAlarmContextChangeItem
+ __OBJC_CLASS_RO_$_REMUrgentPresentationAlarm
+ __OBJC_CLASS_RO_$_REMUrgentPresentationAlarmStatePerUser
+ __OBJC_METACLASS_RO_$_REMFindMyDeviceInformation
+ __OBJC_METACLASS_RO_$_REMReminderUrgentAlarmContext
+ __OBJC_METACLASS_RO_$_REMReminderUrgentAlarmContextChangeItem
+ __OBJC_METACLASS_RO_$_REMUrgentPresentationAlarm
+ __OBJC_METACLASS_RO_$_REMUrgentPresentationAlarmStatePerUser
+ ___75-[REMDaemonUserDefaults observeShowUrgentRemindersCompleteButtonWithBlock:]_block_invoke
+ _kREMSupportedVersionFor2025C
+ _objc_msgSend$deviceName
+ _objc_msgSend$initWithDeviceName:isMeDevice:
+ _objc_msgSend$initWithPersonIdentifier:isEnabled:modifiedOn:
+ _objc_msgSend$initWithUrgentAlarmStateByAccountIdentifier:
+ _objc_msgSend$isEnabled
+ _objc_msgSend$isMeDevice
+ _objc_msgSend$isUrgentStateEnabledForCurrentUser
+ _objc_msgSend$personIdentifier
+ _objc_msgSend$setIsUrgentStateEnabledForCurrentUser:
+ _objc_msgSend$showUrgentRemindersCompleteButton
+ _objc_msgSend$supportsUrgentAlarm
+ _objc_msgSend$urgentAlarmContext
+ _objc_msgSend$urgentAlarmStateByAccountIdentifier
- -[REMAccountCapabilities supportsUrgentAlert]
- -[REMReminderStorage prefersUrgentPresentationStyleForDateAlarms]
- -[REMReminderStorage setPrefersUrgentPresentationStyleForDateAlarms:]
- OBJC_IVAR_$_REMAccountCapabilities._supportsUrgentAlert
- OBJC_IVAR_$_REMReminderStorage._prefersUrgentPresentationStyleForDateAlarms
- _objc_msgSend$prefersUrgentPresentationStyleForDateAlarms
- _objc_msgSend$setPrefersUrgentPresentationStyleForDateAlarms:
- _objc_msgSend$supportsUrgentAlert

```

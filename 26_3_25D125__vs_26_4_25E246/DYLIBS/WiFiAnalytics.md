## WiFiAnalytics

> `/System/Library/PrivateFrameworks/WiFiAnalytics.framework/Versions/A/WiFiAnalytics`

```diff

-787.1.0.0.0
-  __TEXT.__text: 0x1406ec
+800.15.0.0.0
+  __TEXT.__text: 0x1585f0
   __TEXT.__auth_stubs: 0xe50
-  __TEXT.__objc_methlist: 0xf2f0
-  __TEXT.__const: 0x3a0
+  __TEXT.__objc_methlist: 0xfe18
+  __TEXT.__const: 0x390
   __TEXT.__dlopen_cstrs: 0x56
-  __TEXT.__cstring: 0x12116
-  __TEXT.__oslogstring: 0xe741
+  __TEXT.__cstring: 0x13800
+  __TEXT.__oslogstring: 0x104ad
   __TEXT.__constg_swiftt: 0x1e0
-  __TEXT.__swift5_typeref: 0x14b
+  __TEXT.__swift5_typeref: 0x145
   __TEXT.__swift5_reflstr: 0xb1
   __TEXT.__swift5_fieldmd: 0x88
-  __TEXT.__swift5_capture: 0x2d0
+  __TEXT.__swift5_capture: 0x1b0
   __TEXT.__swift5_types: 0x4
-  __TEXT.__gcc_except_tab: 0x2db4
-  __TEXT.__unwind_info: 0x27c0
-  __TEXT.__eh_frame: 0x548
-  __TEXT.__objc_classname: 0xec1
-  __TEXT.__objc_methname: 0x1f510
-  __TEXT.__objc_methtype: 0x3e14
-  __TEXT.__objc_stubs: 0xcca0
-  __DATA_CONST.__got: 0x730
-  __DATA_CONST.__const: 0xe78
-  __DATA_CONST.__objc_classlist: 0x400
-  __DATA_CONST.__objc_catlist: 0x8
+  __TEXT.__gcc_except_tab: 0x2ffc
+  __TEXT.__unwind_info: 0x30f0
+  __TEXT.__eh_frame: 0x398
+  __TEXT.__objc_classname: 0xf79
+  __TEXT.__objc_methname: 0x20fe7
+  __TEXT.__objc_methtype: 0x3fb4
+  __TEXT.__objc_stubs: 0xe2c0
+  __DATA_CONST.__got: 0x790
+  __DATA_CONST.__const: 0xf28
+  __DATA_CONST.__objc_classlist: 0x438
+  __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x8200
-  __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x2d8
-  __DATA_CONST.__objc_arraydata: 0x490
+  __DATA_CONST.__objc_selrefs: 0x87c0
+  __DATA_CONST.__objc_protorefs: 0x10
+  __DATA_CONST.__objc_superrefs: 0x318
+  __DATA_CONST.__objc_arraydata: 0x8e0
   __AUTH_CONST.__auth_got: 0x738
   __AUTH_CONST.__auth_ptr: 0x40
-  __AUTH_CONST.__const: 0x26f0
-  __AUTH_CONST.__cfstring: 0xd420
-  __AUTH_CONST.__objc_const: 0x15258
-  __AUTH_CONST.__objc_intobj: 0x240
-  __AUTH_CONST.__objc_arrayobj: 0x5d0
-  __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH.__objc_data: 0x458
-  __DATA.__objc_ivar: 0xf8c
-  __DATA.__data: 0x3f0
+  __AUTH_CONST.__const: 0x2680
+  __AUTH_CONST.__cfstring: 0xe540
+  __AUTH_CONST.__objc_const: 0x15c78
+  __AUTH_CONST.__objc_arrayobj: 0x768
+  __AUTH_CONST.__objc_intobj: 0x480
+  __AUTH_CONST.__objc_dictobj: 0x50
+  __AUTH.__objc_data: 0x4f8
+  __DATA.__objc_ivar: 0xf94
+  __DATA.__data: 0x3a0
   __DATA.__bss: 0x1c
   __DATA.__common: 0x11d0
-  __DATA_DIRTY.__objc_data: 0x25f8
-  __DATA_DIRTY.__data: 0x48
-  __DATA_DIRTY.__bss: 0x150
+  __DATA_DIRTY.__objc_ivar: 0x9c
+  __DATA_DIRTY.__objc_data: 0x2788
+  __DATA_DIRTY.__data: 0x98
+  __DATA_DIRTY.__bss: 0x160
   __DATA_DIRTY.__common: 0x28
   - /System/Library/Frameworks/CoreData.framework/Versions/A/CoreData
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 93329952-7177-3763-A39A-66C8D68610DB
-  Functions: 5695
-  Symbols:   10094
+  UUID: E925F73A-9929-31E8-BBAF-C36A628967AC
+  Functions: 5937
+  Symbols:   10602
   CStrings:  0
 
Symbols:
+ +[LeaveMO unusedSuperEntityProperties]
+ +[LeaveMO(CoreDataProperties) fetchRequest]
+ +[LinkChangePolicyHandler processJoinEvent:on:]
+ +[UsageHelper dateFormatterQueue]
+ +[UsagePoliciesHandler _calculateTDEdgeParamsVersion]
+ +[UsagePoliciesHandler _getCurrentAutoLeaveRssiPolicyType]
+ +[UsagePoliciesHandler tdEdgeParamsVersionAsString:]
+ +[UsagePoliciesHandler tdEdgeParamsVersion]
+ +[WADeviceAnalyticsClient availableEventsWithError:]
+ +[WADeviceAnalyticsClient joinReasonAsString:]
+ +[WADeviceAnalyticsClient joinStatusAsString:]
+ +[WADeviceAnalyticsClient leaveReasonAsString:]
+ +[WADeviceAnalyticsClient motionStateAsString:]
+ +[WADeviceAnalyticsClient roamReasonAsString:]
+ +[WADeviceAnalyticsClient roamStatusAsString:]
+ +[WADeviceAnalyticsClient sharedDeviceAnalyticsClientWithCustomStore:]
+ +[WADeviceAnalyticsDatedRecord unusedSuperEntityProperties]
+ +[WADeviceAnalyticsDiagnosticStateRecord unusedSuperEntityProperties]
+ +[WADeviceAnalyticsFaultRecord unusedSuperEntityProperties]
+ +[WADeviceAnalyticsJoinRecord joinFailureAsString:]
+ +[WADeviceAnalyticsJoinRecord joinReasonAsString:]
+ +[WADeviceAnalyticsLinkTestRecord unusedSuperEntityProperties]
+ +[WADeviceAnalyticsRecoveryRecord unusedSuperEntityProperties]
+ +[WADeviceAnalytics_Entity_Property propertyUsedAsFilterIn:]
+ +[WADeviceAnalytics_Entity_Property propertyWith:]
+ +[WADeviceAnalytics_Entity_Property useAsDescription:]
+ +[WADeviceAnalytics_Event eventDescription:from:withError:]
+ +[WADeviceAnalytics_Event eventsIn:withPredicate:]
+ +[WADeviceAnalytics_Event sequenceEdgeEventsIn:]
+ +[WADeviceAnalytics_Event sequenceEndEventsIn:]
+ +[WADeviceAnalytics_Event sequenceEventsIn:]
+ +[WADeviceAnalytics_Event sequenceStartEventsIn:]
+ +[WADeviceAnalytics_Event shallowCopyOfUsedEventsIn:]
+ +[WADeviceAnalytics_Event useAsDescription:]
+ +[WADeviceAnalytics_Event useAsEnd:inEvents:withError:]
+ +[WADeviceAnalytics_Event useAsEvent:inEvents:withError:]
+ +[WADeviceAnalytics_Event useAsStart:inEvents:withError:]
+ +[WAEventLeave leaveReasonAsString:]
+ +[WAMigrationUtils addMissingRecoveryRelationships:withError:]
+ +[WAMigrationUtils copyRoamTargetColumnsAddMissingRoamRelationships:withError:]
+ +[WAMigrationUtils mapOldJoinReason:andWAManualAssociationTypeMaskToJoinReason:]
+ +[WAMigrationUtils migrationManagerTo:from:withError:]
+ +[WAMigrationUtils modelWithHash:withError:]
+ +[WAMigrationUtils referenceForModel:withError:]
+ +[WAMigrationUtils remodelJoinReasonOnContext:withError:]
+ +[WAMigrationUtils stagedMigrationManagerIfNeededForMOM:andStore:withError:]
+ +[WAMigrationUtils tryToMigrate:using:withError:]
+ +[WAPersistentContainer availableEventsWithError:]
+ +[WAPersistentContainer predicateForIsSubEntity]
+ +[WAPersistentContainer validateEntityForGroupbyRequest:]
+ +[WAUtil defaultKeysAllowedOnCustomerInstalls]
+ +[WAUtil enableCoreDataConcurrencyDebug]
+ +[WAUtil filterArrayForDottedKeyPaths:]
+ +[WAUtil filterArrayForKeys:]
+ +[WAUtil getWeekStartForDate:]
+ -[AnalyticsProcessor event:andResetMoc:andRunPostProcessing:withError:]
+ -[AnalyticsProcessor processCachedFaultsAndResetMoc:]
+ -[AnalyticsProcessor setTimeSeriesPoliciesHandler:]
+ -[AnalyticsProcessor timeSeriesPoliciesHandler]
+ -[AnalyticsProcessor updateBandResidencyWithReason:]
+ -[AnalyticsProcessor updateContextAwareTDPolicies:]
+ -[AnalyticsReader eventSequencesFor:since:until:sortingAsc:withError:]
+ -[AnalyticsReader isBandRelevantForSSID:onBand:]
+ -[LeaveMO attributeDescription:]
+ -[NSManagedObject(WiFiAnalytics) _allAttributes]
+ -[NSManagedObject(WiFiAnalytics) dictionaryRepresentationFor:]
+ -[RoamMO attributeDescription:]
+ -[TimeseriesPoliciesHandler .cxx_destruct]
+ -[TimeseriesPoliciesHandler checkRejoinAfterLeaveEvent:In:]
+ -[TimeseriesPoliciesHandler configureContextAwareTDEventsToFetchWithError:]
+ -[TimeseriesPoliciesHandler container]
+ -[TimeseriesPoliciesHandler findEdgeBSSFromRoamEventBeforeLeaveEvent:In:]
+ -[TimeseriesPoliciesHandler findEdgeBSSIn:byCheckingLeaveEventsUntil:]
+ -[TimeseriesPoliciesHandler findEventsIn:aroundIndex:noEarlierThan:noLaterThan:withPredicate:findingAll:]
+ -[TimeseriesPoliciesHandler findNextLeaveEventFrom:In:]
+ -[TimeseriesPoliciesHandler findRoamEventBeforeLeaveEvent:In:]
+ -[TimeseriesPoliciesHandler initWithPersistentContainer:]
+ -[TimeseriesPoliciesHandler setContainer:]
+ -[TimeseriesPoliciesHandler updateBSSMOWithEdgeBSSSet:tdEdgeParamsVersion:withError:]
+ -[TimeseriesPoliciesHandler updateEdgeBssWithReason:at:timeSpan:]
+ -[TimeseriesPoliciesHandler updatePoliciesTableWithReason:withPolicyType:withOutcome:]
+ -[UsagePoliciesHandler _updateIsBandResidencyLow:forBand:onNetwork:counters:]
+ -[UsagePoliciesHandler canRunContextAwareTDPolicyNow]
+ -[UsagePoliciesHandler canRunPolicyAtCurrentTimeForPolicyType:timespan:]
+ -[UsagePoliciesHandler isContextAwareTDPolicyExecutionIntervalSufficient]
+ -[UsagePoliciesHandler isContextAwareTDPolicyLastWeekWiFiUsageSufficient]
+ -[UsagePoliciesHandler resetAllInstancesUsageToZero:forTimeSpan:]
+ -[UsagePoliciesHandler submitBSSEventsFor:]
+ -[UsagePoliciesHandler submitNetworkEventsFor:]
+ -[UsagePoliciesHandler totalWiFiUsageInTimeSpan:around:]
+ -[UsagePoliciesHandler updateAutoLeaveRssiWithReason:]
+ -[UsagePoliciesHandler updateBandResidencyWithReason:]
+ -[UsagePoliciesHandler updatePoliciesTableWithPolicyType:reason:dateLessThen:object:timeSpan:]
+ -[WAClient asyncSubmitEvent:andDeferReclaimMem:andRunPostProcessing:uponCompletionDo:]
+ -[WAClient asyncSubmitEvent:uponCompletionDo:]
+ -[WAClient submitEvent:andDeferReclaimMem:andRunPostProcessing:withError:]
+ -[WAClient submitEvent:async:andDeferReclaimMem:andRunPostProcessing:uponCompletionDo:]
+ -[WAClient submitEvent:withError:]
+ -[WADeviceAnalyticsClient _dhcpEventOnBssid:ssid:serverInfo:at:with:andDeferReclaimMem:]
+ -[WADeviceAnalyticsClient _diagnosticEventAt:with:andDeferReclaimMem:]
+ -[WADeviceAnalyticsClient _event:andDeferReclaimMem:andRunPostProcessing:withError:]
+ -[WADeviceAnalyticsClient _faultEventOn:at:with:andDeferReclaimMem:]
+ -[WADeviceAnalyticsClient _geoTagEventOnBssid:ssid:lat:lon:at:andDeferReclaimMem:andRunPostProcessing:]
+ -[WADeviceAnalyticsClient _joinEventOnBssid:ssid:at:with:andDeferReclaimMem:andRunPostProcessing:]
+ -[WADeviceAnalyticsClient _linkTestEventOn:at:with:andDeferReclaimMem:]
+ -[WADeviceAnalyticsClient _lqmEvent:on:at:andDeferReclaimMem:]
+ -[WADeviceAnalyticsClient _recoveryEventOnBssid:at:with:andDeferReclaimMem:]
+ -[WADeviceAnalyticsClient _removeKnownNetworkEvent:at:andDeferReclaimMem:]
+ -[WADeviceAnalyticsClient _scanResultEventWith:ssid:whileOn:at:with:andDeferReclaimMem:]
+ -[WADeviceAnalyticsClient _updateBSS:withParsedBeacon:andDeferReclaimMem:]
+ -[WADeviceAnalyticsClient _updateNetwork:switchedFrom:at:andDeferReclaimMem:]
+ -[WADeviceAnalyticsClient asyncAddEvent:andDeferReclaimMem:andRunPostProcessing:uponCompletionDo:]
+ -[WADeviceAnalyticsClient asyncAddEvent:uponCompletionDo:]
+ -[WADeviceAnalyticsClient event:andDeferReclaimMem:andRunPostProcessing:withError:]
+ -[WADeviceAnalyticsClient event:withError:]
+ -[WADeviceAnalyticsClient eventSequencesFor:since:until:sortingAsc:withError:]
+ -[WADeviceAnalyticsClient initWithStore:]
+ -[WADeviceAnalyticsClient isBandRelevantForSSID:onBand:]
+ -[WADeviceAnalyticsClient prunableEntitiesWithDate]
+ -[WADeviceAnalyticsClient setCachedParamsWithBssid:ssid:]
+ -[WADeviceAnalyticsClient updateCachedParamsIfNeeded:]
+ -[WADeviceAnalyticsDatedRecord attributeDescription:]
+ -[WADeviceAnalyticsJoinRecord attributeDescription:]
+ -[WADeviceAnalytics_Entity_Property .cxx_destruct]
+ -[WADeviceAnalytics_Entity_Property copyWithZone:]
+ -[WADeviceAnalytics_Entity_Property description]
+ -[WADeviceAnalytics_Entity_Property dontUseProperty]
+ -[WADeviceAnalytics_Entity_Property filterPredicate]
+ -[WADeviceAnalytics_Entity_Property propertyPath]
+ -[WADeviceAnalytics_Entity_Property setFilterPredicate:]
+ -[WADeviceAnalytics_Entity_Property setPropertyPath:]
+ -[WADeviceAnalytics_Entity_Property setUseAs:]
+ -[WADeviceAnalytics_Entity_Property useAs]
+ -[WADeviceAnalytics_Event .cxx_destruct]
+ -[WADeviceAnalytics_Event description]
+ -[WADeviceAnalytics_Event dontUseEvent]
+ -[WADeviceAnalytics_Event entityFilter]
+ -[WADeviceAnalytics_Event entity]
+ -[WADeviceAnalytics_Event eventType]
+ -[WADeviceAnalytics_Event initWithEntity:]
+ -[WADeviceAnalytics_Event initWithUsedPropertiesFromUsedEvent:]
+ -[WADeviceAnalytics_Event keyPathsToFetch]
+ -[WADeviceAnalytics_Event propertiesToFetch]
+ -[WADeviceAnalytics_Event properties]
+ -[WADeviceAnalytics_Event relationshipKeyPathsToFetch]
+ -[WADeviceAnalytics_Event setEntity:]
+ -[WADeviceAnalytics_Event setEntityFilter:]
+ -[WADeviceAnalytics_Event setEventType:]
+ -[WADeviceAnalytics_Event setKeyPathsToFetch:]
+ -[WADeviceAnalytics_Event setProperties:]
+ -[WADeviceAnalytics_Event setPropertiesToFetch:]
+ -[WADeviceAnalytics_Event setPropertiesToFetch:withError:]
+ -[WADeviceAnalytics_Event setRelationshipKeyPathsToFetch:]
+ -[WADeviceAnalytics_Event setUseAs:]
+ -[WADeviceAnalytics_Event useAs]
+ -[WADeviceAnalytics_Event useEventAsSequenceEnd]
+ -[WADeviceAnalytics_Event useEventAsSequenceEvent]
+ -[WADeviceAnalytics_Event useEventAsSequenceStart]
+ -[WADeviceAnalytics_Event usedPropertiesDescription]
+ -[WADeviceAnalytics_EventSequence .cxx_destruct]
+ -[WADeviceAnalytics_EventSequence asc]
+ -[WADeviceAnalytics_EventSequence description]
+ -[WADeviceAnalytics_EventSequence endEventMO]
+ -[WADeviceAnalytics_EventSequence endEvent]
+ -[WADeviceAnalytics_EventSequence eventMOs]
+ -[WADeviceAnalytics_EventSequence events]
+ -[WADeviceAnalytics_EventSequence initWithStartRecord:endRecord:sequenceRecords:asc:forEvents:forExport:]
+ -[WADeviceAnalytics_EventSequence setAsc:]
+ -[WADeviceAnalytics_EventSequence setEndEvent:]
+ -[WADeviceAnalytics_EventSequence setEndEventMO:]
+ -[WADeviceAnalytics_EventSequence setEventMOs:]
+ -[WADeviceAnalytics_EventSequence setEvents:]
+ -[WADeviceAnalytics_EventSequence setStartEvent:]
+ -[WADeviceAnalytics_EventSequence setStartEventMO:]
+ -[WADeviceAnalytics_EventSequence startEventMO]
+ -[WADeviceAnalytics_EventSequence startEvent]
+ -[WAEvent .cxx_destruct]
+ -[WAEvent _processEventOnPersistentContainer:withError:]
+ -[WAEvent band]
+ -[WAEvent beaconPerHistory]
+ -[WAEvent beaconSchedHistory]
+ -[WAEvent bssid]
+ -[WAEvent bw]
+ -[WAEvent ccaHistory]
+ -[WAEvent channel]
+ -[WAEvent description]
+ -[WAEvent dictionaryForCA]
+ -[WAEvent entity]
+ -[WAEvent eventDate]
+ -[WAEvent eventNameForCA]
+ -[WAEvent fwTxFramesHistory]
+ -[WAEvent fwTxPerHistory]
+ -[WAEvent initWithEntity:bssid:at:withLqmHistory:]
+ -[WAEvent lqmHistoriesDescription]
+ -[WAEvent motionState]
+ -[WAEvent noiseHistory]
+ -[WAEvent processEventOnPersistentContainer:andRunPostprocessing:withError:]
+ -[WAEvent reason]
+ -[WAEvent rssiHistory]
+ -[WAEvent rssi]
+ -[WAEvent setBand:]
+ -[WAEvent setBeaconPerHistory:]
+ -[WAEvent setBeaconSchedHistory:]
+ -[WAEvent setBssid:]
+ -[WAEvent setBw:]
+ -[WAEvent setCcaHistory:]
+ -[WAEvent setChannel:]
+ -[WAEvent setEntity:]
+ -[WAEvent setEventDate:]
+ -[WAEvent setFwTxFramesHistory:]
+ -[WAEvent setFwTxPerHistory:]
+ -[WAEvent setMotionState:]
+ -[WAEvent setNoiseHistory:]
+ -[WAEvent setReason:]
+ -[WAEvent setRssi:]
+ -[WAEvent setRssiHistory:]
+ -[WAEvent setSnrHistory:]
+ -[WAEvent setStatus:]
+ -[WAEvent setSubreason:]
+ -[WAEvent setTxFrameHistory:]
+ -[WAEvent setTxPerHistory:]
+ -[WAEvent snrHistory]
+ -[WAEvent status]
+ -[WAEvent submitEventToCA]
+ -[WAEvent subreason]
+ -[WAEvent txFrameHistory]
+ -[WAEvent txPerHistory]
+ -[WAEvent updateRecord:]
+ -[WAEventLQMHistory .cxx_destruct]
+ -[WAEventLQMHistory beaconPerHistory]
+ -[WAEventLQMHistory beaconSchedHistory]
+ -[WAEventLQMHistory ccaHistory]
+ -[WAEventLQMHistory fwTxFramesHistory]
+ -[WAEventLQMHistory fwTxPerHistory]
+ -[WAEventLQMHistory init]
+ -[WAEventLQMHistory noiseHistory]
+ -[WAEventLQMHistory rssiHistory]
+ -[WAEventLQMHistory setBeaconPerHistory:]
+ -[WAEventLQMHistory setBeaconSchedHistory:]
+ -[WAEventLQMHistory setCcaHistory:]
+ -[WAEventLQMHistory setFwTxFramesHistory:]
+ -[WAEventLQMHistory setFwTxPerHistory:]
+ -[WAEventLQMHistory setNoiseHistory:]
+ -[WAEventLQMHistory setRssiHistory:]
+ -[WAEventLQMHistory setSnrHistory:]
+ -[WAEventLQMHistory setTxFrameHistory:]
+ -[WAEventLQMHistory setTxPerHistory:]
+ -[WAEventLQMHistory snrHistory]
+ -[WAEventLQMHistory txFrameHistory]
+ -[WAEventLQMHistory txPerHistory]
+ -[WAEventLeave associationDuration]
+ -[WAEventLeave description]
+ -[WAEventLeave initWithBssid:ssid:at:data:withLqmHistory:withError:]
+ -[WAEventLeave isInVoluntary]
+ -[WAEventLeave processEventOnPersistentContainer:andRunPostprocessing:withError:]
+ -[WAEventLeave processEventOnPersistentContainer:withError:]
+ -[WAEventLeave setAssociationDuration:]
+ -[WAEventLeave setIsInVoluntary:]
+ -[WAEventLeave updateRecord:]
+ -[WAEventRoamStatus description]
+ -[WAEventRoamStatus dictionaryForCA]
+ -[WAEventRoamStatus eventNameForCA]
+ -[WAEventRoamStatus initWithDriverEvent:andDeviceCapabilities:at:withLqmHistory:withError:]
+ -[WAEventRoamStatus processEventOnPersistentContainer:andRunPostprocessing:withError:]
+ -[WAPersistentContainer _eventSequencesFor:withSequenceStartEvents:withSequenceEndEvents:withSequenceEvents:since:until:sortingAsc:forExport:withError:]
+ -[WAPersistentContainer _prunableEntitiesWithDate]
+ -[WAPersistentContainer eventSequencesFor:since:until:sortingAsc:forExport:withError:]
+ -[WAPersistentContainer eventSequencesFor:since:until:sortingAsc:withError:]
+ -[WAPersistentContainer fetchDatedEvents:since:until:ascending:withError:]
+ -[WiFiAnalyticsAWDWiFiDPSNANSnapshot hasNanInfraImpact]
+ -[WiFiAnalyticsAWDWiFiDPSNANSnapshot nanInfraImpact]
+ -[WiFiAnalyticsAWDWiFiDPSNANSnapshot setHasNanInfraImpact:]
+ -[WiFiAnalyticsAWDWiFiDPSNANSnapshot setNanInfraImpact:]
+ GCC_except_table107
+ GCC_except_table108
+ GCC_except_table109
+ GCC_except_table110
+ GCC_except_table111
+ GCC_except_table114
+ GCC_except_table116
+ GCC_except_table125
+ GCC_except_table127
+ GCC_except_table129
+ GCC_except_table138
+ GCC_except_table139
+ GCC_except_table148
+ GCC_except_table150
+ GCC_except_table154
+ GCC_except_table157
+ GCC_except_table165
+ GCC_except_table167
+ GCC_except_table169
+ GCC_except_table173
+ GCC_except_table179
+ GCC_except_table181
+ GCC_except_table185
+ GCC_except_table187
+ GCC_except_table191
+ GCC_except_table193
+ GCC_except_table197
+ GCC_except_table199
+ GCC_except_table203
+ GCC_except_table205
+ GCC_except_table209
+ GCC_except_table215
+ GCC_except_table220
+ GCC_except_table288
+ GCC_except_table38
+ GCC_except_table40
+ GCC_except_table42
+ GCC_except_table44
+ GCC_except_table48
+ GCC_except_table52
+ GCC_except_table54
+ GCC_except_table61
+ GCC_except_table63
+ GCC_except_table70
+ GCC_except_table94
+ GCC_except_table96
+ GCC_except_table99
+ OBJC_IVAR_$_AnalyticsProcessor._timeSeriesPoliciesHandler
+ OBJC_IVAR_$_TimeseriesPoliciesHandler._container
+ OBJC_IVAR_$_WADeviceAnalytics_Entity_Property._filterPredicate
+ OBJC_IVAR_$_WADeviceAnalytics_Entity_Property._propertyPath
+ OBJC_IVAR_$_WADeviceAnalytics_Entity_Property._useAs
+ OBJC_IVAR_$_WADeviceAnalytics_Event._entity
+ OBJC_IVAR_$_WADeviceAnalytics_Event._entityFilter
+ OBJC_IVAR_$_WADeviceAnalytics_Event._eventType
+ OBJC_IVAR_$_WADeviceAnalytics_Event._keyPathsToFetch
+ OBJC_IVAR_$_WADeviceAnalytics_Event._properties
+ OBJC_IVAR_$_WADeviceAnalytics_Event._propertiesToFetch
+ OBJC_IVAR_$_WADeviceAnalytics_Event._relationshipKeyPathsToFetch
+ OBJC_IVAR_$_WADeviceAnalytics_Event._useAs
+ OBJC_IVAR_$_WADeviceAnalytics_EventSequence._asc
+ OBJC_IVAR_$_WADeviceAnalytics_EventSequence._endEvent
+ OBJC_IVAR_$_WADeviceAnalytics_EventSequence._endEventMO
+ OBJC_IVAR_$_WADeviceAnalytics_EventSequence._eventMOs
+ OBJC_IVAR_$_WADeviceAnalytics_EventSequence._events
+ OBJC_IVAR_$_WADeviceAnalytics_EventSequence._startEvent
+ OBJC_IVAR_$_WADeviceAnalytics_EventSequence._startEventMO
+ OBJC_IVAR_$_WAEvent._band
+ OBJC_IVAR_$_WAEvent._beaconPerHistory
+ OBJC_IVAR_$_WAEvent._beaconSchedHistory
+ OBJC_IVAR_$_WAEvent._bssid
+ OBJC_IVAR_$_WAEvent._bw
+ OBJC_IVAR_$_WAEvent._ccaHistory
+ OBJC_IVAR_$_WAEvent._channel
+ OBJC_IVAR_$_WAEvent._entity
+ OBJC_IVAR_$_WAEvent._eventDate
+ OBJC_IVAR_$_WAEvent._fwTxFramesHistory
+ OBJC_IVAR_$_WAEvent._fwTxPerHistory
+ OBJC_IVAR_$_WAEvent._motionState
+ OBJC_IVAR_$_WAEvent._noiseHistory
+ OBJC_IVAR_$_WAEvent._reason
+ OBJC_IVAR_$_WAEvent._rssi
+ OBJC_IVAR_$_WAEvent._rssiHistory
+ OBJC_IVAR_$_WAEvent._snrHistory
+ OBJC_IVAR_$_WAEvent._status
+ OBJC_IVAR_$_WAEvent._subreason
+ OBJC_IVAR_$_WAEvent._txFrameHistory
+ OBJC_IVAR_$_WAEvent._txPerHistory
+ OBJC_IVAR_$_WAEventLQMHistory._beaconPerHistory
+ OBJC_IVAR_$_WAEventLQMHistory._beaconSchedHistory
+ OBJC_IVAR_$_WAEventLQMHistory._ccaHistory
+ OBJC_IVAR_$_WAEventLQMHistory._fwTxFramesHistory
+ OBJC_IVAR_$_WAEventLQMHistory._fwTxPerHistory
+ OBJC_IVAR_$_WAEventLQMHistory._noiseHistory
+ OBJC_IVAR_$_WAEventLQMHistory._rssiHistory
+ OBJC_IVAR_$_WAEventLQMHistory._snrHistory
+ OBJC_IVAR_$_WAEventLQMHistory._txFrameHistory
+ OBJC_IVAR_$_WAEventLQMHistory._txPerHistory
+ OBJC_IVAR_$_WAEventLeave._associationDuration
+ OBJC_IVAR_$_WAEventLeave._isInVoluntary
+ OBJC_IVAR_$_WiFiAnalyticsAWDWiFiDPSNANSnapshot._nanInfraImpact
+ _Apple80211ErrToStr
+ _NSPersistentStoreStagedMigrationManagerOptionKey
+ _NSStoreModelVersionHashesKey
+ _NSStringFromClass
+ _OBJC_CLASS_$_LeaveMO
+ _OBJC_CLASS_$_NSCustomMigrationStage
+ _OBJC_CLASS_$_NSLightweightMigrationStage
+ _OBJC_CLASS_$_NSManagedObjectModelReference
+ _OBJC_CLASS_$_NSPersistentStoreCoordinator
+ _OBJC_CLASS_$_NSStagedMigrationManager
+ _OBJC_CLASS_$_TimeseriesPoliciesHandler
+ _OBJC_CLASS_$_WADeviceAnalytics_Entity_Property
+ _OBJC_CLASS_$_WADeviceAnalytics_Event
+ _OBJC_CLASS_$_WADeviceAnalytics_EventSequence
+ _OBJC_CLASS_$_WAEvent
+ _OBJC_CLASS_$_WAEventLQMHistory
+ _OBJC_CLASS_$_WAEventLeave
+ _OBJC_CLASS_$_WAMigrationUtils
+ _OBJC_METACLASS_$_LeaveMO
+ _OBJC_METACLASS_$_TimeseriesPoliciesHandler
+ _OBJC_METACLASS_$_WADeviceAnalytics_Entity_Property
+ _OBJC_METACLASS_$_WADeviceAnalytics_Event
+ _OBJC_METACLASS_$_WADeviceAnalytics_EventSequence
+ _OBJC_METACLASS_$_WAEvent
+ _OBJC_METACLASS_$_WAEventLQMHistory
+ _OBJC_METACLASS_$_WAEventLeave
+ _OBJC_METACLASS_$_WAMigrationUtils
+ __101-[WAClient updateRoamPoliciesAndSummarizeAnalyticsForNetwork:maxAgeInDays:andReply:queuedInvocation:]_block_invoke.255
+ __101-[WAClient updateRoamPoliciesAndSummarizeAnalyticsForNetwork:maxAgeInDays:andReply:queuedInvocation:]_block_invoke.258
+ __29+[UsageHelper binnedDate:as:]_block_invoke.117
+ __29+[UsageHelper binnedDate:as:]_block_invoke.118
+ __29+[UsageHelper binnedDate:as:]_block_invoke.119
+ __38-[WAClient _establishDaemonConnection]_block_invoke.194
+ __38-[WAClient _establishDaemonConnection]_block_invoke.196
+ __38-[WAClient _establishDaemonConnection]_block_invoke.199
+ __38-[WAClient _establishDaemonConnection]_block_invoke_2.195
+ __38-[WAClient _establishDaemonConnection]_block_invoke_2.197
+ __44-[WADeviceAnalyticsClient loadStoreIfNeeded]_block_invoke.62
+ __44-[WADeviceAnalyticsClient loadStoreIfNeeded]_block_invoke.91
+ __46-[WAClient _replyAllWithTimeoutErrorAndRemove]_block_invoke.219
+ __47-[WAPersistentContainer batchDelete:withError:]_block_invoke.346
+ __49-[WAClient _killDaemonAndReply:queuedInvocation:]_block_invoke.165
+ __49-[WAClient _killDaemonAndReply:queuedInvocation:]_block_invoke.168
+ __50-[WAClient _getDpsStatsandReply:queuedInvocation:]_block_invoke.158
+ __50-[WAClient _getDpsStatsandReply:queuedInvocation:]_block_invoke.162
+ __52-[WAClient _getUsageStatsandReply:queuedInvocation:]_block_invoke.274
+ __52-[WAClient _getUsageStatsandReply:queuedInvocation:]_block_invoke.278
+ __54+[WAMigrationUtils migrationManagerTo:from:withError:]_block_invoke.169
+ __56-[AnalyticsProcessor processDeferredPoliciesWithReason:]_block_invoke.262
+ __56-[AnalyticsProcessor processDeferredPoliciesWithReason:]_block_invoke_2.263
+ __56-[WAClient _clearMessageStoreAndReply:queuedInvocation:]_block_invoke.172
+ __62-[WAClient _processManagedFault:at:andReply:queuedInvocation:]_block_invoke.269
+ __62-[WAClient _processManagedFault:at:andReply:queuedInvocation:]_block_invoke.273
+ __64-[WAClient _sendMemoryPressureRequestAndReply:queuedInvocation:]_block_invoke.178
+ __65-[WAClient _triggerQueryForNWActivity:andReply:queuedInvocation:]_block_invoke.143
+ __65-[WAClient _triggerQueryForNWActivity:andReply:queuedInvocation:]_block_invoke.147
+ __68-[WAClient _getMessagesModelForGroupType:andReply:queuedInvocation:]_block_invoke.173
+ __68-[WAClient _getMessagesModelForGroupType:andReply:queuedInvocation:]_block_invoke.176
+ __68-[WAClient _signalPotentialNewIORChannelsAndReply:queuedInvocation:]_block_invoke.238
+ __68-[WAClient _signalPotentialNewIORChannelsAndReply:queuedInvocation:]_block_invoke.242
+ __69-[WADeviceAnalyticsClient processDeferredPriorityPoliciesWithReason:]_block_invoke.144
+ __70+[AnalyticsStoreProxy batchDelete:withPredicate:withFetchRequest:moc:]_block_invoke.71
+ __70-[WAClient _getDeviceAnalyticsConfigurationAndReply:queuedInvocation:]_block_invoke.250
+ __70-[WAClient _getDeviceAnalyticsConfigurationAndReply:queuedInvocation:]_block_invoke.254
+ __70-[WAClient _issueIOReportManagementCommand:andReply:queuedInvocation:]_block_invoke.264
+ __70-[WAClient _issueIOReportManagementCommand:andReply:queuedInvocation:]_block_invoke.268
+ __71-[WAClient _setDeviceAnalyticsConfiguration:andReply:queuedInvocation:]_block_invoke.234
+ __71-[WAClient _setDeviceAnalyticsConfiguration:andReply:queuedInvocation:]_block_invoke.237
+ __73-[WADeviceAnalyticsClient performPruneTestBSSes:networks:lans:withError:]_block_invoke.152
+ __74-[WAClient _triggerQueryForNWActivityWithPeers:andReply:queuedInvocation:]_block_invoke.136
+ __74-[WAClient _triggerQueryForNWActivityWithPeers:andReply:queuedInvocation:]_block_invoke.140
+ __74-[WADeviceAnalyticsClient dumpDeviceAnalyticsToFileWithFetchLimit:maxAge:]_block_invoke.163
+ __75-[WAClient _triggerDeviceAnalyticsStoreMigrationAndReply:queuedInvocation:]_block_invoke.259
+ __75-[WAClient _triggerDeviceAnalyticsStoreMigrationAndReply:queuedInvocation:]_block_invoke.263
+ __80-[WAClient _lqmCrashTracerNotifyForInterfaceWithName:andReply:queuedInvocation:]_block_invoke.224
+ __80-[WAClient _lqmCrashTracerNotifyForInterfaceWithName:andReply:queuedInvocation:]_block_invoke.227
+ __87-[WAClient _lqmCrashTracerReceiveBlock:forInterfaceWithName:andReply:queuedInvocation:]_block_invoke.228
+ __87-[WAClient _lqmCrashTracerReceiveBlock:forInterfaceWithName:andReply:queuedInvocation:]_block_invoke.231
+ __88-[WAClient _trapCrashMiniTracerDumpReadyForInterfaceWithName:andReply:queuedInvocation:]_block_invoke.220
+ __88-[WAClient _trapCrashMiniTracerDumpReadyForInterfaceWithName:andReply:queuedInvocation:]_block_invoke.223
+ __91-[WAClient _updateRoamPoliciesForSourceBssid:andUpdateRoamCache:andReply:queuedInvocation:]_block_invoke.243
+ __91-[WAClient _updateRoamPoliciesForSourceBssid:andUpdateRoamCache:andReply:queuedInvocation:]_block_invoke.247
+ __93-[WAClient _triggerDatapathDiagnosticsAndCollectUpdates:waMessage:andReply:queuedInvocation:]_block_invoke.153
+ __93-[WAClient _triggerDatapathDiagnosticsAndCollectUpdates:waMessage:andReply:queuedInvocation:]_block_invoke.157
+ __95-[WAClient convertWiFiStatsIntoPercentile:analysisGroup:groupTarget:andReply:queuedInvocation:]_block_invoke.148
+ __95-[WAClient convertWiFiStatsIntoPercentile:analysisGroup:groupTarget:andReply:queuedInvocation:]_block_invoke.152
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_NSManagedObject_$_WiFiAnalytics
+ __OBJC_$_CATEGORY_NSManagedObject_$_WiFiAnalytics
+ __OBJC_$_CLASS_METHODS_LeaveMO(CoreDataProperties)
+ __OBJC_$_CLASS_METHODS_UsagePoliciesHandler
+ __OBJC_$_CLASS_METHODS_WADeviceAnalytics_Entity_Property
+ __OBJC_$_CLASS_METHODS_WADeviceAnalytics_Event
+ __OBJC_$_CLASS_METHODS_WAEventLeave
+ __OBJC_$_CLASS_METHODS_WAMigrationUtils
+ __OBJC_$_INSTANCE_METHODS_LeaveMO
+ __OBJC_$_INSTANCE_METHODS_RoamMO
+ __OBJC_$_INSTANCE_METHODS_TimeseriesPoliciesHandler
+ __OBJC_$_INSTANCE_METHODS_WADeviceAnalytics_Entity_Property
+ __OBJC_$_INSTANCE_METHODS_WADeviceAnalytics_Event
+ __OBJC_$_INSTANCE_METHODS_WADeviceAnalytics_EventSequence
+ __OBJC_$_INSTANCE_METHODS_WAEvent
+ __OBJC_$_INSTANCE_METHODS_WAEventLQMHistory
+ __OBJC_$_INSTANCE_METHODS_WAEventLeave
+ __OBJC_$_INSTANCE_VARIABLES_TimeseriesPoliciesHandler
+ __OBJC_$_INSTANCE_VARIABLES_WADeviceAnalytics_Entity_Property
+ __OBJC_$_INSTANCE_VARIABLES_WADeviceAnalytics_Event
+ __OBJC_$_INSTANCE_VARIABLES_WADeviceAnalytics_EventSequence
+ __OBJC_$_INSTANCE_VARIABLES_WAEvent
+ __OBJC_$_INSTANCE_VARIABLES_WAEventLQMHistory
+ __OBJC_$_INSTANCE_VARIABLES_WAEventLeave
+ __OBJC_$_PROP_LIST_TimeseriesPoliciesHandler
+ __OBJC_$_PROP_LIST_WADeviceAnalytics_Entity_Property
+ __OBJC_$_PROP_LIST_WADeviceAnalytics_Event
+ __OBJC_$_PROP_LIST_WADeviceAnalytics_EventSequence
+ __OBJC_$_PROP_LIST_WAEvent
+ __OBJC_$_PROP_LIST_WAEventLQMHistory
+ __OBJC_$_PROP_LIST_WAEventLeave
+ __OBJC_CLASS_RO_$_LeaveMO
+ __OBJC_CLASS_RO_$_TimeseriesPoliciesHandler
+ __OBJC_CLASS_RO_$_WADeviceAnalytics_Entity_Property
+ __OBJC_CLASS_RO_$_WADeviceAnalytics_Event
+ __OBJC_CLASS_RO_$_WADeviceAnalytics_EventSequence
+ __OBJC_CLASS_RO_$_WAEvent
+ __OBJC_CLASS_RO_$_WAEventLQMHistory
+ __OBJC_CLASS_RO_$_WAEventLeave
+ __OBJC_CLASS_RO_$_WAMigrationUtils
+ __OBJC_METACLASS_RO_$_LeaveMO
+ __OBJC_METACLASS_RO_$_TimeseriesPoliciesHandler
+ __OBJC_METACLASS_RO_$_WADeviceAnalytics_Entity_Property
+ __OBJC_METACLASS_RO_$_WADeviceAnalytics_Event
+ __OBJC_METACLASS_RO_$_WADeviceAnalytics_EventSequence
+ __OBJC_METACLASS_RO_$_WAEvent
+ __OBJC_METACLASS_RO_$_WAEventLQMHistory
+ __OBJC_METACLASS_RO_$_WAEventLeave
+ __OBJC_METACLASS_RO_$_WAMigrationUtils
+ __OBJC_PROTOCOL_REFERENCE_$_NSSecureCoding
+ ___29+[UsageHelper binnedDate:as:]_block_invoke
+ ___33+[UsageHelper dateFormatterQueue]_block_invoke
+ ___40+[WAUtil enableCoreDataConcurrencyDebug]_block_invoke
+ ___41-[WADeviceAnalyticsClient initWithStore:]_block_invoke
+ ___44+[WAMigrationUtils modelWithHash:withError:]_block_invoke
+ ___47+[LinkChangePolicyHandler processJoinEvent:on:]_block_invoke
+ ___48-[AnalyticsReader isBandRelevantForSSID:onBand:]_block_invoke
+ ___50+[WADeviceAnalytics_Event eventsIn:withPredicate:]_block_invoke
+ ___53-[AnalyticsProcessor processCachedFaultsAndResetMoc:]_block_invoke
+ ___54+[WAMigrationUtils migrationManagerTo:from:withError:]_block_invoke
+ ___54-[UsagePoliciesHandler updateAutoLeaveRssiWithReason:]_block_invoke
+ ___56-[AnalyticsProcessor processDeferredPoliciesWithReason:]_block_invoke_3
+ ___56-[WADeviceAnalyticsClient isBandRelevantForSSID:onBand:]_block_invoke
+ ___57+[WAMigrationUtils remodelJoinReasonOnContext:withError:]_block_invoke
+ ___70+[WADeviceAnalyticsClient sharedDeviceAnalyticsClientWithCustomStore:]_block_invoke
+ ___70-[AnalyticsReader eventSequencesFor:since:until:sortingAsc:withError:]_block_invoke
+ ___71-[AnalyticsProcessor event:andResetMoc:andRunPostProcessing:withError:]_block_invoke
+ ___74-[WAClient submitEvent:andDeferReclaimMem:andRunPostProcessing:withError:]_block_invoke
+ ___78-[AnalyticsStoreFileWriter exportEntityToCSV:batchSize:maxAge:toURL:fileDate:]_block_invoke
+ ___78-[WADeviceAnalyticsClient eventSequencesFor:since:until:sortingAsc:withError:]_block_invoke
+ ___79+[WAMigrationUtils copyRoamTargetColumnsAddMissingRoamRelationships:withError:]_block_invoke
+ ___83-[WADeviceAnalyticsClient event:andDeferReclaimMem:andRunPostProcessing:withError:]_block_invoke
+ ___98-[WADeviceAnalyticsClient asyncAddEvent:andDeferReclaimMem:andRunPostProcessing:uponCompletionDo:]_block_invoke
+ ___block_descriptor_32_e25_q24?0"NSURL"8"NSURL"16l
+ ___block_descriptor_32_e39_q24?0"NSDictionary"8"NSDictionary"16l
+ ___block_descriptor_40_e65_B32?0"NSStagedMigrationManager"8"NSCustomMigrationStage"16^24l
+ ___block_descriptor_40_e8_32s_e28_v24?0"NSFetchRequest"8^16l
+ ___block_descriptor_48_e8_32r40r_e20_v20?0B8"NSError"12l
+ ___block_descriptor_48_e8_32s40s_e50_v32?0"NSString"8"WADeviceAnalytics_Event"16^B24l
+ ___block_descriptor_48_e8_32s_e28_v24?0"NSFetchRequest"8^16l
+ ___block_descriptor_56_e8_32s40s_e5_v8?0l
+ ___block_descriptor_58_e8_32s40r48r_e5_v8?0l
+ ___block_descriptor_58_e8_32s40s48bs_e5_v8?0l
+ ___block_descriptor_58_e8_32s40s48r_e5_v8?0l
+ ___block_descriptor_64_e8_32s40r48r_e5_v8?0l
+ ___block_descriptor_72_e8_32s40s48s56r64r_e5_v8?0l
+ ___block_descriptor_81_e8_32s40s48s56s64r72r_e5_v8?0l
+ ___block_descriptor_96_e8_32s40s48s56s64s72r_e5_v8?0l
+ ___copy_helper_block_e8_32r40r
+ ___destroy_helper_block_e8_32r40r
+ __block_literal_global.116
+ __block_literal_global.138
+ __block_literal_global.145
+ __block_literal_global.150
+ __block_literal_global.155
+ __block_literal_global.160
+ __block_literal_global.175
+ __block_literal_global.222
+ __block_literal_global.226
+ __block_literal_global.230
+ __block_literal_global.236
+ __block_literal_global.240
+ __block_literal_global.245
+ __block_literal_global.252
+ __block_literal_global.257
+ __block_literal_global.261
+ __block_literal_global.266
+ __block_literal_global.271
+ __block_literal_global.272
+ __block_literal_global.276
+ _convertLinkChangeReasonToString
+ _objc_msgSend$_allAttributes
+ _objc_msgSend$_calculateTDEdgeParamsVersion
+ _objc_msgSend$_dhcpEventOnBssid:ssid:serverInfo:at:with:andDeferReclaimMem:
+ _objc_msgSend$_diagnosticEventAt:with:andDeferReclaimMem:
+ _objc_msgSend$_event:andDeferReclaimMem:andRunPostProcessing:withError:
+ _objc_msgSend$_eventSequencesFor:withSequenceStartEvents:withSequenceEndEvents:withSequenceEvents:since:until:sortingAsc:forExport:withError:
+ _objc_msgSend$_geoTagEventOnBssid:ssid:lat:lon:at:andDeferReclaimMem:andRunPostProcessing:
+ _objc_msgSend$_getCurrentAutoLeaveRssiPolicyType
+ _objc_msgSend$_joinEventOnBssid:ssid:at:with:andDeferReclaimMem:andRunPostProcessing:
+ _objc_msgSend$_linkTestEventOn:at:with:andDeferReclaimMem:
+ _objc_msgSend$_lqmEvent:on:at:andDeferReclaimMem:
+ _objc_msgSend$_prunableEntitiesWithDate
+ _objc_msgSend$_recoveryEventOnBssid:at:with:andDeferReclaimMem:
+ _objc_msgSend$_removeKnownNetworkEvent:at:andDeferReclaimMem:
+ _objc_msgSend$_scanResultEventWith:ssid:whileOn:at:with:andDeferReclaimMem:
+ _objc_msgSend$_updateBSS:withParsedBeacon:andDeferReclaimMem:
+ _objc_msgSend$_updateIsBandResidencyLow:forBand:onNetwork:counters:
+ _objc_msgSend$_updateNetwork:switchedFrom:at:andDeferReclaimMem:
+ _objc_msgSend$addMissingRecoveryRelationships:withError:
+ _objc_msgSend$analyticsProcessorObj
+ _objc_msgSend$associationDuration
+ _objc_msgSend$asyncAddEvent:andDeferReclaimMem:andRunPostProcessing:uponCompletionDo:
+ _objc_msgSend$autoLeaveRssiTelemetry
+ _objc_msgSend$availableEventsWithError:
+ _objc_msgSend$canRunContextAwareTDPolicyNow
+ _objc_msgSend$canRunPolicyAtCurrentTimeForPolicyType:timespan:
+ _objc_msgSend$checkRejoinAfterLeaveEvent:In:
+ _objc_msgSend$compare:options:
+ _objc_msgSend$configureContextAwareTDEventsToFetchWithError:
+ _objc_msgSend$conformsToProtocol:
+ _objc_msgSend$contentsOfDirectoryAtURL:includingPropertiesForKeys:options:error:
+ _objc_msgSend$copyRoamTargetColumnsAddMissingRoamRelationships:withError:
+ _objc_msgSend$dateFormatterQueue
+ _objc_msgSend$datedProperty
+ _objc_msgSend$defaultCStringEncoding
+ _objc_msgSend$defaultKeysAllowedOnCustomerInstalls
+ _objc_msgSend$dictionaryForCA
+ _objc_msgSend$dictionaryRepresentationFor:
+ _objc_msgSend$dictionaryWithValuesForKeys:
+ _objc_msgSend$enableCoreDataConcurrencyDebug
+ _objc_msgSend$endEvent
+ _objc_msgSend$entityFilter
+ _objc_msgSend$entityVersionHashesByName
+ _objc_msgSend$evaluateWithObject:
+ _objc_msgSend$event:andDeferReclaimMem:andRunPostProcessing:withError:
+ _objc_msgSend$event:andResetMoc:andRunPostProcessing:withError:
+ _objc_msgSend$eventDescription:from:withError:
+ _objc_msgSend$eventNameForCA
+ _objc_msgSend$eventSequencesFor:since:until:sortingAsc:forExport:withError:
+ _objc_msgSend$eventSequencesFor:since:until:sortingAsc:withError:
+ _objc_msgSend$eventType
+ _objc_msgSend$events
+ _objc_msgSend$eventsIn:withPredicate:
+ _objc_msgSend$fetchDatedEvents:since:until:ascending:withError:
+ _objc_msgSend$filterArrayForDottedKeyPaths:
+ _objc_msgSend$filterArrayForKeys:
+ _objc_msgSend$findEdgeBSSFromRoamEventBeforeLeaveEvent:In:
+ _objc_msgSend$findEdgeBSSIn:byCheckingLeaveEventsUntil:
+ _objc_msgSend$findEventsIn:aroundIndex:noEarlierThan:noLaterThan:withPredicate:findingAll:
+ _objc_msgSend$findNextLeaveEventFrom:In:
+ _objc_msgSend$findRoamEventBeforeLeaveEvent:In:
+ _objc_msgSend$initWithCalendarIdentifier:
+ _objc_msgSend$initWithCurrentModelReference:nextModelReference:
+ _objc_msgSend$initWithEntity:
+ _objc_msgSend$initWithMigrationStages:
+ _objc_msgSend$initWithModel:versionChecksum:
+ _objc_msgSend$initWithStartRecord:endRecord:sequenceRecords:asc:forEvents:forExport:
+ _objc_msgSend$initWithStore:
+ _objc_msgSend$initWithUsedPropertiesFromUsedEvent:
+ _objc_msgSend$initWithVersionChecksums:
+ _objc_msgSend$is2GHzResidencyLow
+ _objc_msgSend$is5GHzResidencyLow
+ _objc_msgSend$is6GHzResidencyLow
+ _objc_msgSend$isBandRelevantForSSID:onBand:
+ _objc_msgSend$isContextAwareTDPolicyExecutionIntervalSufficient
+ _objc_msgSend$isContextAwareTDPolicyLastWeekWiFiUsageSufficient
+ _objc_msgSend$isEdgeForLeaveTelemetry
+ _objc_msgSend$isInVoluntary
+ _objc_msgSend$isSubclassOfClass:
+ _objc_msgSend$isWork
+ _objc_msgSend$joinFailureAsString:
+ _objc_msgSend$joinReasonAsString:
+ _objc_msgSend$keyPathsToFetch
+ _objc_msgSend$leaveReasonAsString:
+ _objc_msgSend$longValue
+ _objc_msgSend$mapOldJoinReason:andWAManualAssociationTypeMaskToJoinReason:
+ _objc_msgSend$metadataForPersistentStoreOfType:URL:options:error:
+ _objc_msgSend$migrationManagerTo:from:withError:
+ _objc_msgSend$modelWithHash:withError:
+ _objc_msgSend$motionStateAsString:
+ _objc_msgSend$noiseHistory
+ _objc_msgSend$notPredicateWithSubpredicate:
+ _objc_msgSend$numberWithLong:
+ _objc_msgSend$orPredicateWithSubpredicates:
+ _objc_msgSend$performSelector:withObject:
+ _objc_msgSend$predicateForIsSubEntity
+ _objc_msgSend$processCachedFaultsAndResetMoc:
+ _objc_msgSend$processEventOnPersistentContainer:andRunPostprocessing:withError:
+ _objc_msgSend$processJoinEvent:on:
+ _objc_msgSend$properties
+ _objc_msgSend$propertiesToFetch
+ _objc_msgSend$propertyPath
+ _objc_msgSend$propertyWith:
+ _objc_msgSend$reasonForRunning
+ _objc_msgSend$referenceForModel:withError:
+ _objc_msgSend$remodelJoinReasonOnContext:withError:
+ _objc_msgSend$resetAllInstancesUsageToZero:forTimeSpan:
+ _objc_msgSend$reverseObjectEnumerator
+ _objc_msgSend$sequenceEdgeEventsIn:
+ _objc_msgSend$sequenceEndEventsIn:
+ _objc_msgSend$sequenceEventsIn:
+ _objc_msgSend$sequenceStartEventsIn:
+ _objc_msgSend$setAsc:
+ _objc_msgSend$setAssocDuration:
+ _objc_msgSend$setAssociationDuration:
+ _objc_msgSend$setAutoLeaveRssiTelemetry:
+ _objc_msgSend$setBeaconPerHistory:
+ _objc_msgSend$setBeaconSchedHistory:
+ _objc_msgSend$setBw:
+ _objc_msgSend$setCachedParamsWithBssid:ssid:
+ _objc_msgSend$setCcaHistory:
+ _objc_msgSend$setChannelWidth:
+ _objc_msgSend$setDidMigrateHandler:
+ _objc_msgSend$setEndEvent:
+ _objc_msgSend$setEndEventMO:
+ _objc_msgSend$setEntityFilter:
+ _objc_msgSend$setEventMOs:
+ _objc_msgSend$setEventType:
+ _objc_msgSend$setEvents:
+ _objc_msgSend$setFwTxFramesHistory:
+ _objc_msgSend$setFwTxPerHistory:
+ _objc_msgSend$setIs2GHzResidencyLow:
+ _objc_msgSend$setIs5GHzResidencyLow:
+ _objc_msgSend$setIs6GHzResidencyLow:
+ _objc_msgSend$setIsEdgeForLeaveTelemetry:
+ _objc_msgSend$setIsInVoluntary:
+ _objc_msgSend$setKeyPathsToFetch:
+ _objc_msgSend$setLabel:
+ _objc_msgSend$setNoiseHistory:
+ _objc_msgSend$setProperties:
+ _objc_msgSend$setPropertiesToFetch:withError:
+ _objc_msgSend$setPropertyPath:
+ _objc_msgSend$setRelationshipKeyPathsToFetch:
+ _objc_msgSend$setRssiHistory:
+ _objc_msgSend$setSnrHistory:
+ _objc_msgSend$setStartEvent:
+ _objc_msgSend$setStartEventMO:
+ _objc_msgSend$setSubReason:
+ _objc_msgSend$setSubreason:
+ _objc_msgSend$setTdEdgeParamsVersion:
+ _objc_msgSend$setTxFrameHistory:
+ _objc_msgSend$setTxPerHistory:
+ _objc_msgSend$shallowCopyOfUsedEventsIn:
+ _objc_msgSend$sharedDeviceAnalyticsClientWithCustomStore:
+ _objc_msgSend$sortUsingSelector:
+ _objc_msgSend$sortedArrayUsingComparator:
+ _objc_msgSend$stagedMigrationManagerIfNeededForMOM:andStore:withError:
+ _objc_msgSend$startEvent
+ _objc_msgSend$subarrayWithRange:
+ _objc_msgSend$submitBSSEventsFor:
+ _objc_msgSend$submitEvent:andDeferReclaimMem:andRunPostProcessing:withError:
+ _objc_msgSend$submitEvent:async:andDeferReclaimMem:andRunPostProcessing:uponCompletionDo:
+ _objc_msgSend$submitNetworkEventsFor:
+ _objc_msgSend$subreason
+ _objc_msgSend$superclass
+ _objc_msgSend$supportsSecureCoding
+ _objc_msgSend$tdEdgeParamsVersion
+ _objc_msgSend$tdEdgeParamsVersionAsString:
+ _objc_msgSend$timeSeriesPoliciesHandler
+ _objc_msgSend$timeSinceLastPruning
+ _objc_msgSend$timeSpanSelectorToString:
+ _objc_msgSend$totalWiFiUsageInTimeSpan:around:
+ _objc_msgSend$tryToMigrate:using:withError:
+ _objc_msgSend$unusedSuperEntityProperties
+ _objc_msgSend$updateAutoLeaveRssiWithReason:
+ _objc_msgSend$updateBSSMOWithEdgeBSSSet:tdEdgeParamsVersion:withError:
+ _objc_msgSend$updateBandResidencyWithReason:
+ _objc_msgSend$updateCachedParamsIfNeeded:
+ _objc_msgSend$updateContextAwareTDPolicies:
+ _objc_msgSend$updateEdgeBssWithReason:at:timeSpan:
+ _objc_msgSend$updatePoliciesTableWithPolicyType:reason:dateLessThen:object:timeSpan:
+ _objc_msgSend$updatePoliciesTableWithReason:withPolicyType:withOutcome:
+ _objc_msgSend$upperEdge
+ _objc_msgSend$useAsDescription:
+ _objc_msgSend$useAsEvent:inEvents:withError:
+ _objc_msgSend$useEventAsSequenceEnd
+ _objc_msgSend$useEventAsSequenceEvent
+ _objc_msgSend$useEventAsSequenceStart
+ _objc_msgSend$usedPropertiesDescription
+ _objc_msgSend$validateEntityForGroupbyRequest:
+ _objc_msgSend$versionChecksum
+ _property_getAttributes
- +[EventLeaveNetwork processRecord:bssid:ssid:withPersistentContainer:andRunPostprocessing:]
- +[LinkChangePolicyHandler processJoinEvent:]
- +[WADeviceAnalyticsLeaveRecord(CoreDataProperties) fetchRequest]
- -[AnalyticsProcessor leaveEventOnBssid:ssid:at:with:andResetMoc:andRunPostProcessing:]
- -[AnalyticsProcessor processCachedFaultsAndResetCache:andResetMoc:]
- -[AnalyticsProcessor roamEvent:at:andResetMoc:andRunPostProcessing:withError:]
- -[UsagePoliciesHandler updatePoliciesTableWithReason:dateLessThen:object:timeSpan:]
- -[WAClient submitEvent:at:andDeferReclaimMem:andRunPostProcessing:withError:]
- -[WADeviceAnalyticsClient immediateProcessCachedFaultsAndDeferReclaimMem:]
- -[WADeviceAnalyticsClient init]
- -[WADeviceAnalyticsClient leaveEventOnBssid:ssid:at:with:]
- -[WADeviceAnalyticsClient leaveEventOnBssid:ssid:at:with:andDeferReclaimMem:]
- -[WADeviceAnalyticsClient roamEvent:at:]
- -[WADeviceAnalyticsClient roamEvent:at:andDeferReclaimMem:andRunPostProcessing:]
- -[WADeviceAnalyticsClient roamEvent:at:andDeferReclaimMem:andRunPostProcessing:withError:]
- -[WAEventRoamStatus beaconPerHistory]
- -[WAEventRoamStatus beaconSchedHistory]
- -[WAEventRoamStatus ccaHistory]
- -[WAEventRoamStatus fwTxFramesHistory]
- -[WAEventRoamStatus fwTxPerHistory]
- -[WAEventRoamStatus initWithDriverEvent:andDeviceCapabilities:]
- -[WAEventRoamStatus initWithDriverEvent:andDeviceCapabilities:withError:]
- -[WAEventRoamStatus motionState]
- -[WAEventRoamStatus noiseHistory]
- -[WAEventRoamStatus processEventAt:withPersistentContainer:andRunPostprocessing:withError:]
- -[WAEventRoamStatus reason]
- -[WAEventRoamStatus rssiHistory]
- -[WAEventRoamStatus setBeaconPerHistory:]
- -[WAEventRoamStatus setBeaconSchedHistory:]
- -[WAEventRoamStatus setCcaHistory:]
- -[WAEventRoamStatus setFwTxFramesHistory:]
- -[WAEventRoamStatus setFwTxPerHistory:]
- -[WAEventRoamStatus setNoiseHistory:]
- -[WAEventRoamStatus setReason:]
- -[WAEventRoamStatus setRssiHistory:]
- -[WAEventRoamStatus setSnrHistory:]
- -[WAEventRoamStatus setStatus:]
- -[WAEventRoamStatus setTxFrameHistory:]
- -[WAEventRoamStatus setTxPerHistory:]
- -[WAEventRoamStatus snrHistory]
- -[WAEventRoamStatus status]
- -[WAEventRoamStatus submitEventToCA]
- -[WAEventRoamStatus txFrameHistory]
- -[WAEventRoamStatus txPerHistory]
- GCC_except_table100
- GCC_except_table104
- GCC_except_table106
- GCC_except_table113
- GCC_except_table122
- GCC_except_table126
- GCC_except_table131
- GCC_except_table132
- GCC_except_table134
- GCC_except_table140
- GCC_except_table144
- GCC_except_table146
- GCC_except_table147
- GCC_except_table153
- GCC_except_table158
- GCC_except_table166
- GCC_except_table170
- GCC_except_table172
- GCC_except_table176
- GCC_except_table178
- GCC_except_table182
- GCC_except_table184
- GCC_except_table190
- GCC_except_table196
- GCC_except_table202
- GCC_except_table208
- GCC_except_table213
- GCC_except_table24
- GCC_except_table258
- GCC_except_table26
- GCC_except_table28
- GCC_except_table32
- GCC_except_table34
- GCC_except_table36
- GCC_except_table71
- GCC_except_table77
- GCC_except_table79
- GCC_except_table86
- GCC_except_table87
- GCC_except_table88
- GCC_except_table89
- GCC_except_table91
- OBJC_IVAR_$_WAEventRoamStatus._associatedDur
- OBJC_IVAR_$_WAEventRoamStatus._bandsInNetwork
- OBJC_IVAR_$_WAEventRoamStatus._beaconPerHistory
- OBJC_IVAR_$_WAEventRoamStatus._beaconSchedHistory
- OBJC_IVAR_$_WAEventRoamStatus._ccaHistory
- OBJC_IVAR_$_WAEventRoamStatus._ccaInt
- OBJC_IVAR_$_WAEventRoamStatus._ccaOthers
- OBJC_IVAR_$_WAEventRoamStatus._ccaTotal
- OBJC_IVAR_$_WAEventRoamStatus._deviceIs6eCapable
- OBJC_IVAR_$_WAEventRoamStatus._driverRoamProfile
- OBJC_IVAR_$_WAEventRoamStatus._flags
- OBJC_IVAR_$_WAEventRoamStatus._fwTxFramesHistory
- OBJC_IVAR_$_WAEventRoamStatus._fwTxPerHistory
- OBJC_IVAR_$_WAEventRoamStatus._hasAssociatedDur
- OBJC_IVAR_$_WAEventRoamStatus._hasCcaInt
- OBJC_IVAR_$_WAEventRoamStatus._hasCcaOthers
- OBJC_IVAR_$_WAEventRoamStatus._hasCcaTotal
- OBJC_IVAR_$_WAEventRoamStatus._hasHostReason
- OBJC_IVAR_$_WAEventRoamStatus._hasLateRoam
- OBJC_IVAR_$_WAEventRoamStatus._hasMotionState
- OBJC_IVAR_$_WAEventRoamStatus._hasOriginBcnPer
- OBJC_IVAR_$_WAEventRoamStatus._hasOriginChannelScore
- OBJC_IVAR_$_WAEventRoamStatus._hasOriginFwTxPer
- OBJC_IVAR_$_WAEventRoamStatus._hasOriginTxPer
- OBJC_IVAR_$_WAEventRoamStatus._hasVoipActive
- OBJC_IVAR_$_WAEventRoamStatus._hostReason
- OBJC_IVAR_$_WAEventRoamStatus._lateRoam
- OBJC_IVAR_$_WAEventRoamStatus._motionState
- OBJC_IVAR_$_WAEventRoamStatus._noiseHistory
- OBJC_IVAR_$_WAEventRoamStatus._originBcnPer
- OBJC_IVAR_$_WAEventRoamStatus._originChannelScore
- OBJC_IVAR_$_WAEventRoamStatus._originFwTxPer
- OBJC_IVAR_$_WAEventRoamStatus._originTxPer
- OBJC_IVAR_$_WAEventRoamStatus._reason
- OBJC_IVAR_$_WAEventRoamStatus._roamCache
- OBJC_IVAR_$_WAEventRoamStatus._roamScanDuration
- OBJC_IVAR_$_WAEventRoamStatus._rssiHistory
- OBJC_IVAR_$_WAEventRoamStatus._scannedChannelCount
- OBJC_IVAR_$_WAEventRoamStatus._snrHistory
- OBJC_IVAR_$_WAEventRoamStatus._sourceAKMs
- OBJC_IVAR_$_WAEventRoamStatus._sourceAuth
- OBJC_IVAR_$_WAEventRoamStatus._sourceBssid
- OBJC_IVAR_$_WAEventRoamStatus._sourcePhyMode
- OBJC_IVAR_$_WAEventRoamStatus._status
- OBJC_IVAR_$_WAEventRoamStatus._targetAKMs
- OBJC_IVAR_$_WAEventRoamStatus._targetApProfile
- OBJC_IVAR_$_WAEventRoamStatus._targetAuth
- OBJC_IVAR_$_WAEventRoamStatus._targetBssid
- OBJC_IVAR_$_WAEventRoamStatus._targetPhyMode
- OBJC_IVAR_$_WAEventRoamStatus._txFrameHistory
- OBJC_IVAR_$_WAEventRoamStatus._txPerHistory
- OBJC_IVAR_$_WAEventRoamStatus._voipActive
- _OBJC_CLASS_$_EventLeaveNetwork
- _OBJC_CLASS_$_NSMutableOrderedSet
- _OBJC_CLASS_$_WADeviceAnalyticsLeaveRecord
- _OBJC_METACLASS_$_EventLeaveNetwork
- _OBJC_METACLASS_$_WADeviceAnalyticsLeaveRecord
- __101-[WAClient updateRoamPoliciesAndSummarizeAnalyticsForNetwork:maxAgeInDays:andReply:queuedInvocation:]_block_invoke.254
- __101-[WAClient updateRoamPoliciesAndSummarizeAnalyticsForNetwork:maxAgeInDays:andReply:queuedInvocation:]_block_invoke.257
- __38-[WAClient _establishDaemonConnection]_block_invoke.193
- __38-[WAClient _establishDaemonConnection]_block_invoke.195
- __38-[WAClient _establishDaemonConnection]_block_invoke.197
- __38-[WAClient _establishDaemonConnection]_block_invoke_2.194
- __38-[WAClient _establishDaemonConnection]_block_invoke_2.196
- __44-[WADeviceAnalyticsClient loadStoreIfNeeded]_block_invoke.57
- __44-[WADeviceAnalyticsClient loadStoreIfNeeded]_block_invoke.86
- __46-[WAClient _replyAllWithTimeoutErrorAndRemove]_block_invoke.218
- __47-[WAPersistentContainer batchDelete:withError:]_block_invoke.312
- __49-[WAClient _killDaemonAndReply:queuedInvocation:]_block_invoke.164
- __49-[WAClient _killDaemonAndReply:queuedInvocation:]_block_invoke.167
- __50-[WAClient _getDpsStatsandReply:queuedInvocation:]_block_invoke.157
- __50-[WAClient _getDpsStatsandReply:queuedInvocation:]_block_invoke.160
- __52-[WAClient _getUsageStatsandReply:queuedInvocation:]_block_invoke.273
- __52-[WAClient _getUsageStatsandReply:queuedInvocation:]_block_invoke.276
- __56-[AnalyticsProcessor processDeferredPoliciesWithReason:]_block_invoke.260
- __56-[WAClient _clearMessageStoreAndReply:queuedInvocation:]_block_invoke.170
- __62-[WAClient _processManagedFault:at:andReply:queuedInvocation:]_block_invoke.268
- __62-[WAClient _processManagedFault:at:andReply:queuedInvocation:]_block_invoke.271
- __64-[WAClient _sendMemoryPressureRequestAndReply:queuedInvocation:]_block_invoke.176
- __65-[WAClient _triggerQueryForNWActivity:andReply:queuedInvocation:]_block_invoke.142
- __65-[WAClient _triggerQueryForNWActivity:andReply:queuedInvocation:]_block_invoke.145
- __68-[WAClient _getMessagesModelForGroupType:andReply:queuedInvocation:]_block_invoke.172
- __68-[WAClient _getMessagesModelForGroupType:andReply:queuedInvocation:]_block_invoke.175
- __68-[WAClient _signalPotentialNewIORChannelsAndReply:queuedInvocation:]_block_invoke.237
- __68-[WAClient _signalPotentialNewIORChannelsAndReply:queuedInvocation:]_block_invoke.240
- __69-[WADeviceAnalyticsClient processDeferredPriorityPoliciesWithReason:]_block_invoke.138
- __70+[AnalyticsStoreProxy batchDelete:withPredicate:withFetchRequest:moc:]_block_invoke.64
- __70-[WAClient _getDeviceAnalyticsConfigurationAndReply:queuedInvocation:]_block_invoke.249
- __70-[WAClient _getDeviceAnalyticsConfigurationAndReply:queuedInvocation:]_block_invoke.252
- __70-[WAClient _issueIOReportManagementCommand:andReply:queuedInvocation:]_block_invoke.263
- __70-[WAClient _issueIOReportManagementCommand:andReply:queuedInvocation:]_block_invoke.266
- __71-[WAClient _setDeviceAnalyticsConfiguration:andReply:queuedInvocation:]_block_invoke.233
- __71-[WAClient _setDeviceAnalyticsConfiguration:andReply:queuedInvocation:]_block_invoke.236
- __74-[WAClient _triggerQueryForNWActivityWithPeers:andReply:queuedInvocation:]_block_invoke.135
- __74-[WAClient _triggerQueryForNWActivityWithPeers:andReply:queuedInvocation:]_block_invoke.138
- __74-[WADeviceAnalyticsClient dumpDeviceAnalyticsToFileWithFetchLimit:maxAge:]_block_invoke.152
- __75-[WAClient _triggerDeviceAnalyticsStoreMigrationAndReply:queuedInvocation:]_block_invoke.258
- __75-[WAClient _triggerDeviceAnalyticsStoreMigrationAndReply:queuedInvocation:]_block_invoke.261
- __80-[WAClient _lqmCrashTracerNotifyForInterfaceWithName:andReply:queuedInvocation:]_block_invoke.223
- __80-[WAClient _lqmCrashTracerNotifyForInterfaceWithName:andReply:queuedInvocation:]_block_invoke.226
- __87-[WAClient _lqmCrashTracerReceiveBlock:forInterfaceWithName:andReply:queuedInvocation:]_block_invoke.227
- __87-[WAClient _lqmCrashTracerReceiveBlock:forInterfaceWithName:andReply:queuedInvocation:]_block_invoke.230
- __88-[WAClient _trapCrashMiniTracerDumpReadyForInterfaceWithName:andReply:queuedInvocation:]_block_invoke.219
- __88-[WAClient _trapCrashMiniTracerDumpReadyForInterfaceWithName:andReply:queuedInvocation:]_block_invoke.222
- __91-[WAClient _updateRoamPoliciesForSourceBssid:andUpdateRoamCache:andReply:queuedInvocation:]_block_invoke.242
- __91-[WAClient _updateRoamPoliciesForSourceBssid:andUpdateRoamCache:andReply:queuedInvocation:]_block_invoke.245
- __93-[WAClient _triggerDatapathDiagnosticsAndCollectUpdates:waMessage:andReply:queuedInvocation:]_block_invoke.152
- __93-[WAClient _triggerDatapathDiagnosticsAndCollectUpdates:waMessage:andReply:queuedInvocation:]_block_invoke.155
- __95-[WAClient convertWiFiStatsIntoPercentile:analysisGroup:groupTarget:andReply:queuedInvocation:]_block_invoke.147
- __95-[WAClient convertWiFiStatsIntoPercentile:analysisGroup:groupTarget:andReply:queuedInvocation:]_block_invoke.150
- __OBJC_$_CLASS_METHODS_EventLeaveNetwork
- __OBJC_$_CLASS_METHODS_WADeviceAnalyticsLeaveRecord(CoreDataProperties)
- __OBJC_CLASS_RO_$_EventLeaveNetwork
- __OBJC_CLASS_RO_$_WADeviceAnalyticsLeaveRecord
- __OBJC_METACLASS_RO_$_EventLeaveNetwork
- __OBJC_METACLASS_RO_$_WADeviceAnalyticsLeaveRecord
- ___31-[WADeviceAnalyticsClient init]_block_invoke
- ___44+[LinkChangePolicyHandler processJoinEvent:]_block_invoke
- ___54+[WADeviceAnalyticsClient sharedDeviceAnalyticsClient]_block_invoke
- ___67-[AnalyticsProcessor processCachedFaultsAndResetCache:andResetMoc:]_block_invoke
- ___74-[WADeviceAnalyticsClient immediateProcessCachedFaultsAndDeferReclaimMem:]_block_invoke
- ___77-[WADeviceAnalyticsClient leaveEventOnBssid:ssid:at:with:andDeferReclaimMem:]_block_invoke
- ___78-[AnalyticsProcessor roamEvent:at:andResetMoc:andRunPostProcessing:withError:]_block_invoke
- ___86-[AnalyticsProcessor leaveEventOnBssid:ssid:at:with:andResetMoc:andRunPostProcessing:]_block_invoke
- ___90-[WADeviceAnalyticsClient roamEvent:at:andDeferReclaimMem:andRunPostProcessing:withError:]_block_invoke
- ___block_descriptor_49_e8_32s40r_e5_v8?0l
- ___block_descriptor_59_e8_32s40r48r_e5_v8?0l
- ___block_descriptor_74_e8_32s40s48s56r64r_e5_v8?0l
- __block_literal_global.137
- __block_literal_global.144
- __block_literal_global.149
- __block_literal_global.154
- __block_literal_global.159
- __block_literal_global.174
- __block_literal_global.221
- __block_literal_global.225
- __block_literal_global.229
- __block_literal_global.235
- __block_literal_global.239
- __block_literal_global.244
- __block_literal_global.251
- __block_literal_global.256
- __block_literal_global.260
- __block_literal_global.265
- __block_literal_global.267
- __block_literal_global.270
- __block_literal_global.275
- _kWAMessageKeyApProfile
- _kWAMessageKeyAssociationState
- _kWAMessageKeyIsDriverAvailabilityNonFatal
- _kWAMessageKeyReasonString
- _kWAMessageKeyRecoveryLatency
- _kWAMessageKeySubReason
- _kWAMessageKeySubReasonString
- _kWAMessageKeyTimeBetweenFailure
- _kWAMessageKeyTotalNumberOfJoinAttempts
- _kWAMessageKeyWPSMfgElement
- _kWAMessageKeyWPSPrimaryConfigMethods
- _kWAMessageKeyWPSPrimaryDeviceNameData
- _kWAMessageKeyWPSPrimaryDeviceNameElement
- _kWAMessageKeyWPSPrimaryDeviceTypeCategory
- _kWAMessageKeyWPSPrimaryDeviceTypeSubCategory
- _kWAMessageKeyWPSResponseType
- _kWAMessageMetricNameWatchdogEvent
- _objc_msgSend$fwReason
- _objc_msgSend$initWithDriverEvent:andDeviceCapabilities:withError:
- _objc_msgSend$leaveEventOnBssid:ssid:at:with:andDeferReclaimMem:
- _objc_msgSend$leaveEventOnBssid:ssid:at:with:andResetMoc:andRunPostProcessing:
- _objc_msgSend$orderedSetWithObject:
- _objc_msgSend$processCachedFaultsAndResetCache:andResetMoc:
- _objc_msgSend$processEventAt:withPersistentContainer:andRunPostprocessing:withError:
- _objc_msgSend$processJoinEvent:
- _objc_msgSend$roamEvent:at:andDeferReclaimMem:andRunPostProcessing:withError:
- _objc_msgSend$roamEvent:at:andResetMoc:andRunPostProcessing:withError:
- _objc_msgSend$setFwReason:
- _objc_msgSend$setTargetChannelWidth:
- _objc_msgSend$success
- _objc_msgSend$updatePoliciesTableWithReason:dateLessThen:object:timeSpan:
- _objc_retainAutoreleaseReturnValue
- _sqrt
- _symbolic _____ s5UInt8V

```

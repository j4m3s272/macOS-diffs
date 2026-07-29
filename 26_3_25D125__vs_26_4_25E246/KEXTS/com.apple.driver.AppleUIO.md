## com.apple.driver.AppleUIO

> `com.apple.driver.AppleUIO`

```diff

-119.80.2.0.0
-  __TEXT.__cstring: 0x976
+127.101.1.0.0
+  __TEXT.__cstring: 0xdf7
   __TEXT.__const: 0x10
-  __TEXT_EXEC.__text: 0x29a8
+  __TEXT_EXEC.__text: 0x3364
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0x168
-  __DATA.__common: 0xe0
+  __DATA.__common: 0x118
   __DATA.__bss: 0x4
-  __DATA_CONST.__auth_got: 0x158
-  __DATA_CONST.__got: 0x50
-  __DATA_CONST.__mod_init_func: 0x20
-  __DATA_CONST.__mod_term_func: 0x20
-  __DATA_CONST.__const: 0x2b68
-  __DATA_CONST.__kalloc_type: 0x100
-  UUID: 6EA6953B-72A2-306B-999B-AF924D77B6B7
-  Functions: 107
-  Symbols:   526
+  __DATA_CONST.__auth_got: 0x1a8
+  __DATA_CONST.__got: 0x68
+  __DATA_CONST.__mod_init_func: 0x28
+  __DATA_CONST.__mod_term_func: 0x28
+  __DATA_CONST.__const: 0x2ed0
+  __DATA_CONST.__kalloc_type: 0x140
+  UUID: 4B0B2EFB-8A32-3214-B7C8-CC6C25E1C677
+  Functions: 135
+  Symbols:   590
   CStrings:  0
 
Symbols:
+ _GLOBAL__sub_I_AppleUIOPCIDARTVMAllocator.cpp
+ _IORecursiveLockHaveLock
+ _IORecursiveLockLock
+ _IORecursiveLockUnlock
+ _ZN26AppleUIOPCIDARTVMAllocator4initEP8IOMapperj.cold.1
+ __ZL30AppleUIOPCIDARTVMAllocator_ktv
+ __ZN11AppleUIOMem11getDVARangeEPyS0_
+ __ZN11AppleUIOMem14reportDVARangeEyy
+ __ZN11AppleUIOMem7fMaxDVAE
+ __ZN11AppleUIOMem7fMinDVAE
+ __ZN17IODARTVMAllocator11findVMSpaceEj
+ __ZN17IODARTVMAllocator11findVMSpaceEjPjS0_
+ __ZN17IODARTVMAllocator12_isInVMSpaceEP13IODARTVMSpacejPjS2_
+ __ZN17IODARTVMAllocator13_lockHaveLockEv
+ __ZN17IODARTVMAllocator14_registerSpaceEP13IODARTVMSpace
+ __ZN17IODARTVMAllocator15isCacheHitValidEPK18IOMemoryDescriptorjj
+ __ZN17IODARTVMAllocator16_unregisterSpaceEP13IODARTVMSpace
+ __ZN17IODARTVMAllocator26vmspaceTree_RB_FIND_ByBaseEPNS_11vmspaceTreeEj
+ __ZN17IODARTVMAllocator5_lockEv
+ __ZN17IODARTVMAllocator7_unlockEv
+ __ZN18IOMemoryDescriptor10setContextEP8OSObject
+ __ZN18IOMemoryDescriptor18getPhysicalAddressEv
+ __ZN21AppleUIOMemUserClient15getBaseVirtAddrEPy
+ __ZN21AppleUIOMemUserClient24externalMethodDispatchedEP8OSObjectPvP25IOExternalMethodArguments
+ __ZN21AppleUIOPCIUserClient9mapUIOMemEv
+ __ZN24IODARTVMAllocatorGeneric10gMetaClassE
+ __ZN24IODARTVMAllocatorGeneric15vmAllocReservedEjjjjjb
+ __ZN24IODARTVMAllocatorGeneric18copyAllocationInfoEjP20IODARTAllocationInfoPj
+ __ZN24IODARTVMAllocatorGeneric4freeEv
+ __ZN24IODARTVMAllocatorGeneric6vmFreeEP13IODARTVMSpace
+ __ZN24IODARTVMAllocatorGeneric6vmFreeEjj
+ __ZN24IODARTVMAllocatorGeneric9vmReserveEjj
+ __ZN24IODARTVMAllocatorGenericC2EPK11OSMetaClass
+ __ZN24IODARTVMAllocatorGenericD2Ev
+ __ZN26AppleUIOPCIDARTVMAllocator10gMetaClassE
+ __ZN26AppleUIOPCIDARTVMAllocator10superClassE
+ __ZN26AppleUIOPCIDARTVMAllocator4initEP8IOMapperj
+ __ZN26AppleUIOPCIDARTVMAllocator7vmAllocEjjjP12IODMACommandjjb
+ __ZN26AppleUIOPCIDARTVMAllocator9MetaClassC1Ev
+ __ZN26AppleUIOPCIDARTVMAllocator9MetaClassC2Ev
+ __ZN26AppleUIOPCIDARTVMAllocator9MetaClassD0Ev
+ __ZN26AppleUIOPCIDARTVMAllocator9MetaClassD1Ev
+ __ZN26AppleUIOPCIDARTVMAllocator9forMapperEP8IOMapperj
+ __ZN26AppleUIOPCIDARTVMAllocator9metaClassE
+ __ZN26AppleUIOPCIDARTVMAllocatorC1EPK11OSMetaClass
+ __ZN26AppleUIOPCIDARTVMAllocatorC1Ev
+ __ZN26AppleUIOPCIDARTVMAllocatorC2EPK11OSMetaClass
+ __ZN26AppleUIOPCIDARTVMAllocatorC2Ev
+ __ZN26AppleUIOPCIDARTVMAllocatorD0Ev
+ __ZN26AppleUIOPCIDARTVMAllocatorD1Ev
+ __ZN26AppleUIOPCIDARTVMAllocatorD2Ev
+ __ZN26AppleUIOPCIDARTVMAllocatordlEPvm
+ __ZN26AppleUIOPCIDARTVMAllocatornwEm
+ __ZN8OSNumber10withNumberEyj
+ __ZN8OSNumber9metaClassE
+ __ZN8OSObject8DispatchE5IORPC
+ __ZNK18IOMemoryDescriptor11copyContextEv
+ __ZNK26AppleUIOPCIDARTVMAllocator12getMetaClassEv
+ __ZNK26AppleUIOPCIDARTVMAllocator9MetaClass5allocEv
+ __ZTV24IODARTVMAllocatorGeneric
+ __ZTV26AppleUIOPCIDARTVMAllocator
+ __ZTVN26AppleUIOPCIDARTVMAllocator9MetaClassE
+ __ZZN21AppleUIOMemUserClient14externalMethodEjP31IOExternalMethodArgumentsOpaqueE13dispatchArray
+ _panic
- __ZN21AppleUIOPCIUserClient13getMemoryIOVAEPy

```

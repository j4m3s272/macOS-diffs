## libhwtrace.dylib

> `/usr/lib/libhwtrace.dylib`

```diff

-133.40.7.0.0
-  __TEXT.__text: 0x212830
-  __TEXT.__auth_stubs: 0x1640
-  __TEXT.__const: 0x1ae970
-  __TEXT.__cstring: 0x19ea4
-  __TEXT.__oslogstring: 0x71a
-  __TEXT.__gcc_except_tab: 0x304
-  __TEXT.__unwind_info: 0x2b00
-  __TEXT.__eh_frame: 0x98
+133.100.90.0.0
+  __TEXT.__text: 0x218b08
+  __TEXT.__auth_stubs: 0x1630
+  __TEXT.__const: 0x111220
+  __TEXT.__cstring: 0x18a53
+  __TEXT.__oslogstring: 0x99b
+  __TEXT.__gcc_except_tab: 0x378
+  __TEXT.__unwind_info: 0x29a0
+  __TEXT.__eh_frame: 0x48
+  __TEXT.__objc_classname: 0x1
   __TEXT.__objc_methname: 0xa9
   __TEXT.__objc_stubs: 0x120
-  __DATA_CONST.__got: 0x80
-  __DATA_CONST.__const: 0x48b10
+  __DATA_CONST.__got: 0x78
+  __DATA_CONST.__const: 0x45fe8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x48
-  __AUTH_CONST.__auth_got: 0xb30
+  __AUTH_CONST.__auth_got: 0xb28
   __AUTH_CONST.__auth_ptr: 0x28
-  __AUTH_CONST.__const: 0x65b0
-  __AUTH_CONST.__cfstring: 0x300
+  __AUTH_CONST.__const: 0x6208
+  __AUTH_CONST.__cfstring: 0x2e0
   __AUTH.__data: 0x18
   __DATA.__objc_classrefs: 0x18
-  __DATA.__data: 0x68
-  __DATA.__bss: 0xaa8
-  __DATA.__common: 0x16b
+  __DATA.__data: 0x58
+  __DATA.__bss: 0xa30
+  __DATA.__common: 0x170
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
+  - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /System/Library/PrivateFrameworks/ktrace.framework/Versions/A/ktrace
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libRosetta.dylib

   - /usr/lib/libamsupport.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libcompression.dylib
-  - /usr/lib/libncurses.5.4.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  UUID: B54FC5E3-5CAB-373C-8398-7D0FCA560E35
-  Functions: 4270
-  Symbols:   567
+  UUID: A186B420-7EC7-33AD-8245-61E44C452A9A
+  Functions: 4107
+  Symbols:   573
   CStrings:  0
 
Symbols:
+ _CFGetTypeID
+ _CFNumberGetTypeID
+ __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE6appendEmc
+ __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE6insertEmPKcm
+ _analytics_send_event_lazy
+ _dispatch_data_create_map
+ _hwtrace_cursor_counter_ratio
+ _hwtrace_cursor_seek
+ _hwtrace_describe_ktrace_chunk
+ _hwtrace_live_recording_system_options_set_cpmu_capture
+ _hwtrace_live_recording_system_options_set_energy_capture
+ _hwtrace_load_options_set_progress_callback
+ _hwtrace_range_exception_level
+ _hwtrace_recording_save_options_set_progress_callback
+ _hwtrace_segment_offset_4CoreSymbolication
+ _hwtrace_segment_section_load_address
+ _hwtrace_segment_section_name
+ _hwtrace_segment_used_iter
+ _hwtrace_system_is_decodable
+ _objc_retainBlock
+ _wmemchr
+ _xpc_dictionary_create
+ _xpc_dictionary_set_double
+ _xpc_dictionary_set_int64
+ _xpc_dictionary_set_string
+ _xpc_dictionary_set_uint64
- _CFBooleanGetValue
- __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE5eraseEmm
- __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE6__initEPKcm
- __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE6appendEPKc
- __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE6assignEPKc
- __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE6assignEPKcm
- __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE6insertEmPKc
- __ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE6resizeEmc
- _del_curterm
- _dyld_image_content_for_section
- _hwtrace_live_recording_system_options_set_counter_dump
- _hwtrace_recording_save_to_ktrace
- _hwtrace_recording_save_to_path
- _hwtrace_section_load_address
- _hwtrace_section_name
- _hwtrace_task_segment
- _memset_pattern16
- _set_curterm
- _setupterm
- _tigetnum

```

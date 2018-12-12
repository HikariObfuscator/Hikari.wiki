  Pass ``-enable-fco`` to enable.FCO uses a json configuration to resolve symbols.  
  For example ``{"AAAA":"BBBB"}`` means the pass should replace a call to function ``AAAA`` with a call to the result of ``dlsym(RTLD_DEFAULT,"BBBB")``  
  By default configuration is loaded from ``~/Hikari/SymbolConfig.json``  
  Pass ``fcoconfig=PATH`` to override


# Warning
  On Darwin Platform , ``__DARWIN_ALIAS_C`` mess up symbols in LLVM IR.  
  For example ``open`` might has symbol name ``\0x01_open$UNIX2003``.In which case corresponding json config would be ``{"\0x01_open$UNIX2003":"open"}``  
  You should dump IR with ``-S -emit-llvm`` and build ``fcoconfig`` accordingly  

# Sample Configuration
```json
{
  "objc_msgSend": "objc_msgSend",
  "NSLog": "NSLog",
  "objc_msgSendSuper2": "objc_msgSendSuper2",
  "sel_registerName": "sel_registerName",
  "class_replaceMethod": "class_replaceMethod",
  "objc_getClass": "objc_getClass",
  "task_get_exception_ports": "task_get_exception_ports",
  "getpid": "getpid",
  "mach_task_self":"mach_task_self",
  "isatty": "isatty",
  "ioctl": "ioctl",
  "syscall": "syscall"
}
```
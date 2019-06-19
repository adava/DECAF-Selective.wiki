* * *

Interfaces
==========

> DECAF provides many event-driven interfaces to make instrumentation easier. There are two kinds of interfaces.The first is callback for you to insert instrumentation code at specific event. Another set of interfaces is used as utils to get information of guest os or read memory from guest OS.

1 Callback interfaces
---------------------

> To get a better understanding of these interfaces, a basic understanding of QEMU translation part is needed,please see [qemu](http://wiki.qemu.org/Manual) for more details.

### 1.1 Callback types

1.  **VMI callback**
    
    > it’s defined in /shared/vmi\_callback.h:VMI\_callback\_type\_t VMI\_CREATEPROC\_CB: invoked when eprocess structure is created
    

> VMI\_REMOVEPROC\_CB: invoked when delete the process
> 
> VMI\_LOADMODULE\_CB: invoked when dll or driver is loaded
> 
> VMI\_LOADMAINMODULE\_CB: invoked when process starts to run
> 
> VMI\_PROCESSBEGIN\_CB: alias of VMI\_LOADMAINMODULE\_CB
> 
> 2.  **Instruction callback**
> 
> it’s defined in /shared/DECAF\_callback\_common.h:DECAF\_callback\_type\_t This callback instruments guest operating system at instruction level.
> 
> DECAF\_BLOCK\_BEGIN\_CB : invoked at the start of the block.
> 
> DECAF\_BLOCK\_END\_CB: invoked at the end of the block.
> 
> DECAF\_INSN\_BEGIN\_CB: invoked before this instruction is executed
> 
> DECAF\_INSN\_END\_CB:invoked after this instruction is executed
> 
> 3.  **Mem read/write callback** it’s defined in /shared/DECAF\_callback\_common.h:DECAF\_callback\_type\_t

DECAF\_MEM\_READ\_CB :invoked when the memory read operation has been done

DECAF\_MEM\_WRITE\_CB:invoked when the memory write operation has been done

> 4.  **Keystroke callback**

it’s defined in /shared/DECAF\_callback\_common.h:DECAF\_callback\_type\_t

DECAF\_KEYSTROKE\_CB:invoked when system read a keystroke from ps2 driver.

> 5.  **EIP check callback**

DECAF\_EIP\_CHECK\_CB: for every function call, it will invoked this callback before it jump to target function specified by EIP. This is used to check if this EIP is tainted when you specify some taint source. If it’s tainted, it usually means exploit happens.

> 6.  **network callback** it’s defined in /shared/DECAF\_callback\_common.h:DECAF\_callback\_type\_t

DECAF\_NIC\_REC\_CB:invoked when network card receives data.

DECAF\_NIC\_SEND\_CB:invoked when network card sends data.

Currently, DECAF’s implementation of network callback is based on NE2000 network card. So, when you write plugins using network callback ,please use NE2000 network card when you start DECAF by specifying “-device ne2k\_pci,netdev=mynet”.

### 1.2 Callback register/unregister function

> To use above callback, you should firstly register callback. Before you unload your plugin, please make sure this callback is unregistered. Or it may cause unexpected crash.
> 
> To register/unregister VMI callback types, you should use the following code:

        DECAF\_Handle VMI\_register\_callback(procmod\_callback\_type\_t cb\_type, procmod\_callback\_func\_t cb\_func, int \*cb\_cond );

        int VMI\_unregister\_callback(procmod\_callback\_type\_t cb\_type, DECAF\_Handle handle); \`\`\`

> To register/unregister other callback types, you should use the following code:

\`\`\` DECAF\_Handle DECAF\_register\_callback( DECAF\_callback\_type\_t cb\_type, DECAF\_callback\_func\_t cb\_func, int \*cb\_cond );

int DECAF\_unregister\_callback(DECAF\_callback\_type\_t cb\_type, DECAF\_Handle handle);

\`\`\`

> For block begin/end callback ,you can also use the following for a high performance.

\`\`\` DECAF\_Handle DECAF\_registerOptimizedBlockBeginCallback( DECAF\_callback\_func\_t cb\_func, int \*cb\_cond, gva\_t addr, OCB\_t type);

DECAF\_Handle DECAF\_registerOptimizedBlockEndCallback( DECAF\_callback\_func\_t cb\_func, int \*cb\_cond, gva\_t from, gva\_t to);

int DECAF\_unregisterOptimizedBlockBeginCallback(DECAF\_Handle handle);

int DECAF\_unregisterOptimizedBlockEndCallback(DECAF\_Handle handle);

\`\`\`

### 1.3 API Hook interfaces

> DECAF provides interfaces to hook any api in guest os. You can find the detailed description of these interfaces in **/DECAF/shared/hookapi.h**

\`\`\` uintptr\_t hookapi\_hook\_function\_byname(const char \*mod,const char \*func,int is\_global,target\_ulong cr3,hook\_proc\_t fnhook,void \*opaque,uint32\_t sizeof\_opaque);

void hookapi\_remove\_hook(uintptr\_t handle);

uintptr\_t hookapi\_hook\_return(target\_ulong pc,hook\_proc\_t fnhook, void \*opaque, uint32\_t sizeof\_opaque);

uintptr\_t hookapi\_hook\_function(int is\_global, target\_ulong pc, target\_ulong cr3, hook\_proc\_t fnhook, void \*opaque, uint32\_t sizeof\_opaque );

\`\`\`

2 Utils
-------

> As you see in the [sample plugins](http://code.google.com/p/decaf-platform/wiki/decaf_plugins), you registered a **DECAF\_INSN\_BEGIN\_CB** callback, but what can you do in your handler **my\_insn\_begin\_callback** ? The utils interfaces is supposed to help you get more about guest os.You can find these definitions in **DECAF/shared/DECAF\_main.c/h** or **DECAF/shared/vmi.h/vmi\_c\_wrapper.h**. Now,We make a short table for these utils.

1.  Utils for read/write memory from/to guest OS \`\`\` /\*given a virtual address of guest os, get the corresponded physical address _/ gpa\_t DECAF\_get\_phys\_addr(CPUState_ env, gva\_t addr);
    
    DECAF\_errno\_t DECAF\_memory\_rw(CPUState\* env, uint32\_t addr, void \*buf, int len,int is\_write);
    
    DECAF\_errno\_t DECAF\_memory\_rw\_with\_cr3(CPUState\* env, target\_ulong cr3,gva\_t addr, void \*buf, int len, int is\_write);
    
    DECAF\_errno\_t DECAF\_read\_mem(CPUState\* env, gva\_t vaddr, int len, void \*buf);
    
    DECAF\_errno\_t DECAF\_write\_mem(CPUState\* env, gva\_t vaddr, int len, void \*buf);
    
    DECAF\_errno\_t DECAF\_read\_mem\_with\_cr3(CPUState\* env, target\_ulong cr3,gva\_t vaddr, int len, void \*buf);
    
    DECAF\_errno\_t DECAF\_write\_mem\_with\_cr3(CPUState\* env, target\_ulong cr3,gva\_t vaddr, int len, void \*buf);
    
    DECAF\_get\_page\_access(CPUState\* env, gva\_t addr);
    

\`\`\` 1. Utils for get OS-level semantics VMI component is implemented using c++. You can use the c++ interfaces from vmi.h in your plugin if you can handle c/c++ mix programming well. Also you can use the exported c interfaces defined in vmi\_c\_wrapper.h.

**c++ interfaces** \`\`\`

module \* VMI\_find\_module\_by\_pc(target\_ulong pc, target\_ulong pgd, target\_ulong \*base);

module \* VMI\_find\_module\_by\_name(const char \*name, target\_ulong pgd, target\_ulong \*base);

module \* VMI\_find\_module\_by\_base(target\_ulong pgd, uint32\_t base);

process \* VMI\_find\_process\_by\_pid(uint32\_t pid);

process \* VMI\_find\_process\_by\_pgd(uint32\_t pgd);

process\* VMI\_find\_process\_by\_name(char \*name); \`\`\`

**c interfaces**

\`\`\`

/// @ingroup semantics /// locate the module that a given instruction belongs to /// @param eip virtual address of a given instruction /// @param cr3 memory space id: physical address of page table /// @param proc process name (output argument) /// @param tm return tmodinfo\_t structure extern int VMI\_locate\_module\_c(gva\_t eip, gva\_t cr3, char proc\[\],tmodinfo\_t \*tm);

//extern int checkcr3(uint32\_t cr3, uint32\_t eip, uint32\_t tracepid, char \*name, // int len, uint32\_t \* offset);

extern int VMI\_locate\_module\_byname\_c(const char \*name, uint32\_t pid,tmodinfo\_t \* tm);

extern int VMI\_find\_cr3\_by\_pid\_c(uint32\_t pid);

extern int VMI\_find\_pid\_by\_cr3\_c(uint32\_t cr3);

extern int VMI\_find\_pid\_by\_name\_c(char\* proc\_name);

/// @ingroup semantics /// find process given a memory space id /// @param cr3 memory space id: physical address of page table /// @param proc process name (output argument) /// @param pid process pid (output argument) /// @return number of modules in this process extern int VMI\_find\_process\_by\_cr3\_c(uint32\_t cr3, char proc\_name\[\], size\_t len, uint32\_t _pid); /_ find process name and CR3 using the PID as search key \*/ extern int VMI\_find\_process\_by\_pid\_c(uint32\_t pid, char proc\_name\[\], size\_t len, uint32\_t \*cr3);

extern int VMI\_get\_proc\_modules\_c(uint32\_t pid, uint32\_t mod\_no, tmodinfo\_t \*buf);

extern int VMI\_get\_all\_processes\_count\_c(void); /\* Create array with info about all processes running in system \*/ extern int VMI\_find\_all\_processes\_info\_c(size\_t num\_proc, procinfo\_t \*arr);

//Aravind - added to get the number of loaded modules for the process. This is needed to create the memory required by get\_proc\_modules extern int VMI\_get\_loaded\_modules\_count\_c(uint32\_t pid); //end - Aravind

/// @ingroup semantics /// @return the current thread id. If for some reason, this operation /// is not successful, the return value is set to -1. /// This function only works in Windows XP for Now. extern int VMI\_get\_current\_tid\_c(CPUState\* env);

//0 unknown 1 windows 2 linux extern int VMI\_get\_guest\_version\_c(void);

\`\`\`
Starting from this section, we explain the high level ideas (explained in the previous sections) by walking through the code. We start our explanation from the Qemu “main” function. The main execution loop of QEMU is in a function named cpu_exec. This function is called in a subtle way. The call trace to this function starts from pc_init_pci function for x86 architecture. This function itself is the init function for an abstraction object called QEMUMachine. After initialization, Qemu calls this function in the “main” through a machine->init  call (line 3397, vl.c).
Setting pc_init_pci as the init function of QEMUMachine happens even before calling QEMU “main” function. Qemu sets a constructor function that will be called automatically before loading the main module.  This constructor calls register_module_init function to register QEMUMachine objects with their pc_init_pci function . Figure 3 shows the execution trace in the .init constructor of the main module. find_type finds the relevant abstraction struct, QEMUMachine in this case, and sets the function pointer.
The reason Qemu works as above is to be as platform neutral as possible. Many of the previous initializations is based on the configurations that happen at compile time even before executin Qemu.
![](../blob/master/docs/fig3.png?raw=true)

**Figure 3.** .init execution


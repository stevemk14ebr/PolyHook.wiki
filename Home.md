**Welcome to the PolyHook Wiki**
This page contains the How-To portion of the project

# Setup - Using PolyHook

0. PolyHook is a header and cpp only library, it does not create a .dll or .lib

1. PolyHook relies on a modified branch of [Capstone](https://github.com/aquynh/capstone). To use PolyHook you must download this modified branch, which can be found [Here](https://github.com/stevemk14ebr/capstone)

2. Follow the build instruction for capstone to generate the .lib files

3. Place the entire capstone folder after building into the PolyHook folder, example structure:
   
> - PolyHook (folder)

>   - Capstone (folder)

>   - PolyHook (folder)

>   - PolyHook.sln

>   - README.md
   
5. The example PolyHook project should now compile, if you want to use PolyHook in your own project copy PolyHook.h and PolyHook.cpp into your project and then include Capstone.h and link against capstone.lib

# Hook Types and Implementation
* _**x86 Detour**_
    * E9 Relative Jump

    * Performs code relocation

    * Uses a Capstone as length disassembler to avoid corrupting instructions

* _**x64 Detour**_
   * FF,25 Relative Absolute Jump, reads 64bit address from address pointed to jmp [RIP+Disp]

   * Performs code relocation, including RIP relative code

   * Uses Capstone as length disassembler  to avoid corrupting instructions

   * Allocates trampoline within 2GB of source to support 32bit relative instructions

* _**Virtual Function Detour**_
   * Performs either x86 or x64 detour on the function pointed at by the vtable

* _**Virtual Function Pointer Swap**_
   * Replaces the function pointed to by the vtable with a pointer to the hook

* _**Virtual Table Pointer Swap**_
   * Allocates a new virtual table, copies all the virtual function pointers into the new vtable, changes the virtual function pointer for the source to the hook function, then swaps the old vtable pointer to the newly allocated one

* _**IAT Hook**_
   * Walks the import address table, finds the source function, swaps the pointer to the source with a pointer to the hook
    
* _**VEH INT3 Hook**_
   * Uses an INT3 breakpoint to generate an exception, catches the exception, changes the instruction pointer to the target where the user can do whatever, and restores the protection using a C++ RAII object.




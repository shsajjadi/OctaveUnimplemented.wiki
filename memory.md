# Memory Information (Available only on Microsoft Windows).

### Installation
Use the following command to build memory.oct :
> mkoctfile memory.cc -DPSAPI_VERSION=1 -lpsapi


### Usage

    memory
    userview = memory
    [userview, systemview] = memory

Without requesting any output the function will display the following information:

- Maximum Possible Array
- Memory Available for All Arrays
- Memory Used By Octave
- Physical Memory (RAM)

If one output argument is requested the following information will be returned in a structure _userview_:

- Maximum Possible Array
- Memory Available for All Arrays
- Memory Used By Octave

If _systemview_ also is requested the following information is returned:
- Available Virtual Address Space
- Total Virtual Address Space
- Available System Memory
- Available Physical Memory (RAM)
- Total Physical Memory (RAM)

All values are of type double and are measured in bytes.

Explanation of memory measures [1]:

- Total Virtual Address Space

The size of the user-mode portion of the virtual address space of Octave. This value depends on the type of process, the type of processor, and the configuration of the operating system. For example, this value is approximately 2 GB for most 32-bit processes on an x86 processor and approximately 3 GB for 32-bit processes that are large address aware running on a system with 4-gigabyte tuning enabled.
- Available Virtual Address Space

The amount of free (i.e. unreserved and uncommitted) memory currently in the user-mode portion of the virtual address space of Octave.
- Total Physical Memory (RAM)

The amount of actual physical memory (RAM).
- Available Physical Memory (RAM)

The amount of physical memory currently available. This is the amount of physical memory that can be immediately reused without having to write its contents to disk first.
- Available System Memory

The amount of memory (from overall size of RAM and page file) available to be committed by the system without extending the pagefiles.
- Maximum Possible Array

The minimum of the largest contiguous free space in virtual address space and the available system memory.
- Memory Available for All Arrays

It is the minimum of the available virtual address space and the available system memory.
- Memory Used By Octave

Total amount of memory that has been privately committed for Octave plus non-writable physical memory related to exe and dlls plus physical memory related to memory mapped files.

[1] For more information refer to Win32 API documentation.
The problem has gone. The latest version (1.20) no longer needs this patch and is now disabled in the build/make file. I don't know why it happened, and I don't know why it no longer happens :) I am still interested in this problem, it is pretty weird, I may be able to use the archived source code to explain it, and maybe there is a fix... 

The Amos Pro Compiler (apcmp) running on Kickstart 3.1 can crash with large projects, AmigaOS 4.1 fixes this and works correctly without crashing. MemTrailer fixes it on 3.1: https://aminet.net/search?query=memtrailer

The build/make file contains

	failat 21
	memtrailer 64

I have reviewed fixing this in the apcmp source code but cannot find a problem to fix. AmigaOS 4.1 runs apcmp correctly, so I am unable to use its debugger/disassembler. I went through the source code, found the section, Françios even comments "Perfect" at this point, you can see markers at the beginning and the end of the allocations, and a chunk of debug code, it usually works fine and I can not "see" a problem to fix. Just adding larger buffers has no effect. I am unable to test Kickstart 3.2 at this time.

`https://aminet.net/util/boot/MemTrailer.lha`


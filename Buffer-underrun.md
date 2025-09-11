The buffer underrun bug has haunted FxBox since version 1.7's upgrade. The previous versions were not interactive, playing a wave was an isolated activity and there was no realtime processing. There is now a quantum/packet audio buffer driven by the vertical blank interrupts of the Amiga and lots of chopping things up really quickly which gives FxBox its "realtime interactivity" - but there are buffer under-runs causing clicks, why? I experimented with far too many concepts and re-arrangements inside AMOS itself thinking my code was flawed, It did make things better, but after reading in the TURBO extension about its Vbl Wait command (as opposed to Wait Vbl in AMOS) I knew that something needed confirming. I decided to disect the vertical blank system in the AMOS Professional assembly files to find out why, and I did.

The reason it creates a buffer underrun is that the "Every n Gosub x" command does not use the vertical blank interrupt at all. When trying to improve the vertical blank system I found out how it is connected, the Every command is not "synchronized" at all, it uses the same code that detects Ctrl-C, in the Test_PaSaut method - it runs its "test" code just before every gosub, loop, repeat, goto, for..next etc. command, checking sporadically if the vertical blank has already passed the n counter, gosubbing with the current context if it has, with Every 1 vbl the use of a Procedure creates an extra hop on D7 which is lost as it would unfold on the next vbl, but we already took it with the Every command, so only a Gosub can be used when Every is set to 1 - there is then no Stack usage, so Set Stack can be 0. The Every command the way it is just can't "hit" every blank at the precision FxBox needs. The simple AMOS code below exposes this visually: warning, causes flashing... the 50 or 60 fps flashing will jitter and show a full white screen when you don't want it to, it should strobe smoothly but does not:

    Every 1 Gosub FLSH
    COUNT=0
    Repeat
       Locate 0,0 : Print COUNT
       Print Inkey$
    Until Scancode<>0
    End 

    FLSH:
    If TGL
       Palette 0,$FFF
       TGL=False
    Else 
       Palette 0,$0
       TGL=True
    End If 
    Inc COUNT
    Every On 
    Return 

The solution:
Tracing in the source code one can see Test_Force, Test_Normal and Test_PaSaut doing the work, search for "Test_", "Test_Force" and "bitevery" in all the AMOS Professional assembly files and you may be able to pick them out, they look like this:

    ; - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    ; 					GOSUB
    ; - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    	Lib_Par InGosub
    InGosub
    ; - - - - - - - - - - - - -
    	tst.b	T_Actualise(a5)
    	bmi.s	TGosub
    RGosub	bsr	GetLabel
    	beq	LbNDef
    Gos2:	move.l	BasA3(a5),-(a3)
    	move.l	a6,-(a3)
    	move.l	#"Gosb",-(a3)
    	cmp.l	MinLoop(a5),a3	
    	bcs	OofStack
    	move.l	a3,PLoop(a5)
    	IFNE	Debug
    	move.l	a3,Chr_Debug(a5)
    	ENDC
    	move.l	a3,BasA3(a5)
    	move.l	d0,a6
    	rts
    TGosub:	bsr	Test_Force
    	bra.s	RGosub

There is no way to change the Every command to synchronize without a knock-on effect. The Music Extension source code has an example of adding a real interrupt to VBLRout. For the Every command #bitevery is set in ActuMask(a5) and then pulled out with Actualize(a5), I need to experiment with these for a real gosub to happen from a new "Sync Gosub x" command added from an extension, and then double test and watch AMOS trash memory and registers, oh joy, but I understand how those flips happen, AMOS constantly context switches D7 and A5 and this needs to be accounted for in the compiler as well.
Running with Set Stack 0 on Every vertical blank does not support certain aspects of the context flip as they happen on the vertical blank as well. This is more than a week-end project and will need stability testing accompanied with more research, luckily I've already got a custom extension built just for FxBox so I can extend upon this. Then, hopfully this will be exact, there is a constant 20ms latency in PAL and 16ms in NTSC, there is no way to decrease this further, but 96000hz is fully working over the network and the interface is smooth, the graphics are synchronized with the audio playback, or is that the other way round?

The other idea is using the Amiga's hardware Co-Processor (the Copper) to drive this, but I have absolutely no idea how to make that happen in AMOS yet!

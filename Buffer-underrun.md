usually a larger buffer helps. it is a weird problem as amos doesn't do "long background sound" it only allows a single swap interupt which you have to catch in amos code, assign the next Sam Swap, then wait again for Sam Swapped, it doesn't play long samples by itself.

fxbox uses its own vertical blank interrupt that sets this Sam Swap with the assumption a Sam Swapped is needed at that point in time. Sam Swapped is only read to check if the buffer has passed already (the underrun), not used to syncronize the next swap, forcing the next 20ms block. the VST is exact, and shows the same jitter micron, different to the tearing sound or crackles with the monitor sync issue in games and not a hardware syncronization issue. my imagination is showing me a cycling buffer that then needs to catch up with itself. I'm not willing to do exact experiments here, i could use the VST plugin code to measure it I guess, but if I get the exact value and fix it, it is not a fix, and it probably couldn't be exact really the way I see it, possibly behaving differently on each setup. its still an experiment, I will try the 49.92 - it would be good to know the ntsc refresh rate if its not 60hz. I don't know where this information comes from. later I have to support more monitor rates...

[geraintwilliams](https://github.com/geraintwilliams)
[on Feb 22, 2026](https://github.com/marc365/FxBox/issues/14#issuecomment-3940778259) via email
Hi MarcForcing an Amiga (50Hz PAL) to display on a monitor set at a slightly different refresh rate, or managing the 50Hz/60Hz sync in emulation, often causes stuttering or lag, specifically because the true Amiga PAL frequency is 49.92 Hz Maybe this will help with your issue ;)G Sent from my iPhoneOn 21 Feb 2026, at 10:44 pm, marc365 ***@***.***> wrote:﻿marc365 left a comment ([marc365/FxBox#14](https://github.com/marc365/FxBox/issues/14))

I am still researching. some experiments showed this happens at a regular interval. my new theory is that something in amos tiggers a vertical blank wait, and I say something as the investigation hasn't shown exactly what it is. I've conceived of a hack, my idea is that this stealing of a vertical black is fine, but it isn't incrementing VBLcount/VBLOcount - the part of the system that handles the On Every 1 Gosub... command. so when it returns fxbox has to wait for another vertical blank pass creating the jitter at that micron.

I use a 50hz monitor. when using a different graphics card this problem appears, sometimes I can make it go away. I believe it is a configuration issue that can be resolved, there is a new -0.2Hz option for experimenting. this audio glitch does not affect the actual output, single channel is fine only the effect "preview" for stereo, quad and multi mode with all 4 channels (caps lock) has a cycling noise "sometimes" depending on a few factors, an artifact of emulation maybe. It is only a preview of the effect, and doesn't affect recording or network output, it is not in the "data" but something in the "timing". results are not consistent.

The previous versions were not interactive, playing a wave was an isolated activity and there was no realtime processing. There is now a quantum/packet audio buffer driven by the vertical blank interrupts of the Amiga and lots of chopping things up really quickly which gives FxBox its "realtime interactivity" - but there are buffer under-runs causing clicks, why? I experimented with far too many concepts and re-arrangements inside AMOS itself thinking my code was flawed, It did make things better, but after reading in the TURBO extension about its Vbl Wait command (as opposed to Wait Vbl in AMOS) I knew that something needed confirming. I decided to disect the vertical blank system in the AMOS Professional assembly files to find out why, and I did.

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

After another deep dive into this synchronization issue i have been looking at why the amiga input handler is given a task priority of 100 - testing shows that if i change this to under 51 it locks the system up on load, but why 51, is that the vertical bank, but what about ntsc? and why the choice of 100 for the priorities? There is a second ln_pri set on the VBL task, which is also 100 but the AMOSPro_Music.Lib has the VBL task with a 0 priority. so I tested the Every Test code that strobes the screen on AMOS 1.2 and AMOS 1.3 - 1.2 cannot do it, it will strobe a few times and then just stop. on 1.3 it can only do it while the mouse is moving, i've not confirmed if the underrun happens, but it explains the link with the input handler, so I have some more experiments to do.

I have also completely deconstructed the AMOSPro_Music.Lib - I been able to build a compatible Lib that only supports samples and sample banks, the music code and envelope synth stuff is all gone, allowing the VBL code to be completely removed. I can see that I can send it an array of memory addresses for the Sam Swap feature, but this may then desynchronize with the graphics system in fxbox, the experiments continue...
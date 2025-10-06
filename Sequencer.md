there is a "continuous play" rule in fxbox, for some basic live sequencing techniques, bank swapping and reloading on the fly shouldn't interfere with playback and everything stays in time.
i have visualized more "live" techniques with cross-faders, "sample staging", visual counters/count downs, auto mixing, multiple effects on independent channels etc. but have to remind myself that this is an 8-bit system, for precision in that domain, so i must contain myself. but I have visualized a type of sequencer that can do something other types don't and at the same time doesn't replace them but will work with them. a type of 4 channel non-linear editor, where everything would be played at a master sample rate and bpm.

it can be accomplished with an extension to the macro system, a command sequencer - there would be the need to set the length, divisions, and bpm manually not from any sample data.
a sequence would basically be a macro but running "in-time" on each division the next command would be executed, a blank line runs no command.
 - to extend this a whole macro could be executed on each division giving multiple commands on each step.

this sequence would contain bank numbers at division positions, these would be used to draw and play the main waveform.

so a sequence with 16 divisions @ 120bpm, length of 8 blocks would be defined.

load a drumbeat into bank 1 - resample to 120bpm (octave down first for quadratic oversampling).
in the sequencer the command b=1 is set at every 1st division in the sequence, at the beginning of each 16 divisioned block
using this data in a "sequencer" view the full 8 blocks length are drawn on screen, the wave in bank 1 repeated 8 times
play would play the whole sequence.

the basic sequencer with the current set of commands is then expanded with more commands and anything is possible, midi, api calls... a space is for experiments.

i have more thinking to do on how this is visually represented, as this sequencer should also adhere to "continuous play", it should be possible run multiple sequences, started independently at different times, or even from inside a sequence, but all run concurrently until complete, there could be very interesting combinations generated - at each step these macros would be joined and their commands run in-sequence-in-sequence at the time divisions. the idea of playing a second sequence after the first would just increase the size of the playing sequence, merging in the commands - it will have to work like a queue, removing an element, merging and adding a dynamic amount of elements so this requires lots of testing.

sequences can be run regardless of being in the sequencer view, the b= command would just flip the bank, the view and play routine are independent - in the sequencer view there should be a drag drop element for each waveform, and some menu/window to add a wave, then move it, and that generates the correct command in the sequence. the sequence needs a deeper text editor, a macro editor that shows the list of lists. a way to execute the sequence, a button or side panel, or a menu item with a window.

note: i can see that the audio would only keep playing if loop was on, the sequencer command just flips banks, it doesn't trigger play - so when a sequence is complete a _STOP should be called.

recording to disk would just work.

lets say you have 4 different play sequences that you tigger dynamically - there would be a delay on starting and it would run the command on the division point, quantized, keeping sequences in-time automatically.

also should try a macro recording system, it would be quantized automatically.

it means the sequencer would be a live element of the system not a controlling element of the system - i want to do this...

it is not quite a drum machine yet, as using existing command b=1 just flips the bank while playing, I can see the above sequencer would work straight away on loops, other stuff needs more commands. i think adding a rewind command just after the b=1 command that sets the _OFFSET(1) to 0 would make it play the sample from its start and at the correct division making it a drum machine, there should be other fun ways to expand upon this.  

a command that runs a sequence is needed, i will be able to start the sequence from direct mode, and make it loop. this would be a good stage to get to before any gui updates.
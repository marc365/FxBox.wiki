in build/extension/+music.s exists a heavily modified music extension. med, tracker, music, envelopes and sound effects are all removed and the extension has no vertical blank code initialization. it is %100 compatible, any code that references the removed functions won't do anything. there is an overall speed increase when this is used, it works with the editor and its sound effects - sample bank handling and the file routines are still in there.

    the maximum volume is updated to 64 - this has a good overall improvement and 14bit encoded files work even better.

    the minimum period can now go down to 123 with 28836 hz in PAL as the maximum playback frequency.


weird, but I found two other problems when examining the token list: i don't think these have been reported before, and have been in there forever...

    Sam Loop On [voice] was a broken feature, Sam Loop Off [voice] was working without its counterpart to turn Sam Looping On per voice 

    "Track Loop Of"  was corrected to be "Track Loop Off"

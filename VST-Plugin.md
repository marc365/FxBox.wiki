in vst.zip you will find these libraries ready to install:

	Bridge.FxBox.VST.dll
	Bridge.FxBox.8ch.VST.dll
	Bridge.FxBox.16ch.VST.dll

	FxBox.VST.dll
	FxBox.VST.8ch.dll
	FxBox.VST.16ch.dll

	SharpSoundDevice.dll

they all need copying into your VST plugins folder.

    FxBox.VST.exe is a debug version that just opens the socket and gives some information to help confirm connectivity. using 127.0.0.1 in the fxbox.cfg works but sometimes the connection didn't happen, when using a static ip such as 192.168.0.1 it works more consistently.

    8ch and 16ch are downward compatible.

the fxbox.cfg file contains the network configuration, currently the vst plugin is hard coded for port 7002. This has been tested with Audiomulch as host.

<img width="1360" height="768" alt="Image" src="https://github.com/user-attachments/assets/035d3332-f247-4227-afc4-d18bf695d47b" />

https://github.com/ValdemarOrn/SharpSoundDevice
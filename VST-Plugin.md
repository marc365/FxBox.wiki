in FxBox.VST/bin/debug you will find these three libraries ready to install:

	Bridge.FxBox.VST.dll

	FxBox.VST.dll

	SharpSoundDevice.dll

they all need copying into your VST plugin folder.

    FxBox.VST.exe

is a debug version that just opens the socket and gives some information to help confirm connectivity. using 127.0.0.1 in the fxbox.cfg works but sometimes the connection didn't happen, when using a static ip such as 192.168.0.1 it works more consistently.

To make things easier in the config for FxBox, the osc sync and vst sockets are assumed to be on the same host with port 7000 for osc and 7002 for vst. This has been tested with Audiomulch as host.
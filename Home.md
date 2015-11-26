Welcome to the BasicCardboardSkeleton wiki!

For now, just a few notes. 
This project is intended to be a "bare bones" Cardboard app, that can be used as a basis for other projects.

Some of the things I've learnt while building a Cardboard app from scratch:

* You may need to manually set `android:layout_width="fill_parent"` and `android:layout_height="fill_parent"` in XML for the CardboardView.
* You will need to manually set `android:screenOrientation="landscape"` in the XML for the Activity that does the Cardboard work.
* Data about the screen size is retrieved from the phone - and it may go wrong. The emulator apparently gets the data from the files "/storage/emulated/0/Cardboard/current_device_params" and " /storage/emulated/0/Cardboard/phone_params".
* For some reason, if there is no INTERNET uses-permission, you get an error message in the LogCat. Added the uses-permission for now, intend to remove it when things work, and see if it is really needed.


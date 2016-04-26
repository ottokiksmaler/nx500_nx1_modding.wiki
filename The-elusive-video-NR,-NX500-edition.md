I have been looking for some time now for a way to disable video NR that seems to be almost unanimously (?) hated by NX users.

Operating on the assumption that NX1 and NX500 operate in more or less the same way, I am trying to see how does the UI (di-camera-app) trigger the real camera settings change.

At this time I am fairly sure that video NR has nothing to do with photo NR, for a number of reasons but mainly because I was able to find the photo NR "preference" ID: 0x113 being set either during video mode setting or after pressing the "record" button.

In any case, there was a suggestion on dpreview that I should consider sharing the point at which I am in my digging to enable others to maybe help with the hunting, and since might be a good idea I decided to post the hypothesis under which I am now operating.

What I am trying to do is to identify which preference being sent to the T-Kernel are responsible with activating video NR.

Now there is are a couple functions that seem to be called in order to set preferences or variables (not sure what is the difference between them) - I do not know exactly why there is more than one but in any case, they are the following:
UI_Mm_Camera_Set_User_Spec
UI_Mm_Camera_Set_Variable_Int_Attribute

I am currently looking at UI_Mm_Camera_Set_User_Spec and if unsuccessful will move on to the second one.
The idea is to put a breakpoint at the entrance of the function and see what parameters are passed on and their values, in various contexts (set movie size, pressing record button, moving to video standby) related to video.

The offsets of these two functions are:
001E8E9C UI_Mm_Camera_Set_User_Spec
001ED934 UI_Mm_Camera_Set_Variable_Int_Attribute

It looks like the parameters are passed in arm registers, r0 = parameter ID, r1 = value.

There is another entry point that may be of interest, and that is the entry point where control is passed when the record button is pressed on the camera:
001B2B44 UI_Key_Movie_Event
And finally, this is called when the user sets a configuration setting through the UI:
001D4B14 UI_Set_Menu_Info_By_GUI

I am fairly sure that if the di-camera-app is indeed passing either these parameters (or some translation thereof) to the T-Kernel (as opposed to video NR being **built in** the T-Kernel) we should be able to eventually identify the video NR parameter.

NB. I think I know how the low-level communication with the T-Kernel takes place (through libmulticore-bridge.so) but I prefer to start at a high level in the di-camera-app because this is comparatively easier to understand than T-Kernel communication (and it also has the great advantage of not occasionally crashing the camera :-)).
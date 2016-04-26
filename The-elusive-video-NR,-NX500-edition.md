I have been looking for some time now for a way to disable video NR that seems to be almost unanimously (?) hated by NX users.

Operating on the assumption that NX1 and NX500 operate in more or less the same way, I am trying to see how does the UI (di-camera-app) trigger the real camera settings change.

At this time I am fairly sure that video NR has nothing to do with photo NR, for a number of reasons but mainly because I was able to find the photo NR "preference" ID: 0x113 being set either during video mode setting or after pressing the "record" button.

In any case, there was a suggestion on dpreview that I should share the point at which I am in my digging to enable others to maybe help with the hunting, so I decided to post the hypotheses under which I am now operating.

What I am trying to do is to identify which preference being sent to the T-Kernel are responsible with activating video NR.

Now there are a few functions that are called in order to set preferences - I do not know exactly why there are more than one but in any case, they are the following:

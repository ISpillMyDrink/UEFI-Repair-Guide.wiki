Imagine this, you update your system one day through Windows Update, see a firmware update and as the smart user you are, you immediately go:
"Ah, better to plug in the AC adapter". The update seems to run smoothly, Windows asks you to reboot, the firmware update screen appears and the update process completes.
You've done everything right, yet, the system won't boot anymore, not even the power button reacts.

This is a rare edge case but an important one nonetheless, the firmware update bricked your machine, more specifically: it bricked your EC.
The update contains fully compatible BIOS code for your machine but the EC firmware is anything but. Now, you might think to yourself: "Okay,
let's just flash a full dump of a previous firmware iteration and be done with it". But as the firmware update is offered through Windows Update,
the system will simply restart the firmware update process at a later point in time, creating the exact same problem again.

Now, what can we do in this situation? Simple, we modify only the EC region of the new image, replacing it with a known working one for this machine.
As the BIOS version will stay the same, Windows won't try to install the firmware update again.
Replacing the EC firmware is as straightforward as opening up the image with UEFITool (OE), selecting the appropriate Padding section and replacing it
as is with the known working one we extracted in (6.1).


## Case Studies
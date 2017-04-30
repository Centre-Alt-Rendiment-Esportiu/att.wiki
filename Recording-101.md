## How to record from camera?

First of all, check your connection to the camera:

1. Change your IP to static IP `<MY_CAR_IP>` with mask `<MY_CAR_MASK>`
2. Connect via browser to the camera at `http://<CAM_USER>:<CAM_PASS>@<CAM_IP>`.
3. Check if the image is correctly streamed.

Now, let's start recording!

1. Open VLC Media Player
2. Go to Media -> Convert/Save (or press Ctrl+R)
3. Go to Network tab
4. Enter `http://<CAM_USER>:<CAM_PASS>@<CAM_IP>/image1` to network URL
5. Enter `<CAPTURE_OUTPUT_ROUTE>` to Select Destination File 
6. Check the "Display Output" box if you want to see the result while capturing (RECOMMENDED)
7. Press OK and you should see what's being recorded if "Display Output" was selected
8. Press STOP button to stop recording, everything will be stored automatically.

Do not forget to set back your IP to automatic when leaving CAR!
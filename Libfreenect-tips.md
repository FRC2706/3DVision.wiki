This was a issue for me for like 12 hours of debugging so I figured that I should post it here

So with libfreenect there is an issue with model 1473 kinects that causes them to not work properly in the code, the errors look something like this:

`Failed to set the LED of K4W or 1473 device: -1`

`Could not open device: -1`

`Error: Cannot get device`

The solution is to download the official repo for libfreenect from [here](https://github.com/OpenKinect/libfreenect) and to run the code in `src/fwfetcher.py`, that will download a file called `audios.bin` to your current folder. After you have completed downloading `audios.bin` place it in the root folder of the repo and then run `gcc -I include/ -lfreenect -lfreenect_sync -lusb -pthread -lm examples/micview.c -o micview.o` and then run `./micview.o` that will compile and run the mic view program and the first thing that the mic view program does is upload the audio firmware you just downloaded to the Kinect and because of some weird legacy code thing the audio firmware prevents the kinect from functioning at all with its stock firmware, after the firmware update finishes then all of the example programs should work perfectly. 
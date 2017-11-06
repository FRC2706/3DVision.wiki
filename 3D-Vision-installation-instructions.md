Installation for Kinect setup with processing disregard any driver warnings

32 bit download: https://mega.nz/#!aREQHagA!eJ5kYWnvgjyttOwUfFzebXqHi6I1Wz4LoozpcTkfufc

64 bit download: https://mega.nz/#!zEl3WYYb!Bqgm4y6XGn5z3_7JeoVLTC2GYgdVGalsXsxL9SUzujA

step one

install all the .msi files in the folder starting from the top and working your way down (make sure the Kinect is plugged in) also you don’t need to install java which is there if you already have it

step 2

go to device manager and go to other devices and you will see 2-3 that will all be for the Kinect they will all have errors because there is no driver so click on them then go to properties then click update driver, then browse, then list of installed drivers, then find one called "PrimeSense" then click it and click the top version in the list, repeat for all of the ones in there (2-3)

step 3

it will probably reboot your computer and then after you need to go to the folder named processing in the downloaded .zip file and run it, then close it and go to C:/Users/%UserName%/Documents/Processing/libraries and then drag the folder called SimpleOpenNI into it, now go to the GitHub page and download the latest version of the processing sketch and open it with processing, then you are all good to go for the processing part, now for the java.

Installation for java

download eclipse if you do not already have it

download the latest java code from GitHub

download the libraries folder

step one

create a new project in eclipse and drag the code and libraries folder in add all jars in the libraries folder to the build path

IMPORTANT PART

download imdisk and run the setup then go to the command line and type

imdisk -a -s 2104515b -m R: -f C:\Users\%UserName%\Desktop\.ima then windows will want you to format it and click ok note MAKE SURE that you name it R: so don’t change anything in there and it will all work this just makes a virtual disk that is actually your ram so the program can work faster

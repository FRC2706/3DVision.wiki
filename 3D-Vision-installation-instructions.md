Note: either compile these yourself for your os or contact me and I will be happy to provide a compiled version for your os

# Windows:
Installation for Kinect

disregard any driver warnings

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

# Linux:

how to install

open terminal

execute these commands

sudo apt-get install freeglut3-dev pkg-config build-essential libxmu-dev libxi-dev libusb-1.0-0-dev doxygen graphviz mono-complete

mkdir -p ~/kinect

cd ~/kinect

git clone https://github.com/OpenNI/OpenNI.git

cd OpenNI

git checkout unstable

cd Platform/Linux/CreateRedist

./RedistMaker

cd ~kinect/OpenNI/Platform/Linux/Redist/OpenNI-Bin-Dev-Linux-x64-v1.5.8.5/

sudo ./install.sh

cd ~/kinect

git clone https://github.com/ph4m/SensorKinect.git

git checkout unstable

cd SensorKinect/Platform/Linux/CreateRedist

./RedistMaker

cd ~/kinect/SensorKinect/Platform/Linux/Redist/Sensor-Bin-Linux-x64-v5.1.2.1/

sudo ./install.sh

cd ~/kinect

unzip OpenNI-Linux-x64-2.1.0.tar.zip

tar -jxvf OpenNI-Linux-x64-2.1.0.tar.bz2 

cd OpenNI-2.1.0-x64

sudo ./install.sh

Samples/Bin/SimpleViewer


# Mini Project-Hardware

**Abstract **

Matthew Hormis 
Zimo Wang

With growing number of cars, counting the number of cars seems to be important for traffic control. To count the number of all the cars, openCV is a good choice. In this lab, we are trying to capture the motion of cars and count the number in a 60-second video. The device that we used is a Raspberry Pi Zero W with a Raspberry Pi camera.

1. **Goal of the Project**: 
Our software is supposed to detect all the moving things and distinguish the cars from the others so that we can capture all the cars driving through.

2. **The Steps We Did**:
First thing is preparation of the hardware. We download the operating system named Raspbian, which is the official operating system for Raspberry Pi. We first had to connect the Raspberry Pi to a monitor to find the IP address we ran ifconfig to find the IP address of the Pi. Then, we enabled the SSH function of the Raspberry Pi, and use command, “ifconfig,” to find the IP address of the Raspberry PI so we could connect our computer to the Raspberry Pi through a USB cable. Using the IP address we were able to scp all the files on our local computer the the Raspberry Pi. After we build connection with Raspberry Pi, we physically attach the camera on the Raspberry Pi and film a 60-sec video. We originally choose to do this project as a MATLAB project but we figured it would be two difficult to download MATLAB on the Raspberry Pi’s, so we choose Python with the OpenCV library included. We needed to import OpenCV which is a computer vision library available for python. We used an car XML file that was found on the internet in order set the parameters of what we would be track(cars) in the video. We used the built in cv2 function cvtColor to convert the frames to grayscale and then used the function detectMultiScale in order to find the cars. We could have used user defined functions but it would be easier to use a library because we will not have to make all the calculations ourselves(numpy) and with all the availability of built in functions. We initially had trouble downloading OpenCV, however, we found a link online explaining the steps to do this:
https://www.pyimagesearch.com/2017/09/04/raspbian-stretch-install-opencv-3-python-on-your-raspberry-pi/
3. **The Result**: We originally choose to do this project as a MATLAB project but we figured it would be two difficult to download MATLAB on the Raspberry Pi’s, so we choose Python with the OpenCV library included. After we connected to the Raspberry Pi, we ran the code with the “python3 car_detection” command in the terminal and we were able to identify the cars in the sample video that we found online. After this we recorded a video ourselves using the camera and ran the code and it worked, however as of right now we could not figure out a way to count the amount of cars but the detection works.
4. **How Can We Improve**: The result we get matches our expectations but there are still things that we could improve. The algorithm seems to work well with perfect conditions, such as sufficient light, no snow and no rain. Under the other conditions, we need to change the algorithm used in the software. Also, when the vehicle is either too close to or too far away from the camera, the system may lose some accuracy. The algorithm also has difficulty differentiating cars from other objects such as trains. A picture of this can be seen on github.
5. **Team Contribution**: 
Zimo Wang: Installed Operating system, setted up the hardware, connected Raspberry Pi with our computer through USB cable and wrote half of the lab report.
Matthew Hormis: Downloaded OpenCV onto the Raspberry Pi, created the code to detect cars, and wrote half of the lab report.
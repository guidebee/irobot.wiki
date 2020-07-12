When I saw [scrcpy](https://github.com/Genymobile/scrcpy/) I immediately found it's a good candidate to implement OpenAI Gym Environment for Android Games. the performance of scrcpy is very good,can reach 60fps, and no need to root the device. scrpy was written in c and use mason as the build system. I found it's no very convenient to extend scrcpy and it's lack of c++ package management. 

So I spent some time port the c code to C++ and use CMake as the build system, and use vcpkg as the C++ package management tool. and re-architect a bit to make it suitable as part of OpenAI Gym agent.

to understand iRobot architecture, it'd better read [scrpcy for developers](https://github.com/Genymobile/scrcpy/blob/master/DEVELOP.md) ,the basic concept is still similar. but iRobot acts both as client and server, it talks to the device and also acts as OpenAI agent.

 ![irobot_overview](https://github.com/guidebee/irobot/blob/master/docs/overview.png)



 
 
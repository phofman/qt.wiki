#Prerequisites
* [BlackBerry PlayBook NDK 2.1.0](http://developer.blackberry.com/playbook/native/download/)
* Git
* Python

#Steps
1. Clone the source repository at location `/volumes`:  
  `git clone https://gitorious.org/qt/qt.git`

2. Enter the repository - `cd /volumes/qt`

3. Change to version 4.8.3 - `git checkout v4.8.3`

 > **Essentially there are other Qt branches/tags available. However v4.8.3 is the last supported version for PlayBook. Even though newer versions might compile (after this [fix](https://supportforums.blackberry.com/t5/Native-Development/Erreur-building-Qt4-8-3-pour-Playbook/td-p/1959759)) they won't run at runtime!**

4. import PlayBook build environment - `source ~/bbndk/playbook-2.1.0/bbndk-env.sh`

5. configure build for PlayBook device (ARM) -  
 `./configure -opensource -confirm-license -qpa -iconv -shared -release -xplatform blackberry-armv7le-qcc -little-endian -arch arm -largefile -nomake examples -xmlpatterns -no-webkit -no-rpath -opengl es2 -reduce-exports -system-sqlite -no-neon -prefix /volumes/qt-4.8.3-arm-playbook`

 or alternatively configure the x86 build -  
 `./configure -opensource -confirm-license -qpa -iconv -shared -release -xplatform blackberry-x86-qcc      -little-endian -arch i386 -largefile -nomake examples -nomake demos -xmlpatterns -no-webkit -no-rpath -opengl es2 -reduce-exports -system-sqlite -no-neon -prefix /volumes/qt-4.8.3-x86-playbook`

 > Note: You should pick-up only one configuration at a time.

6. execute the build and produce the package - `make -j && make -j install`

 > Note: Outcomes will appear inside `/volumes/qt-4.8.3-arm-playbook` or `/volumes/qt-4.8.3-x86-playbook` respectively. Folder can be specified at step 5.

#Hints
Somehow the binaries produced on Linux are smaller, comparing to the ones build on [Windows](Qt4.8-for-PlayBook-on-Windows).

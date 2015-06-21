#Prerequisites
 - [BlackBerry PlayBook NDK 2.1.0](http://developer.blackberry.com/playbook/native/download/)
 - Visual Studio Professional
  - Qt v4.8.3 build system doesn't support any newer version than VS2010
  - Qt v4.8.6 supports VS2012 & VS2013 *(might not work on PlayBook at runtime, but this guide shows differences in command calls)*
 - [Git](http://git-scm.com/) (1.6+)
 - [Python](https://www.python.org/downloads/windows/) (2.6+)
 - [Perl](https://www.perl.org/get.html) (5.14+)
 - [jom](http://qt-project.org/wiki/jom) (1.0.14+)

**Essentially there are other Qt branches/tags available. However v4.8.3 is the last supported version for PlayBook. Even though newer versions might compile (after this [fix](https://supportforums.blackberry.com/t5/Native-Development/Erreur-building-Qt4-8-3-pour-Playbook/td-p/1959759)) they won't run at runtime!**

#Steps

> Note: All times are counted against my build machine i7-3770/32GB RAM/SSD.  
> Whole build should take less than 20 mins.


1. download sources from (official place, where even Qt Team from BlackBerry pushes stuff):  
 `git clone https://gitorious.org/qt/qt.git`

2. compile `configure.exe` for Win32 (to overwrite the one from repository with latest from source-code):

 a. enter qt folder - `cd qt`

 b. checkout version: 4.8.3 - `git checkout v4.8.3`

 > Note: To build for PlayBook cherry-pick some extra changes:  
 > `git cherry-pick c14694621aab2e7df13830f80621fb5680b432e4`
 
 Configure the build - I actually use existing configure/qmake and compiler from VS2012 to overwrite existing toolset.

 c. `Start Visual Studio 2010 x86 Command Prompt` and then type

 d. `configure.exe -opensource -confirm-license -platform win32-msvc2010 -nomake examples -nomake demos`
 
 > Note: List of all platforms can be found inside **mkspecs** folder  
 > Time: 2-3 mins

 e. change folder to configure source - `cd tools/configure`

 f. generate makefile - `..\..\bin\qmake.exe`
 
 g. perform the build - `nmake`

 > Note: Now, new *configure.exe* was placed inside the Qt sources folder directly (entered in step 2.) and overwritten the original one.  
 > Time: 30secs.

3. build **Qt 4.8.3 for PlayBook**:

 a. `Start Visual Studio 2010 x86 Command Prompt` and type again:

 b. enter Qt repo folder - `cd qt`

 c. import PlayBook NDK environment setup into current shell - `C:\bbndk\playbook_2.1.0\bbndk-env.bat`

 d. clean MAKEFLAGS variable - `set MAKEFLAGS=`

 > Note: unfortunately PlayBook env-script setups MAKEFLAGS variable, that interferes with Qt make-system, that's why need to clean it (was: `set MAKEFLAGS=-IC:/bbndk/playbook_2.1.0/target/qnx6/usr/include`)
 
 e. configure build for PlayBook device (ARM) - `configure.exe -opensource -confirm-license -release -platform win32-msvc2010 -xplatform blackberry-armv7le-qcc -arch arm -nomake examples -nomake demos -no-webkit -no-neon -no-qt3support -opengl es2 -prefix T:\dev\Qt4.8.3-PlayBook-arm`

 or for **v4.8.6** on Visual Studio 2012 x86 Command Prompt - `configure.exe -opensource -confirm-license -release -platform win32-msvc2012 -xplatform blackberry-playbook-armv7le-qcc -arch arm -nomake examples -nomake demos -no-webkit -no-neon -no-inotify -no-qt3support -opengl es2 -prefix T:\dev\Qt4.8.6-PlayBook-arm`

 > Note: You might want to update the path, where the final libraries and headers are placed, instead of using drive `T:`  
 > Time: 1 min
 
 f. build it - `jom -j 8`

 > Note: use whatever number of cores your processor has  
 > Time: ~10mins

4. [Optional] prepare the compacted outcome folder - `nmake install`

 > Note: It will build some tools, copy libraries and headers into dedicated folder `T:\dev\Qt4.8.6-PlayBook-arm` as defined in previous step.  
 > Time: ~25 mins; however since the Qt .so are already built, this step can be skipped.

5. Copy the platform plugin from the repository (path: `plugins/platforms/libblackberry.so`) into the outcome folder above. Unfortunately it's not done automatically in previous step and without that file nothing will run.


#Hints
1. To reconfigure the build execute command: `nmake confclean` and again call `configure` with another set of parameters.
2. To perform final installation `make` from MinGW or CygWin could be used. Although it's not necessary for builds using VS2012 (VS2010 had lots of issues there).
3. Call to `mkdir -p` on Windows requires backslashes in path, otherwise reports command error.
4. `make` from CygWin or MinGW doesn't accept stream redirections followed by file name without space between them ( `make.exe >"t:/dev/log.txt"` ) and could be a source of failed build / installation.

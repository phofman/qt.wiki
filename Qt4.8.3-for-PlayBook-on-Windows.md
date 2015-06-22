#Prerequisites
 - [BlackBerry PlayBook NDK 2.1.0](http://developer.blackberry.com/playbook/native/download/)
 - Visual Studio 2010 Professional (Qt v4.8.3 build system doesn't support any newer version)
 - [Git](http://git-scm.com/) (1.6+)
 - [Python](https://www.python.org/downloads/windows/) (2.6+)
 - [Perl](https://www.perl.org/get.html) (5.14+)
 - [MinGW32](http://www.mingw.org/)

**Essentially there are other Qt branches/tags available. However v4.8.3 is the last supported version for PlayBook. Even though newer versions might compile (after this [fix](https://supportforums.blackberry.com/t5/Native-Development/Erreur-building-Qt4-8-3-pour-Playbook/td-p/1959759)) they won't run at runtime!**

> Official Qt tutorial is available at [Qt Wiki](http://wiki.qt.io/Building-Qt4-for-Blackberry) pages. You can also find some extra hints [here](https://atstechlab.wordpress.com/) and [here](http://bgmotey.blogspot.nl/2012/03/qthelloworld-in-momentics-ide-for-ms.html).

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

 c. `Start Command Prompt` then

 d. update PATH variable to find `mingw32-make.exe` - `set PATH=%PATH%;C:\MinGW\bin;`

 e. and type command - `configure.exe -opensource -confirm-license -platform win32-g++ -nomake examples -nomake demos`
 
 > Note: List of all platforms can be found inside **mkspecs** folder  
 > Time: 2-3 mins

 f. change folder to configure source - `cd tools/configure`

 g. [*for VS2010 only*] generate makefile - `..\..\bin\qmake.exe`

 h. perform the build - `mingw32-make -j`

 > Note: Now, new *configure.exe* was placed inside the Qt sources folder directly (entered in step 2.) and overwritten the original one.  
 > Time: 30secs.  

 > Alternatively `-platform win32-msvc2010` could be used in place of `win32-g++`. In that case build should be performer using `nmake` of Visual Studio.

3. build **Qt 4.8.3 for PlayBook**:

 a. `Start Visual Studio 2010 x86 Command Prompt` and type again:

 b. enter Qt repo folder - `cd qt`

 c. import PlayBook NDK environment setup into current shell - `C:\bbndk\playbook_2.1.0\bbndk-env.bat`

 d. clean MAKEFLAGS variable - `set MAKEFLAGS=`

 > Note: unfortunately PlayBook env-script setups MAKEFLAGS variable, that interferes with Qt make-system, that's why need to clean it (was: `set MAKEFLAGS=-IC:/bbndk/playbook_2.1.0/target/qnx6/usr/include`)

 e. update the `src/gui/egl/qegl_p.h` to avoid runtime compilation errors of the QtOpenGL.so (mostly inside: `egl/qegl.cpp` and `egl/qeglproperties.cpp`):

 ```diff
-//types from egltypes.h for compiling stub without EGL headers
-typedef int EGLBoolean;
-typedef int EGLint;
-typedef int EGLenum;
-typedef int    NativeDisplayType;
-typedef void*  NativeWindowType;
-typedef void*  NativePixmapType;
-typedef int EGLDisplay;
-typedef int EGLConfig;
-typedef int EGLSurface;
-typedef int EGLContext;
-typedef int EGLClientBuffer;
-#define EGL_NONE            0x3038  /* Attrib list terminator */
+#include <EGL/egl.h>
+#include <EGL/eglplatform.h>
+#include <GLES2/gl2.h>
``` 

 f. update PATH variable to find `mingw32-make.exe` - `set PATH=%PATH%;C:\MinGW\bin;`

 g. configure build for PlayBook device (ARM) - `configure.exe -opensource -confirm-license -release -platform win32-g++ -xplatform blackberry-armv7le-qcc -arch arm -nomake examples -nomake demos -no-webkit -no-neon -no-qt3support -opengl es2 -prefix T:\dev\Qt4.8.3-PlayBook-arm`

 > Note: You might want to update the path, where the final libraries and headers are placed, instead of using drive `T:`  
 > Time: 1 min
 
 h. build it - `mingw32-make -j`

 > Note: use whatever number of cores your processor has  
 > Time: ~10mins

4. [Optional] prepare the compacted outcome folder - `mingw32-make -j install`

 > Note: It is supposed to build some tools, copy libraries and headers into dedicated folder `T:\dev\Qt4.8.3-PlayBook-arm` as defined in previous step, however it seems to be ignored by the environment. Checkout the outcomes at `lib/` folder.  
 > Time: ~25 mins; however since the Qt .so are already built, this step can be skipped.

5. Copy the platform plugin from the repository (path: `plugins/platforms/libblackberry.so`) into the outcome folder above. Unfortunately it's not done automatically in previous step and without that file nothing will run.


#Hints
1. To reconfigure the build execute command: `nmake confclean` and again call `configure` with another set of parameters.
2. To perform final installation `make` from MinGW or CygWin could be used. Although it's not necessary for builds using VS2012 (VS2010 had lots of issues there).
3. Call to `mkdir -p` on Windows requires backslashes in path, otherwise reports command error.
4. `make` from CygWin or MinGW doesn't accept stream redirections followed by file name without space between them ( `make.exe >"t:/dev/log.txt"` ) and could be a source of failed build / installation.
5. Without update to the `src/gui/egl/qegl_p.h`, you could experience following EGL/GLESv2 errors:

 ```c
egl/qegl.cpp: In constructor 'QEglContext::QEglContext()':
egl/qegl.cpp:94: error: 'EGL_NO_CONTEXT' was not declared in this scope
egl/qegl.cpp:96: error: 'EGL_NO_SURFACE' was not declared in this scope
egl/qegl.cpp: In member function 'bool QEglContext::isValid() const':
egl/qegl.cpp:118: error: 'EGL_NO_CONTEXT' was not declared in this scope
egl/qegl.cpp: In function 'EGLConfig QEgl::defaultConfig(int, QEgl::API, QEgl::ConfigOptions)':
egl/qegl.cpp:219: error: 'EGL_CONFIG_ID' was not declared in this scope
egl/qegl.cpp:223: error: 'eglChooseConfig' was not declared in this scope
egl/qegl.cpp:235: error: 'EGL_WINDOW_BIT' was not declared in this scope
egl/qegl.cpp:238: error: 'EGL_PIXMAP_BIT' was not declared in this scope
egl/qegl.cpp:241: error: 'EGL_PBUFFER_BIT' was not declared in this scope
egl/qegl.cpp:253: error: 'EGL_SURFACE_TYPE' was not declared in this scope
egl/qegl.cpp:271: error: 'EGL_STENCIL_SIZE' was not declared in this scope
```

6. If you find an error, where some symbols can't be found:  
`QGLContextPrivate::swapRegion(QRegion const&)` (or mangled as `_ZN17QGLContextPrivate10swapRegionERK7QRegion`) referenced from libQtOpenGL.so.4, the easiest way to fix is is to compile without reference to QtOpenGL, instead use EGL library. The QtOpenGL must be, however, placed inside the .bar file. The strangest thing is comparision, that the Linux-compiled version has no such a problem.

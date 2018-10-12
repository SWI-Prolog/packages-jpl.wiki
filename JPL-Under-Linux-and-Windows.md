## Under Windows

Tested successfully in Windows 7 with SWI 7.6.4.

* Make sure SWI is installed with the JPL Java-SWI connectivity. You should have a `jpl.dll` (in the SWI `bin/` subdir) and a `jpl.jar` (in the SWI `lib/` subdir).
* Define a _system_ environment variable `SWI_HOME_DIR` and set it to the root directory of your installed version of SWI-Prolog (e.g., to `C:\Program Files\swipl`).
    * Extend `Path` system environment variable with the following two components:
        * `%SWI_HOME_DIR%\bin`
        * `%SWI_HOME_DIR%\lib\jpl.jar`
* No changes to `CLASSPATH` are needed.

## Under Linux

* Latest package versions of SWI at <http://www.swi-prolog.org/build/PPA.txt> 
* JPL is provided via package `swi-prolog-java` (interface between Java and SWI) installed. This will include library `libjpl.so` (e.g., `/usr/lib/swi-prolog/lib/amd64/libjpl.so`)
* Extend environment library `LD_PRELOAD` for system to pre-load `libswipl.so`: 
    * `export LD_PRELOAD=libswipl.so:$LD_PRELOAD`
    * Check [this post](https://answers.ros.org/question/132411/unable-to-load-existing-owl-in-semantic-map-editor/) and [this one](https://blog.cryptomilk.org/2014/07/21/what-is-preloading/) about library preloading.
    * Also, check [this](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=690734) and [this](https://github.com/yuce/pyswip/issues/10) posts.
* Extend environment variable `LD_LIBRARY_PATH`  to point to the directory where `libjpl.so` is located:
    * `export LD_LIBRARY_PATH=/usr/lib/swi-prolog/lib/amd64/`
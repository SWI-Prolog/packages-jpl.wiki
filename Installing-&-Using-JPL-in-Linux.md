To use JPL, three libraries need to be placed where each can be found:

 * `jpl.dll/.so/.dylib` must be found by the Windows/Linux/MacOS kernel:
    * In Windows, can go in any folder on your `PATH`; perhaps `%SWI_HOME_DIR%\bin` or your Windows system folder.
    * In Linux, it generally in `/usr/lib/swi-prolog/lib/amd64/libjpl.so`
    * In MacOS, it can install in `/usr/local/lib/swipl-7.7.19/lib/x86_64-darwin17.7.0/libswipl.dylib`
 * `jpl.jar` must be found by any Java VMs (and compilers) used with JPL; one possibility is to put it on your global `CLASSPATH`.
 * `jpl.pl` is a Prolog source module, and must be found by any SWI-Prolog engines used with JPL
    * Would generally be in `%SWI_HOME_DIR%\library`




## Under Linux

* Latest package versions of SWI at <http://www.swi-prolog.org/build/PPA.txt> 
* JPL is provided via package `swi-prolog-java` (interface between Java and SWI) installed. This will include library `libjpl.so` (e.g., `/usr/lib/swi-prolog/lib/amd64/libjpl.so`)
* Extend environment library `LD_PRELOAD` for system to pre-load `libswipl.so`: 
    * `export LD_PRELOAD=libswipl.so:$LD_PRELOAD`
    * Check [this post](https://answers.ros.org/question/132411/unable-to-load-existing-owl-in-semantic-map-editor/) and [this one](https://blog.cryptomilk.org/2014/07/21/what-is-preloading/) about library preloading.
    * Also, check [this](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=690734) and [this](https://github.com/yuce/pyswip/issues/10) posts.
* Extend environment variable `LD_LIBRARY_PATH`  to point to the directory where `libjpl.so` is located:
    * `export LD_LIBRARY_PATH=/usr/lib/swi-prolog/lib/amd64/`

## Under Windows

Tested successfully in Windows 7 with SWI 7.6.4.

* Make sure SWI is installed with the JPL Java-SWI connectivity. You should have a `jpl.dll` (in the SWI `bin/` subdir) and a `jpl.jar` (in the SWI `lib/` subdir).
* Define a _system_ environment variable `SWI_HOME_DIR` and set it to the root directory of your installed version of SWI-Prolog (e.g., to `C:\Program Files\swipl`).
    * Extend `Path` system environment variable with the following two components:
        * `%SWI_HOME_DIR%\bin`
        * `%SWI_HOME_DIR%\lib\jpl.jar`
* No changes to `CLASSPATH` are needed.

### Troubleshooting

If the example programs don't run successfully, look carefully at any error messages; they typically indicate where the problem lies.  Then check the installation instruction s and prerequisites carefully. 
  
 * If you get a message about
 
        ... jpl.dll ... Access is denied ...
 
    then you may have lost execute permission on `jpl.dll` (please consult local Windows expertise if you don't know how to correct this).
 
 * If `jpl_examples/0` complains that
 
        The dynamic link library jvm.dll could not be found in the specified path 
  
    then you should locate jvm.dll within the Java runtime which you intend to use, and ensure that its directory is within the `PATH`.
 
 * If the Java examples (e.g. `jpl\examples\Exception\run.bat`) complain that 
  
        The name specified is not recognized as an internal or external command, operable program or batch file. 
   
     then there is no Java executable java.exe in any folder on your `PATH`: you should have a `PATH` entry such as `C:\jdk1.3.1_01\bin;` 
     
 * If the Java examples complain that
 
        The dynamic link library libpl.dll could not be found in the specified path
     or
     
        Exception in thread "main" java.lang.UnsatisfiedLinkError: C:\paul\bin\jpl.dll: Can't find dependent libraries 
 
     then there is no SWI-Prolog library `libpl.dll` in any folder on your `PATH`: you should have a `PATH` entry such as `C:\Program Files\pl\bin`


    
## Under MacOS

Refer to the page [Making JPL work under Mac OS][INSTALL-MacOS]
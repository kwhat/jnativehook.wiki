## Introduction
  JNativeHook should compile on all operating systems that support Java. Unix and Linux based systems will require the X Window System for compilation and execution.

## Platform Specific Setup
### Apple OS X
####System Requirements
  * i586, amd64, ppc or ppc64
  * 256 MB of RAM
  * Apple OS X 10.5 - 10.9
  * Ant 1.8.2 - 1.9.2
  * Java JDK 1.5 - 1.7
  * Command Line Tools for Xcode (10.7 - 10.9)
  * Xcode Developer Tools (10.5 - 10.6)
  * Enable Access for Assistive Devices

#### Setup
Create an account at http://connect.apple.com and download and Install Xcode Tools.  If you are using 10.5 or 10.6, make sure you check the box to install "UNIX Dev Support" which will include Ant and GCC as part of the installation.

You may optionally use Macports to compile JNativeHook.
```
sudo port -d sync
sudo port -v selfupdate
sudo port upgrade outdated
sudo port install pkg-config libtool apache-ant
sudo port select --set gcc mp-gcc48
```

### Windows
#### System Requirements
  * i586 or amd64
  * 128 MB of RAM
  * Windows 2000 - 8.1
  * Ant 1.8.2-1.9.2
  * Java JDK 1.5 - 1.7
  * MSYS2
  * MinGW-w64

#### Setup
Begin by downloading and installing Oracle's JDK from http://www.oracle.com/technetwork/java/javase/downloads/index.html.  ~~Please be sure to manually specify a location that *does not* include spaces in the path for **both** the JDK and JRE.  For example: `C:\Java\jdk1.7.0_51` and `C:\Java\jre7`.~~

Next download and install Apache Ant 1.9.2 from http://ant.apache.org/bindownload.cgi.  Simply extract the archive to `C:\Ant\apache-ant-1.9.2` or any other location that does not include spaces in its path.

Now, move on to downloading MSys2 from http://sourceforge.net/projects/msys2/.
* Extract msys2-base-x86_64-20131208.tar.xz to c:\msys64
* Run `mingw64_shell.bat`
* Close the terminal and re-launch `mingw64_shell.bat` as instructed. 
* Run `pacman -S autoconf automake gcc make pkg-config libtool mingw-w64-x86_64-gcc mingw-w64-x86_64-libtool mingw-w64-x86_64-make mingw-w64-x86_64-pkgconf`

After installing all the dependencies, you will need to add a few environment variables.  Open the System Properties dialog (Control Panel > System) and navigate to the Advanced tab.  Click the Environment Variables button and then locate the Environment Variables dialog.  Click the new button to add the following variables and their respective locations:
```
ANT_HOME=C:\Ant\apache-ant-1.9.2
JAVA_HOME=C:\Java\jdk1.7.0_51
```

Now edit the Path variable and append the following:
```
;C:\MinGW\mingw64\bin;%ANT_HOME%\bin;%JAVA_HOME%\bin
```

### X11 Platforms (Linux/Unix/Solaris)
#### System Requirements
  * i586 or amd64
  * 64 MB of RAM
  * Ant 1.8.2-1.9.2
  * Java JDK 1.5 - 1.7
  * x11-libs/libX11 1.0 - 1.1
  * x11-libs/libXt 1.0 - 1.3
  * x11-libs/libXtst 1.0 - 1.2
  * GCC 4.1 - 4.8

#### Setup
Use your package manager to install the required dependencies.  Make sure that gcc is available via the `PATH` variable and `JAVA_HOME` is set to your JDK installation path.

## Building
Extract source archive to a folder without spaces and run `ant all` in that folder to build a jar file.  There are several additional ant tasks available.  Run `ant -p` to display all targets along with a brief description of what they do.  If you would like to compile JNativeHook using LLVM's clang run `ant -Dant.build.native.toolchain=clang -Dant.build.native.compiler=clang -Dant.build.native.linker=clang all`.

## Advanced Properties
Several optional properties exist for customizing the build process.

| Property                   | Type    | Default      | Description 
|----------------------------|---------|--------------|------------
| ant.build.debug            | Boolean | true         | Enable verbose console output.
| ant.build.javac.compiler   | Enum    | modern       | Alias for Ant's build.compiler property. (classic, modern, jikes, jvc, kjc, gcj, sj)
| ant.build.javac.source     | Enum    | 1.5          | Ant property for source compatibility. (1.5, 1.6, 1.7, 1.8, ~~X.Y~~)
| ant.build.javac.target     | Enum    | 1.5          | Ant property for bytecode compatibility. (1.5, 1.6, 1.7, 1.8, ~~X.Y~~)
| ant.build.javac.args       | String  |              | Extra command-line arguments to pass to javac.
| ant.build.native.cflags    | String  | -O2 -g -pipe | Flags to pass to the native compiler.
| ant.build.native.ldflags   | String  |              | Flags to pass to the native linker.
| ant.build.native.toolchain | Enum    | gcc          | The native toolchain to use.  (gcc, clang)
| ant.build.native.jobs      | Integer | auto         | The number of parallel jobs to run when compiling native code.
| ant.build.javac.include    | String  |              | Folder that contains the jni.h native header.  This value is normally auto-detected based on JDK/JAVA_HOME environment variable.
| ant.build.native.arch      | String  |              | Name of the native target architecture used for organizational purposes. This value is normally auto-populated based on Ant's os.arch property. (x86, x86_64, ppc, ppc64, ~~alpha~~, ~~arm~~, ~~ia64_32~~, ~~ia64~~, ~~sparc~~)
| ant.build.native.os        | String  |              | Name of the native target operating system used for organizational purposes. This value is normally auto-populated based on Ant's OS family and name detection. (windows, linux, darwin, ~~solaris~~, ~~freebsd~~)
| ant.build.native.build     | String  |              | Native toolchain build prefix. This value is only used for cross compiler support.
| ant.build.native.target    | String  |              | Native toolchain build target. This value is only used for cross compiler support.

## Installation
The JNativeHook library ships with all the supported native libraries included in the jar file.  The library will attempt to identify the host operating system and extract the appropriate library to the system's temporary directory and dynamically load it.  If you need to extract the library to an alternative location, use the Java property "jnativehook.tmpdir" to specify the new temporary path.  For most users, simply placing the jar file in the programs class path is all that is required.

There may be specific circumstances where bundling the native library within the jar is undesirable.  For these situations the native library can be loaded from the java.library.path by specifying the location of the binary file.  For example, `java -Djava.library.path=/usr/lib -jar JNativeHook.jar`.  If both an external and internal library are present, the external library takes precedence.
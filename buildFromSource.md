[return to Home](Home)

#= Building from source =

You need to build for both 32bit and 64bit together in 2 build steps.
You will need a 64bit OS and the same OS in 32bit.
I did this by installing 64 bit Ubuntu on a 64 bit computer.
Then I installed VirtualBox and created a 32 bit Ubuntu virtual machine.

##== Build Step A ==
Start up the 32 bit virtual machine.
Then download all the sources.<br/>
You can download all with the zip option:<br/>
![Download Zip](https://github.com/JohnDRussell/cpp-gnu-autotools-netbeans-plugin/blob/master/cpp_projects/images/BldSrc/DwnZipGitHubArw.png)
<br/>

Or you can clone with git.
<br/>
<br/>

If you downloaded the zip, then unzip to a location on your computer:<br/>

![Unzip](https://github.com/JohnDRussell/cpp-gnu-autotools-netbeans-plugin/blob/master/cpp_projects/images/BldSrc/Unzip.png)
<br/>

Start up Netbeans 8.0.
<br/>
##== Build step A C++ Executables ==
<br/>

This plugin uses 7 executables to accomplish the running of the autotools files.  This is because they are perl scripts.  The HandleFilePermissions.java Class in the CppGnuAutoTools uses the java.io.Process.  This Process does not handle perl script very well.  So, I created executables to be called by java.io.Process.
<br/>

To build these exectuables, Close the CppGnuAutoTools project and open the C++ Projects.  To do this, select Open Project...<br/>
![Open Project](https://github.com/JohnDRussell/cpp-gnu-autotools-netbeans-plugin/blob/master/cpp_projects/images/BldSrc/OpenPrj.png)
<br/>

Then navigate to the root of the download.  DO NOT double click the root project, that will just open CppGnuAutoTools netbeans module again.<br/>
Instead, left click once on the little arrow next to the root name CppGnuAutoTools.  This will expose the inner directories.<br/>

![Select Cpp Project](https://github.com/JohnDRussell/cpp-gnu-autotools-netbeans-plugin/blob/master/cpp_projects/images/BldSrc/SelectCppPrj.png)
<br/>

Double Click on the sub-folder labelled cpp_projects.  In this folder you will see the seven C++ executable component projects, one common directory, and the images for tutorials and this build instruction.  Select one of the C++ executable projects, double click and it will open and appear as:<br/>

![Cpp Opened](https://github.com/JohnDRussell/cpp-gnu-autotools-netbeans-plugin/blob/master/cpp_projects/images/BldSrc/CppOpened.png)
<br/>

<br/>
<b>Set the build configuration to: Release</b>
<br/>

Then simply make your desired changes and select build.<br/>
Note: The Makefile of each project contains a .build-post statement that will place the newly compiled executable into the correct folder of the CppGnuAutoTools project, ready to create a fresh nbm file.<br/>
<br/>

##== Finalizing 32 bit build ==
Now that you have the 32 bit binaries, copy them to a directory accessible by the 64 bit real system.
The easiest way to do this is to copy the binaries to a shared folder.
The binaries are all accumulated together in the directory: cpp-gnu-autotools-netbeans-plugin/release

Shutdown Netbeans, copy your files to the shared folder, and shudown the virtual machine.

##== Build Step B ==
Download another copy of all the sources onto the 64 bit computer.<br/>
You can download all with the zip option:<br/>
![Download Zip](https://github.com/JohnDRussell/cpp-gnu-autotools-netbeans-plugin/blob/master/cpp_projects/images/BldSrc/DwnZip.png)
<br/>

Or you can clone with git.
<br/>
<br/>

If you downloaded the zip, then unzip to a location on your computer:<br/>

![Unzip](https://github.com/JohnDRussell/cpp-gnu-autotools-netbeans-plugin/blob/master/cpp_projects/images/BldSrc/Unzip.png)
<br/>

Copy all the files from <b>Build Step A</b> into two directories:
cpp-gnu-autotools-netbeans-plugin/release
cpp-gnu-autotools-netbeans-plugin/build/cluster

Start up Netbeans 8.0.
<br/>
##== Build step B C++ Executables ==
<br/>

This plugin uses 7 executables to accomplish the running of the autotools files.  This is because they are perl scripts.  The HandleFilePermissions.java Class in the CppGnuAutoTools uses the java.io.Process.  This Process does not handle perl script very well.  So, I created executables to be called by java.io.Process.
<br/>

To build these exectuables, Close the CppGnuAutoTools project and open the C++ Projects.  To do this, select Open Project...<br/>
![Open Project](https://github.com/JohnDRussell/cpp-gnu-autotools-netbeans-plugin/blob/master/cpp_projects/images/BldSrc/OpenPrj.png)
<br/>

Then navigate to the root of the download.  DO NOT double click the root project, that will just open CppGnuAutoTools netbeans module again.<br/>
Instead, left click once on the little arrow next to the root name CppGnuAutoTools.  This will expose the inner directories.<br/>

![Select Cpp Project](https://github.com/JohnDRussell/cpp-gnu-autotools-netbeans-plugin/blob/master/cpp_projects/images/BldSrc/SelectCppPrj.png)
<br/>

Double Click on the sub-folder labelled cpp_projects.  In this folder you will see the seven C++ executable component projects, one common directory, and the images for tutorials and this build instruction.  Select one of the C++ executable projects, double click and it will open and appear as:<br/>

![Cpp Opened](https://github.com/JohnDRussell/cpp-gnu-autotools-netbeans-plugin/blob/master/cpp_projects/images/BldSrc/CppOpened.png)
<br/>

<br/>
<b>Set the build configuration to: ReleaseX64</b>
<br/>

Then simply make your desired changes and select build.<br/>
Note: The Makefile of each project contains a .build-post statement that will place the newly compiled executable into the correct folder of the CppGnuAutoTools project, ready to create a fresh nbm file.<br/>
<br/>

#= The Netbeans Module Code =
To edit the Netbeans module code, just open up the root of the download by first selecting Open Project...:<br/>
![Open Project](https://github.com/JohnDRussell/cpp-gnu-autotools-netbeans-plugin/blob/master/cpp_projects/images/BldSrc/OpenPrj.png)
<br/>

Then select the root of the download:<br/>
![Select Cpp](https://github.com/JohnDRussell/cpp-gnu-autotools-netbeans-plugin/blob/master/cpp_projects/images/BldSrc/SelectCpp.png)
<br/>

Once opened you will see the Netbeans Module sources:<br/>
![Project Open](https://github.com/JohnDRussell/cpp-gnu-autotools-netbeans-plugin/blob/master/cpp_projects/images/BldSrc/PrjOpen.png)
<br/>

Just make your changes and select build or clean and build.
<br/>

#= Creating the NBM file =
<br/>
Once all your changes are complete, you will need to recreate the nbm file used to install your plugin.  To do that close all projects and reopen the CppGnuAutoTools Netbeans plugin project as shown earlier on this page.  Then right click on the Main Project CppGnuAutoTools and select Create NBM:<br/>
![Create NBM](https://github.com/JohnDRussell/cpp-gnu-autotools-netbeans-plugin/blob/master/cpp_projects/images/BldSrc/CreateNBM.png)
<br/>
<br/>

[Sign the NBM File](sign_nbm)

#= Install Fresh Build =
<br/>
To install the plugin again after building, follow the steps outlined in the [Installation](autotools_install) page.  The only difference is select your newly built nbm file instead of downloading.
<br/>

#= Installing =
You should uninstall your current version of this plugin before running.
To uninstall select Plugins:
<br/>

![Select Plugin](https://github.com/JohnDRussell/cpp-gnu-autotools-netbeans-plugin/blob/master/cpp_projects/images/BldSrc/SelPlug.png)
<br/>

Then select the Installed tab and select this plugin.  Then select Uninstall:<br/>
![Uninstall](https://github.com/JohnDRussell/cpp-gnu-autotools-netbeans-plugin/blob/master/cpp_projects/images/BldSrc/Uninstall.png)
<br/>

If you want to test your changes, then select Run. <br/>
Run will start another instance of Netbeans 8.0 with the new plugin code temporarily installed in the new instance of Netbeans only.
<br/>
<br/>

[return to Home](Home)
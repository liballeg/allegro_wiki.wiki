> Note: this has been lifted from the [Getting Started](https://wiki.allegro.cc/index.php?title=Getting_Started) article on the old wiki. As with everything else, WIP. -dthompson

## Requirements

If you want to use Allegro, you should be able to work comfortably with a computer and know the basics of programming in C or C++ either using an IDE or though the command line of your operating system. If you do not know how to program yet then please see [Learn C or C++](Learning-C).

## Installing Allegro

Allegro can be installed either from pre-built binaries or from sources. If you are on Windows, the recommended way to install Allegro is to install from pre-built binaries. On Windows, it is time-consuming and error prone to compile and install the required supporting libraries of Allegro. On Linux it's recommended to install Allegro from sources. It's much easier on Linux to compile and install the supporting libraries than it is on Windows. On OSX it's recommended that you install homebrew and then use this environment to build Allegro from sources.

With the release of '''Allegro 5.2''', there is no longer an ''unstable'' branch (previously 5.1.x). Allegro 5.2 is source compatible but not binary compatible with Allegro 5.0. Some areas of the API will only be available if you define the ALLEGRO_UNSTABLE macro before including Allegro headers. For further information, see [http://liballeg.org/a5docs/trunk/getting_started.html#unstable-api the official documentation].

The bleeding-edge development version can always be found on Allegro's git repository. See the instructions for obtaining the latest source on [http://liballeg.org/git.html the official Allegro web site].

### Installing from binaries

The tutorials below show you how to install Allegro with the pre-built binaries using different IDEs and compilers. If you don't see your system listed here, see the manual building instructions in the next section.

#### Windows

The latest version 5 binaries may be found [on the official website](https://liballeg.org/download.html#windows).

* [[Install Allegro from Nuget for Microsoft Visual Studio 2015+|Allegro in Visual Studio]].
* [[Installing with MSYS2]]
* [[Windows, Visual Studio 2008 and Allegro 5|Install Allegro from binaries for Microsoft Visual Studio 2008]].
* [[Windows, Visual Studio 2010 and Allegro 5|Install Allegro from binaries for Microsoft Visual Studio 2010]].
* [[Windows, Code::Blocks and Allegro 5| Install Allegro from binaries for MinGW and Code::Blocks]].
**[[Hiding the console window with Code::Blocks]] has additional information on using Code::Blocks.

#### Mac OS

* [[Installing with homebrew]]

#### Linux

* [[Fedora and Allegro 5|Install Allegro from binaries on Fedora]].
* [[Install Allegro from Ubuntu PPAs]].

#### Android

* [[Android maven repository]]

### Installing from sources

These tutorials show how to build Allegro from it's sources, which is necessary if there are no pre-built binaries available for your system, or you want to try out the unstable version of Allegro outside of its snapshot releases.

#### Windows
* [[Building with msys2]]
* [[Install_Allegro5_From_Git/Windows | Building from git for XP/Vista/Win7/8 with MinGW]]
* [[Building Allegro 5.1 (rev 15032) Windows 7]]
* [https://www.allegro.cc/forums/thread/614997/1009351#target Notes on building with MSVC]

#### Mac OS
* [[Install_Allegro5_From_GIT/OSX]].
* [[OSX, Xcode 4, Framework|Install Allegro from sources for XCode 4 on OSX]].
* [[OSX, Xcode 5, dylib]]
* [http://curtis.schlak.com/2014/05/22/creating-and-using-allegro-5-static-libraries-with-xcode-5.html OSX, Xcode 5, static libraries]
* [[Install Allegro5 From Git]]. These instructions will also work on Linux if you skip the OSX specific parts.

#### Linux
* [[Install Allegro5 From Git/Linux/Debian|Install Allegro from sources on Debian + Ubuntu]].
* [[Install Allegro5 From Git/Linux/Centos|Install Allegro from sources on CentOS/RHEL]].
* [[Ubuntu and Allegro_5|Some Ubuntu-specific notes for installing Allegro]].

#### iOS
* [[iOS and Allegro 5| Install Allegro on OSX for developing iOS Applications]].

#### Android

For an introduction how to use Allegro with Android see this page: [[Running_Allegro_applications_on_Android]]

Or follow the directions in the README_android.txt found in the source distribution of Allegro.

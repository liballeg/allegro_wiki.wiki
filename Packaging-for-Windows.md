There are quite a variety of options to consider when packaging your game for Windows users.

## Zipping it

Put your binaries, DLLs, assets etc. into one big .zip archive.

This has done the trick for a couple of decades now; most Windows users are more than happy to work with zips. It's also as transparent as it gets, and is *probably* the easiest way of packaging for the developer.

However, it's not uncommon to want to make your game look a bit more *Windowsy* by providing an executable installer which adds your game to the user's 'installed apps' list. The following options pertain to this.

## NSIS

NSIS is the [Nullsoft Scriptable Install System](https://nsis.sourceforge.io/Main_Page). It's free, very customisable, and (predictably) scriptable. Its compiler is even [usable from Linux](https://packages.ubuntu.com/bionic/devel/nsis), though it always generates Windows executables - that is, you'll need to test them on Windows itself, or with [WINE](https://www.winehq.org/), which seems to happily run the installers without issue.

Scripting is relatively trivial. You can easily get a very basic installer:

```nsis
Name "Hello World III: The Shreckoning"
OutFile "hello-install.exe"

InstallDir "$PROGRAMFILES64\Hello World III"

Page Directory
Page InstFiles

Section
  SetOutPath $INSTDIR
  File hello-world-iii.exe
SectionEnd
```

It also includes a modern UI:

> TODO


## Other options

> **Incomplete:** these methods could do with expansion.

* **MSIs:** these can be created with [WiX](http://wixtoolset.org/).
* **InstallShield:** a standard, but an expensive one. Most independent developers don't shell out for this.
* **Windows Apps:** these are the smartphone-esque apps that you can download from the Windows Store. So far as I know, Allegro isn't (or can't) be used with these; if you've managed it, please add to this article!
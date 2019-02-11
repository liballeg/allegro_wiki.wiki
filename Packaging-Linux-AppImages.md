Linux is open source, and its package managers are generally brilliant. However, this tends to make the distribution of opaque, all-inclusive packages for your games a bit of a hassle.

This is because for *every version of every Linux distribution* on which you want your game to run, you either need to:

1. Have a full set of compatible shared object libraries available (and the preferred way to install these is via the package manager), or
2. Statically link all of those libraries into your game's executable, which is a pain because of the difficulty generally involved in procuring statically linkable versions of Allegro and its addons' dependencies.

In Windows, you'd generally distribute the ([slightly less](https://en.wikipedia.org/wiki/DLL_Hell) coupled) DLLs with your game. On Mac, `.app` bundles - which are mostly opaque, and include every `.dylib` a binary requires - are commonplace.

## The Linux equivalent of `.app`s

The latter approach can be taken on Linux with [AppImages](https://appimage.org/). These are entirely self-contained executables which can easily be packaged to include every dependency your game requires.

Dynamic linking is fine when used with AppImages. In fact, in the case of shared object libraries, the AppImage packaging tools are able to discern precisely which `.so`s your game pulls in when it runs on *your machine*, and bundles those with it.

We might add our own tutorial for these in time, but for the moment, [read theirs](https://docs.appimage.org/packaging-guide/introduction.html).
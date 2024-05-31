> **Outdated:** somebody should sift through and update this where needed - eg. Allegro on C90 [is dubious](https://github.com/liballeg/allegro5/pull/915). Remove this block when done.

Every question on this page has really, truly been asked frequently.

## General

### Is Allegro C or C++?
With the exception of a few DirectX files that are required to be C++, Allegro is programmed according to the C90 standard.

* [Allegro.cc forum post by pkrcel in "Is Allegro C or C++?"](https://www.allegro.cc/forums/thread/614999/1009384#target)
* [Allegro Github language statistics.](https://github.com/liballeg/allegro5)

### Is Allegro compatible with C++?  Is it compatible with C?

Yes and yes. Also, thank you for finding the answer to your question here, in the FAQ.  You are off to a good start.

* [How to Ask Questions the Smart Way, by Eric Steven Raymond](http://www.catb.org/~esr/faqs/smart-questions.html)

### Is Allegro compatible with non-C language X?

[Maybe.](http://liballeg.org/bindings.html)

### Is Allegro thread-safe?

Yes.

* [Allegro.cc forum post by Thomas Fjellstrom in "How thread safe is Allegro?"](https://www.allegro.cc/forums/thread/615096/1010559#target)

### Which branch/version of Allegro should I use?

If you have just started learning C/C++, use whichever branch is easiest to install on your system.  If you have C/C++ experience and want to see what the Allegro API has to offer, use the work-in-progress branch.  If you formerly programmed in Allegro 4, spend an afternoon [[bringing yourself up to speed|Porting Allegro 4 to 5]] with the Allegro 5 API and use the work-in-progress branch.

* [Which branch of Allegro should I use?](https://www.allegro.cc/forums/thread/615050)

## Installation

[[See here.|Quickstart]]

## Program Compilation

### Why do I get undefined symbol errors?

Because you aren't linking correctly to Allegro.  Try adding the `-lallegro` switch to your compile command.  Add an additional `-lallegro_main` for Mac.

* [Allegro.cc forum post by Trent Gamblin in "How to compile a program using allegro"](https://www.allegro.cc/forums/thread/612530/982038#target)

### How do I statically link?

Sacrifice a virgin maiden to the gods of Mt Allegrohorn.

### How do I build an executable that runs on any Linux distro?

Link to and distribute monolithic Allegro builds for both 64- and 32-bit platforms.

* [Allegro.cc forum posts by Elias in "Linking allegro statically" and by Arthur Kalliokoski and bamccaig in "How to compile for a release from linux for all linux platforms?"](https://www.allegro.cc/forums/thread/614908/1008461#target)

## Programming

### Why does Allegro register too many key/mouse presses?

Because you're not using events.

* [[See here.|Porting Allegro 4 to 5#mainloop-and-events]]
* [Allegro.cc forum post by Gideon Weems in "Stored mouse and keyboard after dialog"](https://www.allegro.cc/forums/thread/615091/1010499#target)

### How do I switch between full-screen and windowed modes?

For full-screen, use ALLEGRO_FULLSCREEN_WINDOWED and scale the buffer with a transformation.

For windowed, use ALLEGRO_WINDOWED.

* Achieving [[Resolution Independence]]
* [Allegro.cc forum post by Thomas Fjellstrom in "Fullscreen in Linux Mint"](https://www.allegro.cc/forums/thread/614387/1002294#target)

### How do I open GIF animations?
Use [algif](http://allegro5.org/algif5/).

### Should I use memory or video bitmaps?
The answer is not entirely straightforward, but here are some facts:
* Video bitmaps are generally faster than memory bitmaps.
* Converting bitmaps between memory and video is generally slow.
  * [Allegro.cc forum post by Thomas Fjellstrom in "A threaded loading screen"](https://www.allegro.cc/forums/thread/615021/1009669#target)
* Testing helps.
  * [Allegro.cc forum post by André Silva in "A threaded loading screen"](https://www.allegro.cc/forums/thread/615021/1009666#target)

### How do I prevent the task bar from appearing on top of a full-screen display?

[[See here.|Switching between fullscreen and windowed modes]]

### How do I create a multi-threaded application?

[[See here.|Multi threading]]

### How do I use Allegro with a UI engine like Awesomium?

Attach a shader as necessary to convert the UI engine's pixel format to one compatible with Allegro. Copy the pixel data to a locked video bitmap.  Unlock and draw the bitmap.

* [Allegro.cc forum posts by jmasterx in "How To Render Awesomium Into Allegro 5 Buffer" and SiegeLord in "Allegro5 and Awesomium"](https://www.allegro.cc/forums/thread/615112/1010646#target)

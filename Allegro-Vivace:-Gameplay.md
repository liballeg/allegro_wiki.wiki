[[◀ Sound|Allegro Vivace: Sound]]

---

The hour is late. The skies grow dark; the people grow restless. Brother pitted against brother. A nation at war. The rise of a hero. Also, you'll be programming a game now.


## It's pew pew time

<p align="center">
[[img/hello-08-game-logo.png]]
</p>

To be precise, you'll be making a **space shooter**: this is good for a first game, because the movement of the objects - spaceships, aliens, bullets et al - can be pretty simple to program.

We'll be making a game that's relatively easy to build on. So - if you want to make it [ludicrously complex](https://en.wikipedia.org/wiki/Shoot_%27em_up#Bullet_hell_and_niche_appeal) once we've finished - you can go right ahead, provided you've not flipped your desk by then.

Pong and Tetris are also good newbie-programmer games for the same reasons (provided you're not planning on a [battle royale](https://en.wikipedia.org/wiki/Tetris_99)).


## Achtung!

> **TLDR:** this part of the tutorial boils down to repeatedly adding some code to the bottom of a file, then reading our discussion of that code. [Skip ahead](#assets) if you don't care why.

Just so you're aware, things are about to kick up a gear. We're going to be using everything we've learnt so far - in addition to a fair amount of new stuff.

Previously, we've talked through the process of *building up* our programs, examining the obstacles as we go. However, this time, we'll be ending up with just shy of 1,000 lines of code.

With that much code, asking you to add a line here and there would be a long, difficult-to-debug process. So, to keep things simple, we're instead going to be talking through the program top-to-bottom.

### How we'll do this

Make a new `game.c` file. As we progress, copy-and-paste each block of code from the *View Source* dropdowns to the bottom of your file. Then, read what we've written about that code.

<!-- ### Files'r'us

Aside: 1,000 lines of code is a lot to put into one file. If you've not dabbled in the art of using multiple `.c` files, [this Stack Overflow question](https://stackoverflow.com/q/5128664/1993313) is a good place to start. -->

---

Let's get started. First: the fun stuff.

## Assets

[[Here's some assorted space-related imagery.|img/spritesheet.png]] Download and save it in the same directory as `game.c`, making sure it's named `spritesheet.png`.

Next up, some sound effects that absolutely, definitely have never been used in any game before. Again, save them in the same directory, making sure they're named as shown:

* [`shot.flac`](audio/shot.flac)
* [`explode1.flac`](audio/explode1.flac)
* [`explode2.flac`](audio/explode2.flac)

You'll notice that these are [FLAC files](https://xiph.org/flac/). Generally, FLAC is a good format for short samples of the pew-pew or kaboom persuasion, because the files are smaller (but of the same quality) as WAVs. There's info aplenty on their website if you're interested in why.

If you want to listen to those sound effects now, [VLC Player](https://www.videolan.org/vlc/index.en-GB.html) will do the trick.

## Headers

Time for some code. Here's our first copy-paste of the day:

<details>
<summary>View source</summary>

```c
#include <stdio.h>
#include <stdlib.h>
#include <allegro5/allegro5.h>
#include <allegro5/allegro_font.h>
#include <allegro5/allegro_primitives.h>
#include <allegro5/allegro_audio.h>
#include <allegro5/allegro_acodec.h>
#include <allegro5/allegro_image.h>
```

</details>

We'll be using every addon we've come across so far:

* `font`: for displaying the player's score, and showing a humiliating 'game over' when they fail.
* `primitives`: always useful to have, but we're only going to use it to draw some stars.
* `audio` and `acodec`: for the aforementioned pew-pew sounds.
* `image`: we've already got an image to load, so we'll need this.


## General stuff

Time for some global variables and helper functions:

<details>
<summary>View source</summary>

```c
long frames;
long score;

void must_init(bool test, const char *description)
{
    if(test) return;

    printf("couldn't initialize %s\n", description);
    exit(1);
}

int between(int lo, int hi)
{
    return lo + (rand() % (hi - lo));
}

float between_f(float lo, float hi)
{
    return lo + ((float)rand() / (float)RAND_MAX) * (hi - lo);
}

bool collide(int ax1, int ay1, int ax2, int ay2, int bx1, int by1, int bx2, int by2)
{
    if(ax1 > bx2) return false;
    if(ax2 < bx1) return false;
    if(ay1 > by2) return false;
    if(ay2 < by1) return false;

    return true;
}
```

</details>

Other than the usual `must_init`, this is where things start getting interesting.

### Ubiquitous variables

```c
long frames;
long score;
```

*Of course* the player has a score, but we're also interested in the number of frames we've rendered so far. More on this later.

### Randomness

```c
int between(int lo, int hi)
{
    return lo + (rand() % (hi - lo));
}

float between_f(float lo, float hi)
{
    return lo + ((float)rand() / (float)RAND_MAX) * (hi - lo);
}
```

We've added a cheeky couple of functions here to generate random numbers within a range (`lo` and `hi`).

[As you may be aware](https://youtu.be/dwI5b-wRLic), most games rely on a degree of randomness. Ours will be no different.

### Collision detection

Apologies in advance for what you're about to read.

```c
bool collide(int ax1, int ay1, int ax2, int ay2, int bx1, int by1, int bx2, int by2)
{
    if(ax1 > bx2) return false;
    if(ax2 < bx1) return false;
    if(ay1 > by2) return false;
    if(ay2 < by1) return false;

    return true;
}
```

If you've gone anywhere near games development before, you'll likely know well of the nightmare that is [collision detection](https://en.wikipedia.org/wiki/Collision_detection#Video_games).

In simple terms, this is how we know whether the things in our game - the player, the enemies, the bullets - have hit each other. If we didn't do this, nobody would be able to kill anybody else. How awful!

There are [[plenty of ways|Collision Detection 2D]] to do collision detection, but in the interests of not driving you completely mad, we're going with the simplest method: **bounding boxes**.

How does this work, <abbr title="I know you didn't ask. Apologies.">you ask?</abbr> Well, imagine we want to check whether two objects - A and B - are hitting each other. We give each object a box, and then - in our `collide` function - we do a nifty bit of maths to check whether the two boxes overlap:

[[img/hello-09-collision.png]]

In the example on the left, `collide` would return `false`; on the right, it'd return `true`.

For the moment, we'll leave it at that. Don't worry if this is puzzling; it's absolutely fine for you to treat the `collide` function as a mysterious black box for now.


## Display stuff

Let's add some code to set up and use an `ALLEGRO_DISPLAY`:

<details>
<summary>View source</summary>

```c
#define BUFFER_W 320
#define BUFFER_H 240

#define DISP_SCALE 2
#define DISP_W (BUFFER_W * DISP_SCALE)
#define DISP_H (BUFFER_H * DISP_SCALE)

ALLEGRO_DISPLAY* disp;
ALLEGRO_BITMAP* buffer;

void disp_init()
{
    al_set_new_display_option(ALLEGRO_SAMPLE_BUFFERS, 1, ALLEGRO_SUGGEST);
    al_set_new_display_option(ALLEGRO_SAMPLES, 8, ALLEGRO_SUGGEST);

    disp = al_create_display(DISP_W, DISP_H);
    must_init(disp, "display");

    buffer = al_create_bitmap(BUFFER_W, BUFFER_H);
    must_init(buffer, "bitmap buffer");
}

void disp_deinit()
{
    al_destroy_bitmap(buffer);
    al_destroy_display(disp);
}

void disp_pre_draw()
{
    al_set_target_bitmap(buffer);
}

void disp_post_draw()
{
    al_set_target_backbuffer(disp);
    al_draw_scaled_bitmap(buffer, 0, 0, BUFFER_W, BUFFER_H, 0, 0, DISP_W, DISP_H, 0);

    al_flip_display();
}
```

</details>

Back near the beginning of this tutorial, we mentioned that our program's window is pretty small - especially if you're using a retina display - and that we'd sort this out later.

We've finally dealt with this problem in the above code. It's now possible to **scale up** the display - giving us a nice pixelated look.

*If you're interested, there's an in-depth discussion of this on the [[Resolution Independence]] article.*

### How it works

We start by defining some kooky-lookin' constants:

```c
#define BUFFER_W 320
#define BUFFER_H 240

#define DISP_SCALE 2
#define DISP_W (BUFFER_W * DISP_SCALE)
#define DISP_H (BUFFER_H * DISP_SCALE)
```

The `BUFFER` we're referring to here has a relatively small size: 320x240. Regardless of the size of the player's screen, this is the size of the play area we want to present to them:

<p align="center">
[[img/hello-10-unscaled.png]]
</p>

Next, we define our `DISP`lay's size as a multiple of `BUFFER_W` and `BUFFER_H`. We then initialize both the display and this mysterious `BUFFER` in the `disp_init` function:

```c
ALLEGRO_DISPLAY* disp;
ALLEGRO_BITMAP* buffer;

void disp_init()
{
    disp = al_create_display(DISP_W, DISP_H);
    must_init(disp, "display");

    buffer = al_create_bitmap(BUFFER_W, BUFFER_H);
    must_init(buffer, "bitmap buffer");
}

void disp_deinit()
{
    al_destroy_bitmap(buffer);
    al_destroy_display(disp);
}
```

The last time we created an `ALLEGRO_BITMAP`, we used the image addon. This time, not so! We've just gone ahead and created one with nothing in particular on it. <small>Yet.</small>

And, like the lawful neutrals we are, we've also added a `display_deinit` ('display deinitialize') function to destroy these before the program ends.

Now comes the kicker:

```c
void disp_pre_draw()
{
    al_set_target_bitmap(buffer);
}

void disp_post_draw()
{
    al_set_target_backbuffer(disp);
    al_draw_scaled_bitmap(buffer, 0, 0, BUFFER_W, BUFFER_H, 0, 0, DISP_W, DISP_H, 0);

    al_flip_display();
}
```

We're going to call these functions before and after we draw a frame. Here's what's going on:

* [`al_set_target_bitmap`](https://liballeg.org/a5docs/trunk/graphics.html#al_set_target_bitmap) tells Allegro that we want to draw to our `buffer` rather than to the screen.
  * Yes, this is something you can do.
* Later on, [`al_set_target_backbuffer`](https://liballeg.org/a5docs/trunk/graphics.html#al_set_target_backbuffer) tells Allegro that we want to draw to the screen again.
* We then use [`al_draw_scaled_bitmap`](https://liballeg.org/a5docs/trunk/graphics.html#al_draw_scaled_bitmap) to scale up our small `buffer` to fill the screen.
* We then [`al_flip_display`](https://liballeg.org/a5docs/trunk/display.html#al_flip_display) as per usual.

### Show me!

Certainly. We've set our `DISP_SCALE` to `2`, meaning our 320x240 `buffer` will be scaled up to fill a 640x480 screen:

[[img/hello-11-scaled.png]]

> **TODO**

---

[[Epilogue ▶|Allegro Vivace: Epilogue]]

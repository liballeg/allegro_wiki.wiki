[[◀ Sound|Allegro Vivace: Sound]]

---

The hour is late. The skies grow dark; the people grow restless. Brother pitted against brother. A nation at war. The rise of a hero. Also, you'll be programming a game now.


## It's pew pew time

To be precise, you'll be making a **space shooter**: this is good for a first game, because the movement of the objects - spaceships, aliens, bullets et al - can be pretty simple to program.

We'll be making a game that's relatively easy to build on. So - if you want to make it [ludicrously complex](https://en.wikipedia.org/wiki/Shoot_%27em_up#Bullet_hell_and_niche_appeal) once we've finished - you can go right ahead, provided you've not flipped your desk by then.

Pong and Tetris are also good newbie-programmer games for the same reasons (provided you're not planning on a [battle royale](https://en.wikipedia.org/wiki/Tetris_99)).


## Achtung!

> **TLDR:** this part of the tutorial boils down to repeatedly adding some code to the bottom of a file, then reading our discussion of that code. [Skip ahead](#headers) if you don't care why.

Just so you're aware, things are about to kick up a gear. We're going to be using everything we've learnt so far - in addition to a fair amount of new stuff.

Previously, we've talked through the process of *building up* our programs, examining the obstacles as we go. However, this time, we'll be ending up with just shy of 1,000 lines of code.

With that much code, asking you to add a line here and there would be a long, difficult-to-debug process. So, to keep things simple, we're instead going to be talking through the program top-to-bottom.

### How we'll do this

Make a new `game.c` file. As we progress, copy-and-paste each block of code in the *View Source* dropdowns into your file. Then, read what we've written about that code.

<!-- ### Files'r'us

Aside: 1,000 lines of code is a lot to put into one file. If you've not dabbled in the art of using multiple `.c` files, [this Stack Overflow question](https://stackoverflow.com/q/5128664/1993313) is a good place to start. -->

---

We'll get started now. The first bit shouldn't surprise you too much:


## Headers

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
<br>

We'll using every addon we've come across so far. That's all there is to say here.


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
<br>

Other than the usual `must_init`, this is where things start getting interesting. Firstly:

```c
long frames;
long score;
```

Seems we'll be keeping track of the player's score for a start, but we'll also be counting the total number of frames that have elapsed. There are a few reasons for this! (but we'll get to that later.)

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

We've defined a cheeky couple of functions here to get random numbers within a given range. We'll be using these a lot!

On a more general note, randomness in games is very important - Game Maker's Toolkit has a [video on the subject](https://youtu.be/dwI5b-wRLic) that's worth a watch.

### Collision detection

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

If you've gone anywhere near games development, you'll know well of the nightmare that is [collision detection](https://en.wikipedia.org/wiki/Collision_detection#Video_games). To the uninitiated, collision detection is just that: the mechanism by which we know whether two on-screen objects are colliding. Generally, it's a pain. We are thus going to keep this quick.

The simplest way of implementing collision detection is by using *bounding boxes*. If you've come across the term 'hitbox' in gaming, this is its origin; we consider boxes drawn around the two objects we want to check for collision, and then we consider whether the boxes overlap.

The `collide` function does just that. Given two boxes `a` and `b`, with their corresponding top-left (`x1`, `y1`) and bottom-right (`x2`, `y2`) points, it first aims to prove that the boxes *aren't* overlapping.

We can check this mathematically by considering whether any edge of box `a` is outside of its opposing edge on box `b`. If this is the case (for any of the edges), the boxes aren't overlapping. Otherwise, we have a collision.

If this sounds confusing, don't force yourself to understand it just yet - especially if you've never looked at collision detection before! Come back to it later on; we've got more important stuff to do.

> **TODO**

---

[[Epilogue ▶|Allegro Vivace: Epilogue]]

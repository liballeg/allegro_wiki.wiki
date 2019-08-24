[[◀ Input|Allegro Vivace: Input]]

---

> Some thoughts have a certain sound, that being equivalent to a form. Through sound and motion, you will be able to paralyze nerves, shatter bones, set fires, suffocate an enemy or burst his organs. We will kill until no Harkonnen breathes Arrakeen air. — *Paul Atreides*

Luckily, sound in Allegro 5 is markedly simpler than what this Paul bloke is on about. If you just want to load a sample and play it, your life will be easy. If you want to put the fear of God into your players by creating an all-encompassing orchestral soundscape, juggling lots of samples and music, your life will be a bit more complicated.

We'll start with the easy life.

## Setting things up

Firstly, we'll need to link against the **audio** and **audio codecs** addons.

*Note: yes, these addons are separate things. We won't go into why, but trust us, it's good that they're like this.*

As before, Visual Studio users should enable these addons through the GUI. The rest of you will want to update your compile-and-run commands:

```bash
gcc hello.c -o hello $(pkg-config allegro-5 allegro_font-5 allegro_primitives-5 allegro_audio-5 allegro_acodec-5 --libs --cflags)
./hello
```

As with the previous section, we're going to scale our code back first - so once again, save any bizarre experimentations you may have done, because we're going back to a (relatively) clean slate. Grab the following code:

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

void must_init(bool test, const char *description)
{
    if(test) return;

    printf("couldn't initialize %s\n", description);
    exit(1);
}

int main()
{
    must_init(al_init(), "allegro");
    must_init(al_install_keyboard(), "keyboard");

    ALLEGRO_TIMER* timer = al_create_timer(1.0 / 30.0);
    must_init(timer, "timer");

    ALLEGRO_EVENT_QUEUE* queue = al_create_event_queue();
    must_init(queue, "queue");

    al_set_new_display_option(ALLEGRO_SAMPLE_BUFFERS, 1, ALLEGRO_SUGGEST);
    al_set_new_display_option(ALLEGRO_SAMPLES, 8, ALLEGRO_SUGGEST);
    al_set_new_bitmap_flags(ALLEGRO_MIN_LINEAR | ALLEGRO_MAG_LINEAR);

    ALLEGRO_DISPLAY* disp = al_create_display(640, 480);
    must_init(disp, "display");

    ALLEGRO_FONT* font = al_create_builtin_font();
    must_init(font, "font");

    must_init(al_init_primitives_addon(), "primitives");

    must_init(al_install_audio(), "audio");
    must_init(al_init_acodec_addon(), "audio codecs");
    must_init(al_reserve_samples(16), "reserve samples");

    al_register_event_source(queue, al_get_keyboard_event_source());
    al_register_event_source(queue, al_get_display_event_source(disp));
    al_register_event_source(queue, al_get_timer_event_source(timer));

    bool done = false;
    bool redraw = true;
    ALLEGRO_EVENT event;

    al_start_timer(timer);
    while(1)
    {
        al_wait_for_event(queue, &event);

        switch(event.type)
        {
            case ALLEGRO_EVENT_TIMER:
                // game logic goes here.
                redraw = true;
                break;

            case ALLEGRO_EVENT_KEY_DOWN:
            case ALLEGRO_EVENT_DISPLAY_CLOSE:
                done = true;
                break;
        }

        if(done)
            break;

        if(redraw && al_is_event_queue_empty(queue))
        {
            al_clear_to_color(al_map_rgb(0, 0, 0));
            al_draw_text(font, al_map_rgb(255, 255, 255), 0, 0, 0, "Silence");

            al_flip_display();

            redraw = false;
        }
    }

    al_destroy_font(font);
    al_destroy_display(disp);
    al_destroy_timer(timer);
    al_destroy_event_queue(queue);

    return 0;
}
```
</details>
<br>

Compile and run; you'll agree that it produces no sound yet. Before we get to that, there are a couple of things to notice:

```c
#include <allegro5/allegro_audio.h>
#include <allegro5/allegro_acodec.h>
```

You'll probably be getting used to including the header files for the addons we're using by now, so here we are. Likewise, we've initialized them before starting our game loop:

```c
must_init(al_install_audio(), "audio");
must_init(al_init_acodec_addon(), "audio codecs");
must_init(al_reserve_samples(16), "reserve samples");
```

The only thing of note here is the call to [`al_reserve_samples`](https://liballeg.org/a5docs/trunk/audio.html#al_reserve_samples). We'll come back to this in more detail later; for the moment, all you need to know is that we're telling Allegro to expect that we might go so far as to play 16 sounds at once. This might sound excessive, but you haven't seen what's coming next.

## Load sample, play sample

Firstly, you'll need a sound to play, which should obviously be [this elephant](http://www.wavsource.com/snds_2018-06-03_5106726768923853/animals/elephant.wav). It's [WavSource](http://www.wavsource.com/)'s finest.

Download it and put it in your program's directory as `elephant.wav`. Once you've done that, loading it is easy enough - we use [`al_load_sample`](https://liballeg.org/a5docs/trunk/audio.html#al_load_sample). Add this to your init code:

```c
ALLEGRO_SAMPLE* elephant = al_load_sample("elephant.wav");
must_init(elephant, "elephant");
```

Like the rest of stuff we've `create`d or `load`ed, you'll want to `destroy` it when the program ends with [`al_destroy_sample`](https://liballeg.org/a5docs/trunk/audio.html#al_destroy_sample). Put this above the rest of your deinitialization code:

```c
al_destroy_sample(elephant);
```

We're going to make this play every time the E key is pressed. [Get your towels ready.](https://www.youtube.com/watch?v=avaSdC0QOUM&feature=youtu.be&t=26) At the moment, our program behaves as it did before we tamed the keyboard in the previous section: every key quits. As before, we'll stop that from happening; 'Esc' will be the kill switch.

So, change the `ALLEGRO_EVENT_KEY_DOWN` case as follows:

```c
case ALLEGRO_EVENT_KEY_DOWN:
    if(event.keyboard.keycode == ALLEGRO_KEY_E)
        al_play_sample(elephant, 1.0, 0.0, 1.0, ALLEGRO_PLAYMODE_ONCE, NULL);
    if(event.keyboard.keycode != ALLEGRO_KEY_ESCAPE)
        break;

// keep the 'display close' case as it was:
case ALLEGRO_EVENT_DISPLAY_CLOSE:
    done = true;
    break;
```

Also very important: update your call to [`al_draw_text`](https://liballeg.org/a5docs/trunk/font.html#al_draw_text).

```c
al_draw_text(font, al_map_rgb(255, 255, 255), 640/2, 480/2, ALLEGRO_ALIGN_CENTER, "Knock knock, it's Nelly");
```

Compile and run. Press the E key. Listen to what you've created. Additionally, for a rapid-fire experience, swap `ALLEGRO_EVENT_KEY_DOWN` for `ALLEGRO_EVENT_KEY_CHAR`.

### Sound engineering primer, part I

You'll probably have noticed that [`al_play_sample`](https://liballeg.org/a5docs/trunk/audio.html#al_play_sample) is what's doing the work here. The sequence of parameters we've given it is a bit cryptic, though - so let's take a look:

```c
al_play_sample(
    elephant,              // the sample to play
    1.0,                   // gain ('volume')
    0.0,                   // pan ('balance')
    1.0,                   // speed
    ALLEGRO_PLAYMODE_ONCE, // play mode
    NULL                   // sample id
);
```

* **Gain**: how loudly to play the sample. `1.0` means the sample will be played at its original power, `0.0` means it'll be silent, and anything above `1.0` will *amplify* the sample. Use this to destroy your users' eardrums without consent, if that's your thing. Also, this isn't technically the same as 'volume'; we won't go into why, but by all means [read up on it](https://www.musicianonamission.com/gain-vs-volume/).
* **Pan**: your in-car stereo probably calls this 'balance' - yet trivially, this setting pans the sample between your left and right speakers. `0.0` is centered, `-1.0` is fully to the left, and `1.0` is fully to the right.
* **Speed**: yes, you can make the elephant sound like a mouse with a trumpet if you so choose.
* **Play mode**: if you like, you can set this to loop the sample - [see the docs](https://liballeg.org/a5docs/trunk/audio.html#allegro_playmode). Be warned that with our current setup, this means the sample will *never stop playing*. Consider yourself warned.
* **Sample ID**: we'll get onto these later.

Before we move on, try messing around with all of these (including the sample ID if you're a big nerd - [read up](https://liballeg.org/a5docs/trunk/audio.html#allegro_sample_id)).

Here's a recap:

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

void must_init(bool test, const char *description)
{
    if(test) return;

    printf("couldn't initialize %s\n", description);
    exit(1);
}

int main()
{
    must_init(al_init(), "allegro");
    must_init(al_install_keyboard(), "keyboard");

    ALLEGRO_TIMER* timer = al_create_timer(1.0 / 30.0);
    must_init(timer, "timer");

    ALLEGRO_EVENT_QUEUE* queue = al_create_event_queue();
    must_init(queue, "queue");

    al_set_new_display_option(ALLEGRO_SAMPLE_BUFFERS, 1, ALLEGRO_SUGGEST);
    al_set_new_display_option(ALLEGRO_SAMPLES, 8, ALLEGRO_SUGGEST);
    al_set_new_bitmap_flags(ALLEGRO_MIN_LINEAR | ALLEGRO_MAG_LINEAR);

    ALLEGRO_DISPLAY* disp = al_create_display(640, 480);
    must_init(disp, "display");

    ALLEGRO_FONT* font = al_create_builtin_font();
    must_init(font, "font");

    must_init(al_init_primitives_addon(), "primitives");

    must_init(al_install_audio(), "audio");
    must_init(al_init_acodec_addon(), "audio codecs");
    must_init(al_reserve_samples(16), "reserve samples");

    ALLEGRO_SAMPLE* elephant = al_load_sample("elephant.wav");
    must_init(elephant, "elephant");

    al_register_event_source(queue, al_get_keyboard_event_source());
    al_register_event_source(queue, al_get_display_event_source(disp));
    al_register_event_source(queue, al_get_timer_event_source(timer));

    bool done = false;
    bool redraw = true;
    ALLEGRO_EVENT event;

    al_start_timer(timer);
    while(1)
    {
        al_wait_for_event(queue, &event);

        switch(event.type)
        {
            case ALLEGRO_EVENT_TIMER:
                // game logic goes here.
                redraw = true;
                break;

            case ALLEGRO_EVENT_KEY_DOWN:
                if(event.keyboard.keycode == ALLEGRO_KEY_E)
                    al_play_sample(elephant, 1.0, 0.0, 1.0, ALLEGRO_PLAYMODE_ONCE, NULL);
                if(event.keyboard.keycode != ALLEGRO_KEY_ESCAPE)
                    break;

            case ALLEGRO_EVENT_DISPLAY_CLOSE:
                done = true;
                break;
        }

        if(done)
            break;

        if(redraw && al_is_event_queue_empty(queue))
        {
            al_clear_to_color(al_map_rgb(0, 0, 0));
            al_draw_text(font, al_map_rgb(255, 255, 255), 640/2, 480/2, ALLEGRO_ALIGN_CENTER, "Knock knock, it's Nelly");

            al_flip_display();

            redraw = false;
        }
    }

    al_destroy_sample(elephant);
    al_destroy_font(font);
    al_destroy_display(disp);
    al_destroy_timer(timer);
    al_destroy_event_queue(queue);

    return 0;
}
```
</details>

## Streams

*Note: those of you who don't need convincing that streams are useful and cool should just [skip ahead to the code](#using-streams). This section is mainly education on why we use them.*

### Why bother streaming?

When we called [`al_load_sample`](https://liballeg.org/a5docs/trunk/audio.html#al_load_sample), we loaded `elephant.wav` into memory in its entirety and kept it there. Most game sound effects aren't too long - probably a few seconds at most - so, provided you don't have too many, it's often more than reasonable to load absolutely all of them into memory when your program starts, and leave them there until it quits.

With this in mind: how do we handle longer sounds - specifically music? Your average 3:30 pop track, when encoded as a 320kbps MP3, weighs in at **8.4MB**. On today's computers, where even the cheapest laptop brings 4GB RAM to the table, keeping this one track in memory wouldn't be too bad. Right?

Well: even if your game did only need to play this one piece of music, we haven't considered how much space it'll occupy once it's *decoded*. Would does this involve, you might ask?

* Most audio formats - like MP3 - are heavily compressed. When playing back an MP3, the computer must first transform it into a readily-readable format. This is the *decoding*.
* For snappy playback, `ALLEGRO_SAMPLE`s are thus decoded before being stored in memory. If they weren't, we'd need to decode them every time we wanted to play them, which would be slow.
* The decoded format in which the samples are stored in memory will generally be pretty close in structure (and therefore in memory requirements) to a WAV file.
* If you've ever converted an MP3 to WAV, you'll probably have noted the crazy increase in size; this is because WAVs are uncompressed, unlike MP3s.

So, when loading your 3:30 track into an `ALLEGRO_SAMPLE`, Allegro will actually be allocating something more like <a href="img/hello-aside-01-streams.png" target="_blank" rel="noopener noreferrer"><strong>37MB</strong> of RAM</a>. Scale this up to multiple tracks, and you're easily into the *hundreds* of megabytes; safe to say that things aren't looking so fresh now.

If only there was an easy way to seamlessly load in a bit of the music at a time, decode it, play it, and then move onto the next bit?

### Using streams




> **TODO**

---

So here is the resulting code:

<details>
<summary>View Code</summary>

```c
#include <stdio.h>
#include <stdlib.h>
#include <allegro5/allegro5.h>
#include <allegro5/allegro_font.h>
#include <allegro5/allegro_primitives.h>
#include <allegro5/allegro_audio.h>
#include <allegro5/allegro_acodec.h>

ALLEGRO_PATH   * g_pSoundPath = NULL;    // path to our sound folder
ALLEGRO_SAMPLE * g_pSound = NULL;        // a pointer to our sample

void must_init(bool test, const char *description)
{
    if(test) return;

    printf("couldn't initialize %s\n", description);
    exit(1);
}

int main()
{
    must_init(al_init(),              "allegro");
    must_init(al_install_keyboard(),  "keyboard");
    must_init(al_install_audio(),     "audio");
    must_init(al_init_acodec_addon(), "audio codec");
    must_init(al_reserve_samples(5),  "reserve 5 samples");

    // set the soundpath
    g_pSoundPath = al_get_standard_path(ALLEGRO_RESOURCES_PATH);
    al_append_path_component(g_pSoundPath, "sound");

    // load the soundfile
    al_set_path_filename(g_pSoundPath,"sound.wav");
    g_pSound  = al_load_sample(al_path_cstr(g_pSoundPath, ALLEGRO_NATIVE_PATH_SEP));
    if (g_pSound == NULL)
    {
       printf("couldn't load sound");
       exit(1);
    }


    ALLEGRO_TIMER* timer = al_create_timer(1.0 / 30.0);
    must_init(timer, "timer");

    ALLEGRO_EVENT_QUEUE* queue = al_create_event_queue();
    must_init(queue, "queue");

    al_set_new_display_option(ALLEGRO_SAMPLE_BUFFERS, 1, ALLEGRO_SUGGEST);
    al_set_new_display_option(ALLEGRO_SAMPLES, 8, ALLEGRO_SUGGEST);
    al_set_new_bitmap_flags(ALLEGRO_MIN_LINEAR | ALLEGRO_MAG_LINEAR);

    ALLEGRO_DISPLAY* disp = al_create_display(640, 480);
    must_init(disp, "display");

    ALLEGRO_FONT* font = al_create_builtin_font();
    must_init(font, "font");

    must_init(al_init_primitives_addon(), "primitives");

    al_register_event_source(queue, al_get_keyboard_event_source());
    al_register_event_source(queue, al_get_display_event_source(disp));
    al_register_event_source(queue, al_get_timer_event_source(timer));

    bool done = false;
    bool redraw = true;
    ALLEGRO_EVENT event;

    float x, y;
    x = 100;
    y = 100;


    #define KEY_SEEN     1
    #define KEY_RELEASED 2

    unsigned char key[ALLEGRO_KEY_MAX];
    memset(key, 0, sizeof(key));


    al_start_timer(timer);
    while(1)
    {
        al_wait_for_event(queue, &event);

        switch(event.type)
        {
            case ALLEGRO_EVENT_TIMER:
                if(key[ALLEGRO_KEY_UP])
                    y--;
                if(key[ALLEGRO_KEY_DOWN])
                    y++;
                if(key[ALLEGRO_KEY_LEFT])
                    x--;
                if(key[ALLEGRO_KEY_RIGHT])
                    x++;

                if(key[ALLEGRO_KEY_ESCAPE])
                    done = true;

                if (key[ALLEGRO_KEY_F1] & KEY_RELEASED)
                   al_play_sample( g_pSound,                //The sample we loaded
                                   1.0,                     // The volume
                                   ALLEGRO_AUDIO_PAN_NONE,  // The panning
                                   1.0,                     // playing speed
                                   ALLEGRO_PLAYMODE_ONCE,   // play just once
                                   NULL);                   // pointer to a ALLEGRO_SAMPLE_ID,
                                                            // not needed in this case

                for(int i = 0; i < ALLEGRO_KEY_MAX; i++)
                    key[i] &= KEY_SEEN;

                redraw = true;
                break;

            case ALLEGRO_EVENT_KEY_DOWN:
                key[event.keyboard.keycode] = KEY_SEEN | KEY_RELEASED;
                break;
            case ALLEGRO_EVENT_KEY_UP:
                key[event.keyboard.keycode] &= KEY_RELEASED;
                break;

            case ALLEGRO_EVENT_DISPLAY_CLOSE:
                done = true;
                break;
        }

        if(done)
            break;

        if(redraw && al_is_event_queue_empty(queue))
        {
            al_clear_to_color(al_map_rgb(0, 0, 0));
            al_draw_textf(font, al_map_rgb(255, 255, 255), 0, 0, 0, "X: %.1f Y: %.1f", x, y);
            al_draw_filled_rectangle(x, y, x + 10, y + 10, al_map_rgb(255, 0, 0));

            al_flip_display();

            redraw = false;
        }
    }

    al_destroy_font(font);
    al_destroy_display(disp);
    al_destroy_timer(timer);
    al_destroy_event_queue(queue);

    return 0;
}

```
</details>

### Epilogue
All verry nice, but there is a problem here.
If we keep stuffing all setupcode in the beginning of main() we will end up with a big mess. So the next thing I'll add is a sort of intermezzo about writing some clean setup code. until then...

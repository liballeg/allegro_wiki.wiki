[[◀ Sound|Allegro Vivace: Sound]]

---

The hour is late. The skies grow dark; the people grow restless. Brother pitted against brother. A nation at war. The rise of a hero. Also, you'll be programming a game now.

## The Lighting of the Beacons

The plan is to create a simple space shooter which increases in difficulty the longer it's played.

Back in the days of Allegro version 4, the first port of call for your average aspiring DOS game programmer would be the demo game that came with the library - and as it happens, we're going to make something quite similar.

*If you're interested, gameplay footage of the old demo has [found its way onto YouTube](https://www.youtube.com/watch?v=vKtf6b5I6To).*

We're going to be using things we've learnt from all of the previous sections, along with a couple of new tricks. Before any of this, though, we're going to strip back our code once more - albeit retaining all of the addons we've used previously:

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

    must_init(al_init_image_addon(), "image");

    ALLEGRO_FONT* font = al_create_builtin_font();
    must_init(font, "font");

    must_init(al_init_primitives_addon(), "primitives");

    must_init(al_install_audio(), "audio");
    must_init(al_init_acodec_addon(), "audio codecs");
    must_init(al_reserve_samples(32), "reserve samples");

    al_register_event_source(queue, al_get_keyboard_event_source());
    al_register_event_source(queue, al_get_display_event_source(disp));
    al_register_event_source(queue, al_get_timer_event_source(timer));

    bool done = false;
    bool redraw = true;
    ALLEGRO_EVENT event;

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
                // game logic goes here.

                if(key[ALLEGRO_KEY_ESCAPE])
                    done = true;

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

To summarize:

* The image, primitives, font and audio addons are back, but we're not loading any images or audio into our program just yet.
* We're back to using the [["better method"|Allegro Vivace: Input#a-better-method]] of handling keyboard input, to make sure we never miss a keypress between frames.

With this, we're actually in a good place to start coding our gameplay. There is *one* more thing to do, though:

```c
ALLEGRO_TIMER* timer = al_create_timer(1.0 / 60.0);
```

Increase your FPS to 60. No more half measures.

## The Hero's Welcome

We're now going to bring back our old friend: the red box. The up/down/left/right keyboard movement we gave it is exactly what we need to get the player's spaceship moving around the screen.

> **TODO:** adapt code for box

## The Empowerment of the Ancient Symbols

> Load sprites

## The Great Calamity

> Introduce aliens

## The Trial of Boxes

> Collision detection

## The Reunification of Spirits

> Polishing: stars etc.

---

[[Epilogue ▶|Allegro Vivace: Epilogue]]

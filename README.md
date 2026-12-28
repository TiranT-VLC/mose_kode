# morse_kode

Morse code on your Kode Dot: type a text and hear it, key it by hand with the buttons or a real key, let the Dot listen and read it to you, or learn the letters by ear. In English and Spanish. [Leer en castellano](LEEME.md).

## What you need

- A **Kode Dot** with kodeOS. The app uses its speaker, its microphone, its buttons and its LED.
- Optional: a **Morse key** or paddles, wired to the expansion header.

## Using it

The first start asks for the language. In every menu the pad moves the yellow ring, the blue button chooses and the red button goes back; a finger on the glass works too. From the menu, the red button returns to kodeOS.

- **Send text.** Type on the keypad: press a key again to step through its letters, hold it for its digit. The Morse shows under the text. **Send** plays it, one letter at a time on the glass.
- **Encode.** Left is a dot and right is a dash; held down they repeat, and both together alternate. The blue button is a straight key: a tap is a dot, a hold is a dash. Pause to end a letter, pause longer to end a word. Up deletes the last letter and down clears the text.
- **Decode.** Put the Dot near the sound. It finds the tone (375 to 1500 Hz) and the speed by itself, and the microphone's gain follows the sound. **Squelch** (up and down, or - and +) moves the white mark on the level: nothing under it is read. **Lock tone** stays on the tone heard and takes no other, which helps with voices or music around.
- **Learn.** The Dot sounds a letter by chance, lights it on the LED, or both, and you tap which one it is. Right, the LED goes green and the letter stays on the glass in green. Wrong, the LED goes red and the letter sounds again: there are three tries, and then it stays in red. **Repeat** sounds it once more.
- **Settings.** Language, speed (5 to 30 words per minute), tone, volume, microphone gain (automatic or fixed), the white LED when sending, the white LED when receiving, which side is the dot, the external key, the headphones, how Learn gives the letters, and the version.

If your letters come out split when you key by hand, lower the speed: it also sets how long a pause may be.

## An external key

It works in Encode. The contact is between a pin and GND, with nothing else: the pins' own pull-ups are used. The names are engraved on the case beside each hole.

```
Kode Dot, screen facing you, the header on its top edge

 back     3V3  IO9  IO11 IO13 GND  IO21 IO20 IO18 IO16  5V
 front     5V  IO8  IO10 IO12 IO14 GND  IO19 IO17 IO15 3V3

 Straight key             Paddles

 IO13 ------o             IO13 ------o  dot
             \                       /
 GND  ------o             GND  ------o  common
                                      \
                          IO14 ------o  dash
```

On a 3.5 mm stereo jack, the usual wiring is IO13 to the tip, IO14 to the ring and GND to the sleeve. **External key** in Settings shows this wiring on the glass: a tap or the blue button goes from a straight key to paddles and to off, and the red button goes back. Never wire a key to 5V or 3V3, and never connect a key that carries a voltage of its own.

When it is **off** the app leaves IO13 and IO14 alone, so a module may stay on them.

## Headphones

Wired headphones take the sound in place of the speaker, on IO21. **Headphones** in Settings turns them on and off and shows the wiring on the glass; turning them on sounds a dot. While they are on the speaker is silent. Three parts go between the pin and a 3.5 mm stereo jack:

```
 IO21 ---[ 220 ohm ]---(+ 10 uF -)---+--- tip and ring, joined
                                     |
                                 [ 100 ohm ]
                                     |
 GND  -------------------------------+--- sleeve
```

The capacitor is electrolytic, 16 V or more, its + towards the 220 ohm resistor. Do not leave it or the resistors out: without them the pin's own voltage reaches the headphones. IO21 is taken only while a sound plays and is free the rest of the time and when they are off. Start with the volume low, with the headphones off your ears.

## What it does

- **International Morse** (ITU-R M.1677-1): letters, digits and punctuation, plus the N with tilde and the opening marks of Spanish. Accented vowels are sent plain.
- **Signs that are no character** show as `*`.

## Not there yet

- **One sender at a time.** Two tones at once, or music behind the signal, confuse the decoder.
- **It does not listen while it sounds.** The Dot's audio is one way at a time.

---

- Every screen, the buttons, the LED, the speaker, the microphone, the external key, the learning, the settings after a reset and the installation from kodeOS 0.1.6, in Kode's emulator (`kode-emu`).
- Not yet with real headphones on IO21.

## Credits and licence

Built on Kode's [kode-sdk](https://github.com/kodediy/kode-sdk) and started from its [app template](https://github.com/kodediy/kode-app-template). The screen is drawn with [LVGL](https://lvgl.io).

GPL-3.0-or-later: see `LICENSE` and `NOTICE.md`.

+++
title = "Building a Sleep-Sound Player on a Maker Pi Pico"
date = 2026-11-02
draft = true
+++

# Building a Sleep-Sound Player on a Maker Pi Pico

Nov 2, 2026

## Why build a sleep-sound box

I wanted something that plays rain or a waterfall at night, loops it for hours, and fades out on its own. My phone can do that, but then my phone is lit up next to the bed. So I went digging in the parts drawer instead.

What I came out with: a Cytron Maker Pi Pico, an original Pico, a DFPlayer Mini I'd failed to get working before, an 8-ohm speaker, and a 1.3" OLED. One day later I had a working player. Getting there took more detours than I expected, so this post covers the detours too.

## The hardware

The Maker Pi Pico does most of the work here. It already has a micro-SD slot, a 3.5 mm audio jack, three buttons, and an RGB LED, so the only thing I wired up by hand was the screen.

- **Board:** Cytron Maker Pi Pico Rev 1.2 with an original Raspberry Pi Pico
- **Screen:** 1.3" 128x64 OLED, 7-pin SPI (SH1106 controller)
- **Audio:** onboard jack into a pair of powered PC speakers
- **Storage:** onboard micro-SD slot

| Function | Pins | Notes |
| --- | --- | --- |
| Audio L / R | GP18 / GP19 | PWM; the buzzer shares GP18, so flip its switch to mute |
| SD card | GP10 SCK, GP11 MOSI, GP12 MISO, GP15 CS | SPI1; pull up GP13 and GP14 |
| OLED | GP2 SCK, GP3 MOSI, GP5 CS, GP6 DC, GP7 RES | SPI0, moved off its default pins |
| Buttons | GP20, GP21, GP22 | Hardware pull-ups on Rev 1.2 |
| RGB LED | GP28 | WS2812, used as a night-light |

One trap: the Pico core's default SPI0 pins include GP18 and GP19, which are the audio jack. Set the OLED's pins before the display library starts, or the screen and the audio fight over the same pins.

## The DFPlayer Mini detour

I started with the DFPlayer Mini, because it decodes MP3s by itself and only needs serial commands. I'd tried it before and never got a peep out of it.

The breakthrough was testing it with no microcontroller at all. Power on VCC and GND, the speaker across SPK\_1 and SPK\_2, and a jumper to tap IO\_2 to ground. That plays the next track. It played. So the card, speaker, and module were fine, and every earlier failure was wiring or code.

A few things I learned on the way:

- The speaker goes across SPK\_1 and SPK\_2. Neither wire goes to ground.
- Files go in a folder named `mp3`, named `0001.mp3`, `0002.mp3`, and so on.
- Power it from 5 V with a big capacitor nearby. The amp pulls current in spikes and browns out a 3.3 V rail.
- Lots of clone chips don't send the replies the DFRobot library waits for. Talking the raw serial protocol works better.

Then I hit the real problem: it wasn't loud enough. The onboard amp gives well under a watt, and a bare speaker with no box sounds thin. That's not what you want for sleep sounds. Since the Maker Pi Pico already has an audio jack and an SD slot, the DFPlayer became one module too many.

## The software

The Pico decodes the MP3s itself, using Earle Philhower's **BackgroundAudio** library. It decodes in the background on an interrupt and sends the audio out the jack as PWM on GP18/19. My loop's only job is keeping the decoder's input buffer full from the SD card. That leaves room for buttons, the screen, and the LED.

What the sketch does:

- **Loops the current sound.** When the file runs out, it seeks back to the start of the audio and keeps feeding. I skip the ID3 tag on each loop so the decoder doesn't choke on metadata.
- **Sleep timer.** 30, 60, or 90 minutes. The volume fades over the last 10 minutes, then it pauses. The fade is squared, because a straight-line fade sounds like it drops off a cliff at the end.
- **Night-light.** The WS2812 glows a dim warm amber while playing and dims with the fade.
- **Screen that goes away.** The OLED runs at low contrast and turns off after 8 seconds. While it's off, the first press on the side buttons only wakes it, so I can't change something by accident in the dark.

| Button | Short press | Long press |
| --- | --- | --- |
| GP20 | Play / pause (works with screen off) |  |
| GP21 | Next sound | Previous sound |
| GP22 | Sleep timer: off, 30, 60, 90 min | Volume step |

The sounds are hour-plus MP3s at 128 kbps, numbered so they sort in order (`01_Rain.mp3`, `02_Woodland_Waterfall.mp3`). Long files mean the tiny gap at the loop point almost never comes up.

## Gotchas that cost me time

1. **Two cores with the same board name.** I had Arduino's Mbed RP2040 core installed next to Philhower's. Both list a "Raspberry Pi Pico", and picking it grabbed the Mbed one, so BackgroundAudio couldn't find `AudioOutputBase.h`. Pick the board from the "Raspberry Pi Pico/RP2040/RP2350" submenu, or remove the Mbed core. You need Philhower 4.4.0 or newer.
2. **Turn on -O3.** The original Pico can decode 128 kbps MP3 fine, but only with Tools → Optimize → -O3. The library's author says -O3 cuts CPU use on the Pico by a very large amount.
3. **An SD card that just wouldn't answer.** My first card failed in SPI mode at 12, 4, and 1 MHz, and in native SD mode too. It works fine in the DFPlayer. A different card worked on the first try. Some cards just don't like SPI mode.
4. **Pull-ups on the SD slot.** The Maker's slot is wired for 4-bit SD mode. In SPI mode, GP13 and GP14 (DAT1/DAT2) float unless you enable pull-ups, and the datasheet says to.
5. **Don't scan the whole card.** My first version searched every folder for MP3s. On a card full of other data, it sat with the activity light pegged and never got to the screen. Now it only looks in a `sounds` folder.
6. **m4a isn't mp3.** My sound files came as m4a, which is AAC in an MP4 container. I converted them with ffmpeg to 128 kbps MP3, and stripped the metadata while I was at it.

## What's next

It works, and it's already better than leaving my phone lit up on the nightstand. Things I want to add:

- [ ] An enclosure, so it isn't a bare dev board on the dresser
- [ ] A PCM5102 I2S DAC to get rid of the faint PWM hiss in a silent room
- [ ] More sounds: brown noise, fan, thunderstorm
- [ ] Maybe a schedule over Wi-Fi/Lora if I swap in a Pico 2 W

The sketch is on my GitHub: \[link to repo\].

+++
title = "Undertow - Making a tactics game on the Arduboy"
date = 2026-12-13
draft = false
+++
# Undertow: Making a Tactics Game on the Arduboy

Dec 13, 2026

I've been super busy lately, but not updating the blog. I found my old Arduboy FX-C, and revived some old game projects I had for the platform. I didn't have the coding skills in the past to complete my ideas, but now, with Claude code, I was able to finish the engine and compress my code to add even more features.

## What Undertow is

Undertow is a Fire Emblem-style tactics game I built for the Arduboy FX-C. It has grid battles, recruitable characters, and class changes, all on a credit-card-sized handheld with a 1-bit screen.

It started out with the working title *Drowned Ford*. I've posted it on the Arduboy forums, with the files hosted on GitHub. Right now the Arduboy version is complete, and I'm playtesting a color version for the successor device, the CHGame.

## Designing for 128x64 and one bit

The Arduboy is an ATmega32U4 with 32 KB of program flash, 2.5 KB of RAM, and a 128x64 black-and-white OLED. The FX adds an external flash chip, which is what makes a game this size possible. Maps, portraits, dialogue, and chapter data live there and get streamed in as needed.

The hard limit isn't storage anymore, it's the screen. A Fire Emblem map has to read clearly at 128x64 with no color to tell your units from the enemy's. Every tile, unit sprite, and menu has to say what it is in a few pixels of black and white.

![Map Ex 1](04_map-1.png)  ![Deploy Screen](07_deploy-1.png) ![Map Ex 2](08_red_palisade-1.png) ![Ship Deck Map](11_ship_deck-1.png)
![Minimap](14_minimap-1.png) ![Map Ex 3](22_swamp-1.png) ![Map Ex 4](24_foundry-1.png)

## Finding an art style

Naming the game was easy. Making the 1-bit art look like *Undertow* and not like every other Arduboy game was the part I worried about most.

Where I landed:

- **Woodcut style for maps and dialogue.** Bold black shapes and carved-looking hatching suit 1-bit well. They give the screens texture without needing gray.
- **A heraldic shield for the combat forecast.** Before an attack, the forecast lays both units' numbers out on a shield-shaped panel. It's one of my favorite screens.
- **Two portrait styles.** Heroes get a clean-line style, and villains get a different one, so you can tell which side someone is on at a glance.

The battle screen is the one I'm least happy with. Early versions felt too bare, so it got more detail.

![Battle Screen](09_forest_battle-1.png) ![Good Guy Dialogue](28_coda-1.png) ![Bad Guy Dialogue](20_gatekeeper-1.png)
![Batle Forecast](05_forecast-1.png) ![Ranged Battle](06_battle-1.png) ![Attacking a Healer](12_sea_horror-1.png) ![Magic Battle](13_spell-1.png)

## Design decisions

A demake means picking which Fire Emblem systems earn their bytes. Here's what I kept and what I changed:

| System | My call | Why |
| --- | --- | --- |
| Weapon durability | Only fine weapons break; iron and steel never do | Keeps the good stuff special without busywork |
| Shops | Town chapters only | Makes towns feel like a breather |
| Inventory | A supply wagon instead of a 5th item slot | Less menu juggling on a tiny screen |
| Rare items | Crests, vulneraries, and silver weapons show up later and less often | Early chapters handed them out too freely; later chapters need rewards to chase |
| Recruitment | Recruitable and secret characters | The best part of the genre |
| Class changes | Yes | Gives units a long-term arc |
| Item selling | No | Unneccessary |

The rare-items change came straight out of playtesting. When silver weapons drop early, nothing later feels like a prize.

![Shop](15_shop-1.png) ![Wagon](16_wagon-1.png) ![Status Screen](26_status-1.png)

## Story and scope

The campaign is 22 main chapters plus 7 alternate X chapters, with 10 more recruitable characters spread across them.

Some of the threads:

- **A kidnapped cleric.** A healer you can rescue and recruit. Villages and villager conversations drop hints about where the cleric is being held.
- **Bells.** A lost, esoteric magic that shows up rarely. I want it to feel strange when it does appear, not like a running motif.
- **Demons.** Later chapters reveal that the villains are summoning them. The endgame is fighting them and sealing them away, with a demon portal and teleportation mechanic in the back half.

Honestly, the story is the part I'm least sure about. I've played a lot of Fire Emblem, and I keep worrying I'm rebuilding its plots without noticing.

For audio, it's sound effects plus short music stings for boss fights and dialogue scenes, not full tracks.

![Chapter Title Card](18_cliff_village-1.png) ![Chapter Clear](17_chapter_clear-1.png) ![Record](29_record-1.png)

## Testing

The physical Arduboy is somewhat of a pain to drag and drop every iteration, so almost all of my testing happens in the **Ardens** emulator. It's quick to iterate in and handles FX games.

I also play builds on my **Retroid Pocket**, through RetroArch set up for Arduboy games. I do drop it on the actual hardware from time to time jus to ensure it looks/plays alright.

The demo is up on the Arduboy forums, you can play it for free in you browser on the forum post, and the files are on GitHub if you have an Arduboy FX or want to play it through the Ardens Retroarch core.

Arduboy forum thread:
https://community.arduboy.com/t/undertow-a-woodcut-tactics-game-for-the-arduboy-fx/13776

Github repo:
https://github.com/bitb4nger/Undertow

## What's next

Short term, it's playtesting on different hardware. I'm also thinking about redoing it in color for the CHGame.

After Undertow, I'm going to make a **Battlezone-style wireframe tank game** with multiplayer. The idea is to run it on the CHGame, Arduboy's color RISC-V handheld, with LoRa radios over UART for head-to-head play. I've been playing with LoRa modules on the Pico lately, so that part feels within reach. First step is ordering a CHGame.

---
title: 'ESE 1110 Final Project: SplashShot'
date: 2026-12-25
draft: false
description: 'My ESE 1110 final project. A robot that aims, shoots, and keeps score at water pong, built from scratch in about a month.'
status: 'Complete'
tags: ['ESE 1110', 'SolidWorks', 'Arduino', 'load cells', 'laser cutting', '3D printing']
repo: 'https://github.com/IKnowUCantPvp/splashshot'
demo: 'https://www.youtube.com/watch?v=49Zo3vOfvwE'
image: 'images/splashshot/tray-finished.jpg'
---

SplashShot is a water pong robot. A turret launcher aims at a cup and shoots a ping pong ball with two
flywheels. The tray under the cups feels the ball land, and that cup's LEDs flip from yellow to green.
Five of us built it for ESE 1110 at Penn, in about a month.

I poured everything I had into this project and discovered that I genuinely love working on something
wholeheartedly. So, I am proud to showcase my baby: SplashShot.

**Links**

- Demo video: [YouTube](https://www.youtube.com/watch?v=49Zo3vOfvwE)
- Devpost write-up: [devpost.com/software/splashshot](https://devpost.com/software/splashshot)
- Code: [GitHub](https://github.com/IKnowUCantPvp/splashshot)

{{< youtube 49Zo3vOfvwE >}}

**Team 01:** Massimo Centofanti, Eli Gray, Nathan Ma, Thiago Pereira, Jayden McPherson.

**My part:** the CAD, the wiring, and the physical assembly. I didn't write the code.

## Where the idea came from

I wanted to build a handheld game console, something like a Game Boy Color. The group went with Thiago's
idea instead: cup pong, with sensors under the cups and LEDs that show which cups got hit. I pushed to add
a robot that shoots at the cups, so one person could practice alone.

It started on paper.

![The first sketch of the tray](/images/splashshot/tray-sketch.jpg)

## The PCB that never happened

I designed a custom LED ring PCB in Altium to sit under each cup. Then the course budget said no, so the
ring got dropped. We put four through-hole LEDs on top of each cup puck instead, with the pins going
straight through the plastic.

![The LED ring PCB I designed in Altium](/images/splashshot/led-ring-pcb.png)

![A close-up of the ring's traces](/images/splashshot/led-ring-pcb-traces.png)

## CAD

I did the CAD in SolidWorks. I was the only one on the team with CAD and laser cutting experience.

**The tray.** Six cups in a triangle. Each cup sits on its own 3D printed puck, and each puck bolts to its
own load cell. The lid has one big cutout, so it drops on last, after the pucks are in.

![The tray with all six cup spots](/images/splashshot/cad-tray-cups.png)

![Tray dimensions](/images/splashshot/cad-tray-dimensions.png)

![The lid: one cutout for all six cups](/images/splashshot/cad-tray-lid.png)

![A puck sitting on its load cell under the lid](/images/splashshot/cad-puck-exploded.png)

![The cup puck](/images/splashshot/cad-puck.png)

**The launcher.** A big gear plate on a lazy susan bearing, turned 5:1 by a small gear on a stepper motor.
That gives it about ±25° of aim. The top plate has slotted motor mounts (±3 mm), so we could tune the gap
between the flywheels to grip a 40 mm ball. The flywheels are my own 58 mm prints.

![The gear plate](/images/splashshot/cad-gear-plate.png)

![The pinion gear on the stepper](/images/splashshot/cad-pinion.png)

![The top plate with slotted motor mounts](/images/splashshot/cad-top-plate.png)

![The 58 mm flywheel](/images/splashshot/cad-flywheel.png)

## Building it

Most of the build happened over Thanksgiving week. I put in over 50 hours, 12 to 18 hours a day.

![Laser-cut and printed parts all over a lab table](/images/splashshot/lab-table-parts.jpg)

**The tray.** Six bar load cells, each with an HX711 amplifier.

![Laying out the load cells on the tray](/images/splashshot/load-cells-layout.jpg)

![A load cell with its printed spacer](/images/splashshot/load-cell-spacer.jpg)

![Mounting a load cell to the board](/images/splashshot/load-cell-mount.jpg)

![The underside, all wired up](/images/splashshot/tray-underside-wired.jpg)

![First cup test on a puck](/images/splashshot/cup-on-puck-test.jpg)

**The launcher.** Two brushless motors spin the flywheels in opposite directions and squeeze the ball out.

![A printed flywheel](/images/splashshot/printed-flywheel.jpg)

![Flywheels with a ball between them](/images/splashshot/flywheels-with-ball.jpg)

![The launcher on its gear turret](/images/splashshot/launcher-turret.jpg)

<video src="/videos/pong-flywheels.mp4" controls muted playsinline loop style="max-width:100%;max-height:560px"></video>

<video src="/videos/pong-turntable.mp4" controls muted playsinline loop style="max-width:100%;max-height:560px"></video>

**The wiring.** This is where the tray turned into a bird's nest.

![Breadboards on the tray](/images/splashshot/tray-breadboards.jpg)

![The wire mess](/images/splashshot/tray-wire-mess.jpg)

![Early breadboard testing](/images/splashshot/breadboard-test.jpg)

The finished tray. Yellow means the cup is still in play. Green means it got hit.

![The finished tray](/images/splashshot/tray-finished.jpg)

## How it all fits together

![System flow diagram from our final presentation](/images/splashshot/system-diagram.jpg)

Three Arduino UNO R4 WiFi boards: one runs the launcher, and two split the tray, three cups each. They all
talk over Wi-Fi to a web app the team wrote. The app keeps score, aims and fires the launcher, and has an
Auto mode that picks a cup that's still standing and shoots at it.

![The app's game screen](/images/splashshot/app-game.png)

![Live readings from every load cell](/images/splashshot/app-tray-loadcells.png)

![Setting up the distance for Auto mode](/images/splashshot/app-calibrate.png)

## Behind the scenes

The stuff that isn't in the Devpost write-up.

**Stepper chips as LED drivers.** We needed to switch 24 LEDs. The stepper driver boards had ULN2003 chips
in sockets, so I pulled them out and used them as LED switches, two LEDs per output. It worked on the
first test. I genuinely could not believe we found that.

**I ran out of pins by one.** I counted my LED wire pairs and had 11. I needed 12, so I squeezed one more
onto the last open spot on the breadboard. Somehow I also ended up with pins 0 through 13, which is 14
pins, and I still don't know how.

**A load cell reading 511 means it has no power.** A puck kept saying "pressed" with nothing on it. The raw
number was frozen at 511. Its amplifier just wasn't getting power. Re-seating one jumper fixed it.

**Every LED turned on at once.** Pulling one wire made all the LEDs light up. Two things were going on: the
other Arduino was still running an old LED test, and a loose wire from the ground rail was plugged into an
Arduino pin.

**LiPo batteries were banned.** So I pulled the power supply out of my old Dell computer and turned it into
a 12 V supply for the motors.

![The Dell power supply](/images/splashshot/dell-psu.jpg)

![Checking the 12 V rail](/images/psu-12v-test.jpg)

**Then 12 V turned out to be way too much.** A brushless motor spins at about its KV rating times the
voltage. Our 2200 KV motor at 12 V is around 26,000 RPM with no load. Even at the lowest throttle, the
ball flew way past the tray. One multiplication would have caught that before we built anything.

**The speed sensors gave up at 3,000 RPM.** We added IR sensors to measure wheel speed. Past about
3,000 RPM they just stopped counting. We filmed it in slow motion to check that the tab wasn't bending. It
wasn't. The sensors were just too slow.

![The IR speed sensors](/images/splashshot/ir-speed-sensors.jpg)

![A speed sensor mounted by the flywheel](/images/splashshot/ir-sensor-mounted.jpg)

**The lab had no buck converters.** The fix was to lower the voltage. The only converter the lab had was a
5 V one, which was too low. So on demo week we ran the motors off a bench supply at 6 V. The first time I
turned it on, nothing happened. The display read 0.001 V, because it was set to 0.

![The only buck converter the lab had](/images/splashshot/only-buck-converter.jpg)

![0.001 V: the bench supply was set to zero](/images/splashshot/bench-supply-zero-volts.jpg)

![The ESC power wiring on Wagos](/images/splashshot/esc-wagos.jpg)

At 6 V, both wheels finally spun at a usable speed. Even the fast motor.

**I uploaded the launcher code to a tray board.** That tray then started reporting itself as the
launcher. That's why the app said the launcher was online after I unplugged the real one. It also wiped
the tray's saved settings, so I had to redo all of them.

**The cups kept "hitting" each other.** A ball landing in one cup shook the cups next to it, and the load
cells drifted as they warmed up. The tray counted all of it as hits. It took a few rounds to fix. Now a hit
has to be a sudden jump in weight, it has to stay there for 1.5 seconds, and only one cup counts per shot.

**My team presented without me.** I couldn't make the final presentation on December 3, so I wrote up
talking points for every slide and they presented it.

## What I learned

- **Do the math before you buy parts.** KV × voltage would have told us the motors were wrong on day one.
- **Most bugs were one wire.** A loose jumper, a wire in the wrong pin, the wrong code on the wrong board.
  Swapping one thing at a time and checking again found almost all of them.
- **Sensors lie.** Load cells drift and pick up everything around them. Raw thresholds weren't enough.

## What's next

- A buck converter on the Dell supply, so it doesn't need a bench supply.
- A different flywheel speed for each row of cups, so Auto mode can reach the near and far cups equally well.
- Faster speed sensors.
- More space between the pucks, so one cup can't shake another.

## Reflections from SplashShot

I skipped most of Thanksgiving with my family to work on this project. I ended up doing most of it myself,
putting in over 50 hours and spending 12 to 18 hours a day on the project. I had so so so much
fun. Waking up, grabbing a Wawa coffee, going to AGH, and going home at 2am was the best experience ever.
Each revision, each test, each wall I hit that I managed to find a way around, like turning my old PC's power
supply into the motor supply, felt so good to overcome.

I don't regret putting in 18 hour workdays on this beauty, because it represents what I came to Penn to do:
to build cool shit. I hope to continue doing this in my ESE 2920 class, Invention Studio. Stay tuned for that.

I can't describe with words how draining yet fun this project was, but I hope to find other things to pour
my soul into like this.

またね！

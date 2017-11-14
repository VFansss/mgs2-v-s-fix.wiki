I swear: this page of the tutorial doesn't take you more than 2 minute.

Settings is divided into different category.

1. [Resolution Tab](Settings-Menu#Resolution-Tab)
2. [Controls Tab](Settings-Menu#Controls-Tab)
3. [Graphics Tab](Settings-Menu#Graphics-Tab)
4. [Other Tab](Settings-Menu#Other-Tab)

***
# Resolution Tab

[[images/Tab_Resolution.PNG]]

**1) Resolution**

:information_source: V's will try to auto-detect you monitor resolution.

You can change monitor Width and Height resolution manually. Be aware to insert valid ones, cause fix doesn't check if entered resolution is supported by monitor (this is intended).

**2) Mantain Aspect Ratio**

:information_source: Widescreen Fix provided by nemesis2000

If you play on a widescreen monitor/resolution the game (that didn't know what even 'widescreen' mean) will stretch game image resulting with character and general image stretched. This will restore a widescreen image like you should see on a modern game (In graphics, I mean. Nothings is modern more than MGS2 plot).

:+1: Greatly improve image good looking

:warning: It will activate automatically if V's fix recognize a known working resolution. It will work good even with untested ones, so activate it manually if you dare.

**3) Extra widescreen options**

They can be enabled only if 'Mantain Aspect Ration' is enabled.

**Fullscreen Cutscene**

This remove the black border on top and bottom of the screen when looking an ingame cutscene. Can be activated only with "Mantain Aspect Ratio" turned ON

**Optimized 16:9 FOV**

🆕 Inserted in 1.04

MGS2 isn't intended to be viewed in widescreen, so without this it may happen (on certain areas) to view outside the map. [See this image for reference](https://github.com/VFansss/mgs2-v-s-fix/wiki/images/widescreen_glitch.jpg).

Enabling this option will fix this issues, restricting FOV on these areas. Can be arbitrarily disabled.

V's advice: Put it to 'on'.

**4) Windows Mode**

Display the game not fullscreen but inside a window.

You will play the game inside a window, on Windows. Fantastic.

**5) Laptop Mode**

:exclamation: Pay attention

Game has a LOT of problem with coexisting Intel Integrated Graphics and dedicated VGA adapter.

If you play on a LAPTOP that has an Intel VGA EVEN if you run the game using a dedicated VGA enable this.
This should be enabled always when you play from a laptop (that why is called "Laptop Mode")

:information_source: This should be auto-detected by V's Fix

:exclamation: Settings this wrong can cause some graphical glitches. See 'troubleshooting' page of the guide for more info.

**6) Graphical Adapter**

:exclamation: Pay attention

If more graphical adapter are installed on the machine, more than one entry will be displayed on this list.

Choose the one you prefer (if more than one appear) and be sure that is coherently runned on the selected VGA. This (expecially on laptop) should require some kind of operation inside your installed VGA driver control panel. Unfortunately this can't be done automatically by the fix.

:information_source: This is important especially on laptops, that can choose to run the game using integrated VGA or a dedicated one.

***
# Control Tab

[[images/Tab_Controls.PNG]]

:information_source: Gamepad inputs restored thanks to XInput Plus software done by 0dd14

The only available option here is to restore automatically xbox 360 gamepad support.

:information_source: If you have some driver for other kinds of gamepad (Like a PS3 gamepad) that emulate xbox360 gamepad this will work anyway.

❗️ ❗️ ❗️  [You can understand what gamepads are currently supported, how to correctly perform all ingame actions and buttons inside THIS dedicated manual page.](Controllers-&-Actions)

Here you can disable gamepad support or choosing one of the 2 available button layout:

* **V's Personal Uber Layout**

This is the more comfortable layout for anyone that hasn't played the game yet, or has played the Xbox version (it share with it some similarity). 

* **PS2 Style Layout**

This is more similar to the PS2 layout button. Good for those that has played that version before. The main difference between this and my layout is that releasing a weapon hold up is performed holding up left stick, and first person view is done keep pressing RB (R1 in the PS2 original gamepad).


***
# Graphics Tab

[[images/Tab_Graphics.PNG]]

**1) Various Graphics Option**

These option are pretty straight to understand. If you have a Desktop PC set all to the max. If you have a laptop and don't want to let it catch fire set it with parsimony. :fire: :fire_engine: 

:warning: On some config 'Model Quality' on HIGH can result to graphical glitches. Use it at your risk.

:warning: 'Model Quality' on HIGH isn't much compatible with Anti-Aliasing setting, so can't be both enabled at the same time

**2) Anti-Aliasing**

:exclamation: Pay attention

:information_source: This use ENB dx8 to dx9 done by Boris Vorontsov

:information_source: External Anti-Aliasing provided by CeeJayDK using SweetFX project.

Anti-Aliasing will help to reduce....aliasing on the screen. Can be demanding on some laptop (It's using SMAA technology) but it will improve greatly the image quality. :fire: :fire_engine: 

:exclamation: Anti-Aliasing require that game exe (**mgs2_sse.exe**, not the fix executable) must work under "Windows XP (Service Pack 3) Compatibility. Fix will try to apply automatically this fix into registry but can be blocked by Windows. If it didn't succeed, do it manually through exe property menu. **Starting the game with Anti-Aliasing option without compatibility applied will result in a black screen on game startup**

[For more info: WIKIPEDIA](https://en.wikipedia.org/wiki/Spatial_anti-aliasing)

:warning: Anti-Aliasing setting isn't much compatible with 'Model Quality' on HIGH, so can't be both enabled at the same time

**3) Extra-Cool Effect**

They were present inside the original configurator in 4 different checkbox:

* FOCUS
* STEALTH Effects
* Codec Focus
* VR Mission Effects

I've included them under one single option.

I swear: If someone email me saying what's the difference between ON or OFF he/she will forever have my gratitude :frog: 

***
# Other Tab

[[images/Tab_Other.PNG]]

The only 2 interesting option here are:

* Open V's Fix after playing

After you finished playing with mgs2, the game (when closing) it will automatically try to re-open V's Fix. You can override this behavior putting it to OFF.

:information_source:  Very useful for putting it into a media-center PC in living room an playing it from a Front-end without having to touch a keyboard or a mouse.

* Various sound options

I bet no one will ever change them.

***

If you have read all of that I think you will understand my work even better than me (maybe).

You have concluded your training mission, now play!

Press **SAVE** and let V's do it's magic!

The **PLAY** and have fun!

🎮 [Question about gamepads or ingame actions? Look here!](Troubleshooting-&-Debug-mode)

☠️ [There's some problem? Go to the troubleshooting page](Troubleshooting-&-Debug-mode)

🍨 [Wanna pay me an ice cream? Or simply say hello? Go here](Contacts)
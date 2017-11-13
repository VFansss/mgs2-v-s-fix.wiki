Shit happens every day.

Wouldn't be cool to have every problem and it's solution in a single page?

1. [Common problems & Common solutions](Troubleshooting-&-Debug-mode#common-problems--common-solutions)
2. [Debug Mode](Troubleshooting-&-Debug-mode#debug-mode)
3. [Known Bugs](Troubleshooting-&-Debug-mode#known-bugs)

## Common problems & Common solutions

| The common problem | The common solution|
| :---: | :---: |
| [[images/start_error.PNG]][See bigger!](images/start_error.PNG) | To start V's Fix need to apply some preliminary action. All of them need writing rights to game folder. If this error appear mean that V's, for some reason, does not have that permissions. Try to start the game disabling (temporarily) **UAC**, or _start the V's Fix using 'Admin rights'_. If you can't solve in any way [see below](Troubleshooting-&-Debug-mode#debug-mode)|
| [[images/writing_error.PNG]][See bigger!](images/writing_error.PNG) | Save as above, more or less. Also, be sure that game or any other files inside game directory is already opened/used by you or hackers when you press SAVE button|
| [[images/widescreen_glitch.jpg]][See bigger!](images/widescreen_glitch.jpg) (Image provided by Frosal6)| ~~Game isn't designed to be viewed in widescreen so this kind of things can happen. Unfortunately can't be fixed :(~~ 🆕 FALSE! Thanks to [nemesis2000](Licensing#software-contribution) contribution, from the 1.04 version you can enable the **'optimized FOV'** options from the Resolution tab. This will brilliantly solve the issue :) |
| Water look strange: like it's missing it's texture | I bet you are playing on a laptop. Be sure that "Laptop mode" is enabled. Also, if you have more than one VGA adapter on your laptop (Like a dedicated VGA and an integrated one) be sure to bind game to the correct one you have selected from settings menu. Unfortunately this can't be done automatically in any way so you must do it manually! [More info here](Settings-Menu#resolution-tab)  |
| I open the V's Fix but I can't see....anything! | [Look below](Troubleshooting-&-Debug-mode#debug-mode) |

Let's do a pause ⏸ 

| Other common problem | Other common solution|
| :---: | :---: |
| [[images/start_error.PNG]][See bigger!](images/start_error.PNG) | To start V's Fix need to apply some preliminary action. All of them need writing rights to game folder. If this error appear mean that V's, for some reason, does not have that permissions. Try to start the game disabling (temporarily) **UAC**, or _start the V's Fix using 'Admin rights'_. If you can't solve in any way [see below](Troubleshooting-&-Debug-mode#debug-mode)|
| [[images/writing_error.PNG]][See bigger!](images/writing_error.PNG) | Save as above, more or less. Also, be sure that game or any other files inside game directory is already opened/used by you or hackers when you press SAVE button|
| [[images/widescreen_glitch.jpg]][See bigger!](images/widescreen_glitch.jpg) (Image provided by Frosal6)| ~~Game isn't designed to be viewed in widescreen so this kind of things can happen. Unfortunately can't be fixed :(~~ 🆕 FALSE! Thanks to [nemesis2000](Licensing#software-contribution) contribution, from the 1.04 version you can enable the **'optimized FOV'** options from the Resolution tab. This will brilliantly solve the issue :) |
| Water look strange: like it's missing it's texture | I bet you are playing on a laptop. Be sure that "Laptop mode" is enabled. Also, if you have more than one VGA adapter on your laptop (Like a dedicated VGA and an integrated one) be sure to bind game to the correct one you have selected from settings menu. Unfortunately this can't be done automatically in any way so you must do it manually! [More info here](Settings-Menu#resolution-tab)  |
| I open the V's Fix but I can't see....anything! | [Look below](Troubleshooting-&-Debug-mode#debug-mode) |

## Known Bugs

These bug exist even on the original version, and they aren't caused by my fix. Unfortunately I'm not good enough to adjust them. :expressionless: 

| The known bug | My solution |
| :---: | :---: |
|With Widescreen Fix, bitmap element will remeain stretched. (Obliviously, but better say it)| Complain Konami|
|Intro movie (the one that play just after game launching) can freeze on some configuration. Can be skipped pressing any button. SOLVED!|Complain Konami, or check the solution above. Or both.|
|Some game model can sudden become black on cutscene| Complain Konami|
|On some boss battle audio...disappear completely! **I must return to the main menu, go to SETTINGS and put back SE and Music to the max**. What a silly stupid bug! I can't believe no one saw that during quality check! | Complain Konami|
|On Tanker chapter the marine commandant speaking video isn't visible or has a green screen on it. It's caused by some Dx8 api that don't work good on recent OS. Even original game has it. The only way to fix it is to play on Windows XP without SP2 (cause SP2 I think will upgrade some Dx library and break something). I didn't have found a way to fix it. If someone know how to deal with that please let me know.| Complain Konami|

## Debug Mode

Debug mode is introduced in v1.03 and help me to identify what goes wrong with the fix. It can be enabled in 2 ways:

* Launching MGS2SSetup.exe using "-debug" (without quote) parameter
* Creating a file inside GAME DIRECTORY/bin folder with this name (without quote): "debug.sss"

What's happen after that?

When fix is launched it will log all it's action inside a .txt file.
You can find **MGS2_VFix_debug.txt** on your desktop.

It's very useful if you want to understand better what's happening.

Also if you want to report me a bug/problem can be useful to send that file to me so I can look into it and understand better the situation!
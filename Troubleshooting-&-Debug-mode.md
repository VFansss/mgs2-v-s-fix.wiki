Shit happens every day.

Wouldn't be cool to have every problem and it's solution in a single page?

1. [Common problems & Common solutions](Troubleshooting-&-Debug-mode#common-problems--common-solutions)
2. [Debug Mode](Troubleshooting-&-Debug-mode#debug-mode)
3. [Known Bugs](Troubleshooting-&-Debug-mode#known-bugs)

## Common problems & Common solutions



## Known Bugs

These bug unfortunatelly exist even on the original version, and they aren't caused by my fix. Unfortunatelly I'm not good enough to adjust them. :expressionless: 

| The known bug | My solution |
| :---: | :---: |
|With Widescreen Fix, bitmap element will remeain stretched. (Obliviously, but better say it)| Complain Konami|
|Intro movie (the one that play just after game launching) can freeze on some configuration. Can be skipped pressing any button. SOLVED!|Complain Konami, or check the solution above. Or both.|
|Some game model can sudden become black on cutscene| Complain Konami|
|On some boss battle audio...disappear completely! **I must return to the main menu, go to SETTINGS and put back SE and Music to the max**. What a silly stupid bug! I can't belive no one saw that during quality check! | Complain Konami|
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
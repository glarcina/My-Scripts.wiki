# How to map keyboard commands to Mouse Buttons

## Installation

`sudo apt-get install xbindkeys xautomation x11-utils`

## Configuration & Setup

### Identify the mouse's button numbers 
1. Run `xev`
2. A small white windows will appear, put your mouse in it and press your mouse buttons one at a time.  This window will also log movements so keep your mouse still when pressing the button.

You should see something like the example below:
> ButtonRelease event, serial 41, synthetic NO, window 0x4c00001,
> root 0x2e9, subw 0x4c00002, time 25804905, (31,28), root:(821,80),
> state 0x110, **button 1**, same_screen YES

3. Record each button's number

### Create an xbindkeys config file

`xbindkeys --defaults > $HOME/.xbindkeysrc`

### Identify your keys

`xbindkeys -k`

### Add Key/Button Bindings to Config File

Look for block comments titled, **xbindkeys configuration** and **End of xbindkeys configuration** to enter your desired key(s) binding to mouse button using [`xte`](https://linux.die.net/man/1/xte).

The following commands were entered to remap the Next (button 8) and Previous (button 9) mouse buttons used for browser navigating to instead toggle between workspaces in Ubuntu 16.04 GNOME edition.

`//# Toggle UP one Workspace `

` "xte 'keydown Control_L' 'keydown Alt_L' 'key Up' 'keyup Alt_L' 'keyup Control_L'"`

  `b:9`

`//# Toggle DOWN one Workspace `

 `"xte 'keydown Control_L' 'keydown Alt_L' 'key Down' 'keyup Alt_L' 'keyup Control_L'"`

  `b:8`

### Apply Changes
`killall xbindkeys && xbindkeys`

## References
- https://askubuntu.com/questions/152297/how-to-configure-extra-buttons-in-logitech-mouse
- https://blog.hanschen.org/2009/10/13/mouse-shortcuts-with-xbindkeys/
- https://askubuntu.com/questions/556345/configure-logitech-mouse-with-xbindkeys
- https://thecrumb.com/2015/06/03/xbindkeys/index.html



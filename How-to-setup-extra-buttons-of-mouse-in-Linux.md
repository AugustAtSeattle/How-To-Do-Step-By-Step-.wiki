I bought a Logitech mouse. It works well on windows and mac. But Its extra buttons can't work on linux. Following is tutorial to setup them.

### Step 1 Install Software

`sudo apt-get install xbindkeys xautomation x11-utils`

### Step 2 Look For extra buttons ID (in a opening white window).

`xev | grep -A2 ButtonPress`

### Step 3 create Config Files

`xbindkeys --defaults > ~/.xbindkeysrc`

### Step 4 Edit Config Files and example

`gedit ~/.xbindkeysrc`

```
"xte 'mouseclick 1' 'Sleep 3' 'keydown Control_L' 'keydown Shift_L' 'key Tab' 'keyup Control_L' 'keyup Shift_L'" 
b:6
"xte 'mouseclick 1' 'Sleep 3' 'keydown Control_L' 'key Tab' 'keyup Control_L' " 
b:7
"xte 'mouseclick 1' 'Sleep 3' 'keydown Control_L' 'key w' 'keyup Control_L' " 
b:8
"xte 'keydown Control_L' 'key c' 'keyup Control_L' 'key Return' && google-chrome && xte 'keydown Control_L' 'key v' 'keyup Control_L' 'key Return'" 
b:9
```
### Step 5 Start and Reload Config Files

` killall -s1 xbindkeys &`
` xbindkeys -f ~/.xbindkeysrc`


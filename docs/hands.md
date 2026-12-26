# How to test a window

`out/hands.exe SCRIPT [FOLDER]` (`coil exe crates/hands out/hands.exe`, into a folder `out/` that exists) starts a program on a desktop that nobody sees, plays a text file to it
and says what came out. Nobody's mouse or keyboard is used, and no window shows. `crates/compare` opens its windows the same way.
The scripts of the gallery are in `crates/gallery/scripts` of `rattle-gui`. Each part gets one, and they run from that repo's folder
in both themes:

    out/hands.exe crates/gallery/scripts/switch.txt

| Line | What it does |
|---|---|
| `run PROGRAM.exe ARGUMENT...` | starts the program. Quotes keep an argument with spaces together |
| `size W H`, `scale PERCENT` | the size of the inside of the window, and the scale of its monitor |
| `theme dark`, `theme light` | the colours of this window alone. Windows' own setting stays |
| `key NAME` | such as `key Tab`, `key Shift+Tab`, `key Ctrl+A`. The program makes the typed character itself |
| `type TEXT` | the finished characters, as an input method delivers them |
| `move X Y`, `press X Y`, `release X Y`, `click X Y`, `right X Y` | the mouse, in the pixels of the inside. A held button looks held |
| `wheel X Y STEPS` | above 0 it is turned toward the person |
| `leave` | the mouse goes out of the window |
| `sizing RIGHT DOWN` | resizes with "Size" of the window's menu and the arrows, this many steps of 8 pixels. The first arrow of a side takes that edge, so below 0 it takes the left or the upper one |
| `stretch RIGHT DOWN` | drags the lower right corner of the border with the mouse, this many steps of 8 pixels |
| `still` | waits until two pictures in a row are the same, at most 5 s |
| `wait MS` | does nothing for MS milliseconds, at most 600000 |
| `until NAME SECONDS` | waits until the window is like NAME, a picture of this run or a .png file, at most SECONDS. For work that pauses, such as a long reading, where `still` ends too early |
| `picture NAME` | saves NAME.png in FOLDER, which is `out/hands/SCRIPT'S NAME` if it isn't given |
| `same NAME OTHER`, `differs NAME OTHER` | OTHER is a picture of this run, or a .png that `picture` saved, from the script's folder |
| `close` | closes the window. A program that doesn't end in 5 s is ended |

- It ends with 0 if all is as asked. It ends with 1 if a `same`, a `differs`, a `still`, an `until`, a resize or the program failed. It ends
  with 2 if the script is wrong: it names the line and what to write. All lines are read before the program starts.
- `sizing` and `stretch` fail if a step isn't drawn within 100 ms. They print the slowest and the mean step.
- A part of the window that lies off the hidden screen isn't painted there. Before a `picture`, write `size`, which moves the window back.
- `size` takes about 100 ms itself: `hands` waits for the program to be between two messages, twice.
- The program gets an empty folder of its own as `LOCALAPPDATA`, which is deleted after the run, so it neither reads
  nor changes what you kept there.
  `compare` and `bench` do the same: `driver` starts no program without such a folder, given to it as `LOCALAPPDATA`.
- The program ends with `hands`, also when `hands` is stopped. They share a job.
- No step changes files. To change them while the window is open, let the script take `picture ready` and then `until changed.png 30`.
  An outside program waits for ready.png to appear, and then changes the files.

What a hidden desktop can't show:

| What | What happens | How this is known |
|---|---|---|
| a part of the window beyond the screen | it is black. So `hands` puts the inside at the screen's corner and refuses a larger one | tried: 2528 x 1522 on a 2560 x 1440 screen |
| the theme of the title bar | it stays as Windows is set, also after `theme light`. The pictures don't have the title bar | tried with a whole-window picture |
| a real change of the monitor's scale | the program hears the message and draws larger. Windows does not enlarge the title bar | tried: `scale 200` |
| a missing `SetCapture` | a message goes to the window wherever the point is, so a drag beyond the window always arrives | from how `crates/driver` posts it |
| the asking for `WM_MOUSELEAVE` | `leave` posts the message itself. `shell` asks Windows for it only while the real mouse is over the window | from `lent::Screen::watch_mouse_leaving`. Not tried with a real mouse |
| an input method (IME) | `type` posts finished characters. Composing and its window don't happen | from how it posts them. No input method was tried |
| a UAC prompt | it belongs to another desktop | not tried: tests ask for no rights |

`hands` drives the first visible window of the program that can take the focus. Windows puts windows of its own into
a program, such as the indicator of the keyboard's language, and they never take the focus. So a program whose own
window never takes the focus (`WS_EX_NOACTIVATE`) can't be driven.

One run of about 65 once failed: inputs did nothing and the window did not close. With a late search for the window
`hands` picked such a window of Windows and failed in this way every time, and that is fixed. Whether it was the
cause of that run is not known. A failed run that doesn't repeat is to be reported with its whole output.

## Compare two versions

| Command | What it does |
|---|---|
| `bench.exe OLD.exe NEW.exe FOLDER 9` | runs both on the same work in turns, 9 times each, and prints the time and the memory of reading and of a frame. It ends with 0 if both gave the same answers, 1 if they differ, 2 if it could not measure |
| `compare.exe OLD.exe NEW.exe FOLDER` | opens both programs on the folder, does the same clicks in each, and compares six pictures pixel by pixel. It saves them as BMP files beside itself, and ends with 0 if all are the same, 1 if some differ, 2 if it could not compare |

Use a small folder on `D:` that nobody changes: otherwise the numbers in the two windows can differ. Both want a folder that exists.

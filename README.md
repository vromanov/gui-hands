# gui-hands

Test a Windows program's window without a person: a text file says what to click and type, and no window appears on
your screen.

```
run out/gallery.exe dark
size 1264 761
still
picture 1-start
click 130 124
still
picture 2-right
differs 2-right 1-start
close
```

```
> .\out\hands.exe try.txt pictures
line 4: saved pictures/1-start.png, 1264 x 761
line 7: saved pictures/2-right.png, 1264 x 761
All as asked. Checks: 3.
```

The program starts on a desktop that nobody sees. Your mouse and keyboard stay yours. The gallery in this example is
from [rattle-gui](https://github.com/vromanov/rattle-gui).

## What you can do with it

| You want to | Use |
|---|---|
| click, type, scroll and resize in a window | `hands SCRIPT` |
| save pictures of a window | the script line `picture NAME` |
| see that a picture changed, or didn't | the script lines `differs` and `same` |
| test dark and light, and other scales of the screen | the script lines `theme` and `scale` |
| check that two builds of a program look the same | `compare OLD.exe NEW.exe FOLDER` |
| see whether a new build is slower or takes more memory | `bench OLD.exe NEW.exe FOLDER` |
| compare pictures pixel by pixel in your own Rattle code | the library `pictures` |

## Get started

You need:

- Windows 11, 64-bit,
- Git,
- about 150 MB of disk for the example below, most of it pictures that the script saves,
- `coil` with its toolchain, from [rattle-coil](https://github.com/vromanov/rattle-coil).

There is no release yet. A release will have `hands.exe`, `compare.exe` and `bench.exe`.
**`coil` has no release yet either**, and building it takes a copy of `coil.exe`, so today only people who have one
can go on.

The tools are written in [Rattle](https://github.com/anthropics/rattle), a Rust-like language whose **promises** a
build proves. They use [rattle-base](https://github.com/vromanov/rattle-base), and this example plays a script to the
gallery of rattle-gui. Clone all three into one folder:

```
git clone https://github.com/vromanov/rattle-base
git clone https://github.com/vromanov/rattle-gui
git clone https://github.com/vromanov/gui-hands
cd rattle-gui
mkdir out
coil exe crates/gallery_exe out/gallery.exe
coil exe ..\gui-hands\crates\hands out/hands.exe
.\out\hands.exe crates\gallery\scripts\button.txt
```

`coil exe` writes only into a folder that exists. It prints some notes and ends with the name of the file, `built in` and the seconds. The last command plays
38 checks of a button to the gallery, saves the pictures in `out/hands/button`, and ends with:

```
All as asked. Checks: 38.
```

## hands

```
hands SCRIPT [FOLDER]
```

It plays the script and puts the pictures in `FOLDER`, which is `out/hands/NAME-OF-THE-SCRIPT` without one. All lines
that a script can have are in [docs/hands.md](docs/hands.md).

| It ends with | When | What it prints |
|---|---|---|
| 0 | all is as asked | `All as asked. Checks: 3.` |
| 1 | a check or the program failed | `FAILED line 8: 2-right and 1-start differ in the box (16, 108, 168, 140).` |
| 2 | the script is wrong | `The run stopped. click.txt, line 3: a side of a window is 100 to 8000 pixels.` |

The first failed line above comes from the script at the top with `same` in place of `differs`.

## compare

```
compare REFERENCE.exe NEW.exe FOLDER
```

It starts both programs with `FOLDER` as their argument, does the same in each (a move, two clicks, a right click and a new size),
and compares six pictures pixel by pixel. The clicks fit a map of tiles, such as that of
[diskmap](https://github.com/vromanov/diskmap), for which it was made.

```
> compare.exe old.exe new.exe sample
reference: closed with status 0
new: closed with status 0
1-whole: 1264 x 761, 408 colours, the same
2-hover: 1264 x 761, 418 colours, the same
3-opened: 1264 x 761, 156 colours, the same
4-deeper: 1264 x 761, 156 colours, the same
5-back: 1264 x 761, 408 colours, the same
6-smaller: 884 x 561, 408 colours, the same
All 6 pictures are the same. They are in ...
```

It saves the pictures as BMP files beside itself. It ends with 0 if all are the same, with 1 if some differ, and with
2 if it could not compare them.

## bench

```
bench OLD.exe NEW.exe FOLDER [RUNS]
```

It runs both programs in turns, 7 times each without `RUNS`, and prints the middle, the least and the most. The
programs have to know `--scan FOLDER` and to print a line `scan_us` with the microseconds of their work, as
`diskmap.exe` does. This run compares one build with a copy of itself, on a desktop computer that was busy with other
work, so the differences are noise:

```
> bench.exe old.exe new.exe sample
...\sample, 7 runs of each in turns, and 5 with 200 frames. The middle, and the least..the most:
                                    old                         new                    new/old
reading the disk, ms                1.5  1.2..1.7               1.3  1.2..1.7           85%
start to end with --scan, ms        8.9  7.7..11.8              8.4  8.0..11.1          94%
all processors with --scan, ms      0.0  0.0..31.2             15.6  0.0..62.5        
most memory with --scan, MB         7.6  7.6..7.6               7.6  7.6..7.6           99%
a frame, million cycles            10.3  7.5..10.9              8.3  7.3..9.5           81%
a frame, ms                         5.6  5.5..5.6               5.5  5.5..5.6           99%
most memory with a window, MB      12.7  12.7..12.8            12.7  12.7..12.8        100%
All answers are the same: folders 6, files 8, bytes 18874368, holds 14720000, unreadable 0
```

It ends with 0 if both programs gave the same answers, with 1 if they differ, and with 2 if it could not measure.

## The library pictures

A **crate** is one library or program, in a folder of its own. To use this one, name it in your build file as
`//crates/pictures`. A `crates.paths` file beside your crates names the folder that holds it, as
[`examples/crates.paths`](examples/crates.paths) does. [`examples/diff`](examples/diff/src/main.rt) calls each
function:

```rust
let old = Picture::new(4, 3, pixels).expect("4 x 3 pixels");
let (difference, steps) = old.compare(&new);        // Inside: the box (1, 1, 3, 3)
let mut table = Table::new();
let (colours, steps) = new.colours(&mut table);     // 2
let (file, steps) = new.bmp();                      // 102 bytes
```

| Function | Asks for | Promises |
|---|---|---|
| `Picture::new(width, height, pixels)` | nothing | a picture, or nothing if the pixels don't fit the size |
| `width()`, `height()`, `pixels()` | nothing | what the picture was made of |
| `compare(other)` | nothing | `Same`, `Size`, or the smallest box around all that differs. At most one step for each pixel |
| `colours(table)` | nothing | the number of different colours, exactly one step for each pixel |
| `bmp()` | nothing | each byte of the BMP file: 54 bytes of header and 4 for each pixel |

## The crates

| Crate | What it promises |
|---|---|
| `pictures` | what the table above says |
| `hands` | nothing: it calls Windows |
| `compare` | nothing: it calls Windows |
| `bench` | nothing: it calls Windows |
| `driver` | nothing: what the three programs share, the hidden desktop and the messages |

## What is proved, and what isn't

One promise from [`pictures`](crates/pictures/src/lib.rt), of `compare`:

```
ensures same { result.0 ≡ types.Same → specs.Same self.now other.now }
```

It says: if the answer is `Same`, the two pictures are the same in size and in every pixel. This holds for every pair
of pictures, not only for those that a test tried. So a changed window can't pass as unchanged.

Not proved: `driver`, `hands`, `compare` and `bench`, the `.exe` files, which come from the source through a compiler
step that no theorem covers, and Windows. See [docs/promises.md](docs/promises.md).

## Limits

- Tried on Windows 11 on one desktop computer only.
- One run of `hands` in about 65 once failed: inputs did nothing and the window did not close. One cause with these
  signs is fixed, but it is not shown that it was the cause of that run.
- Messages are posted to the window. A real mouse, an input method and a UAC prompt don't happen. What a hidden
  desktop can't show is listed in [docs/hands.md](docs/hands.md).
- A part of a window that lies beyond the screen isn't painted.
- `compare` and `bench` fit programs like a disk map, as said above.
- The pictures are not compressed: a window of 1264 x 761 is a file of 2.9 MB.

## Build from source and test

```
mkdir out                                  # once
coil exe crates/hands out/hands.exe
coil exe crates/compare out/compare.exe
coil exe crates/bench out/bench.exe
coil all crates                            # the proof and the planted bugs of each library
```

## Help, contributing, license

- Questions, bugs and ideas: open an issue. Maintained by [@vromanov](https://github.com/vromanov).
- [CONTRIBUTING.md](CONTRIBUTING.md), [code of conduct](CODE_OF_CONDUCT.md), [security](SECURITY.md).
- [Apache License 2.0](LICENSE).

## The other repositories

- [rattle-coil](https://github.com/vromanov/rattle-coil): `coil`, which proves and builds Rattle code on Windows.
- [rattle-base](https://github.com/vromanov/rattle-base): proved libraries for any program.
- [rattle-gui](https://github.com/vromanov/rattle-gui): an engine for windows with proved parts.
- [diskmap](https://github.com/vromanov/diskmap): shows what fills a disk.
- [rattle-windows](https://github.com/vromanov/rattle-windows): the Rattle prover and compiler for Windows.
- [langbench](https://github.com/vromanov/langbench): the same tasks in several languages, timed.

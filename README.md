# gui-hands

Works a window without a person. `hands` starts a program on a desktop that nobody sees, plays a text file to it, and says
what came out. Nobody's mouse or keyboard is used, and no window shows.

## Example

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
> hands.exe try.txt pictures
line 4: saved pictures/1-start.png, 1264 x 761
line 7: saved pictures/2-right.png, 1264 x 761
All as asked. Checks: 3.
```

The gallery is from the repository `rattle-gui`. All lines of a script: [docs/hands.md](docs/hands.md).

| Program | What it does |
|---|---|
| `hands` | plays a script to a window and saves pictures |
| `compare` | opens two programs on a folder, clicks the same in both, and compares the pictures pixel by pixel |
| `bench` | runs two versions of a program in turns, and prints time and memory |

## What is proved

`pictures`: whether two pictures are the same, the smallest box around what differs, the number of colours, and each byte of
a BMP file. [docs/promises.md](docs/promises.md). `driver`, `hands`, `compare` and `bench` call Windows and promise nothing.

## Who uses it

It uses `rattle-base`. `diskmap` uses it, and the windows of `rattle-gui` are tested with it.

## Commands

```
coil all crates                          # the verdict and the planted bugs of every library
coil exe crates/hands hands.exe          # the same with compare and bench
```

`coil` reads `crates/crates.paths` from its next version. Until then both commands stop at the first crate of another
repository, with `declares no library`.

How to build, prove and stay fast: see the repository `coil`.

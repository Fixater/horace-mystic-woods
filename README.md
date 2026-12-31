# Horace in the Mystic Woods - Windows edition 1.0

The 1995 Psion Series 3a game by Michael Flash Ware, which I rebuilt for Windows from the original OPL program, graphics, fonts and sounds, so that it looks, sounds and plays as it did on the Psion 3a.

Original game © 1995 Michael Ware / Psion.  
Windows port © 2002-2026 Robert Godfrey.

**Download:** [horace-1.0.zip](horace-1.0.zip?raw=true) - `horace.exe` and these notes as `README.txt`, about 180 KB.

To play, run `horace.exe`. Notes on running it, the keys and the menus come further down, after the story of how this conversion came about.

## Background

I had a ZX Spectrum for Christmas 1983 and one of the earliest games we had was *Hungry Horace*. We later acquired *Horace Goes Skiing* and *Horace and the Spiders*. I probably spent the most time playing the latter title.

Sometime in 1985 Channel 4 broadcast some ZX Spectrum games and demos and among them was a lone screenshot for an unnamed Horace game. To this day, nobody I have spoken to knows anything about this. Perhaps it was just a mockup? We will never know.

*Horace to the Rescue* was announced in 1985 but the game never appeared and that could have been the end of it until...

When I worked at the Psion Repair Center in 1995 I learned of the existence of the Games Deluxe SSD for the Series 3a which was a collection of games and among them, *Horace in the Mystic Woods*. To this day, I believe it was one of the best commercial game releases for the machine.

There was an excellent conversion to the ZX Spectrum in 2010 by Bob Smith and, a year earlier, a remake was announced that looked excellent, but has not surfaced.

- The ZX Spectrum version: <https://bobs-stuff.itch.io/horace-in-the-mystic-woods>
- The remake: <https://tardis.dk/wordpress/?page_id=257>

## The Windows Conversion we have here...

I never learned to write machine code on the ZX Spectrum (only BASIC) and only had a basic C compiler for my Amiga 500, so it wasn't until I went to Lowestoft College that I studied Pascal and then C using what I think was a Hewlett-Packard HP 9000 running HP-UX 6. It was there, on HP-UX and its Starbase library, that I wrote my first game - *Indiana Jones And The Lost Banjo*. Terrible game.

Then in 1994 I acquired André LaMothe's *Teach Yourself Game Programming in 21 Days*, which used the C language on DOS. He followed this up in 1999 with a book called *Tricks of the Windows Game Programming Gurus*, which he updated in 2002. Much of the original framework code for the Win32 API and DirectX 8.0 for this conversion comes from there. Because I wanted both full screen and windowed modes, I borrowed heavily from the DirectX SDK's sample code. Some of the other finer Win32 API information came from Charles Petzold's *Programming Windows* (fifth edition).

About 95% of *Horace in the Mystic Woods* was written in standard Psion OPL (Organiser Programming Language) for the Series 3a, with the remainder - three small files, 829 bytes in all - written in machine code in order to bring more performance out of a machine with limited hardware capabilities when it came to arcade games.

I used a Psion utility called Revtran 6.4 to reverse translate the original executable to OPL. As a result, many (but not all) of the variables will have generic names and there are no comments etc, but this does give you the vast majority of the code - close to 2,600 lines in 56 procedures. The remaining code is 8086 machine code. The level data, settings and high score table all use Psion's own DBF format and I kept the same here. The high score table and settings files are compatible with the original machine. The original level data file, untouched, is included as a resource in the final executable file and we read from it as the Psion does. The graphics were stored in a Psion PIC file, appropriately called "Jigsaw", which was converted to Windows BMP format. The sound files were in Psion's own WVE format and there was a standard utility available to convert them to Windows WAV format. Finally there was a single custom font file with Horace and the rest were standard fonts used by the Psion Series 3a ROM. In order for it to render the same, the required fonts were extracted from the S3a and S3c ROMs and again included as resources in the final executable.

This is NOT a remake, nor an AI prompted game cranked out in an hour or so on Claude - this was an attempt to bring you as close to playing on the original machine as possible without all the pain of using an emulator etc.

I used Microsoft Visual Studio 6, a Windows XP era SDK and the DirectX 8 library. The release `.exe` is just under 500k in size and was intended to run on Windows XP. The full play test was done on Windows 11 using the debug build; the release build was then smoke tested on Windows XP and Windows 11. The one real caveat is the security features do NOT like old unsigned `.exe` files. Like the Psion, it will create a GPK folder in your Documents folder which it uses to store the high score table and settings files.

I know you would not write it this way today and at this point, I don't think I am going to get a new copy of Visual Studio and start from scratch on a newer version of DirectX. It would very much be starting again and therefore it comes as it is.

## Thanks

Last but not least, thank you to Michael (Flash) Ware himself, for writing the original and for agreeing to let us share this with others.

## Running it

Unzip both files anywhere and run `horace.exe`. Nothing is installed. It is made for Windows XP and later, and has been tested on Windows XP and Windows 11. It needs DirectX 8 or later, which those versions already have.

The display must be set to 32-bit colour (on XP: Display Properties > Settings > Color quality: Highest (32 bit)); full screen uses 640x480 in 32-bit colour.

The program is not signed, so Windows may warn about it: on Windows 8 and later click "More info", then "Run anyway"; on XP, Vista and 7 click "Run". Windows 11 with Smart App Control on, and Windows in S mode, do not run unsigned programs.

## Playing

Guide Horace through 64 levels: collect every star to open the door, then leave through it. Avoid the creatures and the spikes, and don't fall off the level.

| Key | What it does |
| --- | --- |
| Left arrow | walk left |
| Right arrow | walk right |
| Space bar | jump |

The keys can be changed on the title screen: Settings > Redefine keys.

The menu on the title screen, with its Ctrl+ shortcuts:

| Menu item | Shortcut |
| --- | --- |
| Play from start | Ctrl+P |
| Play from last level | Ctrl+L |
| Replay a level | Ctrl+R |
| The story | Ctrl+T |
| Help! | Ctrl+H or F1 |
| About | Ctrl+A |
| Game options | Ctrl+O |
| Redefine keys | Ctrl+K |
| View highscores | Ctrl+V |
| Exit | Ctrl+X |

While a level is being played the menu changes to this:

| Menu item | Shortcut |
| --- | --- |
| Pause | Ctrl+P (Space resumes) |
| Help | Ctrl+H or F1 |
| Sound options | Ctrl+S |
| Lose a life | Ctrl+D |
| Quit to title | Ctrl+T |
| Exit Horace | Ctrl+X |

The game pauses by itself if you switch to another program.

On screen the game still names the Psion's keys: for MENU use the menu bar or the Ctrl+ shortcuts, and for psion-k press Ctrl+K. The game's own boxes (Game options, Sound options, Replay a level, your name for the high scores) are worked from the keyboard only: type a number or a name, use the arrow keys to change a choice, then press Enter to accept or Esc to cancel. Redefine keys is different: it asks for three keys in turn (left, right and jump) and cannot be cancelled - Esc would be taken as one of them.

Alt+Enter switches between a window and full screen. Full screen has no menu bar: use the Ctrl+ shortcuts above (during a level the line of text under the picture gives the keys for Pause, Quit to title and Exit).

## Saved files

The high score table and the settings (difficulty, sound, keys, last level played) are kept in a GPK folder in your Documents folder, as `HORACE.HI` and `HORACE.INI` - the same file formats as the Psion's.

## Checking your copy

`horace.exe`, version 1.0, is 479,232 bytes. Its SHA-256 checksum is

```
6c38d455bea78b841fbbf3cdea42ecac5ba54b0477da0b4d3985e810f5e93f86
```

To check a copy on Windows 7 or later, open a Command Prompt in its folder and type:

```
certutil -hashfile horace.exe SHA256
```

Some versions of Windows print the same digits in pairs, with spaces between.

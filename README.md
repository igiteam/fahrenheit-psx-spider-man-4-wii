# fahrenheit-psx-spider-man-4-wii
## Fahrenheit PS2 – Spider-Man 4 Wii Remake
A remake of Spider-Man 4 Wii rebuilt using the Fahrenheit (PS2) engine and gameplay mechanics. Reimagines the Spider-Man 4 experience as a cinematic, story-driven superhero adventure, combining Fahrenheit's interactive storytelling, character interactions, dialogue choices, investigation mechanics, and cinematic sequences with Spider-Man's web-slinging, wall-crawling, crime-fighting, and superhero abilities.

## Github Treeview
[https://treegit.macosxjs.com/?url=igiteam/fahrenheit-psx-spider-man-4-wii](https://treegit.macosxjs.com/?url=igiteam/fahrenheit-psx-spider-man-4-wii)

## Github Tree Api Direct JSON
[https://api.github.com/repos/igiteam/fahrenheit-psx-spider-man-4-wii/git/trees/main?recursive=1](https://api.github.com/repos/igiteam/fahrenheit-psx-spider-man-4-wii/git/trees/main?recursive=1)


## Base Gameplay
[![Fahrenheit - fight with the Oracle](https://img.youtube.com/vi/Bjnt86uKbbI/hqdefault.jpg)](https://ytembed.macosxjs.com/?QmpudDg2dUtiYkk)

[![Let's Play Fahrenheit Indigo Prophecy Remastered 2015](https://img.youtube.com/vi/6Wqim03TWD8/hqdefault.jpg)](https://ytembed.macosxjs.com/?NldxaW0wM1RXRDg)

[![Exploring the Spider-Man 4 Cancelled Wii Prototype](https://img.youtube.com/vi/cIp8n34y_GY/hqdefault.jpg)](https://ytembedxyz.netlify.app/?Y0lwOG4zNHlfR1k)

[![SPIDER-MAN 4 – First Trailer (2026) Tobey Maguire, Sam Raimi | AI Concept](https://img.youtube.com/vi/36M3qJvckqs/hqdefault.jpg)](https://ytembedxyz.netlify.app/?MzZNM3FKdmNrcXM)

[![I Turned Sam Raimi's Spider-Man 4 Into a Real Movie (With AI)](https://img.youtube.com/vi/IbU7Z8PlkiQ/maxresdefault.jpg)](https://ytembedxyz.netlify.app/?SWJVN1o4UGxraVE)

## WS11WineCX20.0.4 (macOS Big Sur 32-bit)

[WS11WineCX20.0.4.tar.7z](https://github.com/vitor251093/porting-kit-engines/releases/download/wineskin/WS11WineCX20.0.4.tar.7z)

[![Wine Windows games on macOS](https://raw.githubusercontent.com/igiteam/igi1-macbook-3d-workstation/refs/heads/main/wine-engine-config.png)](https://github.com/igiteam/wine_engines)

## Reference links
[https://archive.org/details/spider-man-4-wii-unreleased](https://archive.org/details/spider-man-4-wii-unreleased)

[https://vimm.net/vault/66665](https://vimm.net/vault/66665)

[![Spider-Man 4 Wii](https://raw.githubusercontent.com/igiteam/fahrenheit-psx-spider-man-4-wii/refs/heads/main/spider-man-4-wii.png)](https://archive.org/download/spider-man-4-wii-unreleased/Spider-Man4-Wii-Unreleased.zip)

[![Fahrenheit PSX](https://raw.githubusercontent.com/igiteam/fahrenheit-psx-spider-man-4-wii/refs/heads/main/fahrenheit.png)](https://vimm.net/vault/66665)


# Fahrenheit Decompile (PS2)

![Game Cover](https://cdn2.steamgriddb.com/grid/15ab5ab849c7f4b389016d8a25f95f7f.png)

## About

This is a decompilation of Quantic Dream's finest murder story turned sexfest turned Matrix, Fahrenheit (also known as Indigo Prophecy). This project targets specifically a PS2 prototype which predates the final build by seven weeks, and contains an "XTRA" folder inside the DVD with two files (RUNTIME.ELF/RUNTIME.MAP) that have a litany of debugging symbols. 

Warren's coffee cup in the game says "I LOVE C++", and not surprisingly Fahrenheit was programmed fully in C++. The purpose of this decomp, then, is to help me improve my knowledge of the language as all my previous projects are in C, as well as to tap on the wealth of the aforementioned prototype's syms. 

I consider that the game already has enough ports as is and there are not much uses to be had from the decompiled source except maybe for patching some glitches on the Aspyr remaster. Your views may differ, but as such I don't plan on ever finishing this, and the intended use case for this repo is for learning and analytical purposes.

*"And that's how my story ends..."*

## Building

You'll need the `Jun 24, 2005 prototype`, which you can find on Hidden Palace. The following steps work only on Linux, but you can use WSL too:

### Clone the repo and run quickstart.sh

Copy and run the following block of commands. You might be asked for your password to install certain dependencies.

```bash
git clone https://github.com/fmil95/santamonica && \
cd santamonica && \
./scripts/quickstart.sh
```

### Extract the ELF from the prototype DVD

Copy `RUNTIME.ELF` from the `XTRA` folder of the prototype files to the `disc` directory of the project before you try to build.

### Build the project

```bash
./scripts/build.sh
```

You should see this, provided you encountered no errors during the process:

```
[XXX/XXX] sha1sum config/checksum.sha1
out/RUNTIME.ELF: OK
```

## Credits

![Game Cover](https://imgur.com/KcJyVJC.png)

This project used the [Sly Cooper and the Thievius Raccoonus decomp repo](https://github.com/TheOnlyZac/sly1) as template.



## Dev Environment

**Official White Wii Remote With Nunchuk — Tested And Working — £14.99**
[https://www.ebay.co.uk/itm/800847189353](https://www.ebay.co.uk/itm/800847189353)

**Infrared Sensor Bar USB for Wii Emulator Remote Motion Detection Setup — £6.69**
[https://www.ebay.co.uk/itm/227423830875](https://www.ebay.co.uk/itm/227423830875)

**Apple MacBook Pro Retina 15in (2014) i7 2.8GHz 16GB 1TB SSD GT 750M — £120.30**
[https://www.ebay.co.uk/itm/800844561513](https://www.ebay.co.uk/itm/800844561513)

**WS11WineCX20.0.4 (Wine engine)**
[https://igiteam.github.io/wine_engines/](https://igiteam.github.io/wine_engines/)

**Official Genuine Sony PS3 PlayStation 3 DualShock 3 Wireless Controller Black — £19.99**
[https://www.ebay.co.uk/itm/840031043465](https://www.ebay.co.uk/itm/840031043465)

**Amazon Basics 4K HDMI Cable 3m — 18Gbps High Speed with Ethernet, 4K@60Hz, 2160p — £8.44**
[https://www.ebay.co.uk/itm/327352257557](https://www.ebay.co.uk/itm/327352257557)

**wiimote_nunchuk_macosx**
[https://github.com/igiteam/wiimote-nunchuk](https://github.com/igiteam/wiimote-nunchuk)

**xbox360_input_gui_py**
[https://github.com/igiteam/xbox360_input_gui_py](https://github.com/igiteam/xbox360_input_gui_py)

**logitec_mx_mouse_3_macos**
[https://github.com/igiteam/logitec_mx_mouse_3_macos](https://github.com/igiteam/logitec_mx_mouse_3_macos)

**igi1-macbook-3d-workstation**
[https://github.com/igiteam/igi1-macbook-3d-workstation](https://github.com/igiteam/igi1-macbook-3d-workstation)

---


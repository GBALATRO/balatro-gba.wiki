:yellow_circle: **NOTE**: We use a [custom script](https://github.com/GBALATRO/balatro-gba/blob/main/scripts/generate_font.py) to generate font. However, this guide is applicable outside of this project, so it will be left up.

---

Usenti is used to export a png as a readable font for tonc's text engine: 

[Download](https://www.coranac.com/projects/usenti/)

<details>

<summary><b>How to Run on Linux</b></summary>

On linux you can run usenti with **wine** but it needs to be customized with **winetricks**. [Winetricks install](https://github.com/Winetricks/winetricks?tab=readme-ov-file#installing), installing **winetricks** will install **wine** as a dependency.

1. Download and extract the usenti zipfile into it's own directory and navigate to that directory in a terminal

2. Create a directory to save the **wine** prefix to:
> ```sh
> mkdir pfx
> ```

3. Install mfc42 into the prefix. [What is mfc42?](https://en.wikipedia.org/wiki/Microsoft_Foundation_Class_Library)
> ```
> WINEPREFIX=$(pwd)/pfx winetricks mfc42
> ```

4. Run the usenti executable with wine.
> ```sh
> WINEPREFIX=$(pwd)/pfx wine ./usenti.exe
> ```

You should be greeted with the gui.

</details>

# Obtaining an existing font

Existing font PNG images are provided by libtonc are available from it's repository under `src/font`

- https://github.com/gbadev-org/libtonc/tree/master/src/font

Our font is based on the `sys8` font, so mileage may vary for others.  

# Loading an existing font

Once you have an image of a font, open it in usenti by navigating to: **File->Open**, and selecting the file:

<img width="582" height="283" alt="image" src="https://github.com/user-attachments/assets/25d87cb9-8bdd-4e34-8a8f-c5c5d31aa917" />

_Sys8 font loaded into usenti_

# Exporting Font

To export:

1. Navigate to **Tools->Export Font** to bring up the **Font export** window.

2. In the **Font export** window make sure the highlighted settings are correct:

<img width="498" height="292" alt="image" src="https://github.com/user-attachments/assets/3046b75e-d9ff-4ec2-8753-968a35f93dab" />

_Font export window_

This will output a `.s` assembly file.

# Testing In Game

If placing directly in the `source` directory of the project, the Makefile will automatically include the `.s` file  

The output `.s` file will contain two important variables:

- `.global <filename>Font`
- `.global <filename>Glyphs`

Where **<filename>** is the `.s` file name, e.g. `cool.s` -> `.global coolFont`.

To load these into the game in the `main.c` file add/adjust externs to these variables:

```c
extern const TFont coolFont;
extern const unsigned int coolGlyphs[192];
```

Then initialize with:

```c
void init()
{
    ...
    tte_init_se(0, BG_CBB(TTE_CBB) | BG_SBB(TTE_SBB), 0, CLR_WHITE, TTE_BIT_UNPACK_OFFSET, &coolFont, NULL);
    ...
```

Then build, compile, and run!

<img width="898" height="709" alt="image" src="https://github.com/user-attachments/assets/59da2d1b-2460-4c60-a557-69efb2df05df" />

_Custom font example_


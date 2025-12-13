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

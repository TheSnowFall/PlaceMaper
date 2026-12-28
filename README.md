# PlaceMap: pick and place helper for Altium and KiCad

PlaceMap helps you **hand-solder a PCB without hunting for parts**.
Pick a value in the list and every place it goes lights up on the board.
Solder it, press **Space**, and it jumps to the next one.

- Works with **Altium** (`.PcbDoc`) and **KiCad** (`.kicad_pcb`) boards
- Reads your **BOM** (`.xlsx` or `.csv`) and shows LCSC / part numbers
- One file, nothing to install, works offline
- Your PCB and BOM **never leave your computer**

![PlaceMap demo](docs/demo.gif)

---

## Download

Click the green **Code** button, then **Download ZIP**, and unzip it.
You only need one of these two files:

| File | What it is |
|---|---|
| `PlaceMap.txt` | One-click launcher for Windows. Rename it to `.bat` (see below). |
| `PlaceMap_portable.html` | The same tool as a plain web page. Works on any computer with Chrome or Edge. |

> **Why is the launcher a `.txt` file?**
> GitHub, email and chat apps often block `.bat` files. So it is shared as `.txt`.
> You rename it to `.bat` once on your own PC.

---

## Way 1: one click from your project folder (Windows)

1. **Copy** `PlaceMap.txt` into your PCB project folder
   (the folder that has your `.PcbDoc` or `.kicad_pcb` file).
2. **Rename** it so it ends in `.bat`, for example `PlaceMap.bat`.
   Any name works, like `MyBoard_PlaceMap.bat`.
   - Can't see `.txt` at the end of the name? In File Explorer, turn on
     **View > Show > File name extensions**. Otherwise Windows makes
     `PlaceMap.bat.txt`, which still opens in Notepad.
   - Windows asks *"Are you sure you want to change it?"* Click **Yes**.
3. **Double-click** the `.bat` file.

The board and the BOM open in your browser by themselves.

**Good to know**
- It looks in that folder and its subfolders. It picks the newest boards and BOMs.
- It skips backup and history files (`History`, `__Previews`, `*-backups`, KiCad autosaves).
- If there is more than one board or BOM, choose one from the drop-down boxes at the top.
- Changed your PCB or BOM? Run the `.bat` again to load the new version.
- It never changes your project files. It only reads them.

> If Windows SmartScreen says *"Windows protected your PC"*, click
> **More info > Run anyway**. The script is plain text, so you can open it
> in Notepad and read it first.

---

## Way 2: portable page (any computer)

1. Open `PlaceMap_portable.html` in **Chrome** or **Edge**.
2. Load your design in one of these ways:
   - **Open project folder**: pick the folder. It finds the board and the BOM.
   - **Open PCB file**: pick one `.PcbDoc` or `.kicad_pcb` file. Then use **Add BOM** if you have one.
   - Or **drag** the project folder onto the page.

---

## Placing parts

![PlaceMap screen](docs/screenshot.png)

1. **Click a value** in the list on the right, for example `100nF`.
   - **Yellow** with a crosshair is the part to place now.
   - **Pink** shows the other places where the same part goes.
   - The close-up at the top right shows the footprint. The **red dot is pin 1**.
2. **Solder it, then press Space** (or **Placed, go next**).
   It is ticked, and the nearest next part is selected.
3. When one side is done, it **turns to the bottom side by itself**.
4. When a value is done, it moves on to the next value.

### Keys and buttons

| Key / button | What it does |
|---|---|
| **Space** / *Placed, go next* | Tick this part and go to the next |
| **→** / **←** | Next / previous part, without ticking |
| **F** / *Top*, *Bottom* | Flip the board. The bottom is drawn as you see it when the board is turned over |
| **R** / *Rotate* | Turn the view 90° to match the board on your bench |
| *Zoom to part* | Follow the current part up close |
| *Whole board* | Zoom out to the full board |
| Mouse | Drag to move, scroll to zoom, click a part on the board to select it |
| Search box | Type a value (`10k`), a designator (`C12`) or an LCSC number (`C14663`) |
| LCSC button | Click to copy the part number |
| *Hide finished* | Hide values that are fully placed |
| *Only parts in BOM* | Hide board parts that are not in the BOM (for example DNP parts) |
| *Start a new board* | Clear all ticks for the next PCB (you can undo it for a moment) |

Your ticks are **saved in the browser**. You can close the page and carry on later.
Using another browser, or clearing browser data, starts again with no ticks.

---

## BOM format

Any `.xlsx` or `.csv` table works if it has a **Designator** or **Reference** column.
PlaceMap also uses these columns when it finds them:

| Shown as | Column names it looks for |
|---|---|
| Value | Name, Comment, Value, Part, MPN, Description |
| Part number | LCSC / JLC first, otherwise Supplier Part, Part Number, MPN |
| Footprint | Footprint, Package |

Ranges like `R1-R5` are understood. After loading, PlaceMap tells you
if any BOM designators are missing from the PCB.

If there is no BOM, it uses the values and part numbers stored in the PCB file.

---

## Try it with the demo board

`examples/Demo_PCB.kicad_pcb` is a small sample board.
Open it with **Open PCB file**, or copy `PlaceMap.bat` next to it and double-click.

---

## FAQ

**Nothing happens / "No .PcbDoc or .kicad_pcb file was found".**
The `.bat` must be inside the project folder, next to the board file.

**The file still opens in Notepad.**
It is still named `.txt`. Turn on file name extensions (see Way 1, step 2) and rename it again.

**Does it upload my design anywhere?**
No. Everything runs in your browser on your computer. The only thing the page
loads from the internet is its font (Google Fonts). Offline, it uses a system font.

**Where does the `.bat` save its page?**
In `%LOCALAPPDATA%\PlaceMap\`. That page is a copy of the tool with your board inside it.

Made by TheSnowFall with help from [Claude](https://claude.ai) by Anthropic.

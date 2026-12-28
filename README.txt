PLACEMAP - PICK AND PLACE HELPER - HOW TO USE
=============================================

A hand-assembly helper for Altium (.PcbDoc) and KiCad (.kicad_pcb) boards.
Pick a part in the list and every place it goes lights up on the board.
Step through them one by one and tick each one off as you solder it.
Works in any Altium or KiCad project, not only this one.


WHAT IS IN THIS FOLDER
----------------------

  PlaceMap.txt                   The one-click launcher, saved as text on purpose.
                                 Rename it to .bat before you use it (see below).
                                 The top of the file is the batch script and the
                                 rest is the whole page, so it is one single file.

  PlaceMap_portable.html         The same page on its own. Open it in Chrome or
                                 Edge and load the files by hand.

  README.txt                     This file.


WAY 1: ONE-CLICK LAUNCHER (recommended)
---------------------------------------

1. Copy PlaceMap.txt into your PCB project folder, the folder that holds
   the .PcbDoc or .kicad_pcb file. Example:
     C:\Users\ERFAN-HOME-PC\Documents\GitHub\Microstiplogic\Water_tank_GW\Water_tank_GW_USB\

2. Rename the copy so it ends in .bat. Any name works, for example:
     PlaceMap.bat
     Water_tank_GW_PlaceMap.bat
   If you do not see ".txt" at the end of the name, turn on
   File Explorer > View > Show > File name extensions first, otherwise Windows
   makes "PlaceMap.bat.txt" and it will still open in Notepad.
   Windows asks "Are you sure you want to change it?" Click Yes.

3. Double-click the .bat file. A black window says
   "Looking for the board and BOM in this folder..." and the page opens in your
   default browser with the board and BOM already loaded.

What it looks at:
  - Every .PcbDoc / .kicad_pcb and every .xlsx / .csv in that folder and its
    subfolders (newest first, up to 8 boards and 40 BOM files under 5 MB).
  - It skips History, __Previews, .git, node_modules, *-backups folders,
    ~$ lock files, KiCad _autosave- and -save.kicad_pcb files.
  - If there is more than one board or BOM, pick the one you want from the
    drop-down boxes at the top of the page.

Where the page goes:
  It writes the finished page to
    %LOCALAPPDATA%\PlaceMap\<your folder name>.html
  and opens it. Your project files are only read, never changed.
  Run the .bat again after you change the PCB or BOM to get a fresh page.

If the black window stays open with "No .PcbDoc or .kicad_pcb file was found",
the .bat is not in the project folder. Move it there and run it again.


WAY 2: PORTABLE PAGE (no .bat)
------------------------------

1. Double-click PlaceMap_portable.html (Chrome or Edge).
2. Load your design one of three ways:
     Open project folder  - pick the project folder; it finds the board and BOM.
     Open PCB file        - pick one .PcbDoc or .kicad_pcb file.
     Add BOM              - then pick the BOM (.xlsx, .csv, .tsv or .txt).
   You can also drag the project folder onto the page.


THE BOM FILE
------------

Any table works if it has a Designator or Reference column (Designator,
Designators, Reference, Ref, RefDes ...). The page also uses these columns when
it finds them:
  Value:      Name, Comment, Value, Part, MPN, Description
  Part no.:   LCSC / JLC column first, otherwise Supplier Part / Part Number / MPN
  Footprint:  Footprint or Package
After loading, a message says how many BOM parts were found on the board, and
lists any BOM designators that are missing from the PCB.
"Only parts in BOM" hides board parts that are not in the BOM (e.g. DNP parts).


USING IT AT THE BENCH
---------------------

  Click a part group in the list  - every location lights up on the board.
  Search box                      - type a value (10k), a designator (C12),
                                    or an LCSC number (C1691).
  Part number button              - click to copy the LCSC / part number.
  Placed, go next  (Space)        - tick this one and jump to the next.
  Next / Previous  (Right / Left) - move without ticking.
  Top / Bottom     (F flips)      - bottom is drawn as you see it with the
                                    board turned over.
  Rotate           (R)            - turn the view 90 degrees.
  Whole board / Zoom to part      - zoom out, or follow the current part.
  Mouse                           - drag to move, scroll to zoom,
                                    click a part on the board to select it.
  Red dot in the close-up         - pin 1.
  Hide finished                   - hide groups that are fully placed.
  Start a new board               - clear all ticks for the next PCB
                                    (Undo appears for a moment).

Order: it finishes one side first and always goes to the nearest part next.

Ticks are saved in the browser, per board name plus its set of parts, so you
can close the page and carry on later. A different browser, or clearing browser
data, starts with no ticks.


GOOD TO KNOW
------------

- Old ticks from the "PCB part finder" name are not carried over.
- Your PCB and BOM never leave the computer. The only thing the page loads from
  the internet is its font (Google Fonts); offline it falls back to Segoe UI.
- Keep a clean copy of PlaceMap.txt so you can make a new .bat for each
  project. Each project folder can have its own .bat.
- Email, chat apps and Google Drive often block .bat files. That is why the
  file is shared as .txt: send the .txt, rename it to .bat on the other PC.

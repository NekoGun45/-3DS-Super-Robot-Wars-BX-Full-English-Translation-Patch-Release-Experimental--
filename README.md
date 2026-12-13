SUPER ROBOT WARS BX - ENGLISH PATCH V0.9.3
Installation guide (xdelta patches: SRW_BX_EN_V0.9.3_xdelta.zip)
================================================================

This package contains only patches. You apply them to files taken
from your own copy of the game.

Title ID of Super Robot Wars BX: 0004000000127900

Pre-patched bins: https://www.mediafire.com/file/pwe77ew8skeidqp/SRW_BX_EN_V0.9.41.zip/

WHAT YOU NEED
-------------

- A DECRYPTED dump of your own Japanese Super Robot Wars BX
  (.3ds / .cci / .cxi).
- Azahar or Citra.
- xdelta3 (https://github.com/jmacd/xdelta-gpl/releases),
  or a GUI patcher such as Delta Patcher.
- Python 3 for the helper scripts in the "tools" folder
  (https://www.python.org/downloads/ - on Windows, tick
  "Add python.exe to PATH" during setup).
  Not needed if you use ctrtool and the manual way below.


STEP 1 - GET THE ORIGINAL FILES
-------------------------------

a) RomFS files:
   In Azahar/Citra, right-click the game and choose "Dump RomFS".
   From the dumped folder you need these four files:
     arcTacPrmDat.bin
     arcCmnPrmDat.bin
     arcBtlPrmDat.bin
     arcBtlMsgDat.bin

b) code.bin - pick ONE option:

   Option 1 (Windows, easiest):
     Drag your ROM file onto tools\extract_code.bat

   Option 2 (command line):
     Open a terminal in the extracted patch folder and run:

       py tools\extract_code.py "your_rom.3ds"        (Windows)
       python3 tools/extract_code.py "your_rom.3ds"   (Linux/macOS)

     If "py" is not recognized, try "python" instead. If neither
     works, Python is not installed or not on your PATH.

   Options 1 and 2 create code_original.bin next to your ROM and
   tell you whether its MD5 is correct. The ROM is only read,
   never modified.

   Option 3 (ctrtool):
     ctrtool --exefsdir=exefs --decompresscode "your_rom.3ds"

     The code.bin must be the DECOMPRESSED one: 2,007,040 bytes,
     MD5 b9f2ff6be2f089e528fb28e74568e613. If it is smaller, you
     forgot --decompresscode.


STEP 2 - APPLY THE PATCHES
--------------------------

EASY WAY (recommended)

  1. Put xdelta3.exe inside the "tools" folder
     (or have xdelta3 on your PATH).
  2. Run:

       py tools\apply_patches.py <dumped_romfs_folder> <code_original.bin>

     Example:
       py tools\apply_patches.py "C:\dump\romfs" "C:\roms\code_original.bin"

  The script checks that your original files are the correct ones,
  applies every patch, checks the result, and creates a ready-to-use
  folder:

       tools\0004000000127900\

MANUAL WAY

  Apply each patch from the "patches" folder to the matching original
  file with xdelta3 or Delta Patcher:

    Original file          Patch                  Result
    arcTacPrmDat.bin   +   arcTacPrmDat.xdelta  = arcTacPrmDat.bin
    arcCmnPrmDat.bin   +   arcCmnPrmDat.xdelta  = arcCmnPrmDat.bin
    arcBtlPrmDat.bin   +   arcBtlPrmDat.xdelta  = arcBtlPrmDat.bin
    arcBtlMsgDat.bin   +   arcBtlMsgDat.xdelta  = arcBtlMsgDat.bin
    code.bin (original) +  code.xdelta          = code.bin

  Command line example:
    xdelta3 -d -s arcTacPrmDat.bin patches\arcTacPrmDat.xdelta arcTacPrmDat_patched.bin

  Then rename the results to the names in the "Result" column.


STEP 3 - INSTALL
----------------

AZAHAR / CITRA

1. Right-click the game and choose "Open Mods Location".
2. Place the patched files like this:

     ...\load\mods\0004000000127900\
       code.bin
       romfs\
         arcTacPrmDat.bin
         arcCmnPrmDat.bin
         arcBtlPrmDat.bin
         arcBtlMsgDat.bin

   (If you used apply_patches.py, just copy the contents of
   tools\0004000000127900\ there.)

3. Boot the game normally from your original, unmodified ROM.

REAL 3DS / 2DS (Luma3DS)

Tested and working on real hardware. Needs Luma3DS 7.0 or later
with "Enable game patching" turned on (hold SELECT while powering
on to open the Luma configuration menu). Copy the same folder to:

  SD:\luma\titles\0004000000127900\
    code.bin
    romfs\ (the four .bin files)


CHECKSUMS (MD5)
---------------

File               Original                          Patched
arcTacPrmDat.bin   7093ef37be2ab87166a3e740e05b55ab  fa356266a045d213e354caccfa005176
arcCmnPrmDat.bin   3ef0458a81c311147bbe7957d69e0b74  35e84a3bed98e3c20017288ad6c36284
arcBtlPrmDat.bin   1e40a8ee87ae71f02e136383da4508be  36e1bb79ce6068804ecf807186a0d673
arcBtlMsgDat.bin   ba354eecb8747b758d069a8e2ed0556b  69ca818d91eb440a7935e4edd977aff1
code.bin           b9f2ff6be2f089e528fb28e74568e613  c1329ba93dee8a38f15271b25fed4d0f

If an original file doesn't match, it doesn't come from an unmodified
Japanese ROM, and the patch won't apply correctly.


IMPORTANT
---------

- Always use the patched code.bin. The English interface and battle
  dialogue need it. Without it the game can show a black screen at
  boot or crash when a battle starts.
- If you were playing with an older version of the patch, load a
  regular save, not an emulator save state: a save state keeps the
  old text in memory.

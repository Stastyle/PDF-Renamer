# PDF Renamer

A small desktop tool for renaming a folder full of PDF files one by one, while looking at
each file. It shows a preview of the PDF, you type the new name and press Enter, and it
moves on to the next file. Useful for scans and downloads with meaningless names such as
`scan_0043.pdf`.

Only PDF files are handled. The files stay in their folder; only their names change.

## How to use it

1. Start the program. It looks for PDF files in its own folder. If there are none, it
   asks you to choose a folder.
2. For each file, check the preview on the left, type the new name (without `.pdf`) and
   press **Enter** or click **Rename**. The next file opens automatically.
3. Use **Skip** to leave a file as it is, **Previous File** / **Next File** to move
   around, and **Change Folder** to work on another folder.

The preview has a zoom slider (the mouse wheel also zooms), page buttons for multi-page
files, and can be dragged to pan.

If the new name is already taken, the program asks what to do: **Rename Again** (type a
different name), **Add Numbering** (saves as `name(1).pdf`, `name(2).pdf`, ...) or
**Skip**. Tick *Remember my choice for this session* to stop it asking.

## Run it

### Windows executable

A prebuilt `pythonRenamer.exe` is in the [`dist`](dist) folder. Download it, put it in the
folder with your PDFs (or anywhere, and pick the folder when asked) and run it. Nothing
needs to be installed.

### From source

Needs Python 3 with Tkinter (included in the standard Windows and macOS installers).

```bash
pip install PyMuPDF Pillow
python pythonRenamer.py
```

### Building the executable

```bash
pip install pyinstaller
pyinstaller pythonrenamer.spec
```

The result is written to `dist/`.

## Author

Stas Meirovich

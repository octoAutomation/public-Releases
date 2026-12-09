# PLC Code Reader

PLC Code Reader opens an exported PLC program and shows its logic, tags and hardware in your browser.
It only reads the file. It never connects to a PLC or controller, and nothing about the program leaves your computer.

Get the latest build from the [Releases page](../../releases?q=plc-code-reader) (tagged `plc-code-reader-v<version>`).

![Ladder logic drawn as a readable schematic, with the section list on the left](screenshots/ladder.png)

## Files it opens

- Schneider EcoStruxure Control Expert exports: `.zef` or `.xef`
- Rockwell RSLogix / Studio 5000 exports: `.L5K`
- Siemens TIA Portal project archives: `.zap15_1` (made with *Project > Archive* in TIA Portal V15.1)

The XML L5X format is not yet supported: an L5X export is refused with a message, so save the project as L5K from Studio 5000. An L5K file renamed `.L5X` opens normally.

For Siemens, open the archive itself. The reader shows the project as it was last saved. Ladder (LAD) networks are drawn; networks in FBD, SCL, STL or GRAPH are listed as not drawn under the "Partial" warning. The archive format was worked out on V15.1 archives. An archive from another TIA version is refused with a message if its layout differs.

## Start it (Windows)

1. Unzip `plc-code-reader-<version>.zip` anywhere, for example in `Documents`.
2. Double-click `plcreader.exe`. A console window opens, and your browser opens at <http://127.0.0.1:8000>.
   The program is not code-signed, so the first time Windows SmartScreen may stop it. Choose *More info*, then *Run anyway*.
3. Drag an export onto the page, or click *Choose file*. Files up to 256 MB are accepted.

To stop it, close the console window or press `Ctrl+C` in it.

To start it without opening a browser, run `plcreader.exe --no-open` from a command prompt, then open <http://127.0.0.1:8000> yourself.

## What you can look at

- Sections: every routine or section, grouped by task (and by program, for Rockwell). For Siemens, every block with logic, one rung per network. Ladder, FBD and Structured Text are drawn as readable schematics. In ladder, click a `JSR` target to open that routine.
- Tags / IO: the full tag list with type, address and description. Search it, filter it to tags used in logic or never referenced, and export it to CSV or Markdown.
- Cross-ref: where a tag is read and where it is written, and a trace of what drives it.
- Types: user-defined types (UDTs, DDTs) and function blocks (AOIs, DFBs) with their parameters and internal logic. A protected block shows its interface only.
- Instructions: every built-in instruction and library block the program uses, what it does and where it is used. Click an instruction in a ladder rung or an FBD block to see the same summary, with its operands.
- Hardware: the CPU, racks, remote drops and modules.
- Document: the whole program on one page. Use *Print / Save as PDF* to hand it off.

![Cross-ref tab showing where a tag is written and read, with a trace of what drives it](screenshots/cross-ref.png)

The screenshots show a small made-up program, not a real plant.

If the reader cannot draw part of a section, the section shows a "Partial" warning with the number of elements it skipped.

Click *Close file* to unload the program and open another one.

## If something goes wrong

- "Port 8000 is already in use": another copy is running. Open <http://127.0.0.1:8000>, or close the other copy and start again.
- "Unsupported file type": the file is not `.zef`, `.xef`, `.L5K`, `.L5X` or `.zap15_1`.
- "does not have the layout this reader knows": the TIA archive comes from a version whose project database differs from V15.1.
- "File does not look like..." or "Archive contains no .xef payload": the file is not the export its name says it is.
- "The .xef is not well-formed XML" or "The .zef archive is damaged": the file was cut short or corrupted. Export it again.
- "File is too large": the file is over 256 MB.
- The browser did not open: open <http://127.0.0.1:8000> yourself.

## Your data

The program listens only on `127.0.0.1` and makes no network calls.
An uploaded file is read in memory and discarded after it is parsed; nothing is written to disk.
Your browser keeps the parsed program until you close the tab or load another file.

## Use responsibly

Use it only for program exports you are authorized to hold. It is provided as-is, with no warranty.

## License

Apache License 2.0 — see [LICENSE](LICENSE). Third-party components used to build this binary are listed in [NOTICE](NOTICE).

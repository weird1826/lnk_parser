# lnk_parser

A small C program for inspecting Windows shortcut (`.lnk`) files.

It reads the fixed-width LNK header and prints:

- Header size
- Link CLSID (GUID)
- Link flags

## Requirements

- A C compiler
- A Windows shortcut file

## Build

On Linux or macOS:

```sh
gcc lnk_parser.c -o lnk_parser
```

On Windows with GCC:

```sh
gcc lnk_parser.c -o lnk_parser.exe
```

## Usage

Place the shortcut you want to inspect in the project directory as `test_folder.lnk`, then run:

```sh
./lnk_parser
```

On Windows:

```sh
lnk_parser.exe
```

The program displays values from the first 76-byte LNK header, for example:

```text
Value of Header Size: 76
GUID: 4C 00 00 00 00 00 00 00 C0 00 00 00 00 00 00 46
Value of Header LinkFlags: 1
```

The exact GUID and flags will vary depending on the shortcut file.

## Files

- `lnk_parser.c` - C source code
- `lnk_parser.exe` - Prebuilt Windows executable
- `test_folder.lnk` - Sample shortcut used by the program
- `test.txt` - Test file

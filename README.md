# Bill Splitter

A small C++ program that works out who pays what when friends share a bill. It has a Windows interface and a console version.

![The Bill Splitter window](bill-splitter-window.png)

## What it does

- **Payer pays the full bill for everyone:** the bill is split equally between the friends being paid for.
- **Payer covers one friend:** everyone pays an equal share, and the payer also pays the chosen friend's share.
- **Separate bills:** each bill starts from zero. You can choose to add a bill to the previous one of the same type.

### Example

A bill of Rs 300 for four friends, where Ali covers Sara:

| Name | Pays |
|---|---|
| Ali | Rs 150 |
| Sara | Rs 0 |
| Omar | Rs 75 |
| Zain | Rs 75 |

## How to run it

You need Windows and [MinGW](https://sourceforge.net/projects/mingw/) with `g++` and `windres` in your PATH.

1. Download or clone this repository.
2. Run `build.bat`.
3. Open `BillSplitterUI.exe` for the window, or `billsplitter.exe` for the console version.

## Files

| File | Purpose |
|---|---|
| `bill.h` | The calculations, shared by both versions |
| `billsplitter_ui.cpp` | The window, made with the Windows API |
| `billsplitter.cpp` | The console version |
| `build.bat` | Builds both programs |
| `app.rc`, `app.manifest` | Give the window its modern Windows style |

## Data structures used

- `unordered_map` stores each person's balance by name.
- `vector` keeps the names in the order they were entered.

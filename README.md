# Programmer's Notepad

[Programmer's Notepad](http://www.pnotepad.org/) is a text editor for Windows.

![Screenshot](http://www.pnotepad.org/images/home1.png)

It is primarily written in C++ and extensible using Python, and is built on the following technologies:
  - [Scintilla](https://www.scintilla.org/)
  - [WTL](http://sourceforge.net/projects/wtl/)
  - [Boost](http://www.boost.org/)

This is an unofficial continuation of Simon Steele's [Programmer's Notepad](https://github.com/simonsteele/pn), whose last commit was in January 2017. It keeps the full history of the original.

## What's new here

- **Find and replace across all open documents.** The Replace dialog had an "All open documents" option that never worked. Replace and Replace All now use it. Read-only documents are skipped, nothing is saved for you, and each document can be undone in one step.
- Find Next across all open documents no longer flicks through every tab or shows extra messages.
- Replace always starts on "In selection" when whole lines are selected.
- The daily update check is off unless you turn it on, because it offers the original version, which does not have these changes.

## Credits

- [Simon Steele](https://github.com/simonsteele) and the contributors to the original project wrote Programmer's Notepad.
- [Marsmite](https://github.com/Marsmite) asked for find and replace across all open documents.

Programmer's Notepad 2 is Copyright (c) 2002-2016 Simon Steele, under the licence in [LICENSE](LICENSE).

## Getting Started

Clone the tree, then see the [Build Instructions](http://pnotepad.org/docs/dev/how_to_compile_pn/)

This version was built with Visual Studio Build Tools 2022 (toolset v143, with ATL), WTL 9.0.4140 and Boost 1.57.0. `pnwtl/properties/pn.props` says where it expects WTL and Boost. Only the `pn` and `scintilla` projects have been built and tested, in Win32 Release.

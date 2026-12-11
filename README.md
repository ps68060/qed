# QED

[![Build Status](https://github.com/freemint/qed/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/freemint/qed/actions)

QED is a  programming-oriented text editor for Atari computers. It uses the
GEM graphical user interface and is especially suited to editing source code,
while also supporting longer text through automatic line wrapping. The project
is maintained in the FreeMiNT repository; the included user guide documents
version 5.0.5.

## Features

- GEM menus, dialogs, and windows, with keyboard access to nearly all
  functionality.
- Editing and managing multiple text files, with configurable fonts,
  colors, and editor settings.
- Search and replace, including optional pattern matching, and tag support.
- Syntax highlighting driven by text-type definitions in the `syntax`
  directories.
- Text blocks that can be selected with the mouse or keyboard, then copied,
  moved, inserted, or deleted.
- Automatic line wrapping, real tabs, macros, and project files.
- Startup with multiple files and optional initial row and column.


## Tech stack

- **Platform and UI:** Atari ST/STE, TT, and Falcon systems using TOS-compatible
  environments. The application uses Atari GEM/AES facilities through the
  `gemlib` and `cflib` libraries.
- **Language:** C.
- **Build:** GNU Make and GCC. The build configuration supports native
  compilation and cross-compilation with the `m68k-atari-mint-` toolchain.
- **CPU targets:** 68000, 020/060, 030, 040, 060, and ColdFire V4e.
- **Other linked libraries:** `iio`.
- **Resources and data:** GEM resource files (`.rsc`), configuration and
  printer-driver files, and syntax definition files.

QED is designed for Atari systems with at least 1 MB of RAM. A display of
640x400 or larger is recommended because some menus and dialogs may not fit
at smaller resolutions.

## Build

Builds require a compatible Atari GCC toolchain and the Atari libraries
(`gemlib`, `cflib`, and `iio`). On a MiNT environment, the Makefiles select
the native compiler by default. On other hosts, the default is the
`m68k-atari-mint-` cross-compiler; the build settings can be supplied through
`M68K_ATARI_MINT_CFLAGS` and `M68K_ATARI_MINT_LDFLAGS`.

From the repository root:

```sh
make all
```

To build a specific CPU target, run the target from `src`:

```sh
make -C src 000
```

Available target names are `000`, `02060`, `030`, `040`, `060`, and `col`.
The generated application is placed in the corresponding `src/.compile_<target>`
directory. `make help` lists the available top-level targets.

The ST-Guide documentation targets can be generated with `make doc` when
`hcp` is installed. If it is unavailable, the build prints a notice and
continues without producing those hypertext files.

## Running and operating QED

Install or copy the QED application and its accompanying resources and
configuration files to an Atari system, then launch it from the desktop.
The distribution includes localised resources and syntax
definitions; keep the relevant resource and syntax files with the
installation so QED can load them.

QED opens files in editor windows. Use the menus and dialogs for file,
editing, search, syntax, project, and configuration operations, or use the
keyboard shortcuts described in the user guide. Select text by dragging with
the mouse, or enable one of the keyboard block-marking modes in global
options. Search, replace, syntax highlighting, fonts, and other editor
settings are configurable; use the options menu to save setup changes.

When opening QED from the command line it accepts multiple filenames.
An optional row and column may follow each filename to place the cursor when that file opens:

```text
qed <filename> [row] [column] ...
```

For example:

```text
qed source.c 120 8
```

The application also supports Atari application messages and protocols for
opening files and interacting with help viewers and other applications.

## Documentation and repository layout

- `doc/qed-en.stg` — English user guide in ST-Guide source format, including
  menus, keyboard commands, syntax highlighting, project files, and command
  line usage.
- `doc/` — English, German, and Dutch guide sources and related images.
- `src/` — C sources, headers, GEM resources, and build files.
- `en/`, `fr/`, `nl/` — localized resources and syntax definitions.
- `dist/` — shared configuration, icons, printer drivers, and other
  distribution files.

The repository's CI configuration builds for the supported CPU targets.
Prebuilt snapshots are available from
[the QED snapshot page](https://tho-otto.de/snapshots/qed/).

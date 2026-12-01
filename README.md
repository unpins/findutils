# findutils

[GNU findutils](https://www.gnu.org/software/findutils/) — `find` and `xargs`, in a single self-contained binary built natively for Linux, macOS, and Windows.

[![CI](https://github.com/unpins/findutils/actions/workflows/findutils.yml/badge.svg)](https://github.com/unpins/findutils/actions)
![Linux](https://img.shields.io/badge/Linux-%E2%9C%93-success?logo=linux&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-%E2%9C%93-success?logo=apple&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-%E2%9C%93-success?logo=windows&logoColor=white)

Part of the [unpins](https://unpins.org) catalog; install it with [`unpin`](https://github.com/unpins/unpin): `unpin install findutils`.

## Usage

Run a program with [unpin](https://github.com/unpins/unpin):

```bash
unpin findutils --unpin-program=find . -name '*.md' -newer Makefile
unpin findutils --unpin-program=find /var/log -type f -mtime +30 -delete
echo file1 file2 file3 | unpin findutils --unpin-program=xargs rm
```

To install the programs onto your PATH:

```bash
unpin install findutils
```

`unpin install findutils` creates the `find` and `xargs` commands. `locate` / `updatedb` are not included.

## Programs

| command | what it does |
| --- | --- |
| `find` | search a directory tree for files matching expressions |
| `xargs` | build and run command lines from items read on stdin |

## Man pages

`find.1` and `xargs.1` are embedded in the binary — read any with `unpin man findutils <program>`, e.g. `unpin man findutils find`.

## Build locally

```bash
nix build
./result/bin/findutils --unpin-program=find --version
```

Linux x86_64 ~432 KB stripped; Windows x86_64 ~1.1 MB.

## Manual download

The [Releases](https://github.com/unpins/findutils/releases) page has standalone binaries.

## Build notes

- **Windows:** filenames outside the active code page (CJK, emoji, accented Latin letters) come through intact. `xargs` with no command prints its arguments itself, since Windows has no `echo` program.
- **`locate` / `updatedb` dropped:** they need a prebuilt filename database and helper scripts, outside the single-binary model. `find` and `xargs` are shipped.
- **No embedded `/nix/store` paths:** nixpkgs bakes `${coreutils}/bin/echo` (xargs' default command) and `${coreutils}/bin/sort` (locate) into the binary; both are dropped so the bare names are looked up on `PATH` at runtime (on Windows, xargs' `echo` is built in).
- **Tests:** findutils' own test suites (find, xargs and `tests/`) run on native Linux builds (0 failures under static-musl) and are skipped on cross targets the build host can't execute. gnulib's library tests are left out: its getopt and multi-threaded tests fail under static musl in the build sandbox.


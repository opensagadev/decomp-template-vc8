# decomp-template-msvc

<!-- progress -->
<img src="docs/badges/fuzzy.svg" alt="fuzzy match: 94.539%" width="194" height="28"> <img src="docs/badges/exact.svg" alt="exact match: 94.539%" width="194" height="28"> <img src="docs/badges/executable.svg" alt="whole exe match: 5.136%" width="218" height="28"> <img src="docs/badges/functions.svg" alt="functions matched: 221 / 222" width="251" height="28"> [![build](https://img.shields.io/github/actions/workflow/status/opensagadev/decomp-template-msvc/build.yml?branch=main&style=for-the-badge&label=build)](https://github.com/opensagadev/decomp-template-msvc/actions/workflows/build.yml)

<details>
<summary>What the numbers mean</summary>

- **Fuzzy match**: the share of the original's code and data, by size, that lines up with ours. A function or variable that differs counts for the part that is the same, one that is not written for nothing.
- **Exact match**: 42,018 of 44,445 bytes of code and data are in functions and variables that are the original's byte for byte, addresses included. One differing byte and the whole function or variable does not count. Code alone: 93.19%, data alone: 99.61%.
- **Whole exe match**: 5,680 of 110,584 bytes of the linked program are the same as the original's at the same place in the file. Only the four fields that say when it was linked are left out: the two time stamps, the checksum and the identity of the PDB file. It stays low until the end: what is missing or has another size moves everything behind it to another place.
- **Functions**: 221 of 222 are exact, 1 are not written. 217 of them are from the libraries that the original is linked with, such as the C runtime; 217 of those are exact.
- Not counted are the bytes that only align the next function or variable, and the tables that the linker makes.

</details>
<!-- /progress -->

**decomp-template-msvc** is a starting point for matching decompilations of Windows games built with Visual C++ 2005 or 2003: C and C++
source that compiles with the original compiler into the exact bytes of the original executable. It has the compiler setup, the
matching tools, the CI checks and the documentation of [saga-pc](https://github.com/opensagadev/saga-pc) and
[lij1](https://github.com/opensagadev/lij1), ready for another game.

Until you add your game, it is the decompilation of a small program, `hello.exe`, with one function left to match. The numbers
above are for that one.

## Quick start

You need Linux (or WSL) and your own copy of the game: a 32-bit executable without packing or copy protection.

Press **Use this template** at the top of this page and create your repository. Then:

```sh
git clone --recurse-submodules https://github.com/YOU/YOUR-REPOSITORY
cd YOUR-REPOSITORY
git submodule add --force -b latest https://github.com/opensagadev/decomp-tools tools/decomp-tools   # a copy comes without it
make setup                       # once per clone: compiler, SDK, wibo, Python packages, git hooks
. .venv/bin/activate             # in every new shell
make match                       # the sample: should end with 0 differ
make init EXE=/path/to/Game.exe NAME=GAME TITLE="The full name"
git add -A && git commit -m "Set up GAME"
```

`make init` reads which compiler built the game, and downloads it if it is another one than the sample's. The DirectX SDK is that of August 2007; `DIRECTX=dxsdk-sum2004` or another part of `vc8/setup.py` says it otherwise. It finds the game's functions, names those of the C runtime and the DirectX SDK, writes the hashes that let CI check
matches without the game, and replaces the sample and this README with your game's. The executable goes into `res/orig/`, which
Git ignores.

Then, for one function:

```sh
make next                        # the functions most ready to match, and why
make brief FUNC=0x...            # everything known about one
make new FUNC=0x... NAME=...     # start it in its file
tools/decomp-tools/decomp.py symbols --set 0x... NAME   # once it is written: this is its address
make match FUNC=0x...            # until it says matched
make proof                       # format, match, check, README numbers: one verdict
```

To try that before you have a game, match the sample's [last function](docs/sample.md). The details are in
[setup](https://github.com/opensagadev/decomp-tools/blob/main/docs/setup.md) and [the workflow](https://github.com/opensagadev/decomp-tools/blob/main/docs/workflow.md), and all other pages in [docs/README.md](docs/README.md).

## Contributing

Improvements to the setup, the checks and the documentation are welcome here. The matching tools are in
[decomp-tools](https://github.com/opensagadev/decomp-tools), which every game uses as a submodule: change them there, and
Dependabot offers the new version to each game.

## Credits

This template stands on [lij1](https://github.com/opensagadev/lij1) and [saga-pc](https://github.com/opensagadev/saga-pc) by
[opensaga](https://opensaga.dev/), and on [lb1](https://github.com/opensagadev/lb1), where many of the tools started.
[docs/credits.md](docs/credits.md) has the full list.

## License

Source is distributed under [GNU GPL version 3](LICENSE), and so is a decompilation that starts from it. No game or part of one
is included; `hello.exe` was written for this template.

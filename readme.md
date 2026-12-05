<p align="center">
  <img src="assets/sltext-banner.svg" alt="SLText — Still Life Text" width="100%">
</p>

<h1 align="center">SLText</h1>

<p align="center">
  <b>Still Life Text</b> — a tiny Rust CLI that beautifully corrupts your text.
</p>

<p align="center">
  <i>Красиво портит текст.</i>
</p>

<p align="center">
  <a href="https://github.com/abobaba678/sltext/actions/workflows/ci.yml">
    <img alt="CI" src="https://github.com/abobaba678/sltext/actions/workflows/ci.yml/badge.svg">
  </a>
  <a href="https://github.com/abobaba678/sltext/releases/latest">
    <img alt="Latest release" src="https://img.shields.io/github/v/release/abobaba678/sltext?style=flat-square&color=8b5cf6">
  </a>
  <img alt="Rust" src="https://img.shields.io/badge/Rust-2024-0b101a?style=flat-square&logo=rust&logoColor=67e8f9">
  <img alt="Interface: CLI" src="https://img.shields.io/badge/interface-CLI-0b101a?style=flat-square&logo=gnubash&logoColor=67e8f9">
  <img alt="Unicode" src="https://img.shields.io/badge/Unicode-ready-0b101a?style=flat-square&logo=unicode&logoColor=67e8f9">
  <img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-8b5cf6?style=flat-square">
</p>

`sltext` randomly replaces a percentage of characters with visually similar Unicode glyphs. The text keeps its structure and stays readable, but gains a slightly glitched, corrupted look.

## 📸 Demo

<p align="center">
  <img src="assets/demo.gif" alt="sltext corrupting the text 'Still Life Text'" width="820">
</p>

## ✨ Features

- **Random character transformation** — picks characters at random instead of applying a fixed pattern.
- **Custom dictionaries** — define your own original → corrupted character mappings.
- **Adjustable intensity** — control the percentage of characters affected, from `0` to `100`.
- **Unicode-first** — works with Unicode text, including Cyrillic.
- **Tiny and fast** — written in Rust with minimal dependencies.
- **Looks great in a terminal** — ideal for banners, titles, bot messages, and stylish READMEs.

## 📸 Example

| Before | After |
|:--|:--|
| `Still Life Text` | `Stɨll Łifɛ Teẋt` |

```console
$ sltext "Still Life Text" 30 from-to.txt
Stɨll Łifɛ Teẋt
```

> The output is randomized: every run can choose different characters. The result depends on the percentage and on your dictionary.

## ⚙️ Installation

### Prebuilt binaries

Download an archive for your platform from the [Releases](https://github.com/abobaba678/sltext/releases/latest) page:

| Platform | Archive |
|:--|:--|
| Linux x86_64 | `sltext-x86_64-unknown-linux-gnu.tar.gz` |
| Linux aarch64 | `sltext-aarch64-unknown-linux-gnu.tar.gz` |
| macOS (Intel + Apple Silicon) | `sltext-universal-apple-darwin.tar.gz` |
| Windows x86_64 | `sltext-x86_64-pc-windows-msvc.zip` |

Every archive includes the `sltext` binary, the bundled [`from-to.txt`](from-to.txt) dictionary, the README, and the license.

### With Cargo

```bash
cargo install --git https://github.com/abobaba678/sltext --locked
```

Then fetch the bundled dictionary:

```bash
curl -LO https://raw.githubusercontent.com/abobaba678/sltext/master/from-to.txt
```

### Build from source

Requirements: [Rust](https://www.rust-lang.org/tools/install) and Cargo.

```bash
git clone https://github.com/abobaba678/sltext.git
cd sltext
cargo build --release
```

The compiled binary will be located at:

```text
target/release/sltext
```

## 🚀 Usage

```bash
sltext "<text>" <percentage> <dictionary>
```

| Argument | Description |
|:--|:--|
| `text` | Text to transform |
| `percentage` | Percentage of characters to select (`0–100`) |
| `dictionary` | Path to the replacement dictionary |

### Examples

```bash
# Corrupt 30% of the characters
sltext "Still Life Text" 30 from-to.txt

# Corrupt every character
sltext "Hello World" 100 from-to.txt

# Add just a subtle touch of glitch
sltext "Rust is awesome" 10 from-to.txt
```

Run it directly through Cargo:

```bash
cargo run --release -- "Hello, world!" 100 from-to.txt
```

## 📖 Dictionary format

The dictionary is a plain text file. Each line contains exactly two characters: the original character and its corrupted counterpart.

```text
AȺ
BɃ
CȻ
...
aɑ
bƀ
cƈ
...
```

The first character is matched in the input; the second replaces it. Characters that are not listed in the dictionary are left untouched.

A small example:

```text
aɑ
eɛ
oɵ
sʂ
tŧ
```

You can create your own dictionaries for different alphabets, moods, and visual styles. The bundled [`from-to.txt`](from-to.txt) contains mappings for Latin, Cyrillic, and digits.

## 🛠️ How it works

1. Reads the input text and splits it into Unicode characters.
2. Loads transformation rules from the specified dictionary.
3. Calculates how many characters should be selected based on the requested percentage.
4. Picks unique random positions.
5. Searches for the matching replacement in the dictionary.
6. Reconstructs the resulting text and prints it to the terminal.

## 🦀 Built with

- **[Rust](https://www.rust-lang.org/)** — the main language.
- **[rand](https://crates.io/crates/rand)** — random character selection.

## 🤝 Contributing

Ideas, new dictionaries, and pull requests are welcome. If you make something beautiful (or beautifully broken) with `sltext`, share it.

- Found a bug or have an idea? [Open an issue](https://github.com/abobaba678/sltext/issues).
- Made a new dictionary? Send a PR — visual styles are the heart of this project.
- Enjoying `sltext`? A ⭐ helps other people discover it.

## 📄 License

Distributed under the **GNU General Public License v3.0**. See [`LICENSE`](LICENSE) for details.

---

<p align="center">
  <img src="assets/sltext-icon.svg" width="72" alt="SLText icon">
</p>

<p align="center">
  <b>sltext</b> — give your text a different shape.
</p>
